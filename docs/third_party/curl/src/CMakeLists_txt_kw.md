# Keywords Index: CMakeLists.txt

**Source:** `third_party/curl/src/CMakeLists.txt`
**Total Keywords:** 192

---


## A

### `ALIAS`

```
  ${PROJECT_NAME}::${EXE_NAME}
  ALIAS ${EXE_NAME}
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AND`

```

if(ENABLE_CURL_MANUAL AND HAVE_MANUAL_TOOLS)
  add_definitions("-DUSE_MANUAL")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND`

```
      VERBATIM)
    list(APPEND CURL_CFILES "tool_ca_embed.c")
  else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_custom_command`

```
  add_definitions("-DUSE_MANUAL")
  add_custom_command(
    OUTPUT "tool_hugehelp.c"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_definitions`

```
set(EXE_NAME curl)
add_definitions("-DBUILDING_CURL")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_executable`

```

add_executable(
  ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```

add_library(
  curltool  # special libcurltool library just for unittests
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `applying`

```
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
  set_source_files_properties("../lib/curl_multibyt...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avoid`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BUILD_STATIC_CURL`

```

if(BUILD_STATIC_CURL)
  set(CURLX_CFILES ${CURLTOOL_LIBCURL_CFILES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Build`

```

# Build curl executable
message(status "=========== ${EXE_NAME} === ${LIB_SELECTED_FOR_EXE}}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `binary`

```
  "${CURL_SOURCE_DIR}/lib"  # for "curl_setup.h"
  # This is needed as tool_hugehelp.c is generated in the binary dir
  "${CURL_SOURCE_DIR}/src"  # fo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bundle`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_COMMAND`

```
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_BINARY_DIR`

```
# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
    COMMAND ${CMAKE_COMMAND} -E echo "#ifndef HAVE_LIBZ" >> "tool_hugehelp.c"
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_BINDIR`

```

install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURLTOOL_LIBCURL_CFILES`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURLX_CFILES`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_BINARY_DIR`

```
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"
      < "${CURL_BINARY_DIR}/docs/cmdline-opts/curl.txt" >> "tool_hugehelp.c"

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_EMBED`

```

if(CURL_CA_EMBED_SET)
  if(PERL_FOUND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CA_EMBED_SET`

```

if(CURL_CA_EMBED_SET)
  if(PERL_FOUND)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CFILES`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_HAS_LTO`

```

if(CURL_HAS_LTO)
  set_target_properties(${EXE_NAME} PROPERTIES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_HFILES`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LIBS`

```
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_SOURCE_DIR`

```
  "${CURL_BINARY_DIR}/lib"  # for "curl_config.h"
  "${CURL_SOURCE_DIR}/lib"  # for "curl_setup.h"
  # This is needed as tool_hugehelp.c is generated ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_STATICLIB`

```
)
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```
# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmdline`

```
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"
      < "${CURL_BINARY_DIR}/docs/cmdline-opts/curl.txt" >> "tool_hugehelp.c"

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compile`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl_ca_embed`

```
      OUTPUT "tool_ca_embed.c"
      COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mk-file-embed.pl" --var curl_ca_embed
        < "${CURL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl_config`

```
include_directories(
  "${CURL_BINARY_DIR}/lib"  # for "curl_config.h"
  "${CURL_SOURCE_DIR}/lib"  # for "curl_setup.h"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl_multibyte`

```
  # applying to them.
  set_source_files_properties("../lib/curl_multibyte.c" PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl_setup`

```
  "${CURL_BINARY_DIR}/lib"  # for "curl_config.h"
  "${CURL_SOURCE_DIR}/lib"  # for "curl_setup.h"
  # This is needed as tool_hugehelp.c is generated ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curltool`

```
add_library(
  curltool  # special libcurltool library just for unittests
  STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DBUILDING_CURL`

```
set(EXE_NAME curl)
add_definitions("-DBUILDING_CURL")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DCURL_CA_EMBED`

```
  if(PERL_FOUND)
    add_definitions("-DCURL_CA_EMBED")
    add_custom_command(
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEPENDS`

```
    COMMAND ${CMAKE_COMMAND} -E echo "#endif /* HAVE_LIBZ */" >> "tool_hugehelp.c"
    DEPENDS
      "generate-curl.1"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DESTINATION`

```

install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DUSE_MANUAL`

```
if(ENABLE_CURL_MANUAL AND HAVE_MANUAL_TOOLS)
  add_definitions("-DUSE_MANUAL")
  add_custom_command(
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dir`

```

include_directories(
  "${CURL_BINARY_DIR}/lib"  # for "curl_config.h"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `ENABLE_CURLDEBUG`

```

if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_CURL_MANUAL`

```

if(ENABLE_CURL_MANUAL AND HAVE_MANUAL_TOOLS)
  add_definitions("-DUSE_MANUAL")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_UNICODE`

```

if(ENABLE_UNICODE AND MINGW)
  target_link_libraries(${EXE_NAME} "-municode")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXCLUDE_FROM_ALL`

```
  STATIC
  EXCLUDE_FROM_ALL
  ${CURL_CFILES} ${CURLTOOL_LIBCURL_CFILES} ${CURL_HFILES}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXE_NAME`

```
###########################################################################
set(EXE_NAME curl)
add_definitions("-DBUILDING_CURL")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXPORT`

```

install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `echo`

```
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `else`

```

    COMMAND ${CMAKE_COMMAND} -E echo "#else" >> "tool_hugehelp.c"
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl" -c
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `embed`

```
    add_custom_command(
      OUTPUT "tool_ca_embed.c"
      COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mk-file-embed.pl" --var curl_ca...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
      < "${CURL_BINARY_DIR}/docs/cmdline-opts/curl.txt" >> "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#endif /* HAVE_LIBZ */" >> "tool_hu...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `executable`

```

add_executable(
  ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `export`

```
install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
  FILE "${PROJECT_BINARY_DIR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FILE`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILES`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `files`

```
  # applying to them.
  set_source_files_properties("../lib/curl_multibyte.c" PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```
# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `found`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `Get`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generate`

```
    DEPENDS
      "generate-curl.1"
      "${CURL_BINARY_DIR}/docs/cmdline-opts/curl.1"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generated`

```
  "${CURL_SOURCE_DIR}/lib"  # for "curl_setup.h"
  # This is needed as tool_hugehelp.c is generated in the binary dir
  "${CURL_SOURCE_DIR}/src"  # fo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `HAVE_LIBZ`

```
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#ifndef HAVE_LIBZ" >> "tool...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAVE_MANUAL_TOOLS`

```

if(ENABLE_CURL_MANUAL AND HAVE_MANUAL_TOOLS)
  add_definitions("-DUSE_MANUAL")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `header`

```
source_group("curl source files" FILES ${CURL_CFILES})
source_group("curl header files" FILES ${CURL_HFILES})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `INTERPROCEDURAL_OPTIMIZATION_RELEASE`

```
  set_target_properties(${EXE_NAME} PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE
    INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO`

```
    INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE
    INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO TRUE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ifndef`

```
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#ifndef HAVE_LIBZ" >> "tool...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inc`

```
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include_directories`

```

include_directories(
  "${CURL_BINARY_DIR}/lib"  # for "curl_config.h"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `install`

```

install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## J

### `just`

```
add_library(
  curltool  # special libcurltool library just for unittests
  STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `LIB_SELECTED_FOR_EXE`

```
# Build curl executable
message(status "=========== ${EXE_NAME} === ${LIB_SELECTED_FOR_EXE}}")
target_link_libraries(${EXE_NAME} ${LIB_SELECTED_FOR_EX...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib`

```
  # applying to them.
  set_source_files_properties("../lib/curl_multibyte.c" PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurltool`

```
add_library(
  curltool  # special libcurltool library just for unittests
  STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `library`

```

add_library(
  curltool  # special libcurltool library just for unittests
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```
      VERBATIM)
    list(APPEND CURL_CFILES "tool_ca_embed.c")
  else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MINGW`

```

if(ENABLE_UNICODE AND MINGW)
  target_link_libraries(${EXE_NAME} "-municode")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Makefile`

```
# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `memdebug`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `message`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mkhelp`

```
    COMMAND ${CMAKE_COMMAND} -E echo "#ifndef HAVE_LIBZ" >> "tool_hugehelp.c"
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `municode`

```
if(ENABLE_UNICODE AND MINGW)
  target_link_libraries(${EXE_NAME} "-municode")
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `must`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NAMESPACE`

```
  FILE "${PROJECT_BINARY_DIR}/curl-target.cmake"
  NAMESPACE ${PROJECT_NAME}::
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `needed`

```
  "${CURL_SOURCE_DIR}/lib"  # for "curl_setup.h"
  # This is needed as tool_hugehelp.c is generated in the binary dir
  "${CURL_SOURCE_DIR}/src"  # fo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `not`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OUTPUT`

```
  add_custom_command(
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `opts`

```
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"
      < "${CURL_BINARY_DIR}/docs/cmdline-opts/curl.txt" >> "tool_hugehelp.c"

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PERL_EXECUTABLE`

```
    COMMAND ${CMAKE_COMMAND} -E echo "#ifndef HAVE_LIBZ" >> "tool_hugehelp.c"
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PERL_FOUND`

```
if(CURL_CA_EMBED_SET)
  if(PERL_FOUND)
    add_definitions("-DCURL_CA_EMBED")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PRIVATE`

```
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_BINARY_DIR`

```
export(TARGETS ${EXE_NAME}
  FILE "${PROJECT_BINARY_DIR}/curl-target.cmake"
  NAMESPACE ${PROJECT_NAME}::
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_NAME`

```
add_executable(
  ${PROJECT_NAME}::${EXE_NAME}
  ALIAS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```
  # applying to them.
  set_source_files_properties("../lib/curl_multibyte.c" PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
)
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Perl`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `redefinitions`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SKIP_UNITY_BUILD_INCLUSION`

```
  # applying to them.
  set_source_files_properties("../lib/curl_multibyte.c" PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATIC`

```

if(BUILD_STATIC_CURL)
  set(CURLX_CFILES ${CURLTOOL_LIBCURL_CFILES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `separately`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set`

```
###########################################################################
set(EXE_NAME curl)
add_definitions("-DBUILDING_CURL")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_source_files_properties`

```
  # applying to them.
  set_source_files_properties("../lib/curl_multibyte.c" PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_target_properties`

```
if(CURL_HAS_LTO)
  set_target_properties(${EXE_NAME} PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `source`

```
if(ENABLE_CURLDEBUG)
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `source_group`

```

source_group("curlX source files" FILES ${CURLX_CFILES})
source_group("curl source files" FILES ${CURL_CFILES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `special`

```
add_library(
  curltool  # special libcurltool library just for unittests
  STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```
  # This is needed as tool_hugehelp.c is generated in the binary dir
  "${CURL_SOURCE_DIR}/src"  # for "tool_hugehelp.h"
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `status`

```

message(status "############ ${CURL_CFILES}")
message(status "%%%%%%%%%%%% ${CURLX_CFILES}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGETS`

```

install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TARGETS_EXPORT_NAME`

```

install(TARGETS ${EXE_NAME} EXPORT ${TARGETS_EXPORT_NAME} DESTINATION ${CMAKE_INSTALL_BINDIR})
export(TARGETS ${EXE_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TRUE`

```
  set_target_properties(${EXE_NAME} PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE
    INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target`

```
)
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_compile_definitions`

```
)
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `them`

```
  # We must compile this source separately to avoid memdebug.h redefinitions
  # applying to them.
  set_source_files_properties("../lib/curl_multibyt...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tool_ca_embed`

```
    add_custom_command(
      OUTPUT "tool_ca_embed.c"
      COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mk-file-embed.pl" --var curl_ca...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tool_hugehelp`

```
  add_custom_command(
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tool_setup`

```
    OUTPUT "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo "#include \"tool_setup.h\"" > "tool_hugehelp.c"
    COMMAND ${CMAKE_COMMAND} -E echo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `transform_makefile_inc`

```
# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `txt`

```
    COMMAND "${PERL_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/mkhelp.pl"
      < "${CURL_BINARY_DIR}/docs/cmdline-opts/curl.txt" >> "tool_hugehelp.c"

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `UNITTESTS`

```
)
target_compile_definitions(curltool PUBLIC "UNITTESTS" "CURL_STATICLIB")
target_link_libraries(curltool PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unittests`

```
add_library(
  curltool  # special libcurltool library just for unittests
  STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `VERBATIM`

```
      "${CMAKE_CURRENT_SOURCE_DIR}/tool_hugehelp.h"
    VERBATIM)
else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `var`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `variables`

```

# Get 'CURL_CFILES', 'CURLX_CFILES', 'CURL_HFILES', 'CURLTOOL_LIBCURL_CFILES' variables
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WARNING`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WIN32`

```

if(WIN32)
  list(APPEND CURL_CFILES "curl.rc")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Will`

```
  else()
    message(WARNING "Perl not found. Will not embed the CA bundle.")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
