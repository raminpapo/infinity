# Keywords Index: CMakeLists.txt

**Source:** `third_party/fastpfor/CMakeLists.txt`
**Total Keywords:** 123

---


## A

### `AMD64`

```
#
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND`

```

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Apache`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AppendCompilerFlags`

```
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_definitions`

```

add_definitions(-march=native)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```
include_directories(headers)
add_library(fastpfor STATIC
    src/bitpacking.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `align`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `and`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `apache`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `Boost`

```
#
# Taken&Modified from Boost.cmake
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bitpacking`

```
add_library(fastpfor STATIC
    src/bitpacking.cpp
    src/bitpackingaligned.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bitpackingaligned`

```
    src/bitpacking.cpp
    src/bitpackingaligned.cpp
    src/bitpackingunaligned.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bitpackingunaligned`

```
    src/bitpackingaligned.cpp
    src/bitpackingunaligned.cpp
    src/horizontalbitpacking.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `build`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bump`

```
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump this when we release a new version.
set(PROJECT_VERSION "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CACHE`

```
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_BUILD_TYPE`

```

if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_FLAGS_DEBUG`

```
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -march=native")
    set (CMAKE_CXX_FLAGS_DEBUG   "-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_FLAGS_RELEASE`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_STANDARD`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS_DEBUG`

```
    set (CMAKE_C_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c99 -msse4.1 -march=native")
    set (CMAKE_C_FLAGS_DEBUG   "-Wall -Wcast-align -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS_RELEASE`

```
    set (CMAKE_CXX_FLAGS_DEBUG   "-Wall -Wcast-align -ggdb  -std=c++11 -DHAVE_CXX0X -msse4.1 -march=native")
    set (CMAKE_C_FLAGS_RELEASE "-Wall -Wc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MODULE_PATH`

```

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_PROCESSOR`

```
#
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Choose`

```
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Copyright`

```
#
# Copyright (c) 2012 Louis Dionne
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `c99`

```
    set (CMAKE_CXX_FLAGS_DEBUG   "-Wall -Wcast-align -ggdb  -std=c++11 -DHAVE_CXX0X -msse4.1 -march=native")
    set (CMAKE_C_FLAGS_RELEASE "-Wall -Wc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_modules`

```

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `code`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `com`

```
project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compress...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compiler`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compression`

```
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump thi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `constexpr`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
add_library(fastpfor STATIC
    src/bitpacking.cpp
    src/bitpackingaligned.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DHAVE_CXX0X`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNDEBUG`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DetectCPUFeatures`

```

include(DetectCPUFeatures)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Dionne`

```
#
# Copyright (c) 2012 Louis Dionne
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `default`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dumpversion`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `else`

```
    set (CMAKE_C_FLAGS_DEBUG   "-Wall -Wcast-align -ggdb  -std=c99 -msse4.1 -march=native")
else()
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-alig...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
endif()
MESSAGE( STATUS "CMAKE_BUILD_TYPE: " ${CMAKE_BUILD_TYPE} )
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FORCE`

```
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Fast`

```

project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FastPFOR`

```

project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fastpfor`

```
include_directories(headers)
add_library(fastpfor STATIC
    src/bitpacking.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `from`

```
#
# Taken&Modified from Boost.cmake
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `ggdb`

```
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -march=native")
    set (CMAKE_CXX_FLAGS_DEBUG   "-...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `github`

```
project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compress...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `goodies`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `headers`

```
# library target
include_directories(headers)
add_library(fastpfor STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `horizontalbitpacking`

```
    src/bitpackingunaligned.cpp
    src/horizontalbitpacking.cpp
    src/simdunalignedbitpacking.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `http`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `https`

```
project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compress...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `include`

```
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include_directories`

```
# library target
include_directories(headers)
add_library(fastpfor STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `integer`

```
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump thi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `License`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Louis`

```
#
# Copyright (c) 2012 Louis Dionne
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lemire`

```
project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compress...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `library`

```
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump thi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `licenses`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake_modules")
include(AppendCompilerFlags)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MATCHES`

```
#
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MESSAGE`

```
endif()
MESSAGE( STATUS "CMAKE_BUILD_TYPE: " ${CMAKE_BUILD_TYPE} )

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Modified`

```
#
# Taken&Modified from Boost.cmake
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `major`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `march`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `message`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `minor`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `msse4`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NOT`

```

if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Need`

```
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump this when we release a new version.
set(PROJECT_VERSION "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `native`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `new`

```
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump this when we release a new version.
set(PROJECT_VERSION "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `org`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `other`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `POSITION_INDEPENDENT_CODE`

```
    src/streamvbyte.c)
set_target_properties(fastpfor PROPERTIES POSITION_INDEPENDENT_CODE TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_DESCRIPTION`

```
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump thi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_URL`

```
project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compress...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_VERSION`

```
# Need to bump this when we release a new version.
set(PROJECT_VERSION "0.1.9")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```
    src/streamvbyte.c)
set_target_properties(fastpfor PROPERTIES POSITION_INDEPENDENT_CODE TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parses`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `project`

```

project(FastPFOR CXX C)
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `Release`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Runs`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `regex`

```
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `release`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `released`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `STATIC`

```
include_directories(headers)
add_library(fastpfor STATIC
    src/bitpacking.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATUS`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STRING`

```
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `selected`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_target_properties`

```
    src/streamvbyte.c)
set_target_properties(fastpfor PROPERTIES POSITION_INDEPENDENT_CODE TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `simdbitpacking`

```
    src/simdunalignedbitpacking.cpp
    src/simdbitpacking.cpp
    src/varintdecode.c
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `simdunalignedbitpacking`

```
    src/horizontalbitpacking.cpp
    src/simdunalignedbitpacking.cpp
    src/simdbitpacking.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `specifier`

```
#
set (CMAKE_CXX_STANDARD 11) # for constexpr specifier and other goodies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```
add_library(fastpfor STATIC
    src/bitpacking.cpp
    src/bitpackingaligned.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `std`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `streamvbyte`

```
    src/varintdecode.c
    src/streamvbyte.c)
set_target_properties(fastpfor PROPERTIES POSITION_INDEPENDENT_CODE TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TRUE`

```
    src/streamvbyte.c)
set_target_properties(fastpfor PROPERTIES POSITION_INDEPENDENT_CODE TRUE)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Taken`

```
#
# Taken&Modified from Boost.cmake
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `The`

```
set(PROJECT_URL "https://github.com/lemire/FastPFOR")
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump thi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `This`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target`

```

# library target
include_directories(headers)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `the`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `this`

```
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump this when we release a new version.
set(PROJECT_VERSION "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `type`

```
if (NOT CMAKE_BUILD_TYPE)
		message(STATUS "No build type selected, default to Release")
		set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `under`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `Version`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `varintdecode`

```
    src/simdbitpacking.cpp
    src/varintdecode.c
    src/streamvbyte.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `version`

```
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump this when we release a new version.
set(PROJECT_VERSION "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `Wall`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wcast`

```
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1 -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `when`

```
set(PROJECT_DESCRIPTION "The FastPFOR C++ library: Fast integer compression")
# Need to bump this when we release a new version.
set(PROJECT_VERSION "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `with`

```
#
# Runs compiler with "-dumpversion" and parses major/minor
# version with a regex.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `www`

```
# This code is released under the
# Apache License Version 2.0 http://www.apache.org/licenses/.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## X

### `x86_64`

```
#
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set (CMAKE_CXX_FLAGS_RELEASE "-Wall -Wcast-align -O3 -DNDEBUG -std=c++11 -DHAVE_CXX0X -msse4.1...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
