* Catch SIGILL in the loader and redirect to the user-defined handler
* If the section table has been stripped, we should look at executable segments instead
* Remove useless, intricate mmap/mremap/munmap of libraries when rewriting
* Add support for moving PC-relative instructions