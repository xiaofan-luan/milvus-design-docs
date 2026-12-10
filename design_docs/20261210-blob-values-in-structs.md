# Milvus Blob field design

**Design proposal · 2026-12-10**

**Author:** @xiaofan-luan

A Blob is a sequence of bytes that an application can read back unchanged. A writer can supply the bytes directly or reference a file or byte range in object storage. An enclosing Struct defines application fields such as image content type and filename. A Function can consume a Blob to generate a vector for indexing. Ordinary compaction reuses the generated column and managed content that its output can still address. The interfaces and behavior below are proposed.

## 1. Two input kinds, one field type

| Input kind | Example write | What the row records | Who keeps the content |
| --- | --- | --- | --- |
| `bytes` | `Blob.bytes(jpeg_bytes)` | Milvus accepts the bytes and records their actual length. The engine can store the content inline or in a managed LOB. | Milvus |
| `reference` | `Blob.ref(uri, offset=4096, size=1200)` | An object identity, a fixed version and a byte range. The row persists the reference and leaves the content in place. | External object owner |

**Both kinds use the same field type, `Blob`.** Rows in the same column can use either kind. The SDK derives the kind from the constructor, so callers do not have to supply a separate discriminator. Explicit content reads return bytes for both kinds. Applications can also declare a standalone Blob field.

```text
Blob = NULL | bytes(data) | reference(uri, range?)
range = { offset: UInt64, size: UInt64 }
```

## 2. What a reference stores

A URI on its own selects the whole object. Supply both offset and size to select a slice. Each persisted reference has the following fields.

| Field | Meaning | Example |
| --- | --- | --- |
| `object` | Object location authorized for the collection's tenant. A registered storage-location ID and a relative path can identify the object. | `s3://media/images.tar` |
| `version` | Object version pinned at write time, or an object identity that guarantees immutable content. | Version V7 returned by the object store |
| `offset: UInt64` | Zero-based byte offset measured from the beginning of that object version. | `4096` |
| `size: UInt64` | Logical length of this Blob in bytes. | `1200` |

Suppose an uncompressed `images.tar` contains several JPEGs. A row that references one of them stores `(images.tar, V7, 4096, 1200)`. A reader opens V7 and reads the half-open interval **[4096, 5296)**, which contains the 1,200 bytes at offsets 4,096 through 5,295. Another image in the same archive can use the same object and version with a different range.

- **Whole object.** Write `Blob.ref(uri)`. Registering the reference requires only object metadata to obtain the version and length N, then persists `offset=0, size=N`. An empty file produces `(0, 0)`.
- **Object slice.** Offset and size must appear together. An explicit slice requires `size > 0`. Check the range against the size of the pinned object version and reject integer overflow or out-of-bounds ranges. A field's `max_length` applies both to directly supplied bytes and to the logical length of a reference.
- **Consistency and ownership.** A mutable path must resolve to a fixed version. Reject the write if the writer cannot pin the object, verify its length or obtain access. The WAL records the resolved reference, so replay uses the original version. If that version is subsequently removed, an explicit read fails. Row deletion and garbage collection remove only the reference. Backups retain the reference, and the external owner must retain the referenced version. Choose `bytes` when Milvus needs to keep an independent copy.

## 3. Using Blob with Struct

Each row represents a product. The embedding belongs to the product, and image attributes and content belong to the same `image` object. Bracket paths follow the existing Milvus StructArray child-field syntax. A singular Struct requires new implementation work.

```text
products
  id          Int64 primary key
  embedding   FloatVector
  image       Struct {
                content_type: VarChar,
                filename: VarChar,
                content: Blob(max_length=1048576)
              }
```

```python
# Both rows use the same schema. The writer can supply bytes or a reference.
image_a = {"filename": "front.jpg", "content_type": "image/jpeg",
           "content": Blob.bytes(jpeg_bytes)}
image_b = {"filename": "back.jpg", "content_type": "image/jpeg",
           "content": Blob.ref("s3://media/images.tar", offset=4096, size=1200)}

hits = client.search("products", data=[query_vector], anns_field="embedding",
                     filter='image[content_type] == "image/jpeg"', limit=10,
                     output_fields=["image[filename]"])
rows = client.get("products", ids=[selected_id], output_fields=["image[content]"])
```

- **The results page** requests filenames. Filtering and projection use ordinary scalar child columns. They issue zero reads of image payload pages, managed LOBs or external objects, including zero HEAD requests to external storage. **The detail page** explicitly requests `image[content]` and reads the image bytes. Each request uses its own visible version by default. Use the same supported snapshot for both requests when they must agree.
- **Selecting the parent** `image` returns all children, including content. The wildcard `*` skips Blob leaves. Preserve the distinction between a null parent, a present parent with null content and a valid empty byte sequence. Writing or replacing the whole object publishes every child at the same row version.
- **For a gallery**, declare `images: Array<Struct>`. The child columns share element boundaries and order. When filtering on both MIME type and width, `MATCH_ANY` requires the same image to satisfy both conditions. Projecting `images[filename]` returns filenames for all images in each matching product. Array offsets locate an image in the product's gallery. The reference's byte offset locates that image's contents in a file. These offsets are independent.

## 4. Write, storage and read paths

1. **Protocol.** Bytes-only batches retain `ScalarField.bytes_data` and the existing validity mask. Add a per-value union for batches that contain references or mix both kinds, with the same null semantics. Older clients and nodes can continue to use the existing bytes encoding. Enable a new schema only when the participating nodes and WAL consumers support its required capabilities.
2. **Storage.** Store and project content and attribute columns independently by child field ID. Parent validity, Blob validity and array element boundaries can be read independently of content. Milvus-managed values can reuse the Storage V3 binary LOB reader and writer, whose internal locator can use a file UUID and row ordinal. External references use the object version and byte range defined above. The existing V3 writer traverses top-level Arrow fields and must be wired to Blob leaves. Array support must also preserve element boundaries. [Storage V3 writer](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/src/segment/segment_writer.cpp#L311-L328) · [LOB reference layout](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/include/milvus-storage/lob_column/lob_reference.h#L24-L36)
3. **Reads.** Apply filters during ANN search and merge candidates into the global Top-K. If the request includes Blob content, batch-fetch the winning rows' content at the same snapshot and restore result rank and element order. Count actual content bytes across the final response. Fail the whole request if it exceeds the limit and cancel outstanding reads if the caller cancels. An external slice must resolve to the pinned version and requested range. A read failure must never silently return the latest version, truncated content or NULL.

## 5. Blob as a Function input

The first use case generates an embedding when an image is ingested and searches the vector column at query time. A top-level Blob or a Blob leaf in a singular Struct can serve as input. The following proposed schema uses `ImageEmbedding` as an example function type to implement.

```text
Function encode_image
  type:   ImageEmbedding
  input:  image[content]       # Blob, or use a top-level Blob field
  output: embedding           # Top-level FloatVector(dim=D)
  params: model + revision    # The model must produce D dimensions
```

1. **Schema and execution.** Reuse Function field binding, derived columns and batched execution. DDL binds the input path to a stable leaf field ID and validates the signature, output dimension and provider's binary input support. The existing `TextEmbedding` accepts text. Add a Blob-capable runner. The first image function requires a non-nullable input leaf and, when present, a non-nullable parent. Empty bytes or an undecodable image fail the batch. A per-element StructArray function needs its own output cardinality and alignment rules. Reject an array input to the single-image function in the first version. [Function validation](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/util/function/validator/validator.go#L31-L99) · [Existing text runner](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/util/function/embedding/text_embedding_function.go#L64-L88)
2. **When to read content.** An image function needs payload bytes. For `bytes`, use the bytes already in the input batch. For `reference`, Milvus reads the pinned version and range. The JPEG above supplies exactly its 1,200 bytes to the model. Limit in-flight input by batch and actual byte count and propagate cancellation. A function that needs only the descriptor, such as logical size, reads the recorded `size`. Ordinary attribute queries and ANN with a supplied query vector trigger no image inference. Using an image as the query requires separate support.
3. **When to recompute.** Insert, import and an upsert that supplies the function input use the same signature and model revision. Publish the input and output vector at the same row version. A partial upsert that omits all function inputs retains the previous vector. Replacing the entire `image` supplies the input. A reference-read or model failure prevents publication of a new row version missing its vector. Persist the derived result with the commit and reuse it on recovery of committed writes, flush, load and ordinary compaction. Retrying an uncommitted request can invoke the model again. A model revision change or a historical backfill requires an explicit job with a separate budget and metrics. [Write executor](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/util/function/embedding/function_executor.go#L142-L216) · [Function selection for partial upsert](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/proxy/dml/util_dml.go#L684-L710)

## 6. Reducing Blob I/O during compaction

First determine which rows and elements survive the segment merge. Then handle their content according to its physical placement. Apply the same row mapping to derived columns and copy the stored vectors. Ordinary compaction should issue zero model calls.

| Physical placement | Action for surviving values | Payload I/O |
| --- | --- | --- |
| Inline bytes | Copy inline bytes with the content column in output row and element order. | Part of ordinary column rewriting. No separate LOB object I/O. |
| Milvus-managed LOB | Reuse the two TEXT paths. With `REUSE_ALL`, carry file UUIDs, in-file ordinals and file dependencies into the output. With `REWRITE_ALL`, batch-read live values, write new files and update their locators. | Reuse reads and writes zero bytes of old LOB payload. On rewrite, count actual payload bytes read and written. |
| External reference | Copy the pinned object identity, version, offset and size unchanged. Keep this branch independent even when managed LOBs in the same column require rewriting. | Zero HEAD, GET, PUT or DELETE calls against external objects. Table descriptors still incur read and write costs. |

**When to rewrite managed LOBs.** Follow the decision order for TEXT. L0 delete compaction skips LOB processing. Sorting within the same partition base and eligible one-to-one schema bumps reuse LOBs. Clustering, mix tasks expected to produce multiple outputs, and rewrites whose locators cannot resolve across partition bases require rewriting. An ordinary single-output mix computes `hole_ratio = 1 − Σ valid records / Σ total file records` per field, counting each file once in the denominator. Reuse below the configured threshold and rewrite at or above it. The current TEXT default is 0.30. This estimate counts records, so a large image and a small image each count once. Start with the same policy for Blob and use measured byte volumes to decide whether a byte-based policy is warranted. [TEXT compaction policy](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/compaction/lob_compaction.go#L42-L192) · [Storage V3 rewrite path](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/src/segment/segment_writer.cpp#L117-L140)

**Example.** In a single-output mix compaction within one partition, one field’s managed files contain 1,000 records. If the manifest estimates 900 valid records, the hole ratio is 10%. At the default threshold, compaction carries over the locators. With 600 valid records, the hole ratio rises to 40% and compaction rewrites surviving managed values. In either case, it copies references for external images in the same batch, with zero external image downloads or embedding recomputations.

**Publication and garbage collection.** Register every retained managed LOB file dependency in the output manifest before publishing the output segment. For a StructArray, record dependencies for surviving child elements and preserve row boundaries and element order. Count child elements independently of parent rows. Keep TEXT's mandatory rewrite for multiple outputs until per-output dependency accounting is proven correct. GC handles Milvus-managed files only. Delete a file only after confirming no live segment or protected snapshot references it and the safety window has elapsed. Skip deletion if reference scanning fails. The hole ratio selects a compaction strategy and cannot authorize deletion. [TEXT LOB GC](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/datacoord/gc/lob.go#L141-L230)

## 7. Design choices informed by Spiral and Lance

| System | Relevant behavior | Milvus choice |
| --- | --- | --- |
| Spiral | Provides `inline(bytes)` and `external(uri, offset?, size?)` constructors and fetches content on demand. The Blob can also carry a MIME type and other attributes. | Adopt the two input forms. Keep MIME type and filename on the enclosing Struct for ordinary filtering and projection. [Spiral Blob API](https://docs.spiraldb.com/docs/reference/spql/blobs-and-io#spqlblobexternal) |
| Lance Blob v2 | Accepts bytes or a URI. A slice supplies both `position` and `size`. On disk it defines six physical kinds: Inline, Packed, Dedicated, External, Managed and ManagedWithBase. | Adopt the paired `offset + size` rule. Expose two input kinds so Milvus can evolve the physical layout independently. [Lance Blob v2](https://lance.org/format/table/blob/#descriptor-kinds) |

## 8. Implementation and acceptance

As of December 10, 2026, the protocol change assigning `Blob = 32` has merged and the server PR is under development. The existing public Struct model is `Array<Struct>`. The stages below describe proposed deliverables. [Protocol PR](https://github.com/milvus-io/milvus-proto/pull/698) · [Server PR](https://github.com/milvus-io/milvus/pull/55556) · [Struct design](https://github.com/milvus-io/milvus/blob/master/docs/design-docs/design_docs/20260306-struct.md)

| Stage | Acceptance criteria |
| --- | --- |
| 1. Top-level Blob with bytes input | Arbitrary bytes, NULL and empty bytes survive writes, WAL replay, flush/load, compaction, Get and import unchanged. Verify both write and response limits. [Persistence](https://github.com/milvus-io/milvus/issues/53859) · [Reads](https://github.com/milvus-io/milvus/issues/53860) · [Import](https://github.com/milvus-io/milvus/issues/53861) |
| 2. Blob as a Struct child | Verify singular Struct and StructArray independently. A cold-cache filename-only query reads zero payloads. The parent and children share a row version. Each gallery element retains the same primary key, ordinal and bytes after reload and compaction. |
| 3. Reference input | Test whole objects, empty objects, slices, out-of-bounds ranges, unauthorized access, missing versions and mixed batches for top-level Blob and every supported Struct shape. Attribute queries issue zero external I/O. Global Top-K fetches content only for winners. |
| 4. Blob Function | Write the same image once as bytes and once as a pinned slice. Use a deterministic test model to verify identical input bytes, output vectors and dimensions on insert, upsert and import. Inject reference-read and model failures, cancellation and replay after commit. Verify that the row and vector remain consistent. |
| 5. Blob compaction | Use a column mixing inline values, managed LOBs and external references. Cover reuse, mandatory rewrite, deletes, segment splitting and retention of an old snapshot. Assert zero managed LOB payload reads and writes on reuse, zero external object requests on both paths and zero model calls during ordinary compaction. Compare primary keys, array ordinals, content digests and derived vectors element by element. |

Compare with the TEXT reuse path using the same surviving rows, file layout and deletion pattern. Also measure Blob datasets with mixed sizes and deletes concentrated on large values. Report descriptor bytes read and written, managed payload bytes read and written, external request count, model call count, elapsed time and peak memory separately. The zero-call requirements are testable design criteria. Overall performance requires measurements on the implementation.
