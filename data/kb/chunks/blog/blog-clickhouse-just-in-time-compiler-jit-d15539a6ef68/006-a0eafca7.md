---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"JIT
topic: jit-in-clickhouse-clickhouse
ch_version_introduced: '10.3'
last_updated: '2026-11-30'
chunk_index: 6
total_chunks_in_doc: 22
---

/// nsw - No Signed Wrap 12 ret i64 %7 13} ``` Copy command We will not use a lot of LLVM IR later in this post, but I highly encourage you to check the LLVM IR documentation.

Now let’s take a look at LLVM high\-level components.

- TargetMachine \- machine target specific information. Allowed CPU instructions, data layout, etc.
- LLVMContext \- context for LLVM global data.
- IRBuilder \- builder for LLVM IR.
- Value \- base class for all computed values (local variables, global variables, function arguments, constants).
- Function \- function container for BasicBlocks.
- BasicBlock \- container for LLVM IR instructions executed sequentially until termination instruction (return, jump).
- Module \- container for IR objects, including functions and global variables. It also stores information about target characteristics.
- PassManager \- module pass manager.
- FunctionPassManager \- function pass manager.
- PassManagerBuilder \- builder for module and function optimization passes, used to populate PassManager and FunctionPassManager.
- ObjectFile \- object file.
- RuntimeDyld \- dynamic linker, takes object file and starts a dynamic linking process, allocates and fills code and data sections, resolves [relocations](https://en.wikipedia.org/wiki/Relocation_(computing)).
- RTDyldMemoryManager \- dynamic linker memory manager. Allocates necessary code and data sections during linking. Owner of memory allocated during linkage.
- JITSymbolResolver \- resolve external symbols during dynamic linking.

Strategy for JIT code compilation using LLVM high\-level components:

1. Create a Module and fill it with Functions. Apply optimizations using PassManagerBuilder, FunctionPassManager, and PassManager.
2. Setup passes in PassManager to emit an ObjectFile from Module using TargetMachine.
3. Create JITSymbolResolver for resolving external symbols, for example `memset`.
4. Create RTDyldMemoryManager for the RuntimeDyld dynamic linker.
5. Resolve [relocations](https://en.wikipedia.org/wiki/Relocation_(computing)) and create necessary code and data sections for ObjectFile using RuntimeDyld dynamic linker.
6. Get function symbols pointers from compiled code using RuntimeDyld dynamic linker.

Our wrapper interface around JIT compilation looks like this:
