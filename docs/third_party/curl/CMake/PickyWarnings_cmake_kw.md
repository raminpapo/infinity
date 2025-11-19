# Keywords Index: PickyWarnings.cmake

**Source:** `third_party/curl/CMake/PickyWarnings.cmake`
**Total Keywords:** 300

---


## A

### `AND`

```

if(CURL_WERROR AND
   ((CMAKE_COMPILER_IS_GNUCC AND
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `APPEND`

```

    list(APPEND WPICKY_ENABLE
      -Wall -pedantic
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `APPLE`

```

if(APPLE AND
   (CMAKE_C_COMPILER_ID STREQUAL "Clang"      AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.6) OR
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Add`

```
    # ----------------------------------
    # Add new options here, if in doubt:
    # ----------------------------------
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Always`

```

    # Always enable with clang, version dependent with gcc
    set(WPICKY_COMMON_OLD
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `AppleClang`

```
   (CMAKE_C_COMPILER_ID STREQUAL "Clang"      AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.6) OR
   (CMAKE_C_COMPILER_ID STREQUAL "AppleClang" AND ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Assume`

```

    # Assume these options always exist with both clang and gcc.
    # Require clang 3.0 / gcc 2.95 or later.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `about`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `above`

```
        list(APPEND WPICKY_ENABLE
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0  appleclang 12.4  # we have silencing markup for c...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `after`

```
      -Wcast-align                         # clang  1.0  gcc  4.2
      -Wdeclaration-after-statement        # clang  1.0  gcc  3.4
      -Wdiv-by-zer...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `alias`

```

    # Prefer the -Wextra alias with clang.
    if(CMAKE_C_COMPILER_ID MATCHES "Clang")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `aliasing`

```
          -Wold-style-declaration          #             gcc  4.3
          -Wstrict-aliasing=3              #             gcc  4.0
          -Wtrampo...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `align`

```
      -Wattributes                         # clang  2.7  gcc  4.1
      -Wcast-align                         # clang  1.0  gcc  4.2
      -Wdeclaratio...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `always`

```

    # Assume these options always exist with both clang and gcc.
    # Require clang 3.0 / gcc 2.95 or later.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `appleclang`

```
   (CMAKE_C_COMPILER_ID STREQUAL "AppleClang" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 6.3))
  set(WPICKY "${WPICKY} -Werror=partial-availability...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `arith`

```
      -Wno-multichar                       # clang  1.0  gcc  2.95
      -Wpointer-arith                      # clang  1.0  gcc  1.4
      -Wshadow   ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `availability`

```
   (CMAKE_C_COMPILER_ID STREQUAL "AppleClang" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 6.3))
  set(WPICKY "${WPICKY} -Werror=partial-availability...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## B

### `based`

```
      )
      # Enable based on compiler version
      if((CMAKE_C_COMPILER_ID STREQUAL "Clang"      AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.6...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `basically`

```
      -Wstrict-prototypes                  # clang  1.0  gcc  3.3
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `because`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `body`

```
      -Wdiv-by-zero                        # clang  2.7  gcc  4.1
      -Wempty-body                         # clang  2.7  gcc  4.3
      -Wendif-labe...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `both`

```

    # Assume these options always exist with both clang and gcc.
    # Require clang 3.0 / gcc 2.95 or later.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `bounds`

```
        list(APPEND WPICKY_ENABLE
          -Warray-bounds=2 -ftree-vrp      # clang  3.0  gcc  5.0 (clang default: -Warray-bounds)
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `branches`

```
          -Walloc-zero                     #             gcc  7.0
          -Wduplicated-branches            #             gcc  7.0
          -Wformat...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `break`

```
          ${WPICKY_COMMON}
          -Wunreachable-code-break         # clang  3.5            appleclang  6.0
          -Wheader-guard                ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## C

### `CHECK_C_COMPILER_FLAG`

```
    foreach(_CCOPT IN LISTS WPICKY_DETECT)
      # surprisingly, CHECK_C_COMPILER_FLAG needs a new variable to store each new
      # test result in.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CMAKE_COMPILER_IS_GNUCC`

```
if(CURL_WERROR AND
   ((CMAKE_COMPILER_IS_GNUCC AND
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CMAKE_C_COMPILER_ID`

```
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -pedantic-errors in earlier CMake versions
   CMAKE_C_CO...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CMAKE_C_COMPILER_VERSION`

```
   ((CMAKE_COMPILER_IS_GNUCC AND
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CMAKE_C_FLAGS`

```
if(WPICKY)
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${WPICKY}")
  message(STATUS "Picky compiler options:${WPICKY}")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CMAKE_VERSION`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CMake`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CURL_WERROR`

```

if(CURL_WERROR AND
   ((CMAKE_COMPILER_IS_GNUCC AND
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `CheckCCompilerFlag`

```
###########################################################################
include(CheckCCompilerFlag)

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Clang`

```
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -pedantic-errors in earlier CMake versions
   CMAKE_C_CO...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `cannot`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `case`

```
      -Wstrict-prototypes                  # clang  1.0  gcc  3.3
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `cast`

```
    list(APPEND WPICKY_ENABLE
      -Wbad-function-cast                  # clang  2.7  gcc  2.95
      -Wconversion                         # clang  2...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `change`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `check_c_compiler_flag`

```
      string(REPLACE "-Wno-" "-W" _CCOPT_ON "${_CCOPT}")
      check_c_compiler_flag(${_CCOPT_ON} ${_optvarname})
      if(${_optvarname})
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `check_symbol_exists`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `checks`

```
          -Wnull-dereference               # clang  3.0  gcc  6.0 (clang default)
            -fdelete-null-pointer-checks
          -Wshift-negative-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `clang`

```
   (CMAKE_C_COMPILER_ID STREQUAL "AppleClang" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 6.3))
  set(WPICKY "${WPICKY} -Werror=partial-availability...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `code`

```
      -Wtype-limits                        # clang  2.7  gcc  4.3
      -Wunreachable-code                   # clang  2.7  gcc  4.1
    # -Wunused-mac...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `compare`

```
      -Wshadow                             # clang  1.0  gcc  2.95
      -Wsign-compare                       # clang  1.0  gcc  2.95
      -Wundef   ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `compiler`

```
      )
      # Enable based on compiler version
      if((CMAKE_C_COMPILER_ID STREQUAL "Clang"      AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.6...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `cond`

```
        list(APPEND WPICKY_ENABLE
          -Wduplicated-cond                #             gcc  6.0
          -Wnull-dereference               # clang...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `const`

```
      -Wpragmas                            # clang  3.5  gcc  4.1  appleclang  6.0
      -Wunused-const-variable              # clang  3.4  gcc  6.0  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `conversion`

```
      -Wbad-function-cast                  # clang  2.7  gcc  2.95
      -Wconversion                         # clang  2.7  gcc  2.95
      -Winline  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## D

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `DiagnosticsReference`

```

    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `declaration`

```
if(CMAKE_COMPILER_IS_GNUCC OR CMAKE_C_COMPILER_ID MATCHES "Clang")
  set(WPICKY "${WPICKY} -Werror-implicit-function-declaration")  # clang 1.0  gcc 2...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `declarations`

```
      -Winline                             # clang  1.0  gcc  1.0
      -Wmissing-declarations               # clang  1.0  gcc  2.7
      -Wmissing-pr...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `decls`

```
      -Wold-style-definition               # clang  2.7  gcc  3.4
      -Wredundant-decls                    # clang  2.7  gcc  4.1
      -Wsign-conve...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `default`

```
      -Wstrict-prototypes                  # clang  1.0  gcc  3.3
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `definition`

```
    # -Wpadded                             # clang  2.9  gcc  4.1               # Not used because we cannot change public structs
      -Wold-style-d...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `dependent`

```

    # Always enable with clang, version dependent with gcc
    set(WPICKY_COMMON_OLD
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `dereference`

```
          -Wduplicated-cond                #             gcc  6.0
          -Wnull-dereference               # clang  3.0  gcc  6.0 (clang default)
  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `diagnostic`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `disallows`

```
      -Wstrict-prototypes                  # clang  1.0  gcc  3.3
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `doubt`

```
    # ----------------------------------
    # Add new options here, if in doubt:
    # ----------------------------------
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## E

### `Enable`

```
      )
      # Enable based on compiler version
      if((CMAKE_C_COMPILER_ID STREQUAL "Clang"      AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.6...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `each`

```
      -Wtype-limits                        # clang  2.7  gcc  4.3
      -Wunreachable-code                   # clang  2.7  gcc  4.1
    # -Wunused-mac...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `earlier`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `else`

```
      set(WPICKY_ENABLE "-Wextra")
    else()
      set(WPICKY_ENABLE "-W")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `enable`

```

    # WPICKY_ENABLE = Options we want to enable as-is.
    # WPICKY_DETECT = Options we want to test first and enable if available.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `endforeach`

```
      set(WPICKY "${WPICKY} ${_CCOPT}")
    endforeach()

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `endif`

```
  set(WPICKY "${WPICKY} -pedantic-errors")
endif()

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `enum`

```
      -Wstrict-prototypes                  # clang  1.0  gcc  3.3
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `equal`

```
      -Wendif-labels                       # clang  1.0  gcc  3.3
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wfor...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `error`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `errors`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `exist`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `extension`

```
        -Wshorten-64-to-32                 # clang  1.0
        -Wlanguage-extension-token         # clang  3.0
        -Wformat=2                    ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `externs`

```
      -Wmissing-prototypes                 # clang  1.0  gcc  1.0
      -Wnested-externs                     # clang  1.0  gcc  2.7
      -Wno-long-lo...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## F

### `FIXME`

```
      -Wsign-conversion                    # clang  2.9  gcc  4.3
        -Wno-error=sign-conversion                                              # FI...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `fallthrough`

```
        list(APPEND WPICKY_ENABLE
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0  appleclang 12.4  # we have silencing markup for c...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `fdelete`

```
          -Wnull-dereference               # clang  3.0  gcc  6.0 (clang default)
            -fdelete-null-pointer-checks
          -Wshift-negative-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `field`

```
      -Wignored-qualifiers                 # clang  2.8  gcc  4.3
      -Wmissing-field-initializers         # clang  2.7  gcc  4.1
      -Wmissing-no...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `first`

```
    # WPICKY_ENABLE = Options we want to enable as-is.
    # WPICKY_DETECT = Options we want to test first and enable if available.

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `for`

```
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wign...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `foreach`

```

    foreach(_CCOPT IN LISTS WPICKY_ENABLE)
      set(WPICKY "${WPICKY} ${_CCOPT}")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `form`

```
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wign...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `format`

```
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wign...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `ftree`

```
        list(APPEND WPICKY_ENABLE
          -Warray-bounds=2 -ftree-vrp      # clang  3.0  gcc  5.0 (clang default: -Warray-bounds)
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `function`

```
if(CMAKE_COMPILER_IS_GNUCC OR CMAKE_C_COMPILER_ID MATCHES "Clang")
  set(WPICKY "${WPICKY} -Werror-implicit-function-declaration")  # clang 1.0  gcc 2...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## G

### `GCC`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `gcc`

```
if(CMAKE_COMPILER_IS_GNUCC OR CMAKE_C_COMPILER_ID MATCHES "Clang")
  set(WPICKY "${WPICKY} -Werror-implicit-function-declaration")  # clang 1.0  gcc 2...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `gnu`

```
    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `guard`

```
          -Wunreachable-code-break         # clang  3.5            appleclang  6.0
          -Wheader-guard                   # clang  3.4            ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## H

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `headers`

```
      -Wno-format-nonliteral               # clang  1.0  gcc  2.96 (3.0)
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpad...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `here`

```
    # ----------------------------------
    # Add new options here, if in doubt:
    # ----------------------------------
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `implicit`

```
if(CMAKE_COMPILER_IS_GNUCC OR CMAKE_C_COMPILER_ID MATCHES "Clang")
  set(WPICKY "${WPICKY} -Werror-implicit-function-declaration")  # clang 1.0  gcc 2...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `include`

```
###########################################################################
include(CheckCCompilerFlag)

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `incompatible`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `initializers`

```
      -Wignored-qualifiers                 # clang  2.8  gcc  4.3
      -Wmissing-field-initializers         # clang  2.7  gcc  4.1
      -Wmissing-no...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `instead`

```
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messages,
      # so test for the positive form instead
      st...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## L

### `LISTS`

```

    foreach(_CCOPT IN LISTS WPICKY_ENABLE)
      set(WPICKY "${WPICKY} ${_CCOPT}")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `labels`

```
      -Wempty-body                         # clang  2.7  gcc  4.3
      -Wendif-labels                       # clang  1.0  gcc  3.3
      -Wfloat-equa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `later`

```
    # Assume these options always exist with both clang and gcc.
    # Require clang 3.0 / gcc 2.95 or later.
    list(APPEND WPICKY_ENABLE
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `limits`

```
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # Not used because this basically disallows default case
      -Wtype-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `list`

```

    list(APPEND WPICKY_ENABLE
      -Wall -pedantic
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `llvm`

```

    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `long`

```
      -Wnested-externs                     # clang  1.0  gcc  2.7
      -Wno-long-long                       # clang  1.0  gcc  2.95
      -Wno-multic...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## M

### `MAKE_C_IDENTIFIER`

```
      # test result in.
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are als...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `MATCHES`

```
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -pedantic-errors in earlier CMake versions
   CMAKE_C_CO...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `MINGW`

```
      endif()
      if(NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 4.5 AND MINGW)
        list(APPEND WPICKY_ENABLE
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `macros`

```
      -Wunreachable-code                   # clang  2.7  gcc  4.1
    # -Wunused-macros                      # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `markup`

```
        list(APPEND WPICKY_ENABLE
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0  appleclang 12.4  # we have silencing markup for c...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `message`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `messages`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `mingw`

```
        list(APPEND WPICKY_ENABLE
          -Wno-pedantic-ms-format          #             gcc  4.5 (mingw-only)
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `multichar`

```
      -Wno-long-long                       # clang  1.0  gcc  2.95
      -Wno-multichar                       # clang  1.0  gcc  2.95
      -Wpointer-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## N

### `NOT`

```
   ((CMAKE_COMPILER_IS_GNUCC AND
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Not`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `needs`

```
    foreach(_CCOPT IN LISTS WPICKY_DETECT)
      # surprisingly, CHECK_C_COMPILER_FLAG needs a new variable to store each new
      # test result in.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `negative`

```
            -fdelete-null-pointer-checks
          -Wshift-negative-value           # clang  3.7  gcc  6.0 (clang default)
          -Wshift-overflow=...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `new`

```
    # ----------------------------------
    # Add new options here, if in doubt:
    # ----------------------------------
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `nonliteral`

```
      -Wmissing-noreturn                   # clang  2.7  gcc  4.1
      -Wno-format-nonliteral               # clang  1.0  gcc  2.96 (3.0)
      -Wno-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `noreturn`

```
      -Wmissing-field-initializers         # clang  2.7  gcc  4.1
      -Wmissing-noreturn                   # clang  2.7  gcc  4.1
      -Wno-format-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `null`

```
          -Wduplicated-cond                #             gcc  6.0
          -Wnull-dereference               # clang  3.0  gcc  6.0 (clang default)
  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## O

### `OPT`

```

    foreach(_CCOPT IN LISTS WPICKY_ENABLE)
      set(WPICKY "${WPICKY} ${_CCOPT}")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Options`

```
    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `onlinedocs`

```
    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `only`

```
        list(APPEND WPICKY_ENABLE
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0  appleclang 12.4  # we have silencing markup for c...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `options`

```
    # ----------------------------------
    # Add new options here, if in doubt:
    # ----------------------------------
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `org`

```

    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `other`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `overflow`

```
        ${WPICKY_COMMON_OLD}
        -Wshift-sign-overflow              # clang  2.9
        -Wshorten-64-to-32                 # clang  1.0
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## P

### `PICKY_COMPILER`

```

if(PICKY_COMPILER)
  if(CMAKE_COMPILER_IS_GNUCC OR CMAKE_C_COMPILER_ID MATCHES "Clang")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Picky`

```
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${WPICKY}")
  message(STATUS "Picky compiler options:${WPICKY}")
endif()
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Prefer`

```

    # Prefer the -Wextra alias with clang.
    if(CMAKE_C_COMPILER_ID MATCHES "Clang")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `parameter`

```
    # -Wunused-macros                      # clang  2.7  gcc  4.1               # Not practical
      -Wunused-parameter                   # clang  2....
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `partial`

```
   (CMAKE_C_COMPILER_ID STREQUAL "AppleClang" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 6.3))
  set(WPICKY "${WPICKY} -Werror=partial-availability...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `pedantic`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `pointer`

```
      -Wno-multichar                       # clang  1.0  gcc  2.95
      -Wpointer-arith                      # clang  1.0  gcc  1.4
      -Wshadow   ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `positive`

```
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messages,
      # so test for the positive form instead
      st...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `practical`

```
      -Wunreachable-code                   # clang  2.7  gcc  4.1
    # -Wunused-macros                      # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `promotion`

```
    set(WPICKY_COMMON
      -Wdouble-promotion                   # clang  3.6  gcc  4.6  appleclang  6.3
      -Wenum-conversion                    # ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `prototypes`

```
      -Wmissing-declarations               # clang  1.0  gcc  2.7
      -Wmissing-prototypes                 # clang  1.0  gcc  1.0
      -Wnested-ext...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `public`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## Q

### `qualifiers`

```
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wignored-qualifiers                 # clang  2.8  gcc  4.3
      -Wmissing-fi...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## R

### `REPLACE`

```
      # so test for the positive form instead
      string(REPLACE "-Wno-" "-W" _CCOPT_ON "${_CCOPT}")
      check_c_compiler_flag(${_CCOPT_ON} ${_opt...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Require`

```
    # Assume these options always exist with both clang and gcc.
    # Require clang 3.0 / gcc 2.95 or later.
    list(APPEND WPICKY_ENABLE
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `result`

```
      # surprisingly, CHECK_C_COMPILER_FLAG needs a new variable to store each new
      # test result in.
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## S

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `STATUS`

```
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${WPICKY}")
  message(STATUS "Picky compiler options:${WPICKY}")
endif()
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `STREQUAL`

```
if(APPLE AND
   (CMAKE_C_COMPILER_ID STREQUAL "Clang"      AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 3.6) OR
   (CMAKE_C_COMPILER_ID STREQUAL "App...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `security`

```
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wign...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `semi`

```
          -Wassign-enum                    # clang  7.0            appleclang 10.3
          -Wextra-semi-stmt                # clang  7.0            ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `set`

```

unset(WPICKY)

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `sign`

```
      -Wshadow                             # clang  1.0  gcc  2.95
      -Wsign-compare                       # clang  1.0  gcc  2.95
      -Wundef   ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `silencing`

```
        list(APPEND WPICKY_ENABLE
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0  appleclang 12.4  # we have silencing markup for c...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `statement`

```
      -Wcast-align                         # clang  1.0  gcc  4.2
      -Wdeclaration-after-statement        # clang  1.0  gcc  3.4
      -Wdiv-by-zer...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `stmt`

```
          -Wassign-enum                    # clang  7.0            appleclang 10.3
          -Wextra-semi-stmt                # clang  7.0            ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `store`

```
    foreach(_CCOPT IN LISTS WPICKY_DETECT)
      # surprisingly, CHECK_C_COMPILER_FLAG needs a new variable to store each new
      # test result in.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `string`

```
      -Wunused                             # clang  1.1  gcc  2.95
      -Wwrite-strings                      # clang  1.0  gcc  1.4
    )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `strings`

```
      -Wunused                             # clang  1.1  gcc  2.95
      -Wwrite-strings                      # clang  1.0  gcc  1.4
    )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `structs`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `style`

```
    # -Wpadded                             # clang  2.9  gcc  4.1               # Not used because we cannot change public structs
      -Wold-style-d...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `surprisingly`

```
    foreach(_CCOPT IN LISTS WPICKY_DETECT)
      # surprisingly, CHECK_C_COMPILER_FLAG needs a new variable to store each new
      # test result in.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `system`

```
      -Wno-format-nonliteral               # clang  1.0  gcc  2.96 (3.0)
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpad...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## T

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `test`

```
    # WPICKY_ENABLE = Options we want to enable as-is.
    # WPICKY_DETECT = Options we want to test first and enable if available.

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `there`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `these`

```

    # Assume these options always exist with both clang and gcc.
    # Require clang 3.0 / gcc 2.95 or later.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `token`

```
        -Wshorten-64-to-32                 # clang  1.0
        -Wlanguage-extension-token         # clang  3.0
        -Wformat=2                    ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `truncation`

```
          -Wformat-overflow=2              #             gcc  7.0
          -Wformat-truncation=2            #             gcc  7.0
          -Wimplic...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `type`

```
      -Wmissing-declarations               # clang  1.0  gcc  2.7
      -Wmissing-prototypes                 # clang  1.0  gcc  1.0
      -Wnested-ext...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## U

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `uninitialized`

```
          -Wheader-guard                   # clang  3.4            appleclang  5.1
          -Wsometimes-uninitialized        # clang  3.2            ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `unknown`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `unset`

```

unset(WPICKY)

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `used`

```
      -Wundef                              # clang  1.0  gcc  2.95
      -Wunused                             # clang  1.1  gcc  2.95
      -Wwrite-st...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## V

### `VERSION_LESS`

```
   ((CMAKE_COMPILER_IS_GNUCC AND
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `value`

```
            -fdelete-null-pointer-checks
          -Wshift-negative-value           # clang  3.7  gcc  6.0 (clang default)
          -Wshift-overflow=...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `variable`

```
      -Wpragmas                            # clang  3.5  gcc  4.1  appleclang  6.0
      -Wunused-const-variable              # clang  3.4  gcc  6.0  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `version`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `versions`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `vrp`

```
        list(APPEND WPICKY_ENABLE
          -Warray-bounds=2 -ftree-vrp      # clang  3.0  gcc  5.0 (clang default: -Warray-bounds)
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `WPICKY`

```

unset(WPICKY)

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `WPICKY_COMMON`

```
    # Always enable with clang, version dependent with gcc
    set(WPICKY_COMMON_OLD
      -Waddress                            # clang  2.7  gcc  4.3
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `WPICKY_COMMON_OLD`

```
    # Always enable with clang, version dependent with gcc
    set(WPICKY_COMMON_OLD
      -Waddress                            # clang  2.7  gcc  4.3
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `WPICKY_DETECT`

```
    # WPICKY_ENABLE = Options we want to enable as-is.
    # WPICKY_DETECT = Options we want to test first and enable if available.

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `WPICKY_ENABLE`

```

    # WPICKY_ENABLE = Options we want to enable as-is.
    # WPICKY_DETECT = Options we want to test first and enable if available.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Waddress`

```
    set(WPICKY_COMMON_OLD
      -Waddress                            # clang  2.7  gcc  4.3
      -Wattributes                         # clang  2.7  g...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wall`

```
    list(APPEND WPICKY_ENABLE
      -Wall -pedantic
    )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Walloc`

```
        list(APPEND WPICKY_ENABLE
          -Walloc-zero                     #             gcc  7.0
          -Wduplicated-branches            #      ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Warith`

```
        list(APPEND WPICKY_ENABLE
          -Warith-conversion               #             gcc 10.0
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Warning`

```
    # https://clang.llvm.org/docs/DiagnosticsReference.html
    # https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html

```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Warray`

```
        list(APPEND WPICKY_ENABLE
          -Warray-bounds=2 -ftree-vrp      # clang  3.0  gcc  5.0 (clang default: -Warray-bounds)
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wassign`

```
        list(APPEND WPICKY_ENABLE
          -Wassign-enum                    # clang  7.0            appleclang 10.3
          -Wextra-semi-stmt      ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wattributes`

```
      -Waddress                            # clang  2.7  gcc  4.3
      -Wattributes                         # clang  2.7  gcc  4.1
      -Wcast-align...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wbad`

```
    list(APPEND WPICKY_ENABLE
      -Wbad-function-cast                  # clang  2.7  gcc  2.95
      -Wconversion                         # clang  2...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wcast`

```
      -Wattributes                         # clang  2.7  gcc  4.1
      -Wcast-align                         # clang  1.0  gcc  4.2
      -Wdeclaratio...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wclobbered`

```
          ${WPICKY_COMMON_OLD}
          -Wclobbered                      #             gcc  4.3
          -Wmissing-parameter-type         #         ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wcomma`

```
        list(APPEND WPICKY_ENABLE
          -Wcomma                          # clang  3.9            appleclang  8.3
          -Wmissing-variable-decl...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wconversion`

```
      -Wbad-function-cast                  # clang  2.7  gcc  2.95
      -Wconversion                         # clang  2.7  gcc  2.95
      -Winline  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wdeclaration`

```
      -Wcast-align                         # clang  1.0  gcc  4.2
      -Wdeclaration-after-statement        # clang  1.0  gcc  3.4
      -Wdiv-by-zer...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wdiv`

```
      -Wdeclaration-after-statement        # clang  1.0  gcc  3.4
      -Wdiv-by-zero                        # clang  2.7  gcc  4.1
      -Wempty-body...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wdouble`

```
    set(WPICKY_COMMON
      -Wdouble-promotion                   # clang  3.6  gcc  4.6  appleclang  6.3
      -Wenum-conversion                    # ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wduplicated`

```
        list(APPEND WPICKY_ENABLE
          -Wduplicated-cond                #             gcc  6.0
          -Wnull-dereference               # clang...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wempty`

```
      -Wdiv-by-zero                        # clang  2.7  gcc  4.1
      -Wempty-body                         # clang  2.7  gcc  4.3
      -Wendif-labe...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wendif`

```
      -Wempty-body                         # clang  2.7  gcc  4.3
      -Wendif-labels                       # clang  1.0  gcc  3.3
      -Wfloat-equa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wenum`

```
      -Wdouble-promotion                   # clang  3.6  gcc  4.6  appleclang  6.3
      -Wenum-conversion                    # clang  3.2  gcc 10.0  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Werror`

```
   (CMAKE_C_COMPILER_ID STREQUAL "AppleClang" AND NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 6.3))
  set(WPICKY "${WPICKY} -Werror=partial-availability...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wextra`

```

    # Prefer the -Wextra alias with clang.
    if(CMAKE_C_COMPILER_ID MATCHES "Clang")
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wfloat`

```
      -Wendif-labels                       # clang  1.0  gcc  3.3
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wfor...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wformat`

```
      -Wfloat-equal                        # clang  1.0  gcc  2.96 (3.0)
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wign...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wheader`

```
          -Wunreachable-code-break         # clang  3.5            appleclang  6.0
          -Wheader-guard                   # clang  3.4            ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wignored`

```
      -Wformat-security                    # clang  2.7  gcc  4.1
      -Wignored-qualifiers                 # clang  2.8  gcc  4.3
      -Wmissing-fi...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wimplicit`

```
        list(APPEND WPICKY_ENABLE
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0  appleclang 12.4  # we have silencing markup for c...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Winline`

```
      -Wconversion                         # clang  2.7  gcc  2.95
      -Winline                             # clang  1.0  gcc  1.0
      -Wmissing-d...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wlanguage`

```
        -Wshorten-64-to-32                 # clang  1.0
        -Wlanguage-extension-token         # clang  3.0
        -Wformat=2                    ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wmissing`

```
      -Winline                             # clang  1.0  gcc  1.0
      -Wmissing-declarations               # clang  1.0  gcc  2.7
      -Wmissing-pr...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wnested`

```
      -Wmissing-prototypes                 # clang  1.0  gcc  1.0
      -Wnested-externs                     # clang  1.0  gcc  2.7
      -Wno-long-lo...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wno`

```
      -Wnested-externs                     # clang  1.0  gcc  2.7
      -Wno-long-long                       # clang  1.0  gcc  2.95
      -Wno-multic...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wnull`

```
          -Wduplicated-cond                #             gcc  6.0
          -Wnull-dereference               # clang  3.0  gcc  6.0 (clang default)
  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wold`

```
    # -Wpadded                             # clang  2.9  gcc  4.1               # Not used because we cannot change public structs
      -Wold-style-d...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wpadded`

```
      -Wno-system-headers                  # clang  1.0  gcc  3.0
    # -Wpadded                             # clang  2.9  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wpointer`

```
      -Wno-multichar                       # clang  1.0  gcc  2.95
      -Wpointer-arith                      # clang  1.0  gcc  1.4
      -Wshadow   ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wpragmas`

```
      -Wenum-conversion                    # clang  3.2  gcc 10.0  appleclang  4.6  g++ 11.0
      -Wpragmas                            # clang  3.5  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wredundant`

```
      -Wold-style-definition               # clang  2.7  gcc  3.4
      -Wredundant-decls                    # clang  2.7  gcc  4.1
      -Wsign-conve...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wrestrict`

```
          -Wimplicit-fallthrough           # clang  4.0  gcc  7.0
          -Wrestrict                       #             gcc  7.0
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wshadow`

```
      -Wpointer-arith                      # clang  1.0  gcc  1.4
      -Wshadow                             # clang  1.0  gcc  2.95
      -Wsign-comp...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wshift`

```
        ${WPICKY_COMMON_OLD}
        -Wshift-sign-overflow              # clang  2.9
        -Wshorten-64-to-32                 # clang  1.0
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wshorten`

```
        -Wshift-sign-overflow              # clang  2.9
        -Wshorten-64-to-32                 # clang  1.0
        -Wlanguage-extension-token    ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wsign`

```
      -Wshadow                             # clang  1.0  gcc  2.95
      -Wsign-compare                       # clang  1.0  gcc  2.95
      -Wundef   ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wsometimes`

```
          -Wheader-guard                   # clang  3.4            appleclang  5.1
          -Wsometimes-uninitialized        # clang  3.2            ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wstrict`

```
        -Wno-error=sign-conversion                                              # FIXME
      -Wstrict-prototypes                  # clang  1.0  gcc  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wswitch`

```
      -Wstrict-prototypes                  # clang  1.0  gcc  3.3
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # No...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wtrampolines`

```
          -Wstrict-aliasing=3              #             gcc  4.0
          -Wtrampolines                    #             gcc  4.3
        )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wtype`

```
    # -Wswitch-enum                        # clang  2.7  gcc  4.1               # Not used because this basically disallows default case
      -Wtype-...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wundef`

```
      -Wsign-compare                       # clang  1.0  gcc  2.95
      -Wundef                              # clang  1.0  gcc  2.95
      -Wunused  ...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wunreachable`

```
      -Wtype-limits                        # clang  2.7  gcc  4.3
      -Wunreachable-code                   # clang  2.7  gcc  4.1
    # -Wunused-mac...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wunused`

```
      -Wundef                              # clang  1.0  gcc  2.95
      -Wunused                             # clang  1.1  gcc  2.95
      -Wwrite-st...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wvla`

```
      -Wunused-parameter                   # clang  2.7  gcc  4.1
      -Wvla                                # clang  2.8  gcc  4.3
    )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `Wwrite`

```
      -Wunused                             # clang  1.1  gcc  2.95
      -Wwrite-strings                      # clang  1.0  gcc  1.4
    )
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `want`

```

    # WPICKY_ENABLE = Options we want to enable as-is.
    # WPICKY_DETECT = Options we want to test first and enable if available.
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `warns`

```
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are also other diagnostic messa...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `with`

```
     NOT CMAKE_C_COMPILER_VERSION VERSION_LESS 5.0 AND
     NOT CMAKE_VERSION VERSION_LESS 3.23.0) OR  # check_symbol_exists() incompatible with GCC -...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## Z

### `zero`

```
      -Wdeclaration-after-statement        # clang  1.0  gcc  3.4
      -Wdiv-by-zero                        # clang  2.7  gcc  4.1
      -Wempty-body...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


## _

### `_optvarname`

```
      # test result in.
      string(MAKE_C_IDENTIFIER "OPT${_CCOPT}" _optvarname)
      # GCC only warns about unknown -Wno- options if there are als...
```

[↑ Back to docs](PickyWarnings_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
