# Keywords Index: CurlSymbolHiding.cmake

**Source:** `third_party/curl/CMake/CurlSymbolHiding.cmake`
**Total Keywords:** 160

---


## A

### `AND`

```

if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `all`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `aren`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `autotools`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## B

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `being`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `broken`

```
  if(NOT CMAKE_VERSION VERSION_LESS 3.7)
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS TRUE) #present since 3.4.3 but broken
    set(HIDES_CURL_PRIVATE_SYM...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `bug`

```
if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `buggy`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `builds`

```
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `but`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## C

### `CMAKE_COMPILER_IS_GNUCC`

```
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
  elseif(CMAKE_COMPILER_IS_GNUCC)
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CMAKE_C_COMPILER_ID`

```

  if(CMAKE_C_COMPILER_ID MATCHES "Clang" AND NOT MSVC)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CMAKE_C_COMPILER_VERSION`

```
  elseif(CMAKE_COMPILER_IS_GNUCC)
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the au...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CMAKE_VERSION`

```
elseif(MSVC)
  if(NOT CMAKE_VERSION VERSION_LESS 3.7)
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS TRUE) #present since 3.4.3 but broken
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS`

```
  if(NOT CMAKE_VERSION VERSION_LESS 3.7)
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS TRUE) #present since 3.4.3 but broken
    set(HIDES_CURL_PRIVATE_SYM...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CURL_CFLAG_SYMBOLS_HIDE`

```

set(CURL_CFLAG_SYMBOLS_HIDE ${_CFLAG_SYMBOLS_HIDE})
set(CURL_EXTERN_SYMBOL ${_SYMBOL_EXTERN})
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CURL_EXTERN_SYMBOL`

```
set(CURL_CFLAG_SYMBOLS_HIDE ${_CFLAG_SYMBOLS_HIDE})
set(CURL_EXTERN_SYMBOL ${_SYMBOL_EXTERN})

```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CURL_HIDDEN_SYMBOLS`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `CheckCSourceCompiles`

```
###########################################################################
include(CheckCSourceCompiles)

```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Clang`

```

  if(CMAKE_C_COMPILER_ID MATCHES "Clang" AND NOT MSVC)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `care`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `check`

```
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 9.0)
    # note: this should probably just check for versio...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `check_c_source_compiles`

```
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility ...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `considered`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `curl_dbg_`

```
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `curl_easy_perform_ev`

```
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## D

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `debug`

```
if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `default`

```
    set(SUPPORTS_SYMBOL_HIDING TRUE)
    set(_SYMBOL_EXTERN "__attribute__ ((__visibility__ (\"default\")))")
    set(_CFLAG_SYMBOLS_HIDE "-fvisibilit...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `disable`

```
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `disabled`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `don`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## E

### `ENABLE_CURLDEBUG`

```

if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `ENABLE_DEBUG`

```

if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `else`

```
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
  elseif(CMAKE_COMPILER_IS_GNUCC)
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `elseif`

```
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
  elseif(CMAKE_COMPILER_IS_GNUCC)
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `endif`

```
  set(CURL_HIDDEN_SYMBOLS OFF)
endif()

```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `export`

```
if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `external`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## F

### `FALSE`

```
if(CURL_HIDDEN_SYMBOLS)
  set(SUPPORTS_SYMBOL_HIDING FALSE)

```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `fact`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `for`

```
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `functions`

```
if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `fvisibility`

```
    set(_SYMBOL_EXTERN "__attribute__ ((__visibility__ (\"default\")))")
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
  elseif(CMAKE_COMPILER_IS...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## H

### `HIDES_CURL_PRIVATE_SYMBOLS`

```

  set(HIDES_CURL_PRIVATE_SYMBOLS ${SUPPORTS_SYMBOL_HIDING})
elseif(MSVC)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Hiding`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `hidden`

```
    set(_SYMBOL_EXTERN "__attribute__ ((__visibility__ (\"default\")))")
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
  elseif(CMAKE_COMPILER_IS...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `hide`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `hiding`

```
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Intel`

```
    set(_CFLAG_SYMBOLS_HIDE "-xldscope=hidden")
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 9.0)
    # ...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `icc`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `ignore`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `include`

```
###########################################################################
include(CheckCSourceCompiles)

```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `int`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `internal`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## J

### `just`

```
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 9.0)
    # note: this should probably just check for versio...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## L

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `let`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `libcurl`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## M

### `MATCHES`

```

  if(CMAKE_C_COMPILER_ID MATCHES "Clang" AND NOT MSVC)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `MSVC`

```

  if(CMAKE_C_COMPILER_ID MATCHES "Clang" AND NOT MSVC)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `main`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `mark_as_advanced`

```
option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CURL...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `memory`

```
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `message`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## N

### `NOT`

```

  if(CMAKE_C_COMPILER_ID MATCHES "Clang" AND NOT MSVC)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `need`

```
if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `not`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `note`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## O

### `OFF`

```
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
endif()
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `officially`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `option`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## P

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `present`

```
  if(NOT CMAKE_VERSION VERSION_LESS 3.7)
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS TRUE) #present since 3.4.3 but broken
    set(HIDES_CURL_PRIVATE_SYM...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `printf`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `prior`

```
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the autotools don't care, so let's ignor...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `private`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `probably`

```
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 9.0)
    # note: this should probably just check for versio...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## R

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `regardless`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `return`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `SUPPORTS_SYMBOL_HIDING`

```
if(CURL_HIDDEN_SYMBOLS)
  set(SUPPORTS_SYMBOL_HIDING FALSE)

```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Set`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `SunPro`

```
    endif()
  elseif(CMAKE_C_COMPILER_ID MATCHES "SunPro" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 8.0)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `same`

```
    # note: this should probably just check for version 9.1.045 but I'm not 100% sure
    #       so let's do it the same way autotools do.
    set(SU...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `set`

```
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
endif()
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `since`

```
  if(NOT CMAKE_VERSION VERSION_LESS 3.7)
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS TRUE) #present since 3.4.3 but broken
    set(HIDES_CURL_PRIVATE_SYM...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `stdio`

```
    set(_CFLAG_SYMBOLS_HIDE "-fvisibility=hidden")
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility ...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `sure`

```
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 9.0)
    # note: this should probably just check for versio...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `symbol`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `symbols`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## T

### `TRUE`

```
  if(CMAKE_C_COMPILER_ID MATCHES "Clang" AND NOT MSVC)
    set(SUPPORTS_SYMBOL_HIDING TRUE)
    set(_SYMBOL_EXTERN "__attribute__ ((__visibility__ (\"...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `test`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `that`

```

option(CURL_HIDDEN_SYMBOLS "Set to ON to hide libcurl internal symbols (=hide all symbols that aren't officially external)." ON)
mark_as_advanced(CUR...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `tracking`

```
  # e.g. curl_easy_perform_ev() or curl_dbg_*(),
  # so disable symbol hiding for debug builds and for memory tracking.
  set(CURL_HIDDEN_SYMBOLS OFF)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## U

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## V

### `VERSION_LESS`

```
  elseif(CMAKE_COMPILER_IS_GNUCC)
    if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.4)
      # note: this is considered buggy prior to 4.0 but the au...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `version`

```
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 9.0)
    # note: this should probably just check for versio...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `void`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## W

### `WARNING`

```
  else()
    message(WARNING "Hiding private symbols regardless CURL_HIDDEN_SYMBOLS being disabled.")
    set(HIDES_CURL_PRIVATE_SYMBOLS TRUE)
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `WIN32`

```

if(WIN32 AND (ENABLE_DEBUG OR ENABLE_CURLDEBUG))
  # We need to export internal debug functions,
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `way`

```
    # note: this should probably just check for version 9.1.045 but I'm not 100% sure
    #       so let's do it the same way autotools do.
    set(SU...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## X

### `xldscope`

```
    set(_SYMBOL_EXTERN "__global")
    set(_CFLAG_SYMBOLS_HIDE "-xldscope=hidden")
  elseif(CMAKE_C_COMPILER_ID MATCHES "Intel" AND NOT CMAKE_C_COMPIL...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


## _

### `_no_bug`

```
    check_c_source_compiles("#include <stdio.h>
        int main (void) { printf(\"icc fvisibility bug test\"); return 0; }" _no_bug)
    if(NOT _no_b...
```

[↑ Back to docs](CurlSymbolHiding_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
