# Keywords Index: OtherTests.cmake

**Source:** `third_party/curl/CMake/OtherTests.cmake`
**Total Keywords:** 161

---


## A

### `AIX`

```
elseif(APPLE OR
       CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
       CMAKE_SYSTEM_NAME STREQUAL "FreeBSD" OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `AND`

```
    set(CMAKE_EXTRA_INCLUDE_FILES "winsock2.h")
    set(CMAKE_REQUIRED_DEFINITIONS "-DWIN32_LEAN_AND_MEAN")
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `APPLE`

```

if(NOT CMAKE_CROSSCOMPILING AND NOT APPLE)
  set(_source_epilogue "#undef inline")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `add_header_include`

```

macro(add_header_include check header)
  if(${check})
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `after`

```
        /* detect the 10.12 poll() breakage */
        struct timeval before, after;
        int rc;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## B

### `BSD`

```
       CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
       CMAKE_SYSTEM_NAME STREQUAL "FreeBSD" OR
       CMAKE_SYSTEM_NAME STREQUAL "HP-UX" OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `before`

```
        /* detect the 10.12 poll() breakage */
        struct timeval before, after;
        int rc;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `breakage`

```
      else {
        /* detect the 10.12 poll() breakage */
        struct timeval before, after;
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## C

### `CLOCK_MONOTONIC_RAW`

```
      struct timespec ts;
      (void)clock_gettime(CLOCK_MONOTONIC_RAW, &ts);
      return 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CMAKE_CROSSCOMPILING`

```

if(NOT CMAKE_CROSSCOMPILING AND NOT APPLE)
  set(_source_epilogue "#undef inline")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CMAKE_EXTRA_INCLUDE_FILES`

```
if(NOT DEFINED HAVE_STRUCT_SOCKADDR_STORAGE)
  set(CMAKE_EXTRA_INCLUDE_FILES)
  if(WIN32)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CMAKE_REQUIRED_DEFINITIONS`

```
    set(CMAKE_EXTRA_INCLUDE_FILES "winsock2.h")
    set(CMAKE_REQUIRED_DEFINITIONS "-DWIN32_LEAN_AND_MEAN")
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CMAKE_REQUIRED_LIBRARIES`

```
    set(CMAKE_REQUIRED_DEFINITIONS "-DWIN32_LEAN_AND_MEAN")
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
  elseif(HAVE_SYS_SOCKET_H)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CMAKE_SYSTEM_NAME`

```
elseif(APPLE OR
       CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
       CMAKE_SYSTEM_NAME STREQUAL "FreeBSD" OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CMAKE_TRY_COMPILE_TARGET_TYPE`

```

set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CheckCSourceCompiles`

```
###########################################################################
include(CheckCSourceCompiles)
include(CheckCSourceRuns)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CheckCSourceRuns`

```
include(CheckCSourceCompiles)
include(CheckCSourceRuns)
include(CheckTypeSize)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `CheckTypeSize`

```
include(CheckCSourceRuns)
include(CheckTypeSize)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `check`

```

macro(add_header_include check header)
  if(${check})
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `check_c_source_compiles`

```
  add_header_include(HAVE_SYS_SOCKET_H "sys/socket.h")
  check_c_source_compiles("${_source_epilogue}
    int main(void)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `check_c_source_runs`

```
  add_header_include(HAVE_POLL_H "poll.h")
  check_c_source_runs("${_source_epilogue}
    #include <stdlib.h>
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `check_type_size`

```
  endif()
  check_type_size("struct sockaddr_storage" SIZEOF_STRUCT_SOCKADDR_STORAGE)
  set(HAVE_STRUCT_SOCKADDR_STORAGE ${HAVE_SIZEOF_STRUCT_SOCKADDR...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `clock_gettime`

```
      struct timespec ts;
      (void)clock_gettime(CLOCK_MONOTONIC_RAW, &ts);
      return 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `compilation`

```
    #else
      #error force compilation error
    #endif
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## D

### `DEFINED`

```

if(NOT DEFINED HAVE_STRUCT_SOCKADDR_STORAGE)
  set(CMAKE_EXTRA_INCLUDE_FILES)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `DWIN32_LEAN_AND_MEAN`

```
    set(CMAKE_EXTRA_INCLUDE_FILES "winsock2.h")
    set(CMAKE_REQUIRED_DEFINITIONS "-DWIN32_LEAN_AND_MEAN")
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `Detect`

```

# Detect HAVE_GETADDRINFO_THREADSAFE

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `defined`

```
        {
        #if defined(_POSIX_C_SOURCE) && (_POSIX_C_SOURCE >= 200809L)
          return 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `detect`

```
      else {
        /* detect the 10.12 poll() breakage */
        struct timeval before, after;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## E

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `elif`

```
          return 0;
        #elif defined(_XOPEN_SOURCE) && (_XOPEN_SOURCE >= 700)
          return 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `else`

```
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
  elseif(HAVE_SYS_SOCKET_H)
    set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `elseif`

```
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
  elseif(HAVE_SYS_SOCKET_H)
    set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `endif`

```
      #include <${header}>")
  endif()
endmacro()
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `endmacro`

```
  endif()
endmacro()

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `error`

```
    #else
      #error force compilation error
    #endif
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## F

### `FALSE`

```
elseif(NOT HAVE_GETADDRINFO)
  set(HAVE_GETADDRINFO_THREADSAFE FALSE)
elseif(APPLE OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `FreeBSD`

```
       CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
       CMAKE_SYSTEM_NAME STREQUAL "FreeBSD" OR
       CMAKE_SYSTEM_NAME STREQUAL "HP-UX" OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `fail`

```
      if(0 != poll(0, 0, 10)) {
        return 1; /* fail */
      }
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `flag`

```
    {
      int flag = MSG_NOSIGNAL;
      (void)flag;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `force`

```
    #else
      #error force compilation error
    #endif
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## G

### `gettimeofday`

```

        gettimeofday(&before, NULL);
        rc = poll(NULL, 0, 500);
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## H

### `HAVE_CLOCK_GETTIME_MONOTONIC_RAW`

```

if(NOT WIN32 AND NOT DEFINED HAVE_CLOCK_GETTIME_MONOTONIC_RAW)
  set(_source_epilogue "#undef inline")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_GETADDRINFO`

```

# Detect HAVE_GETADDRINFO_THREADSAFE

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_GETADDRINFO_THREADSAFE`

```

# Detect HAVE_GETADDRINFO_THREADSAFE

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_H_ERRNO`

```
    #endif
    }" HAVE_H_ERRNO)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_H_ERRNO_ASSIGNABLE`

```
        return h_errno != 0 ? 1 : 0;
      }" HAVE_H_ERRNO_ASSIGNABLE)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_H_ERRNO_SBS_ISSUE_7`

```
        #endif
        }" HAVE_H_ERRNO_SBS_ISSUE_7)
    endif()
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_MSG_NOSIGNAL`

```
      return 0;
    }" HAVE_MSG_NOSIGNAL)
endif()
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_NETDB_H`

```
  add_header_include(HAVE_SYS_TIME_H "sys/time.h")
  add_header_include(HAVE_NETDB_H "netdb.h")
  check_c_source_compiles("${_source_epilogue}
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_POLL_FINE`

```
      return 0;
    }" HAVE_POLL_FINE)
endif()
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_POLL_H`

```
  add_header_include(HAVE_SYS_POLL_H "sys/poll.h")
  add_header_include(HAVE_POLL_H "poll.h")
  check_c_source_runs("${_source_epilogue}
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_SIZEOF_STRUCT_SOCKADDR_STORAGE`

```
  check_type_size("struct sockaddr_storage" SIZEOF_STRUCT_SOCKADDR_STORAGE)
  set(HAVE_STRUCT_SOCKADDR_STORAGE ${HAVE_SIZEOF_STRUCT_SOCKADDR_STORAGE})...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_STRUCT_SOCKADDR_STORAGE`

```

if(NOT DEFINED HAVE_STRUCT_SOCKADDR_STORAGE)
  set(CMAKE_EXTRA_INCLUDE_FILES)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_STRUCT_TIMEVAL`

```
    return 0;
  }" HAVE_STRUCT_TIMEVAL)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_SYS_POLL_H`

```
  set(_source_epilogue "#undef inline")
  add_header_include(HAVE_SYS_POLL_H "sys/poll.h")
  add_header_include(HAVE_POLL_H "poll.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_SYS_SOCKET_H`

```
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
  elseif(HAVE_SYS_SOCKET_H)
    set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_SYS_TIME_H`

```
set(_source_epilogue "#undef inline")
add_header_include(HAVE_SYS_TIME_H "sys/time.h")
check_c_source_compiles("${_source_epilogue}
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `HAVE_SYS_TYPES_H`

```
  set(_source_epilogue "#undef inline")
  add_header_include(HAVE_SYS_TYPES_H "sys/types.h")
  add_header_include(HAVE_SYS_SOCKET_H "sys/socket.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `h_errno`

```
    {
    #ifdef h_errno
      return 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `header`

```

macro(add_header_include check header)
  if(${check})
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `ifdef`

```
    {
    #ifdef h_errno
      return 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `include`

```
###########################################################################
include(CheckCSourceCompiles)
include(CheckCSourceRuns)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `inline`

```
if(NOT WIN32)
  set(_source_epilogue "#undef inline")
  add_header_include(HAVE_SYS_TYPES_H "sys/types.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `int`

```
  check_c_source_compiles("${_source_epilogue}
    int main(void)
    {
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## L

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## M

### `MATCHES`

```
  set(HAVE_GETADDRINFO_THREADSAFE TRUE)
elseif(CMAKE_SYSTEM_NAME MATCHES "BSD")
  set(HAVE_GETADDRINFO_THREADSAFE FALSE)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `MSG_NOSIGNAL`

```
    {
      int flag = MSG_NOSIGNAL;
      (void)flag;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `MidnightBSD`

```
       CMAKE_SYSTEM_NAME STREQUAL "HP-UX" OR
       CMAKE_SYSTEM_NAME STREQUAL "MidnightBSD" OR
       CMAKE_SYSTEM_NAME STREQUAL "NetBSD" OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `macro`

```

macro(add_header_include check header)
  if(${check})
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `main`

```
  check_c_source_compiles("${_source_epilogue}
    int main(void)
    {
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## N

### `NOT`

```

if(NOT DEFINED HAVE_STRUCT_SOCKADDR_STORAGE)
  set(CMAKE_EXTRA_INCLUDE_FILES)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `NULL`

```

        gettimeofday(&before, NULL);
        rc = poll(NULL, 0, 500);
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `NetBSD`

```
       CMAKE_SYSTEM_NAME STREQUAL "MidnightBSD" OR
       CMAKE_SYSTEM_NAME STREQUAL "NetBSD" OR
       CMAKE_SYSTEM_NAME STREQUAL "SunOS")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `netdb`

```
  add_header_include(HAVE_SYS_TIME_H "sys/time.h")
  add_header_include(HAVE_NETDB_H "netdb.h")
  check_c_source_compiles("${_source_epilogue}
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## O

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## P

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `poll`

```
  set(_source_epilogue "#undef inline")
  add_header_include(HAVE_SYS_POLL_H "sys/poll.h")
  add_header_include(HAVE_POLL_H "poll.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## R

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `return`

```
      (void)flag;
      return 0;
    }" HAVE_MSG_NOSIGNAL)
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## S

### `SIZEOF_STRUCT_SOCKADDR_STORAGE`

```
  endif()
  check_type_size("struct sockaddr_storage" SIZEOF_STRUCT_SOCKADDR_STORAGE)
  set(HAVE_STRUCT_SOCKADDR_STORAGE ${HAVE_SIZEOF_STRUCT_SOCKADDR...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `STATIC_LIBRARY`

```

set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `STREQUAL`

```
elseif(APPLE OR
       CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
       CMAKE_SYSTEM_NAME STREQUAL "FreeBSD" OR
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `SunOS`

```
       CMAKE_SYSTEM_NAME STREQUAL "NetBSD" OR
       CMAKE_SYSTEM_NAME STREQUAL "SunOS")
  set(HAVE_GETADDRINFO_THREADSAFE TRUE)
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `set`

```
  if(${check})
    set(_source_epilogue "${_source_epilogue}
      #include <${header}>")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `size_t`

```
        int rc;
        size_t us;

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `sockaddr_storage`

```
  endif()
  check_type_size("struct sockaddr_storage" SIZEOF_STRUCT_SOCKADDR_STORAGE)
  set(HAVE_STRUCT_SOCKADDR_STORAGE ${HAVE_SIZEOF_STRUCT_SOCKADDR...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `socket`

```
  elseif(HAVE_SYS_SOCKET_H)
    set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
  endif()
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `stdlib`

```
  check_c_source_runs("${_source_epilogue}
    #include <stdlib.h>
    #include <sys/time.h>
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `struct`

```
  endif()
  check_type_size("struct sockaddr_storage" SIZEOF_STRUCT_SOCKADDR_STORAGE)
  set(HAVE_STRUCT_SOCKADDR_STORAGE ${HAVE_SIZEOF_STRUCT_SOCKADDR...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `sys`

```
  elseif(HAVE_SYS_SOCKET_H)
    set(CMAKE_EXTRA_INCLUDE_FILES "sys/socket.h")
  endif()
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## T

### `TRUE`

```
       CMAKE_SYSTEM_NAME STREQUAL "SunOS")
  set(HAVE_GETADDRINFO_THREADSAFE TRUE)
elseif(CMAKE_SYSTEM_NAME MATCHES "BSD")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `time`

```
set(_source_epilogue "#undef inline")
add_header_include(HAVE_SYS_TIME_H "sys/time.h")
check_c_source_compiles("${_source_epilogue}
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `timespec`

```
    {
      struct timespec ts;
      (void)clock_gettime(CLOCK_MONOTONIC_RAW, &ts);
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `timeval`

```
  {
    struct timeval ts;
    ts.tv_sec  = 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `tv_sec`

```
    struct timeval ts;
    ts.tv_sec  = 0;
    ts.tv_usec = 0;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `tv_usec`

```
    ts.tv_sec  = 0;
    ts.tv_usec = 0;
    (void)ts;
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `types`

```
  set(_source_epilogue "#undef inline")
  add_header_include(HAVE_SYS_TYPES_H "sys/types.h")
  add_header_include(HAVE_SYS_SOCKET_H "sys/socket.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## U

### `undef`

```
if(NOT WIN32)
  set(_source_epilogue "#undef inline")
  add_header_include(HAVE_SYS_TYPES_H "sys/types.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `unset`

```

unset(CMAKE_TRY_COMPILE_TARGET_TYPE)

```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## V

### `void`

```
  check_c_source_compiles("${_source_epilogue}
    int main(void)
    {
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `WIN32`

```
  set(CMAKE_EXTRA_INCLUDE_FILES)
  if(WIN32)
    set(CMAKE_EXTRA_INCLUDE_FILES "winsock2.h")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `winsock2`

```
  if(WIN32)
    set(CMAKE_EXTRA_INCLUDE_FILES "winsock2.h")
    set(CMAKE_REQUIRED_DEFINITIONS "-DWIN32_LEAN_AND_MEAN")
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `ws2_32`

```
    set(CMAKE_REQUIRED_DEFINITIONS "-DWIN32_LEAN_AND_MEAN")
    set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
  elseif(HAVE_SYS_SOCKET_H)
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](OtherTests_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](OtherTests_cmake_docs.md)


## _

### `_source_epilogue`

```
  if(${check})
    set(_source_epilogue "${_source_epilogue}
      #include <${header}>")
```

[↑ Back to docs](OtherTests_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
