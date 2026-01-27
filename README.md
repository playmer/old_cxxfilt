Minimal files from binutils-2.11.94 source drop to compile c++filt on mingw64. This is intended for PS2 debug symbol decoding, so hardcoded changes will come for the sake of that and not needing the full build system from binutils. Likely further commits will come to compile with msvc. 

```bash
cd libiberty
gcc cplus-dem.c cp-demangle.c safe-ctype.c dyn-string.c xstrdup.c xexit.c -I../include -DHAVE_STDLIB_H -DHAVE_STRING_H -DMAIN -DVERSION="\"1\""
```