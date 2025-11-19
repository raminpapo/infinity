# Keywords Index: CMakeLists.txt

**Source:** `benchmark/local_infinity/CMakeLists.txt`
**Total Keywords:** 106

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

### `add_dependencies`

```
)
add_dependencies(knn_import_benchmark miniocpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_executable`

```
# infinity benchmark
add_executable(infinity_benchmark
        infinity_benchmark.cpp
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
# infinity benchmark
add_executable(infinity_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `benchmark_profiler`

```
target_link_libraries(infinity_benchmark
        benchmark_profiler
        infinity_core
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bits`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bmp_benchmark`

```

add_executable(bmp_benchmark
        ./sparse/bmp_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CLI11`

```
        nlohmann_json::nlohmann_json
        CLI11::CLI11
        magic_enum::magic_enum
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_BINARY_DIR`

```

target_link_directories(infinity_benchmark PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(infinity_benchmark PUBLIC "${CMAKE_BINARY_DIR}/t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```

target_include_directories(infinity_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(infinity_benchmark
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
#         target_compile_options(infinity_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
        RocksDB::rocksdb
        ${STDCXX15EXP_STATIC}
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compiled`

```
# if (SUPPORT_AVX2 EQUAL 0 OR SUPPORT_AVX512 EQUAL 0)
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(infinity_benchm...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Crypto`

```
        OpenSSL::SSL
        OpenSSL::Crypto
        re2::re2
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `core`

```
        benchmark_profiler
        infinity_core
        sql_parser
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
add_executable(infinity_benchmark
        infinity_benchmark.cpp
)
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
        pugixml::static
        curlpp_static
        unofficial::inih::libinih
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp`

```
        pugixml::static
        curlpp_static
        unofficial::inih::libinih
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
#         target_compile_options(knn_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native)
# else()
#         message("Compiled by SSE")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
#         target_compile_options(knn_query_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-msse4.2 -mfma>)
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

### `fulltext`

```
# ########################################
# fulltext
# import benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fulltext_benchmark`

```
# import benchmark
add_executable(fulltext_benchmark
        ./fulltext/fulltext_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `grep`

```

# execute_process(COMMAND grep -q avx2 /proc/cpuinfo  
#                 RESULT_VARIABLE SUPPORT_AVX2  
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `hnsw_benchmark`

```

add_executable(hnsw_benchmark
        ./knn/hnsw_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `import`

```
# knn
# import benchmark
add_executable(knn_import_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity`

```
# infinity benchmark
add_executable(infinity_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_benchmark`

```
# infinity benchmark
add_executable(infinity_benchmark
        infinity_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_core`

```
        benchmark_profiler
        infinity_core
        sql_parser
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


## K

### `knn`

```
# ########################################
# knn
# import benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `knn_import_benchmark`

```
# import benchmark
add_executable(knn_import_benchmark
        ./knn/knn_import_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `knn_query_benchmark`

```
# query benchmark
add_executable(knn_query_benchmark
        ./knn/knn_query_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `lib`

```
target_include_directories(infinity_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(infinity_benchmark
        benchmark_profiler
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl_static`

```
        unofficial::inih::inireader
        libcurl_static
        OpenSSL::SSL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libevent`

```
        # thriftnb::thriftnb
        libevent::core
        oatpp::oatpp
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

### `magic_enum`

```
        CLI11::CLI11
        magic_enum::magic_enum
        roaring::roaring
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
#         target_compile_options(infinity_benchm...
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
        ${JEMALLOC_STATIC_LIB}
        miniocpp.a
        pugixml::static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `miniocpp`

```
        ${JEMALLOC_STATIC_LIB}
        miniocpp.a
        pugixml::static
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

### `newpfor`

```
        zsv_parser
        newpfor
        fastpfor
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nlohmann_json`

```
        simdjson::simdjson
        nlohmann_json::nlohmann_json
        CLI11::CLI11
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

### `oatpp`

```
        libevent::core
        oatpp::oatpp
        Parquet::parquet_static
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
        RocksDB::rocksdb
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```

target_include_directories(infinity_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(infinity_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Parquet`

```
        oatpp::oatpp
        Parquet::parquet_static
        Arrow::arrow_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parquet_static`

```
        oatpp::oatpp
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
        miniocpp.a
        pugixml::static
        curlpp_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Q

### `query`

```

# query benchmark
add_executable(knn_query_benchmark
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
        PCRE2::8BIT
        RocksDB::rocksdb
        ${STDCXX15EXP_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `re2`

```
        OpenSSL::Crypto
        re2::re2
        absl::any absl::log absl::base absl::bits
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `roaring`

```
        magic_enum::magic_enum
        roaring::roaring
        ${STDCXX15EXP_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `rocksdb`

```
        PCRE2::8BIT
        RocksDB::rocksdb
        ${STDCXX15EXP_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SSE`

```
# else()
#         message("Compiled by SSE")
#         target_compile_options(infinity_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-msse4.2 -mfma>)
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
        RocksDB::rocksdb
        ${STDCXX15EXP_STATIC}
)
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

### `simdjson`

```
        RocksDB::rocksdb
        simdjson::simdjson
        nlohmann_json::nlohmann_json
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sparse`

```
# ########################################
add_executable(sparse_benchmark
        ./sparse/sparse_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sparse_benchmark`

```
# ########################################
add_executable(sparse_benchmark
        ./sparse/sparse_benchmark.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sql_parser`

```
        infinity_core
        sql_parser
        onnxruntime_mlas
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```

target_include_directories(infinity_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(infinity_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `static`

```
        oatpp::oatpp
        Parquet::parquet_static
        Arrow::arrow_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `target_compile_options`

```
#         message("Compiled by AVX2 or AVX512")
#         target_compile_options(infinity_benchmark PUBLIC $<$<COMPILE_LANGUAGE:CXX>:-march=native>)
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```

target_include_directories(infinity_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(infinity_benchmark
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_directories`

```

target_link_directories(infinity_benchmark PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(infinity_benchmark PUBLIC "${CMAKE_BINARY_DIR}/t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```
target_include_directories(infinity_benchmark PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(infinity_benchmark
        benchmark_profiler
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
target_link_directories(infinity_benchmark PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(infinity_benchmark PUBLIC "${CMAKE_BINARY_DIR}/th...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `thrift`

```
        dl
        thrift::thrift
        # thriftnb::thriftnb
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `thriftnb`

```
        thrift::thrift
        # thriftnb::thriftnb
        libevent::core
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
