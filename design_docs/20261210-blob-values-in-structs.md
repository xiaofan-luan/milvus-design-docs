# Milvus Blob field design

**Design proposal · 2026-12-10**

**Author:** @xiaofan-luan

A Blob is a sequence of bytes that an application can read back unchanged. A writer can supply the bytes directly or reference a file or byte range in object storage. An enclosing Struct defines application fields such as image content type and filename. The interfaces and behavior below are proposed.

## 1. Two input kinds, one field type

| Input kind | Example write | What the row records | Who keeps the content |
| --- | --- | --- | --- |
| `bytes` | `Blob.bytes(jpeg_bytes)` | Milvus accepts the bytes and records their actual length. The engine can store the content inline or in a managed LOB. | Milvus |
| `reference` | `Blob.ref(uri, offset=4096, size=1200)` | An object identity, a fixed version and a byte range. Committing the row does not copy the contents of the object. | External object owner |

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

- **Whole object.** Write `Blob.ref(uri)`. The writer reads object metadata to obtain the version and length N, then persists `offset=0, size=N`. An empty file produces `(0, 0)`.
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

## 5. Design choices informed by Spiral and Lance

| System | Relevant behavior | Milvus choice |
| --- | --- | --- |
| Spiral | Provides `inline(bytes)` and `external(uri, offset?, size?)` constructors and fetches content on demand. The Blob can also carry a MIME type and other attributes. | Adopt the two input forms. Keep MIME type and filename on the enclosing Struct for ordinary filtering and projection. [Spiral Blob API](https://docs.spiraldb.com/docs/reference/spql/blobs-and-io#spqlblobexternal) |
| Lance Blob v2 | Accepts bytes or a URI. A slice supplies both `position` and `size`. On disk it defines six physical kinds: Inline, Packed, Dedicated, External, Managed and ManagedWithBase. | Adopt the paired `offset + size` rule. Expose two input kinds so Milvus can evolve the physical layout independently. [Lance Blob v2](https://lance.org/format/table/blob/#descriptor-kinds) |

## 6. Implementation and acceptance

As of December 10, 2026, the protocol change assigning `Blob = 32` has merged and the server PR is under development. The existing public Struct model is `Array<Struct>`. The stages below describe proposed deliverables. [Protocol PR](https://github.com/milvus-io/milvus-proto/pull/698) · [Server PR](https://github.com/milvus-io/milvus/pull/55556) · [Struct design](https://github.com/milvus-io/milvus/blob/master/docs/design-docs/design_docs/20260306-struct.md)

| Stage | Acceptance criteria |
| --- | --- |
| 1. Top-level Blob with bytes input | Arbitrary bytes, NULL and empty bytes survive writes, WAL replay, flush/load, compaction, Get and import unchanged. Verify both write and response limits. [Persistence](https://github.com/milvus-io/milvus/issues/53859) · [Reads](https://github.com/milvus-io/milvus/issues/53860) · [Import](https://github.com/milvus-io/milvus/issues/53861) |
| 2. Blob as a Struct child | Verify singular Struct and StructArray independently. A cold-cache filename-only query reads zero payloads. The parent and children share a row version. Each gallery element retains the same primary key, ordinal and bytes after reload and compaction. |
| 3. Reference input | Test whole objects, empty objects, slices, out-of-bounds ranges, unauthorized access, missing versions and mixed batches for top-level Blob and every supported Struct shape. Attribute queries issue zero external I/O. Global Top-K fetches content only for winners. |
