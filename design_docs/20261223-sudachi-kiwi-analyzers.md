# MEP: Sudachi and Kiwi tokenizers for Milvus

- **Created:** 2026-12-23
- **Status:** Draft
- **Component:** Text analysis, BM25, text indexes
- **Tracking issue:** [milvus-io/milvus#57360](https://github.com/milvus-io/milvus/issues/57360)

## Summary

Add two opt-in tokenizers to the existing analyzer JSON. Sudachi.rs provides
Japanese segmentation and normalization. Kiwi provides Korean morphological
analysis. Both work behind the existing analyzer ABI. There is no new RPC,
schema field, index format, service, or automatic language selector.

## Motivation

A dictionary's best segmentation for indexing an entity can differ from the
best one for finding its components. Japanese queries for a verb should find
inflected forms. Korean queries should be able to omit particles without
discarding a meaning-bearing prefix. Existing configurations must continue to
produce the tokens on which their indexes depend.

## Public interfaces

Use a string for the defaults, or use a tokenizer object in a custom analyzer.

```json
{"tokenizer":{"type":"sudachi","mode":"A","form":"normalized","filter_pos":true}}
```

- Modes A, B and C choose progressively coarser segmentation. With the pinned
  Core dictionary, 選挙管理委員会 yields 選挙 / 管理 / 委員 / 会 in A,
  選挙 / 管理 / 委員会 in B, and one term in C.
- The default normalized form applies NFKC and lowercase to Sudachi's normalized
  form. For example, 歩いた contributes 歩く. Use `"form":"surface"` for
  original text. `filter_pos` defaults to true, dropping auxiliary verbs,
  particles, conjunctions, interjections and symbols.

```json
{"tokenizer":{"type":"kiwi","filter_pos":true},"filter":["lowercase"]}
```

Kiwi returns morphological forms. The default POS filter drops endings,
particles and most symbol tags, retaining SL, SH, SN and the XPN prefix.
For example, 서울에서 사과를 먹었다 contributes 서울 / 사과 / 먹. Lowercase
in the example is an ordinary downstream Milvus filter, useful for Latin
words in Korean text. Kiwi receives the original string, without implicit
NFKC. Setting `filter_pos` to false on either tokenizer keeps function words
and punctuation. Whitespace is omitted. The tokenizer object accepts no
model paths, dictionary overrides, URLs or plugin settings.

## Design details

1. The binding validates the options and opens the operator-installed resources
   when building an analyzer. An analyzer clone shares the immutable model.
   The cache holds one verified installation per backend per process. Failures
   are not cached. No model or dictionary is downloaded during validation,
   query, replay or indexing.
2. Sudachi uses the embedded configuration and a verified owned dictionary
   snapshot. Kiwi uses the versioned C API loaded from the absolute path in the
   process environment. The library must remain installed at a trusted location.
   The wrapper owns the library, model and per-call results, checks the runtime
   version, and translates UTF-16 offsets to UTF-8 byte boundaries. Interior
   NULs are separators for Kiwi. Overlapping offsets and elided, zero-width
   morphemes can occur. A position is independent of a byte offset.
3. Both tokenizers emit unit position lengths. Filtered particles and other
   linguistic tokens leave position gaps. Dropped punctuation and spaces do
   not. Input normalization expansions may share a source span. An outer
   mapping char filter remaps offsets to the original string once. Very long
   text is analyzed in bounded chunks. A forced split can change segmentation
   near the boundary. Kiwi's byte budget also accounts for the postings limit.
4. An inference failure must never be committed as an empty document. Tantivy
   has an infallible tokenizer trait. The adapter performs analysis when opening
   a stream. The binding's `try_token_stream` checks the thread-local error
   immediately, before returning a stream to the caller. Char filters and
   language identification construct nested streams synchronously. Future
   filters that open a child stream lazily must preserve this invariant.
5. A text writer using either tokenizer, including through a nested analyzer,
   analyzes each text value synchronously and queues a pre-tokenized document
   only after the whole row succeeds. V5 and V7 preserve token offsets and
   positions. This can increase writer CPU time and queued memory. Other text
   analyzers keep their existing worker-side path. The C entry point, term,
   fuzzy, minimum-match and phrase queries and the slop utility check errors.
   Unknown options are invalid arguments. Missing or incompatible system
   resources are deployment errors. No fallback to a different linguistic
   analyzer is allowed when resources fail to initialize.

## Deployment and compatibility

The source pins [Sudachi.rs v0.7.0](https://github.com/WorksApplications/sudachi.rs/tree/v0.7.0).
Provision the relevant assets on **every** participant that constructs an
analyzer, including recovery, indexing and standby clusters. The following
is an example for a Linux image with an explicitly configured resource root.
The script arguments are operator paths, never schema parameters.

```sh
# Set function.analyzer.local_resource_path to this value in milvus.yaml.
DICT_ROOT=/var/lib/milvus/analyzer
LIB_DIR=/opt/milvus/kiwi
scripts/prepare_sudachi.sh "$DICT_ROOT"
scripts/prepare_kiwi.sh "$DICT_ROOT" "$LIB_DIR"
# Apply in the service's deployment environment before starting Milvus.
export MILVUS_KIWI_LIBRARY="$LIB_DIR/libkiwi.so.0.26.0"
```

For an offline installation supply the wheel as the second Sudachi argument
and a directory containing the six pinned archives as the third Kiwi
argument. On macOS use `libkiwi.0.26.0.dylib`. Run the installers during
image preparation. Ship the resulting directories read-only. The Kiwi
library directory must not be writable by tenants or file-resource uploads.
The Kiwi installer needs a library directory that supports hard links.
Each script refuses to overwrite an installation. After an interrupted
install check for a partially published pair and provision into clean paths.

| Dependency | Path or requirement | Distribution |
| --- | --- | --- |
| [SudachiDict Core](https://github.com/WorksApplications/SudachiDict#licenses) | `sudachi/20261015/system.dic` under the root, about 193 MiB | Apache-2.0, retain attribution and dictionary notices |
| [Kiwi v0.26.0](https://github.com/bab2min/Kiwi/tree/v0.26.0) | Shared library and `kiwi/0.26.0/` CoNGram model, about 121 MiB model files | Apache-2.0, preserve [third-party notices](https://github.com/bab2min/Kiwi/blob/v0.26.0/NOTICE), including Eigen MPL-2.0 and its source availability requirements |

These are pinned system assets like the Lindera installation, independent of
request-supplied resource files and their upload limits. If the resource
root is unset in yaml, Milvus derives it from `localStorage.path/analyzer`.
The current logical names must retain their dictionary and ABI semantics.
An incompatible upgrade requires new versioned semantics and reindexing.
The analyzer JSON follows normal collection DDL and WAL replication.
Provisioning assets is cluster-local. CDC does not transfer the models.
Upgrade and provision all participants before using either name. Older
binaries cannot serve a schema using an unknown tokenizer. Before rollback,
move traffic back to a compatible schema. Rebuild text and BM25 data when
changing tokenization. Existing analyzers and their stored data do not need
migration.

## Test plan

Use the resource root and `MILVUS_KIWI_LIBRARY` from the deployment example.
After the usual protobuf bootstrap, run the following from the Milvus root.

```sh
export MILVUS_TEST_MORPHOLOGY_ROOT="$DICT_ROOT"
export SUDACHI_TEST_DICT_DIR="$DICT_ROOT/sudachi/20261015"
export MILVUS_KIWI_TEST_MODEL="$DICT_ROOT/kiwi/0.26.0"
cd internal/core/thirdparty/tantivy/tantivy-binding
cargo +1.89 test --locked --lib -- --include-ignored --test-threads=1 sudachi_tokenizer kiwi_tokenizer morphology_tests
cargo +1.89 test --locked --lib --no-default-features --features analyzer-offline -- --include-ignored --test-threads=1 sudachi_tokenizer kiwi_tokenizer morphology_tests
```

Tests cover strict parameters, missing and corrupt assets, raw and normalized
text, emoji, input expansion, long tokens, failure propagation, cloning,
the native token view, nested language selection and V5/V7 index reopen.
Before release also exercise server-side RunAnalyzer, BM25 insert and search,
text and phrase filters, highlighting, rolling upgrades, failover, and
concurrent throughput and memory on release images.

## Alternatives

Charabia uses Lindera for Japanese and Korean. It does not provide these
morphological backends. A separate design could add script-aware routing,
language hints and non-overlapping dictionary-based splits. The two new
tokenizers work independently of that routing decision.
