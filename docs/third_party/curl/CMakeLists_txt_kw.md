# Keywords Index: CMakeLists.txt

**Source:** `third_party/curl/CMakeLists.txt`
**Total Keywords:** 500

---


## A

### `ADDRESS_FAMILY`

```
  set(CMAKE_EXTRA_INCLUDE_FILES "winsock2.h")
  check_type_size("ADDRESS_FAMILY" SIZEOF_ADDRESS_FAMILY)
  set(HAVE_ADDRESS_FAMILY ${HAVE_SIZEOF_ADDRES...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AIX`

```

# If we are on AIX, do the _ALL_SOURCE magic
if(CMAKE_SYSTEM_NAME STREQUAL "AIX")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AND`

```

if(NOT BUILD_SHARED_LIBS AND NOT BUILD_STATIC_LIBS)
  set(BUILD_STATIC_LIBS ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `API`

```
#   HAVE_QUICHE_CONN_SET_QLOG_FD: `quiche_conn_set_qlog_fd` present in quiche
#   HAVE_ECH: ECH API checks for OpenSSL, BoringSSL or wolfSSL
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND`

```
    add_definitions("-D_WIN32_WINNT=${CURL_TARGET_WINDOWS_VERSION}")
    list(APPEND CMAKE_REQUIRED_DEFINITIONS "-D_WIN32_WINNT=${CURL_TARGET_WINDOWS_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPLE`

```
unset(_target_flags)
if(APPLE)
  set(_target_flags "${_target_flags} APPLE")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARGN`

```
  # Needs to be a macro to allow this indirection
  if(${ARGN})
    set(_items ${_items} "${_label}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARMv7`

```
# fseeko may not exist with _FILE_OFFSET_BITS=64 but can exist with
# _FILE_OFFSET_BITS unset or 32 (e.g. Android ARMv7 with NDK 26b and API level < 2...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AWS`

```
mark_as_advanced(CURL_DISABLE_NEGOTIATE_AUTH)
option(CURL_DISABLE_AWS "Disable AWS-SIG4" OFF)
mark_as_advanced(CURL_DISABLE_AWS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Android`

```
# fseeko may not exist with _FILE_OFFSET_BITS=64 but can exist with
# _FILE_OFFSET_BITS unset or 32 (e.g. Android ARMv7 with NDK 26b and API level < 2...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Apple`

```
if(APPLE)
  cmake_dependent_option(CURL_USE_SECTRANSP "Enable Apple OS native SSL/TLS" OFF CURL_ENABLE_SSL OFF)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Assume`

```
        # Reading the LOCATION property on non-imported target will error out.
        # Assume the user will not need this information in the .pc fil...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AsynchDNS`

```
_add_if("zstd"          HAVE_ZSTD)
_add_if("AsynchDNS"     USE_ARES OR USE_THREADS_POSIX OR USE_THREADS_WIN32)
_add_if("IDN"           (HAVE_LIBIDN2 A...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Avoid`

```
  endif()
  # Avoid storing HAVE_WIN32_WINNT in CMake cache
  unset(HAVE_WIN32_WINNT CACHE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BEARSSL_INCLUDE_DIRS`

```
  list(APPEND CURL_LIBS ${BEARSSL_LIBRARIES})
  include_directories(${BEARSSL_INCLUDE_DIRS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BEARSSL_LIBRARIES`

```
  set(USE_BEARSSL ON)
  list(APPEND CURL_LIBS ${BEARSSL_LIBRARIES})
  include_directories(${BEARSSL_INCLUDE_DIRS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BOOL`

```
    # Force the feature off as this name is used as guard macro...
    set(ENABLE_IPV6 OFF CACHE BOOL "Enable IPv6 support" FORCE)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BORLAND`

```
# Disable warnings on Borland to avoid changing 3rd party code.
if(BORLAND)
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -w-")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BROTLI_FOUND`

```
  find_package(Brotli REQUIRED)
  if(BROTLI_FOUND)
    set(HAVE_BROTLI ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BROTLI_INCLUDE_DIRS`

```
    list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "libbrotlidec")
    include_directories(${BROTLI_INCLUDE_DIRS})
    list(APPEND CMAKE_REQUIRED_INCLUDES ${...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BROTLI_LIBRARIES`

```
    set(HAVE_BROTLI ON)
    list(APPEND CURL_LIBS ${BROTLI_LIBRARIES})
    list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "libbrotlidec")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_CURL_EXE`

```
option(PICKY_COMPILER "Enable picky compiler options" ON)
option(BUILD_CURL_EXE "Build curl executable" OFF)
option(BUILD_SHARED_LIBS "Build shared li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_LIBCURL_DOCS`

```

option(BUILD_LIBCURL_DOCS "Build libcurl man pages" OFF)
option(BUILD_MISC_DOCS "Build misc man pages (e.g. curl-config and mk-ca-bundle)" OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_MISC_DOCS`

```
option(BUILD_LIBCURL_DOCS "Build libcurl man pages" OFF)
option(BUILD_MISC_DOCS "Build misc man pages (e.g. curl-config and mk-ca-bundle)" OFF)
option...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_SHARED_LIBS`

```
option(BUILD_CURL_EXE "Build curl executable" OFF)
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
option(BUILD_STATIC_LIBS "Build static libra...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_STATIC_CURL`

```
option(BUILD_STATIC_LIBS "Build static libraries" ON)
option(BUILD_STATIC_CURL "Build curl executable with static libcurl" OFF)
option(ENABLE_ARES "En...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_STATIC_LIBS`

```
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
option(BUILD_STATIC_LIBS "Build static libraries" ON)
option(BUILD_STATIC_CURL "Build curl exec...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_TESTING`

```

cmake_dependent_option(BUILD_TESTING "Build tests"
  ON "PERL_FOUND;NOT CURL_DISABLE_TESTS"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Bad`

```
      if(NOT _lib)
        message(WARNING "Bad lib in library list: ${_libname}")
        continue()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Basic`

```
mark_as_advanced(CURL_DISABLE_COOKIES)
option(CURL_DISABLE_BASIC_AUTH "Disable Basic authentication" OFF)
mark_as_advanced(CURL_DISABLE_BASIC_AUTH)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BearSSL`

```
cmake_dependent_option(CURL_USE_MBEDTLS "Enable mbedTLS for SSL/TLS" OFF CURL_ENABLE_SSL OFF)
cmake_dependent_option(CURL_USE_BEARSSL "Enable BearSSL ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Bearer`

```
mark_as_advanced(CURL_DISABLE_BASIC_AUTH)
option(CURL_DISABLE_BEARER_AUTH "Disable Bearer authentication" OFF)
mark_as_advanced(CURL_DISABLE_BEARER_AU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Benoit`

```
###########################################################################
# by Tetetest and Sukender (Benoit Neil)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BerElement`

```
          BerValue *bvp = NULL;
          BerElement *bep = ber_init(bvp);
          ber_free(bep, 1);
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BerValue`

```
        {
          BerValue *bvp = NULL;
          BerElement *bep = ber_init(bvp);
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BoringSSL`

```
#   HAVE_QUICHE_CONN_SET_QLOG_FD: `quiche_conn_set_qlog_fd` present in quiche
#   HAVE_ECH: ECH API checks for OpenSSL, BoringSSL or wolfSSL
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Borland`

```

# Disable warnings on Borland to avoid changing 3rd party code.
if(BORLAND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Brotli`

```
if(CURL_BROTLI)
  find_package(Brotli REQUIRED)
  if(BROTLI_FOUND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Build`

```
option(PICKY_COMPILER "Enable picky compiler options" ON)
option(BUILD_CURL_EXE "Build curl executable" OFF)
option(BUILD_SHARED_LIBS "Build shared li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Building`

```
      # Windows XP is required for freeaddrinfo, getaddrinfo
      message(FATAL_ERROR "Building for Windows XP or newer is required.")
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CACHE`

```
# Must reside at the top of the script to work as expected.
get_cmake_property(_cache_vars CACHE_VARIABLES)
unset(_cmake_args)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CACHE_VARIABLES`

```
# Must reside at the top of the script to work as expected.
get_cmake_property(_cache_vars CACHE_VARIABLES)
unset(_cmake_args)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CARES_LIBRARIES`

```
  find_package(Cares REQUIRED)
  list(APPEND CURL_LIBS ${CARES_LIBRARIES})
  list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "libcares")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CASE`

```
check_symbol_exists("strtok_r"        "${CURL_INCLUDES};string.h" HAVE_STRTOK_R)
check_symbol_exists("strcasecmp"      "${CURL_INCLUDES};string.h" HAV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CAcert`

```
_add_if("PSL"           USE_LIBPSL)
_add_if("CAcert"        CURL_CA_EMBED_SET)
if(_items)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CLOCK_MONOTONIC`

```
if(NOT WIN32)
  # Check clock_gettime(CLOCK_MONOTONIC, x) support
  curl_internal_test(HAVE_CLOCK_GETTIME_MONOTONIC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_COMMAND`

```
    add_custom_target(curl_uninstall
      COMMAND ${CMAKE_COMMAND} -P "${CMAKE_CURRENT_BINARY_DIR}/CMake/cmake_uninstall.cmake")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_COMPILER_IS_GNUCC`

```
endif()
if(CMAKE_COMPILER_IS_GNUCC)
  set(_target_flags "${_target_flags} GCC")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CONFIGURE_DEPENDS`

```
  file(WRITE ${_output_file} ${_makefile_inc_text})
  set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${_input_file}")
endfunction()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CROSSCOMPILING`

```
endif()
if(CMAKE_CROSSCOMPILING)
  set(_target_flags "${_target_flags} CROSS")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_BINARY_DIR`

```
set(TARGETS_EXPORT_NAME "${PROJECT_NAME}Targets")
set(_generated_dir "${CMAKE_CURRENT_BINARY_DIR}/generated")
set(_project_config "${_generated_dir}/$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```

set(CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/CMake;${CMAKE_MODULE_PATH}")
include(Utilities)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_COMPILER`

```

if(CMAKE_C_COMPILER_TARGET)
  set(OS "\"${CMAKE_C_COMPILER_TARGET}\"")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_COMPILER_TARGET`

```

if(CMAKE_C_COMPILER_TARGET)
  set(OS "\"${CMAKE_C_COMPILER_TARGET}\"")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS`

```
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    set(CMAKE_C_FLAGS_RELEASE "${CMAKE_C_FLAGS_RELEASE} /MT")
    set(CMAK...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS_DEBUG`

```
    set(CMAKE_C_FLAGS_RELEASE "${CMAKE_C_FLAGS_RELEASE} /MT")
    set(CMAKE_C_FLAGS_DEBUG "${CMAKE_C_FLAGS_DEBUG} /MTd")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS_RELEASE`

```
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    set(CMAKE_C_FLAGS_RELEASE "${CMAKE_C_FLAGS_RELEASE} /MT")
    set(CMAK...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_IMPLICIT_LINK_LIBRARIES`

```

  foreach(_lib IN LISTS CMAKE_C_IMPLICIT_LINK_LIBRARIES CURL_LIBS)
    if(TARGET "${_lib}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_DEBUG_POSTFIX`

```
# For debug libs and exes, add "-d" postfix
if(NOT DEFINED CMAKE_DEBUG_POSTFIX)
  set(CMAKE_DEBUG_POSTFIX "-d")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_EXE_LINKER_FLAGS`

```
    set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} ${GSS_LDFLAGS}")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} ${GSS_LDFLA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_EXTRA_INCLUDE_FILES`

```

set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
check_type_size("sa_family_t" SIZEOF_SA_FAMILY_T)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_HOST_SYSTEM_NAME`

```
  message(STATUS "Cross-compiling: "
    "${CMAKE_HOST_SYSTEM_NAME}/${CMAKE_HOST_SYSTEM_PROCESSOR} -> "
    "${CMAKE_SYSTEM_NAME}/${CMAKE_SYSTEM_PROCE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_HOST_SYSTEM_PROCESSOR`

```
  message(STATUS "Cross-compiling: "
    "${CMAKE_HOST_SYSTEM_NAME}/${CMAKE_HOST_SYSTEM_PROCESSOR} -> "
    "${CMAKE_SYSTEM_NAME}/${CMAKE_SYSTEM_PROCE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_BINDIR`

```
  install(FILES "${CURL_BINARY_DIR}/curl-config"
    DESTINATION ${CMAKE_INSTALL_BINDIR}
    PERMISSIONS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_INCLUDEDIR`

```
  install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/include/curl"
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    FILES_MATCHING PATTERN "*.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_LIBDIR`

```

set(CURL_INSTALL_CMAKE_DIR "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}")
set(TARGETS_EXPORT_NAME "${PROJECT_NAME}Targets")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_PREFIX`

```
  set(VERSIONNUM              "${CURL_VERSION_NUM}")
  set(prefix                  "${CMAKE_INSTALL_PREFIX}")
  set(exec_prefix             "\${prefix...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_LBER_LIB`

```
  set(CMAKE_LDAP_LIB "ldap" CACHE STRING "Name or full path to ldap library")
  set(CMAKE_LBER_LIB "lber" CACHE STRING "Name or full path to lber libr...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_LDAP_INCLUDE_DIR`

```
    set(CMAKE_REQUIRED_INCLUDES_BAK ${CMAKE_REQUIRED_INCLUDES})
    set(CMAKE_LDAP_INCLUDE_DIR "" CACHE STRING "Path to LDAP include directory")
    i...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_LDAP_LIB`

```

  set(CMAKE_LDAP_LIB "ldap" CACHE STRING "Name or full path to ldap library")
  set(CMAKE_LBER_LIB "lber" CACHE STRING "Name or full path to lber lib...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_LIBRARY_ARCHITECTURE`

```
    endif()
    if(DEFINED CMAKE_LIBRARY_ARCHITECTURE)
      set(_libdir "${_libdir}/${CMAKE_LIBRARY_ARCHITECTURE}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MODULE_PATH`

```

set(CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/CMake;${CMAKE_MODULE_PATH}")
include(Utilities)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MSVC_RUNTIME_LIBRARY`

```
  if(CURL_STATIC_CRT)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    set(CMAKE_C_FLAGS_RELEASE "${CMAKE_C_FLAGS_RELEA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_RC_FLAGS`

```
  # Use the manifest embedded in the Windows Resource
  set(CMAKE_RC_FLAGS "${CMAKE_RC_FLAGS} -DCURL_EMBED_MANIFEST")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_REQUIRED_DEFINITIONS`

```
    add_definitions("-D_WIN32_WINNT=${CURL_TARGET_WINDOWS_VERSION}")
    list(APPEND CMAKE_REQUIRED_DEFINITIONS "-D_WIN32_WINNT=${CURL_TARGET_WINDOWS_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_REQUIRED_FLAGS`

```
      if(NOT DEFINED HAVE_GSS_C_NT_HOSTBASED_SERVICE)
        set(CMAKE_REQUIRED_FLAGS "${GSS_CFLAGS} ${GSS_LDFLAGS}")
        set(CMAKE_REQUIRED_LIBR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_REQUIRED_INCLUDES`

```

  set(CMAKE_REQUIRED_INCLUDES ${OPENSSL_INCLUDE_DIR})
  if(NOT DEFINED HAVE_BORINGSSL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_REQUIRED_INCLUDES_BAK`

```

    set(CMAKE_REQUIRED_INCLUDES_BAK ${CMAKE_REQUIRED_INCLUDES})
    set(CMAKE_LDAP_INCLUDE_DIR "" CACHE STRING "Path to LDAP include directory")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_REQUIRED_LIBRARIES`

```
    set(CMAKE_REQUIRED_INCLUDES ${GNUTLS_INCLUDE_DIRS})
    set(CMAKE_REQUIRED_LIBRARIES ${GNUTLS_LIBRARIES})
    check_symbol_exists("gnutls_srp_veri...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SHARED_LINKER_FLAGS`

```
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${GSS_CFLAGS}")
    set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} ${GSS_LDFLAGS}")
    set(CMAKE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_STATIC_LIBRARY_SUFFIX`

```
  # "a" (Linux) or "lib" (Windows)
  string(REPLACE "." "" libext "${CMAKE_STATIC_LIBRARY_SUFFIX}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_NAME`

```
    "${CMAKE_HOST_SYSTEM_NAME}/${CMAKE_HOST_SYSTEM_PROCESSOR} -> "
    "${CMAKE_SYSTEM_NAME}/${CMAKE_SYSTEM_PROCESSOR}")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_PREFIX_PATH`

```
  unset(_sys_libdirs)
  foreach(_libdir IN LISTS CMAKE_SYSTEM_PREFIX_PATH)
    if(_libdir MATCHES "/$")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_PROCESSOR`

```
    "${CMAKE_HOST_SYSTEM_NAME}/${CMAKE_HOST_SYSTEM_PROCESSOR} -> "
    "${CMAKE_SYSTEM_NAME}/${CMAKE_SYSTEM_PROCESSOR}")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_THREAD_LIBS_INIT`

```
    set(HAVE_PTHREAD_H ${CMAKE_USE_PTHREADS_INIT})
    list(APPEND CURL_LIBS ${CMAKE_THREAD_LIBS_INIT})
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_UNITY_BUILD_BATCH_SIZE`

```

if(NOT DEFINED CMAKE_UNITY_BUILD_BATCH_SIZE)
  set(CMAKE_UNITY_BUILD_BATCH_SIZE 0)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_USE_PTHREADS_INIT`

```
    find_package(Threads REQUIRED)
    set(USE_THREADS_POSIX ${CMAKE_USE_PTHREADS_INIT})
    set(HAVE_PTHREAD_H ${CMAKE_USE_PTHREADS_INIT})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_VERSION`

```
cmake_minimum_required(VERSION 3.7...3.16 FATAL_ERROR)
message(STATUS "Using CMake version ${CMAKE_VERSION}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMP0069`

```

  cmake_policy(SET CMP0069 NEW)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMake`

```

# Note: By default this CMake build script detects the version of some
# dependencies using `check_symbol_exists`. Those checks do not work in
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMakeDependentOption`

```
include(Macros)
include(CMakeDependentOption)
include(CheckCCompilerFlag)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMakePackageConfigHelpers`

```

  include(CMakePackageConfigHelpers)
  write_basic_package_version_file(
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMakePushCheckState`

```
# Include all the necessary files for macros
include(CMakePushCheckState)
include(CheckFunctionExists)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```
    add_custom_target(curl_uninstall
      COMMAND ${CMAKE_COMMAND} -P "${CMAKE_CURRENT_BINARY_DIR}/CMake/cmake_uninstall.cmake")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPATIBILITY`

```
    VERSION ${CURL_VERSION}
    COMPATIBILITY SameMajorVersion)
  file(READ "${_version_config}" _generated_version_config)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_DEFINITIONS`

```
if(ENABLE_DEBUG)
  set_property(DIRECTORY APPEND PROPERTY COMPILE_DEFINITIONS "DEBUGBUILD")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_FLAGS`

```
    # The Mac version of GCC warns about use of long double. Disable it.
    get_source_file_property(_mprintf_compile_flags "mprintf.c" COMPILE_FLAGS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIG`

```
  if(CURL_STATIC_CRT)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    set(CMAKE_C_FLAGS_RELEASE "${CMAKE_C_FLAGS_RELEA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIGURE_OPTIONS`

```
  # TODO: probably put a -D... options here?
  set(CONFIGURE_OPTIONS       "")
  set(CURLVERSION             "${CURL_VERSION}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COREFOUNDATION_FRAMEWORK`

```
if(_use_core_foundation_and_core_services)
  find_library(COREFOUNDATION_FRAMEWORK "CoreFoundation")
  mark_as_advanced(COREFOUNDATION_FRAMEWORK)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CORESERVICES_FRAMEWORK`

```
  mark_as_advanced(COREFOUNDATION_FRAMEWORK)
  find_library(CORESERVICES_FRAMEWORK "CoreServices")
  mark_as_advanced(CORESERVICES_FRAMEWORK)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CROSS`

```
endif()
if(CMAKE_CROSSCOMPILING)
  set(_target_flags "${_target_flags} CROSS")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CRT`

```
if(WIN32)
  option(CURL_STATIC_CRT "Build libcurl with static CRT on Windows (/MT)" OFF)
  if(CURL_STATIC_CRT)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL`

```
# dependencies using `check_symbol_exists`. Those checks do not work in
# the case that both CURL and its dependency are included as sub-projects
# in...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURLDEBUG`

```
option(ENABLE_DEBUG "Enable curl debug features" OFF)
option(ENABLE_CURLDEBUG "Enable TrackMemory feature" ${ENABLE_DEBUG})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURLVERSION`

```
  set(CONFIGURE_OPTIONS       "")
  set(CURLVERSION             "${CURL_VERSION}")
  set(VERSIONNUM              "${CURL_VERSION_NUM}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_BINARY_DIR`

```
  string(REPLACE "$(top_srcdir)"   "\${CURL_SOURCE_DIR}" _makefile_inc_text ${_makefile_inc_text})
  string(REPLACE "$(top_builddir)" "\${CURL_BINARY_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_BROTLI`

```

option(CURL_BROTLI "Use brotli" OFF)
set(HAVE_BROTLI OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_BUNDLE`

```
if(_curl_ca_bundle_supported)
  set(CURL_CA_BUNDLE "auto" CACHE
    STRING "Path to the CA bundle. Set 'none' to disable or 'auto' for auto-detection....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_BUNDLE_SET`

```
  else()
    set(CURL_CA_BUNDLE_SET TRUE)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_EMBED`

```
    STRING "Location of default CA path. Set 'none' to disable or 'auto' for auto-detection. Defaults to 'auto'.")
  set(CURL_CA_EMBED "" CACHE
    ST...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_EMBED_SET`

```

  set(CURL_CA_EMBED_SET FALSE)
  if(BUILD_CURL_EXE AND NOT CURL_CA_EMBED STREQUAL "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_FALLBACK`

```
    STRING "Path to the CA bundle. Set 'none' to disable or 'auto' for auto-detection. Defaults to 'auto'.")
  set(CURL_CA_FALLBACK OFF CACHE BOOL
   ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_PATH`

```
    "Set ON to use built-in CA store of TLS backend. Defaults to OFF")
  set(CURL_CA_PATH "auto" CACHE
    STRING "Location of default CA path. Set 'n...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_PATH_SET`

```
  else()
    set(CURL_CA_PATH_SET TRUE)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DEFAULT_SSL_BACKEND`

```

if(CURL_DEFAULT_SSL_BACKEND)
  set(_valid_default_ssl_backend FALSE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_`

```
option(ENABLE_ARES "Enable c-ares support" OFF)
option(CURL_DISABLE_INSTALL "Disable installation targets" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_ALTSVC`

```

option(CURL_DISABLE_ALTSVC "Disable alt-svc support" OFF)
mark_as_advanced(CURL_DISABLE_ALTSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_AWS`

```
mark_as_advanced(CURL_DISABLE_NEGOTIATE_AUTH)
option(CURL_DISABLE_AWS "Disable AWS-SIG4" OFF)
mark_as_advanced(CURL_DISABLE_AWS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_BASIC_AUTH`

```
mark_as_advanced(CURL_DISABLE_COOKIES)
option(CURL_DISABLE_BASIC_AUTH "Disable Basic authentication" OFF)
mark_as_advanced(CURL_DISABLE_BASIC_AUTH)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_BEARER_AUTH`

```
mark_as_advanced(CURL_DISABLE_BASIC_AUTH)
option(CURL_DISABLE_BEARER_AUTH "Disable Bearer authentication" OFF)
mark_as_advanced(CURL_DISABLE_BEARER_AU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_BINDLOCAL`

```
option(CURL_DISABLE_MQTT "Disable MQTT" OFF)
mark_as_advanced(CURL_DISABLE_BINDLOCAL)
option(CURL_DISABLE_BINDLOCAL "Disable local binding support" OF...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_COOKIES`

```
mark_as_advanced(CURL_DISABLE_SRP)
option(CURL_DISABLE_COOKIES "Disable cookies support" OFF)
mark_as_advanced(CURL_DISABLE_COOKIES)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_DICT`

```
mark_as_advanced(CURL_DISABLE_AWS)
option(CURL_DISABLE_DICT "Disable DICT" OFF)
mark_as_advanced(CURL_DISABLE_DICT)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
mark_as_advanced(CURL_DISABLE_BEARER_AUTH)
option(CURL_DISABLE_DIGEST_AUTH "Disable Digest authentication" OFF)
mark_as_advanced(CURL_DISABLE_DIGEST_A...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_DOH`

```
mark_as_advanced(CURL_DISABLE_DICT)
option(CURL_DISABLE_DOH "Disable DNS-over-HTTPS" OFF)
mark_as_advanced(CURL_DISABLE_DOH)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_FILE`

```
mark_as_advanced(CURL_DISABLE_DOH)
option(CURL_DISABLE_FILE "Disable FILE" OFF)
mark_as_advanced(CURL_DISABLE_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_FORM_API`

```
mark_as_advanced(CURL_DISABLE_FILE)
cmake_dependent_option(CURL_DISABLE_FORM_API "Disable form-api"
  OFF "NOT CURL_DISABLE_MIME"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_FTP`

```
mark_as_advanced(CURL_DISABLE_FORM_API)
option(CURL_DISABLE_FTP "Disable FTP" OFF)
mark_as_advanced(CURL_DISABLE_FTP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_GETOPTIONS`

```
mark_as_advanced(CURL_DISABLE_FTP)
option(CURL_DISABLE_GETOPTIONS "Disable curl_easy_options API for existing options to curl_easy_setopt" OFF)
mark_a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_GOPHER`

```
mark_as_advanced(CURL_DISABLE_GETOPTIONS)
option(CURL_DISABLE_GOPHER "Disable Gopher" OFF)
mark_as_advanced(CURL_DISABLE_GOPHER)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_HEADERS_API`

```
mark_as_advanced(CURL_DISABLE_GOPHER)
option(CURL_DISABLE_HEADERS_API "Disable headers-api support" OFF)
mark_as_advanced(CURL_DISABLE_HEADERS_API)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_HSTS`

```
mark_as_advanced(CURL_DISABLE_HEADERS_API)
option(CURL_DISABLE_HSTS "Disable HSTS support" OFF)
mark_as_advanced(CURL_DISABLE_HSTS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_HTTP`

```
mark_as_advanced(CURL_DISABLE_HSTS)
option(CURL_DISABLE_HTTP "Disable HTTP" OFF)
mark_as_advanced(CURL_DISABLE_HTTP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_HTTP_AUTH`

```
mark_as_advanced(CURL_DISABLE_HTTP)
option(CURL_DISABLE_HTTP_AUTH "Disable all HTTP authentication methods" OFF)
mark_as_advanced(CURL_DISABLE_HTTP_AU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_IMAP`

```
mark_as_advanced(CURL_DISABLE_HTTP_AUTH)
option(CURL_DISABLE_IMAP "Disable IMAP" OFF)
mark_as_advanced(CURL_DISABLE_IMAP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_INSTALL`

```
option(ENABLE_ARES "Enable c-ares support" OFF)
option(CURL_DISABLE_INSTALL "Disable installation targets" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_KERBEROS_AUTH`

```
mark_as_advanced(CURL_DISABLE_DIGEST_AUTH)
option(CURL_DISABLE_KERBEROS_AUTH "Disable Kerberos authentication" OFF)
mark_as_advanced(CURL_DISABLE_KERB...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_LDAP`

```
mark_as_advanced(CURL_DISABLE_IMAP)
option(CURL_DISABLE_LDAP "Disable LDAP" OFF)
mark_as_advanced(CURL_DISABLE_LDAP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_LDAPS`

```
mark_as_advanced(CURL_DISABLE_LDAP)
option(CURL_DISABLE_LDAPS "Disable LDAPS" ${CURL_DISABLE_LDAP})
mark_as_advanced(CURL_DISABLE_LDAPS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_LIBCURL_OPTION`

```
mark_as_advanced(CURL_DISABLE_LDAPS)
option(CURL_DISABLE_LIBCURL_OPTION "Disable --libcurl option from the curl tool" OFF)
mark_as_advanced(CURL_DISAB...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_MIME`

```
cmake_dependent_option(CURL_DISABLE_FORM_API "Disable form-api"
  OFF "NOT CURL_DISABLE_MIME"
  ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_MQTT`

```
mark_as_advanced(CURL_DISABLE_MIME)
option(CURL_DISABLE_MQTT "Disable MQTT" OFF)
mark_as_advanced(CURL_DISABLE_BINDLOCAL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_NEGOTIATE_AUTH`

```
mark_as_advanced(CURL_DISABLE_KERBEROS_AUTH)
option(CURL_DISABLE_NEGOTIATE_AUTH "Disable negotiate authentication" OFF)
mark_as_advanced(CURL_DISABLE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_NETRC`

```
mark_as_advanced(CURL_DISABLE_MQTT)
option(CURL_DISABLE_NETRC "Disable netrc parser" OFF)
mark_as_advanced(CURL_DISABLE_NETRC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_NTLM`

```
mark_as_advanced(CURL_DISABLE_NETRC)
option(CURL_DISABLE_NTLM "Disable NTLM support" OFF)
mark_as_advanced(CURL_DISABLE_NTLM)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG`

```
endif()
option(CURL_DISABLE_OPENSSL_AUTO_LOAD_CONFIG "Disable automatic loading of OpenSSL configuration" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_PARSEDATE`

```
mark_as_advanced(CURL_DISABLE_NTLM)
option(CURL_DISABLE_PARSEDATE "Disable date parsing" OFF)
mark_as_advanced(CURL_DISABLE_PARSEDATE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_POP3`

```
mark_as_advanced(CURL_DISABLE_PARSEDATE)
option(CURL_DISABLE_POP3 "Disable POP3" OFF)
mark_as_advanced(CURL_DISABLE_POP3)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_PROGRESS_METER`

```
mark_as_advanced(CURL_DISABLE_POP3)
option(CURL_DISABLE_PROGRESS_METER "Disable built-in progress meter" OFF)
mark_as_advanced(CURL_DISABLE_PROGRESS_M...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_PROXY`

```
mark_as_advanced(CURL_DISABLE_PROGRESS_METER)
option(CURL_DISABLE_PROXY "Disable proxy support" OFF)
mark_as_advanced(CURL_DISABLE_PROXY)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_RTSP`

```
mark_as_advanced(CURL_DISABLE_PROXY)
option(CURL_DISABLE_RTSP "Disable RTSP" OFF)
mark_as_advanced(CURL_DISABLE_SHA512_256)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_SHA512_256`

```
option(CURL_DISABLE_RTSP "Disable RTSP" OFF)
mark_as_advanced(CURL_DISABLE_SHA512_256)
option(CURL_DISABLE_SHA512_256 "Disable SHA-512/256 hash algori...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_SHUFFLE_DNS`

```
mark_as_advanced(CURL_DISABLE_RTSP)
option(CURL_DISABLE_SHUFFLE_DNS "Disable shuffle DNS feature" OFF)
mark_as_advanced(CURL_DISABLE_SHUFFLE_DNS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_SMB`

```
mark_as_advanced(CURL_DISABLE_SHUFFLE_DNS)
option(CURL_DISABLE_SMB "Disable SMB" OFF)
mark_as_advanced(CURL_DISABLE_SMB)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_SMTP`

```
mark_as_advanced(CURL_DISABLE_SMB)
option(CURL_DISABLE_SMTP "Disable SMTP" OFF)
mark_as_advanced(CURL_DISABLE_SMTP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_SOCKETPAIR`

```
mark_as_advanced(CURL_DISABLE_SMTP)
option(CURL_DISABLE_SOCKETPAIR "Disable use of socketpair for curl_multi_poll" OFF)
mark_as_advanced(CURL_DISABLE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_SRP`

```
mark_as_advanced(CURL_DISABLE_ALTSVC)
option(CURL_DISABLE_SRP "Disable TLS-SRP support" OFF)
mark_as_advanced(CURL_DISABLE_SRP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_TELNET`

```
mark_as_advanced(CURL_DISABLE_SOCKETPAIR)
option(CURL_DISABLE_TELNET "Disable Telnet" OFF)
mark_as_advanced(CURL_DISABLE_TELNET)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_TESTS`

```
cmake_dependent_option(BUILD_TESTING "Build tests"
  ON "PERL_FOUND;NOT CURL_DISABLE_TESTS"
  OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_TFTP`

```
mark_as_advanced(CURL_DISABLE_TELNET)
option(CURL_DISABLE_TFTP "Disable TFTP" OFF)
mark_as_advanced(CURL_DISABLE_TFTP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
mark_as_advanced(CURL_DISABLE_TFTP)
option(CURL_DISABLE_VERBOSE_STRINGS "Disable verbose strings" OFF)
mark_as_advanced(CURL_DISABLE_VERBOSE_STRINGS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_ENABLE_EXPORT_TARGET`

```

option(CURL_ENABLE_EXPORT_TARGET "Enable CMake export target" ON)
mark_as_advanced(CURL_ENABLE_EXPORT_TARGET)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_ENABLE_SSL`

```
# Check SSL libraries
option(CURL_ENABLE_SSL "Enable SSL support" ON)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_HAS_LTO`

```
  include(CheckIPOSupported)
  check_ipo_supported(RESULT CURL_HAS_LTO OUTPUT CURL_LTO_ERROR LANGUAGES C)
  if(CURL_HAS_LTO)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_INCLUDES`

```
if(WIN32)
  set(CURL_INCLUDES ${CURL_INCLUDES} "winsock2.h")
  set(CURL_INCLUDES ${CURL_INCLUDES} "ws2tcpip.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_INSTALL_CMAKE_DIR`

```

set(CURL_INSTALL_CMAKE_DIR "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}")
set(TARGETS_EXPORT_NAME "${PROJECT_NAME}Targets")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LIBDIRS`

```
set(CURL_LIBS "")
set(CURL_LIBDIRS "")
set(LIBCURL_PC_REQUIRES_PRIVATE "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LIBS`

```

# Initialize CURL_LIBS
set(CURL_LIBS "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LTO`

```
endif()
option(CURL_LTO "Enable compiler Link Time Optimizations" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LTO_ERROR`

```
  include(CheckIPOSupported)
  check_ipo_supported(RESULT CURL_HAS_LTO OUTPUT CURL_LTO_ERROR LANGUAGES C)
  if(CURL_HAS_LTO)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_SOURCE_DIR`

```

file(STRINGS "${CURL_SOURCE_DIR}/include/curl/curlver.h" _curl_version_h_contents REGEX "#define LIBCURL_VERSION( |_NUM )")
string(REGEX MATCH "#defi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_STATIC_CRT`

```
if(WIN32)
  option(CURL_STATIC_CRT "Build libcurl with static CRT on Windows (/MT)" OFF)
  if(CURL_STATIC_CRT)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_TARGET_WINDOWS_VERSION`

```

  set(CURL_TARGET_WINDOWS_VERSION "" CACHE STRING "Minimum target Windows version as hex string")
  if(CURL_TARGET_WINDOWS_VERSION)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_TEST_DEFINES`

```
    list(APPEND CMAKE_REQUIRED_DEFINITIONS "-D_WIN32_WINNT=${CURL_TARGET_WINDOWS_VERSION}")
    set(CURL_TEST_DEFINES "${CURL_TEST_DEFINES} -D_WIN32_W...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_TEST_OUTPUT`

```
  if(HAVE_WIN32_WINNT)
    string(REGEX MATCH ".*_WIN32_WINNT=0x[0-9a-fA-F]+" CURL_TEST_OUTPUT "${CURL_TEST_OUTPUT}")
    string(REGEX REPLACE ".*_WIN...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_BEARSSL`

```
cmake_dependent_option(CURL_USE_MBEDTLS "Enable mbedTLS for SSL/TLS" OFF CURL_ENABLE_SSL OFF)
cmake_dependent_option(CURL_USE_BEARSSL "Enable BearSSL ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_GNUTLS`

```
cmake_dependent_option(CURL_USE_WOLFSSL "Enable wolfSSL for SSL/TLS" OFF CURL_ENABLE_SSL OFF)
cmake_dependent_option(CURL_USE_GNUTLS "Enable GnuTLS fo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_GSASL`

```

option(CURL_USE_GSASL "Use libgsasl" OFF)
mark_as_advanced(CURL_USE_GSASL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_GSSAPI`

```

option(CURL_USE_GSSAPI "Use GSSAPI implementation" OFF)
mark_as_advanced(CURL_USE_GSSAPI)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_LIBPSL`

```
# libpsl
option(CURL_USE_LIBPSL "Use libpsl" OFF)
set(CURL_USE_LIBPSL OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_LIBSSH`

```
# libssh2
option(CURL_USE_LIBSSH2 "Use libssh2" OFF)  # FIXME: default is OFF in autotools
mark_as_advanced(CURL_USE_LIBSSH2)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_LIBSSH2`

```
# libssh2
option(CURL_USE_LIBSSH2 "Use libssh2" OFF)  # FIXME: default is OFF in autotools
mark_as_advanced(CURL_USE_LIBSSH2)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_LIBUV`

```
# libuv
option(CURL_USE_LIBUV "Use libuv for event-based tests" OFF)
if(CURL_USE_LIBUV)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_MBEDTLS`

```
endif()
cmake_dependent_option(CURL_USE_MBEDTLS "Enable mbedTLS for SSL/TLS" OFF CURL_ENABLE_SSL OFF)
cmake_dependent_option(CURL_USE_BEARSSL "Enable ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_OPENSSL`

```
endif()
cmake_dependent_option(CURL_USE_OPENSSL "Enable OpenSSL for SSL/TLS" ${_openssl_default} CURL_ENABLE_SSL OFF)
set(CURL_USE_OPENSSL OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_PKGCONFIG`

```
endif()
option(CURL_USE_PKGCONFIG "Enable pkg-config to detect dependencies" ${_curl_use_pkgconfig_default})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_RUSTLS`

```
cmake_dependent_option(CURL_USE_GNUTLS "Enable GnuTLS for SSL/TLS" OFF CURL_ENABLE_SSL OFF)
cmake_dependent_option(CURL_USE_RUSTLS "Enable Rustls for ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_SCHANNEL`

```
if(WIN32)
  cmake_dependent_option(CURL_USE_SCHANNEL "Enable Windows native SSL/TLS" OFF CURL_ENABLE_SSL OFF)
  option(CURL_WINDOWS_SSPI "Enable SSPI ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_SECTRANSP`

```
if(APPLE)
  cmake_dependent_option(CURL_USE_SECTRANSP "Enable Apple OS native SSL/TLS" OFF CURL_ENABLE_SSL OFF)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_WOLFSSH`

```
# wolfSSH
option(CURL_USE_WOLFSSH "Use wolfSSH" OFF)
mark_as_advanced(CURL_USE_WOLFSSH)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_USE_WOLFSSL`

```
cmake_dependent_option(CURL_USE_BEARSSL "Enable BearSSL for SSL/TLS" OFF CURL_ENABLE_SSL OFF)
cmake_dependent_option(CURL_USE_WOLFSSL "Enable wolfSSL ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_VERSION`

```

file(STRINGS "${CURL_SOURCE_DIR}/include/curl/curlver.h" _curl_version_h_contents REGEX "#define LIBCURL_VERSION( |_NUM )")
string(REGEX MATCH "#defi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_VERSION_NUM`

```
string(REGEX REPLACE "[^\"]+\"" "" CURL_VERSION ${CURL_VERSION})
string(REGEX MATCH "#define LIBCURL_VERSION_NUM 0x[0-9a-fA-F]+" CURL_VERSION_NUM ${_c...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_WERROR`

```

option(CURL_WERROR "Turn compiler warnings into errors" OFF)
option(PICKY_COMPILER "Enable picky compiler options" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_WINDOWS_SSPI`

```
  cmake_dependent_option(CURL_USE_SCHANNEL "Enable Windows native SSL/TLS" OFF CURL_ENABLE_SSL OFF)
  option(CURL_WINDOWS_SSPI "Enable SSPI on Windows...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_WITH_MULTI_SSL`

```
if(_enabled_ssl_options_count GREATER 1)
  set(CURL_WITH_MULTI_SSL ON)
elseif(_enabled_ssl_options_count EQUAL 0)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_ZSTD`

```

option(CURL_ZSTD "Use zstd" OFF)
set(HAVE_ZSTD OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CYGWIN`

```
endif()
if(CYGWIN)
  set(_target_flags "${_target_flags} CYGWIN")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Cares`

```
  set(USE_ARES 1)
  find_package(Cares REQUIRED)
  list(APPEND CURL_LIBS ${CARES_LIBRARIES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Check`

```
include(CMakeDependentOption)
include(CheckCCompilerFlag)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckCCompilerFlag`

```
include(CMakeDependentOption)
include(CheckCCompilerFlag)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckCSourceCompiles`

```
include(CheckTypeSize)
include(CheckCSourceCompiles)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckCSourceRuns`

```
  # On non-Windows and not cross-compiling, check for writable argv[]
  include(CheckCSourceRuns)
  check_c_source_runs("
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckFunctionExists`

```
include(CMakePushCheckState)
include(CheckFunctionExists)
include(CheckIncludeFile)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckIPOSupported`

```

  include(CheckIPOSupported)
  check_ipo_supported(RESULT CURL_HAS_LTO OUTPUT CURL_LTO_ERROR LANGUAGES C)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckIncludeFile`

```
include(CheckFunctionExists)
include(CheckIncludeFile)
include(CheckIncludeFiles)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckIncludeFiles`

```
include(CheckIncludeFile)
include(CheckIncludeFiles)
include(CheckLibraryExists)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckLibraryExists`

```
include(CheckIncludeFiles)
include(CheckLibraryExists)
include(CheckSymbolExists)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckStructHasMember`

```
if(ENABLE_IPV6 AND NOT WIN32)
  include(CheckStructHasMember)
  check_struct_has_member("struct sockaddr_in6" "sin6_addr" "netinet/in.h"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckSymbolExists`

```
include(CheckLibraryExists)
include(CheckSymbolExists)
include(CheckTypeSize)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckTypeSize`

```
include(CheckSymbolExists)
include(CheckTypeSize)
include(CheckCSourceCompiles)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Clear`

```

# Clear list and try to detect available protocols
unset(_items)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Collect`

```

# Collect command-line arguments for buildinfo.txt.
# Must reside at the top of the script to work as expected.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Config`

```

    find_library(SYSTEMCONFIGURATION_FRAMEWORK "SystemConfiguration")
    mark_as_advanced(SYSTEMCONFIGURATION_FRAMEWORK)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConfigVersion`

```
set(_project_config "${_generated_dir}/${PROJECT_NAME}Config.cmake")
set(_version_config "${_generated_dir}/${PROJECT_NAME}ConfigVersion.cmake")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Consumed`

```
  # Finally generate a "curl-config" matching this config.
  # Consumed variables:
  #   CC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CoreFoundation`

```
if(_use_core_foundation_and_core_services)
  find_library(COREFOUNDATION_FRAMEWORK "CoreFoundation")
  mark_as_advanced(COREFOUNDATION_FRAMEWORK)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CoreServices`

```
  mark_as_advanced(COREFOUNDATION_FRAMEWORK)
  find_library(CORESERVICES_FRAMEWORK "CoreServices")
  mark_as_advanced(CORESERVICES_FRAMEWORK)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Corresponds`

```

# Corresponds to HTTP_ONLY in lib/curl_setup.h
option(HTTP_ONLY "Disable all protocols except HTTP (This overrides all CURL_DISABLE_* options)" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Cross`

```
if(CMAKE_CROSSCOMPILING)
  message(STATUS "Cross-compiling: "
    "${CMAKE_HOST_SYSTEM_NAME}/${CMAKE_HOST_SYSTEM_PROCESSOR} -> "
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Crypto`

```
  # get our dependencies transitively.
  list(APPEND CURL_LIBS OpenSSL::SSL OpenSSL::Crypto)
  list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "openssl")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CurlSymbolHiding`

```

include(CurlSymbolHiding)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DCARES_NO_DEPRECATED`

```
  list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "libcares")
  add_definitions("-DCARES_NO_DEPRECATED")  # Ignore c-ares deprecation warnings
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DCURL_EMBED_MANIFEST`

```
  # Use the manifest embedded in the Windows Resource
  set(CMAKE_RC_FLAGS "${CMAKE_RC_FLAGS} -DCURL_EMBED_MANIFEST")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DCURL_STATICLIB`

```
  endif()
  set(LIBCURL_PC_CFLAGS_PRIVATE "-DCURL_STATICLIB")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEBUGBUILD`

```
if(ENABLE_DEBUG)
  set_property(DIRECTORY APPEND PROPERTY COMPILE_DEFINITIONS "DEBUGBUILD")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEFINED`

```
#
# For each of the above variables, if the variable is DEFINED (either
# to ON or OFF), the symbol detection is skipped.  If the variable is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DESTINATION`

```
  install(FILES "${CURL_BINARY_DIR}/curl-config"
    DESTINATION ${CMAKE_INSTALL_BINDIR}
    PERMISSIONS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DHAVE_CONFIG_H`

```

add_definitions("-DHAVE_CONFIG_H")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DHAVE_UINTPTR_T`

```
    endif()
    list(APPEND CMAKE_REQUIRED_DEFINITIONS "-DHAVE_UINTPTR_T")  # to pull in stdint.h (as of wolfSSL v5.5.4)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DICT`

```
mark_as_advanced(CURL_DISABLE_AWS)
option(CURL_DISABLE_DICT "Disable DICT" OFF)
mark_as_advanced(CURL_DISABLE_DICT)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DIRECTORY`

```
if(ENABLE_DEBUG)
  set_property(DIRECTORY APPEND PROPERTY COMPILE_DEFINITIONS "DEBUGBUILD")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DLDAP_DEPRECATED`

```

      list(APPEND CMAKE_REQUIRED_DEFINITIONS "-DLDAP_DEPRECATED=1")
      list(APPEND CMAKE_REQUIRED_LIBRARIES ${CMAKE_LDAP_LIB})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNEED_LBER_H`

```
      else()
        set(CURL_TEST_DEFINES "${CURL_TEST_DEFINES} -DNEED_LBER_H")
      endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNS`

```

cmake_dependent_option(ENABLE_THREADED_RESOLVER "Enable threaded DNS lookup"
  ON "NOT ENABLE_ARES"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DOPENSSL_ROOT_DIR`

```
  if(NOT HAVE_SSL_CTX_SET_QUIC_METHOD)
    message(FATAL_ERROR "QUIC support is missing in OpenSSL fork. Try setting -DOPENSSL_ROOT_DIR")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DUNICODE`

```
  if(ENABLE_UNICODE)
    add_definitions("-DUNICODE" "-D_UNICODE")
    if(MINGW)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_ALL_SOURCE`

```
if(CMAKE_SYSTEM_NAME STREQUAL "AIX")
  add_definitions("-D_ALL_SOURCE")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_CRT_NONSTDC_NO_DEPRECATE`

```

  add_definitions("-D_CRT_SECURE_NO_DEPRECATE" "-D_CRT_NONSTDC_NO_DEPRECATE")
  if(CMAKE_C_FLAGS MATCHES "/W[0-4]")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_CRT_SECURE_NO_DEPRECATE`

```

  add_definitions("-D_CRT_SECURE_NO_DEPRECATE" "-D_CRT_NONSTDC_NO_DEPRECATE")
  if(CMAKE_C_FLAGS MATCHES "/W[0-4]")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_FILE_OFFSET_BITS`

```
  set(_FILE_OFFSET_BITS 64)
  set(CMAKE_REQUIRED_FLAGS "-D_FILE_OFFSET_BITS=64")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_UNICODE`

```
  if(ENABLE_UNICODE)
    add_definitions("-DUNICODE" "-D_UNICODE")
    if(MINGW)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_WIN32_WINNT`

```
  if(CURL_TARGET_WINDOWS_VERSION)
    add_definitions("-D_WIN32_WINNT=${CURL_TARGET_WINDOWS_VERSION}")
    list(APPEND CMAKE_REQUIRED_DEFINITIONS "-D_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Debug`

```
  if(CURL_STATIC_CRT)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    set(CMAKE_C_FLAGS_RELEASE "${CMAKE_C_FLAGS_RELEA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Default`

```
  set(CURL_CA_BUNDLE "auto" CACHE
    STRING "Path to the CA bundle. Set 'none' to disable or 'auto' for auto-detection. Defaults to 'auto'.")
  set(C...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Defaults`

```
  set(CURL_CA_BUNDLE "auto" CACHE
    STRING "Path to the CA bundle. Set 'none' to disable or 'auto' for auto-detection. Defaults to 'auto'.")
  set(C...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Depend`

```
include(Macros)
include(CMakeDependentOption)
include(CheckCCompilerFlag)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Detect`

```

  # Detect actual value of _WIN32_WINNT and store as HAVE_WIN32_WINNT
  curl_internal_test(HAVE_WIN32_WINNT)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Dialog`

```

  # Workaround for MSVS10 to avoid the Dialog Hell
  # FIXME: This could be removed with future version of CMake.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Digest`

```
mark_as_advanced(CURL_DISABLE_BEARER_AUTH)
option(CURL_DISABLE_DIGEST_AUTH "Disable Digest authentication" OFF)
mark_as_advanced(CURL_DISABLE_DIGEST_A...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Disable`

```
option(ENABLE_ARES "Enable c-ares support" OFF)
option(CURL_DISABLE_INSTALL "Disable installation targets" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Dump`

```

function(curl_dumpvars)  # Dump all defined variables with their values
  message("::group::CMake Variable Dump")
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `ECH`

```
#   HAVE_QUICHE_CONN_SET_QLOG_FD: `quiche_conn_set_qlog_fd` present in quiche
#   HAVE_ECH: ECH API checks for OpenSSL, BoringSSL or wolfSSL
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_ARES`

```
option(BUILD_STATIC_CURL "Build curl executable with static libcurl" OFF)
option(ENABLE_ARES "Enable c-ares support" OFF)
option(CURL_DISABLE_INSTALL ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_CURLDEBUG`

```
option(ENABLE_DEBUG "Enable curl debug features" OFF)
option(ENABLE_CURLDEBUG "Enable TrackMemory feature" ${ENABLE_DEBUG})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_CURL_MANUAL`

```
option(BUILD_MISC_DOCS "Build misc man pages (e.g. curl-config and mk-ca-bundle)" OFF)
option(ENABLE_CURL_MANUAL "Build the man page for curl and enab...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_DEBUG`

```

option(ENABLE_DEBUG "Enable curl debug features" OFF)
option(ENABLE_CURLDEBUG "Enable TrackMemory feature" ${ENABLE_DEBUG})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_IPV6`

```

option(ENABLE_IPV6 "Enable IPv6 support" ON)
mark_as_advanced(ENABLE_IPV6)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_SHARED`

```
  if(BUILD_SHARED_LIBS)
    set(ENABLE_SHARED       "yes")
    set(LIBCURL_PC_REQUIRES "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_STATIC`

```
  if(BUILD_STATIC_LIBS)
    set(ENABLE_STATIC       "yes")
  else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_THREADED_RESOLVER`

```

cmake_dependent_option(ENABLE_THREADED_RESOLVER "Enable threaded DNS lookup"
  ON "NOT ENABLE_ARES"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_UNICODE`

```

  option(ENABLE_UNICODE "Use the Unicode version of the Windows API functions" OFF)
  if(ENABLE_UNICODE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_UNIX_SOCKETS`

```

option(ENABLE_UNIX_SOCKETS "Enable Unix domain sockets support" ON)
if(ENABLE_UNIX_SOCKETS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_WEBSOCKETS`

```

option(ENABLE_WEBSOCKETS "Enable WebSockets (experimental)" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EQUAL`

```
  get_property(_cache_var_helpstring CACHE ${_cache_var} PROPERTY HELPSTRING)
  if(_cache_var_helpstring STREQUAL "No help, variable specified on the ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXISTS`

```
          "/etc/ssl/cert.pem")
        if(EXISTS "${_search_ca_bundle_path}")
          message(STATUS "Found CA bundle: ${_search_ca_bundle_path}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXPORT`

```

option(CURL_ENABLE_EXPORT_TARGET "Enable CMake export target" ON)
mark_as_advanced(CURL_ENABLE_EXPORT_TARGET)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Earlier`

```
if(NOT MSVC OR (MSVC_VERSION GREATER_EQUAL 1900))
  # Earlier MSVC compilers had faulty snprintf implementations
  check_symbol_exists("snprintf" "std...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Enable`

```
option(CURL_WERROR "Turn compiler warnings into errors" OFF)
option(PICKY_COMPILER "Enable picky compiler options" ON)
option(BUILD_CURL_EXE "Build cu...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Enabled`

```
string(REPLACE ";" " " SSL_BACKENDS "${_items}")
message(STATUS "Enabled SSL backends: ${SSL_BACKENDS}")
if(CURL_DEFAULT_SSL_BACKEND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Ensure`

```

# Ensure that the OpenSSL fork actually supports QUIC.
macro(openssl_check_quic)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FALSE`

```
if(CURL_DEFAULT_SSL_BACKEND)
  set(_valid_default_ssl_backend FALSE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FATAL_ERROR`

```

cmake_minimum_required(VERSION 3.7...3.16 FATAL_ERROR)
message(STATUS "Using CMake version ${CMAKE_VERSION}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILE`

```
mark_as_advanced(CURL_DISABLE_DOH)
option(CURL_DISABLE_FILE "Disable FILE" OFF)
mark_as_advanced(CURL_DISABLE_FILE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILES`

```

set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
check_type_size("sa_family_t" SIZEOF_SA_FAMILY_T)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILES_MATCHING`

```
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    FILES_MATCHING PATTERN "*.h")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FIND`

```
  foreach(_libdir IN LISTS CURL_LIBDIRS)
    list(FIND _sys_libdirs "${_libdir}" _libdir_index)
    if(_libdir_index LESS 0)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FIXME`

```
if(MSVC)
  set(ENABLE_CURLDEBUG OFF)  # FIXME: TrackMemory + MSVC fails test 558 and 1330. Tested with static build, Debug mode.
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FORCE`

```
    # Force the feature off as this name is used as guard macro...
    set(ENABLE_IPV6 OFF CACHE BOOL "Enable IPv6 support" FORCE)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FTP`

```
mark_as_advanced(CURL_DISABLE_FORM_API)
option(CURL_DISABLE_FTP "Disable FTP" OFF)
mark_as_advanced(CURL_DISABLE_FTP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FTPS`

```
_add_if("FTP"           NOT CURL_DISABLE_FTP)
_add_if("FTPS"          NOT CURL_DISABLE_FTP AND _ssl_enabled)
_add_if("FILE"          NOT CURL_DISABLE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Features`

```
string(REPLACE ";" " " SUPPORT_FEATURES "${_items}")
message(STATUS "Features: ${SUPPORT_FEATURES}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FetchContent`

```
# the case that both CURL and its dependency are included as sub-projects
# in a larger build using `FetchContent`. To support that case, additional
#...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Finally`

```

  # Finally generate a "curl-config" matching this config.
  # Consumed variables:
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `First`

```
  elseif(_curl_ca_bundle_autodetect OR _curl_ca_path_autodetect)
    # First try auto-detecting a CA bundle, then a CA path

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `For`

```
#
# For each of the above variables, if the variable is DEFINED (either
# to ON or OFF), the symbol detection is skipped.  If the variable is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Force`

```
    message(WARNING "struct sockaddr_in6 not available, disabling IPv6 support")
    # Force the feature off as this name is used as guard macro...
  ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Found`

```
    string(TOLOWER "${CURL_TEST_OUTPUT}" HAVE_WIN32_WINNT)
    message(STATUS "Found _WIN32_WINNT=${HAVE_WIN32_WINNT}")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GCC`

```
if(CMAKE_COMPILER_IS_GNUCC)
  set(_target_flags "${_target_flags} GCC")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GLOB`

```
      set(_search_ca_path "/etc/ssl/certs")
      file(GLOB _curl_ca_files_found "${_search_ca_path}/[0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUInstallDirs`

```

include(GNUInstallDirs)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUTLS`

```
#   HAVE_OPENSSL_SRP: `SSL_CTX_set_srp_username` present in OpenSSL/wolfSSL
#   HAVE_GNUTLS_SRP: `gnutls_srp_verifier` present in GnuTLS
#   HAVE_SSL_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUTLS_FOUND`

```
    pkg_check_modules(GNUTLS "gnutls")
    if(GNUTLS_FOUND)
      set(GNUTLS_LIBRARIES ${GNUTLS_LINK_LIBRARIES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUTLS_INCLUDE_DIRS`

```
  list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "gnutls" "nettle")
  include_directories(${GNUTLS_INCLUDE_DIRS} ${NETTLE_INCLUDE_DIRS})
  link_directories($...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUTLS_LIBRARIES`

```
    if(GNUTLS_FOUND)
      set(GNUTLS_LIBRARIES ${GNUTLS_LINK_LIBRARIES})
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUTLS_LINK_LIBRARIES`

```
    if(GNUTLS_FOUND)
      set(GNUTLS_LIBRARIES ${GNUTLS_LINK_LIBRARIES})
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GOPHER`

```
mark_as_advanced(CURL_DISABLE_GETOPTIONS)
option(CURL_DISABLE_GOPHER "Disable Gopher" OFF)
mark_as_advanced(CURL_DISABLE_GOPHER)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GOPHERS`

```
_add_if("GOPHER"        NOT CURL_DISABLE_GOPHER)
_add_if("GOPHERS"       NOT CURL_DISABLE_GOPHER AND _ssl_enabled)
_add_if("POP3"          NOT CURL_DI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GREATER`

```
)
if(_enabled_ssl_options_count GREATER 1)
  set(CURL_WITH_MULTI_SSL ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GREATER_EQUAL`

```

if(NOT MSVC OR (MSVC_VERSION GREATER_EQUAL 1900))
  # Earlier MSVC compilers had faulty snprintf implementations
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GROUP_EXECUTE`

```
      OWNER_READ OWNER_WRITE OWNER_EXECUTE
      GROUP_READ GROUP_EXECUTE
      WORLD_READ WORLD_EXECUTE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GROUP_READ`

```
      OWNER_READ OWNER_WRITE OWNER_EXECUTE
      GROUP_READ GROUP_EXECUTE
      WORLD_READ WORLD_EXECUTE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS`

```
  set(CMAKE_REQUIRED_INCLUDES ${OPENSSL_INCLUDE_DIR})
  if(NOT DEFINED HAVE_BORINGSSL)
    check_symbol_exists("OPENSSL_IS_BORINGSSL" "openssl/base.h"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSSAPI`

```

option(CURL_USE_GSSAPI "Use GSSAPI implementation" OFF)
mark_as_advanced(CURL_USE_GSSAPI)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_CFLAGS`

```

    string(REPLACE ";" " " GSS_CFLAGS "${GSS_CFLAGS}")
    string(REPLACE ";" " " GSS_LDFLAGS "${GSS_LDFLAGS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_C_NT_HOSTBASED_SERVICE`

```

      if(NOT DEFINED HAVE_GSS_C_NT_HOSTBASED_SERVICE)
        set(CMAKE_REQUIRED_FLAGS "${GSS_CFLAGS} ${GSS_LDFLAGS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_FLAVOUR`

```

    if(GSS_FLAVOUR STREQUAL "MIT")
      set(_include_list "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_FOUND`

```

  set(HAVE_GSSAPI ${GSS_FOUND})
  if(GSS_FOUND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_INCLUDE_DIRS`

```
  if(GSS_FOUND)
    list(APPEND CMAKE_REQUIRED_INCLUDES ${GSS_INCLUDE_DIRS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_LDFLAGS`

```
    string(REPLACE ";" " " GSS_CFLAGS "${GSS_CFLAGS}")
    string(REPLACE ";" " " GSS_LDFLAGS "${GSS_LDFLAGS}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_LIBRARIES`

```
        set(CMAKE_REQUIRED_FLAGS "${GSS_CFLAGS} ${GSS_LDFLAGS}")
        set(CMAKE_REQUIRED_LIBRARIES ${GSS_LIBRARIES})
        check_symbol_exists("G...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSS_LIBRARY_DIRS`

```

    foreach(_dir IN LISTS GSS_LIBRARY_DIRS)
      set(GSS_LDFLAGS "${GSS_LDFLAGS} -L\"${_dir}\"")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GnuTLS`

```
#   HAVE_OPENSSL_SRP: `SSL_CTX_set_srp_username` present in OpenSSL/wolfSSL
#   HAVE_GNUTLS_SRP: `gnutls_srp_verifier` present in GnuTLS
#   HAVE_SSL_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Gopher`

```
mark_as_advanced(CURL_DISABLE_GETOPTIONS)
option(CURL_DISABLE_GOPHER "Disable Gopher" OFF)
mark_as_advanced(CURL_DISABLE_GOPHER)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `HAVE_ADDRESS_FAMILY`

```
  check_type_size("ADDRESS_FAMILY" SIZEOF_ADDRESS_FAMILY)
  set(HAVE_ADDRESS_FAMILY ${HAVE_SIZEOF_ADDRESS_FAMILY})
  set(CMAKE_EXTRA_INCLUDE_FILES "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_ALARM`

```
check_symbol_exists("memrchr"         "${CURL_INCLUDES};string.h" HAVE_MEMRCHR)
check_symbol_exists("alarm"           "${CURL_INCLUDES}" HAVE_ALARM)
c...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_APPLE_IDN`

```
    set(CMAKE_REQUIRED_LIBRARIES "icucore")
    check_symbol_exists("uidna_openUTS46" "unicode/uidna.h" HAVE_APPLE_IDN)
    cmake_pop_check_state()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_ARC4RANDOM`

```
check_symbol_exists("alarm"           "${CURL_INCLUDES}" HAVE_ALARM)
check_symbol_exists("arc4random"      "${CURL_INCLUDES};stdlib.h" HAVE_ARC4RANDOM...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_ARPA_INET_H`

```
check_include_file_concat("sys/xattr.h"      HAVE_SYS_XATTR_H)
check_include_file_concat("arpa/inet.h"      HAVE_ARPA_INET_H)
check_include_file_conca...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_ATOMIC`

```
    HAVE_FILE_OFFSET_BITS
    HAVE_ATOMIC
    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_AWSLC`

```
  endif()
  if(NOT DEFINED HAVE_AWSLC)
    check_symbol_exists("OPENSSL_IS_AWSLC" "openssl/base.h" HAVE_AWSLC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_BASENAME`

```
check_symbol_exists("fnmatch"         "${CURL_INCLUDES};fnmatch.h" HAVE_FNMATCH)
check_symbol_exists("basename"        "${CURL_INCLUDES};string.h" HAV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_BOOL_T`

```
    HAVE_IN_ADDR_T
    HAVE_BOOL_T
    STDC_HEADERS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_BORINGSSL`

```
  set(CMAKE_REQUIRED_INCLUDES ${OPENSSL_INCLUDE_DIR})
  if(NOT DEFINED HAVE_BORINGSSL)
    check_symbol_exists("OPENSSL_IS_BORINGSSL" "openssl/base.h"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_BROTLI`

```
option(CURL_BROTLI "Use brotli" OFF)
set(HAVE_BROTLI OFF)
if(CURL_BROTLI)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_BUILTIN_AVAILABLE`

```
  # Check compiler support of __builtin_available()
  curl_internal_test(HAVE_BUILTIN_AVAILABLE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_CLOCK_GETTIME_MONOTONIC`

```
  # Check clock_gettime(CLOCK_MONOTONIC, x) support
  curl_internal_test(HAVE_CLOCK_GETTIME_MONOTONIC)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_CLOSESOCKET`

```
check_symbol_exists("gettimeofday"    "${CURL_INCLUDES}" HAVE_GETTIMEOFDAY)
check_symbol_exists("closesocket"     "${CURL_INCLUDES}" HAVE_CLOSESOCKET)...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_C_FLAG_Wno_long_double`

```
  include(CheckCCompilerFlag)
  check_c_compiler_flag("-Wno-long-double" HAVE_C_FLAG_Wno_long_double)
  if(HAVE_C_FLAG_Wno_long_double)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_DECL_FSEEKO`

```
if(HAVE_FSEEKO)
  set(HAVE_DECL_FSEEKO 1)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_DIRENT_H`

```
check_include_file_concat("arpa/inet.h"      HAVE_ARPA_INET_H)
check_include_file_concat("dirent.h"         HAVE_DIRENT_H)
check_include_file_concat("...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_DISABLED_NONBLOCKING`

```
# Check for nonblocking
set(HAVE_DISABLED_NONBLOCKING 1)
if(HAVE_FIONBIO OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_ECH`

```
#   HAVE_QUICHE_CONN_SET_QLOG_FD: `quiche_conn_set_qlog_fd` present in quiche
#   HAVE_ECH: ECH API checks for OpenSSL, BoringSSL or wolfSSL
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_EVENTFD`

```
check_symbol_exists("pipe"            "${CURL_INCLUDES}" HAVE_PIPE)
check_symbol_exists("eventfd"         "${CURL_INCLUDES};sys/eventfd.h" HAVE_EVENTF...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FCNTL`

```
check_include_file_concat("dirent.h"         HAVE_DIRENT_H)
check_include_file_concat("fcntl.h"          HAVE_FCNTL_H)
check_include_file_concat("ifad...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FCNTL_H`

```
check_include_file_concat("dirent.h"         HAVE_DIRENT_H)
check_include_file_concat("fcntl.h"          HAVE_FCNTL_H)
check_include_file_concat("ifad...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FCNTL_O_NONBLOCK`

```
foreach(_curl_test IN ITEMS
    HAVE_FCNTL_O_NONBLOCK
    HAVE_IOCTLSOCKET
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FILE_OFFSET_BITS`

```
endif()
# off_t is sized later, after the HAVE_FILE_OFFSET_BITS test

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FIONBIO`

```
set(HAVE_DISABLED_NONBLOCKING 1)
if(HAVE_FIONBIO OR
   HAVE_IOCTLSOCKET OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FNMATCH`

```

check_symbol_exists("fnmatch"         "${CURL_INCLUDES};fnmatch.h" HAVE_FNMATCH)
check_symbol_exists("basename"        "${CURL_INCLUDES};string.h" HA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FREEADDRINFO`

```
check_symbol_exists("getifaddrs"      "${CURL_INCLUDES};stdlib.h" HAVE_GETIFADDRS)
check_symbol_exists("freeaddrinfo"    "${CURL_INCLUDES}" HAVE_FREEA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FSEEKO`

```
# so we need to test fseeko after testing for _FILE_OFFSET_BITS
check_symbol_exists("fseeko" "${CURL_INCLUDES};stdio.h" HAVE_FSEEKO)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FSETXATTR`

```

check_symbol_exists("fsetxattr" "${CURL_INCLUDES}" HAVE_FSETXATTR)
if(HAVE_FSETXATTR)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FSETXATTR_5`

```
if(HAVE_FSETXATTR)
  foreach(_curl_test IN ITEMS HAVE_FSETXATTR_5 HAVE_FSETXATTR_6)
    curl_internal_test(${_curl_test})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FSETXATTR_6`

```
if(HAVE_FSETXATTR)
  foreach(_curl_test IN ITEMS HAVE_FSETXATTR_5 HAVE_FSETXATTR_6)
    curl_internal_test(${_curl_test})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_FTRUNCATE`

```
check_symbol_exists("eventfd"         "${CURL_INCLUDES};sys/eventfd.h" HAVE_EVENTFD)
check_symbol_exists("ftruncate"       "${CURL_INCLUDES}" HAVE_FTR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETADDRINFO`

```
check_symbol_exists("siginterrupt"    "${CURL_INCLUDES};signal.h" HAVE_SIGINTERRUPT)
check_symbol_exists("getaddrinfo"     "${CURL_INCLUDES};stdlib.h;...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETEUID`

```
check_symbol_exists("getpwuid_r"      "${CURL_INCLUDES}" HAVE_GETPWUID_R)
check_symbol_exists("geteuid"         "${CURL_INCLUDES}" HAVE_GETEUID)
check...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R`

```

check_symbol_exists("gethostbyname_r" "${CURL_INCLUDES}" HAVE_GETHOSTBYNAME_R)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R_3`

```
    HAVE_O_NONBLOCK
    HAVE_GETHOSTBYNAME_R_3
    HAVE_GETHOSTBYNAME_R_5
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R_3_REENTRANT`

```
    HAVE_GETHOSTBYNAME_R_6
    HAVE_GETHOSTBYNAME_R_3_REENTRANT
    HAVE_GETHOSTBYNAME_R_5_REENTRANT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R_5`

```
    HAVE_GETHOSTBYNAME_R_3
    HAVE_GETHOSTBYNAME_R_5
    HAVE_GETHOSTBYNAME_R_6
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R_5_REENTRANT`

```
    HAVE_GETHOSTBYNAME_R_3_REENTRANT
    HAVE_GETHOSTBYNAME_R_5_REENTRANT
    HAVE_GETHOSTBYNAME_R_6_REENTRANT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R_6`

```
    HAVE_GETHOSTBYNAME_R_5
    HAVE_GETHOSTBYNAME_R_6
    HAVE_GETHOSTBYNAME_R_3_REENTRANT
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTBYNAME_R_6_REENTRANT`

```
    HAVE_GETHOSTBYNAME_R_5_REENTRANT
    HAVE_GETHOSTBYNAME_R_6_REENTRANT
    HAVE_IN_ADDR_T
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETHOSTNAME`

```

check_function_exists("gethostname" HAVE_GETHOSTNAME)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETIFADDRS`

```
check_symbol_exists("getaddrinfo"     "${CURL_INCLUDES};stdlib.h;string.h" HAVE_GETADDRINFO)
check_symbol_exists("getifaddrs"      "${CURL_INCLUDES};s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETPASS_R`

```
check_symbol_exists("sigsetjmp"       "${CURL_INCLUDES};setjmp.h" HAVE_SIGSETJMP)
check_symbol_exists("getpass_r"       "${CURL_INCLUDES}" HAVE_GETPAS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETPEERNAME`

```
check_symbol_exists("_fseeki64"       "${CURL_INCLUDES};stdio.h" HAVE__FSEEKI64)
check_symbol_exists("getpeername"     "${CURL_INCLUDES}" HAVE_GETPEER...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETPPID`

```
check_symbol_exists("fcntl"           "${CURL_INCLUDES}" HAVE_FCNTL)
check_symbol_exists("getppid"         "${CURL_INCLUDES}" HAVE_GETPPID)
check_symb...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETPWUID`

```
check_symbol_exists("getpass_r"       "${CURL_INCLUDES}" HAVE_GETPASS_R)
check_symbol_exists("getpwuid"        "${CURL_INCLUDES}" HAVE_GETPWUID)
check...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETPWUID_R`

```
check_symbol_exists("getpwuid"        "${CURL_INCLUDES}" HAVE_GETPWUID)
check_symbol_exists("getpwuid_r"      "${CURL_INCLUDES}" HAVE_GETPWUID_R)
chec...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETRLIMIT`

```
check_symbol_exists("if_nametoindex"  "${CURL_INCLUDES}" HAVE_IF_NAMETOINDEX)
check_symbol_exists("getrlimit"       "${CURL_INCLUDES}" HAVE_GETRLIMIT)...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETSOCKNAME`

```
check_symbol_exists("getpeername"     "${CURL_INCLUDES}" HAVE_GETPEERNAME)
check_symbol_exists("getsockname"     "${CURL_INCLUDES}" HAVE_GETSOCKNAME)
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GETTIMEOFDAY`

```

check_symbol_exists("gettimeofday"    "${CURL_INCLUDES}" HAVE_GETTIMEOFDAY)
check_symbol_exists("closesocket"     "${CURL_INCLUDES}" HAVE_CLOSESOCKET...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GLIBC_STRERROR_R`

```
foreach(_curl_test IN ITEMS
    HAVE_GLIBC_STRERROR_R
    HAVE_POSIX_STRERROR_R
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GMTIME_R`

```
check_symbol_exists("utime"           "${CURL_INCLUDES}" HAVE_UTIME)
check_symbol_exists("gmtime_r"        "${CURL_INCLUDES};stdlib.h;time.h" HAVE_GMT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GNUTLS_SRP`

```
#   HAVE_OPENSSL_SRP: `SSL_CTX_set_srp_username` present in OpenSSL/wolfSSL
#   HAVE_GNUTLS_SRP: `gnutls_srp_verifier` present in GnuTLS
#   HAVE_SSL_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GSSAPI`

```

  set(HAVE_GSSAPI ${GSS_FOUND})
  if(GSS_FOUND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GSSAPI_GSSAPI_GENERIC_H`

```
    check_include_file_concat("gssapi/gssapi.h" HAVE_GSSAPI_GSSAPI_H)
    check_include_file_concat("gssapi/gssapi_generic.h" HAVE_GSSAPI_GSSAPI_GENER...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GSSAPI_GSSAPI_H`

```

    check_include_file_concat("gssapi/gssapi.h" HAVE_GSSAPI_GSSAPI_H)
    check_include_file_concat("gssapi/gssapi_generic.h" HAVE_GSSAPI_GSSAPI_GENE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GSSAPI_GSSAPI_KRB5_H`

```
    check_include_file_concat("gssapi/gssapi_generic.h" HAVE_GSSAPI_GSSAPI_GENERIC_H)
    check_include_file_concat("gssapi/gssapi_krb5.h" HAVE_GSSAPI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_GSS_C_NT_HOSTBASED_SERVICE`

```

      if(NOT DEFINED HAVE_GSS_C_NT_HOSTBASED_SERVICE)
        set(CMAKE_REQUIRED_FLAGS "${GSS_CFLAGS} ${GSS_LDFLAGS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IDN2_H`

```
set(USE_LIBIDN2 OFF)
set(HAVE_IDN2_H OFF)
set(HAVE_LIBIDN2 OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IFADDRS_H`

```
check_include_file_concat("fcntl.h"          HAVE_FCNTL_H)
check_include_file_concat("ifaddrs.h"        HAVE_IFADDRS_H)
check_include_file_concat("io....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IF_NAMETOINDEX`

```
check_symbol_exists("getsockname"     "${CURL_INCLUDES}" HAVE_GETSOCKNAME)
check_symbol_exists("if_nametoindex"  "${CURL_INCLUDES}" HAVE_IF_NAMETOINDE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_INET_NTOP`

```
      if(HAVE_WIN32_WINNT LESS 0x0600)
        set(HAVE_INET_NTOP 0)
        set(HAVE_INET_PTON 0)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_INET_PTON`

```
        set(HAVE_INET_NTOP 0)
        set(HAVE_INET_PTON 0)
      else()  # Windows Vista or newer
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IN_ADDR_T`

```
    HAVE_GETHOSTBYNAME_R_6_REENTRANT
    HAVE_IN_ADDR_T
    HAVE_BOOL_T
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTLSOCKET`

```
    HAVE_FCNTL_O_NONBLOCK
    HAVE_IOCTLSOCKET
    HAVE_IOCTLSOCKET_CAMEL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTLSOCKET_CAMEL`

```
    HAVE_IOCTLSOCKET
    HAVE_IOCTLSOCKET_CAMEL
    HAVE_IOCTLSOCKET_CAMEL_FIONBIO
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTLSOCKET_CAMEL_FIONBIO`

```
    HAVE_IOCTLSOCKET_CAMEL
    HAVE_IOCTLSOCKET_CAMEL_FIONBIO
    HAVE_IOCTLSOCKET_FIONBIO
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTLSOCKET_CASE`

```
   HAVE_IOCTLSOCKET OR
   HAVE_IOCTLSOCKET_CASE OR
   HAVE_O_NONBLOCK)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTLSOCKET_FIONBIO`

```
    HAVE_IOCTLSOCKET_CAMEL_FIONBIO
    HAVE_IOCTLSOCKET_FIONBIO
    HAVE_IOCTL_FIONBIO
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTL_FIONBIO`

```
    HAVE_IOCTLSOCKET_FIONBIO
    HAVE_IOCTL_FIONBIO
    HAVE_IOCTL_SIOCGIFADDR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IOCTL_SIOCGIFADDR`

```
    HAVE_IOCTL_FIONBIO
    HAVE_IOCTL_SIOCGIFADDR
    HAVE_SETSOCKOPT_SO_NONBLOCK
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_IO_H`

```
check_include_file_concat("ifaddrs.h"        HAVE_IFADDRS_H)
check_include_file_concat("io.h"             HAVE_IO_H)
check_include_file_concat("libgen...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LBER_H`

```
    check_include_file_concat("ldap.h" HAVE_LDAP_H)
    check_include_file_concat("lber.h" HAVE_LBER_H)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LDAP_H`

```
    endif()
    check_include_file_concat("ldap.h" HAVE_LDAP_H)
    check_include_file_concat("lber.h" HAVE_LBER_H)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LDAP_INIT_FD`

```
      check_function_exists("ldap_url_parse" HAVE_LDAP_URL_PARSE)
      check_function_exists("ldap_init_fd" HAVE_LDAP_INIT_FD)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LDAP_SSL`

```
      if(NOT CURL_DISABLE_LDAPS)
        set(HAVE_LDAP_SSL ON)
      endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LDAP_SSL_H`

```

      check_include_file("ldap_ssl.h" HAVE_LDAP_SSL_H)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LDAP_URL_PARSE`

```

      check_function_exists("ldap_url_parse" HAVE_LDAP_URL_PARSE)
      check_function_exists("ldap_init_fd" HAVE_LDAP_INIT_FD)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBGEN_H`

```
check_include_file_concat("io.h"             HAVE_IO_H)
check_include_file_concat("libgen.h"         HAVE_LIBGEN_H)
check_include_file_concat("locale....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBIDN2`

```
set(HAVE_IDN2_H OFF)
set(HAVE_LIBIDN2 OFF)
if(USE_LIBIDN2 AND NOT USE_APPLE_IDN AND NOT USE_WIN32_IDN)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBLBER`

```
    if(HAVE_LIBLDAP)
      check_library_exists("${CMAKE_LDAP_LIB};${CMAKE_LBER_LIB}" "ber_init" "" HAVE_LIBLBER)
    else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBLDAP`

```
    set(CMAKE_REQUIRED_LIBRARIES ${OPENSSL_LIBRARIES})
    check_library_exists("${CMAKE_LDAP_LIB}" "ldap_init" "" HAVE_LIBLDAP)
    if(HAVE_LIBLDAP)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBRTMP`

```
  endif()
  openssl_check_symbol_exists("RTMP_Init" "librtmp/rtmp.h" HAVE_LIBRTMP "${_extra_libs}")
  cmake_pop_check_state()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBSOCKET`

```
# Check for all needed libraries
check_library_exists("socket" "connect" "" HAVE_LIBSOCKET)
if(HAVE_LIBSOCKET)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LIBZ`

```

set(HAVE_LIBZ OFF)
set(USE_ZLIB OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LINUX_TCP_H`

```
check_include_file_concat("netinet/udp.h"    HAVE_NETINET_UDP_H)
check_include_file("linux/tcp.h"      HAVE_LINUX_TCP_H)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LOCALE_H`

```
check_include_file_concat("libgen.h"         HAVE_LIBGEN_H)
check_include_file_concat("locale.h"         HAVE_LOCALE_H)
check_include_file_concat("net...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_LONGLONG`

```
if(SIZEOF_LONG_LONG)
  set(HAVE_LONGLONG 1)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_MACH_ABSOLUTE_TIME`

```
endif()
check_function_exists("mach_absolute_time" HAVE_MACH_ABSOLUTE_TIME)
check_symbol_exists("inet_ntop" "${CURL_INCLUDES};stdlib.h;string.h" HAVE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_MANUAL_TOOLS`

```
  if(PERL_FOUND)
    set(HAVE_MANUAL_TOOLS ON)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_MEMRCHR`

```
check_symbol_exists("strcmpi"         "${CURL_INCLUDES};string.h" HAVE_STRCMPI)
check_symbol_exists("memrchr"         "${CURL_INCLUDES};string.h" HAVE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_NETDB_H`

```
check_include_file_concat("net/if.h"         HAVE_NET_IF_H)
check_include_file_concat("netdb.h"          HAVE_NETDB_H)
check_include_file_concat("neti...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_NETINET_IN_H`

```
check_include_file_concat("netdb.h"          HAVE_NETDB_H)
check_include_file_concat("netinet/in.h"     HAVE_NETINET_IN_H)
check_include_file_concat("...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_NETINET_TCP_H`

```
check_include_file_concat("netinet/in.h"     HAVE_NETINET_IN_H)
check_include_file_concat("netinet/tcp.h"    HAVE_NETINET_TCP_H)
check_include_file_co...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_NETINET_UDP_H`

```
check_include_file_concat("netinet/tcp.h"    HAVE_NETINET_TCP_H)
check_include_file_concat("netinet/udp.h"    HAVE_NETINET_UDP_H)
check_include_file("...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_NET_IF_H`

```
check_include_file_concat("locale.h"         HAVE_LOCALE_H)
check_include_file_concat("net/if.h"         HAVE_NET_IF_H)
check_include_file_concat("net...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_OLD_GSSMIT`

```
      if(NOT HAVE_GSS_C_NT_HOSTBASED_SERVICE)
        set(HAVE_OLD_GSSMIT ON)
      endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_OPENDIR`

```
check_symbol_exists("basename"        "${CURL_INCLUDES};string.h" HAVE_BASENAME)
check_symbol_exists("opendir"         "${CURL_INCLUDES};dirent.h" HAV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_OPENSSL_SRP`

```
#   HAVE_SSL_SET0_WBIO: `SSL_set0_wbio` present in OpenSSL/wolfSSL
#   HAVE_OPENSSL_SRP: `SSL_CTX_set_srp_username` present in OpenSSL/wolfSSL
#   HAV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_O_NONBLOCK`

```
    HAVE_SETSOCKOPT_SO_NONBLOCK
    HAVE_O_NONBLOCK
    HAVE_GETHOSTBYNAME_R_3
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_PIPE`

```
check_symbol_exists("freeaddrinfo"    "${CURL_INCLUDES}" HAVE_FREEADDRINFO)
check_symbol_exists("pipe"            "${CURL_INCLUDES}" HAVE_PIPE)
check_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_POLL_H`

```

check_include_file_concat("poll.h"           HAVE_POLL_H)
check_include_file_concat("pwd.h"            HAVE_PWD_H)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_POSIX_STRERROR_R`

```
    HAVE_GLIBC_STRERROR_R
    HAVE_POSIX_STRERROR_R
    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_PTHREAD_H`

```
    set(USE_THREADS_POSIX ${CMAKE_USE_PTHREADS_INIT})
    set(HAVE_PTHREAD_H ${CMAKE_USE_PTHREADS_INIT})
    list(APPEND CURL_LIBS ${CMAKE_THREAD_LIBS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_PWD_H`

```
check_include_file_concat("poll.h"           HAVE_POLL_H)
check_include_file_concat("pwd.h"            HAVE_PWD_H)
check_include_file_concat("stdatomi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_QUICHE_CONN_SET_QLOG_FD`

```
#   HAVE_SSL_CTX_SET_QUIC_METHOD: `SSL_CTX_set_quic_method` present in OpenSSL/wolfSSL
#   HAVE_QUICHE_CONN_SET_QLOG_FD: `quiche_conn_set_qlog_fd` pre...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_RECV`

```
check_symbol_exists("socketpair"      "${CURL_INCLUDES}" HAVE_SOCKETPAIR)
check_symbol_exists("recv"            "${CURL_INCLUDES}" HAVE_RECV)
check_sy...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SA_FAMILY_T`

```
check_type_size("sa_family_t" SIZEOF_SA_FAMILY_T)
set(HAVE_SA_FAMILY_T ${HAVE_SIZEOF_SA_FAMILY_T})
set(CMAKE_EXTRA_INCLUDE_FILES "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SCHED_YIELD`

```
check_symbol_exists("socket"          "${CURL_INCLUDES}" HAVE_SOCKET)
check_symbol_exists("sched_yield"     "${CURL_INCLUDES};sched.h" HAVE_SCHED_YIEL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SELECT`

```
check_symbol_exists("sendmsg"         "${CURL_INCLUDES}" HAVE_SENDMSG)
check_symbol_exists("select"          "${CURL_INCLUDES}" HAVE_SELECT)
check_sym...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SEND`

```
check_symbol_exists("recv"            "${CURL_INCLUDES}" HAVE_RECV)
check_symbol_exists("send"            "${CURL_INCLUDES}" HAVE_SEND)
check_symbol_e...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SENDMSG`

```
check_symbol_exists("send"            "${CURL_INCLUDES}" HAVE_SEND)
check_symbol_exists("sendmsg"         "${CURL_INCLUDES}" HAVE_SENDMSG)
check_symbo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SETLOCALE`

```
check_symbol_exists("getrlimit"       "${CURL_INCLUDES}" HAVE_GETRLIMIT)
check_symbol_exists("setlocale"       "${CURL_INCLUDES}" HAVE_SETLOCALE)
chec...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SETMODE`

```
check_symbol_exists("setlocale"       "${CURL_INCLUDES}" HAVE_SETLOCALE)
check_symbol_exists("setmode"         "${CURL_INCLUDES}" HAVE_SETMODE)
check_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SETRLIMIT`

```
check_symbol_exists("setmode"         "${CURL_INCLUDES}" HAVE_SETMODE)
check_symbol_exists("setrlimit"       "${CURL_INCLUDES}" HAVE_SETRLIMIT)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SETSOCKOPT_SO_NONBLOCK`

```
    HAVE_IOCTL_SIOCGIFADDR
    HAVE_SETSOCKOPT_SO_NONBLOCK
    HAVE_O_NONBLOCK
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIGACTION`

```
check_symbol_exists("strerror_r"      "${CURL_INCLUDES};stdlib.h;string.h" HAVE_STRERROR_R)
check_symbol_exists("sigaction"       "signal.h" HAVE_SIGA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIGINTERRUPT`

```
check_symbol_exists("sigaction"       "signal.h" HAVE_SIGACTION)
check_symbol_exists("siginterrupt"    "${CURL_INCLUDES};signal.h" HAVE_SIGINTERRUPT)
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIGNAL`

```

check_symbol_exists("signal"          "${CURL_INCLUDES};signal.h" HAVE_SIGNAL)
check_symbol_exists("strtoll"         "${CURL_INCLUDES};stdlib.h" HAVE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIGSETJMP`

```
check_symbol_exists("closesocket"     "${CURL_INCLUDES}" HAVE_CLOSESOCKET)
check_symbol_exists("sigsetjmp"       "${CURL_INCLUDES};setjmp.h" HAVE_SIGS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIZEOF_ADDRESS_FAMILY`

```
  check_type_size("ADDRESS_FAMILY" SIZEOF_ADDRESS_FAMILY)
  set(HAVE_ADDRESS_FAMILY ${HAVE_SIZEOF_ADDRESS_FAMILY})
  set(CMAKE_EXTRA_INCLUDE_FILES "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIZEOF_SA_FAMILY_T`

```
check_type_size("sa_family_t" SIZEOF_SA_FAMILY_T)
set(HAVE_SA_FAMILY_T ${HAVE_SIZEOF_SA_FAMILY_T})
set(CMAKE_EXTRA_INCLUDE_FILES "")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SIZEOF_SSIZE_T`

```
check_type_size("suseconds_t" SIZEOF_SUSECONDS_T)
if(NOT HAVE_SIZEOF_SSIZE_T)
  if(SIZEOF_LONG EQUAL SIZEOF_SIZE_T)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SNPRINTF`

```
  # Earlier MSVC compilers had faulty snprintf implementations
  check_symbol_exists("snprintf" "stdio.h" HAVE_SNPRINTF)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SOCKADDR_IN6_SIN6_ADDR`

```
  check_struct_has_member("struct sockaddr_in6" "sin6_addr" "netinet/in.h"
                          HAVE_SOCKADDR_IN6_SIN6_ADDR)
  check_struct_has_m...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID`

```
  check_struct_has_member("struct sockaddr_in6" "sin6_scope_id" "netinet/in.h"
                          HAVE_SOCKADDR_IN6_SIN6_SCOPE_ID)
  if(NOT HAV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SOCKET`

```
check_symbol_exists("opendir"         "${CURL_INCLUDES};dirent.h" HAVE_OPENDIR)
check_symbol_exists("socket"          "${CURL_INCLUDES}" HAVE_SOCKET)
...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SOCKETPAIR`

```
check_symbol_exists("sched_yield"     "${CURL_INCLUDES};sched.h" HAVE_SCHED_YIELD)
check_symbol_exists("socketpair"      "${CURL_INCLUDES}" HAVE_SOCKE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SSL_CTX_SET_QUIC_METHOD`

```
#   HAVE_GNUTLS_SRP: `gnutls_srp_verifier` present in GnuTLS
#   HAVE_SSL_CTX_SET_QUIC_METHOD: `SSL_CTX_set_quic_method` present in OpenSSL/wolfSSL
# ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SSL_SET0_WBIO`

```
# The following variables are available:
#   HAVE_SSL_SET0_WBIO: `SSL_set0_wbio` present in OpenSSL/wolfSSL
#   HAVE_OPENSSL_SRP: `SSL_CTX_set_srp_use...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STDATOMIC_H`

```
check_include_file_concat("pwd.h"            HAVE_PWD_H)
check_include_file_concat("stdatomic.h"      HAVE_STDATOMIC_H)
check_include_file_concat("std...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STDBOOL_H`

```
check_include_file_concat("stdatomic.h"      HAVE_STDATOMIC_H)
check_include_file_concat("stdbool.h"        HAVE_STDBOOL_H)
check_include_file_concat(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRCASECMP`

```
check_symbol_exists("strtok_r"        "${CURL_INCLUDES};string.h" HAVE_STRTOK_R)
check_symbol_exists("strcasecmp"      "${CURL_INCLUDES};string.h" HAV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRCMPI`

```
check_symbol_exists("stricmp"         "${CURL_INCLUDES};string.h" HAVE_STRICMP)
check_symbol_exists("strcmpi"         "${CURL_INCLUDES};string.h" HAVE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRDUP`

```
check_symbol_exists("select"          "${CURL_INCLUDES}" HAVE_SELECT)
check_symbol_exists("strdup"          "${CURL_INCLUDES};string.h" HAVE_STRDUP)
c...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRERROR_R`

```
check_symbol_exists("strtoll"         "${CURL_INCLUDES};stdlib.h" HAVE_STRTOLL)
check_symbol_exists("strerror_r"      "${CURL_INCLUDES};stdlib.h;strin...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRICMP`

```
check_symbol_exists("strcasecmp"      "${CURL_INCLUDES};string.h" HAVE_STRCASECMP)
check_symbol_exists("stricmp"         "${CURL_INCLUDES};string.h" H...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRINGS_H`

```
check_include_file_concat("stdbool.h"        HAVE_STDBOOL_H)
check_include_file_concat("strings.h"        HAVE_STRINGS_H)
check_include_file_concat("s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STROPTS_H`

```
check_include_file_concat("strings.h"        HAVE_STRINGS_H)
check_include_file_concat("stropts.h"        HAVE_STROPTS_H)
check_include_file_concat("t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRTOK_R`

```
check_symbol_exists("strdup"          "${CURL_INCLUDES};string.h" HAVE_STRDUP)
check_symbol_exists("strtok_r"        "${CURL_INCLUDES};string.h" HAVE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_STRTOLL`

```
check_symbol_exists("signal"          "${CURL_INCLUDES};signal.h" HAVE_SIGNAL)
check_symbol_exists("strtoll"         "${CURL_INCLUDES};stdlib.h" HAVE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SUSECONDS_T`

```
if(SIZEOF_SUSECONDS_T)
  set(HAVE_SUSECONDS_T 1)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_EVENTFD_H`

```

check_include_file_concat("sys/eventfd.h"    HAVE_SYS_EVENTFD_H)
check_include_file_concat("sys/filio.h"      HAVE_SYS_FILIO_H)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_FILIO_H`

```
check_include_file_concat("sys/eventfd.h"    HAVE_SYS_EVENTFD_H)
check_include_file_concat("sys/filio.h"      HAVE_SYS_FILIO_H)
check_include_file_con...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_IOCTL_H`

```
check_include_file_concat("sys/wait.h"       HAVE_SYS_WAIT_H)
check_include_file_concat("sys/ioctl.h"      HAVE_SYS_IOCTL_H)
check_include_file_concat...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_PARAM_H`

```
check_include_file_concat("sys/ioctl.h"      HAVE_SYS_IOCTL_H)
check_include_file_concat("sys/param.h"      HAVE_SYS_PARAM_H)
check_include_file_conca...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_POLL_H`

```
check_include_file_concat("sys/param.h"      HAVE_SYS_PARAM_H)
check_include_file_concat("sys/poll.h"       HAVE_SYS_POLL_H)
check_include_file_concat...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_RESOURCE_H`

```
check_include_file_concat("sys/poll.h"       HAVE_SYS_POLL_H)
check_include_file_concat("sys/resource.h"   HAVE_SYS_RESOURCE_H)
check_include_file_con...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_SELECT_H`

```
check_include_file_concat("sys/resource.h"   HAVE_SYS_RESOURCE_H)
check_include_file_concat("sys/select.h"     HAVE_SYS_SELECT_H)
check_include_file_c...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_SOCKET_H`

```
check_include_file_concat("sys/select.h"     HAVE_SYS_SELECT_H)
check_include_file_concat("sys/socket.h"     HAVE_SYS_SOCKET_H)
check_include_file_con...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_SOCKIO_H`

```
check_include_file_concat("sys/socket.h"     HAVE_SYS_SOCKET_H)
check_include_file_concat("sys/sockio.h"     HAVE_SYS_SOCKIO_H)
check_include_file_con...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_STAT_H`

```
check_include_file_concat("sys/sockio.h"     HAVE_SYS_SOCKIO_H)
check_include_file_concat("sys/stat.h"       HAVE_SYS_STAT_H)
check_include_file_conca...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_TIME_H`

```
check_include_file_concat("sys/stat.h"       HAVE_SYS_STAT_H)
check_include_file_concat("sys/time.h"       HAVE_SYS_TIME_H)
check_include_file_concat(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_TYPES_H`

```
      endif()
      if(HAVE_SYS_TYPES_H)
        list(APPEND _header_list "sys/types.h")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_UN_H`

```
check_include_file_concat("sys/types.h"      HAVE_SYS_TYPES_H)
check_include_file_concat("sys/un.h"         HAVE_SYS_UN_H)
check_include_file_concat("...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_UTIME_H`

```
check_include_file_concat("sys/un.h"         HAVE_SYS_UN_H)
check_include_file_concat("sys/utime.h"      HAVE_SYS_UTIME_H)
check_include_file_concat("...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_WAIT_H`

```
check_include_file_concat("sys/filio.h"      HAVE_SYS_FILIO_H)
check_include_file_concat("sys/wait.h"       HAVE_SYS_WAIT_H)
check_include_file_concat...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_SYS_XATTR_H`

```
check_include_file_concat("sys/utime.h"      HAVE_SYS_UTIME_H)
check_include_file_concat("sys/xattr.h"      HAVE_SYS_XATTR_H)
check_include_file_conca...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_TERMIOS_H`

```
check_include_file_concat("termio.h"         HAVE_TERMIO_H)
check_include_file_concat("termios.h"        HAVE_TERMIOS_H)
check_include_file_concat("un...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_TERMIO_H`

```
check_include_file_concat("stropts.h"        HAVE_STROPTS_H)
check_include_file_concat("termio.h"         HAVE_TERMIO_H)
check_include_file_concat("te...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_UNISTD_H`

```
check_include_file_concat("termios.h"        HAVE_TERMIOS_H)
check_include_file_concat("unistd.h"         HAVE_UNISTD_H)
check_include_file_concat("ut...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_UTIME`

```
check_include_file_concat("unistd.h"         HAVE_UNISTD_H)
check_include_file_concat("utime.h"          HAVE_UTIME_H)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_UTIMES`

```
check_symbol_exists("getppid"         "${CURL_INCLUDES}" HAVE_GETPPID)
check_symbol_exists("utimes"          "${CURL_INCLUDES}" HAVE_UTIMES)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_UTIME_H`

```
check_include_file_concat("unistd.h"         HAVE_UNISTD_H)
check_include_file_concat("utime.h"          HAVE_UTIME_H)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_UV_H`

```
    set(USE_LIBUV ON)
    set(HAVE_UV_H ON)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_WIN32_WINNT`

```

  # Detect actual value of _WIN32_WINNT and store as HAVE_WIN32_WINNT
  curl_internal_test(HAVE_WIN32_WINNT)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_WOLFSSL_DES_ECB_ENCRYPT`

```
if(USE_WOLFSSL)
  openssl_check_symbol_exists("wolfSSL_DES_ecb_encrypt" "wolfssl/openssl/des.h" HAVE_WOLFSSL_DES_ECB_ENCRYPT "")
  openssl_check_symbo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_WOLFSSL_FULL_BIO`

```
  openssl_check_symbol_exists("wolfSSL_DES_ecb_encrypt" "wolfssl/openssl/des.h" HAVE_WOLFSSL_DES_ECB_ENCRYPT "")
  openssl_check_symbol_exists("wolfSS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_WRITABLE_ARGV`

```
      return (argv[0][0] == ' ')?0:1;
    }" HAVE_WRITABLE_ARGV)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_ZSTD`

```
option(CURL_ZSTD "Use zstd" OFF)
set(HAVE_ZSTD OFF)
if(CURL_ZSTD)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE__FSEEKI64`

```
check_symbol_exists("ftruncate"       "${CURL_INCLUDES}" HAVE_FTRUNCATE)
check_symbol_exists("_fseeki64"       "${CURL_INCLUDES};stdio.h" HAVE__FSEEKI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HELPSTRING`

```
foreach(_cache_var ${_cache_vars})
  get_property(_cache_var_helpstring CACHE ${_cache_var} PROPERTY HELPSTRING)
  if(_cache_var_helpstring STREQUAL "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HSTS`

```
mark_as_advanced(CURL_DISABLE_HEADERS_API)
option(CURL_DISABLE_HSTS "Disable HSTS support" OFF)
mark_as_advanced(CURL_DISABLE_HSTS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HTTP`

```
mark_as_advanced(CURL_DISABLE_DICT)
option(CURL_DISABLE_DOH "Disable DNS-over-HTTPS" OFF)
mark_as_advanced(CURL_DISABLE_DOH)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HTTP2`

```

option(USE_NGHTTP2 "Use nghttp2 library" OFF)
set(USE_NGHTTP2 OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HTTP3`

```

  find_package(NGHTTP3 REQUIRED)
  set(USE_NGHTTP3 ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HTTPS`

```
mark_as_advanced(CURL_DISABLE_DICT)
option(CURL_DISABLE_DOH "Disable DNS-over-HTTPS" OFF)
mark_as_advanced(CURL_DISABLE_DOH)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HTTP_ONLY`

```

# Corresponds to HTTP_ONLY in lib/curl_setup.h
option(HTTP_ONLY "Disable all protocols except HTTP (This overrides all CURL_DISABLE_* options)" ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Haiku`

```

# If we are on Haiku, make sure that the network library is brought in.
if(CMAKE_SYSTEM_NAME STREQUAL "Haiku")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Heimdal`

```
      list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "mit-krb5-gssapi")
    else()  # Heimdal
      list(APPEND LIBCURL_PC_REQUIRES_PRIVATE "heimdal-gssapi")
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
