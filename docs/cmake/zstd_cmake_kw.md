# Keywords Index: zstd.cmake

**Source:** `cmake/zstd.cmake`
**Total Keywords:** 101

---


## A

### `ANY`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `APPLE_FLAG`

```
  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
  endif()
```

[↑ Back to docs](zstd_cmake_docs.md)

### `ASF`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `Apache`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `AppleClang`

```

  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
```

[↑ Back to docs](zstd_cmake_docs.md)

### `add_custom_target`

```

  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
```

[↑ Back to docs](zstd_cmake_docs.md)

### `add_dependencies`

```
target_link_libraries(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOURCE_DIR}/lib/libzstd.a>)
add_dependencies(zstd make_zstd)

```

[↑ Back to docs](zstd_cmake_docs.md)

### `add_library`

```

add_library(zstd INTERFACE)
target_include_directories(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOURCE_DIR}/lib>)
```

[↑ Back to docs](zstd_cmake_docs.md)

### `additional`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](zstd_cmake_docs.md)

### `agreements`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `and`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](zstd_cmake_docs.md)

### `apache`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](zstd_cmake_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](zstd_cmake_docs.md)


## B

### `BASIS`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `BUILD_INTERFACE`

```
add_library(zstd INTERFACE)
target_include_directories(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOURCE_DIR}/lib>)
target_link_libraries(zstd INTERFACE ...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `BYPRODUCTS`

```
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
    BYPRODUCTS ${zstd_SOURCE_DIR}/lib/libzstd.a
  )
```

[↑ Back to docs](zstd_cmake_docs.md)


## C

### `CFLAGS`

```
  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
  endif()
```

[↑ Back to docs](zstd_cmake_docs.md)

### `CMAKE_CXX_COMPILER_ID`

```

  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
```

[↑ Back to docs](zstd_cmake_docs.md)

### `CMAKE_C_COMPILER`

```

  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
```

[↑ Back to docs](zstd_cmake_docs.md)

### `CMAKE_OSX_SYSROOT`

```
  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
  endif()
```

[↑ Back to docs](zstd_cmake_docs.md)

### `COMMAND`

```

  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
```

[↑ Back to docs](zstd_cmake_docs.md)

### `CONDITIONS`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `cmake`

```

include(cmake/utils.cmake)

```

[↑ Back to docs](zstd_cmake_docs.md)

### `compliance`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `contributor`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `copy`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `copyright`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](zstd_cmake_docs.md)


## D

### `distributed`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)


## E

### `either`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `endif`

```
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
  endif()

```

[↑ Back to docs](zstd_cmake_docs.md)

### `except`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `express`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](zstd_cmake_docs.md)


## F

### `FetchContent_DeclareGitHubWithMirror`

```

FetchContent_DeclareGitHubWithMirror(zstd
  facebook/zstd v1.5.5
```

[↑ Back to docs](zstd_cmake_docs.md)

### `FetchContent_GetProperties`

```

FetchContent_GetProperties(zstd)
if(NOT zstd_POPULATED)
```

[↑ Back to docs](zstd_cmake_docs.md)

### `FetchContent_Populate`

```
if(NOT zstd_POPULATED)
  FetchContent_Populate(zstd)

```

[↑ Back to docs](zstd_cmake_docs.md)

### `Foundation`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `f336cde1961ee7e5d3a7f8c0c0f96987`

```
  facebook/zstd v1.5.5
  MD5=f336cde1961ee7e5d3a7f8c0c0f96987
)
```

[↑ Back to docs](zstd_cmake_docs.md)

### `facebook`

```
FetchContent_DeclareGitHubWithMirror(zstd
  facebook/zstd v1.5.5
  MD5=f336cde1961ee7e5d3a7f8c0c0f96987
```

[↑ Back to docs](zstd_cmake_docs.md)

### `file`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `for`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)


## G

### `governing`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](zstd_cmake_docs.md)


## H

### `http`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](zstd_cmake_docs.md)


## I

### `INTERFACE`

```

add_library(zstd INTERFACE)
target_include_directories(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOURCE_DIR}/lib>)
```

[↑ Back to docs](zstd_cmake_docs.md)

### `implied`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `include`

```

include_guard()

```

[↑ Back to docs](zstd_cmake_docs.md)

### `include_guard`

```

include_guard()

```

[↑ Back to docs](zstd_cmake_docs.md)

### `information`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `isysroot`

```
  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
  endif()
```

[↑ Back to docs](zstd_cmake_docs.md)


## K

### `KIND`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](zstd_cmake_docs.md)


## L

### `LICENSE`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](zstd_cmake_docs.md)

### `License`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `Licensed`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `language`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](zstd_cmake_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](zstd_cmake_docs.md)

### `lib`

```

  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
```

[↑ Back to docs](zstd_cmake_docs.md)

### `libzstd`

```

  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
```

[↑ Back to docs](zstd_cmake_docs.md)

### `license`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `licenses`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `limitations`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](zstd_cmake_docs.md)


## M

### `MD5`

```
  facebook/zstd v1.5.5
  MD5=f336cde1961ee7e5d3a7f8c0c0f96987
)
```

[↑ Back to docs](zstd_cmake_docs.md)

### `make`

```

include(cmake/utils.cmake)

```

[↑ Back to docs](zstd_cmake_docs.md)

### `make_zstd`

```

  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
```

[↑ Back to docs](zstd_cmake_docs.md)

### `may`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `more`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)


## N

### `NOT`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `NOTICE`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `not`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](zstd_cmake_docs.md)


## O

### `obtain`

```
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
```

[↑ Back to docs](zstd_cmake_docs.md)

### `one`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `org`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](zstd_cmake_docs.md)

### `ownership`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](zstd_cmake_docs.md)


## P

### `permissions`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](zstd_cmake_docs.md)


## R

### `regarding`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](zstd_cmake_docs.md)


## S

### `STREQUAL`

```

  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
```

[↑ Back to docs](zstd_cmake_docs.md)

### `See`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `Software`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `set`

```
  if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    set(APPLE_FLAG "CFLAGS=-isysroot ${CMAKE_OSX_SYSROOT}")
  endif()
```

[↑ Back to docs](zstd_cmake_docs.md)

### `software`

```
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WA...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `specific`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](zstd_cmake_docs.md)


## T

### `The`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `target_include_directories`

```
add_library(zstd INTERFACE)
target_include_directories(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOURCE_DIR}/lib>)
target_link_libraries(zstd INTERFACE ...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `target_link_libraries`

```
target_include_directories(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOURCE_DIR}/lib>)
target_link_libraries(zstd INTERFACE $<BUILD_INTERFACE:${zstd_SOU...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `the`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `this`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](zstd_cmake_docs.md)

### `under`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](zstd_cmake_docs.md)

### `use`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `utils`

```

include(cmake/utils.cmake)

```

[↑ Back to docs](zstd_cmake_docs.md)


## V

### `Version`

```
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this fi...
```

[↑ Back to docs](zstd_cmake_docs.md)


## W

### `WARRANTIES`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `WITHOUT`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `WORKING_DIRECTORY`

```
  add_custom_target(make_zstd COMMAND make CC=${CMAKE_C_COMPILER} ${APPLE_FLAG} libzstd.a
    WORKING_DIRECTORY ${zstd_SOURCE_DIR}/lib
    BYPRODUCTS ...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `with`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `work`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](zstd_cmake_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](zstd_cmake_docs.md)

### `www`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](zstd_cmake_docs.md)


## Y

### `You`

```
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
```

[↑ Back to docs](zstd_cmake_docs.md)

### `you`

```
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this fi...
```

[↑ Back to docs](zstd_cmake_docs.md)


## Z

### `zstd`

```

FetchContent_DeclareGitHubWithMirror(zstd
  facebook/zstd v1.5.5
```

[↑ Back to docs](zstd_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
