# MEP: Blob values as Struct children

- **Created:** 2026-12-10
- **Author:** @xiaofan-luan
- **Status:** Draft
- **Components:** Schema, SDK, Proxy, Storage, QueryNode
- **Related work:** [B01 — bounded Blob values](https://github.com/milvus-io/milvus/issues/53858), [protocol PR](https://github.com/milvus-io/milvus-proto/pull/698), [server PR](https://github.com/milvus-io/milvus/pull/55556)

## Summary

Make a bounded Blob usable both as a top-level scalar and as the content of a typed object. An application declares an image as a Struct with a Blob child and any attributes it needs, such as MIME type or width. The application can write the image as one value, filter on its attributes before vector Top-K, and fetch bytes only when it requests them. The same schema can later describe each member of an array of images.

The first release accepts bytes. A later extension adds external object references, including a range within an object. MIME type remains an ordinary user-declared sibling in either case. Applications that store opaque bytes can omit it.

## Motivation and existing support

Consider a product catalog with an embedding per product. The search UI needs ten JPEG filenames and scores; the detail view needs one image. A query answering the first request should do zero reads of image payload data, including when the image is small enough to store inline. A gallery adds another constraint: MIME type and width must match the **same image**.

As of December 10, 2026, the protocol assigns `Blob = 32`. The open server PR proposes byte limits, nullability and Proxy validation; it still gates writes pending persistence. The existing public Struct model is an array of structs. Its projection code can reassemble selected children into a nested result. A writable, singular Struct and a Blob child in either shape require implementation. The examples below specify proposed behavior. [Blob protocol](https://github.com/milvus-io/milvus-proto/pull/698) · [server proposal](https://github.com/milvus-io/milvus/pull/55556) · [Struct design](20260306-struct.md) · [child projection test](https://github.com/milvus-io/milvus/blob/3e2c51803b3f86634121004e60166633e94f81e0/internal/proxy/dql/translate_output_fields_test.go#L463-L496)

## Public contract

| Question | Decision |
| --- | --- |
| What is a Blob? | An opaque sequence of bytes. The SDK accepts and returns bytes. All byte values survive round trips. |
| Where does MIME type go? | The application can declare a nullable `content_type: VarChar` on the enclosing Struct. It is supplied by the writer. Milvus does not sniff the payload. Different images can have different MIME types. |
| What is `kind`? | With bytes as the only input there is no discriminator to send. If URI input is added, the SDK can expose `bytes` or `uri` as the selected input branch. Internal placement stays private. |
| What can be searched? | Ordinary scalar siblings support their usual filters and indexes. A Blob supports explicit output and null checks. Ordering, equality, scalar indexes and ANN on the bytes are outside this proposal. An embedding is a separately declared vector. |
| How much can a caller read? | A non-null value must satisfy its field's byte limit. Writes also obey request limits. Explicit content reads obey a cumulative response limit and fail explicitly on overflow. |
| When does a read include bytes? | A leaf selection reads only the selected children. Explicitly selecting the parent requests all its children, including content. Wildcard expansion on Blob-enabled schemas omits Blob leaves; explicitly naming a Blob leaf or its parent opts in. |

### One image per product

Proposed schema notation and Python-style calls below illustrate the contract. Bracket paths follow the spelling used for Milvus StructArray child projection. The vector is at the product level, so one hit denotes one product.

```text
products
  id           Int64 primary key
  embedding    FloatVector(dim=2)
  image        Struct, nullable
    content       Blob(max_length=1048576), nullable
    content_type  VarChar(max_length=80), nullable
    filename      VarChar(max_length=256)
    width         Int32
```

```python
client.insert("products", [
    {"id": 41, "embedding": [1.0, 0.0],
     "image": {"content": jpeg_bytes, "content_type": "image/jpeg",
               "filename": "front.jpg", "width": 1920}},
    {"id": 42, "embedding": [0.0, 1.0],
     "image": {"content": png_bytes, "content_type": "image/png",
               "filename": "back.png", "width": 2048}},
])

hits = client.search(
    "products", data=[[0.0, 1.0]], anns_field="embedding", limit=1,
    filter='image[content_type] == "image/jpeg" and image[width] >= 1024',
    output_fields=["image[filename]"],
)
# Hit 41, with image={"filename": "front.jpg"}. 42 is ineligible
# even though its vector matches the query exactly.

rows = client.get("products", ids=[41], output_fields=["image[content]"])
assert rows[0]["image"]["content"] == jpeg_bytes
```

Filtering and projection resolve each path to a stable child field ID. Proxy asks QueryNode for the predicate fields (or their indexes), the vector index and the requested output fields. QueryNode applies the predicate during filtered search and gathers filenames for the winning product IDs. Only the Get requests the content column. The Get uses its own read timestamp by default; readers needing the exact version seen in search must use the same supported snapshot for both requests.

### A gallery per product

The second shape uses the existing public `Array<Struct>` model with a new Blob child. Declare `images: Array<Struct { content, content_type, width, filename }>`. Suppose product A has a 640-pixel JPEG and a 2048-pixel PNG, while product B has one 1920-pixel JPEG.

```text
filter:        MATCH_ANY(images, $[content_type] == "image/jpeg" && $[width] >= 1024)
output_fields: ["images[filename]"]
```

Only B qualifies. Both conditions bind to one element. Projection returns the selected child for **all elements of each winning product**, in stored order. If B also has a thumbnail, its filename is returned too. This is row-level vector search; an API to return only matching gallery items would need an element selection contract. For a full content fetch in this version, request `images[content]` for the product and receive the ordered array subject to the response budget. [Existing match and element-search semantics](20260306-struct.md)

## Design details

### Schema, transport and write path

1. Use existing scalar Blob encoding for a top-level leaf: `ScalarField.bytes_data` with the protocol's validity masks. Add an explicit singular Struct schema node (named children, stable field IDs) and a Struct field-data variant carrying its parent validity and typed child columns. Scope the first container implementation to one level with scalar children. Preserve the existing StructArray schema and message meanings. [Protocol baseline](https://github.com/milvus-io/milvus-proto/blob/f79a0c827065f637108c02c6e5688204973c453c/proto/schema.proto)
2. For a singular Struct, a batch of N rows has N logical positions in every child. Validate required children only under valid parents. A null parent projects to null; a present parent may contain a null Blob; a valid zero-length Blob returns empty bytes. A projected-away child is absent from the result object. Reject unknown child names and malformed masks or counts before appending to the WAL. Bound total encoded input and individual values before copying payload buffers.
3. For a gallery, share one set of element boundaries across siblings. For row lengths `[2, 0, 1]`, offsets are `[0, 2, 2, 3]` and every child has three logical element positions. Persist parent validity separately to distinguish a null gallery from an empty one when nullable. Declare element/child nullability only where the schema and carrier support it; reject unsupported declarations at DDL. The repeated Blob carrier must preserve element boundaries, empty bytes and declared validity. The singular Struct wire message cannot double as an existing StructArray message.
4. A write or full upsert publishes the parent and its children at the same row version. For partial upsert, omitting the parent preserves it, supplying it replaces the entire object, and explicit null clears a nullable parent. For a gallery, replacement preserves the submitted order. Reject child-path mutations on the new singular Struct and mutations targeting a Blob child in the first version. Preserve existing update operations on supported StructArray paths. Replay uses the accepted row values, field IDs and validity; it never resolves an external object in the bytes-only version.

### Storage and query execution

Store separately addressable children under the parent field ID. A singular child uses row ordinals. A gallery child uses the row's offset interval and element ordinal. Both use the parent's MVCC visibility. Keep the parent validity, Blob-child validity and required offsets readable independently from payload pages. For a singular Struct, the effective child validity is parent-valid AND child-valid. A child IS NULL predicate matches both a null parent and a present parent with null content; empty bytes are valid. Plan predicate and output paths before expanding the logical parent. Reconstruct just the requested children with their original names after row selection.

For the initial bounded implementation, use binary Arrow storage and a separately selectable payload column/group. Its pages must be readable independently of metadata pages; place Blob payloads in their own group when a backend reads at group granularity. Growing segments must answer metadata-only requests without materializing or copying Blob buffers into results. For sealed segments, metadata-only search, Get and Query must issue zero payload-page or LOB-object reads. Schema, index and offset reads are still expected.

Milvus Storage V3 already has a field-ID-configured binary LOB writer and a corresponding reader. Its writer walks top-level Arrow fields, and Milvus currently configures the integration via TEXT column settings. A singular Struct implementation can lower its Blob child to an independently addressable binary leaf and wire its ID into the binary path. Gallery element cardinality differs from segment row cardinality. Implement an offset-aware list-of-binary reader/writer or an equivalent element stream before enabling galleries. Verify projection, flush, load, compaction, backup and restore for each supported layout. [Storage writer](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/src/segment/segment_writer.cpp#L311-L328) · [storage reader](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/src/segment/segment_reader.cpp#L298-L335) · [Milvus V3 integration](https://github.com/milvus-io/milvus/blob/3e2c51803b3f86634121004e60166633e94f81e0/internal/storagev2/packed/segment_writer_ffi.go#L47-L63)

Use two phases when ANN output requests Blob content, including through parent expansion. Shards return scores, IDs and internal row-version locators for their candidates; Proxy reduces them to global Top-K. Gather only the winners' projected Blob leaves on their owning nodes under the same read timestamp and pinned segment view. A retry after segment relocation must resolve the same visible row version or fail the request. Batch the gathers by shard and restore final rank and element order. Metadata-only search skips this second phase. Get/Query use their final visible row selection analogously.

Charge the cumulative response budget to the actual output, including all requested rows, fields and array elements. Use available lengths for early rejection and enforce a running limit during fetch/serialization. Losing shard candidates never count against the response limit. Return a resource-limit error for the whole request on overflow; silent truncation would associate incomplete data with a valid product. Propagate cancellation to all outstanding gathers.

### Later extension for external files

A future input union can accept `data: bytes` or `source: {uri, position?, size?}`. The discriminator is derived. Range fields must appear together, the size must be positive and the range must fit the referenced object. A write option selects **ingest** (copy the selected bytes into Milvus-managed storage) or **reference** (retain a caller-maintained object). Keep the user-supplied MIME type on the outer Struct. Lance uses a similar input shape and distinguishes external ownership from managed payloads. [Lance logical values and ownership](https://lance.org/format/table/blob/) · [Lance read APIs](https://lance.org/guide/blob/)

External references need an authorized storage location, tenant-scoped credentials, immutable or version-pinned object identity and explicit missing-object behavior. Backups must distinguish references from captured contents. Ingest must persist managed bytes before publishing a reference and reuse the committed copy on replay. A bounded whole-value Get and a future range/streaming read API need separate budgets. These are prerequisites for enabling URI input; a string in a Blob field today never initiates a fetch.

## Rollout and compatibility

| Stage | Deliverable | Enablement criterion |
| --- | --- | --- |
| 1. Bounded scalar | Top-level bytes through DDL, insert/upsert, WAL, flush/load and explicit Get/Query. Complete SDK and Parquet import parity for supported entry points. | Existing [persistence](https://github.com/milvus-io/milvus/issues/53859), [projection](https://github.com/milvus-io/milvus/issues/53860) and [import](https://github.com/milvus-io/milvus/issues/53861) work passes the corresponding tests below. |
| 2. Singular Struct | Declare one object per row, write it atomically, filter/index scalar siblings and project a subset in Query/Get/Search. | Both growing and sealed execution pass the one-image example and I/O assertions. |
| 3. Gallery | Admit Blob children in supported StructArray schemas and preserve element alignment through import, compaction and retrieval. | Same-element and offset tests pass for each supported backend. |
| 4. External objects | URI input, optional ranges and explicit ownership. | Snapshot, authorization, backup and lifecycle semantics are implemented and tested. |

Gate schema creation on end-to-end capability for the requested stage, including supported readers, writers, storage format and WAL consumers. Older components encountering an unsupported schema must fail explicitly before serving or writing it. During rolling upgrades, enable a stage only after all participating nodes can replay/read it. Keep prior Blob byte encoding and existing StructArray layouts readable. SQL, scalar Blob comparison, automatic media decoding and content-derived embeddings are outside the initial contract.

## Acceptance tests

| Case | Expected observation |
| --- | --- |
| Exact data and nulls | Verify all 256 byte values, embedded NUL, a null parent, null child and empty bytes before and after flush, reload, compaction, backup/restore and import. Check field and batch limits at the boundary and one byte over. A content IS NULL filter matches the two null cases and skips empty bytes without reading payload pages. |
| Filtered ANN | On the two-row fixture above with exact vector search, return 41 and only its filename. Repeat on growing, sealed and mixed segments. Metadata-only Get/Query/Search report zero logical payload bytes materialized and zero sealed payload-page/object reads on a cold cache. |
| Projection and budget | Explicit child returns identical bytes. Explicit parent reconstructs declared children. Wildcard omits Blob leaves. Exceed a limit with several individually valid blobs across shards and verify one explicit error. With two local candidates whose combined sizes exceed the budget, a global limit of one succeeds when the winning row fits; assert zero payload reads for the loser. Cancel an in-flight read and verify outstanding work is released. |
| Gallery alignment | The split-match fixture rejects A. Test empty and nullable galleries according to schema, duplicate filenames, mixed lengths and deleted rows. Verify exact `(PK, element ordinal, payload)` after filtering, compaction and import. |
| Recovery and compatibility | Reject malformed child counts/offsets without partially writing a row. Crash and replay during flush or upsert, then read at a fixed snapshot and verify that filenames and bytes come from the same version. An older reader rejects an unsupported schema; existing StructArray collections still round-trip and previously supported scalar-child updates retain their semantics. |

Before choosing an out-of-line threshold, measure metadata-only ANN latency, explicit payload read latency, bytes read and peak growing-segment memory across representative payload sizes and selectivities. No numeric performance target or storage threshold is assumed by this proposal.
