# Milvus Blob 字段设计

**设计草案 · 2026-12-10**

Blob 表示一段可以原样读回的字节。写入时可以直接交付字节，也可以引用对象存储中的文件或文件片段。图片类型、文件名等业务属性由外层 Struct 定义。以下接口和行为均为提案。

## 1. 两种 kind，一个字段类型

| 用户侧 kind | 写入示例 | 这一行记录什么 | 谁保管内容 |
| --- | --- | --- | --- |
| `bytes` | `Blob.bytes(jpeg_bytes)` | Milvus 接收字节并记录实际长度；引擎可将内容内联或放入托管 LOB | Milvus |
| `reference` | `Blob.ref(uri, offset=4096, size=1200)` | 对象标识、固定版本及字节范围；提交时不复制对象内容 | 外部对象所有者 |

**字段类型只有一个，即 `Blob`。** 同一列可以混写这两种值。SDK 从构造方法得出 kind，无需再传一个可能填错的字符串。显式读取 Blob 内容时，两种值都返回 bytes。独立使用 Blob 时，无需声明 Struct。

```text
Blob = NULL | bytes(data) | reference(uri, range?)
range = { offset: UInt64, size: UInt64 }
```

## 2. Reference 如何落盘

调用方可以只传 URI 表示整个对象，也可以同时给出 offset 和 size 表示切片。下表展示拟议的**每个引用值的持久化字段**。

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `object` | 经集合所属租户授权的对象位置，可用已注册的存储位置 ID 加相对路径表示 | `s3://media/images.tar` |
| `version` | 写入时固定的对象版本，或能保证内容不可变的对象标识 | 对象存储返回的版本 V7 |
| `offset: UInt64` | 从该版本对象开头算起的字节偏移，从 0 开始 | `4096` |
| `size: UInt64` | 这个 Blob 的逻辑字节数 | `1200` |

假设未压缩的 `images.tar` 含多张 JPEG。要取其中一张，行里保存 `(images.tar, V7, 4096, 1200)`。读取时打开 V7，读取半开区间 **[4096, 5296)**，也就是偏移 4096 到 5295 的 1200 个字节。同一对象的另一张图可以使用相同的对象标识和版本，保存不同的范围。

- **整个文件**：写入 `Blob.ref(uri)`。写入端只读对象元信息，取得版本和长度 N，落盘为 `offset=0, size=N`。空文件可得到 `(0, 0)`。
- **文件切片**：offset 和 size 必须成对出现，显式切片要求 `size > 0`。按固定版本的对象长度验证边界，拒绝整数溢出和越界。相同的字段 `max_length` 同时约束直接字节数和引用的逻辑长度。
- **一致性与所有权**：可变路径必须能固定到具体版本。无法固定、无法验证长度或没有访问权时拒绝写入。WAL 记录已解析的引用；重放不重新选择最新版本。后续原对象版本被删除时，显式读取报错。Milvus 删除行或做 GC 时只清理引用。备份保存引用，外部版本须由所有者保留；需要由 Milvus 独立保管的内容使用 `bytes`。

## 3. Blob 与 Struct 如何一起用

一行存一件商品，向量属于商品，图片属性和内容属于同一个 `image`。下面的方括号路径沿用 Milvus 的 StructArray 子字段写法；单值 Struct 的支持需要新增实现。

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
# 两行使用相同的 schema。写入 bytes 或 reference 都可以。
image_a = {"filename": "front.jpg", "content_type": "image/jpeg",
           "content": Blob.bytes(jpeg_bytes)}
image_b = {"filename": "back.jpg", "content_type": "image/jpeg",
           "content": Blob.ref("s3://media/images.tar", offset=4096, size=1200)}

hits = client.search("products", data=[query_vector], anns_field="embedding",
                     filter='image[content_type] == "image/jpeg"', limit=10,
                     output_fields=["image[filename]"])
rows = client.get("products", ids=[selected_id], output_fields=["image[content]"])
```

- **列表页**只请求文件名。过滤和投影走普通标量子列，读取图片内容页、托管 LOB 和外部对象的次数均为零，也无需向外部存储发 HEAD 请求。**详情页**显式请求 `image[content]`，才读取图片字节。默认两次请求各取自己的可见版本；要求完全一致时使用同一受支持快照。
- **选择父字段** `image` 会返回全部子字段，包括内容。通配符 `*` 跳过 Blob 叶子。父对象为 NULL、父对象存在但 content 为 NULL、content 为有效的空字节串，三者都要保留。整对象写入和替换时，子字段共享一个行版本。
- **每件商品多张图**时使用 `images: Array<Struct>`。各子列共享元素边界和顺序。若在元素上同时过滤 MIME 和宽度，`MATCH_ANY` 要求同一张图满足两个条件；投影 `images[filename]` 仍返回该商品所有图片的文件名。数组元素偏移负责定位“哪一张图”，reference 的字节偏移负责定位“文件的哪一段”，两者独立。

## 4. 写入、存储与读取

1. **协议。** 纯 bytes 批次沿用 `ScalarField.bytes_data` 和有效位。为含引用或混合输入的批次增加逐值联合分支，并沿用空值语义。旧客户端和节点仍可使用原有字节编码；启用新 schema 前，相关节点和 WAL 消费者必须支持相应能力。
2. **存储。** 按子字段 ID 独立存放并投影内容列和属性列。父级、Blob 的有效位及数组元素边界可以单独读取。Milvus 托管内容可以复用 Storage V3 的二进制 LOB 读写能力；其内部定位可使用文件 UUID 和行序号。只有外部引用采用上节的对象版本和字节范围。现有 V3 写入器遍历顶层 Arrow 字段，需要接入 Blob 叶子；数组场景还需保留元素边界。[Storage V3 写入器](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/src/segment/segment_writer.cpp#L311-L328) · [LOB 引用结构](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/include/milvus-storage/lob_column/lob_reference.h#L24-L36)
3. **读取。** ANN 先做过滤并归并出全局 Top-K。若要求返回 Blob，按同一快照批量取回最终命中行的内容，并恢复排名和元素顺序。按最终响应累计内容的实际字节数；超限则整次请求报错，取消请求则停止尚未完成的读取。读取外部切片时使用固定版本及对应的范围，禁止静默读回最新版本、截短结果或改填 NULL。

## 5. Spiral 与 Lance 的取舍

| 参考 | 采用的做法 | Milvus 的具体选择 |
| --- | --- | --- |
| Spiral | 提供 `inline(bytes)` 和 `external(uri, offset?, size?)` 两种构造方式，按需 fetch 内容；Blob 也可携带 MIME 等属性。 | 沿用两种写入形式。MIME、文件名放在外层 Struct，可直接过滤和投影。[Spiral Blob API](https://docs.spiraldb.com/docs/reference/spql/blobs-and-io#spqlblobexternal) |
| Lance Blob v2 | 输入是 bytes 或 URI；引用片段时成对提供 `position` 和 `size`。落盘另有六种物理 kind：Inline、Packed、Dedicated、External、Managed、ManagedWithBase。 | 采用成对的 `offset + size`。用户接口保留两种输入 kind，Milvus 可独立演进物理布局。[Lance Blob v2](https://lance.org/format/table/blob/#descriptor-kinds) |

## 6. 实施与验收

截至 2026-12-10，`Blob = 32` 已合入协议，服务端 PR 仍在开发。已有 Struct 支持的公开形态是 `Array<Struct>`。下列步骤是设计目标。[协议 PR](https://github.com/milvus-io/milvus-proto/pull/698) · [服务端 PR](https://github.com/milvus-io/milvus/pull/55556) · [Struct 设计](https://github.com/milvus-io/milvus/blob/master/docs/design-docs/design_docs/20260306-struct.md)

| 交付步骤 | 验收条件 |
| --- | --- |
| ① 顶层 Blob 的 bytes 分支 | 任意字节、NULL 和空字节串经写入、WAL 重放、flush/load、compaction、Get 和导入后原样保留；验证写入与响应上限。[持久化](https://github.com/milvus-io/milvus/issues/53859) · [读取](https://github.com/milvus-io/milvus/issues/53860) · [导入](https://github.com/milvus-io/milvus/issues/53861) |
| ② Struct 的 Blob 子字段 | 分别验收单值 Struct 和 StructArray。只查文件名时冷缓存下内容零读取；父子字段版本一致；数组在重载、压实后仍保持主键、元素序号和字节一一对应。 |
| ③ reference 分支 | 顶层及已支持的 Struct 形态均通过整对象、空对象、切片、越界、越权、版本丢失和混合批次测试；查询属性零外部 I/O；全局 Top-K 只拉取最终命中的内容。 |
