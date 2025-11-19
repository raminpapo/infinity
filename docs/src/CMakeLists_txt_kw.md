# Keywords Index: CMakeLists.txt

**Source:** `src/CMakeLists.txt`
**Total Keywords:** 238

---


## A

### `ARCH_AARCH64`

```

#if (ARCH_AARCH64)
#    set(SSE2NEON_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/sse2neon)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARM64`

```
        opencc
        #        $<IF:$<BOOL:${ARM64}>,opencc,>
        dl
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Arrow`

```
        Parquet::parquet_static
        Arrow::arrow_static
        ${JEMALLOC_STATIC_LIB}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `abi3`

```
#    set_target_properties(embedded_infinity_ext PROPERTIES LINKER_LANGUAGE CXX)
#    set(libname "nanobind-static-abi3")
#    nanobind_build_library(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `absl`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `access`

```

### Parser (built after infinity_core so it can access modules)
add_subdirectory(parser)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_dependencies`

```

add_dependencies(infinity miniocpp curlpp_static libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_executable`

```

add_executable(infinity
        ${main_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```

add_library(infinity_core
        ${infinity_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_subdirectory`

```
### Parser (built after infinity_core so it can access modules)
add_subdirectory(parser)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `admin`

```
file(GLOB_RECURSE
        admin_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `admin_cpp`

```
file(GLOB_RECURSE
        admin_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `admin_cppm`

```
file(GLOB_RECURSE
        admin_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `admin_impl_cpp`

```
file(GLOB_RECURSE
        admin_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `after`

```

### Parser (built after infinity_core so it can access modules)
add_subdirectory(parser)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `any`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arrow`

```
        Parquet::parquet_static
        Arrow::arrow_static
        ${JEMALLOC_STATIC_LIB}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arrow_static`

```
        Parquet::parquet_static
        Arrow::arrow_static
        ${JEMALLOC_STATIC_LIB}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `atomic`

```
        resolv.a
        atomic.a
        ${STDCXX15EXP_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BOOL`

```
        opencc
        #        $<IF:$<BOOL:${ARM64}>,opencc,>
        dl
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `base`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/xor_singleheader/include")
target_include_directories(infinity_core P...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `base64`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/xor_singleheader/include")
target_include_directories(infinity_core P...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bin`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bits`

```
        re2::re2
        absl::any absl::log absl::base absl::bits
        PCRE2::8BIT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bug`

```

        # for cmake bug
        ${infinity_impl_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `built`

```

### Parser (built after infinity_core so it can access modules)
add_subdirectory(parser)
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
)
target_link_directories(infinity PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(infinity PUBLIC "${CMAKE_BINARY_DIR}/third_party/minio-cp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/parser")
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIGURE_DEPENDS`

```
        main_cpp
        CONFIGURE_DEPENDS
        bin/infinity_main.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX_MODULES`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX_VISIBILITY_PRESET`

```
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
#    set_target_properties(embedded_infinity_ext PROPERTIES CXX_VISIBILITY_PRES...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Crypto`

```
        OpenSSL::SSL
        OpenSSL::Crypto
        re2::re2
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `can`

```

### Parser (built after infinity_core so it can access modules)
add_subdirectory(parser)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```

        # for cmake bug
        ${infinity_impl_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `common`

```
file(GLOB_RECURSE
        common_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `common_cpp`

```
file(GLOB_RECURSE
        common_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `common_cppm`

```
file(GLOB_RECURSE
        common_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `common_impl_cpp`

```
file(GLOB_RECURSE
        common_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compare`

```
        -Wno-unused-parameter
        -Wno-sign-compare
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compilation_config`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `configure_file`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `core`

```

add_library(infinity_core
        ${infinity_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `core_cxx_modules`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cppjieba`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/fastpfor/headers")
target_include_directories(infinity_core PUBLIC "$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cppm`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `crypto`

```
#            ssl.a
#            crypto.a
#            re2.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/minio-cpp/include")
target_include_directories(infinity_core PUBLIC "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/minio-cpp/include")
target_include_directories(infinity_core PUBLIC "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp_static`

```

add_dependencies(infinity miniocpp curlpp_static libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DESTINATION`

```
#
#    install(TARGETS embedded_infinity_ext LIBRARY DESTINATION infinity_embedded)
# endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `darts`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/curl/include")
target_include_directories(infinity_core PUBLIC "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `deps`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/cppjieba/include")
target_include_directories(infinity_core PUBLIC "$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `EXCLUDE`

```
)
list(FILTER infinity_cpp EXCLUDE REGEX .*_impl.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `eigen`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/base64/include")
target_include_directories(infinity_core PUBLIC "${C...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `embedded_infinity`

```
# if (SKBUILD)
#    add_library(embedded_infinity_ext MODULE
#            embedded_infinity_ext.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `embedded_infinity_ext`

```
# if (SKBUILD)
#    add_library(embedded_infinity_ext MODULE
#            embedded_infinity_ext.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
#    )
#endif ()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `event`

```
        # thriftnb::thriftnb
        libevent::core
        oatpp::oatpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `executor`

```
file(GLOB_RECURSE
        executor_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `executor_cpp`

```
file(GLOB_RECURSE
        executor_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `executor_cppm`

```
file(GLOB_RECURSE
        executor_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `executor_impl_cpp`

```
file(GLOB_RECURSE
        executor_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `expression`

```
file(GLOB_RECURSE
        expression_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `expression_cpp`

```
file(GLOB_RECURSE
        expression_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `expression_cppm`

```
file(GLOB_RECURSE
        expression_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `expression_impl_cpp`

```
file(GLOB_RECURSE
        expression_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FILES`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILE_SET`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILTER`

```
)
list(FILTER infinity_cpp EXCLUDE REGEX .*_impl.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fastpfor`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/newpfor")
target_include_directories(infinity_core PUBLIC "${CMAKE_SO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm.in ${CMAKE_CURRENT_SOURCE_DIR}/bin/compilation_config.cppm)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```

        # for cmake bug
        ${infinity_impl_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `function`

```
file(GLOB_RECURSE
        function_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `function_cpp`

```
file(GLOB_RECURSE
        function_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `function_cppm`

```
file(GLOB_RECURSE
        function_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `function_impl_cpp`

```
file(GLOB_RECURSE
        function_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GLOB_RECURSE`

```

file(GLOB_RECURSE
        main_cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GTest`

```
        infinity_core
        GTest::gtest GTest::gtest_main
        sql_parser
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gtest`

```
        infinity_core
        GTest::gtest GTest::gtest_main
        sql_parser
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gtest_main`

```
        infinity_core
        GTest::gtest GTest::gtest_main
        sql_parser
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `headers`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/newpfor")
target_include_directories(infinity_core PUBLIC "${CMAKE_SO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `hidden`

```
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
#    set_target_properties(embedded_infinity_ext PROPERTIES CXX_VISIBILITY_PRES...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `INTERFACE`

```
#            SYSTEM
#            INTERFACE ${SSE2NEON_ROOT}
#    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Infinity`

```

### Infinity

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ijma`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/cppjieba/deps/limonp/include")
target_include_directories(infinity_co...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```
#
#    target_include_directories(
#            sse2neon
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity`

```
        CONFIGURE_DEPENDS
        bin/infinity_main.cpp
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_core`

```

add_library(infinity_core
        ${infinity_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_cpp`

```
file(GLOB_RECURSE
        infinity_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_cppm`

```
file(GLOB_RECURSE
        infinity_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_embedded`

```
#
#    install(TARGETS embedded_infinity_ext LIBRARY DESTINATION infinity_embedded)
# endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_impl_cpp`

```
file(GLOB_RECURSE
        infinity_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_main`

```
        CONFIGURE_DEPENDS
        bin/infinity_main.cpp
)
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

### `install`

```
#
#    install(TARGETS embedded_infinity_ext LIBRARY DESTINATION infinity_embedded)
# endif ()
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
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/cppjieba/deps/limonp/include")
target_include_directories(infinity_co...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `LIBRARY`

```
#
#    install(TARGETS embedded_infinity_ext LIBRARY DESTINATION infinity_embedded)
# endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LINKER_LANGUAGE`

```
#    nanobind_link_options(embedded_infinity_ext)
#    set_target_properties(embedded_infinity_ext PROPERTIES LINKER_LANGUAGE CXX)
#    set(libname "n...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib`

```

add_library(infinity_core
        ${infinity_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib64`

```
#    target_link_directories(embedded_infinity_ext PUBLIC "${CMAKE_BINARY_DIR}/third_party/")
#    target_link_directories(embedded_infinity_ext PUBLI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl_static`

```

add_dependencies(infinity miniocpp curlpp_static libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libevent`

```
        # thriftnb::thriftnb
        libevent::core
        oatpp::oatpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libgcc`

```
# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
#    set_target_pr...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libinih`

```
        curlpp_static
        unofficial::inih::libinih
        unofficial::inih::inireader
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libname`

```
#    set_target_properties(embedded_infinity_ext PROPERTIES LINKER_LANGUAGE CXX)
#    set(libname "nanobind-static-abi3")
#    nanobind_build_library(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libstdc`

```

# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `limonp`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/cppjieba/include")
target_include_directories(infinity_core PUBLIC "$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `link`

```

target_link_libraries(infinity
        PUBLIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```
)
list(FILTER infinity_cpp EXCLUDE REGEX .*_impl.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `local`

```
#    target_link_directories(embedded_infinity_ext PUBLIC "${CMAKE_BINARY_DIR}/third_party/")
#    target_link_directories(embedded_infinity_ext PUBLI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `log`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party")
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lz4`

```
#            dl
#            lz4.a
#            event.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MODULE`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `magic_enum`

```
        CLI11::CLI11
        magic_enum::magic_enum
        roaring::roaring
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `main`

```
file(GLOB_RECURSE
        main_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `main_cpp`

```
file(GLOB_RECURSE
        main_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `main_cppm`

```
file(GLOB_RECURSE
        main_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `metrics`

```
file(GLOB_RECURSE
        metrics_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `metrics_cpp`

```
file(GLOB_RECURSE
        metrics_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `metrics_cppm`

```
file(GLOB_RECURSE
        metrics_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `metrics_impl_cpp`

```
file(GLOB_RECURSE
        metrics_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `minio`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/opencc")
target_include_directories(infinity_core PUBLIC "${CMAKE_SOU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `miniocpp`

```

add_dependencies(infinity miniocpp curlpp_static libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mlas`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/pgm/include")
target_include_directories(infinity_core PUBLIC "${CMAK...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `modules`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `nanobind`

```

#    nanobind_compile_options(embedded_infinity_ext)
#    nanobind_link_options(embedded_infinity_ext)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_build_library`

```
#    set(libname "nanobind-static-abi3")
#    nanobind_build_library(${libname})
#    nanobind_extension_abi3(embedded_infinity_ext)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_compile_options`

```

#    nanobind_compile_options(embedded_infinity_ext)
#    nanobind_link_options(embedded_infinity_ext)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_disable_stack_protector`

```
#    target_link_directories(embedded_infinity_ext PUBLIC "/usr/local/openssl30/lib64")
#    nanobind_disable_stack_protector(embedded_infinity_ext)
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_extension_abi3`

```
#    nanobind_build_library(${libname})
#    nanobind_extension_abi3(embedded_infinity_ext)
#    add_dependencies(embedded_infinity_ext miniocpp curlp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_link_options`

```
#    nanobind_compile_options(embedded_infinity_ext)
#    nanobind_link_options(embedded_infinity_ext)
#    set_target_properties(embedded_infinity_ex...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_opt_size`

```
#    nanobind_disable_stack_protector(embedded_infinity_ext)
#    nanobind_opt_size(embedded_infinity_ext)
#    nanobind_strip(embedded_infinity_ext)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind_strip`

```
#    nanobind_opt_size(embedded_infinity_ext)
#    nanobind_strip(embedded_infinity_ext)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `network`

```
file(GLOB_RECURSE
        network_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `network_cpp`

```
file(GLOB_RECURSE
        network_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `network_cppm`

```
file(GLOB_RECURSE
        network_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `network_impl_cpp`

```
file(GLOB_RECURSE
        network_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `newpfor`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/tomlplusplus")
target_include_directories(infinity_core PUBLIC "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nlohmann_json`

```
        simdjson::simdjson
        nlohmann_json::nlohmann_json
        CLI11::CLI11
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `not`

```

# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OUTPUT_NAME`

```

set_target_properties(unit_test PROPERTIES OUTPUT_NAME test_main)
add_dependencies(unit_test miniocpp curlpp_static libcurl_static)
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
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/eigen-3.4.0")
target_include_directories(infinity_core PUBLIC "${CMAK...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `openssl30`

```
#    target_link_directories(embedded_infinity_ext PUBLIC "${CMAKE_BINARY_DIR}/third_party/")
#    target_link_directories(embedded_infinity_ext PUBLI...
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

### `PRIVATE`

```
#    target_sources(embedded_infinity_ext
#            PRIVATE
#            FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```
#    nanobind_link_options(embedded_infinity_ext)
#    set_target_properties(embedded_infinity_ext PROPERTIES LINKER_LANGUAGE CXX)
#    set(libname "n...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
target_sources(infinity_core
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Parquet`

```
        oatpp::oatpp
        Parquet::parquet_static
        Arrow::arrow_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Parser`

```

### Parser (built after infinity_core so it can access modules)
add_subdirectory(parser)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Python3_INCLUDE_DIRS`

```

target_include_directories(infinity_core PUBLIC ${Python3_INCLUDE_DIRS})
target_include_directories(infinity_core PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parameter`

```
        -Wextra
        -Wno-unused-parameter
        -Wno-sign-compare
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parquet`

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

### `parser`

```
file(GLOB_RECURSE
        parser_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parser_cppm`

```
file(GLOB_RECURSE
        parser_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parser_impl_cpp`

```
#file(GLOB_RECURSE
#        parser_impl_cpp
#        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pcre2`

```
#            re2.a
#            pcre2-8.a
#            rocksdb.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pgm`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/ijma/include")
target_include_directories(infinity_core PUBLIC "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `planner`

```
file(GLOB_RECURSE
        planner_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `planner_cpp`

```
file(GLOB_RECURSE
        planner_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `planner_cppm`

```
file(GLOB_RECURSE
        planner_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `planner_impl_cpp`

```
file(GLOB_RECURSE
        planner_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pugixml`

```
        # miniocpp::miniocpp
        pugixml::static
        curlpp_static
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `python`

```

# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `REGEX`

```
)
list(FILTER infinity_cpp EXCLUDE REGEX .*_impl.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RocksDB`

```
        PCRE2::8BIT
        RocksDB::rocksdb
        simdjson::simdjson
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `re2`

```
        OpenSSL::Crypto
        re2::re2
        absl::any absl::log absl::base absl::bits
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `resolv`

```
        # turbo::base64
        resolv.a
        atomic.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `roaring`

```
        magic_enum::magic_enum
        roaring::roaring
        # turbo::base64
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `rocksdb`

```
        PCRE2::8BIT
        RocksDB::rocksdb
        simdjson::simdjson
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SKBUILD`

```

# if (SKBUILD)
#    add_library(embedded_infinity_ext MODULE
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SSE2NEON_ROOT`

```
#if (ARCH_AARCH64)
#    set(SSE2NEON_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/sse2neon)
#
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
        atomic.a
        ${STDCXX15EXP_STATIC}
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SYSTEM`

```
#            sse2neon
#            SYSTEM
#            INTERFACE ${SSE2NEON_ROOT}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `scheduler`

```
file(GLOB_RECURSE
        scheduler_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `scheduler_cpp`

```
file(GLOB_RECURSE
        scheduler_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `scheduler_cppm`

```
file(GLOB_RECURSE
        scheduler_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `scheduler_impl_cpp`

```
file(GLOB_RECURSE
        scheduler_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set`

```
#if (ARCH_AARCH64)
#    set(SSE2NEON_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/sse2neon)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_target_properties`

```
#    nanobind_link_options(embedded_infinity_ext)
#    set_target_properties(embedded_infinity_ext PROPERTIES LINKER_LANGUAGE CXX)
#    set(libname "n...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `shall`

```

# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sign`

```
        -Wno-unused-parameter
        -Wno-sign-compare
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `simdjson`

```
        RocksDB::rocksdb
        simdjson::simdjson
        nlohmann_json::nlohmann_json
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `snappy`

```
#            thriftnb.a
#            snappy.a
#            ${JEMALLOC_STATIC_LIB}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `spdlog`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party")
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sql_parser`

```
        infinity_core
        sql_parser
        onnxruntime_mlas
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sse2neon`

```
#if (ARCH_AARCH64)
#    set(SSE2NEON_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/sse2neon)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ssl`

```
#            libcurl_static
#            ssl.a
#            crypto.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `static`

```

add_dependencies(infinity miniocpp curlpp_static libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `storage`

```
file(GLOB_RECURSE
        storage_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `storage_cpp`

```
file(GLOB_RECURSE
        storage_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `storage_cppm`

```
file(GLOB_RECURSE
        storage_cppm
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `storage_impl_cpp`

```
file(GLOB_RECURSE
        storage_impl_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGETS`

```
#
#    install(TARGETS embedded_infinity_ext LIBRARY DESTINATION infinity_embedded)
# endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TYPE`

```
        PUBLIC
        FILE_SET core_cxx_modules TYPE CXX_MODULES FILES
        ${main_cppm}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_compile_options`

```

target_compile_options(unit_test PRIVATE
        -Wall
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```
#
#    target_include_directories(
#            sse2neon
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_directories`

```
)
target_link_directories(infinity PUBLIC "${CMAKE_BINARY_DIR}/lib")
target_link_directories(infinity PUBLIC "${CMAKE_BINARY_DIR}/third_party/minio-cp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```

target_link_libraries(infinity
        PUBLIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_options`

```
# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
#    set_target_pr...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_sources`

```

target_sources(infinity_core
        PUBLIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `test`

```

### unit test

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `test_main`

```
file(GLOB_RECURSE
        test_main_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `test_main_cpp`

```
file(GLOB_RECURSE
        test_main_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/parser")
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_...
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

### `tomlplusplus`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/zsv/include")
target_include_directories(infinity_core PUBLIC "${CMAK...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `turbo`

```
        roaring::roaring
        # turbo::base64
        resolv.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `unit`

```

### unit test

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unit_test`

```
        CONFIGURE_DEPENDS
        unit_test/main.cpp
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unofficial`

```
        curlpp_static
        unofficial::inih::libinih
        unofficial::inih::inireader
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unused`

```
        -Wextra
        -Wno-unused-parameter
        -Wno-sign-compare
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `usr`

```
#    target_link_directories(embedded_infinity_ext PUBLIC "${CMAKE_BINARY_DIR}/third_party/")
#    target_link_directories(embedded_infinity_ext PUBLI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ut_cxx_modules`

```
        PRIVATE
        FILE_SET ut_cxx_modules TYPE CXX_MODULES FILES
        ${ut_mod}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ut_impl`

```
file(GLOB_RECURSE
        ut_impl
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ut_mod`

```
file(GLOB_RECURSE
        ut_mod
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ut_ut`

```
file(GLOB_RECURSE
        ut_ut
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WARN`

```

# WARN: python modules shall not link to static libstdc++!!!
#    target_link_options(embedded_infinity_ext PRIVATE -static-libgcc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wall`

```
target_compile_options(unit_test PRIVATE
        -Wall
        -Wextra
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wextra`

```
        -Wall
        -Wextra
        -Wno-unused-parameter
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wno`

```
        -Wextra
        -Wno-unused-parameter
        -Wno-sign-compare
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `wrap_infinity`

```
#            embedded_infinity_ext.cpp
#            embedded_infinity/wrap_infinity.cpp
#    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## X

### `xor_singleheader`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/mlas")
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURC...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Z

### `zsv`

```
target_include_directories(infinity_core PUBLIC "${CMAKE_SOURCE_DIR}/third_party/spdlog/include")
target_include_directories(infinity_core PUBLIC "${C...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `zsv_parser`

```
        onnxruntime_mlas
        zsv_parser
        newpfor
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## _

### `_impl`

```
)
list(FILTER infinity_cpp EXCLUDE REGEX .*_impl.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `_ut`

```
file(GLOB_RECURSE
        ut_ut
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
