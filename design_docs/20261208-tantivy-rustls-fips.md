# Rustls FIPS for the Milvus text analyzer

- Created 2026-12-08
- Status: Draft
- Component: Index and text analysis
- This extends the [analyzer TLS build option requested in #54807](https://github.com/milvus-io/milvus/issues/54807) and [implemented in #54808](https://github.com/milvus-io/milvus/pull/54808). The [FIPS build discussion](https://github.com/milvus-io/milvus/issues/55082) and [OpenSSL proposal for the same clients](https://github.com/milvus-io/milvus/issues/55490) provide additional context.

## Scope

Milvus builds its Tantivy binding as a Rust static library and links it into the native core library. Two runtime operations open network connections in the analyzer. A gRPC tokenizer dials its configured endpoint through tonic. When a Lindera dictionary is missing locally, the analyzer can fetch an archive through reqwest. Deployments that use either operation should be able to keep it enabled in a Linux FIPS build.

## Configuration

| Build | Remote analyzer TLS | Runtime behavior |
|---|---|---|
| Ordinary | ON | Existing HTTPS client behavior. |
| FIPS | ON | HTTPS with the Rustls FIPS provider in both clients. Plaintext gRPC endpoints and HTTP dictionary downloads or redirects are rejected. |
| Either | OFF | Offline dictionaries and existing TLS-disabled tokenizer behavior. |

Use the existing build settings `MILVUS_FIPS_ENABLED=ON` and `TANTIVY_ANALYZER_REMOTE_TLS=ON`. Application certificate trust, hostname checks and the tokenizer's optional client credentials retain their existing interfaces.

## Provider and archive verification

The FIPS Cargo profile enables Rustls's FIPS feature and links its AWS-LC provider to the 4.0.0 static cryptographic module specified by CMVP certificate #5596. The native build authenticates the source archive and uses the module's prescribed build procedure. Separate consumer link names allow native OpenSSL and Rust TLS to coexist. The core link checks that the module's consumer symbols are private. Certificate applicability requires confirming this link procedure and the target operating environment against the Security Policy. [AWS-LC Security Policy](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5596.pdf)

Before opening either client, initialize the provider once for Tantivy's copy of Rustls. Check the module version, FIPS mode and the client configuration's FIPS status. A conflicting earlier installation stops client creation. Rustls enforces Extended Master Secret on TLS 1.2 in this profile. The downloader verifies a pinned SHA-256 for each supported dictionary archive. The ordinary build retains its existing archive checks. [Rustls FIPS integration](https://docs.rs/rustls/latest/rustls/manual/_06_fips/index.html)

## Validation and boundaries

Exercise the actual gRPC and HTTP clients with trusted TLS peers. Check TLS 1.2 with and without Extended Master Secret, TLS 1.3, hostname validation, untrusted certificates, plaintext requests and digest mismatches. Reconfigure the same build tree across FIPS, ordinary and offline builds. Verify that the production FIPS dependency graph selects the intended provider on each target architecture.

The milvus-storage bridge has a separate Cargo manifest, lockfile and Rustls instance. Its native storage writers and the separately deployed Talon worker require independent acceptance. Built-in file-format readers usually obtain object bytes through a C++ filesystem. Optional embedded dictionaries may have their own Cargo build-time downloads; use prebuilt or preseeded dictionaries when the build environment also has network restrictions. [Storage #853](https://github.com/milvus-io/milvus-storage/pull/853)
