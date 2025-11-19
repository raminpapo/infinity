# Keywords Index: rocksdb.cmake

**Source:** `cmake/rocksdb.cmake`
**Total Keywords:** 112

---


## A

### `ANY`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `ASF`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `Apache`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `add_library`

```

add_library(rocksdb_with_headers INTERFACE)
target_include_directories(rocksdb_with_headers INTERFACE ${rocksdb_SOURCE_DIR}/include)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `additional`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `agreements`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `and`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `apache`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## B

### `BASIS`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `b362246096dbd15839749da37d3ccda9`

```
  facebook/rocksdb v8.1.1
  MD5=b362246096dbd15839749da37d3ccda9
)
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## C

### `CMAKE_CXX_STANDARD`

```
)
set(CMAKE_CXX_STANDARD 17)

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `CMAKE_MODULE_PATH`

```
FetchContent_MakeAvailableWithArgs(rocksdb
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJE...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `COMPILE_WITH_JEMALLOC`

```

set(COMPILE_WITH_JEMALLOC ON)

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `CONDITIONS`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `cmake`

```

include(cmake/utils.cmake)

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `compliance`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `contributor`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `copy`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `copyright`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## D

### `DISABLE_JEMALLOC`

```

if (DISABLE_JEMALLOC)
  set(COMPILE_WITH_JEMALLOC OFF)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `distributed`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## E

### `either`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `endif`

```
  set(COMPILE_WITH_JEMALLOC OFF)
endif()

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `except`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `express`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## F

### `FAIL_ON_WARNINGS`

```
  Snappy_DIR=${PROJECT_SOURCE_DIR}/cmake/modules # to locate SnappyConfig.cmake
  FAIL_ON_WARNINGS=OFF
  WITH_TESTS=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `FetchContent_DeclareGitHubWithMirror`

```

FetchContent_DeclareGitHubWithMirror(rocksdb
  facebook/rocksdb v8.1.1
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `FetchContent_GetProperties`

```

FetchContent_GetProperties(jemalloc)
FetchContent_GetProperties(snappy)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `FetchContent_MakeAvailableWithArgs`

```

FetchContent_MakeAvailableWithArgs(rocksdb
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `FindJeMalloc`

```
FetchContent_MakeAvailableWithArgs(rocksdb
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJE...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `Foundation`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `facebook`

```
FetchContent_DeclareGitHubWithMirror(rocksdb
  facebook/rocksdb v8.1.1
  MD5=b362246096dbd15839749da37d3ccda9
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `file`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `for`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## G

### `governing`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## H

### `http`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## I

### `INTERFACE`

```

add_library(rocksdb_with_headers INTERFACE)
target_include_directories(rocksdb_with_headers INTERFACE ${rocksdb_SOURCE_DIR}/include)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `implied`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `include`

```

include_guard()

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `include_guard`

```

include_guard()

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `information`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## J

### `jemalloc`

```

FetchContent_GetProperties(jemalloc)
FetchContent_GetProperties(snappy)
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## K

### `KIND`

```
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing per...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## L

### `LICENSE`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `License`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `Licensed`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `language`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `license`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `licenses`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `limitations`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `locate`

```
FetchContent_MakeAvailableWithArgs(rocksdb
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJE...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## M

### `MD5`

```
  facebook/rocksdb v8.1.1
  MD5=b362246096dbd15839749da37d3ccda9
)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `may`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `modules`

```
FetchContent_MakeAvailableWithArgs(rocksdb
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJE...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `more`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## N

### `NOTICE`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `not`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## O

### `OFF`

```
if (DISABLE_JEMALLOC)
  set(COMPILE_WITH_JEMALLOC OFF)
endif()
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `obtain`

```
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `one`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `org`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `ownership`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## P

### `PORTABLE`

```
  WITH_JEMALLOC=${COMPILE_WITH_JEMALLOC}
  PORTABLE=${PORTABLE}
)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `PROJECT_SOURCE_DIR`

```
FetchContent_MakeAvailableWithArgs(rocksdb
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJE...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `permissions`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## R

### `ROCKSDB_BUILD_SHARED`

```
  USE_RTTI=ON
  ROCKSDB_BUILD_SHARED=OFF
  WITH_JEMALLOC=${COMPILE_WITH_JEMALLOC}
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `regarding`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `rocksdb`

```

FetchContent_DeclareGitHubWithMirror(rocksdb
  facebook/rocksdb v8.1.1
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `rocksdb_with_headers`

```

add_library(rocksdb_with_headers INTERFACE)
target_include_directories(rocksdb_with_headers INTERFACE ${rocksdb_SOURCE_DIR}/include)
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## S

### `See`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this wo...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `SnappyConfig`

```
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJECT_SOURCE_DIR}/cmake/modules # to locate Sn...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `Snappy_DIR`

```
  CMAKE_MODULE_PATH=${PROJECT_SOURCE_DIR}/cmake/modules # to locate FindJeMalloc.cmake
  Snappy_DIR=${PROJECT_SOURCE_DIR}/cmake/modules # to locate Sn...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `Software`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `set`

```

set(COMPILE_WITH_JEMALLOC ON)

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `snappy`

```
FetchContent_GetProperties(jemalloc)
FetchContent_GetProperties(snappy)
FetchContent_GetProperties(tbb)
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `software`

```
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WA...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `specific`

```
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## T

### `The`

```
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `target_include_directories`

```
add_library(rocksdb_with_headers INTERFACE)
target_include_directories(rocksdb_with_headers INTERFACE ${rocksdb_SOURCE_DIR}/include)
target_link_libra...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `target_link_libraries`

```
target_include_directories(rocksdb_with_headers INTERFACE ${rocksdb_SOURCE_DIR}/include)
target_link_libraries(rocksdb_with_headers INTERFACE rocksdb)...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `tbb`

```
FetchContent_GetProperties(snappy)
FetchContent_GetProperties(tbb)

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `the`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `this`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## U

### `USE_RTTI`

```
  WITH_TBB=OFF
  USE_RTTI=ON
  ROCKSDB_BUILD_SHARED=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `under`

```
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `use`

```
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `utils`

```

include(cmake/utils.cmake)

```

[↑ Back to docs](rocksdb_cmake_docs.md)


## V

### `Version`

```
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this fi...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## W

### `WARRANTIES`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITHOUT`

```
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or impli...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_BENCHMARK_TOOLS`

```
  WITH_TESTS=OFF
  WITH_BENCHMARK_TOOLS=OFF
  WITH_CORE_TOOLS=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_CORE_TOOLS`

```
  WITH_BENCHMARK_TOOLS=OFF
  WITH_CORE_TOOLS=OFF
  WITH_TOOLS=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_GFLAGS`

```
  WITH_TOOLS=OFF
  WITH_GFLAGS=OFF
  WITH_TBB=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_JEMALLOC`

```

set(COMPILE_WITH_JEMALLOC ON)

```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_LZ4`

```
  WITH_SNAPPY=ON
  WITH_LZ4=ON
  WITH_ZLIB=ON
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_SNAPPY`

```
  WITH_TOOLS=OFF
  WITH_SNAPPY=ON
  WITH_LZ4=ON
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_TBB`

```
  WITH_GFLAGS=OFF
  WITH_TBB=OFF
  USE_RTTI=ON
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_TESTS`

```
  FAIL_ON_WARNINGS=OFF
  WITH_TESTS=OFF
  WITH_BENCHMARK_TOOLS=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_TOOLS`

```
  WITH_CORE_TOOLS=OFF
  WITH_TOOLS=OFF
  WITH_SNAPPY=ON
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_ZLIB`

```
  WITH_LZ4=ON
  WITH_ZLIB=ON
  WITH_ZSTD=ON
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `WITH_ZSTD`

```
  WITH_ZLIB=ON
  WITH_ZSTD=ON
  WITH_TOOLS=OFF
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `with`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `work`

```
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership...
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `www`

```
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)


## Y

### `You`

```
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
```

[↑ Back to docs](rocksdb_cmake_docs.md)

### `you`

```
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this fi...
```

[↑ Back to docs](rocksdb_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
