_File names and paths may vary depending on the environment. The following has been tested under Debian Buster with glibc 2.25._
1. Install debugging symbols for `libc`:
```
# apt install libc6-dbg
```
    1. Or for Ubuntu:
```
apt install glibc-source
```
2. Get `libc` sources:
    1. If necessary, enable source repositories by uncommenting the `deb-src` lines in `/etc/apt/sources.list`
    2. Install the sources:
```
# cd /usr/src && apt source libc6
```
3. Find the file containing the symbols for `ld.so`:
```
$ gdb /lib64/ld-linux-x86-64.so.2
Reading symbols from /usr/lib/debug/.build-id/96/0b130afb79f35905edd2f1f7ecea58c99da3ad.debug
```
4. Launch SaBRe under GDB and look for `ld.so` in process mappings once it's been loaded:
```
$ gdb --args ./loader/run plugins/vstrace/libvstrace.so -- /bin/ls
[...]
(gdb) b loader.c:171 
(gdb) r
(gdb) info proc map
          Start Addr           End Addr       Size     Offset objfile
      0x7fffef979000     0x7fffef97b000     0x2000        0x0 
      0x7fffef97b000     0x7fffef97c000     0x1000        0x0 
      0x7fffef97c000     0x7fffef99e000    0x22000     0x1000 /lib/x86_64-linux-gnu/ld-2.25.so
      0x7fffef99e000     0x7fffefb9d000   0x1ff000    0x23000 /lib/x86_64-linux-gnu/ld-2.25.so
      0x7fffefb9d000     0x7fffefb9f000     0x2000    0x22000 /lib/x86_64-linux-gnu/ld-2.25.so
[...]
```
What we want is the start address of the mapping right before the first `ld`, i.e. `0x7fffef97b000`. This address is the actual start of the `ld` file. Its first 4096 bytes are anonymous (empty `objfile` column) because of the use of `mremap` in the rewriting process.

5. Get the offset of the text section:
```
$ objdump -hw /lib/x86_64-linux-gnu/ld-2.25.so | grep text | awk '{print $6}'
00000aa0
```
6. Compute the real load address of the text section: `0x7fffef97b000 + 0xaa0 = 0x7fffef97baa0`

7. Instruct GDB where to find symbols and source files:
```
(gdb) add-symbol-file /usr/lib/debug/.build-id/96/0b130afb79f35905edd2f1f7ecea58c99da3ad.debug 0x7fffef97baa0
(gdb) dir /usr/src/glibc-2.25/elf
```