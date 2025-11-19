# Keywords Index: utils.cmake

**Source:** `cmake/utils.cmake`
**Total Keywords:** 168

---


## A

### `ADD_OPTION_GPROF`

```

macro(ADD_OPTION_GPROF DEFAULT)
  if (CMAKE_COMPILER_IS_GNUCXX)
```

[↑ Back to docs](utils_cmake_docs.md)

### `AND`

```

  if (WIN32 AND NOT CYGWIN)
    set(home $ENV{USERPROFILE})
```

[↑ Back to docs](utils_cmake_docs.md)

### `ANY`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](utils_cmake_docs.md)

### `ARGN`

```

    foreach(arg IN LISTS ARGN)
      parse_var(${arg} key value)
```

[↑ Back to docs](utils_cmake_docs.md)

### `ASF`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `AVAILABLE`

```
  else ()
    message(STATUS "gprof generation NOT AVAILABLE - Not a GNU compiler")
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `Apache`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `add_subdirectory`

```

    add_subdirectory(${${dep}_SOURCE_DIR} ${${dep}_BINARY_DIR} EXCLUDE_FROM_ALL)

```

[↑ Back to docs](utils_cmake_docs.md)

### `additional`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](utils_cmake_docs.md)

### `agreements`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `and`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](utils_cmake_docs.md)

### `apache`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](utils_cmake_docs.md)

### `archive`

```
  FetchContent_DeclareWithMirror(${dep}
    https://github.com/${repo}/archive/${tag}.zip
    ${hash}
```

[↑ Back to docs](utils_cmake_docs.md)

### `arg`

```

macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
```

[↑ Back to docs](utils_cmake_docs.md)


## B

### `BASIS`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](utils_cmake_docs.md)


## C

### `CACHE`

```
      set(${key}_OLD ${${key}})
      set(${key} ${value} CACHE INTERNAL "")
    endforeach()
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_COMPILER_IS_GNUCXX`

```
macro(ADD_OPTION_GPROF DEFAULT)
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_CXX_FLAGS`

```
      set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -pg")
      set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pg")
      set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINK...
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_C_FLAGS`

```
      message(STATUS "Using gprof output for ${CMAKE_PROJECT_NAME}")
      set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -pg")
      set(CMAKE_CXX_FLAGS "${CMAK...
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_EXE_LINKER_FLAGS`

```
      set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pg")
      set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -pg")
      set(CMAKE_SHARED_LINKER_FL...
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_FIND_LIBRARY_PREFIXES`

```
macro(SET_FIND_LIBRARY_OPTIONS _prefixes _suffixes)
  set(_CMAKE_FIND_LIBRARY_PREFIXES "${CMAKE_FIND_LIBRARY_PREFIXES}")
  set(_CMAKE_FIND_LIBRARY_SUF...
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_FIND_LIBRARY_SUFFIXES`

```
  set(_CMAKE_FIND_LIBRARY_PREFIXES "${CMAKE_FIND_LIBRARY_PREFIXES}")
  set(_CMAKE_FIND_LIBRARY_SUFFIXES "${CMAKE_FIND_LIBRARY_SUFFIXES}")

```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_PROJECT_NAME`

```
    if (USE_GPROF)
      message(STATUS "Using gprof output for ${CMAKE_PROJECT_NAME}")
      set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -pg")
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_SHARED_LINKER_FLAGS`

```
      set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -pg")
      set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -pg")
    else ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `CMAKE_VERSION`

```
  string(SUBSTRING ${in} 1 -1 tail)
  if (CMAKE_VERSION VERSION_LESS 3.20)
    file(TO_CMAKE_PATH ${home}${tail} out)
```

[↑ Back to docs](utils_cmake_docs.md)

### `CONDITIONS`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](utils_cmake_docs.md)

### `CONVERT`

```
  else ()
    cmake_path(CONVERT ${home}${tail} TO_CMAKE_PATH_LIST out)
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `CYGWIN`

```

  if (WIN32 AND NOT CYGWIN)
    set(home $ENV{USERPROFILE})
```

[↑ Back to docs](utils_cmake_docs.md)

### `Compile`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)

### `cmake_path`

```
  else ()
    cmake_path(CONVERT ${home}${tail} TO_CMAKE_PATH_LIST out)
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `code`

```
# usage:
# expand_path("~/code" x)
function(expand_path in outvar)
```

[↑ Back to docs](utils_cmake_docs.md)

### `com`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](utils_cmake_docs.md)

### `compiler`

```
  else ()
    message(STATUS "gprof generation NOT AVAILABLE - Not a GNU compiler")
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `compliance`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](utils_cmake_docs.md)

### `contributor`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `copy`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](utils_cmake_docs.md)

### `copyright`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](utils_cmake_docs.md)


## D

### `DEFAULT`

```

macro(ADD_OPTION_GPROF DEFAULT)
  if (CMAKE_COMPILER_IS_GNUCXX)
```

[↑ Back to docs](utils_cmake_docs.md)

### `DEPS_FETCH_PROXY`

```
  FetchContent_Declare(${dep}
    URL ${DEPS_FETCH_PROXY}${url}
    URL_HASH ${hash}
```

[↑ Back to docs](utils_cmake_docs.md)

### `dep`

```

function(FetchContent_MakeAvailableWithArgs dep)
  if(NOT ${dep}_POPULATED)
```

[↑ Back to docs](utils_cmake_docs.md)

### `directory`

```

    add_subdirectory(${${dep}_SOURCE_DIR} ${${dep}_BINARY_DIR} EXCLUDE_FROM_ALL)

```

[↑ Back to docs](utils_cmake_docs.md)

### `distributed`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)


## E

### `ENV`

```
  if (WIN32 AND NOT CYGWIN)
    set(home $ENV{USERPROFILE})
  else ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `EXCLUDE_FROM_ALL`

```

    add_subdirectory(${${dep}_SOURCE_DIR} ${${dep}_BINARY_DIR} EXCLUDE_FROM_ALL)

```

[↑ Back to docs](utils_cmake_docs.md)

### `either`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](utils_cmake_docs.md)

### `else`

```
      set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -pg")
    else ()
      message(STATUS "NOT using gprof output for ${CMAKE_PROJECT_NAME...
```

[↑ Back to docs](utils_cmake_docs.md)

### `endforeach`

```
      set(${key} ${value} CACHE INTERNAL "")
    endforeach()

```

[↑ Back to docs](utils_cmake_docs.md)

### `endfunction`

```
  endif()
endfunction()

```

[↑ Back to docs](utils_cmake_docs.md)

### `endif`

```
    endforeach()
  endif()
endfunction()
```

[↑ Back to docs](utils_cmake_docs.md)

### `endmacro`

```
  list(GET REGEX_RESULT 1 ${value})
endmacro()

```

[↑ Back to docs](utils_cmake_docs.md)

### `except`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](utils_cmake_docs.md)

### `expand_path`

```
# usage:
# expand_path("~/code" x)
function(expand_path in outvar)
```

[↑ Back to docs](utils_cmake_docs.md)

### `expands`

```

# expands ~ to user home directory
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `express`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](utils_cmake_docs.md)


## F

### `FORCE`

```

  set(CMAKE_FIND_LIBRARY_PREFIXES "${_prefixes}" CACHE INTERNAL "" FORCE)
  set(CMAKE_FIND_LIBRARY_SUFFIXES "${_suffixes}" CACHE INTERNAL "" FORCE)
```

[↑ Back to docs](utils_cmake_docs.md)

### `FetchContent`

```

include(FetchContent)

```

[↑ Back to docs](utils_cmake_docs.md)

### `FetchContent_Declare`

```

function(FetchContent_DeclareWithMirror dep url hash)
  FetchContent_Declare(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `FetchContent_DeclareGitHubWithMirror`

```

function(FetchContent_DeclareGitHubWithMirror dep repo tag hash)
  FetchContent_DeclareWithMirror(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `FetchContent_DeclareWithMirror`

```

function(FetchContent_DeclareWithMirror dep url hash)
  FetchContent_Declare(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `FetchContent_MakeAvailableWithArgs`

```

function(FetchContent_MakeAvailableWithArgs dep)
  if(NOT ${dep}_POPULATED)
```

[↑ Back to docs](utils_cmake_docs.md)

### `FetchContent_Populate`

```
  if(NOT ${dep}_POPULATED)
    FetchContent_Populate(${dep})

```

[↑ Back to docs](utils_cmake_docs.md)

### `Foundation`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `file`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `first`

```
function(expand_path in outvar)
  string(SUBSTRING ${in} 0 1 first)
  if (NOT ${first} STREQUAL "~")
```

[↑ Back to docs](utils_cmake_docs.md)

### `for`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)

### `foreach`

```

    foreach(arg IN LISTS ARGN)
      parse_var(${arg} key value)
```

[↑ Back to docs](utils_cmake_docs.md)

### `function`

```

function(FetchContent_MakeAvailableWithArgs dep)
  if(NOT ${dep}_POPULATED)
```

[↑ Back to docs](utils_cmake_docs.md)


## G

### `GET`

```
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
  list(GET REGEX_RESULT 0 ${key})
  list(GET REGEX_RESULT 1 ${value})
```

[↑ Back to docs](utils_cmake_docs.md)

### `GNU`

```
macro(ADD_OPTION_GPROF DEFAULT)
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})
```

[↑ Back to docs](utils_cmake_docs.md)

### `generation`

```
  else ()
    message(STATUS "gprof generation NOT AVAILABLE - Not a GNU compiler")
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `github`

```
  FetchContent_DeclareWithMirror(${dep}
    https://github.com/${repo}/archive/${tag}.zip
    ${hash}
```

[↑ Back to docs](utils_cmake_docs.md)

### `governing`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](utils_cmake_docs.md)

### `gprof`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)


## H

### `HOME`

```
  else ()
    set(home $ENV{HOME})
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `hash`

```

function(FetchContent_DeclareWithMirror dep url hash)
  FetchContent_Declare(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `home`

```

# expands ~ to user home directory
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `http`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `https`

```
  FetchContent_DeclareWithMirror(${dep}
    https://github.com/${repo}/archive/${tag}.zip
    ${hash}
```

[↑ Back to docs](utils_cmake_docs.md)


## I

### `INTERNAL`

```
      set(${key}_OLD ${${key}})
      set(${key} ${value} CACHE INTERNAL "")
    endforeach()
```

[↑ Back to docs](utils_cmake_docs.md)

### `implied`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](utils_cmake_docs.md)

### `include`

```

include_guard()

```

[↑ Back to docs](utils_cmake_docs.md)

### `include_guard`

```

include_guard()

```

[↑ Back to docs](utils_cmake_docs.md)

### `information`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)


## K

### `KIND`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](utils_cmake_docs.md)

### `key`

```

macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
```

[↑ Back to docs](utils_cmake_docs.md)


## L

### `LICENSE`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `LISTS`

```

    foreach(arg IN LISTS ARGN)
      parse_var(${arg} key value)
```

[↑ Back to docs](utils_cmake_docs.md)

### `License`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `Licensed`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `language`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](utils_cmake_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](utils_cmake_docs.md)

### `license`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `licenses`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](utils_cmake_docs.md)

### `limitations`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](utils_cmake_docs.md)

### `list`

```
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
  list(GET REGEX_RESULT 0 ${key})
  list(GET REGEX_RESULT 1 ${value})
```

[↑ Back to docs](utils_cmake_docs.md)


## M

### `macro`

```

macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
```

[↑ Back to docs](utils_cmake_docs.md)

### `may`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](utils_cmake_docs.md)

### `message`

```
    if (USE_GPROF)
      message(STATUS "Using gprof output for ${CMAKE_PROJECT_NAME}")
      set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -pg")
```

[↑ Back to docs](utils_cmake_docs.md)

### `more`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)


## N

### `NOT`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `NOTICE`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `Not`

```
  else ()
    message(STATUS "gprof generation NOT AVAILABLE - Not a GNU compiler")
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `not`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](utils_cmake_docs.md)


## O

### `obtain`

```
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `one`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `option`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)

### `org`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `out`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)

### `output`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)

### `outvar`

```
# expand_path("~/code" x)
function(expand_path in outvar)
  string(SUBSTRING ${in} 0 1 first)
```

[↑ Back to docs](utils_cmake_docs.md)

### `ownership`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](utils_cmake_docs.md)


## P

### `PARENT_SCOPE`

```
  if (NOT ${first} STREQUAL "~")
    set(${outvar} ${in} PARENT_SCOPE)
    return()
```

[↑ Back to docs](utils_cmake_docs.md)

### `parse_var`

```

macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
```

[↑ Back to docs](utils_cmake_docs.md)

### `permissions`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](utils_cmake_docs.md)


## R

### `REGEX`

```
macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
  list(GET REGEX_RESULT 0 ${key})
```

[↑ Back to docs](utils_cmake_docs.md)

### `REGEX_RESULT`

```
macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
  list(GET REGEX_RESULT 0 ${key})
```

[↑ Back to docs](utils_cmake_docs.md)

### `REPLACE`

```
macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
  list(GET REGEX_RESULT 0 ${key})
```

[↑ Back to docs](utils_cmake_docs.md)

### `RESTORE_FIND_LIBRARY_OPTIONS`

```

macro(RESTORE_FIND_LIBRARY_OPTIONS)
  set(CMAKE_FIND_LIBRARY_PREFIXES "${_CMAKE_FIND_LIBRARY_PREFIXES}" CACHE INTERNAL "" FORCE)
```

[↑ Back to docs](utils_cmake_docs.md)

### `regarding`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](utils_cmake_docs.md)

### `repo`

```

function(FetchContent_DeclareGitHubWithMirror dep repo tag hash)
  FetchContent_DeclareWithMirror(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](utils_cmake_docs.md)

### `return`

```
    set(${outvar} ${in} PARENT_SCOPE)
    return()
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)


## S

### `SET_FIND_LIBRARY_OPTIONS`

```

macro(SET_FIND_LIBRARY_OPTIONS _prefixes _suffixes)
  set(_CMAKE_FIND_LIBRARY_PREFIXES "${CMAKE_FIND_LIBRARY_PREFIXES}")
```

[↑ Back to docs](utils_cmake_docs.md)

### `STATUS`

```
    if (USE_GPROF)
      message(STATUS "Using gprof output for ${CMAKE_PROJECT_NAME}")
      set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -pg")
```

[↑ Back to docs](utils_cmake_docs.md)

### `STREQUAL`

```
  string(SUBSTRING ${in} 0 1 first)
  if (NOT ${first} STREQUAL "~")
    set(${outvar} ${in} PARENT_SCOPE)
```

[↑ Back to docs](utils_cmake_docs.md)

### `SUBSTRING`

```
function(expand_path in outvar)
  string(SUBSTRING ${in} 0 1 first)
  if (NOT ${first} STREQUAL "~")
```

[↑ Back to docs](utils_cmake_docs.md)

### `See`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](utils_cmake_docs.md)

### `Software`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `set`

```
      parse_var(${arg} key value)
      set(${key}_OLD ${${key}})
      set(${key} ${value} CACHE INTERNAL "")
```

[↑ Back to docs](utils_cmake_docs.md)

### `software`

```
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WA...
```

[↑ Back to docs](utils_cmake_docs.md)

### `specific`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](utils_cmake_docs.md)

### `string`

```
macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
  list(GET REGEX_RESULT 0 ${key})
```

[↑ Back to docs](utils_cmake_docs.md)


## T

### `TO_CMAKE_PATH`

```
  if (CMAKE_VERSION VERSION_LESS 3.20)
    file(TO_CMAKE_PATH ${home}${tail} out)
  else ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `TO_CMAKE_PATH_LIST`

```
  else ()
    cmake_path(CONVERT ${home}${tail} TO_CMAKE_PATH_LIST out)
  endif ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `The`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](utils_cmake_docs.md)

### `tag`

```

function(FetchContent_DeclareGitHubWithMirror dep repo tag hash)
  FetchContent_DeclareWithMirror(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `tail`

```

  string(SUBSTRING ${in} 1 -1 tail)
  if (CMAKE_VERSION VERSION_LESS 3.20)
```

[↑ Back to docs](utils_cmake_docs.md)

### `the`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `this`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)


## U

### `URL`

```
  FetchContent_Declare(${dep}
    URL ${DEPS_FETCH_PROXY}${url}
    URL_HASH ${hash}
```

[↑ Back to docs](utils_cmake_docs.md)

### `URL_HASH`

```
    URL ${DEPS_FETCH_PROXY}${url}
    URL_HASH ${hash}
  )
```

[↑ Back to docs](utils_cmake_docs.md)

### `USERPROFILE`

```
  if (WIN32 AND NOT CYGWIN)
    set(home $ENV{USERPROFILE})
  else ()
```

[↑ Back to docs](utils_cmake_docs.md)

### `USE_GPROF`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](utils_cmake_docs.md)

### `Using`

```
    if (USE_GPROF)
      message(STATUS "Using gprof output for ${CMAKE_PROJECT_NAME}")
      set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -pg")
```

[↑ Back to docs](utils_cmake_docs.md)

### `under`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](utils_cmake_docs.md)

### `url`

```

function(FetchContent_DeclareWithMirror dep url hash)
  FetchContent_Declare(${dep}
```

[↑ Back to docs](utils_cmake_docs.md)

### `usage`

```
#
# usage:
# expand_path("~/code" x)
```

[↑ Back to docs](utils_cmake_docs.md)

### `use`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](utils_cmake_docs.md)

### `user`

```

# expands ~ to user home directory
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `using`

```
  if (CMAKE_COMPILER_IS_GNUCXX)
    option(USE_GPROF "Compile using -pg for gprof output" ${DEFAULT})

```

[↑ Back to docs](utils_cmake_docs.md)


## V

### `VERSION_LESS`

```
  string(SUBSTRING ${in} 1 -1 tail)
  if (CMAKE_VERSION VERSION_LESS 3.20)
    file(TO_CMAKE_PATH ${home}${tail} out)
```

[↑ Back to docs](utils_cmake_docs.md)

### `Version`

```
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this fi...
```

[↑ Back to docs](utils_cmake_docs.md)

### `value`

```

macro(parse_var arg key value)
  string(REGEX REPLACE "^(.+)=(.+)$" "\\1;\\2" REGEX_RESULT ${arg})
```

[↑ Back to docs](utils_cmake_docs.md)


## W

### `WARRANTIES`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](utils_cmake_docs.md)

### `WIN32`

```

  if (WIN32 AND NOT CYGWIN)
    set(home $ENV{USERPROFILE})
```

[↑ Back to docs](utils_cmake_docs.md)

### `WITHOUT`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](utils_cmake_docs.md)

### `with`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)

### `work`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](utils_cmake_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](utils_cmake_docs.md)

### `www`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_cmake_docs.md)


## Y

### `You`

```
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_cmake_docs.md)

### `you`

```
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this fi...
```

[↑ Back to docs](utils_cmake_docs.md)


## Z

### `zip`

```
  FetchContent_DeclareWithMirror(${dep}
    https://github.com/${repo}/archive/${tag}.zip
    ${hash}
```

[↑ Back to docs](utils_cmake_docs.md)


## _

### `_prefixes`

```

macro(SET_FIND_LIBRARY_OPTIONS _prefixes _suffixes)
  set(_CMAKE_FIND_LIBRARY_PREFIXES "${CMAKE_FIND_LIBRARY_PREFIXES}")
```

[↑ Back to docs](utils_cmake_docs.md)

### `_suffixes`

```

macro(SET_FIND_LIBRARY_OPTIONS _prefixes _suffixes)
  set(_CMAKE_FIND_LIBRARY_PREFIXES "${CMAKE_FIND_LIBRARY_PREFIXES}")
```

[↑ Back to docs](utils_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
