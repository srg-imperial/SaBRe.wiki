* Rename `vx` name space into `sbr`
* Rename library.c into rewriter.c and clean up namespace leftover
* Catch SIGILL in the loader and redirect to the user-defined handler
* If the section table has been stripped, we should look at executable segments instead
* Remove useless, intricate mmap/mremap/munmap of libraries when rewriting
* Add CFI to hand-written ASM files
* Drop vsyscall support
* Drop x86_32 support
* Add support for moving PC-relative instructions