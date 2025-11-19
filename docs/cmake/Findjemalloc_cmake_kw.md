# Keywords Index: Findjemalloc.cmake

**Source:** `cmake/Findjemalloc.cmake`
**Total Keywords:** 61

---


## A

### `all`

```
# - Try to find jemalloc
# Once done this will define
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `and`

```

include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `are`

```
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE and the requested version matches.
find_...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `arguments`

```
include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE a...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## D

### `define`

```
# - Try to find jemalloc
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `directories`

```
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries ne...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `done`

```
# - Try to find jemalloc
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## E

### `endif`

```
  unset(_version_regex)
endif()

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## F

### `FindPackageHandleStandardArgs`

```

include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `file`

```
  set(_version_regex "^#define[ \t]+JEMALLOC_VERSION[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/jemalloc.h"
    JEMALLOC_V...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `find`

```
# - Try to find jemalloc
# Once done this will define
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `find_library`

```
)
find_library(JEMALLOC_LIBRARY
  NAMES jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `find_package`

```

find_package(PkgConfig QUIET)
pkg_check_modules(PC_JEMALLOC QUIET jemalloc)
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `find_package_handle_standard_args`

```
# if all listed variables are TRUE and the requested version matches.
find_package_handle_standard_args(jemalloc REQUIRED_VARS
                       ...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `find_path`

```

find_path(JEMALLOC_INCLUDE_DIR
  NAMES jemalloc/jemalloc.h
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## H

### `HINTS`

```
  NAMES jemalloc/jemalloc.h
  HINTS ${PC_JEMALLOC_INCLUDE_DIRS}
)
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `handle`

```
include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE a...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `has`

```
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## I

### `include`

```
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries ne...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## J

### `JEMALLOC_FOUND`

```
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `JEMALLOC_INCLUDE_DIR`

```
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries ne...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `JEMALLOC_INCLUDE_DIRS`

```
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries ne...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `JEMALLOC_LIBRARIES`

```
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries needed to use jemalloc

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `JEMALLOC_LIBRARY`

```
)
find_library(JEMALLOC_LIBRARY
  NAMES jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `JEMALLOC_VERSION`

```
if(JEMALLOC_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+JEMALLOC_VERSION[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/j...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `jemalloc`

```
# - Try to find jemalloc
# Once done this will define
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## L

### `libraries`

```
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries needed to use jemalloc

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `listed`

```
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE and the requested version matches.
find_...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## M

### `mark_as_advanced`

```

mark_as_advanced(JEMALLOC_INCLUDE_DIR JEMALLOC_LIBRARY)

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `matches`

```
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE and the requested version matches.
find_...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## N

### `NAMES`

```
find_path(JEMALLOC_INCLUDE_DIR
  NAMES jemalloc/jemalloc.h
  HINTS ${PC_JEMALLOC_INCLUDE_DIRS}
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `needed`

```
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries needed to use jemalloc

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## O

### `Once`

```
# - Try to find jemalloc
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## P

### `PC_JEMALLOC`

```
find_package(PkgConfig QUIET)
pkg_check_modules(PC_JEMALLOC QUIET jemalloc)

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `PC_JEMALLOC_INCLUDE_DIRS`

```
  NAMES jemalloc/jemalloc.h
  HINTS ${PC_JEMALLOC_INCLUDE_DIRS}
)
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `PC_JEMALLOC_LIBRARY_DIRS`

```
  NAMES jemalloc
  HINTS ${PC_JEMALLOC_LIBRARY_DIRS}
)
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `PkgConfig`

```

find_package(PkgConfig QUIET)
pkg_check_modules(PC_JEMALLOC QUIET jemalloc)
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `pkg_check_modules`

```
find_package(PkgConfig QUIET)
pkg_check_modules(PC_JEMALLOC QUIET jemalloc)

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## Q

### `QUIET`

```

find_package(PkgConfig QUIET)
pkg_check_modules(PC_JEMALLOC QUIET jemalloc)
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `QUIETLY`

```
include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE a...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## R

### `REGEX`

```
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/jemalloc.h"
    JEMALLOC_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `REPLACE`

```
    JEMALLOC_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}" "\\1"
    JEMALLOC_VERSION "${JEMALLOC_VERSION}")
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `REQUIRED`

```
include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE a...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `REQUIRED_VARS`

```
# if all listed variables are TRUE and the requested version matches.
find_package_handle_standard_args(jemalloc REQUIRED_VARS
                       ...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `requested`

```
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE and the requested version matches.
find_...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## S

### `STRINGS`

```
  set(_version_regex "^#define[ \t]+JEMALLOC_VERSION[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/jemalloc.h"
    JEMALLOC_V...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `System`

```
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `set`

```
if(JEMALLOC_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+JEMALLOC_VERSION[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/j...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `string`

```
    JEMALLOC_VERSION REGEX "${_version_regex}")
  string(REGEX REPLACE "${_version_regex}" "\\1"
    JEMALLOC_VERSION "${JEMALLOC_VERSION}")
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## T

### `TRUE`

```
include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE a...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `The`

```
#  JEMALLOC_FOUND        - System has jemalloc
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries ne...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `Try`

```
# - Try to find jemalloc
# Once done this will define
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `the`

```
include(FindPackageHandleStandardArgs)
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE a...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `this`

```
# - Try to find jemalloc
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## U

### `unset`

```
    JEMALLOC_VERSION "${JEMALLOC_VERSION}")
  unset(_version_regex)
endif()
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `use`

```
#  JEMALLOC_INCLUDE_DIRS - The jemalloc include directories
#  JEMALLOC_LIBRARIES    - The libraries needed to use jemalloc

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## V

### `VERSION_VAR`

```
                                  JEMALLOC_LIBRARY JEMALLOC_INCLUDE_DIR
                                  VERSION_VAR JEMALLOC_VERSION)

```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `variables`

```
# handle the QUIETLY and REQUIRED arguments and set JEMALLOC_FOUND to TRUE
# if all listed variables are TRUE and the requested version matches.
find_...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)

### `version`

```
if(JEMALLOC_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+JEMALLOC_VERSION[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/j...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## W

### `will`

```
# - Try to find jemalloc
# Once done this will define
#  JEMALLOC_FOUND        - System has jemalloc
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


## _

### `_version_regex`

```
if(JEMALLOC_INCLUDE_DIR)
  set(_version_regex "^#define[ \t]+JEMALLOC_VERSION[ \t]+\"([^\"]+)\".*")
  file(STRINGS "${JEMALLOC_INCLUDE_DIR}/jemalloc/j...
```

[↑ Back to docs](Findjemalloc_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
