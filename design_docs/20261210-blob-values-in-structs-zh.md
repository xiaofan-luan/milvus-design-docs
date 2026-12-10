# Milvus Blob 字段设计

**设计草案 · 2026-12-10**

Blob 表示一段可以原样读回的字节。写入时可以直接交付字节，也可以引用对象存储中的文件或文件片段。图片类型、文件名等业务属性由外层 Struct 定义。Function 可以消费 Blob 生成索引所需的向量；普通 compaction 复用已经生成的列和仍可寻址的托管内容。以下接口和行为均为提案。

## 1. 两种 kind，一个字段类型

| 用户侧 kind | 写入示例 | 这一行记录什么 | 谁保管内容 |
| --- | --- | --- | --- |
| `bytes` | `Blob.bytes(jpeg_bytes)` | Milvus 接收字节并记录实际长度；引擎可将内容内联或放入托管 LOB | Milvus |
| `reference` | `Blob.ref(uri, offset=4096, size=1200)` | 对象标识、固定版本及字节范围；持久化引用，内容留在原处 | 外部对象所有者 |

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

- **整个文件**：写入 `Blob.ref(uri)`。登记引用只需读取对象元信息，取得版本和长度 N，落盘为 `offset=0, size=N`。空文件可得到 `(0, 0)`。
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

## 5. Blob 作为 Function 输入

首个用例是**图片入库时生成向量，检索时直接搜索向量列**。顶层 Blob 或单值 Struct 的 Blob 叶子都能作为输入。下面是拟议的 schema 配置；`ImageEmbedding` 是待实现的示例函数类型。

```text
Function encode_image
  type:   ImageEmbedding
  input:  image[content]       # Blob；也可以是顶层 Blob 字段
  output: embedding           # 顶层 FloatVector(dim=D)
  params: model + revision    # 模型输出维度必须是 D
```

1. **建表与执行。** 复用 Function 的字段绑定、派生列和批执行流程。DDL 把路径绑定到稳定的叶子字段 ID，验证签名、输出维度和 provider 的二进制输入能力。现有 `TextEmbedding` 只处理文本，新增支持 Blob 的 runner。首版图片函数要求父对象与输入叶子都声明为非空，空字节或无法解码的图片使该批失败。StructArray 的逐元素函数须另定输出基数及元素对齐语义，首版拒绝把数组直接绑定给单图函数。[Function 校验](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/util/function/validator/validator.go#L31-L99) · [现有文本 runner](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/util/function/embedding/text_embedding_function.go#L64-L88)
2. **何时取字节。** 图片函数需要内容。`bytes` 直接用本批次的字节；`reference` 由 Milvus 按固定版本和范围读取。例如上一节的 JPEG 只读取那 1200 字节，再交给模型。所需输入按批次和实际字节数限流，传播取消。只依赖描述符的函数（例如取逻辑大小）只读已保存的 `size`。普通属性查询及使用已有查询向量的 ANN 均不触发图片推理；以图片作为查询输入需要单独支持。
3. **何时重算。** insert、import 和提供了函数输入的 upsert 走同一签名和模型版本，输入与输出向量在同一行版本下可见。部分 upsert 省略所有函数输入时沿用原向量；替换整个 `image` 视为提供了输入。读取引用或模型失败时，不发布缺少向量的新行版本。提交记录同时保存派生结果，恢复已提交写入、flush、load 和普通 compaction 直接使用该结果。未提交的请求重试可能再次调用模型。更换模型版本或给历史行补向量走显式回填，单独预算和观测。[写入执行器](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/util/function/embedding/function_executor.go#L142-L216) · [部分 upsert 的函数选择](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/proxy/dml/util_dml.go#L684-L710)

## 6. Compaction 如何减少 Blob I/O

合并 Segment 时先确定保留哪些行和元素，再按**物理存放方式**处理各自的内容。对已有派生列沿用同一行映射，复制已生成的向量，普通 compaction 的模型调用数应为零。

| 存放方式 | Compaction 对保留值做什么 | 内容 I/O |
| --- | --- | --- |
| 内联 bytes | 随内容列复制内联字节，按输出行和元素顺序排列。 | 计入普通列重写；无单独 LOB 对象 I/O。 |
| Milvus 托管 LOB | 复用 TEXT 的两条路径。`REUSE_ALL` 将文件 UUID、文件内序号及依赖文件记入输出；`REWRITE_ALL` 批量读取存活值，写入新文件并更新定位符。 | 复用时旧 LOB 内容读写均为零；重写时统计实际读取、写入的字节。 |
| 外部 reference | 原样复制已固定的对象标识、版本、offset 和 size。即使同一列里的托管 LOB 需要重写，外部引用也走独立分支。 | 外部对象 HEAD、GET、PUT、DELETE 均为零。表内描述符仍有读写成本。 |

**何时重写托管 LOB。** 沿用 TEXT 的决策顺序。L0 删除合并跳过 LOB；同一分区基址的排序、可复用的一对一 schema bump 走复用；聚类、预计多输出的 mix，以及定位符无法跨分区基址解析的重写任务走重写。普通单输出 mix 按字段计算 `hole_ratio = 1 − Σ有效记录数 / Σ文件总记录数`，总记录数按文件去重。低于配置阈值时复用，达到阈值时重写，当前 TEXT 默认值为 0.30。它是基于记录数的估算，大图小图各算一条；Blob 第一版先复用该策略，再用实测字节评估是否需要按字节决策。[TEXT 决策实现](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/compaction/lob_compaction.go#L42-L192) · [Storage V3 重写路径](https://github.com/milvus-io/milvus-storage/blob/92654d74baa2c69c85bca4dd68e7a1db6766bf80/cpp/src/segment/segment_writer.cpp#L117-L140)

**例子。** 一次同分区、单输出的 mix 合并中，某字段的托管文件共 1,000 条记录，manifest 估计 900 条有效。空洞率为 10%，沿用默认阈值时只搬定位符。若仅 600 条有效，空洞率为 40%，重写存活的托管值。同批的外部图片只复制引用，两种情况下都不下载图片、不重算 embedding。

**发布与回收。** 输出 manifest 必须先登记每个保留的托管 LOB 文件依赖，再发布输出 Segment。对 StructArray 按存活的子元素登记依赖，保留行边界和元素顺序；不能用父行数替代子元素数。多输出场景保留 TEXT 的强制重写限制，直至能证明每个输出的依赖统计正确。GC 只处理 Milvus 管理的文件，须确认活动 Segment 和受保护快照均不再引用、并经过安全窗口；引用扫描失败时跳过删除。hole ratio 只用于选择策略，不能作为删除文件的依据。[TEXT 的 LOB GC](https://github.com/milvus-io/milvus/blob/6ca464a996d161409111e845ef95961e4391cda1/internal/datacoord/gc/lob.go#L141-L230)

## 7. Spiral 与 Lance 的取舍

| 参考 | 采用的做法 | Milvus 的具体选择 |
| --- | --- | --- |
| Spiral | 提供 `inline(bytes)` 和 `external(uri, offset?, size?)` 两种构造方式，按需 fetch 内容；Blob 也可携带 MIME 等属性。 | 沿用两种写入形式。MIME、文件名放在外层 Struct，可直接过滤和投影。[Spiral Blob API](https://docs.spiraldb.com/docs/reference/spql/blobs-and-io#spqlblobexternal) |
| Lance Blob v2 | 输入是 bytes 或 URI；引用片段时成对提供 `position` 和 `size`。落盘另有六种物理 kind：Inline、Packed、Dedicated、External、Managed、ManagedWithBase。 | 采用成对的 `offset + size`。用户接口保留两种输入 kind，Milvus 可独立演进物理布局。[Lance Blob v2](https://lance.org/format/table/blob/#descriptor-kinds) |

## 8. 实施与验收

截至 2026-12-10，`Blob = 32` 已合入协议，服务端 PR 仍在开发。已有 Struct 支持的公开形态是 `Array<Struct>`。下列步骤是设计目标。[协议 PR](https://github.com/milvus-io/milvus-proto/pull/698) · [服务端 PR](https://github.com/milvus-io/milvus/pull/55556) · [Struct 设计](https://github.com/milvus-io/milvus/blob/master/docs/design-docs/design_docs/20260306-struct.md)

| 交付步骤 | 验收条件 |
| --- | --- |
| ① 顶层 Blob 的 bytes 分支 | 任意字节、NULL 和空字节串经写入、WAL 重放、flush/load、compaction、Get 和导入后原样保留；验证写入与响应上限。[持久化](https://github.com/milvus-io/milvus/issues/53859) · [读取](https://github.com/milvus-io/milvus/issues/53860) · [导入](https://github.com/milvus-io/milvus/issues/53861) |
| ② Struct 的 Blob 子字段 | 分别验收单值 Struct 和 StructArray。只查文件名时冷缓存下内容零读取；父子字段版本一致；数组在重载、压实后仍保持主键、元素序号和字节一一对应。 |
| ③ reference 分支 | 顶层及已支持的 Struct 形态均通过整对象、空对象、切片、越界、越权、版本丢失和混合批次测试；查询属性零外部 I/O；全局 Top-K 只拉取最终命中的内容。 |
| ④ Blob Function | 同一图片以 bytes 和固定版本切片分别写入，使用确定性测试模型验证输入字节、结果向量及维度一致；insert/upsert/import 都覆盖。模拟引用失败、模型失败、取消以及提交后重放，校验行与向量的一致性。 |
| ⑤ Blob compaction | 用混合内联、托管和外部引用的同一列覆盖复用、强制重写、删除、Segment 拆分与保留旧快照。断言复用时托管 LOB 内容读写为零、两条路径外部对象请求为零、普通 compaction 模型调用为零；校验主键、数组序号、内容摘要与派生向量逐项一致。 |

用相同的存活行、文件布局和删除模式对照 TEXT 复用路径；另测混合大小、大值集中删除的 Blob 数据。分别报告描述符读写字节、托管内容读写字节、外部请求数、模型调用数、耗时和峰值内存。上述零调用是可验证的设计要求，整体性能仍需实现后测量。
