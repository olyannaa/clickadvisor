---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"The
topic: the-case-of-the-vanishing-cpu-a-linux-kernel-debugging-story-clickhouse
ch_version_introduced: '100.0'
last_updated: '2026-11-30'
chunk_index: 17
total_chunks_in_doc: 26
---

complexity of debugging such issues, as the same kernel version can behave differently depending on the distribution. Although all major cloud providers open\-source their forks, the kernel usually has patches and may be built with an unusual configuration.

## Understanding page reclaiming in Linux \#

To understand the issue we encountered, it helps to first explain how Linux manages memory and reclaims pages when under pressure. Pages in Linux are organized into Least Recently Used ([LRU](https://en.wikipedia.org/wiki/Cache_replacement_policies#LRU)) lists. There are two kinds of pages that require separate lists: anonymous memory (such as heap and stack memory allocations) and file\-backed memory (page cache, mmap files, binaries). Note that swap is disabled in the ClickHouse Cloud, thus, anonymous memory cannot be reclaimed.

Each type has two LRU lists: ➀ active and ➁ inactive. The reason for having two lists is to track page usage over time efficiently. One key difference between Linux’s memory management and what a non\-kernel developer might expect is how pages are tracked for access. Unlike application\-level caches, where accessing an item could immediately move it to the head of a list, the Linux kernel does not execute code on every memory access. Instead, the processor sets an accessed bit (A bit) in the ➂ Page Table Entry ([PTE](https://en.wikipedia.org/wiki/Page_table#Page_table_entry)) when a page is read or written. Note, this process is handled by the hardware, which sets the access bit when a page is used. Later, the kernel scans memory and clears this bit to track whether the page is accessed again. The kernel can only observe and reset these bits during memory scanning to determine if a page remains in use.

![Blog_VanishingCPUDiagrams_202503_1_FNL.png](/_next/image?url=%2Fuploads%2FBlog_Vanishing_CPU_Diagrams_202503_1_FNL_6b74cf6ea9.png&w=2048&q=75)

If you are interested in looking into the current state of the `cgroup` your process belongs to, here is a command that prints out the contents of all related files (works for `cgroup` v1 only):

```
(cd /sys/fs/cgroup/memory/$(cat /proc/$PODPID/cgroup | grep memory | cut -d : -f 3); tail -n 100 *)
```
Copy command
There are a lot of files describing the state of the memory controller of a `cgroup`. But here are the most interesting ones:
