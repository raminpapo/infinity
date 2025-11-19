# Keywords Index: FindWolfSSL.cmake

**Source:** `third_party/curl/CMake/FindWolfSSL.cmake`
**Total Keywords:** 98

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## B

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## C

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## D

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `define`

```
if(WolfSSL_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+LIBWOLFSSL_VERSION_STRING[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wol...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## E

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `endif`

```
  unset(_version_regex)
endif()

```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## F

### `FindPackageHandleStandardArgs`

```

include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(WolfSSL
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `find_library`

```

find_library(WolfSSL_LIBRARY
  NAMES "wolfssl"
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `find_package`

```

find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `find_package_handle_standard_args`

```
include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(WolfSSL
  REQUIRED_VARS
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `find_path`

```

find_path(WolfSSL_INCLUDE_DIR
  NAMES "wolfssl/ssl.h"
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## H

### `HINTS`

```
  NAMES "wolfssl/ssl.h"
  HINTS ${PC_WOLFSSL_INCLUDE_DIRS}
)
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `include`

```

include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(WolfSSL
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## L

### `LIBWOLFSSL_VERSION_STRING`

```
if(WolfSSL_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+LIBWOLFSSL_VERSION_STRING[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wol...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## M

### `mark_as_advanced`

```

mark_as_advanced(WolfSSL_INCLUDE_DIR WolfSSL_LIBRARY)

```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## N

### `NAMES`

```
find_path(WolfSSL_INCLUDE_DIR
  NAMES "wolfssl/ssl.h"
  HINTS ${PC_WOLFSSL_INCLUDE_DIRS}
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## O

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## P

### `PC_WOLFSSL`

```
find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")

```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `PC_WOLFSSL_INCLUDE_DIRS`

```
  NAMES "wolfssl/ssl.h"
  HINTS ${PC_WOLFSSL_INCLUDE_DIRS}
)
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `PC_WOLFSSL_LIBRARY_DIRS`

```
  NAMES "wolfssl"
  HINTS ${PC_WOLFSSL_LIBRARY_DIRS}
)
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `PkgConfig`

```

find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `pkg_check_modules`

```
find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")

```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## Q

### `QUIET`

```

find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## R

### `REGEX`

```
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wolfssl/version.h"
    WolfSSL_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}" "\...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `REPLACE`

```
    WolfSSL_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}" "\\1"
    WolfSSL_VERSION "${WolfSSL_VERSION}")
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `REQUIRED_VARS`

```
find_package_handle_standard_args(WolfSSL
  REQUIRED_VARS
    WolfSSL_INCLUDE_DIR
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `STRINGS`

```
  set(_version_regex "^#define[ \t]+LIBWOLFSSL_VERSION_STRING[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wolfssl/version.h"
    Wolf...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `set`

```
if(WolfSSL_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+LIBWOLFSSL_VERSION_STRING[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wol...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `ssl`

```
find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")

```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `string`

```
    WolfSSL_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}" "\\1"
    WolfSSL_VERSION "${WolfSSL_VERSION}")
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## T

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## U

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `unset`

```
    WolfSSL_VERSION "${WolfSSL_VERSION}")
  unset(_version_regex)
endif()
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## V

### `VERSION_VAR`

```
    WolfSSL_LIBRARY
  VERSION_VAR WolfSSL_VERSION
)
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `version`

```
if(WolfSSL_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+LIBWOLFSSL_VERSION_STRING[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wol...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL`

```

find_path(WolfSSL_INCLUDE_DIR
  NAMES "wolfssl/ssl.h"
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL_FOUND`

```

if(WolfSSL_FOUND)
  set(WolfSSL_INCLUDE_DIRS ${WolfSSL_INCLUDE_DIR})
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL_INCLUDE_DIR`

```

find_path(WolfSSL_INCLUDE_DIR
  NAMES "wolfssl/ssl.h"
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL_INCLUDE_DIRS`

```
if(WolfSSL_FOUND)
  set(WolfSSL_INCLUDE_DIRS ${WolfSSL_INCLUDE_DIR})
  set(WolfSSL_LIBRARIES    ${WolfSSL_LIBRARY})
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL_LIBRARIES`

```
  set(WolfSSL_INCLUDE_DIRS ${WolfSSL_INCLUDE_DIR})
  set(WolfSSL_LIBRARIES    ${WolfSSL_LIBRARY})
endif()
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL_LIBRARY`

```

find_library(WolfSSL_LIBRARY
  NAMES "wolfssl"
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `WolfSSL_VERSION`

```
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wolfssl/version.h"
    WolfSSL_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}" "\...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `wolfssl`

```
find_package(PkgConfig QUIET)
pkg_check_modules(PC_WOLFSSL QUIET "wolfssl")

```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


## _

### `_version_regex`

```
if(WolfSSL_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+LIBWOLFSSL_VERSION_STRING[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${WolfSSL_INCLUDE_DIR}/wol...
```

[↑ Back to docs](FindWolfSSL_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
