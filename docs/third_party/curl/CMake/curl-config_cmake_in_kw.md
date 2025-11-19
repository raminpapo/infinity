# Keywords Index: curl-config.cmake.in

**Source:** `third_party/curl/CMake/curl-config.cmake.in`
**Total Keywords:** 98

---


## A

### `ALIAS`

```
if(NOT TARGET @PROJECT_NAME@::libcurl)
  add_library(@PROJECT_NAME@::libcurl ALIAS @PROJECT_NAME@::@LIB_SELECTED@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `Alias`

```

# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `add_library`

```
if(NOT TARGET @PROJECT_NAME@::libcurl)
  add_library(@PROJECT_NAME@::libcurl ALIAS @PROJECT_NAME@::@LIB_SELECTED@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## B

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## C

### `CMAKE_CURRENT_LIST_DIR`

```

include("${CMAKE_CURRENT_LIST_DIR}/@TARGETS_EXPORT_NAME@.cmake")
check_required_components("@PROJECT_NAME@")
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `CMake`

```

include(CMakeFindDependencyMacro)
if(@USE_OPENSSL@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `CMakeFindDependencyMacro`

```

include(CMakeFindDependencyMacro)
if(@USE_OPENSSL@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `CURL_INCLUDE_DIRS`

```
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
set_and_check(CURL_INCLUDE_DIRS "@PACKAGE_CMAKE_INSTALL_INCLUDEDIR@")

```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `CURL_LIBRARIES`

```
# For compatibility with CMake's FindCURL.cmake
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
set_and_check(CURL_INCLUDE_DIRS "@PACKAGE_CMAKE_INSTALL_IN...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `check_required_components`

```
include("${CMAKE_CURRENT_LIST_DIR}/@TARGETS_EXPORT_NAME@.cmake")
check_required_components("@PROJECT_NAME@")

```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `cmake`

```

include("${CMAKE_CURRENT_LIST_DIR}/@TARGETS_EXPORT_NAME@.cmake")
check_required_components("@PROJECT_NAME@")
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `compatibility`

```

# For compatibility with CMake's FindCURL.cmake
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## D

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## E

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `endif`

```
  find_dependency(OpenSSL @OPENSSL_VERSION_MAJOR@)
endif()
if(@USE_ZLIB@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## F

### `FindCURL`

```

# For compatibility with CMake's FindCURL.cmake
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `For`

```

# For compatibility with CMake's FindCURL.cmake
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `find_dependency`

```
if(@USE_OPENSSL@)
  find_dependency(OpenSSL @OPENSSL_VERSION_MAJOR@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `for`

```

# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## H

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `include`

```

include(CMakeFindDependencyMacro)
if(@USE_OPENSSL@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## L

### `LIB_SELECTED`

```
if(NOT TARGET @PROJECT_NAME@::libcurl)
  add_library(@PROJECT_NAME@::libcurl ALIAS @PROJECT_NAME@::@LIB_SELECTED@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `libcurl`

```
# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
  add_library(@PROJECT_NAME@::libcurl ALIAS @PROJECT_NAME@::@LIB_SE...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `library`

```

# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## M

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## N

### `NOT`

```
# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
  add_library(@PROJECT_NAME@::libcurl ALIAS @PROJECT_NAME@::@LIB_SE...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## O

### `OPENSSL_VERSION_MAJOR`

```
if(@USE_OPENSSL@)
  find_dependency(OpenSSL @OPENSSL_VERSION_MAJOR@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `OpenSSL`

```
if(@USE_OPENSSL@)
  find_dependency(OpenSSL @OPENSSL_VERSION_MAJOR@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## P

### `PACKAGE_CMAKE_INSTALL_INCLUDEDIR`

```
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
set_and_check(CURL_INCLUDE_DIRS "@PACKAGE_CMAKE_INSTALL_INCLUDEDIR@")

```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `PACKAGE_INIT`

```
###########################################################################
@PACKAGE_INIT@

```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `PROJECT_NAME`

```
include("${CMAKE_CURRENT_LIST_DIR}/@TARGETS_EXPORT_NAME@.cmake")
check_required_components("@PROJECT_NAME@")

```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## R

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `set`

```
# For compatibility with CMake's FindCURL.cmake
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
set_and_check(CURL_INCLUDE_DIRS "@PACKAGE_CMAKE_INSTALL_IN...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `set_and_check`

```
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
set_and_check(CURL_INCLUDE_DIRS "@PACKAGE_CMAKE_INSTALL_INCLUDEDIR@")

```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `shared`

```

# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `static`

```

# Alias for either shared or static library
if(NOT TARGET @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## T

### `TARGET`

```

include("${CMAKE_CURRENT_LIST_DIR}/@TARGETS_EXPORT_NAME@.cmake")
check_required_components("@PROJECT_NAME@")
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `TARGETS_EXPORT_NAME`

```

include("${CMAKE_CURRENT_LIST_DIR}/@TARGETS_EXPORT_NAME@.cmake")
check_required_components("@PROJECT_NAME@")
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## U

### `USE_OPENSSL`

```
include(CMakeFindDependencyMacro)
if(@USE_OPENSSL@)
  find_dependency(OpenSSL @OPENSSL_VERSION_MAJOR@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `USE_ZLIB`

```
endif()
if(@USE_ZLIB@)
  find_dependency(ZLIB @ZLIB_VERSION_MAJOR@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `with`

```

# For compatibility with CMake's FindCURL.cmake
set(CURL_LIBRARIES @PROJECT_NAME@::libcurl)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


## Z

### `ZLIB`

```
endif()
if(@USE_ZLIB@)
  find_dependency(ZLIB @ZLIB_VERSION_MAJOR@)
```

[↑ Back to docs](curl-config_cmake_in_docs.md)

### `ZLIB_VERSION_MAJOR`

```
if(@USE_ZLIB@)
  find_dependency(ZLIB @ZLIB_VERSION_MAJOR@)
endif()
```

[↑ Back to docs](curl-config_cmake_in_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
