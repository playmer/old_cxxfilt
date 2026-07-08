cmake_minimum_required(VERSION 3.21 )

project(cxxfilt LANGUAGES C)

add_executable(cxxfilt)

target_compile_definitions(cxxfilt PRIVATE -DHAVE_STDLIB_H -DHAVE_STRING_H -DMAIN -DVERSION="1")

target_include_directories(cxxfilt PUBLIC include)

if(WIN32)
    target_include_directories(cxxfilt PUBLIC include/win)
endif()

target_sources(cxxfilt
PUBLIC
    libiberty/cplus-dem.c
    libiberty/cp-demangle.c
    libiberty/safe-ctype.c
    libiberty/dyn-string.c
    libiberty/xstrdup.c
    libiberty/xexit.c
    include/demangle.h
    include/dyn-string.h
    include/libiberty.h
    include/safe-ctype.h
    include/ansidecl.h
)