---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"A
topic: a-year-of-rust-in-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 5
total_chunks_in_doc: 11
---

Hudi. However, these implementations were sketchy, with many corner cases unsupported, and they are not particularly pleasant to write (no C\+\+ engineer can be excited by the task of "read this JSON file and follow the spec precisely").

Here is the area where the increasing popularity of Rust showed in the best way. Recently, Databricks created the [official library for Delta Lake](https://github.com/delta-io/delta-kernel-rs) in Rust, and we used it, replacing our old C\+\+ code. See the [presentation from Oussama Saoudi](https://www.youtube.com/live/1XnA9_s5YOM?si=YIgOs84TiP9RmfvC&t=2115), Software Engineer at Databricks at our release call. We also improved the quality of the library for everyone, as we found and [fixed a bug](https://github.com/delta-io/delta-kernel-rs/pull/656) and [added a feature](https://github.com/delta-io/delta-kernel-rs/pull/659). It was [the most complex and the most real integration](https://github.com/ClickHouse/ClickHouse/pull/74884) of Rust into ClickHouse. So let's review what problems we had to solve...

## Problems \#

## Supply chain \#

The initial integration of Rust was [downloading libraries from the Internet](https://github.com/ClickHouse/ClickHouse/issues/61741) during the build, by running cargo. But our build must be hermetic and [reproducible](https://reproducible-builds.org/). It must work without internet access, and it should not depend on 3rd\-party services, as it could be a supply\-chain problem. Also, we should build everything from the source code \- no binary blobs in the repository.

This problem was solved initially by [suggesting a way to disable Rust](https://github.com/ClickHouse/ClickHouse/pull/61938), then by [stashing dependencies in the docker image](https://github.com/ClickHouse/ClickHouse/pull/52395), and finally, by [vendoring all dependencies](https://github.com/ClickHouse/ClickHouse/pull/62297), although it was [not final](https://github.com/ClickHouse/ClickHouse/pull/77695).

## Complex wrappers \#

Rust is a memory\-safe programming language, but to the surprise of our contributors, the first attempt to add Rust code often leads to a [segmentation fault](https://github.com/ClickHouse/ClickHouse/pull/57876). This is because the interop between Rust and C\+\+ requires writing the wrappers, and it has to be done with extra care to not mess up with things like who owns the memory, and in which order it is deallocated. It's not enough to be a Rust engineer to be able to do it properly. Thankfully, we use fuzzing in the CI system, and these types of errors are found before the merge.

## Panic \#

![Okay, Panic](/_next/image?url=%2Fuploads%2FOK_panic_c1e0d20a65.gif&w=1080&q=75)
(Airplane!, Paramount Pictures, 1980\)
