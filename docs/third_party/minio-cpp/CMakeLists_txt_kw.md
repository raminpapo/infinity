# Keywords Index: CMakeLists.txt

**Source:** `third_party/minio-cpp/CMakeLists.txt`
**Total Keywords:** 307

---


## A

### `ALIAS`

```
# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ALL`

```
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AND`

```
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION V...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `API`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APIs`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND`

```
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARCHIVE`

```
#        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
#        ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
#        LIBRARY DESTINATION "${CMAKE_IN...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Add`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Amazon`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AppleClang`

```
else()
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `access`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_custom_target`

```
    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
      COMMAND ${DOXYGEN_E...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_executable`

```
  foreach(target ${EXAMPLE_APPS})
    add_executable(${target} examples/${target}.cc)
    target_compile_features(${target} PUBLIC cxx_std_${MINIO_CPP...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```

add_library(miniocpp STATIC ${MINIO_CPP_SOURCES} ${MINIO_CPP_HEADERS})
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `alias`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `allows`

```

    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `apache`

```
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `application`

```

    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `args`

```
set(MINIO_CPP_SOURCES
  src/args.cc
  src/baseclient.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_INTERFACE`

```
target_include_directories(miniocpp PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BucketExists`

```
    RemoveBucket
    BucketExists
    ListBuckets
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Build`

```

option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `baseclient`

```
  src/args.cc
  src/baseclient.cc
  src/client.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `build`

```

    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_CURRENT_BINARY_DIR`

```
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxyfile)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_LIST_DIR`

```
target_include_directories(miniocpp PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxy...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_COMPILER_FRONTEND_VARIANT`

```

if ("${CMAKE_CXX_COMPILER_ID}" STREQUAL "MSVC" OR "x${CMAKE_CXX_COMPILER_FRONTEND_VARIANT}" STREQUAL "xMSVC")
  # MSVC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_COMPILER_ID`

```

if ("${CMAKE_CXX_COMPILER_ID}" STREQUAL "MSVC" OR "x${CMAKE_CXX_COMPILER_FRONTEND_VARIANT}" STREQUAL "xMSVC")
  # MSVC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_COMPILER_VERSION`

```
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION V...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_BINDIR`

```
#        EXPORT miniocpp-targets
#        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
#        ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_INCLUDEDIR`

```
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_LIBDIR`

```
#  INSTALL_DESTINATION
#    "{CMAKE_INSTALL_LIBDIR}/cmake/miniocpp"
#  NO_SET_AND_CHECK_MACRO
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```
)
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_party")
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMP0091`

```
cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMakePackageConfigHelpers`

```
include(CheckIncludeFiles)
include(CMakePackageConfigHelpers)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```
    add_custom_target(doc_doxygen ALL
      COMMAND ${DOXYGEN_EXECUTABLE} ${DOXYGEN_OUT}
      WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMENT`

```
      WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
      COMMENT "Generating API documentation with Doxygen"
      VERBATIM )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIG`

```
#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
#find_package(inih CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
  VERSION ${MINIO_CPP_VERSION_STRING}
  LANGUAGES C CXX
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CheckIncludeFiles`

```
include(GNUInstallDirs)
include(CheckIncludeFiles)
include(CMakePackageConfigHelpers)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Clang`

```
else()
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Client`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Cloud`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Compatible`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ComposeObject`

```
    CopyObject
    ComposeObject
    RemoveObjects
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CopyObject`

```
    PutObject
    CopyObject
    ComposeObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Copyright`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Crypto`

```
#  pugixml
#  OpenSSL::SSL OpenSSL::Crypto
#  ZLIB::ZLIB
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `check`

```
if (MINIO_CPP_MAKE_DOC)
  # check if Doxygen is installed
  find_package(Doxygen)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `client`

```
  src/args.cc
  src/baseclient.cc
  src/client.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```

cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_minimum_required`

```

cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_policy`

```
cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compatible`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `config`

```
  include/miniocpp/client.h
  include/miniocpp/config.h
  include/miniocpp/credentials.h
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `configure`

```

    # request to configure the file
    configure_file(${DOXYGEN_IN} ${DOXYGEN_OUT} @ONLY)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `configure_file`

```
    # request to configure the file
    configure_file(${DOXYGEN_IN} ${DOXYGEN_OUT} @ONLY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `configure_package_config_file`

```

#configure_package_config_file(
#  "${CMAKE_CURRENT_SOURCE_DIR}/miniocpp-config.cmake.in"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conversion`

```
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```

project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `credentials`

```
  src/client.cc
  src/credentials.cc
  src/error.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl`

```
#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
#find_package(inih CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp`

```
#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
#find_package(inih CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cxx_std_`

```
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
target_compile_features(miniocpp PUBLIC cxx_std_${MINIO_CPP_STD})
target_include_director...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DESCRIPTION`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DESTINATION`

```
#  "${CMAKE_CURRENT_BINARY_DIR}/miniocpp-config.cmake"
#  INSTALL_DESTINATION
#    "{CMAKE_INSTALL_LIBDIR}/cmake/miniocpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DOXYGEN_EXECUTABLE`

```
    add_custom_target(doc_doxygen ALL
      COMMAND ${DOXYGEN_EXECUTABLE} ${DOXYGEN_OUT}
      WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DOXYGEN_FOUND`

```
  find_package(Doxygen)
  if (DOXYGEN_FOUND)
    # set input and output files
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DOXYGEN_IN`

```
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxy...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DOXYGEN_OUT`

```
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxyfile)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteBucketEncryption`

```
    SetBucketNotification
    DeleteBucketEncryption
    GetBucketEncryption
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteBucketLifecycle`

```
    SetBucketReplication
    DeleteBucketLifecycle
    GetBucketLifecycle
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteBucketNotification`

```
    SetBucketPolicy
    DeleteBucketNotification
    GetBucketNotification
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteBucketPolicy`

```
    ListenBucketNotification
    DeleteBucketPolicy
    GetBucketPolicy
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteBucketReplication`

```
    SetBucketVersioning
    DeleteBucketReplication
    GetBucketReplication
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteBucketTags`

```
    SetBucketLifecycle
    DeleteBucketTags
    GetBucketTags
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteObjectLockConfig`

```
    SetBucketTags
    DeleteObjectLockConfig
    GetObjectLockConfig
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DeleteObjectTags`

```
    SetObjectLockConfig
    DeleteObjectTags
    GetObjectTags
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Dependencies`

```

# Dependencies
# ------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DisableObjectLegalHold`

```
    SetObjectTags
    DisableObjectLegalHold
    EnableObjectLegalHold
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Documentation`

```

# Minio C++ Documentation
# -----------------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DownloadObject`

```
    RemoveObject
    DownloadObject
    UploadObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Doxyfile`

```
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxy...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Doxygen`

```
if (MINIO_CPP_MAKE_DOC)
  # check if Doxygen is installed
  find_package(Doxygen)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `doc_doxygen`

```
    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
      COMMAND ${DOXYGEN_E...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `docs`

```
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxy...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `documentation`

```
option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `doxygen`

```
    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
      COMMAND ${DOXYGEN_E...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `EXAMPLE_APPS`

```
if (MINIO_CPP_TEST)
  set(EXAMPLE_APPS
    MakeBucket
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXPORT`

```
#install(TARGETS miniocpp
#        EXPORT miniocpp-targets
#        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXPORT_LINK_INTERFACE_LIBRARIES`

```
#        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/miniocpp"
#        EXPORT_LINK_INTERFACE_LIBRARIES)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EnableObjectLegalHold`

```
    DisableObjectLegalHold
    EnableObjectLegalHold
    IsObjectLegalHoldEnabled
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `else`

```
  # MSVC
else()
  # GCC/Clang/AppleClang/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endforeach`

```
    target_link_libraries(${target} PRIVATE miniocpp::miniocpp ${MINIO_CPP_LIBS})
  endforeach()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
    list(APPEND MINIO_CPP_LIBS stdc++fs)
  endif()
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `error`

```
  src/credentials.cc
  src/error.cc
  src/http.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `examples`

```
  foreach(target ${EXAMPLE_APPS})
    add_executable(${target} examples/${target}.cc)
    target_compile_features(${target} PUBLIC cxx_std_${MINIO_CPP...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FILES`

```
#
#install(FILES "${CMAKE_CURRENT_BINARY_DIR}/miniocpp-config.cmake"
#        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/miniocpp")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `files`

```
  if (DOXYGEN_FOUND)
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_package`

```

#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `foreach`

```

  foreach(target ${EXAMPLE_APPS})
    add_executable(${target} examples/${target}.cc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GCC`

```
else()
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUInstallDirs`

```

include(GNUInstallDirs)
include(CheckIncludeFiles)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Generating`

```
      WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
      COMMENT "Generating API documentation with Doxygen"
      VERBATIM )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketEncryption`

```
    DeleteBucketEncryption
    GetBucketEncryption
    SetBucketEncryption
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketLifecycle`

```
    DeleteBucketLifecycle
    GetBucketLifecycle
    SetBucketLifecycle
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketNotification`

```
    DeleteBucketNotification
    GetBucketNotification
    SetBucketNotification
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketPolicy`

```
    DeleteBucketPolicy
    GetBucketPolicy
    SetBucketPolicy
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketReplication`

```
    DeleteBucketReplication
    GetBucketReplication
    SetBucketReplication
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketTags`

```
    DeleteBucketTags
    GetBucketTags
    SetBucketTags
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetBucketVersioning`

```
    SetBucketEncryption
    GetBucketVersioning
    SetBucketVersioning
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetObject`

```
    UploadObject
    GetObject
    ListObjects
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetObjectLockConfig`

```
    DeleteObjectLockConfig
    GetObjectLockConfig
    SetObjectLockConfig
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetObjectProgress`

```
    PutObjectProgress
    GetObjectProgress
  )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetObjectRetention`

```
    IsObjectLegalHoldEnabled
    GetObjectRetention
    SetObjectRetention
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetObjectTags`

```
    DeleteObjectTags
    GetObjectTags
    SetObjectTags
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetPresignedObjectUrl`

```
    SetObjectRetention
    GetPresignedObjectUrl
    GetPresignedPostFormData
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GetPresignedPostFormData`

```
    GetPresignedObjectUrl
    GetPresignedPostFormData
    PutObjectProgress
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generate`

```
  else()
    message("Doxygen need to be installed to generate the doxygen documentation")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `how`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `http`

```
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `INCLUDES`

```
#        LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
#        INCLUDES DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INSTALL_DESTINATION`

```
#  "${CMAKE_CURRENT_BINARY_DIR}/miniocpp-config.cmake"
#  INSTALL_DESTINATION
#    "{CMAKE_INSTALL_LIBDIR}/cmake/miniocpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INSTALL_INTERFACE`

```
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Identifier`

```
#
# SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Inc`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Installation`

```

# Installation Instructions
# -------------------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Instructions`

```

# Installation Instructions
# -------------------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `IsObjectLegalHoldEnabled`

```
    EnableObjectLegalHold
    IsObjectLegalHoldEnabled
    GetObjectRetention
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```

include(GNUInstallDirs)
include(CheckIncludeFiles)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inih`

```
#find_package(curlpp CONFIG REQUIRED)
#find_package(inih CONFIG REQUIRED)
#find_package(nlohmann_json CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inireader`

```
#  curlpp::curlpp
#  inih::inireader
#  nlohmann_json::nlohmann_json
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `input`

```
  if (DOXYGEN_FOUND)
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `install`

```
if (MINIO_CPP_MAKE_DOC)
  # check if Doxygen is installed
  find_package(Doxygen)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `installed`

```
if (MINIO_CPP_MAKE_DOC)
  # check if Doxygen is installed
  find_package(Doxygen)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `LANGUAGES`

```
  VERSION ${MINIO_CPP_VERSION_STRING}
  LANGUAGES C CXX
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIBRARY`

```
#        ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
#        LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
#        INCLUDES DESTINATION "${CMAKE_I...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LICENSE`

```
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIST`

```
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Library`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ListBuckets`

```
    BucketExists
    ListBuckets
    StatObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ListObjects`

```
    GetObject
    ListObjects
    PutObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ListenBucketNotification`

```
    SelectObjectContent
    ListenBucketNotification
    DeleteBucketPolicy
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `licenses`

```
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION VERSION_LESS 9.0 AND NOT MINGW)
    list(APPEND MINIO_CPP_LI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `local`

```
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_party/inih/cpp")
target_include_directories(miniocpp PUBLIC "/usr/local/openssl3...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MINGW`

```
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION V...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_CFLAGS`

```

set(MINIO_CPP_CFLAGS)
set(MINIO_CPP_LIBS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_HEADERS`

```

set(MINIO_CPP_HEADERS
  include/miniocpp/args.h
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_LIBS`

```
set(MINIO_CPP_CFLAGS)
set(MINIO_CPP_LIBS)
set(MINIO_CPP_STD "17")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_MAJOR_VERSION`

```

set(MINIO_CPP_MAJOR_VERSION "0")
set(MINIO_CPP_MINOR_VERSION "3")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_MAKE_DOC`

```
option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_MINOR_VERSION`

```
set(MINIO_CPP_MAJOR_VERSION "0")
set(MINIO_CPP_MINOR_VERSION "3")
set(MINIO_CPP_PATCH_VERSION "0")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_PATCH_VERSION`

```
set(MINIO_CPP_MINOR_VERSION "3")
set(MINIO_CPP_PATCH_VERSION "0")
set(MINIO_CPP_VERSION_STRING "${MINIO_CPP_MAJOR_VERSION}.${MINIO_CPP_MINOR_VERSION}....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_SOURCES`

```

set(MINIO_CPP_SOURCES
  src/args.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_STD`

```
set(MINIO_CPP_LIBS)
set(MINIO_CPP_STD "17")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_TEST`

```

option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MINIO_CPP_VERSION_STRING`

```
set(MINIO_CPP_PATCH_VERSION "0")
set(MINIO_CPP_VERSION_STRING "${MINIO_CPP_MAJOR_VERSION}.${MINIO_CPP_MINOR_VERSION}.${MINIO_CPP_PATCH_VERSION}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MSVC`

```

if ("${CMAKE_CXX_COMPILER_ID}" STREQUAL "MSVC" OR "x${CMAKE_CXX_COMPILER_FRONTEND_VARIANT}" STREQUAL "xMSVC")
  # MSVC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MakeBucket`

```
  set(EXAMPLE_APPS
    MakeBucket
    RemoveBucket
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MinIO`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Minio`

```

# Minio C++ Project
# -----------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `message`

```
  else()
    message("Doxygen need to be installed to generate the doxygen documentation")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `minio`

```

project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `miniocpp`

```

project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NAMESPACE`

```
#install(EXPORT miniocpp-targets
#        NAMESPACE miniocpp::
#        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/miniocpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NEW`

```
cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NOT`

```
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION V...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NO_CHECK_REQUIRED_COMPONENTS_MACRO`

```
#  NO_SET_AND_CHECK_MACRO
#  NO_CHECK_REQUIRED_COMPONENTS_MACRO
#)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NO_SET_AND_CHECK_MACRO`

```
#    "{CMAKE_INSTALL_LIBDIR}/cmake/miniocpp"
#  NO_SET_AND_CHECK_MACRO
#  NO_CHECK_REQUIRED_COMPONENTS_MACRO
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `need`

```
  else()
    message("Doxygen need to be installed to generate the doxygen documentation")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `nlohmann_json`

```
#find_package(inih CONFIG REQUIRED)
#find_package(nlohmann_json CONFIG REQUIRED)
#find_package(pugixml CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `note`

```

    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OFF`

```

option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONLY`

```
    # request to configure the file
    configure_file(${DOXYGEN_IN} ${DOXYGEN_OUT} @ONLY)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OpenSSL`

```

#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `object`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `openssl30`

```
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_party/inih/cpp")
target_include_directories(miniocpp PUBLIC "/usr/local/openssl3...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `option`

```

option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `org`

```
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `output`

```
  if (DOXYGEN_FOUND)
    # set input and output files
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `POSITION_INDEPENDENT_CODE`

```
set_target_properties(miniocpp PROPERTIES VERSION "${MINIO_CPP_VERSION_STRING}")
set_target_properties(miniocpp PROPERTIES POSITION_INDEPENDENT_CODE O...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PRIVATE`

```
add_library(miniocpp STATIC ${MINIO_CPP_SOURCES} ${MINIO_CPP_HEADERS})
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
target_compile_fea...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```
target_link_libraries(miniocpp PUBLIC ${MINIO_CPP_LIBS})
set_target_properties(miniocpp PROPERTIES VERSION "${MINIO_CPP_VERSION_STRING}")
set_target_p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
target_compile_features(miniocpp PUBLIC cxx_std_${MINIO_CPP_STD})
target_include_director...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Project`

```

# Minio C++ Project
# -----------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PutObject`

```
    ListObjects
    PutObject
    CopyObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PutObjectProgress`

```
    GetPresignedPostFormData
    PutObjectProgress
    GetObjectProgress
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pkgconfig`

```
#configure_file(miniocpp.pc.in ${CMAKE_CURRENT_BINARY_DIR}/miniocpp.pc @ONLY)
#install(FILES ${CMAKE_CURRENT_BINARY_DIR}/miniocpp.pc DESTINATION ${CMA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `project`

```

project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `projects`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `providers`

```
  src/http.cc
  src/providers.cc
  src/request.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `provides`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pugixml`

```
#find_package(nlohmann_json CONFIG REQUIRED)
#find_package(pugixml CONFIG REQUIRED)
#find_package(ZLIB REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `REQUIRED`

```

#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RUNTIME`

```
#        EXPORT miniocpp-targets
#        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
#        ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RemoveBucket`

```
    MakeBucket
    RemoveBucket
    BucketExists
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RemoveObject`

```
    StatObject
    RemoveObject
    DownloadObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RemoveObjects`

```
    ComposeObject
    RemoveObjects
    SelectObjectContent
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `request`

```
  src/providers.cc
  src/request.cc
  src/response.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `response`

```
  src/request.cc
  src/response.cc
  src/select.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SDK`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SET`

```
cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SSL`

```

#find_package(OpenSSL REQUIRED)
#find_package(curlpp CONFIG REQUIRED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATIC`

```

add_library(miniocpp STATIC ${MINIO_CPP_SOURCES} ${MINIO_CPP_HEADERS})
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STREQUAL`

```

if ("${CMAKE_CXX_COMPILER_ID}" STREQUAL "MSVC" OR "x${CMAKE_CXX_COMPILER_FRONTEND_VARIANT}" STREQUAL "xMSVC")
  # MSVC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SelectObjectContent`

```
    RemoveObjects
    SelectObjectContent
    ListenBucketNotification
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketEncryption`

```
    GetBucketEncryption
    SetBucketEncryption
    GetBucketVersioning
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketLifecycle`

```
    GetBucketLifecycle
    SetBucketLifecycle
    DeleteBucketTags
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketNotification`

```
    GetBucketNotification
    SetBucketNotification
    DeleteBucketEncryption
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketPolicy`

```
    GetBucketPolicy
    SetBucketPolicy
    DeleteBucketNotification
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketReplication`

```
    GetBucketReplication
    SetBucketReplication
    DeleteBucketLifecycle
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketTags`

```
    GetBucketTags
    SetBucketTags
    DeleteObjectLockConfig
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetBucketVersioning`

```
    GetBucketVersioning
    SetBucketVersioning
    DeleteBucketReplication
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetObjectLockConfig`

```
    GetObjectLockConfig
    SetObjectLockConfig
    DeleteObjectTags
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetObjectRetention`

```
    GetObjectRetention
    SetObjectRetention
    GetPresignedObjectUrl
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SetObjectTags`

```
    GetObjectTags
    SetObjectTags
    DisableObjectLegalHold
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `StatObject`

```
    ListBuckets
    StatObject
    RemoveObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Storage`

```
# MinIO C++ Library for Amazon S3 Compatible Cloud Storage
# Copyright 2021-2024 MinIO, Inc.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `select`

```
  src/response.cc
  src/select.cc
  src/signer.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set`

```

set(MINIO_CPP_MAJOR_VERSION "0")
set(MINIO_CPP_MINOR_VERSION "3")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_target_properties`

```
target_link_libraries(miniocpp PUBLIC ${MINIO_CPP_LIBS})
set_target_properties(miniocpp PROPERTIES VERSION "${MINIO_CPP_VERSION_STRING}")
set_target_p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `should`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sign`

```
  src/select.cc
  src/signer.cc
  src/sse.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `signer`

```
  src/select.cc
  src/signer.cc
  src/sse.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `simple`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```
set(MINIO_CPP_SOURCES
  src/args.cc
  src/baseclient.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sse`

```
  src/signer.cc
  src/sse.cc
  src/types.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `stdc`

```
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION VERSION_LESS 9.0 AND NOT MINGW)
    list(APPEND MINIO_CPP_LI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `storage`

```
project(miniocpp
  DESCRIPTION "MinIO C++ Client SDK provides simple APIs to access S3 compatible object storage"
  VERSION ${MINIO_CPP_VERSION_STRING...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGETS`

```

#install(TARGETS miniocpp
#        EXPORT miniocpp-targets
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Tests`

```

# Minio C++ Tests
# ---------------
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target`

```
add_library(miniocpp STATIC ${MINIO_CPP_SOURCES} ${MINIO_CPP_HEADERS})
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
target_compile_fea...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_compile_features`

```
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
target_compile_features(miniocpp PUBLIC cxx_std_${MINIO_CPP_STD})
target_include_director...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_compile_options`

```
add_library(miniocpp STATIC ${MINIO_CPP_SOURCES} ${MINIO_CPP_HEADERS})
target_compile_options(miniocpp PRIVATE ${MINIO_CPP_CFLAGS})
target_compile_fea...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```
target_compile_features(miniocpp PUBLIC cxx_std_${MINIO_CPP_STD})
target_include_directories(miniocpp PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_LIST_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```
target_include_directories(miniocpp PUBLIC "/usr/local/openssl30/include")
target_link_libraries(miniocpp PUBLIC ${MINIO_CPP_LIBS})
set_target_propert...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `targets`

```
#install(TARGETS miniocpp
#        EXPORT miniocpp-targets
#        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tests`

```

option(MINIO_CPP_TEST "Build tests" OFF)
option(MINIO_CPP_MAKE_DOC "Build documentation" OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `their`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
)
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_party")
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `together`

```

    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `types`

```
  src/sse.cc
  src/types.cc
  src/utils.cc
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `UploadObject`

```
    DownloadObject
    UploadObject
    GetObject
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `users`

```

# Add a cmake alias - this is how users should use minio-cpp in their cmake projects.
add_library(miniocpp::miniocpp ALIAS miniocpp)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `usr`

```
target_include_directories(miniocpp PUBLIC "${CMAKE_SOURCE_DIR}/third_party/inih/cpp")
target_include_directories(miniocpp PUBLIC "/usr/local/openssl3...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `utils`

```
  src/types.cc
  src/utils.cc
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `VERBATIM`

```
      COMMENT "Generating API documentation with Doxygen"
      VERBATIM )
  else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION`

```

cmake_minimum_required(VERSION 3.10)
cmake_policy(SET CMP0091 NEW)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION_GREATER_EQUAL`

```
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION V...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION_LESS`

```
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND CMAKE_CXX_COMPILER_VERSION V...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WIN32`

```

if (WIN32)
  list(APPEND MINIO_CPP_LIBS wsock32)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WORKING_DIRECTORY`

```
      COMMAND ${DOXYGEN_EXECUTABLE} ${DOXYGEN_OUT}
      WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
      COMMENT "Generating API documentation wit...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wall`

```
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wconversion`

```
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wextra`

```
  # GCC/Clang/AppleClang/...
  LIST(APPEND MINIO_CPP_CFLAGS -Wall -Wextra -Wconversion)
  if (CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 8.0 AND...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wno`

```

target_compile_options(miniocpp PRIVATE -Wno-sign-conversion)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `which`

```

    # note the option ALL which allows to build the docs together with the application
    add_custom_target(doc_doxygen ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ws2_32`

```
  list(APPEND MINIO_CPP_LIBS wsock32)
  list(APPEND MINIO_CPP_LIBS ws2_32)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `wsock32`

```
if (WIN32)
  list(APPEND MINIO_CPP_LIBS wsock32)
  list(APPEND MINIO_CPP_LIBS ws2_32)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `www`

```
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Z

### `ZLIB`

```
#find_package(pugixml CONFIG REQUIRED)
#find_package(ZLIB REQUIRED)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
