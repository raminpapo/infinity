# Keywords Index: Macros.cmake

**Source:** `third_party/curl/CMake/Macros.cmake`
**Total Keywords:** 156

---


## A

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Macros_cmake_docs.md)

### `APPEND`

```
      message(STATUS "Performing Test ${CURL_TEST} - Success")
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `AUTO`

```
macro(optional_dependency DEPENDENCY)
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_prop...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `add`

```

# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
```

[↑ Back to docs](Macros_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)


## B

### `Build`

```
macro(optional_dependency DEPENDENCY)
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_prop...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Macros_cmake_docs.md)


## C

### `CACHE`

```
    if(${CURL_TEST})
      set(${CURL_TEST} 1 CACHE INTERNAL "Curl test ${FUNCTION}")
      message(STATUS "Performing Test ${CURL_TEST} - Success")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMAKE_BINARY_DIR`

```
    try_compile(${CURL_TEST}
      ${CMAKE_BINARY_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
      ${CMAKE_BINARY_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
      CMAKE_FLAGS -DCOMPILE_DEFINITIONS:STRING=${MACRO_CHECK_FUNCTION_DE...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMAKE_FILES_DIRECTORY`

```
      message(STATUS "Performing Test ${CURL_TEST} - Success")
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMAKE_FLAGS`

```
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
      CMAKE_FLAGS -DCOMPILE_DEFINITIONS:STRING=${MACRO_CHECK_FUNCTION_DEFINITIONS}
      "${CURL_T...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMAKE_REQUIRED_FLAGS`

```
    set(MACRO_CHECK_FUNCTION_DEFINITIONS
      "-D${CURL_TEST} ${CURL_TEST_DEFINES} ${CMAKE_REQUIRED_FLAGS}")
    if(CMAKE_REQUIRED_LIBRARIES)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMAKE_REQUIRED_LIBRARIES`

```
      "-D${CURL_TEST} ${CURL_TEST_DEFINES} ${CMAKE_REQUIRED_FLAGS}")
    if(CMAKE_REQUIRED_LIBRARIES)
      set(CURL_TEST_ADD_LIBRARIES
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMake`

```
      ${CMAKE_BINARY_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
      CMAKE_FLAGS -DCOMPILE_DEFINITIONS:STRING=${MACRO_CHECK_FUNCTION_DE...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMakeError`

```
      set(${CURL_TEST} "" CACHE INTERNAL "Curl test ${FUNCTION}")
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeError.log
       ...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CMakeOutput`

```
      message(STATUS "Performing Test ${CURL_TEST} - Success")
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CURL_`

```
macro(check_include_file_concat FILE VARIABLE)
  check_include_files("${CURL_INCLUDES};${FILE}" ${VARIABLE})
  if(${VARIABLE})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CURL_INCLUDES`

```
macro(check_include_file_concat FILE VARIABLE)
  check_include_files("${CURL_INCLUDES};${FILE}" ${VARIABLE})
  if(${VARIABLE})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CURL_TEST`

```
    set(CURL_INCLUDES ${CURL_INCLUDES} ${FILE})
    set(CURL_TEST_DEFINES "${CURL_TEST_DEFINES} -D${VARIABLE}")
  endif()
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CURL_TEST_ADD_LIBRARIES`

```
    if(CMAKE_REQUIRED_LIBRARIES)
      set(CURL_TEST_ADD_LIBRARIES
        "-DLINK_LIBRARIES:STRING=${CMAKE_REQUIRED_LIBRARIES}")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CURL_TEST_DEFINES`

```
    set(CURL_INCLUDES ${CURL_INCLUDES} ${FILE})
    set(CURL_TEST_DEFINES "${CURL_TEST_DEFINES} -D${VARIABLE}")
  endif()
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Check`

```

# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Curl`

```
      ${CMAKE_BINARY_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
      CMAKE_FLAGS -DCOMPILE_DEFINITIONS:STRING=${MACRO_CHECK_FUNCTION_DE...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `CurlTests`

```
      ${CMAKE_BINARY_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
      CMAKE_FLAGS -DCOMPILE_DEFINITIONS:STRING=${MACRO_CHECK_FUNCTION_DE...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `called`

```
# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
# possibly dependent hea...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `check_include_file_concat`

```
# compiled correctly.
macro(check_include_file_concat FILE VARIABLE)
  check_include_files("${CURL_INCLUDES};${FILE}" ${VARIABLE})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `check_include_files`

```
macro(check_include_file_concat FILE VARIABLE)
  check_include_files("${CURL_INCLUDES};${FILE}" ${VARIABLE})
  if(${VARIABLE})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `compiled`

```
# possibly dependent header files.  Some headers depend on others to be
# compiled correctly.
macro(check_include_file_concat FILE VARIABLE)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `convenience`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `correctly`

```
# possibly dependent header files.  Some headers depend on others to be
# compiled correctly.
macro(check_include_file_concat FILE VARIABLE)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `curl_internal_test`

```
# For other curl specific tests, use this macro.
macro(curl_internal_test CURL_TEST)
  if(NOT DEFINED "${CURL_TEST}")
```

[↑ Back to docs](Macros_cmake_docs.md)


## D

### `DCOMPILE_DEFINITIONS`

```
      ${CMAKE_CURRENT_SOURCE_DIR}/CMake/CurlTests.c
      CMAKE_FLAGS -DCOMPILE_DEFINITIONS:STRING=${MACRO_CHECK_FUNCTION_DEFINITIONS}
      "${CURL_T...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `DEFINED`

```
macro(curl_internal_test CURL_TEST)
  if(NOT DEFINED "${CURL_TEST}")
    set(MACRO_CHECK_FUNCTION_DEFINITIONS
```

[↑ Back to docs](Macros_cmake_docs.md)

### `DEPENDENCY`

```

macro(optional_dependency DEPENDENCY)
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `DLINK_LIBRARIES`

```
      set(CURL_TEST_ADD_LIBRARIES
        "-DLINK_LIBRARIES:STRING=${CMAKE_REQUIRED_LIBRARIES}")
    endif()
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `defines`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `depend`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `dependent`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Macros_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)


## E

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `else`

```
        "${OUTPUT}\n")
    else()
      message(STATUS "Performing Test ${CURL_TEST} - Failed")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `elseif`

```
    find_package(${DEPENDENCY})
  elseif(CURL_${DEPENDENCY})
    find_package(${DEPENDENCY} REQUIRED)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `endif`

```
    set(CURL_TEST_DEFINES "${CURL_TEST_DEFINES} -D${VARIABLE}")
  endif()
endmacro()
```

[↑ Back to docs](Macros_cmake_docs.md)

### `endmacro`

```
  endif()
endmacro()

```

[↑ Back to docs](Macros_cmake_docs.md)

### `exists`

```

# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
```

[↑ Back to docs](Macros_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Macros_cmake_docs.md)


## F

### `FILE`

```
# compiled correctly.
macro(check_include_file_concat FILE VARIABLE)
  check_include_files("${CURL_INCLUDES};${FILE}" ${VARIABLE})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `FUNCTION`

```
  if(NOT DEFINED "${CURL_TEST}")
    set(MACRO_CHECK_FUNCTION_DEFINITIONS
      "-D${CURL_TEST} ${CURL_TEST_DEFINES} ${CMAKE_REQUIRED_FLAGS}")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Failed`

```
    else()
      message(STATUS "Performing Test ${CURL_TEST} - Failed")
      set(${CURL_TEST} "" CACHE INTERNAL "Curl test ${FUNCTION}")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `File`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `For`

```

# For other curl specific tests, use this macro.
macro(curl_internal_test CURL_TEST)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `failed`

```
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeError.log
        "Performing Test ${CURL_TEST} failed with the following output:\n...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `feature`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `files`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `find_package`

```
  if(CURL_${DEPENDENCY} STREQUAL AUTO)
    find_package(${DEPENDENCY})
  elseif(CURL_${DEPENDENCY})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `following`

```
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "Performing Test ${CURL_TEST} passed with the following output:\...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `for`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Macros_cmake_docs.md)


## H

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `header`

```

# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
```

[↑ Back to docs](Macros_cmake_docs.md)

### `headers`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](Macros_cmake_docs.md)


## I

### `INTERNAL`

```
    if(${CURL_TEST})
      set(${CURL_TEST} 1 CACHE INTERNAL "Curl test ${FUNCTION}")
      message(STATUS "Performing Test ${CURL_TEST} - Success")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `intended`

```
# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
# possibly dependent hea...
```

[↑ Back to docs](Macros_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](Macros_cmake_docs.md)


## L

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `list`

```

# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
```

[↑ Back to docs](Macros_cmake_docs.md)

### `log`

```
      message(STATUS "Performing Test ${CURL_TEST} - Success")
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "...
```

[↑ Back to docs](Macros_cmake_docs.md)


## M

### `MACRO_CHECK_FUNCTION_DEFINITIONS`

```
  if(NOT DEFINED "${CURL_TEST}")
    set(MACRO_CHECK_FUNCTION_DEFINITIONS
      "-D${CURL_TEST} ${CURL_TEST_DEFINES} ${CMAKE_REQUIRED_FLAGS}")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `macro`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `macros`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `message`

```

    message(STATUS "Performing Test ${CURL_TEST}")
    try_compile(${CURL_TEST}
```

[↑ Back to docs](Macros_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `multiple`

```
# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
# possibly dependent hea...
```

[↑ Back to docs](Macros_cmake_docs.md)


## N

### `NOT`

```
macro(curl_internal_test CURL_TEST)
  if(NOT DEFINED "${CURL_TEST}")
    set(MACRO_CHECK_FUNCTION_DEFINITIONS
```

[↑ Back to docs](Macros_cmake_docs.md)


## O

### `OFF`

```
macro(optional_dependency DEPENDENCY)
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_prop...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `OUTPUT`

```
      "${CURL_TEST_ADD_LIBRARIES}"
      OUTPUT_VARIABLE OUTPUT)
    if(${CURL_TEST})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `OUTPUT_VARIABLE`

```
      "${CURL_TEST_ADD_LIBRARIES}"
      OUTPUT_VARIABLE OUTPUT)
    if(${CURL_TEST})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `optional_dependency`

```

macro(optional_dependency DEPENDENCY)
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `other`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `others`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `output`

```
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "Performing Test ${CURL_TEST} passed with the following output:\...
```

[↑ Back to docs](Macros_cmake_docs.md)


## P

### `PROPERTY`

```
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_property(CACHE CURL_${DEPENDENCY} PROPERTY...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Performing`

```

    message(STATUS "Performing Test ${CURL_TEST}")
    try_compile(${CURL_TEST}
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](Macros_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `passed`

```
      file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
        "Performing Test ${CURL_TEST} passed with the following output:\...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `possibly`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)


## R

### `REQUIRED`

```
    set(MACRO_CHECK_FUNCTION_DEFINITIONS
      "-D${CURL_TEST} ${CURL_TEST_DEFINES} ${CMAKE_REQUIRED_FLAGS}")
    if(CMAKE_REQUIRED_LIBRARIES)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `STATUS`

```

    message(STATUS "Performing Test ${CURL_TEST}")
    try_compile(${CURL_TEST}
```

[↑ Back to docs](Macros_cmake_docs.md)

### `STREQUAL`

```

  if(CURL_${DEPENDENCY} STREQUAL AUTO)
    find_package(${DEPENDENCY})
```

[↑ Back to docs](Macros_cmake_docs.md)

### `STRING`

```
      set(CURL_TEST_ADD_LIBRARIES
        "-DLINK_LIBRARIES:STRING=${CMAKE_REQUIRED_LIBRARIES}")
    endif()
```

[↑ Back to docs](Macros_cmake_docs.md)

### `STRINGS`

```
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_property(CACHE CURL_${DEPENDENCY} PROPERTY...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Some`

```
# This macro is intended to be called multiple times with a sequence of
# possibly dependent header files.  Some headers depend on others to be
# comp...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `Success`

```
      set(${CURL_TEST} 1 CACHE INTERNAL "Curl test ${FUNCTION}")
      message(STATUS "Performing Test ${CURL_TEST} - Success")
      file(APPEND ${CM...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `sequence`

```
# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
# possibly dependent hea...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `set`

```
  if(${VARIABLE})
    set(CURL_INCLUDES ${CURL_INCLUDES} ${FILE})
    set(CURL_TEST_DEFINES "${CURL_TEST_DEFINES} -D${VARIABLE}")
```

[↑ Back to docs](Macros_cmake_docs.md)

### `set_property`

```
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_property(CACHE CURL_${DEPENDENCY} PROPERTY...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `specific`

```

# For other curl specific tests, use this macro.
macro(curl_internal_test CURL_TEST)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `support`

```
macro(optional_dependency DEPENDENCY)
  set(CURL_${DEPENDENCY} AUTO CACHE STRING "Build curl with ${DEPENDENCY} support (AUTO, ON or OFF)")
  set_prop...
```

[↑ Back to docs](Macros_cmake_docs.md)


## T

### `Test`

```

    message(STATUS "Performing Test ${CURL_TEST}")
    try_compile(${CURL_TEST}
```

[↑ Back to docs](Macros_cmake_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `test`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `testing`

```
###########################################################################
#File defines convenience macros for available feature testing

```

[↑ Back to docs](Macros_cmake_docs.md)

### `tests`

```

# For other curl specific tests, use this macro.
macro(curl_internal_test CURL_TEST)
```

[↑ Back to docs](Macros_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `times`

```
# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
# possibly dependent hea...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `try_compile`

```
    message(STATUS "Performing Test ${CURL_TEST}")
    try_compile(${CURL_TEST}
      ${CMAKE_BINARY_DIR}
```

[↑ Back to docs](Macros_cmake_docs.md)


## U

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](Macros_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)


## V

### `VARIABLE`

```
# compiled correctly.
macro(check_include_file_concat FILE VARIABLE)
  check_include_files("${CURL_INCLUDES};${FILE}" ${VARIABLE})
```

[↑ Back to docs](Macros_cmake_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Macros_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](Macros_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](Macros_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](Macros_cmake_docs.md)

### `with`

```
# Check if header file exists and add it to the list.
# This macro is intended to be called multiple times with a sequence of
# possibly dependent hea...
```

[↑ Back to docs](Macros_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](Macros_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](Macros_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
