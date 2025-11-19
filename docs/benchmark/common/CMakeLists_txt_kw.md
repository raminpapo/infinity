# Keywords Index: CMakeLists.txt

**Source:** `benchmark/common/CMakeLists.txt`
**Total Keywords:** 42

---


## A

### `AVX2`

```
# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
#                 OUTPUT_QUIET  
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AVX512`

```
# execute_process(COMMAND grep -q avx512 /proc/cpuinfo  
# RESULT_VARIABLE SUPPORT_AVX512  
# OUTPUT_QUIET  
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_definitions`

```

# add_definitions(-march=native)
# add_definitions(-msse4.2 -mfma)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```

add_library(benchmark_profiler
        ${profiler_files}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx2`

```
# add_definitions(-msse4.2 -mfma)
# add_definitions(-mavx2 -mf16c -mpopcnt)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx512`

```

# execute_process(COMMAND grep -q avx512 /proc/cpuinfo  
# RESULT_VARIABLE SUPPORT_AVX512  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `benchmark_profiler`

```

add_library(benchmark_profiler
        ${profiler_files}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_CURRENT_SOURCE_DIR`

```
        CONFIGURE_DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_LANGUAGE`

```
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(benchmark_profiler PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIGURE_DEPENDS`

```
        profiler_files
        CONFIGURE_DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(benchmark_profiler PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compiled`

```
# if (SUPPORT_AVX2 EQUAL 0 OR SUPPORT_AVX512 EQUAL 0)
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(benchmark_profi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
        CONFIGURE_DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpuinfo`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `EQUAL`

```

# if (SUPPORT_AVX2 EQUAL 0 OR SUPPORT_AVX512 EQUAL 0)
#         message("Compiled by AVX2 or AVX512")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ERROR_QUIET`

```
#                 OUTPUT_QUIET  
#                 ERROR_QUIET)  

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `else`

```
#         target_compile_options(benchmark_profiler PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
# else()
#         message("Compiled by SSE")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
#         target_compile_options(benchmark_profiler PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-msse4.2 -mfma>)
# endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `execute_process`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `file`

```

file(GLOB_RECURSE
        profiler_files
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GLOB_RECURSE`

```

file(GLOB_RECURSE
        profiler_files
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `grep`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MESSAGE`

```

MESSAGE("${profiler_files}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `march`

```

# add_definitions(-march=native)
# add_definitions(-msse4.2 -mfma)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx2`

```
# add_definitions(-msse4.2 -mfma)
# add_definitions(-mavx2 -mf16c -mpopcnt)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `message`

```
# if (SUPPORT_AVX2 EQUAL 0 OR SUPPORT_AVX512 EQUAL 0)
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(benchmark_profi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mf16c`

```
# add_definitions(-msse4.2 -mfma)
# add_definitions(-mavx2 -mf16c -mpopcnt)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mfma`

```
# add_definitions(-march=native)
# add_definitions(-msse4.2 -mfma)
# add_definitions(-mavx2 -mf16c -mpopcnt)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mpopcnt`

```
# add_definitions(-msse4.2 -mfma)
# add_definitions(-mavx2 -mf16c -mpopcnt)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `msse4`

```
# add_definitions(-march=native)
# add_definitions(-msse4.2 -mfma)
# add_definitions(-mavx2 -mf16c -mpopcnt)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `native`

```

# add_definitions(-march=native)
# add_definitions(-msse4.2 -mfma)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OUTPUT_QUIET`

```
#                 RESULT_VARIABLE SUPPORT_AVX2  
#                 OUTPUT_QUIET  
#                 ERROR_QUIET)  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PUBLIC`

```

target_include_directories(benchmark_profiler PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `proc`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `profiler_files`

```
file(GLOB_RECURSE
        profiler_files
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `RESULT_VARIABLE`

```
# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
#                 OUTPUT_QUIET  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SSE`

```
# else()
#         message("Compiled by SSE")
#         target_compile_options(benchmark_profiler PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-msse4.2 -mfma>)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SUPPORT_AVX2`

```
# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
#                 OUTPUT_QUIET  
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SUPPORT_AVX512`

```
# execute_process(COMMAND grep -q avx512 /proc/cpuinfo  
# RESULT_VARIABLE SUPPORT_AVX512  
# OUTPUT_QUIET  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `target_compile_options`

```
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(benchmark_profiler PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```

target_include_directories(benchmark_profiler PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
