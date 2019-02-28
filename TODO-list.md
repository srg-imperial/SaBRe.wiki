* If the section table has been stripped, we should look at executable segments instead
* Remove useless, intricate mmap/mremap/munmap of libraries when rewriting
* Replace custom ELF loader with call to dlmopen() for PIEs