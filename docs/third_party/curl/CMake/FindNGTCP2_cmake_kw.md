# Keywords Index: FindNGTCP2.cmake

**Source:** `third_party/curl/CMake/FindNGTCP2.cmake`
**Total Keywords:** 147

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `AWS`

```
  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
  wolfSSL:            Use libngtcp2_crypto_wol...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `accepts`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## B

### `BoringSSL`

```
  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
  wolfSSL:            Use libngtcp2_crypto_wol...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## C

### `COMPONENTS`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `can`

```
      if(NGTCP2_CRYPTO_BACKEND)
        message(FATAL_ERROR "NGTCP2: Only one crypto library can be selected")
      endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `component`

```
  set(NGTCP2_CRYPTO_BACKEND "")
  foreach(component IN LISTS NGTCP2_FIND_COMPONENTS)
    if(component MATCHES "^(BoringSSL|quictls|wolfSSL|GnuTLS)")
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `control`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `crypto`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## D

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `directories`

```
``NGTCP2_INCLUDE_DIRS``
  The ngtcp2 include directories.
``NGTCP2_LIBRARIES``
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## E

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `endforeach`

```
    endif()
  endforeach()

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `endif`

```
  pkg_search_module(PC_NGTCP2 libngtcp2)
endif()

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `exclusive`

```
This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## F

### `FATAL_ERROR`

```
      if(NGTCP2_CRYPTO_BACKEND)
        message(FATAL_ERROR "NGTCP2: Only one crypto library can be selected")
      endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Find`

```
#[=======================================================================[.rst:
FindNGTCP2
----------
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `FindNGTCP2`

```
#[=======================================================================[.rst:
FindNGTCP2
----------
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `FindPackageHandleStandardArgs`

```

include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(NGTCP2
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `find_library`

```

find_library(NGTCP2_LIBRARY NAMES ngtcp2
  HINTS
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `find_package`

```
if(UNIX)
  find_package(PkgConfig QUIET)
  pkg_search_module(PC_NGTCP2 libngtcp2)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `find_package_handle_standard_args`

```
include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(NGTCP2
  REQUIRED_VARS
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `find_path`

```

find_path(NGTCP2_INCLUDE_DIR ngtcp2/ngtcp2.h
  HINTS
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `foreach`

```
  set(NGTCP2_CRYPTO_BACKEND "")
  foreach(component IN LISTS NGTCP2_FIND_COMPONENTS)
    if(component MATCHES "^(BoringSSL|quictls|wolfSSL|GnuTLS)")
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## G

### `GnuTLS`

```
  wolfSSL:            Use libngtcp2_crypto_wolfssl
  GnuTLS:             Use libngtcp2_crypto_gnutls

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## H

### `HANDLE_COMPONENTS`

```
  VERSION_VAR NGTCP2_VERSION
  HANDLE_COMPONENTS
)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `HINTS`

```
find_path(NGTCP2_INCLUDE_DIR ngtcp2/ngtcp2.h
  HINTS
    ${PC_NGTCP2_INCLUDEDIR}
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `has`

```
``NGTCP2_FOUND``
  System has ngtcp2
``NGTCP2_INCLUDE_DIRS``
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `include`

```
``NGTCP2_INCLUDE_DIRS``
  The ngtcp2 include directories.
``NGTCP2_LIBRARIES``
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## L

### `LISTS`

```
  set(NGTCP2_CRYPTO_BACKEND "")
  foreach(component IN LISTS NGTCP2_FIND_COMPONENTS)
    if(component MATCHES "^(BoringSSL|quictls|wolfSSL|GnuTLS)")
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `LibreSSL`

```

  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `lib`

```

Find the ngtcp2 library

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `libngtcp2`

```

  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `libngtcp2_crypto_boringssl`

```
  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
  wolfSSL:            Use libngtcp2_crypto_wol...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `libngtcp2_crypto_gnutls`

```
  wolfSSL:            Use libngtcp2_crypto_wolfssl
  GnuTLS:             Use libngtcp2_crypto_gnutls

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `libngtcp2_crypto_quictls`

```

  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `libngtcp2_crypto_wolfssl`

```
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
  wolfSSL:            Use libngtcp2_crypto_wolfssl
  GnuTLS:             Use libngtcp2_crypto_gnu...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `libraries`

```
``NGTCP2_LIBRARIES``
  The libraries needed to use ngtcp2
``NGTCP2_VERSION``
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `library`

```

Find the ngtcp2 library

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## M

### `MATCHES`

```
  foreach(component IN LISTS NGTCP2_FIND_COMPONENTS)
    if(component MATCHES "^(BoringSSL|quictls|wolfSSL|GnuTLS)")
      if(NGTCP2_CRYPTO_BACKEND)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `mark_as_advanced`

```

mark_as_advanced(NGTCP2_INCLUDE_DIRS NGTCP2_LIBRARIES)

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `message`

```
      if(NGTCP2_CRYPTO_BACKEND)
        message(FATAL_ERROR "NGTCP2: Only one crypto library can be selected")
      endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `module`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `mutually`

```
This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## N

### `NAMES`

```

find_library(NGTCP2_LIBRARY NAMES ngtcp2
  HINTS
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2`

```
#[=======================================================================[.rst:
FindNGTCP2
----------
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_`

```

``NGTCP2_FOUND``
  System has ngtcp2
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_CRYPTO_BACKEND`

```
if(NGTCP2_FIND_COMPONENTS)
  set(NGTCP2_CRYPTO_BACKEND "")
  foreach(component IN LISTS NGTCP2_FIND_COMPONENTS)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_CRYPTO_LIBRARY`

```
      set(NGTCP2_${NGTCP2_CRYPTO_BACKEND}_FOUND TRUE)
      set(NGTCP2_CRYPTO_LIBRARY ${${_crypto_library}_LIBRARY})
    endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_FIND_COMPONENTS`

```

if(NGTCP2_FIND_COMPONENTS)
  set(NGTCP2_CRYPTO_BACKEND "")
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_FOUND`

```

``NGTCP2_FOUND``
  System has ngtcp2
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_INCLUDE_DIR`

```
  System has ngtcp2
``NGTCP2_INCLUDE_DIRS``
  The ngtcp2 include directories.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_INCLUDE_DIRS`

```
  System has ngtcp2
``NGTCP2_INCLUDE_DIRS``
  The ngtcp2 include directories.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_LIBRARIES`

```
  The ngtcp2 include directories.
``NGTCP2_LIBRARIES``
  The libraries needed to use ngtcp2
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_LIBRARY`

```

find_library(NGTCP2_LIBRARY NAMES ngtcp2
  HINTS
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `NGTCP2_VERSION`

```
  The libraries needed to use ngtcp2
``NGTCP2_VERSION``
  version of ngtcp2.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `needed`

```
``NGTCP2_LIBRARIES``
  The libraries needed to use ngtcp2
``NGTCP2_VERSION``
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `ngtcp2`

```

Find the ngtcp2 library

```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `ngtcp2_crypto_`

```

  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## O

### `Only`

```
      if(NGTCP2_CRYPTO_BACKEND)
        message(FATAL_ERROR "NGTCP2: Only one crypto library can be selected")
      endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `one`

```
  set(NGTCP2_CRYPTO_BACKEND "")
  foreach(component IN LISTS NGTCP2_FIND_COMPONENTS)
    if(component MATCHES "^(BoringSSL|quictls|wolfSSL|GnuTLS)")
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `optional`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## P

### `PC_`

```
  find_package(PkgConfig QUIET)
  pkg_search_module(PC_NGTCP2 libngtcp2)
endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PC_NGTCP2`

```
  find_package(PkgConfig QUIET)
  pkg_search_module(PC_NGTCP2 libngtcp2)
endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PC_NGTCP2_INCLUDEDIR`

```
  HINTS
    ${PC_NGTCP2_INCLUDEDIR}
    ${PC_NGTCP2_INCLUDE_DIRS}
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PC_NGTCP2_INCLUDE_DIRS`

```
    ${PC_NGTCP2_INCLUDEDIR}
    ${PC_NGTCP2_INCLUDE_DIRS}
)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PC_NGTCP2_LIBDIR`

```
  HINTS
    ${PC_NGTCP2_LIBDIR}
    ${PC_NGTCP2_LIBRARY_DIRS}
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PC_NGTCP2_LIBRARY_DIRS`

```
    ${PC_NGTCP2_LIBDIR}
    ${PC_NGTCP2_LIBRARY_DIRS}
)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PC_NGTCP2_VERSION`

```

if(PC_NGTCP2_VERSION)
  set(NGTCP2_VERSION ${PC_NGTCP2_VERSION})
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `PkgConfig`

```
if(UNIX)
  find_package(PkgConfig QUIET)
  pkg_search_module(PC_NGTCP2 libngtcp2)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `pkg_search_module`

```
  find_package(PkgConfig QUIET)
  pkg_search_module(PC_NGTCP2 libngtcp2)
endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## Q

### `QUIET`

```
if(UNIX)
  find_package(PkgConfig QUIET)
  pkg_search_module(PC_NGTCP2 libngtcp2)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `quictls`

```

  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## R

### `REQUIRED_VARS`

```
find_package_handle_standard_args(NGTCP2
  REQUIRED_VARS
    NGTCP2_LIBRARY
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Result`

```

Result Variables
^^^^^^^^^^^^^^^^
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `rst`

```

#[=======================================================================[.rst:
FindNGTCP2
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `System`

```
``NGTCP2_FOUND``
  System has ngtcp2
``NGTCP2_INCLUDE_DIRS``
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `selected`

```
      if(NGTCP2_CRYPTO_BACKEND)
        message(FATAL_ERROR "NGTCP2: Only one crypto library can be selected")
      endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `set`

```
if(PC_NGTCP2_VERSION)
  set(NGTCP2_VERSION ${PC_NGTCP2_VERSION})
endif()
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `string`

```
  if(NGTCP2_CRYPTO_BACKEND)
    string(TOLOWER "ngtcp2_crypto_${NGTCP2_CRYPTO_BACKEND}" _crypto_library)
    if(UNIX)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## T

### `TOLOWER`

```
  if(NGTCP2_CRYPTO_BACKEND)
    string(TOLOWER "ngtcp2_crypto_${NGTCP2_CRYPTO_BACKEND}" _crypto_library)
    if(UNIX)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `TRUE`

```
    if(${_crypto_library}_LIBRARY)
      set(NGTCP2_${NGTCP2_CRYPTO_BACKEND}_FOUND TRUE)
      set(NGTCP2_CRYPTO_LIBRARY ${${_crypto_library}_LIBRARY}...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `these`

```

This module accepts optional COMPONENTS to control the crypto library (these are
mutually exclusive)::
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## U

### `UNIX`

```

if(UNIX)
  find_package(PkgConfig QUIET)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Use`

```

  quictls, LibreSSL:  Use libngtcp2_crypto_quictls
  BoringSSL, AWS-LC:  Use libngtcp2_crypto_boringssl
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## V

### `VERSION_VAR`

```
    NGTCP2_INCLUDE_DIR
  VERSION_VAR NGTCP2_VERSION
  HANDLE_COMPONENTS
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `Variables`

```

Result Variables
^^^^^^^^^^^^^^^^
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `version`

```
``NGTCP2_VERSION``
  version of ngtcp2.
#]=======================================================================]
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


## _

### `_crypto_library`

```
  if(NGTCP2_CRYPTO_BACKEND)
    string(TOLOWER "ngtcp2_crypto_${NGTCP2_CRYPTO_BACKEND}" _crypto_library)
    if(UNIX)
```

[↑ Back to docs](FindNGTCP2_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
