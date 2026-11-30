# MEP: Opt-in Kafka Transactional WAL Fencing

- **Created:** 2026-11-30
- **Author(s):** @xiaofan-luan
- **Status:** Draft
- **Component:** StreamingNode / WAL Backend
- **Related Issues:** [#56227](https://github.com/milvus-io/milvus/issues/56227)
- **Released:** Not released

## Summary

Add an experimental, disabled-by-default transactional writer to the Streaming WAL
Kafka backend. Each writable PChannel gets a dedicated producer with the stable
`transactional.id` `milvus-wal-<topicName>`. Successful `InitTransactions` precedes
WAL recovery; successful transaction commit precedes append acknowledgement.
Readers opened through the enabled backend use `read_committed`.

The disabled path keeps the existing shared, non-transactional producer and
consumer configuration behavior. Existing topics, partitions, payloads, headers,
and offset-based MessageIDs remain usable. This proposal changes neither the
legacy Kafka message-stream wrapper nor dependencies, Pulsar, or Woodpecker.

## Motivation

StreamingCoord assignment terms reject stale RPC owners, but an existing ordinary
Kafka producer can still write to its topic after ownership changes. A five-second
node-loss grace period reduces overlap probability without revoking that producer.
Kafka transactional producer epochs provide backend enforcement between producers
that use the same transactional identity.

For example, owner A opens PChannel `dml_0` using `milvus-wal-dml_0`. Owner B later
initializes the same identity before recovery. Kafka resolves A's preceding
transaction and fences A's producer epoch. A must terminate its writer lifecycle;
it must not create a fresh producer to regain ownership locally.

## Public Interfaces

```yaml
kafka:
  enableTransactionalWAL: false
```

The setting is immutable at runtime and requires restart. Operators must use a
consistent setting on StreamingNodes that may write or read the affected WALs.
This is a deployment opt-in, not broker capability detection or automatic migration.
No public RPC, protobuf, logical transaction, or MessageID format changes are needed.

## Design Details

### Writer acquisition and lifetime

The enabled opener retains configuration rather than a shared producer. A read-only
Open creates no producer and never calls `InitTransactions`: opening a historical
scanner must not fence the live writer. A read-write Open creates a producer for
that PChannel, overrides any supplied `transactional.id` with the stable topic ID,
and initializes transactions before exposing the physical WAL to recovery.

The identity excludes StreamingNode ID, assignment term, and process lifetime.
All owners of the same topic must reuse it; unrelated Milvus deployments must not
share WAL topics. Initialization has a 30-second client budget, also constrained
by the Open context. Failure closes the producer and returns an Open error to
StreamingCoord. There is no downgrade to an ordinary writer and no local
fresh-producer acquisition loop.

### Append and commit

The initial implementation serializes appends per PChannel and places exactly one
physical WAL record in each Kafka transaction:

```text
acquire append slot -> BeginTransaction -> Produce -> delivery report
                   -> CommitTransaction -> return the record's Kafka offset
```

Waiting for the slot is cancellable. Commit uses the SDK's remaining transaction
timeout, governed by `transaction.timeout.ms`; the 30-second initialization budget
is not a separate Commit deadline. The initial design avoids unbounded batches.
A successful delivery report alone is not append success.
Only successful commit permits the normal WAL acknowledgement, TimeTick
confirmation, and WriteAheadBuffer publication. Producer events must remain
drained while transaction APIs run.

Kafka transactions here are physical durability units. A Milvus transaction's
BeginTxn, body records, and CommitTxn continue to use the existing logical
transaction protocol and replay assembly. They are not combined into one Kafka
transaction, and consumer-group offsets are not committed with WAL writes.

Fencing, fatal producer errors, and an unresolved transaction outcome make the
writer unusable. Propagate the existing `walimpls.ErrFenced` lifecycle signal so
the old WAL stops and StreamingCoord can reassign it. Do not recreate a producer
or rerun `InitTransactions` inside that writer. SDK-designated retriable operations
may retry only within the same transaction and its remaining timeout; starting another
transaction requires a resolved preceding outcome. Recovery decides whether an
interrupted record committed. Closing rejects new appends, settles active work,
and releases the dedicated producer and event worker exactly once.

### Reader visibility and offsets

Apply `isolation.level=read_committed` after consumer extra configuration on the
enabled opener, including read-only handles, recovery, historical subscriptions,
and CDC reads. Earlier non-transactional records remain readable. Aborted records
are filtered and open transactions can hold the last stable offset back. Kafka
control markers and aborted records create offset gaps; existing stored offsets
remain valid positions and must not be treated as contiguous message counts.

The disabled opener preserves current consumer defaults and passthrough overrides;
it does not forcibly change isolation. The bundled librdkafka default is already
`read_committed`, but explicit deployment overrides must still be checked.

### Compatibility and infrastructure

Transactions require Kafka's 0.11-or-later transaction APIs, an available transaction
coordinator, and healthy `__transaction_state` storage. This API floor does not
promise that every Milvus configuration supports Kafka 0.11: existing record-format,
security, and compression requirements remain. In particular, the backend's default
Zstd codec requires Kafka 2.1 or later unless a compatible codec is configured.

Provision transaction-state replication and minimum ISR for the actual broker
count. A one-broker fixture needs explicit development settings; it is not a
production recommendation. Allow the client to reach partition leaders and the
transaction coordinator. Grant the required topic read/write/describe privileges
and transactional-ID privileges for the `milvus-wal-` namespace. Retain existing
authentication and TLS configuration. Incompatible producer overrides, unsupported
APIs, authorization failures, and coordinator failures must fail the enabled Open
or append; none may silently disable fencing or weaken read isolation.

The setting and producer identity are local backend configuration. CDC continues
to transport the existing logical messages and source MessageIDs; Kafka transaction
markers are not a new replicated Milvus message type. Primary and secondary
clusters may choose their local backend configuration independently after meeting
the activation requirements.

### Ownership limits and grace period

Keep the existing Kafka node-loss grace period, five seconds by default, even when
the flag is enabled. Transactional fencing cannot revoke an ordinary producer.
AlterWAL history and mixed configurations also need the existing conservative
assignment behavior. A delayed first `InitTransactions` can acquire a newer epoch
after its assignment becomes stale; cancellation checks cannot retract a request
already accepted by the coordinator. The late producer is closed, but an additional
WAL recovery may be necessary. Kafka epochs are not Milvus assignment terms.

This proposal therefore provides writer fencing within a uniformly activated
transactional deployment, not a hard end-to-end failover deadline or zero-downtime
takeover. The retained grace period is still a delay, not a fence for mixed writers.

## Compatibility, Deprecation, and Migration Plan

1. Deploy the new binaries with `enableTransactionalWAL=false`. Confirm broker,
   coordinator, ACL, codec, timeout, and consumer isolation compatibility.
2. Before activation, stop admission and drain or stop **all** previous ordinary
   Kafka WAL writers, including isolated or restarting nodes. Prepare every reader
   that can replay these topics to use `read_committed`. Do not overlap activation
   with AlterWAL or rely on a rolling flag change to fence ordinary writers.
3. Restart eligible StreamingNodes with the flag enabled, preserving topics,
   partition zero, offsets, and checkpoints. Verify recovery and writes before
   restoring traffic. The first enabled producer initializes before recovery.
4. For rollback, stop admission, drain or stop every transactional writer, and
   resolve pending transactions before restoring ordinary writers. Continue using
   `read_committed` on every reader that could encounter transactional-era records,
   including recovery and CDC. Turning the flag off alone does not configure this
   policy: retain it explicitly through consumer configuration where needed.
   Resolved transactions can still leave aborted records in retained history;
   switching such readers to `read_uncommitted` is unsafe. Older binaries must
   preserve this policy as well. No topic rewriting is part of this change.

No existing mode is deprecated. This operator-managed transition is required in
both directions because there is no persisted per-channel activation protocol.

## Test Plan

- Verify disabled-mode producer sharing, configuration passthrough, ordinary
  append/read behavior, and existing topic/checkpoint compatibility remain intact.
- With a real Kafka broker, open A and B on one PChannel. Commit through A, start
  an uncommitted A record, initialize B, and verify A cannot commit afterward;
  B remains writable and `read_committed` returns only committed records.
- Assert that read-only Open never initializes or fences a producer, distinct
  PChannels use distinct identities, and ownership changes reuse the same identity.
- Fault-inject delivery failure, commit timeout/unknown outcome, cancellation
  during initialization or serialized append, fatal fencing, and Close races.
  Check that no append is acknowledged before commit, no unusable writer restarts
  locally, and every producer and worker is released. Include the late-init case.
- Exercise unsupported APIs, denied transactional-ID ACLs, unavailable coordinator,
  invalid idempotence overrides, and isolation overrides: enabled mode must fail
  closed. Test a single-broker fixture with explicit transaction-state settings.
- Replay pre-feature ordinary records followed by committed and aborted records
  from stored offsets; validate gaps, recovery, and CDC. Exercise activation and
  rollback with explicit isolation preservation. Demonstrate that an ordinary
  producer is not fenced, and keep the Kafka grace-period regression test.
- Measure per-message commit latency, PChannel throughput, TimeTick progress,
  recovery delay, and producer resource cost. Keep the feature experimental until
  these costs and failure cases are acceptable; group commit is separate work.

## Rejected Alternatives

- **Idempotence alone:** deduplicates one producer session but does not establish
  exclusive authority across independent ordinary producers.
- **An ID per node or term:** prevents successive owners from sharing the identity
  Kafka needs to fence the predecessor.
- **Automatic fallback or immediate takeover:** can admit unfenced mixed writers
  or hide missing infrastructure; retain explicit activation and Kafka grace.
- **Initial group commit:** improves throughput but adds batching, acknowledgement,
  and shutdown coordination before the ownership contract is validated.

## References

- [Confluent Go v1.9.1 transaction API](https://github.com/confluentinc/confluent-kafka-go/blob/v1.9.1/kafka/producer.go#L708-L920)
- [librdkafka v1.9.1 feature and broker compatibility](https://github.com/confluentinc/librdkafka/blob/v1.9.1/INTRODUCTION.md#broker-version-compatibility)
- [Kafka transaction-state configuration](https://kafka.apache.org/38/generated/kafka_config.html)
- [Kafka ACL requirements](https://kafka.apache.org/39/security/authorization-and-acls/)
- [Kafka transaction-aware consumption](https://kafka.apache.org/37/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
