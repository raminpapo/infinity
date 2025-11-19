# Keywords Index: CMakeLists.txt

**Source:** `benchmark/remote_infinity/CMakeLists.txt`
**Total Keywords:** 90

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

### `Arrow`

```
        Parquet::parquet_static
        Arrow::arrow_static
        ${JEMALLOC_STATIC_LIB}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `absl`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_definitions`

```

# add_definitions(-march=native)
# add_definitions(-msse4.2 -mfma)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_executable`

```
# query benchmark
add_executable(remote_query_benchmark
        remote_query_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `any`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arrow_static`

```
        Parquet::parquet_static
        Arrow::arrow_static
        ${JEMALLOC_STATIC_LIB}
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

### `base`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `benchmark`

```

# query benchmark
add_executable(remote_query_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `benchmark_profiler`

```
        infinity_core
        benchmark_profiler
        sql_parser
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bits`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_BINARY_DIR`

```
target_include_directories(remote_query_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src/network/infinity_thrift")
target_link_directories(remote_query_bench...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network...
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
#         target_compile_options(remote_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
        # thriftnb::thriftnb
        ${STDCXX15EXP_STATIC}
        Parquet::parquet_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compiled`

```
# if (SUPPORT_AVX2 EQUAL 0 OR SUPPORT_AVX512 EQUAL 0)
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(remote_query_be...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Crypto`

```
        OpenSSL::SSL
        OpenSSL::Crypto
        RocksDB::rocksdb
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
add_executable(remote_query_benchmark
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpuinfo`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo
#                 RESULT_VARIABLE SUPPORT_AVX2
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl`

```
target_link_directories(remote_query_benchmark PUBLIC "${CMAKE_BINARY_DIR}/third_party/minio-cpp/")
target_link_directories(remote_query_benchmark PUB...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp`

```
target_link_directories(remote_query_benchmark PUBLIC "${CMAKE_BINARY_DIR}/third_party/minio-cpp/")
target_link_directories(remote_query_benchmark PUB...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp_static`

```
        pugixml::static
        curlpp_static
        unofficial::inih::libinih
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
#         target_compile_options(remote_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
# else()
#         message("Compiled by SSE")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
#         target_compile_options(remote_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-msse4.2 -mfma>)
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

### `fastpfor`

```
        newpfor
        fastpfor
        jma
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `grep`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo
#                 RESULT_VARIABLE SUPPORT_AVX2
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `InfinityService`

```
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_core`

```
        remote_query_benchmark
        infinity_core
        benchmark_profiler
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_thrift`

```
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_types`

```
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/infinity_types.cpp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inih`

```
        curlpp_static
        unofficial::inih::libinih
        unofficial::inih::inireader
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inireader`

```
        unofficial::inih::libinih
        unofficial::inih::inireader
        libcurl_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## J

### `JEMALLOC_STATIC_LIB`

```
        Arrow::arrow_static
        ${JEMALLOC_STATIC_LIB}
        miniocpp.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `jma`

```
        fastpfor
        jma
        opencc
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `lib`

```
target_include_directories(remote_query_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src/network/infinity_thrift")
target_link_directories(remote_query_bench...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl_static`

```
        unofficial::inih::inireader
        libcurl_static
        OpenSSL::SSL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libinih`

```
        curlpp_static
        unofficial::inih::libinih
        unofficial::inih::inireader
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `log`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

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
#         target_compile_options(remote_query_be...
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

### `minio`

```
target_link_directories(remote_query_benchmark PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(remote_query_benchmark PUBLIC "${CMAKE_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `miniocpp`

```
        ${JEMALLOC_STATIC_LIB}
        miniocpp.a
        re2::re2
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

### `network`

```
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `newpfor`

```
        zsv_parser
        newpfor
        fastpfor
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

### `OpenSSL`

```
        libcurl_static
        OpenSSL::SSL
        OpenSSL::Crypto
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `onnxruntime_mlas`

```
        sql_parser
        onnxruntime_mlas
        zsv_parser
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `opencc`

```
        jma
        opencc
        dl
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PCRE2`

```
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
        pugixml::static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```

target_include_directories(remote_query_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_include_directories(remote_query_benchmark PUBLIC "${CMAKE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Parquet`

```
        ${STDCXX15EXP_STATIC}
        Parquet::parquet_static
        Arrow::arrow_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parquet_static`

```
        ${STDCXX15EXP_STATIC}
        Parquet::parquet_static
        Arrow::arrow_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `proc`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo
#                 RESULT_VARIABLE SUPPORT_AVX2
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pugixml`

```
        PCRE2::8BIT
        pugixml::static
        curlpp_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Q

### `query`

```

# query benchmark
add_executable(remote_query_benchmark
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

### `RocksDB`

```
        OpenSSL::Crypto
        RocksDB::rocksdb
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `re2`

```
        miniocpp.a
        re2::re2
        absl::any absl::log absl::base absl::bits
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `remote_query_benchmark`

```
# query benchmark
add_executable(remote_query_benchmark
        remote_query_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `rocksdb`

```
        OpenSSL::Crypto
        RocksDB::rocksdb
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SSE`

```
# else()
#         message("Compiled by SSE")
#         target_compile_options(remote_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-msse4.2 -mfma>...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SSL`

```
        libcurl_static
        OpenSSL::SSL
        OpenSSL::Crypto
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STDCXX15EXP_STATIC`

```
        # thriftnb::thriftnb
        ${STDCXX15EXP_STATIC}
        Parquet::parquet_static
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

### `sql_parser`

```
        benchmark_profiler
        sql_parser
        onnxruntime_mlas
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `static`

```
        ${STDCXX15EXP_STATIC}
        Parquet::parquet_static
        Arrow::arrow_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `target_compile_options`

```
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(remote_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```

target_include_directories(remote_query_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_include_directories(remote_query_benchmark PUBLIC "${CMAKE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_directories`

```
target_include_directories(remote_query_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src/network/infinity_thrift")
target_link_directories(remote_query_bench...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```

target_link_libraries(
        remote_query_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
target_link_directories(remote_query_benchmark PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(remote_query_benchmark PUBLIC "${CMAKE_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `thrift`

```
        remote_query_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `thriftnb`

```
        thrift::thrift
        # thriftnb::thriftnb
        ${STDCXX15EXP_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `unofficial`

```
        curlpp_static
        unofficial::inih::libinih
        unofficial::inih::inireader
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Z

### `zsv_parser`

```
        onnxruntime_mlas
        zsv_parser
        newpfor
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
