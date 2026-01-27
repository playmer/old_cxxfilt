Minimal files from binutils-2.11.94 source drop to compile c++filt on mingw64. Likely further commits will come to compile with msvc. 

```bash
cd libiberty
gcc cplus-dem.c cp-demangle.c safe-ctype.c dyn-string.c xstrdup.c xexit.c -I../include -DHAVE_STDLIB_H -DHAVE_STRING_H -DMAIN -DVERSION="\"1\""
```