# Keywords Index: CMakeLists.txt

**Source:** `CMakeLists.txt`
**Total Keywords:** 500

---


## A

### `ADD_DEFINITIONS`

```
if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    ADD_DEFINITIONS(-D INFINITY_DEBUG)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AND`

```

if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND`

```
# attach additional cmake modules
list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPLE`

```

if (APPLE)
    if (X86_64)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARM64`

```
if (CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
    set(ARM64 TRUE)
elseif (CMAKE_SYSTEM_PROCESSOR MATCHES "^aarch64.*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AVX2`

```

        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep AVX2"
                RESULT_VARIABLE SUPPORT_AVX2
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AVX512`

```

        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep AVX512"
                RESULT_VARIABLE SUPPORT_AVX512
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Add`

```
            add_link_options(-fsanitize=address -fsanitize=leak)
            message(STATUS "Enable Address Sanitizer in target: infinity")
        el...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Address`

```
            add_link_options(-fsanitize=address -fsanitize=leak)
            message(STATUS "Enable Address Sanitizer in target: infinity")
        el...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AddressSanitizer`

```
    else ()
        message(STATUS "Disable AddressSanitizer because jemalloc")
    endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Arrow`

```
find_package(absl CONFIG REQUIRED)
find_package(Arrow CONFIG REQUIRED)
find_package(Boost REQUIRED COMPONENTS asio)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Auto`

```

# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `a356`

```
if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `aarch64`

```
    set(ARM64 TRUE)
elseif (CMAKE_SYSTEM_PROCESSOR MATCHES "^aarch64.*")
    set(ARM64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `abbrev`

```
execute_process(
        COMMAND "${GIT_EXECUTABLE}" describe --tags --abbrev=0
        OUTPUT_VARIABLE GIT_TAG
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `above`

```

    message(FATAL_ERROR "Please use clang version 20.0 and above, current version: ${CLANG_VERSION_STRING} ${CMAKE_CXX_COMPILER}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `absl`

```

find_package(absl CONFIG REQUIRED)
find_package(Arrow CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `absolute`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `actually`

```
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then included in the ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_compile_options`

```

    # add_compile_options(-ftime-trace)
    #    add_compile_options(-fmodule-header)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_definitions`

```

add_definitions(-DSIMDE_ENABLE_NATIVE_ALIASES)
if (X86_64)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```
if (ARM64)
    add_library(sse2neon INTERFACE)
    # need this after highway and before simdcomp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_link_options`

```
    #    add_compile_options(-fmodule-header)
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unuse...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_subdirectory`

```

#add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/third_party/nanobind)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `additional`

```

# attach additional cmake modules
list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `address`

```
        if (NOT ENABLE_SANITIZER_THREAD)
            add_compile_options(-fsanitize=address -fsanitize=leak)
            add_link_options(-fsanitize=a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `after`

```
    add_library(sse2neon INTERFACE)
    # need this after highway and before simdcomp
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `all`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `already`

```

# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `amd64`

```
    set(ARM64 TRUE)
elseif (CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|amd64)$")
    set(X86_64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `and`

```

# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `applications`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arcs`

```
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
# set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-arcs -ftest-cove...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `argument`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm64`

```

if (CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
    set(ARM64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `asio`

```
find_package(Arrow CONFIG REQUIRED)
find_package(Boost REQUIRED COMPONENTS asio)
find_package(CLI11 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `asm`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `attach`

```

# attach additional cmake modules
list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `automatic`

```
include_directories(${OATPP_INCLUDE_DIRS})
message(STATUS "Using vcpkg toolchain - automatic package discovery enabled")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx2`

```

        execute_process(COMMAND grep -qw avx2 /proc/cpuinfo
                RESULT_VARIABLE SUPPORT_AVX2
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx512bw`

```

        execute_process(COMMAND grep -qw avx512f /proc/cpuinfo && grep -qw avx512dq /proc/cpuinfo && grep -qw avx512bw /proc/cpuinfo && grep -qw avx5...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx512dq`

```

        execute_process(COMMAND grep -qw avx512f /proc/cpuinfo && grep -qw avx512dq /proc/cpuinfo && grep -qw avx512bw /proc/cpuinfo && grep -qw avx5...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx512f`

```

        execute_process(COMMAND grep -qw avx512f /proc/cpuinfo && grep -qw avx512dq /proc/cpuinfo && grep -qw avx512bw /proc/cpuinfo && grep -qw avx5...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx512vl`

```

        execute_process(COMMAND grep -qw avx512f /proc/cpuinfo && grep -qw avx512dq /proc/cpuinfo && grep -qw avx512bw /proc/cpuinfo && grep -qw avx5...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BASE_DIRS`

```
        FILE_SET CXX_MODULES
        BASE_DIRS ${LIBSTDCXX_MODULE_FILE_DIR}
        FILES ${LIBSTDCXX_MODULE_FILE_DIR}/std.cc ${LIBSTDCXX_MODULE_FILE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_TYPE`

```
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
if ("${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
    message(STATUS "Disable jemalloc in Debug mode")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Boost`

```
find_package(Arrow CONFIG REQUIRED)
find_package(Boost REQUIRED COMPONENTS asio)
find_package(CLI11 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Branch`

```
if ("${GIT_BRANCH_NAME}" STREQUAL "")
    message(WARNING "Branch name not found.")
else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Build`

```
    # Print CMake version and project name
    message(STATUS "Building ${PROJECT_NAME} with CMake version: ${CMAKE_VERSION} On CLANG-${CLANG_VERSION_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Building`

```
    # Print CMake version and project name
    message(STATUS "Building ${PROJECT_NAME} with CMake version: ${CMAKE_VERSION} On CLANG-${CLANG_VERSION_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `backward`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bash`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `because`

```
    else ()
        message(STATUS "Disable AddressSanitizer because jemalloc")
    endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `before`

```
    add_library(sse2neon INTERFACE)
    # need this after highway and before simdcomp
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `below`

```

#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `benchmark`

```

# Compile benchmark
add_subdirectory(benchmark)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bin`

```
#find_package(miniocpp CONFIG REQUIRED) # wait for s3
#nanobind   don't need it
find_package(nlohmann_json CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bits`

```
set(LIBSTDCXX_MODULE_FILE_PATH_SUFFIX
        include/c++/15/bits
        include/c++/15.2.0/bits
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `boot`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `btree`

```
find_package(Parquet CONFIG REQUIRED)
find_path(PARALLEL_HASHMAP_INCLUDE_DIRS "parallel_hashmap/btree.h")
find_package(re2 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bug`

```

# vcpkg oatpp bug
file(GLOB OATPP_INCLUDE_DIRS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `build`

```
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FIL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `builds`

```
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FIL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `buildsystems`

```
    elseif (DEFINED ENV{VCPKG_ROOT})
        set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
                CACHE STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `built`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CACHE`

```
        set(CMAKE_TOOLCHAIN_FILE "$ENV{CMAKE_TOOLCHAIN_FILE}"
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CCACHE_FOUND`

```

# find_program(CCACHE_FOUND ccache)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CLANG`

```
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string(REGEX REPLACE ".*clang version ([0-9]+\\.[0-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CLANG_VERSION_STRING`

```
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string(REGEX REPLACE ".*clang version ([0-9]+\\.[0-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CLI11`

```
find_package(Boost REQUIRED COMPONENTS asio)
find_package(CLI11 CONFIG REQUIRED)
#find_package(CURL REQUIRED) # wait for s3
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CLion`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_BUILD_TYPE`

```
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
if ("${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
    message(STATUS "Disable jemalloc in Debug mode")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CONFIGURATION_TYPES`

```

if (NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_BINARY_DIR`

```

set(VCPKG_PROJECT_ROOT "${CMAKE_CURRENT_BINARY_DIR}/vcpkg_installed")
file(GLOB VCPKG_INCLUDE_DIRS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```

#add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/third_party/nanobind)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_COMPILER`

```

message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_EXTENSIONS`

```
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_CXX_MODULE_STD ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_FLAGS`

```
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter -Wno-unused-private-field")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_MODULE_STD`

```
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_CXX_MODULE_STD ON)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_STANDARD`

```

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_STANDARD_REQUIRED`

```
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS`

```
    set(JEMALLOC_STATIC_LIB "jemalloc_pic.a")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DENABLE_JEMALLOC_PROF")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_DEBUG_POSTFIX`

```

    set(CMAKE_DEBUG_POSTFIX "")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_EXE_LINKER_FLAGS`

```

set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -L${GCC15_LIB_DIR} -static-libstdc++ -static-libgcc")
########
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_EXPERIMENTAL_CXX_IMPORT_STD`

```
if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_FIND_PACKAGE_SORT_DIRECTION`

```
    set(CMAKE_FIND_PACKAGE_SORT_ORDER NATURAL)
    set(CMAKE_FIND_PACKAGE_SORT_DIRECTION DEC)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_FIND_PACKAGE_SORT_ORDER`

```
    add_link_options(-L/usr/local/lib)
    set(CMAKE_FIND_PACKAGE_SORT_ORDER NATURAL)
    set(CMAKE_FIND_PACKAGE_SORT_DIRECTION DEC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_GENERATOR`

```

if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_HOST_SYSTEM_PROCESSOR`

```
set(CPACK_PACKAGE_VENDOR "infiniflow")
set(CPACK_PACKAGE_FILE_NAME "${CPACK_PACKAGE_NAME}-${CPACK_PACKAGE_VERSION}-${CMAKE_HOST_SYSTEM_PROCESSOR}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_PREFIX`

```
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then included in the ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MODULE_PATH`

```
# attach additional cmake modules
list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```

set(TEST_DATA_PATH ${CMAKE_SOURCE_DIR}/test/data)
set(CSV_DATA_PATH ${CMAKE_SOURCE_DIR}/third_party/zsv/data)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SUPPRESS_DEVELOPER_WARNINGS`

```

set(CMAKE_SUPPRESS_DEVELOPER_WARNINGS TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_PROCESSOR`

```

if (CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
    set(ARM64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_TOOLCHAIN_FILE`

```
# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_VERSION`

```

if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMP0167`

```

cmake_policy(SET CMP0167 OLD)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMake`

```
if (CLANG_VERSION_STRING VERSION_GREATER_EQUAL 20)
    # Print CMake version and project name
    message(STATUS "Building ${PROJECT_NAME} with CMake ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CODE_COVERAGE`

```

    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```
message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMIT_COUNT`

```
        COMMAND "${GIT_EXECUTABLE}" rev-list --count "${GIT_TAG}..HEAD"
        OUTPUT_VARIABLE COMMIT_COUNT
        OUTPUT_STRIP_TRAILING_WHITESPACE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPONENTS`

```
find_package(Arrow CONFIG REQUIRED)
find_package(Boost REQUIRED COMPONENTS asio)
find_package(CLI11 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIG`

```

find_package(absl CONFIG REQUIRED)
find_package(Arrow CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_DEBIAN_PACKAGE_CONTROL_EXTRA`

```
# Note: DEB requires the file name be one of postinst, postrm, prerm and the "+x" permission, while rpm doesn't require that.
set(CPACK_DEBIAN_PACKAGE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_ERROR_ON_ABSOLUTE_INSTALL_DESTINATION`

```

# https://cmake.org/cmake/help/latest/variable/CPACK_ERROR_ON_ABSOLUTE_INSTALL_DESTINATION.html
set(CPACK_ERROR_ON_ABSOLUTE_INSTALL_DESTINATION "ON")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_GENERATOR`

```
# Specify the package generators
set(CPACK_GENERATOR "RPM;DEB;TGZ")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_CONTACT`

```
set(CPACK_PACKAGE_RELEASE 1)
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native data...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_DEBUG`

```
# Enable CPack debug output
set(CPACK_PACKAGE_DEBUG True)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_DESCRIPTION_SUMMARY`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_FILE_NAME`

```
set(CPACK_PACKAGE_VENDOR "infiniflow")
set(CPACK_PACKAGE_FILE_NAME "${CPACK_PACKAGE_NAME}-${CPACK_PACKAGE_VERSION}-${CMAKE_HOST_SYSTEM_PROCESSOR}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_NAME`

```
# CPack settings
set(CPACK_PACKAGE_NAME "infinity")
# dpkg requires version to be starting with number
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_RELEASE`

```
endif ()
set(CPACK_PACKAGE_RELEASE 1)
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_VENDOR`

```
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applications, offering incredibly fast vector and full-text search.")
set(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_PACKAGE_VERSION`

```
# dpkg requires version to be starting with number
if (DEFINED CPACK_PACKAGE_VERSION)
    string(REGEX REPLACE "^[^0-9]+" "" CPACK_PACKAGE_VERSION "${...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPACK_RPM_POST_INSTALL_SCRIPT_FILE`

```
# CPackRPM needs the absolute path of the file as CPack does not know that script is relative to source tree.
set(CPACK_RPM_POST_INSTALL_SCRIPT_FILE "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPP`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPack`

```
# quit early for scikit-build-core
# does not need CPack settings
# does not need to install the infinity target, config files and resources
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPackRPM`

```
# Specify the post-install script for RPM
# CPackRPM needs the absolute path of the file as CPack does not know that script is relative to source tree...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CSV_DATA_PATH`

```
set(TEST_DATA_PATH ${CMAKE_SOURCE_DIR}/test/data)
set(CSV_DATA_PATH ${CMAKE_SOURCE_DIR}/third_party/zsv/data)
set(TMP_DATA_PATH ${CMAKE_SOURCE_DIR}/tm...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL`

```
find_package(CLI11 CONFIG REQUIRED)
#find_package(CURL REQUIRED) # wait for s3
#darts-clone # wait for fix
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURRENT_SYS_TIME`

```
# Get current system time and print the build time
execute_process(COMMAND "date" +"%Y-%m-%d %H:%M.%S" OUTPUT_VARIABLE CURRENT_SYS_TIME)
string(REGEX ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX_MODULES`

```
        PRIVATE
        FILE_SET CXX_MODULES
        BASE_DIRS ${LIBSTDCXX_MODULE_FILE_DIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Can`

```
# else()
#     message("Can not find ccache")
# endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Choose`

```
if (NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
    set_p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Code`

```

    message(STATUS "Code Coverage = ${CODE_COVERAGE}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Commit`

```
if ("${HEAD_COMMIT_ID}" STREQUAL "")
    message(WARNING "Commit id not found.")
else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compilation`

```

MESSAGE(STATUS "C++ Compilation flags: " ${CMAKE_CXX_FLAGS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compile`

```
    if (SUPPORT_AVX512 EQUAL 0)
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compiled`

```
    if (SUPPORT_AVX512 EQUAL 0)
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Coverage`

```

    message(STATUS "Code Coverage = ${CODE_COVERAGE}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `can`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cannot`

```
# set parameters for unit test coverage
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
# set(CMAKE_CXX_FLAGS "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cant`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `case`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ccache`

```

# find_program(CCACHE_FOUND ccache)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `clang`

```
message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `clang_full_version_string`

```
message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `client`

```
add_subdirectory(benchmark)
add_subdirectory(client)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `clone`

```
#find_package(CURL REQUIRED) # wait for s3
#darts-clone # wait for fix
#eigen3 fuck this package
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```
cmake_minimum_required(VERSION 4.0.3...4.1.1)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_minimum_required`

```
cmake_minimum_required(VERSION 4.0.3...4.1.1)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_policy`

```

cmake_policy(SET CMP0167 OLD)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `code`

```

#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `com`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `command`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `commenting`

```

#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compat`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compatibility`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conf`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conffiles`

```
# https://cmake.org/cmake/help/latest/cpack_gen/deb.html
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm, ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `config`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `container`

```
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FIL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `control`

```
# https://cmake.org/cmake/help/latest/cpack_gen/deb.html
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm, ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `core`

```

# quit early for scikit-build-core
# does not need CPack settings
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `count`

```

#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `coverage`

```
    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
        add_link_options(-fprofile-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpack`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpack_gen`

```

# https://cmake.org/cmake/help/latest/cpack_gen/rpm.html
# Specify the post-install script for RPM
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpu`

```
    if (X86_64)
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpuinfo`

```
    if (X86_64)
        execute_process(COMMAND grep -qw sse4_2 /proc/cpuinfo
                RESULT_VARIABLE SUPPORT_SSE42
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ctpl_stl`

```
find_package(unofficial-inih CONFIG REQUIRED)
find_path(VIT_VIT_CTPL_INCLUDE_DIRS "ctpl_stl.h")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp`

```
find_package(Thrift CONFIG REQUIRED)
#find_package(unofficial-curlpp CONFIG REQUIRED) # for s3
find_package(unofficial-inih CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `current`

```

    message(FATAL_ERROR "Please use clang version 20.0 and above, current version: ${CLANG_VERSION_STRING} ${CMAKE_CXX_COMPILER}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `custom`

```
# https://cmake.org/cmake/help/latest/cpack_gen/deb.html
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm, ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cxxmodules`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DEB`

```

    set(CMAKE_CXX_FLAGS "${CMAKE_C_FLAGS} -O3 -DNDEBUG")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O3 -DNDEBUG")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEC`

```
    set(CMAKE_FIND_PACKAGE_SORT_ORDER NATURAL)
    set(CMAKE_FIND_PACKAGE_SORT_DIRECTION DEC)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEFINED`

```
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FILE})
        set(CMAKE_TOOLCHAI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DENABLE_JEMALLOC`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DENABLE_JEMALLOC_PROF`

```
    set(JEMALLOC_STATIC_LIB "jemalloc_pic.a")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DENABLE_JEMALLOC_PROF")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DESTINATION`

```
set(CMAKE_INSTALL_PREFIX /usr)
install(TARGETS infinity DESTINATION bin)
install(FILES conf/infinity.service DESTINATION lib/systemd/system)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DHAVE_EFFICIENT_UNALIGNED_ACCESS`

```
    message(STATUS "Found CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y")
    add_definitions(-DHAVE_EFFICIENT_UNALIGNED_ACCESS)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DIRECTORY`

```

get_filename_component(GCC15_LIB_DIR ${STDCXX15_STATIC} DIRECTORY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNDEBUG`

```

    set(CMAKE_CXX_FLAGS "${CMAKE_C_FLAGS} -O3 -DNDEBUG")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O3 -DNDEBUG")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DSIMDE_ENABLE_NATIVE_ALIASES`

```

add_definitions(-DSIMDE_ENABLE_NATIVE_ALIASES)
if (X86_64)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Debug`

```
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
if ("${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
    message(STATUS "Disable jemalloc in Debug mode")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Default`

```
    set(CMAKE_BUILD_TYPE "${default_build_type}" CACHE STRING
            "Default BUILD_TYPE is ${default_build_type}" FORCE)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Development`

```
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
find_package(Python COMPONENTS Interpreter Development REQUIRED)
#find_package(Python 3.8
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Disable`

```
if ("${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
    message(STATUS "Disable jemalloc in Debug mode")
    set(ENABLE_JEMALLOC OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `d0edc3af`

```
if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `darts`

```
#find_package(CURL REQUIRED) # wait for s3
#darts-clone # wait for fix
#eigen3 fuck this package
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `data`

```

set(TEST_DATA_PATH ${CMAKE_SOURCE_DIR}/test/data)
set(CSV_DATA_PATH ${CMAKE_SOURCE_DIR}/third_party/zsv/data)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `database`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `date`

```
# Get current system time and print the build time
execute_process(COMMAND "date" +"%Y-%m-%d %H:%M.%S" OUTPUT_VARIABLE CURRENT_SYS_TIME)
string(REGEX ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `deb`

```

# https://cmake.org/cmake/help/latest/cpack_gen/deb.html
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm,...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `debug`

```

# Enable CPack debug output
set(CPACK_PACKAGE_DEBUG True)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `declarations`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `default_build_type`

```
    if (EXISTS "${CMAKE_SOURCE_DIR}/.git")
        set(default_build_type "RelWithDebInfo")
    else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `defaults`

```
# If an relative path (interpreted relative to the value of the CMAKE_INSTALL_PREFIX variable) is given, cpack include specific files in the package w...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `deprecated`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `describe`

```
execute_process(
        COMMAND "${GIT_EXECUTABLE}" describe --tags --abbrev=0
        OUTPUT_VARIABLE GIT_TAG
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `detect`

```

# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dev`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `diagnostics`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `directories`

```
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
    target_include_directories(sse2neon SYSTEM ${SSE2NEON_INCLUDE_DIRS})
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `disable`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `discovery`

```
include_directories(${OATPP_INCLUDE_DIRS})
message(STATUS "Using vcpkg toolchain - automatic package discovery enabled")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `does`

```
# quit early for scikit-build-core
# does not need CPack settings
# does not need to install the infinity target, config files and resources
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `doesn`

```
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm, prerm.
# Note: DEB requires the file name be one of posti...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `don`

```
#find_package(miniocpp CONFIG REQUIRED) # wait for s3
#nanobind   don't need it
find_package(nlohmann_json CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dpkg`

```
set(CPACK_PACKAGE_NAME "infinity")
# dpkg requires version to be starting with number
if (DEFINED CPACK_PACKAGE_VERSION)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `ENABLE_JEMALLOC`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_SANITIZER_THREAD`

```

option(ENABLE_SANITIZER_THREAD "Enable multi-thread sanitizer" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENV`

```
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FILE})
        set(CMAKE_TOOLCHAI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EQUAL`

```

if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ERROR_QUIET`

```
                OUTPUT_QUIET
                ERROR_QUIET)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXCLUDE_FROM_ALL`

```
add_subdirectory(src)
add_subdirectory(third_party EXCLUDE_FROM_ALL)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXISTS`

```
if (NOT CMAKE_BUILD_TYPE)
    if (EXISTS "${CMAKE_SOURCE_DIR}/.git")
        set(default_build_type "RelWithDebInfo")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Enable`

```
# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
if ("${CMAKE_B...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Environment`

```
if (NOT INDEX_BUILD_METHOD STREQUAL "Variant")
    message(STATUS "Add Environment Variable INDEX_HANDLER")
    ADD_DEFINITIONS(-D INDEX_HANDLER)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `e2862fe7a444`

```
if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `early`

```

# quit early for scikit-build-core
# does not need CPack settings
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `edit2`

```
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less useful to do it for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `eigen3`

```
#darts-clone # wait for fix
#eigen3 fuck this package
#find_package(fmt REQUIRED) # wait for fmt:11.2.0
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `else`

```
        # Fallback to VCPKG_ROOT for backward compatibility
    elseif (DEFINED ENV{VCPKG_ROOT})
        set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/sc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `elseif`

```
        # Fallback to VCPKG_ROOT for backward compatibility
    elseif (DEFINED ENV{VCPKG_ROOT})
        set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/sc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `enabled`

```
include_directories(${OATPP_INCLUDE_DIRS})
message(STATUS "Using vcpkg toolchain - automatic package discovery enabled")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `encounter`

```

#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a444")
endif ()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `environment`

```
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FIL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `error`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `etc`

```
install(FILES conf/infinity.service DESTINATION lib/systemd/system)
install(FILES conf/infinity_conf.toml DESTINATION etc)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `execute_process`

```
message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `exp`

```
find_library(STDCXX15EXP_STATIC
        NAMES libstdc++exp.a
        PATHS ${GCC_SEARCH_ROOTS}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FATAL_ERROR`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILES`

```
        BASE_DIRS ${LIBSTDCXX_MODULE_FILE_DIR}
        FILES ${LIBSTDCXX_MODULE_FILE_DIR}/std.cc ${LIBSTDCXX_MODULE_FILE_DIR}/std.compat.cc
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILE_SET`

```
        PRIVATE
        FILE_SET CXX_MODULES
        BASE_DIRS ${LIBSTDCXX_MODULE_FILE_DIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FORCE`

```
    set(CMAKE_BUILD_TYPE "${default_build_type}" CACHE STRING
            "Default BUILD_TYPE is ${default_build_type}" FORCE)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Fallback`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Find`

```
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less useful to do it for linking, see edit2
#     message("Find ccache")
# else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `First`

```
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FIL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `For`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Found`

```
)
message(STATUS "Found vcpkg include directories: ${VCPKG_INCLUDE_DIRS}")
include_directories(${VCPKG_INCLUDE_DIRS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fast`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fcolor`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fcoverage`

```
    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
        add_link_options(-fprofile-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `features`

```
    if (X86_64)
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `field`

```
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter -Wno-unused-private-field")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```
        set(CMAKE_TOOLCHAIN_FILE "$ENV{CMAKE_TOOLCHAIN_FILE}"
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `files`

```
# does not need CPack settings
# does not need to install the infinity target, config files and resources
if (SKBUILD)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find`

```

# find_program(CCACHE_FOUND ccache)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_file`

```

find_file(LIBSTDCXX_MODULE_FILE
        NAMES std.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_library`

```

find_library(STDCXX15_STATIC
        NAMES libstdc++.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_package`

```

find_package(absl CONFIG REQUIRED)
find_package(Arrow CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_path`

```
find_package(Parquet CONFIG REQUIRED)
find_path(PARALLEL_HASHMAP_INCLUDE_DIRS "parallel_hashmap/btree.h")
find_package(re2 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_program`

```

# find_program(CCACHE_FOUND ccache)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fix`

```
#find_package(CURL REQUIRED) # wait for s3
#darts-clone # wait for fix
#eigen3 fuck this package
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `flag`

```

MESSAGE(STATUS "C++ Compilation flags: " ${CMAKE_CXX_FLAGS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `flags`

```

MESSAGE(STATUS "C++ Compilation flags: " ${CMAKE_CXX_FLAGS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fmodule`

```
    # add_compile_options(-ftime-trace)
    #    add_compile_options(-fmodule-header)
    add_link_options(-fuse-ld=mold)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fmt`

```
#eigen3 fuck this package
#find_package(fmt REQUIRED) # wait for fmt:11.2.0
find_package(GTest CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fno`

```

        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-stack-protector -fno-var-tracking ")
        add_compile_options(-fsanitize-recover=all)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `following`

```
    else ()
        message(FATAL_ERROR "This project requires following cpu flag: sse4_2.")
    endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for container builds)
    if (DEFINED ENV{CMAKE_TOOLCHAIN_FIL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `found`

```
if (NOT Git_FOUND)
    message(FATAL_ERROR "Git not found.")
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fprofile`

```
    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
        add_link_options(-fprofile-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `frame`

```

        add_compile_options("-fno-omit-frame-pointer")
        add_link_options("-fno-omit-frame-pointer")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `from`

```
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
       ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fsanitize`

```
        if (NOT ENABLE_SANITIZER_THREAD)
            add_compile_options(-fsanitize=address -fsanitize=leak)
            add_link_options(-fsanitize=a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ftest`

```
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
# set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-arcs -ftest-cove...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ftime`

```

    # add_compile_options(-ftime-trace)
    #    add_compile_options(-fmodule-header)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fuck`

```
#darts-clone # wait for fix
#eigen3 fuck this package
#find_package(fmt REQUIRED) # wait for fmt:11.2.0
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `full`

```
message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `function`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `functions`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fuse`

```
    #    add_compile_options(-fmodule-header)
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unuse...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GCC15_LIB_DIR`

```

get_filename_component(GCC15_LIB_DIR ${STDCXX15_STATIC} DIRECTORY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GCC15_SUFFIXES`

```
#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
        #        lib
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GCC_SEARCH_ROOTS`

```
#strength, for image maintainer
set(GCC_SEARCH_ROOTS
        /usr
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GCDA`

```
# set parameters for unit test coverage
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
# set(CMAKE_CXX_FLAGS "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GIT_BRANCH_NAME`

```
        COMMAND "${GIT_EXECUTABLE}" symbolic-ref --short HEAD
        OUTPUT_VARIABLE GIT_BRANCH_NAME
        OUTPUT_STRIP_TRAILING_WHITESPACE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GIT_COMMIT_ID`

```

set(GIT_COMMIT_ID "${GIT_TAG}-${COMMIT_COUNT}-${HEAD_COMMIT_ID}")
if ("${GIT_BRANCH_NAME}" STREQUAL "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GIT_EXECUTABLE`

```
execute_process(
        COMMAND "${GIT_EXECUTABLE}" symbolic-ref --short HEAD
        OUTPUT_VARIABLE GIT_BRANCH_NAME
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GIT_TAG`

```
        COMMAND "${GIT_EXECUTABLE}" describe --tags --abbrev=0
        OUTPUT_VARIABLE GIT_TAG
        OUTPUT_STRIP_TRAILING_WHITESPACE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GLOB`

```
# if(CCACHE_FOUND)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less u...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GLOBAL`

```
# if(CCACHE_FOUND)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less u...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GREATER_EQUAL`

```

if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GTest`

```
#find_package(fmt REQUIRED) # wait for fmt:11.2.0
find_package(GTest CONFIG REQUIRED)
find_package(Libevent CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Get`

```

# Get current system time and print the build time
execute_process(COMMAND "date" +"%Y-%m-%d %H:%M.%S" OUTPUT_VARIABLE CURRENT_SYS_TIME)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Git`

```
# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the func...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Git_FOUND`

```
find_package(Git)
if (NOT Git_FOUND)
    message(FATAL_ERROR "Git not found.")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gcc`

```
        #        lib
        lib/gcc/15
        lib/gcc/x86_64-linux-gnu/15
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generate`

```
    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
        add_link_options(-fprofile-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generator`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generators`

```

# Specify the package generators
set(CPACK_GENERATOR "RPM;DEB;TGZ")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `get_filename_component`

```

get_filename_component(GCC15_LIB_DIR ${STDCXX15_STATIC} DIRECTORY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `git`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `given`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gmail`

```
set(CPACK_PACKAGE_RELEASE 1)
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native data...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gnu`

```
        lib/gcc/15
        lib/gcc/x86_64-linux-gnu/15
        lib/gcc/x86_64-pc-linux-gnu/15.1.0
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `grep`

```
    if (X86_64)
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `HAVE_EFFICIENT_UNALIGNED_ACCESS`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HEAD`

```
execute_process(
        COMMAND "${GIT_EXECUTABLE}" symbolic-ref --short HEAD
        OUTPUT_VARIABLE GIT_BRANCH_NAME
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HEAD_COMMIT_ID`

```
        COMMAND "${GIT_EXECUTABLE}" rev-parse --short HEAD
        OUTPUT_VARIABLE HEAD_COMMIT_ID
        OUTPUT_STRIP_TRAILING_WHITESPACE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `header`

```
    # add_compile_options(-ftime-trace)
    #    add_compile_options(-fmodule-header)
    add_link_options(-fuse-ld=mold)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `help`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `highway`

```
    add_library(sse2neon INTERFACE)
    # need this after highway and before simdcomp
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `host`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `html`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `https`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `INDEX_BUILD_METHOD`

```

if (NOT INDEX_BUILD_METHOD STREQUAL "Variant")
    message(STATUS "Add Environment Variable INDEX_HANDLER")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INDEX_HANDLER`

```
if (NOT INDEX_BUILD_METHOD STREQUAL "Variant")
    message(STATUS "Add Environment Variable INDEX_HANDLER")
    ADD_DEFINITIONS(-D INDEX_HANDLER)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INFINITY_DEBUG`

```
if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    ADD_DEFINITIONS(-D INFINITY_DEBUG)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERFACE`

```
if (ARM64)
    add_library(sse2neon INTERFACE)
    # need this after highway and before simdcomp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Install`

```
# https://cmake.org/cmake/help/latest/command/install.html
# Install target
# WANNING: If an absolute path is given, cpack will install the specific f...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Interpreter`

```
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
find_package(Python COMPONENTS Interpreter Development REQUIRED)
#find_package(Python 3.8
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `image`

```

#strength, for image maintainer
set(GCC_SEARCH_ROOTS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `implicitly`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `import`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
    target_include_directories(sse2neon SYSTEM ${SSE2NEON_INCLUDE_DIRS})
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include_directories`

```
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
    target_include_directories(sse2neon SYSTEM ${SSE2NEON_INCLUDE_DIRS})
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `included`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `incredibly`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infiniflow`

```
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applications, offering incredibly fast vector and full-text search.")
set(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity`

```

project(infinity VERSION 0.6.5)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_conf`

```
install(FILES conf/infinity.service DESTINATION lib/systemd/system)
install(FILES conf/infinity_conf.toml DESTINATION etc)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `information`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inih`

```
#find_package(unofficial-curlpp CONFIG REQUIRED) # for s3
find_package(unofficial-inih CONFIG REQUIRED)
find_path(VIT_VIT_CTPL_INCLUDE_DIRS "ctpl_stl....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inside`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `install`

```

set(VCPKG_PROJECT_ROOT "${CMAKE_CURRENT_BINARY_DIR}/vcpkg_installed")
file(GLOB VCPKG_INCLUDE_DIRS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `installing`

```
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then included in the ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `instr`

```
    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
        add_link_options(-fprofile-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `interpreted`

```
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then included in the ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `invoke`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `issue`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## J

### `JEMALLOC_STATIC_LIB`

```
    find_package(jemalloc REQUIRED)
    set(JEMALLOC_STATIC_LIB "jemalloc_pic.a")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DENABLE_JEMALLOC_PROF")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `jemalloc`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `jemalloc_pic`

```
    find_package(jemalloc REQUIRED)
    set(JEMALLOC_STATIC_LIB "jemalloc_pic.a")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -DENABLE_JEMALLOC_PROF")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `jetbrains`

```

# https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang
add_library(unused_std_target STATIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `just`

```

# just tmp solution
set(LIBSTDCXX_MODULE_FILE_PATH_SUFFIX
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## K

### `know`

```
# Specify the post-install script for RPM
# CPackRPM needs the absolute path of the file as CPack does not know that script is relative to source tree...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `LESS_EQUAL`

```

if (CMAKE_VERSION GREATER_EQUAL 4.0.3 AND CMAKE_VERSION LESS_EQUAL 4.1.1)
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIBSTDCXX_MODULE_FILE`

```
# just tmp solution
set(LIBSTDCXX_MODULE_FILE_PATH_SUFFIX
        include/c++/15/bits
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIBSTDCXX_MODULE_FILE_DIR`

```

get_filename_component(LIBSTDCXX_MODULE_FILE_DIR ${LIBSTDCXX_MODULE_FILE} DIRECTORY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIBSTDCXX_MODULE_FILE_PATH_SUFFIX`

```
# just tmp solution
set(LIBSTDCXX_MODULE_FILE_PATH_SUFFIX
        include/c++/15/bits
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LLM`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Less`

```
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less useful to do it for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Libevent`

```
find_package(GTest CONFIG REQUIRED)
find_package(Libevent CONFIG REQUIRED)
find_package(magic_enum CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Linux`

```
else ()
    #Linux
    if (X86_64)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `latest`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `leak`

```
        if (NOT ENABLE_SANITIZER_THREAD)
            add_compile_options(-fsanitize=address -fsanitize=leak)
            add_link_options(-fsanitize=a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib`

```

    add_link_options(-L/usr/local/lib)
    set(CMAKE_FIND_PACKAGE_SORT_ORDER NATURAL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib64`

```
        lib/gcc/x86_64-pc-linux-gnu/15.1.0
        lib64/gcc/x86_64-linux-gnu/15
        lib64/gcc/15
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libgcc`

```

set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -L${GCC15_LIB_DIR} -static-libstdc++ -static-libgcc")
########
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libstdc`

```
find_library(STDCXX15_STATIC
        NAMES libstdc++.a
        PATHS ${GCC_SEARCH_ROOTS}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `line`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `linking`

```
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less useful to do it for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `linux`

```
        lib/gcc/15
        lib/gcc/x86_64-linux-gnu/15
        lib/gcc/x86_64-pc-linux-gnu/15.1.0
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```
execute_process(
        COMMAND "${GIT_EXECUTABLE}" rev-list --count "${GIT_TAG}..HEAD"
        OUTPUT_VARIABLE COMMIT_COUNT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `local`

```

    add_link_options(-L/usr/local/lib)
    set(CMAKE_FIND_PACKAGE_SORT_ORDER NATURAL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MATCHES`

```

if (CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
    set(ARM64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MESSAGE`

```

MESSAGE(STATUS "C++ Compilation flags: " ${CMAKE_CXX_FLAGS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MinSizeRel`

```
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Rel...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Module`

```
#find_package(Python 3.8
#        REQUIRED COMPONENTS Interpreter Development.Module
#        OPTIONAL_COMPONENTS Development.SABIModule)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `machdep`

```
    if (X86_64)
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `magic_enum`

```
find_package(Libevent CONFIG REQUIRED)
find_package(magic_enum CONFIG REQUIRED)
#find_package(miniocpp CONFIG REQUIRED) # wait for s3
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `maintainer`

```

#strength, for image maintainer
set(GCC_SEARCH_ROOTS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `manual`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mapping`

```
    if ("${CODE_COVERAGE}" STREQUAL "ON")
        add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
        add_link_options(-fprofile-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `march`

```
else ()
    add_definitions(-march=native)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx2`

```
        message(STATUS "Compiled by AVX2")
        add_definitions(-mavx2)
    elseif (SUPPORT_SSE42 EQUAL 0)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx512bw`

```
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex512)
    elseif (SUPPORT_AVX2 EQ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx512dq`

```
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex512)
    elseif (SUPPORT_AVX2 EQ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx512f`

```
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex512)
    elseif (SUPPORT_AVX2 EQ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx512vl`

```
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex512)
    elseif (SUPPORT_AVX2 EQ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mbmi2`

```
    endif ()
    add_definitions(-mfma -mf16c -mpopcnt -mbmi2)
else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `merge`

```
# set parameters for unit test coverage
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
# set(CMAKE_CXX_FLAGS "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `message`

```
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
       ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mevex512`

```
        message(STATUS "Compiled by AVX512")
        add_definitions(-mavx512f -mavx512dq -mavx512bw -mavx512vl -mevex512)
    elseif (SUPPORT_AVX2 EQ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mf16c`

```
    endif ()
    add_definitions(-mfma -mf16c -mpopcnt -mbmi2)
else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mfma`

```
    endif ()
    add_definitions(-mfma -mf16c -mpopcnt -mbmi2)
else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `miniocpp`

```
find_package(magic_enum CONFIG REQUIRED)
#find_package(miniocpp CONFIG REQUIRED) # wait for s3
#nanobind   don't need it
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mode`

```
if ("${CMAKE_BUILD_TYPE}" STREQUAL "Debug")
    message(STATUS "Disable jemalloc in Debug mode")
    set(ENABLE_JEMALLOC OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `module`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `modules`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mold`

```
    #    add_compile_options(-fmodule-header)
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unuse...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mpopcnt`

```
    endif ()
    add_definitions(-mfma -mf16c -mpopcnt -mbmi2)
else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `msse4`

```
        message(STATUS "Compiled by SSE4_2")
        add_definitions(-msse4.2)
    else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `multi`

```

option(ENABLE_SANITIZER_THREAD "Enable multi-thread sanitizer" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NAMES`

```
find_library(STDCXX15_STATIC
        NAMES libstdc++.a
        PATHS ${GCC_SEARCH_ROOTS}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NATURAL`

```
    add_link_options(-L/usr/local/lib)
    set(CMAKE_FIND_PACKAGE_SORT_ORDER NATURAL)
    set(CMAKE_FIND_PACKAGE_SORT_DIRECTION DEC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NOT`

```
# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
    # First try environment variable CMAKE_TOOLCHAIN_FILE (for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NO_DEFAULT_PATH`

```
        REQUIRED
        NO_DEFAULT_PATH
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Ninja`

```

if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Note`

```
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm, prerm.
# Note: DEB requires the file name be one of posti...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `name`

```
if (CLANG_VERSION_STRING VERSION_GREATER_EQUAL 20)
    # Print CMake version and project name
    message(STATUS "Building ${PROJECT_NAME} with CMake ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nanobind`

```
#find_package(miniocpp CONFIG REQUIRED) # wait for s3
#nanobind   don't need it
find_package(nlohmann_json CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `native`

```
else ()
    add_definitions(-march=native)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `need`

```
#find_package(miniocpp CONFIG REQUIRED) # wait for s3
#nanobind   don't need it
find_package(nlohmann_json CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `needs`

```
# Specify the post-install script for RPM
# CPackRPM needs the absolute path of the file as CPack does not know that script is relative to source tree...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nlohmann_json`

```
#nanobind   don't need it
find_package(nlohmann_json CONFIG REQUIRED)
find_package(oatpp CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `not`

```

# Auto-detect and set vcpkg toolchain if not already set
if (NOT CMAKE_TOOLCHAIN_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `null`

```
execute_process(
        COMMAND bash -c "zgrep CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS=y /proc/config.gz 2>/dev/null; grep CONFIG_HAVE_EFFICIENT_UNALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `number`

```
set(CPACK_PACKAGE_NAME "infinity")
# dpkg requires version to be starting with number
if (DEFINED CPACK_PACKAGE_VERSION)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OATPP_INCLUDE_DIRS`

```
# vcpkg oatpp bug
file(GLOB OATPP_INCLUDE_DIRS
        "${VCPKG_PROJECT_ROOT}/*/include/oatpp-1.3.0/oatpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OFF`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OLD`

```

cmake_policy(SET CMP0167 OLD)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OPTIONAL_COMPONENTS`

```
#        REQUIRED COMPONENTS Interpreter Development.Module
#        OPTIONAL_COMPONENTS Development.SABIModule)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OUTPUT_QUIET`

```
                RESULT_VARIABLE SUPPORT_SSE42
                OUTPUT_QUIET
                ERROR_QUIET)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OUTPUT_STRIP_TRAILING_WHITESPACE`

```
        OUTPUT_VARIABLE GIT_BRANCH_NAME
        OUTPUT_STRIP_TRAILING_WHITESPACE)
execute_process(
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OUTPUT_VARIABLE`

```
message(STATUS "CXX: ${CMAKE_CXX_COMPILER}")
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Only`

```
else ()
    message(FATAL_ERROR "Only support CMake build type: Debug, RelWithDebInfo, and Release")
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OpenSSL`

```
#endif ()
find_package(OpenSSL REQUIRED)
find_package(pcre2 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `oatpp`

```
find_package(nlohmann_json CONFIG REQUIRED)
find_package(oatpp CONFIG REQUIRED)
#if (X86_64)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `offering`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `omit`

```

        add_compile_options("-fno-omit-frame-pointer")
        add_link_options("-fno-omit-frame-pointer")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `one`

```

get_filename_component(GCC15_LIB_DIR ${STDCXX15_STATIC} DIRECTORY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `only`

```

# Get git information. WARNING: For functions which invoke execute_process, the variable populated by execute_process is visiable only inside the fun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `opencc`

```
#if (X86_64)
#    find_package(opencc CONFIG REQUIRED) # wait for fix
#endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `operand`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `option`

```

    # add_compile_options(-ftime-trace)
    #    add_compile_options(-fmodule-header)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `org`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `out`

```

#if you encounter a problem, try commenting out the code below.
set(GCC15_SUFFIXES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `output`

```

# Enable CPack debug output
set(CPACK_PACKAGE_DEBUG True)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PARALLEL_HASHMAP_INCLUDE_DIRS`

```
find_package(Parquet CONFIG REQUIRED)
find_path(PARALLEL_HASHMAP_INCLUDE_DIRS "parallel_hashmap/btree.h")
find_package(re2 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PATHS`

```
        NAMES libstdc++.a
        PATHS ${GCC_SEARCH_ROOTS}
        PATH_SUFFIXES ${GCC15_SUFFIXES}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PATH_SUFFIXES`

```
        PATHS ${GCC_SEARCH_ROOTS}
        PATH_SUFFIXES ${GCC15_SUFFIXES}
        REQUIRED
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PRIVATE`

```
target_sources(unused_std_target
        PRIVATE
        FILE_SET CXX_MODULES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_NAME`

```
    # Print CMake version and project name
    message(STATUS "Building ${PROJECT_NAME} with CMake version: ${CMAKE_VERSION} On CLANG-${CLANG_VERSION_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_SOURCE_DIR`

```
# attach additional cmake modules
list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTY`

```
# if(CCACHE_FOUND)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less u...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Parquet`

```
find_package(pugixml CONFIG REQUIRED)
find_package(Parquet CONFIG REQUIRED)
find_path(PARALLEL_HASHMAP_INCLUDE_DIRS "parallel_hashmap/btree.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Please`

```

    message(FATAL_ERROR "Please use clang version 20.0 and above, current version: ${CLANG_VERSION_STRING} ${CMAKE_CXX_COMPILER}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Print`

```
if (CLANG_VERSION_STRING VERSION_GREATER_EQUAL 20)
    # Print CMake version and project name
    message(STATUS "Building ${PROJECT_NAME} with CMake ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Python`

```
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
find_package(Python COMPONENTS Interpreter Development REQUIRED)
#find_package(Python 3.8
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `package`

```

find_package(absl CONFIG REQUIRED)
find_package(Arrow CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parallel_hashmap`

```
find_package(Parquet CONFIG REQUIRED)
find_path(PARALLEL_HASHMAP_INCLUDE_DIRS "parallel_hashmap/btree.h")
find_package(re2 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parameter`

```
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter -Wno-unused-private-field")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parameters`

```

# set parameters for unit test coverage
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parse`

```
execute_process(
        COMMAND "${GIT_EXECUTABLE}" rev-parse --short HEAD
        OUTPUT_VARIABLE HEAD_COMMIT_ID
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `passing`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `path`

```
find_package(Parquet CONFIG REQUIRED)
find_path(PARALLEL_HASHMAP_INCLUDE_DIRS "parallel_hashmap/btree.h")
find_package(re2 CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pcre2`

```
find_package(OpenSSL REQUIRED)
find_package(pcre2 CONFIG REQUIRED)
find_package(pugixml CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `permission`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pointer`

```

        add_compile_options("-fno-omit-frame-pointer")
        add_link_options("-fno-omit-frame-pointer")
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `REGEX`

```
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string(REGEX REPLACE ".*clang version ([0-9]+\\.[0-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `REPLACE`

```
execute_process(COMMAND ${CMAKE_CXX_COMPILER} --version OUTPUT_VARIABLE clang_full_version_string)
string(REGEX REPLACE ".*clang version ([0-9]+\\.[0-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `REQUIRED`

```
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RESULT_VARIABLE`

```
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
                OUT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RPM`

```
# https://cmake.org/cmake/help/latest/cpack_gen/rpm.html
# Specify the post-install script for RPM
# CPackRPM needs the absolute path of the file as C...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RULE_LAUNCH_COMPILE`

```
# if(CCACHE_FOUND)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less u...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RULE_LAUNCH_LINK`

```
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_COMPILE ccache)
#     set_property(GLOBAL PROPERTY RULE_LAUNCH_LINK ccache) # Less useful to do it for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Refers`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RelWithDebInfo`

```
    if (EXISTS "${CMAKE_SOURCE_DIR}/.git")
        set(default_build_type "RelWithDebInfo")
    else ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Release`

```

if ("${CMAKE_BUILD_TYPE}" STREQUAL "Release")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RocksDB`

```
find_package(roaring CONFIG REQUIRED)
find_package(RocksDB CONFIG REQUIRED)
find_package(simdjson CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SABIModule`

```
#        REQUIRED COMPONENTS Interpreter Development.Module
#        OPTIONAL_COMPONENTS Development.SABIModule)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SET`

```

cmake_policy(SET CMP0167 OLD)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SKBUILD`

```
# does not need to install the infinity target, config files and resources
if (SKBUILD)
    return()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SSE2NEON_INCLUDE_DIRS`

```
    # need this after highway and before simdcomp
    find_path(SSE2NEON_INCLUDE_DIRS "sse2neon/sse2neon.h")
    target_include_directories(sse2neon S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SSE4`

```
    if (X86_64)
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SSE4_2`

```
    elseif (SUPPORT_SSE42 EQUAL 0)
        message(STATUS "Compiled by SSE4_2")
        add_definitions(-msse4.2)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATIC`

```

find_library(STDCXX15_STATIC
        NAMES libstdc++.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATUS`

```
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
       ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STDCXX15EXP_STATIC`

```

find_library(STDCXX15EXP_STATIC
        NAMES libstdc++exp.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STDCXX15_STATIC`

```

find_library(STDCXX15_STATIC
        NAMES libstdc++.a
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STREQUAL`

```

if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STRING`

```
        set(CMAKE_TOOLCHAIN_FILE "$ENV{CMAKE_TOOLCHAIN_FILE}"
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STRINGS`

```
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Rel...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SUPPORT_AVX2`

```
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep AVX2"
                RESULT_VARIABLE SUPPORT_AVX2
                OUTPUT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SUPPORT_AVX512`

```
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep AVX512"
                RESULT_VARIABLE SUPPORT_AVX512
                OU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SUPPORT_SSE42`

```
        execute_process(COMMAND sh -c "sysctl -a machdep.cpu.features | grep SSE4.2"
                RESULT_VARIABLE SUPPORT_SSE42
                OUT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SYSTEM`

```

if (CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
    set(ARM64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Sanitizer`

```
            add_link_options(-fsanitize=address -fsanitize=leak)
            message(STATUS "Enable Address Sanitizer in target: infinity")
        el...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Specify`

```
# https://cmake.org/cmake/help/latest/cpack_gen/rpm.html
# Specify the post-install script for RPM
# CPackRPM needs the absolute path of the file as C...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGETS`

```
set(CMAKE_INSTALL_PREFIX /usr)
install(TARGETS infinity DESTINATION bin)
install(FILES conf/infinity.service DESTINATION lib/systemd/system)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TEST_DATA_PATH`

```

set(TEST_DATA_PATH ${CMAKE_SOURCE_DIR}/test/data)
set(CSV_DATA_PATH ${CMAKE_SOURCE_DIR}/third_party/zsv/data)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TGZ`

```
# Specify the package generators
set(CPACK_GENERATOR "RPM;DEB;TGZ")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TMP_DATA_PATH`

```
set(CSV_DATA_PATH ${CMAKE_SOURCE_DIR}/third_party/zsv/data)
set(TMP_DATA_PATH ${CMAKE_SOURCE_DIR}/tmp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TODO`

```
# set parameters for unit test coverage
# TODO: issue error "cannot merge previous GCDA file" when turn following switch.
# set(CMAKE_CXX_FLAGS "${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TRUE`

```

set(CMAKE_SUPPRESS_DEVELOPER_WARNINGS TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `The`

```
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native database built for LLM applicatio...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `This`

```
if (NOT CMAKE_GENERATOR STREQUAL "Ninja")
    message(FATAL_ERROR "This project requires the Ninja generator. Refers to https://cmake.org/cmake/help/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Thread`

```
            add_link_options(-fsanitize=thread)
            message(STATUS "Enable Thread Sanitizer in target: infinity")
        endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Thrift`

```
#find_package(turbobase64 CONFIG REQUIRED)
find_package(Thrift CONFIG REQUIRED)
#find_package(unofficial-curlpp CONFIG REQUIRED) # for s3
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `True`

```
# Enable CPack debug output
set(CPACK_PACKAGE_DEBUG True)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Typical`

```
# https://cmake.org/cmake/help/latest/cpack_gen/deb.html
# Add custom script to the control.tar.gz. Typical usage is for conffiles, postinst, postrm, ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `USING`

```
else ()
    message(STATUS "NOT USING INDEX_HANDLER")
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Using`

```
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
       ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `VCPKG_INCLUDE_DIRS`

```
set(VCPKG_PROJECT_ROOT "${CMAKE_CURRENT_BINARY_DIR}/vcpkg_installed")
file(GLOB VCPKG_INCLUDE_DIRS
        "${VCPKG_PROJECT_ROOT}/*/include"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VCPKG_PROJECT_ROOT`

```

set(VCPKG_PROJECT_ROOT "${CMAKE_CURRENT_BINARY_DIR}/vcpkg_installed")
file(GLOB VCPKG_INCLUDE_DIRS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VCPKG_ROOT`

```
        message(STATUS "Using vcpkg toolchain from environment: ${CMAKE_TOOLCHAIN_FILE}")
        # Fallback to VCPKG_ROOT for backward compatibility
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION`

```
cmake_minimum_required(VERSION 4.0.3...4.1.1)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION_EQUAL`

```

if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION_GREATER_EQUAL`

```
string(REGEX REPLACE ".*clang version ([0-9]+\\.[0-9]+).*" "\\1" CLANG_VERSION_STRING ${clang_full_version_string})
if (CLANG_VERSION_STRING VERSION_G...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VIT_VIT_CTPL_INCLUDE_DIRS`

```
find_package(unofficial-inih CONFIG REQUIRED)
find_path(VIT_VIT_CTPL_INCLUDE_DIRS "ctpl_stl.h")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Variable`

```
if (NOT INDEX_BUILD_METHOD STREQUAL "Variant")
    message(STATUS "Add Environment Variable INDEX_HANDLER")
    ADD_DEFINITIONS(-D INDEX_HANDLER)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Variant`

```

if (NOT INDEX_BUILD_METHOD STREQUAL "Variant")
    message(STATUS "Add Environment Variable INDEX_HANDLER")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Vcpkg`

```
        set(CMAKE_TOOLCHAIN_FILE "$ENV{CMAKE_TOOLCHAIN_FILE}"
                CACHE STRING "Vcpkg toolchain file")
        message(STATUS "Using vcpkg...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WANNING`

```
# Install target
# WANNING: If an absolute path is given, cpack will install the specific files on the host system (requires root permission) and then...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WARNING`

```

set(CMAKE_SUPPRESS_DEVELOPER_WARNINGS TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wall`

```
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter -Wno-unused-private-field")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Werror`

```
if (CLANG_VERSION_STRING VERSION_EQUAL 17)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Werror -Wno-asm-operand-widths -Wno-unused-command-line-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wextra`

```
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter -Wno-unused-private-field")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wno`

```
    add_link_options(-fuse-ld=mold)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wno-unused-parameter -Wno-unused-private-field")

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## X

### `X86_64`

```
elseif (CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|amd64)$")
    set(X86_64 TRUE)
endif ()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Y

### `You`

```

# You can disable jemalloc by passing the `-DENABLE_JEMALLOC=OFF` option to CMake.
option(ENABLE_JEMALLOC "Enable jemalloc support" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Z

### `Zhichang`

```
set(CPACK_PACKAGE_RELEASE 1)
set(CPACK_PACKAGE_CONTACT "Zhichang Yu <yuzhichang@gmail.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "The AI-native data...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
