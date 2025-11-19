# Keywords Index: CMakeLists.txt

**Source:** `third_party/curl/lib/CMakeLists.txt`
**Total Keywords:** 320

---


## A

### `AIX`

```
    APPLE OR
    CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
    CMAKE_SYSTEM_NAME STREQUAL "Linux" OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ALIAS`

```
  )
  add_library(${PROJECT_NAME}::${LIB_STATIC} ALIAS ${LIB_STATIC})
  if(WIN32)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AND`

```
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
   NOT IMPORT_LIB_SUFFIX AND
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

list(APPEND HHEADERS ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPLE`

```
    CYGWIN OR
    APPLE OR
    CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARCHIVE`

```
      EXPORT ${TARGETS_EXPORT_NAME}
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Add`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_definitions`

```
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```
if(BUILD_TESTING)
  add_library(
    curlu # special libcurlu library just for unittests
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `added`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `all`

```
# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `already`

```
  target_link_libraries(${LIB_STATIC} PRIVATE ${CURL_LIBS})
  # Remove the "lib" prefix since the library is already named "libcurl".
  set_target_pro...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `always`

```
  if(WIN32)
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ancient`

```
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake
    # on those ancient systems.
    CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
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
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
  set_source_files_properties(memdebug.c curl_mul...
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
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BUILD_INTERFACE`

```
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
    $<BUILD_INTERFACE:${CURL_SOURCE_DIR}/include>)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_SHARED_LIBS`

```

if(BUILD_SHARED_LIBS)
  list(APPEND libcurl_export ${LIB_SHARED})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_STATIC_LIBS`

```
# we want it to be called libcurl on all platforms
if(BUILD_STATIC_LIBS)
  list(APPEND libcurl_export ${LIB_STATIC})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BUILD_TESTING`

```

if(BUILD_TESTING)
  add_library(
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Basename`

```
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `before`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `both`

```
# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
if(NOT DEFINED SHAR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `build`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `builds`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `but`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CACHE`

```
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CARES_INCLUDE_DIR`

```
if(USE_ARES)
  include_directories(${CARES_INCLUDE_DIR})
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKESONAME`

```

    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKEVERSION`

```
    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_BINARY_DIR`

```
configure_file(curl_config.h.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
include_directories(${CMAKE_CURRENT_BINARY_DIR}/../include)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/..)
include_directories(${CMAKE_CURRENT_SO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_DLL_NAME_WITH_SOVERSION`

```

  if(CMAKE_DLL_NAME_WITH_SOVERSION OR
    CYGWIN OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_IMPORT_LIBRARY_SUFFIX`

```
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
  set(IMPORT_LIB_SUFFIX "_imp")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_BINDIR`

```
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
      RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_INCLUDEDIR`

```
  target_include_directories(${LIB_OBJECT} INTERFACE
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
    $<BUILD_INTERFACE:${CURL_SOURCE_DIR}/inc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_LIBDIR`

```
      EXPORT ${TARGETS_EXPORT_NAME}
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_STATIC_LIBRARY_SUFFIX`

```
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
  set(IMPORT_LIB_SUFFIX "_imp")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_NAME`

```
    APPLE OR
    CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
    CMAKE_SYSTEM_NAME STREQUAL "Linux" OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMake`

```
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_DEFINITIONS`

```
    set_property(TARGET ${LIB_OBJECT} APPEND
      PROPERTY COMPILE_DEFINITIONS "CURL_STATICLIB")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_FLAGS`

```
  if(HIDES_CURL_PRIVATE_SYMBOLS)
    set_property(TARGET ${LIB_OBJECT} APPEND PROPERTY COMPILE_FLAGS "${CURL_CFLAG_SYMBOLS_HIDE}")
    set_property(TA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CSOURCES`

```
# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_CFLAG_SYMBOLS_HIDE`

```
  if(HIDES_CURL_PRIVATE_SYMBOLS)
    set_property(TARGET ${LIB_OBJECT} APPEND PROPERTY COMPILE_FLAGS "${CURL_CFLAG_SYMBOLS_HIDE}")
    set_property(TA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_ENABLE_EXPORT_TARGET`

```

if(CURL_ENABLE_EXPORT_TARGET)
  if(BUILD_STATIC_LIBS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_HAS_LTO`

```
  endif()
  if(CURL_HAS_LTO)
    set_target_properties(${LIB_OBJECT} PROPERTIES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_HIDDEN_SYMBOLS`

```
    set_property(TARGET ${LIB_OBJECT} APPEND PROPERTY COMPILE_FLAGS "${CURL_CFLAG_SYMBOLS_HIDE}")
    set_property(TARGET ${LIB_OBJECT} APPEND PROPERT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LIBCURL_SOVERSION`

```

  option(CURL_LIBCURL_SOVERSION "Enable libcurl SOVERSION" ${soversion_default})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LIBS`

```
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_SOURCE_DIR`

```
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
    $<BUILD_INTERFACE:${CURL_SOURCE_DIR}/include>)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_STATICLIB`

```
  )
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CYGWIN`

```
  add_library(${PROJECT_NAME}::${LIB_SHARED} ALIAS ${LIB_SHARED})
  if(WIN32 OR CYGWIN)
    if(CYGWIN)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Cygwin`

```
    if(CYGWIN)
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in oth...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `called`

```

# we want it to be called libcurl on all platforms
if(BUILD_STATIC_LIBS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cannot`

```
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```

configure_file(curl_config.h.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `comes`

```
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compare`

```
          PRIVATE
          -O3 -Wno-sign-compare
          -fPIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compilation`

```

# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compile`

```
  )
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `configure_file`

```

configure_file(curl_config.h.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conflicting`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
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

### `curl_config`

```

configure_file(curl_config.h.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl_multibyte`

```
  # applying to them.
  set_source_files_properties(memdebug.c curl_multibyte.c PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlu`

```
  add_library(
    curlu # special libcurlu library just for unittests
    STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DBUILDING_LIBCURL`

```
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEFINED`

```
# objects to generate both static and shared target.
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default f...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DESTINATION`

```
      EXPORT ${TARGETS_EXPORT_NAME}
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DLL`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Define`

```
  if(WIN32)
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DllMain`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `debug`

```
if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `def`

```
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `default`

```
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `definition`

```
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `disable`

```
  else()
    # On other platforms, make it an option disabled by default
    set(SHARE_LIB_OBJECT OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `disabled`

```
  else()
    # On other platforms, make it an option disabled by default
    set(SHARE_LIB_OBJECT OFF)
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

### `dllexport`

```
  if(WIN32)
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dllmain`

```
# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)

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

### `ELF`

```
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_CURLDEBUG`

```

if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXCLUDE_FROM_ALL`

```
    STATIC
    EXCLUDE_FROM_ALL
    ${HHEADERS} ${CSOURCES}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXPORT`

```

if(CURL_ENABLE_EXPORT_TARGET)
  if(BUILD_STATIC_LIBS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXPR`

```

    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Enable`

```
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Except`

```
    # exported libcurl symbols. We handle exports via libcurl.def instead.
    # Except with symbol hiding disabled or debug mode enabled, when we exp...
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
    set(SHARE_LIB_OBJECT ON)
  else()
    # On other platforms, make it an option disabled by default
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `enabled`

```
    # exported libcurl symbols. We handle exports via libcurl.def instead.
    # Except with symbol hiding disabled or debug mode enabled, when we exp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
  include_directories(${CARES_INCLUDE_DIR})
endif()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `export`

```
  # and static and there is a way to tell the linker which libcurl symbols it
  # should export (vs. marking these symbols exportable at compile-time)...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `exportable`

```
  # and static and there is a way to tell the linker which libcurl symbols it
  # should export (vs. marking these symbols exportable at compile-time)...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `exported`

```
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def instead.
  ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `exports`

```
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def instead.
  ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `extension`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FALSE`

```
  else()
    set(soversion_default FALSE)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILE`

```
  export(TARGETS ${libcurl_export}
         FILE ${PROJECT_BINARY_DIR}/libcurl-target.cmake
         NAMESPACE ${PROJECT_NAME}::
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `For`

```
    if(CYGWIN)
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in oth...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FreeBSD`

```
    CMAKE_SYSTEM_NAME STREQUAL "Haiku" OR
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.o...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `flavours`

```
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```

transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake")
include(${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `from`

```
    # Except with symbol hiding disabled or debug mode enabled, when we export
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    se...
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

### `GNU`

```
    CMAKE_SYSTEM_NAME STREQUAL "Haiku" OR
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.o...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generate`

```
# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
if(NOT DEFINED SHAR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `HHEADERS`

```

list(APPEND HHEADERS ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HIDES_CURL_PRIVATE_SYMBOLS`

```
    POSITION_INDEPENDENT_CODE ON)
  if(HIDES_CURL_PRIVATE_SYMBOLS)
    set_property(TARGET ${LIB_OBJECT} APPEND PROPERTY COMPILE_FLAGS "${CURL_CFLAG_S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Haiku`

```
    CMAKE_SYSTEM_NAME STREQUAL "SunOS" OR
    CMAKE_SYSTEM_NAME STREQUAL "Haiku" OR
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `handle`

```
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def instead.
  ...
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

### `hiding`

```
    # exported libcurl symbols. We handle exports via libcurl.def instead.
    # Except with symbol hiding disabled or debug mode enabled, when we exp...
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

### `IMPORT_LIB_SUFFIX`

```
if(WIN32 AND
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `IMPORT_PREFIX`

```
    PREFIX "" OUTPUT_NAME "${LIBCURL_OUTPUT_NAME}"
    IMPORT_PREFIX "" IMPORT_SUFFIX "${IMPORT_LIB_SUFFIX}${CMAKE_IMPORT_LIBRARY_SUFFIX}"
    POSITIO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `IMPORT_SUFFIX`

```
    PREFIX "" OUTPUT_NAME "${LIBCURL_OUTPUT_NAME}"
    IMPORT_PREFIX "" IMPORT_SUFFIX "${IMPORT_LIB_SUFFIX}${CMAKE_IMPORT_LIBRARY_SUFFIX}"
    POSITIO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INSTALL_INTERFACE`

```
  target_include_directories(${LIB_OBJECT} INTERFACE
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
    $<BUILD_INTERFACE:${CURL_SOURCE_DIR}/inc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERFACE`

```

  target_include_directories(${LIB_OBJECT} INTERFACE
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERFACE_COMPILE_DEFINITIONS`

```
    SUFFIX "${STATIC_LIB_SUFFIX}${CMAKE_STATIC_LIBRARY_SUFFIX}"
    INTERFACE_COMPILE_DEFINITIONS "CURL_STATICLIB")
  if(HIDES_CURL_PRIVATE_SYMBOLS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERPROCEDURAL_OPTIMIZATION_RELEASE`

```
    set_target_properties(${LIB_OBJECT} PROPERTIES
      INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE
      INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO T...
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

### `imagine`

```
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake...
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

transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake")
include(${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```
transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake")
include(${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include_directories`

```

include_directories(${CMAKE_CURRENT_BINARY_DIR}/../include)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/..)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `included`

```
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in other units.
     ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `includes`

```
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in other units.
     ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `install`

```
  if(BUILD_STATIC_LIBS)
    install(TARGETS ${LIB_STATIC}
      EXPORT ${TARGETS_EXPORT_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `instead`

```
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def instead.
  ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## J

### `just`

```
  add_library(
    curlu # special libcurlu library just for unittests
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

### `LIBCURL_OUTPUT_NAME`

```
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIBRARY`

```
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
  set(IMPORT_LIB_SUFFIX "_imp")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIB_NAME`

```
###########################################################################
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basena...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIB_OBJECT`

```
# objects to generate both static and shared target.
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default f...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIB_SELECTED`

```

add_library(${LIB_NAME} ALIAS ${LIB_SELECTED})
add_library(${PROJECT_NAME}::${LIB_NAME} ALIAS ${LIB_SELECTED})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIB_SHARED`

```
if(BUILD_SHARED_LIBS)
  list(APPEND libcurl_export ${LIB_SHARED})
  add_library(${LIB_SHARED} SHARED ${LIB_SOURCE})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIB_SOURCE`

```

  set(LIB_SOURCE $<TARGET_OBJECTS:${LIB_OBJECT}>)
else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIB_STATIC`

```
if(BUILD_STATIC_LIBS)
  list(APPEND libcurl_export ${LIB_STATIC})
  add_library(${LIB_STATIC} STATIC ${LIB_SOURCE})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Library`

```

## Library definition

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Linux`

```
    CMAKE_SYSTEM_NAME STREQUAL "AIX" OR
    CMAKE_SYSTEM_NAME STREQUAL "Linux" OR
    CMAKE_SYSTEM_NAME STREQUAL "SunOS" OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `later`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib`

```
###########################################################################
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basena...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl`

```
###########################################################################
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basena...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl_export`

```
if(BUILD_STATIC_LIBS)
  list(APPEND libcurl_export ${LIB_STATIC})
  add_library(${LIB_STATIC} STATIC ${LIB_SOURCE})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl_object`

```
if(SHARE_LIB_OBJECT)
  set(LIB_OBJECT "libcurl_object")
  add_library(${LIB_OBJECT} OBJECT ${HHEADERS} ${CSOURCES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurlu`

```
  add_library(
    curlu # special libcurlu library just for unittests
    STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `library`

```
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `linked`

```
# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `linker`

```
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to tell the linker which libcurl symb...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```
# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MSVC`

```
# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Makefile`

```

transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake")
include(${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `make`

```

configure_file(curl_config.h.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/curl_config.h)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `marking`

```
  # and static and there is a way to tell the linker which libcurl symbols it
  # should export (vs. marking these symbols exportable at compile-time)...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `math`

```

    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")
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
  # We must compile these sources separately to avoid memdebug.h redefinitions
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

### `mode`

```
    # exported libcurl symbols. We handle exports via libcurl.def instead.
    # Except with symbol hiding disabled or debug mode enabled, when we exp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `must`

```
if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NAMESPACE`

```
         FILE ${PROJECT_BINARY_DIR}/libcurl-target.cmake
         NAMESPACE ${PROJECT_NAME}::
  )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NOT`

```
if(WIN32 AND
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `named`

```
  target_link_libraries(${LIB_STATIC} PRIVATE ${CURL_LIBS})
  # Remove the "lib" prefix since the library is already named "libcurl".
  set_target_pro...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `not`

```
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in other units.
     ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OBJECT`

```
# objects to generate both static and shared target.
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default f...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OFF`

```
    # On other platforms, make it an option disabled by default
    set(SHARE_LIB_OBJECT OFF)
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OUTPUT_NAME`

```
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `objects`

```
# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
if(NOT DEFINED SHAR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `only`

```

# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `option`

```
  else()
    # On other platforms, make it an option disabled by default
    set(SHARE_LIB_OBJECT OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `other`

```
  else()
    # On other platforms, make it an option disabled by default
    set(SHARE_LIB_OBJECT OFF)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `out`

```
    # Except with symbol hiding disabled or debug mode enabled, when we export
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    se...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PIC`

```
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `POSITION_INDEPENDENT_CODE`

```
  set_target_properties(${LIB_OBJECT} PROPERTIES
    POSITION_INDEPENDENT_CODE ON)
  if(HIDES_CURL_PRIVATE_SYMBOLS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PREFIX`

```
  set_target_properties(${LIB_STATIC} PROPERTIES
    PREFIX "" OUTPUT_NAME "${LIBCURL_OUTPUT_NAME}"
    SUFFIX "${STATIC_LIB_SUFFIX}${CMAKE_STATIC_LIB...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PRIVATE`

```
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_BINARY_DIR`

```
  export(TARGETS ${libcurl_export}
         FILE ${PROJECT_BINARY_DIR}/libcurl-target.cmake
         NAMESPACE ${PROJECT_NAME}::
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_NAME`

```
  )
  add_library(${PROJECT_NAME}::${LIB_STATIC} ALIAS ${LIB_STATIC})
  if(WIN32)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```
  # applying to them.
  set_source_files_properties(memdebug.c curl_multibyte.c PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTY`

```
    set_property(TARGET ${LIB_OBJECT} APPEND
      PROPERTY COMPILE_DEFINITIONS "CURL_STATICLIB")
  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
  )
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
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

### `pass`

```

# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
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

### `platforms`

```
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to t...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `prefix`

```
  target_link_libraries(${LIB_STATIC} PRIVATE ${CURL_LIBS})
  # Remove the "lib" prefix since the library is already named "libcurl".
  set_target_pro...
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

### `REMOVE_ITEM`

```
# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RUNTIME`

```
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
      RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Remove`

```
  target_link_libraries(${LIB_STATIC} PRIVATE ${CURL_LIBS})
  # Remove the "lib" prefix since the library is already named "libcurl".
  set_target_pro...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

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
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `rest`

```

# The rest of the build

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `reuse`

```

# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `running`

```
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SHARED`

```

if(BUILD_SHARED_LIBS)
  list(APPEND libcurl_export ${LIB_SHARED})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SHARE_LIB_OBJECT`

```
# objects to generate both static and shared target.
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default f...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SKIP_UNITY_BUILD_INCLUSION`

```
  # applying to them.
  set_source_files_properties(memdebug.c curl_multibyte.c PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SOURCES`

```
# DllMain is added later for DLL builds only.
list(REMOVE_ITEM CSOURCES dllmain.c)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SOVERSION`

```

  if(CMAKE_DLL_NAME_WITH_SOVERSION OR
    CYGWIN OR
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
    curlu # special libcurlu library just for unittests
    STATIC
    EXCLUDE_FROM_ALL
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATIC_LIB_SUFFIX`

```
    PREFIX "" OUTPUT_NAME "${LIBCURL_OUTPUT_NAME}"
    SUFFIX "${STATIC_LIB_SUFFIX}${CMAKE_STATIC_LIBRARY_SUFFIX}"
    INTERFACE_COMPILE_DEFINITIONS "...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STREQUAL`

```
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
  set(IMPORT_LIB_SUFFIX "_imp")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STRING`

```
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basename of the curl library")
add_definitions(-DBUILDING_LIBCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SUFFIX`

```
if(WIN32 AND
   NOT IMPORT_LIB_SUFFIX AND
   CMAKE_STATIC_LIBRARY_SUFFIX STREQUAL CMAKE_IMPORT_LIBRARY_SUFFIX)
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

### `SunOS`

```
    CMAKE_SYSTEM_NAME STREQUAL "Linux" OR
    CMAKE_SYSTEM_NAME STREQUAL "SunOS" OR
    CMAKE_SYSTEM_NAME STREQUAL "Haiku" OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `separate`

```
if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `separately`

```
if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set`

```
###########################################################################
set(LIB_NAME libcurl)
set(LIBCURL_OUTPUT_NAME libcurl CACHE STRING "Basena...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_property`

```
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    set_property(TARGET ${LIB_OBJECT} APPEND
      PROPERTY COMPILE_DEFINITIONS "CURL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_source_files_properties`

```
  # applying to them.
  set_source_files_properties(memdebug.c curl_multibyte.c PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_target_properties`

```
  target_link_libraries(${LIB_OBJECT} PRIVATE ${CURL_LIBS})
  set_target_properties(${LIB_OBJECT} PROPERTIES
    POSITION_INDEPENDENT_CODE ON)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `shared`

```
# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
if(NOT DEFINED SHAR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sign`

```
          PRIVATE
          -O3 -Wno-sign-compare
          -fPIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `since`

```
  target_link_libraries(${LIB_STATIC} PRIVATE ${CURL_LIBS})
  # Remove the "lib" prefix since the library is already named "libcurl".
  set_target_pro...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `single`

```

# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `someone`

```
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `soname`

```
  if(CURL_LIBCURL_SOVERSION)
    transform_makefile_inc("Makefile.soname" "${CMAKE_CURRENT_BINARY_DIR}/Makefile.soname.cmake")
    include(${CMAKE_CUR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sources`

```
if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `soversion_default`

```
    CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
    set(soversion_default TRUE)
  else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `special`

```
  add_library(
    curlu # special libcurlu library just for unittests
    STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `static`

```
# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `statically`

```
# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `suffix`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `supported`

```
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `symbol`

```
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to tell the linker which libcurl symb...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `symbols`

```
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to tell the linker which libcurl symb...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `systems`

```
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake
    # on those ancient systems.
    CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGET`

```
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    set_property(TARGET ${LIB_OBJECT} APPEND
      PROPERTY COMPILE_DEFINITIONS "CURL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TARGETS`

```
  if(BUILD_STATIC_LIBS)
    install(TARGETS ${LIB_STATIC}
      EXPORT ${TARGETS_EXPORT_NAME}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TARGETS_EXPORT_NAME`

```
    install(TARGETS ${LIB_STATIC}
      EXPORT ${TARGETS_EXPORT_NAME}
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TARGET_OBJECTS`

```

  set(LIB_SOURCE $<TARGET_OBJECTS:${LIB_OBJECT}>)
else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TRUE`

```
    set_target_properties(${LIB_OBJECT} PROPERTIES
      INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE
      INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO T...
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
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_compile_definitions`

```
  )
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_compile_options`

```
  add_library(${LIB_STATIC} STATIC ${LIB_SOURCE})
  target_compile_options(
          ${LIB_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```

  target_include_directories(${LIB_OBJECT} INTERFACE
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tell`

```
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to tell the linker which libcurl symb...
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
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
  set_source_files_properties(memdebug.c curl_mul...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `there`

```
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to tell the linker which libcurl symb...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `these`

```
if(ENABLE_CURLDEBUG)
  # We must compile these sources separately to avoid memdebug.h redefinitions
  # applying to them.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `those`

```
    # up to v3.x and ELF from v3.x. I cannot imagine someone running CMake
    # on those ancient systems.
    CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `time`

```
  # and static and there is a way to tell the linker which libcurl symbols it
  # should export (vs. marking these symbols exportable at compile-time)...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `transform_makefile_inc`

```

transform_makefile_inc("Makefile.inc" "${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake")
include(${CMAKE_CURRENT_BINARY_DIR}/Makefile.inc.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `typically`

```
# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `UNITTESTS`

```
  )
  target_compile_definitions(curlu PUBLIC UNITTESTS CURL_STATICLIB)
  target_link_libraries(curlu PRIVATE ${CURL_LIBS})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `USE_ARES`

```
include_directories(${CMAKE_CURRENT_BINARY_DIR})
if(USE_ARES)
  include_directories(${CARES_INCLUDE_DIR})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unit`

```
  add_library(
    curlu # special libcurlu library just for unittests
    STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `units`

```
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in other units.
     ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unittests`

```
  add_library(
    curlu # special libcurlu library just for unittests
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

### `using`

```
    # Except with symbol hiding disabled or debug mode enabled, when we export
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    se...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `VERSION`

```

  if(CMAKE_DLL_NAME_WITH_SOVERSION OR
    CYGWIN OR
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSIONADD`

```
    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSIONCHANGE`

```

    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSIONDEL`

```

    math(EXPR CMAKESONAME "${VERSIONCHANGE} - ${VERSIONDEL}")
    set(CMAKEVERSION "${CMAKESONAME}.${VERSIONDEL}.${VERSIONADD}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `via`

```
    # Define CURL_STATICLIB always, to disable __declspec(dllexport) for
    # exported libcurl symbols. We handle exports via libcurl.def instead.
  ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WIN32`

```
# the statically linked "libcurl.lib" (typically with MSVC)
if(WIN32 AND
   NOT IMPORT_LIB_SUFFIX AND
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Whether`

```

# Whether to do a single compilation pass for libcurl sources and reuse these
# objects to generate both static and shared target.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wno`

```
          PRIVATE
          -O3 -Wno-sign-compare
          -fPIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `want`

```

# we want it to be called libcurl on all platforms
if(BUILD_STATIC_LIBS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `was`

```
    CMAKE_SYSTEM_NAME STREQUAL "GNU/kFreeBSD" OR
    # FreeBSD comes with the a.out and ELF flavours but a.out was supported
    # up to v3.x and ELF ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `way`

```
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to tell the linker which libcurl symb...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `when`

```
    # exported libcurl symbols. We handle exports via libcurl.def instead.
    # Except with symbol hiding disabled or debug mode enabled, when we exp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `where`

```
if(NOT DEFINED SHARE_LIB_OBJECT)
  # Enable it by default on platforms where PIC is the default for both shared
  # and static and there is a way to t...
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

### `windows`

```
      # For Cygwin always compile dllmain.c as a separate unit since it
      # includes windows.h, which should not be included in other units.
     ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `with`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `without`

```
    # Except with symbol hiding disabled or debug mode enabled, when we export
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    se...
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


## _

### `_all_`

```
    # Except with symbol hiding disabled or debug mode enabled, when we export
    # _all_ symbols from libcurl DLL, without using libcurl.def.
    se...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `_imp`

```

# Add "_imp" as a suffix before the extension to avoid conflicting with
# the statically linked "libcurl.lib" (typically with MSVC)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
