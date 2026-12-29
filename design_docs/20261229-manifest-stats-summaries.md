# StorageV3 summaries for text indexes and JSON key statistics

Draft by @xiaofan-luan for DataCoord and DataNode, 2026-12-29.
Related to [milvus-io/milvus#57269](https://github.com/milvus-io/milvus/issues/57269).

## Summary

Let DataCoord omit `TextStatsLogs[*].Files` and `JsonKeyStats[*].Files`
when the same files have been published in the segment's StorageV3 manifest.
Keep the per-field metadata in the catalog and recover file lists on demand
for snapshots and older clients.

## Motivation

A StorageV3 manifest already contains the file inventory for published text
indexes and JSON key statistics. Duplicating that inventory in SegmentInfo
increases catalog size and the cost of copying segment metadata. DataCoord
still needs field membership, build identity, version, size and format for
scheduling, replay, resource estimates and cleanup. Query loading also uses
the JSON map to identify enabled fields.

## Design Details

### Representation and publication

Keep the existing `TextStatsLogs` and `JsonKeyStats` maps and their protobuf
field numbers. Each entry gains a `files_in_manifest` bit. A summary has the
bit set and an empty `Files` list. All other fields survive unchanged, including
the scalar index version for TEXT and data format for JSON. An unmarked empty
list retains its original meaning. A segment may contain both representations.

* Standalone stats tasks supply full file lists to the manifest transaction.
  DataCoord publishes a detached summary together with the committed revision.
  Failed publication leaves the worker result available for retry and cleanup.
* Compaction workers set the bit after successfully publishing the files and
  still send full lists to support old coordinators. DataCoord can then omit
  those lists when it installs the new segment.
* Eligibility is per field. StorageV1/V2, unmarked compaction results, unverified
  imports, empty lists and paths outside the expected layout keep their old
  representation. A manifest pointer alone cannot prove ownership. In
  particular, copy and restore can assign new build IDs.

The object layout and manifest schema stay unchanged. The summaries describe
local physical artifacts, so each cluster derives its own representation.
There is no new replicated operation or change to the public SDK.

### Reads

Recovery and scheduling read the summary directly. The existing StorageV3
load path resolves files at the pinned revision. Internal `GetSegmentInfo`
clients can set `accept_manifest_stats_summaries` to avoid reading manifests.
The default response still includes files for old clients.

Snapshots and legacy RPCs expand detached records outside metadata locks.
One read covers both families for a segment with summaries. A missing entry,
mismatched build or version, or invalid path fails the operation before any
partial result can be returned. TEXT uses full object keys with any attempt
directory. JSON names remain relative to the field directory until snapshot
export. Historical snapshots read indexes and stats from the pinned revision
together, even if the current catalog points to a newer build.

## Upgrade and rollback

Keep `dataCoord.stats.writeManifestSummaries` at its default of `false`
throughout a rolling upgrade and its rollback window. After all components
support summaries and the rollback window has closed, enable the setting
and restart DataCoord. The setting affects new publications only.
Existing records require no migration. Readers always accept either form.

Disabling writes leaves existing summaries in place. Before downgrading to a
DataCoord that requires full lists, restore full file lists from the matching
manifest revisions and verify that no summaries remain. This change does
not provide an automatic backfill or reverse migration.

## Test Plan

Exercise both writer settings, mixed records, legacy RPC projections, replay,
failed publication and invalid manifests. Round-trip the catalog record with
a local V3 manifest and verify nested TEXT keys and relative JSON names.
Pin a snapshot before a new build and verify that it contains the old files.
For a rolling upgrade, first run old and new workers against both coordinator
versions with writes disabled. Verify full file lists on old clients. After
the upgrade, enable writes, rebuild both families, restart DataCoord and
compare query results and restored snapshots with the full-list baseline.
