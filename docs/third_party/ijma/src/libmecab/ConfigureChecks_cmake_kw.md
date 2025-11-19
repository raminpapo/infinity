# Keywords Index: ConfigureChecks.cmake

**Source:** `third_party/ijma/src/libmecab/ConfigureChecks.cmake`
**Total Keywords:** 95

---


## A

### `add_definitions`

```
# preprocessor definitions
add_definitions(-DDIC_VERSION=102)
add_definitions(-DICONV_CONST=)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## C

### `CHECK_FUNCTION_EXISTS`

```
INCLUDE (CheckFunctionExists)
# usage: CHECK_FUNCTION_EXISTS (<function> <RESULT_VARIABLE> )
INCLUDE (CheckLibraryExists)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CHECK_INCLUDE_FILES`

```
INCLUDE (CheckIncludeFiles)
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
INCLUDE (CheckFunctionExists)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CHECK_LIBRARY_EXISTS`

```
INCLUDE (CheckLibraryExists)
# usage: CHECK_LIBRARY_EXISTS (<library> <function> <location> <RESULT_VARIABLE> )

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CMAKE_CURRENT_BINARY_DIR`

```
# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CONFIGURE_FILE`

```
# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CheckFunctionExists`

```
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
INCLUDE (CheckFunctionExists)
# usage: CHECK_FUNCTION_EXISTS (<function> <RESULT_VARIABLE> ...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CheckIncludeFiles`

```
# include modules
INCLUDE (CheckIncludeFiles)
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `CheckLibraryExists`

```
# usage: CHECK_FUNCTION_EXISTS (<function> <RESULT_VARIABLE> )
INCLUDE (CheckLibraryExists)
# usage: CHECK_LIBRARY_EXISTS (<library> <function> <locat...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `check`

```

# check variables
CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `code`

```

# libiconv is ported into ijma code
add_definitions(-DHAVE_ICONV=1)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `config`

```

# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `ctype`

```
CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
CHECK_INCLUDE_FILES (ctype.h HAVE_CTYPE_H)
CHECK_INCLUDE_FILES (dirent.h HAVE_DIRENT_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## D

### `DDIC_VERSION`

```
# preprocessor definitions
add_definitions(-DDIC_VERSION=102)
add_definitions(-DICONV_CONST=)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `DDLL_EXPORT`

```
IF (WIN32)
    add_definitions(-DDLL_EXPORT)
ENDIF (WIN32)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `DHAVE_ICONV`

```
# libiconv is ported into ijma code
add_definitions(-DHAVE_ICONV=1)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `DICONV_CONST`

```
add_definitions(-DDIC_VERSION=102)
add_definitions(-DICONV_CONST=)
add_definitions(-DPACKAGE="mecab")
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `DPACKAGE`

```
add_definitions(-DICONV_CONST=)
add_definitions(-DPACKAGE="mecab")
add_definitions(-DVERSION="0.98pre3")
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `DVERSION`

```
add_definitions(-DPACKAGE="mecab")
add_definitions(-DVERSION="0.98pre3")

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `definitions`

```

# preprocessor definitions
add_definitions(-DDIC_VERSION=102)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `dirent`

```
CHECK_INCLUDE_FILES (ctype.h HAVE_CTYPE_H)
CHECK_INCLUDE_FILES (dirent.h HAVE_DIRENT_H)
CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `dlfcn`

```
CHECK_INCLUDE_FILES (dirent.h HAVE_DIRENT_H)
CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)
#CHECK_INCLUDE_FILES (iconv.h HAVE_ICONV)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## E

### `ENDIF`

```
    add_definitions(-DDLL_EXPORT)
ENDIF (WIN32)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## F

### `fcntl`

```
# check variables
CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
CHECK_INCLUDE_FILES (ctype.h HAVE_CTYPE_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `function`

```
INCLUDE (CheckFunctionExists)
# usage: CHECK_FUNCTION_EXISTS (<function> <RESULT_VARIABLE> )
INCLUDE (CheckLibraryExists)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## G

### `generate`

```

# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `getenv`

```
#CHECK_INCLUDE_FILES (iconv.h HAVE_ICONV)
CHECK_FUNCTION_EXISTS (getenv HAVE_GETENV)
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `getpagesize`

```
CHECK_FUNCTION_EXISTS (getenv HAVE_GETENV)
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## H

### `HAVE_CTYPE_H`

```
CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
CHECK_INCLUDE_FILES (ctype.h HAVE_CTYPE_H)
CHECK_INCLUDE_FILES (dirent.h HAVE_DIRENT_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_DIRENT_H`

```
CHECK_INCLUDE_FILES (ctype.h HAVE_CTYPE_H)
CHECK_INCLUDE_FILES (dirent.h HAVE_DIRENT_H)
CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_DLFCN_H`

```
CHECK_INCLUDE_FILES (dirent.h HAVE_DIRENT_H)
CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)
#CHECK_INCLUDE_FILES (iconv.h HAVE_ICONV)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_FCNTL_H`

```
# check variables
CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
CHECK_INCLUDE_FILES (ctype.h HAVE_CTYPE_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_GETENV`

```
#CHECK_INCLUDE_FILES (iconv.h HAVE_ICONV)
CHECK_FUNCTION_EXISTS (getenv HAVE_GETENV)
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_GETPAGESIZE`

```
CHECK_FUNCTION_EXISTS (getenv HAVE_GETENV)
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_ICONV`

```
CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)
#CHECK_INCLUDE_FILES (iconv.h HAVE_ICONV)
CHECK_FUNCTION_EXISTS (getenv HAVE_GETENV)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_INTTYPES_H`

```
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
CHECK_INCLUDE_FILES (io.h HAVE_IO_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_IO_H`

```
CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
CHECK_INCLUDE_FILES (io.h HAVE_IO_H)
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_LIBICONV`

```
CHECK_INCLUDE_FILES (io.h HAVE_IO_H)
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_j...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_LIBPTHREAD`

```
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPT...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_MEMORY_H`

```
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPTHREAD)
CHECK_INCLUDE_FILES (memory.h HAVE_MEMORY_H)
CHECK_...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_MMAP`

```
CHECK_INCLUDE_FILES (memory.h HAVE_MEMORY_H)
CHECK_FUNCTION_EXISTS (mmap HAVE_MMAP)
CHECK_FUNCTION_EXISTS (opendir HAVE_OPENDIR)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_OPENDIR`

```
CHECK_FUNCTION_EXISTS (mmap HAVE_MMAP)
CHECK_FUNCTION_EXISTS (opendir HAVE_OPENDIR)
CHECK_INCLUDE_FILES (pthread.h HAVE_PTHREAD_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_PTHREAD_H`

```
CHECK_FUNCTION_EXISTS (opendir HAVE_OPENDIR)
CHECK_INCLUDE_FILES (pthread.h HAVE_PTHREAD_H)
CHECK_FUNCTION_EXISTS (setjmp HAVE_SETJMP)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_SETJMP`

```
CHECK_INCLUDE_FILES (pthread.h HAVE_PTHREAD_H)
CHECK_FUNCTION_EXISTS (setjmp HAVE_SETJMP)
CHECK_INCLUDE_FILES (setjmp.h HAVE_SETJMP_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_SETJMP_H`

```
CHECK_FUNCTION_EXISTS (setjmp HAVE_SETJMP)
CHECK_INCLUDE_FILES (setjmp.h HAVE_SETJMP_H)
CHECK_INCLUDE_FILES (stdint.h HAVE_STDINT_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_STDINT_H`

```
CHECK_INCLUDE_FILES (setjmp.h HAVE_SETJMP_H)
CHECK_INCLUDE_FILES (stdint.h HAVE_STDINT_H)
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_STDLIB_H`

```
CHECK_INCLUDE_FILES (stdint.h HAVE_STDINT_H)
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_STRINGS_H`

```
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_STRING_H`

```
CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
CHECK_INCLUDE_FILES (sys/mman.h HAVE_SYS_MMAN_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_SYS_MMAN_H`

```
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
CHECK_INCLUDE_FILES (sys/mman.h HAVE_SYS_MMAN_H)
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_SYS_STAT_H`

```
CHECK_INCLUDE_FILES (sys/mman.h HAVE_SYS_MMAN_H)
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
CHECK_INCLUDE_FILES (sys/times.h HAVE_SYS_TIMES_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_SYS_TIMES_H`

```
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
CHECK_INCLUDE_FILES (sys/times.h HAVE_SYS_TIMES_H)
CHECK_INCLUDE_FILES (sys/types.h HAVE_SYS_TYPES_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_SYS_TYPES_H`

```
CHECK_INCLUDE_FILES (sys/times.h HAVE_SYS_TIMES_H)
CHECK_INCLUDE_FILES (sys/types.h HAVE_SYS_TYPES_H)
CHECK_INCLUDE_FILES (unistd.h HAVE_UNISTD_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_UNISTD_H`

```
CHECK_INCLUDE_FILES (sys/types.h HAVE_SYS_TYPES_H)
CHECK_INCLUDE_FILES (unistd.h HAVE_UNISTD_H)
#CHECK_INCLUDE_FILES (windows.h HAVE_WINDOWS_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `HAVE_WINDOWS_H`

```
CHECK_INCLUDE_FILES (unistd.h HAVE_UNISTD_H)
#CHECK_INCLUDE_FILES (windows.h HAVE_WINDOWS_H)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `header`

```
INCLUDE (CheckIncludeFiles)
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
INCLUDE (CheckFunctionExists)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## I

### `INCLUDE`

```
# include modules
INCLUDE (CheckIncludeFiles)
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `iconv`

```
CHECK_INCLUDE_FILES (dlfcn.h HAVE_DLFCN_H)
#CHECK_INCLUDE_FILES (iconv.h HAVE_ICONV)
CHECK_FUNCTION_EXISTS (getenv HAVE_GETENV)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `iconv_open`

```
CHECK_INCLUDE_FILES (io.h HAVE_IO_H)
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_j...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `ijma`

```

# libiconv is ported into ijma code
add_definitions(-DHAVE_ICONV=1)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `include`

```
# include modules
INCLUDE (CheckIncludeFiles)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `into`

```

# libiconv is ported into ijma code
add_definitions(-DHAVE_ICONV=1)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `inttypes`

```
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
CHECK_INCLUDE_FILES (io.h HAVE_IO_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## L

### `libiconv`

```

# libiconv is ported into ijma code
add_definitions(-DHAVE_ICONV=1)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `libmecab`

```
# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `library`

```
INCLUDE (CheckLibraryExists)
# usage: CHECK_LIBRARY_EXISTS (<library> <function> <location> <RESULT_VARIABLE> )

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `location`

```
INCLUDE (CheckLibraryExists)
# usage: CHECK_LIBRARY_EXISTS (<library> <function> <location> <RESULT_VARIABLE> )

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## M

### `mecab`

```
# generate config.h
CONFIGURE_FILE(${CMAKE_CURRENT_SOURCE_DIR}/libmecab/config.h.in ${CMAKE_CURRENT_BINARY_DIR}/config.h)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `memory`

```
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPTHREAD)
CHECK_INCLUDE_FILES (memory.h HAVE_MEMORY_H)
CHECK_...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `mman`

```
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
CHECK_INCLUDE_FILES (sys/mman.h HAVE_SYS_MMAN_H)
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `mmap`

```
CHECK_INCLUDE_FILES (memory.h HAVE_MEMORY_H)
CHECK_FUNCTION_EXISTS (mmap HAVE_MMAP)
CHECK_FUNCTION_EXISTS (opendir HAVE_OPENDIR)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `modules`

```
# include modules
INCLUDE (CheckIncludeFiles)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## O

### `opendir`

```
CHECK_FUNCTION_EXISTS (mmap HAVE_MMAP)
CHECK_FUNCTION_EXISTS (opendir HAVE_OPENDIR)
CHECK_INCLUDE_FILES (pthread.h HAVE_PTHREAD_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## P

### `ported`

```

# libiconv is ported into ijma code
add_definitions(-DHAVE_ICONV=1)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `preprocessor`

```

# preprocessor definitions
add_definitions(-DDIC_VERSION=102)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `pthread`

```
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPT...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `pthread_create`

```
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPT...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `pthread_join`

```
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPT...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `pthread_mutex_lock`

```
#CHECK_LIBRARY_EXISTS (iconv iconv_open "" HAVE_LIBICONV)
CHECK_LIBRARY_EXISTS (pthread "pthread_create;pthread_join;pthread_mutex_lock" "" HAVE_LIBPT...
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## R

### `RESULT_VARIABLE`

```
INCLUDE (CheckIncludeFiles)
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
INCLUDE (CheckFunctionExists)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## S

### `setjmp`

```
CHECK_INCLUDE_FILES (pthread.h HAVE_PTHREAD_H)
CHECK_FUNCTION_EXISTS (setjmp HAVE_SETJMP)
CHECK_INCLUDE_FILES (setjmp.h HAVE_SETJMP_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `stat`

```
CHECK_INCLUDE_FILES (sys/mman.h HAVE_SYS_MMAN_H)
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
CHECK_INCLUDE_FILES (sys/times.h HAVE_SYS_TIMES_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `stdint`

```
CHECK_INCLUDE_FILES (setjmp.h HAVE_SETJMP_H)
CHECK_INCLUDE_FILES (stdint.h HAVE_STDINT_H)
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `stdlib`

```
CHECK_INCLUDE_FILES (stdint.h HAVE_STDINT_H)
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `string`

```
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `strings`

```
CHECK_INCLUDE_FILES (stdlib.h HAVE_STDLIB_H)
CHECK_INCLUDE_FILES (strings.h HAVE_STRINGS_H)
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `sys`

```
CHECK_INCLUDE_FILES (string.h HAVE_STRING_H)
CHECK_INCLUDE_FILES (sys/mman.h HAVE_SYS_MMAN_H)
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## T

### `times`

```
CHECK_INCLUDE_FILES (sys/stat.h HAVE_SYS_STAT_H)
CHECK_INCLUDE_FILES (sys/times.h HAVE_SYS_TIMES_H)
CHECK_INCLUDE_FILES (sys/types.h HAVE_SYS_TYPES_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `types`

```
CHECK_FUNCTION_EXISTS (getpagesize HAVE_GETPAGESIZE)
CHECK_INCLUDE_FILES (inttypes.h HAVE_INTTYPES_H)
CHECK_INCLUDE_FILES (io.h HAVE_IO_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## U

### `unistd`

```
CHECK_INCLUDE_FILES (sys/types.h HAVE_SYS_TYPES_H)
CHECK_INCLUDE_FILES (unistd.h HAVE_UNISTD_H)
#CHECK_INCLUDE_FILES (windows.h HAVE_WINDOWS_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `usage`

```
INCLUDE (CheckIncludeFiles)
# usage: CHECK_INCLUDE_FILES (<header> <RESULT_VARIABLE> )
INCLUDE (CheckFunctionExists)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## V

### `variables`

```

# check variables
CHECK_INCLUDE_FILES (fcntl.h HAVE_FCNTL_H)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


## W

### `WIN32`

```

IF (WIN32)
    add_definitions(-DDLL_EXPORT)
```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)

### `windows`

```
CHECK_INCLUDE_FILES (unistd.h HAVE_UNISTD_H)
#CHECK_INCLUDE_FILES (windows.h HAVE_WINDOWS_H)

```

[↑ Back to docs](ConfigureChecks_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
