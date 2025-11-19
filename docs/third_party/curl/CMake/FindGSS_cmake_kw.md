# Keywords Index: FindGSS.cmake

**Source:** `third_party/curl/CMake/FindGSS.cmake`
**Total Keywords:** 280

---


## A

### `AMD64`

```
        if(CMAKE_SIZEOF_VOID_P EQUAL 8)
          list(APPEND _GSS_LIBDIR_SUFFIXES "lib/AMD64")
          if(GSS_FLAVOUR STREQUAL "MIT")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `AND`

```
# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
  if(UNIX)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `ANY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `APPEND`

```
    pkg_search_module(_GSS_PKG ${_MIT_MODNAME} ${_HEIMDAL_MODNAME})
    list(APPEND _GSS_ROOT_HINTS "${_GSS_PKG_PREFIX}")
  elseif(WIN32)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Additional`

```
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional linker flags
#  GSS_COMPILER_FLAGS - Additional co...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Application`

```
    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
      set(HEIMDAL_MANIFEST_FILE "Heimdal.Application.amd64.manifest")
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `add`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `advertised`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `also`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `amd64`

```
    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
      set(HEIMDAL_MANIFEST_FILE "Heimdal.Application.amd64.manifest")
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `and`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `anything`

```
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include director...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `approach`

```

if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `are`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `autotools`

```
    else()
      # I'm not convinced if this is the right way but this is what autotools do at the moment
      find_path(_GSS_INCLUDE_DIR
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `available`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## B

### `Blah`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # this script gives us libraries and link directories. Blah. We have to deal with it.
      ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `basis`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `better`

```

  # if not found in user-supplied directories, maybe system knows better
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `bin`

```
    PATH_SUFFIXES
      bin
    NO_CMAKE_PATH
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `but`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## C

### `CACHE`

```
  elseif(NOT GSS_VERSION AND GSS_FLAVOUR STREQUAL "MIT")
    get_filename_component(_MIT_VERSION "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos\\SDK\\C...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CFLAGS`

```
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--cflags" "gssapi"
      OUTPUT_VARIABLE _GSS_CFLAGS
      RESULT_VARIABLE _GSS_CONFIGURE_FAILED
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CMAKE_REQUIRED_DEFINITIONS`

```
        # prevent compiling the header - just check if we can include it
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
        check_i...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CMAKE_REQUIRED_INCLUDES`

```
    if(_GSS_INCLUDE_DIR) #jay, we've found something
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
      check_include_files( "gssapi/gssap...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CMAKE_SIZEOF_VOID_P`

```
      if(WIN32)
        if(CMAKE_SIZEOF_VOID_P EQUAL 8)
          list(APPEND _GSS_LIBDIR_SUFFIXES "lib/AMD64")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `COMMAND`

```
    execute_process(
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--cflags" "gssapi"
      OUTPUT_VARIABLE _GSS_CFLAGS
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `COPYING`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CheckIncludeFile`

```

include(CheckIncludeFile)
include(CheckIncludeFiles)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CheckIncludeFiles`

```
include(CheckIncludeFile)
include(CheckIncludeFiles)
include(CheckTypeSize)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CheckTypeSize`

```
include(CheckIncludeFiles)
include(CheckTypeSize)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Copyright`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Could`

```
  FAIL_MESSAGE
    "Could NOT find GSS, try to set the path to GSS root folder in the system variable GSS_ROOT_DIR"
)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `CurrentVersion`

```
  elseif(NOT GSS_VERSION AND GSS_FLAVOUR STREQUAL "MIT")
    get_filename_component(_MIT_VERSION "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos\\SDK\\C...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `can`

```
      else()
        # prevent compiling the header - just check if we can include it
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `care`

```

    # older versions may not have the "--version" parameter. In this case we just don't care.
    if(_GSS_CONFIGURE_FAILED)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `case`

```
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#                In case the library is found but no version i...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `cflags`

```
    execute_process(
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--cflags" "gssapi"
      OUTPUT_VARIABLE _GSS_CFLAGS
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `check`

```
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
      check_include_files( "gssapi/gssapi_generic.h;gssapi/gssapi_krb5.h" _GSS_HAVE_MIT_HEADE...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `check_include_file`

```
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
      check_include_files( "gssapi/gssapi_generic.h;gssapi/gssapi_krb5.h" _GSS_HAVE_MIT_HEADE...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `check_include_files`

```
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
      check_include_files( "gssapi/gssapi_generic.h;gssapi/gssapi_krb5.h" _GSS_HAVE_MIT_HEADE...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `checked`

```
      else()
        list(APPEND _GSS_LIBDIR_SUFFIXES "lib;lib64") # those suffixes are not checked for HINTS
        if(GSS_FLAVOUR STREQUAL "MIT")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `compiler`

```
#  GSS_LINKER_FLAGS - Additional linker flags
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `compiling`

```
      else()
        # prevent compiling the header - just check if we can include it
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `config`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `convinced`

```
    else()
      # I'm not convinced if this is the right way but this is what autotools do at the moment
      find_path(_GSS_INCLUDE_DIR
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `copies`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `copy`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `copyright`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `curl`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## D

### `D__ROKEN_H__`

```
        # prevent compiling the header - just check if we can include it
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
        check_i...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Directories`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `daniel`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `deal`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # this script gives us libraries and link directories. Blah. We have to deal with it.
      ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `define`

```
# - Try to find the GSS Kerberos library
# Once done this will define
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `described`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `didn`

```

# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `dir`

```
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to u...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `directories`

```

  # if not found in user-supplied directories, maybe system knows better
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `directory`

```
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to u...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `distribute`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `distributed`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `distribution`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `docs`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `doesn`

```

  else() # either there is no config script or we are on a platform that doesn't provide one (Windows?)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `don`

```
# - Try to find the GSS Kerberos library
# Once done this will define
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `done`

```
# - Try to find the GSS Kerberos library
# Once done this will define
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## E

### `ENV`

```
  "${GSS_ROOT_DIR}"
  "$ENV{GSS_ROOT_DIR}"
)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `EQUAL`

```
      if(WIN32)
        if(CMAKE_SIZEOF_VOID_P EQUAL 8)
          list(APPEND _GSS_LIBDIR_SUFFIXES "lib/AMD64")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `EXISTS`

```

    if(EXISTS "${GSS_INCLUDE_DIR}/${HEIMDAL_MANIFEST_FILE}")
      file(STRINGS "${GSS_INCLUDE_DIR}/${HEIMDAL_MANIFEST_FILE}" heimdal_version_str
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `either`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `else`

```
    list(APPEND _GSS_ROOT_HINTS "${_GSS_PKG_PREFIX}")
  elseif(WIN32)
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;In...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `elseif`

```
    list(APPEND _GSS_ROOT_HINTS "${_GSS_PKG_PREFIX}")
  elseif(WIN32)
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;In...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `endforeach`

```
        endif()
      endforeach()
    endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `endif`

```
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;InstallDir]")
  endif()
endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `execute_process`

```
  if(_GSS_CONFIGURE_SCRIPT)
    execute_process(
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--cflags" "gssapi"
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `express`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## F

### `FAIL_MESSAGE`

```
    GSS_VERSION
  FAIL_MESSAGE
    "Could NOT find GSS, try to set the path to GSS root folder in the system variable GSS_ROOT_DIR"
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `FindPackageHandleStandardArgs`

```

include(FindPackageHandleStandardArgs)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `file`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `find`

```
###########################################################################
# - Try to find the GSS Kerberos library
# Once done this will define
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `find_file`

```
if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
    NAMES
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `find_library`

```

      find_library(_GSS_LIBRARIES
        NAMES
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `find_package`

```
  if(UNIX)
    find_package(PkgConfig QUIET)
    pkg_search_module(_GSS_PKG ${_MIT_MODNAME} ${_HEIMDAL_MODNAME})
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `find_package_handle_standard_args`

```

find_package_handle_standard_args(GSS
  REQUIRED_VARS
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `find_path`

```

    find_path(_GSS_INCLUDE_DIR
      NAMES
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `flags`

```
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional linker flags
#  GSS_COMPILER_FLAGS - Additional co...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `folder`

```
  FAIL_MESSAGE
    "Could NOT find GSS, try to set the path to GSS root folder in the system variable GSS_ROOT_DIR"
)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `for`

```

      foreach(_flag ${_GSS_CFLAGS})
        if(_flag MATCHES "^-I.*")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `foreach`

```

      foreach(_flag ${_GSS_CFLAGS})
        if(_flag MATCHES "^-I.*")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `found`

```
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include director...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `from`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `furnished`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## G

### `GSS`

```
###########################################################################
# - Try to find the GSS Kerberos library
# Once done this will define
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_COMPILER_FLAGS`

```
#  GSS_LINKER_FLAGS - Additional linker flags
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_FLAVOUR`

```
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include director...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_FOUND`

```
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_INCLUDE_DIR`

```
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to u...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_LIBRARIES`

```
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_LINKER_FLAGS`

```
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional linker flags
#  GSS_COMPILER_FLAGS - Additional co...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_LINK_DIRECTORIES`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_ROOT_DIR`

```
#
#  GSS_ROOT_DIR - Set this variable to the root installation of GSS
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `GSS_VERSION`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `get_filename_component`

```
      set(_GSS_LIBDIR_HINTS ${_GSS_ROOT_HINTS})
      get_filename_component(_GSS_CALCULATED_POTENTIAL_ROOT "${_GSS_INCLUDE_DIR}" PATH)
      list(APP...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `given`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple directories are given
      string(STRIP "${...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `gives`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # this script gives us libraries and link directories. Blah. We have to deal with it.
      ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `gssapi`

```

set(_MIT_MODNAME mit-krb5-gssapi)
set(_HEIMDAL_MODNAME heimdal-gssapi)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `gssapi32`

```
          if(GSS_FLAVOUR STREQUAL "MIT")
            set(_GSS_LIBNAME "gssapi32")
          else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `gssapi64`

```
          if(GSS_FLAVOUR STREQUAL "MIT")
            set(_GSS_LIBNAME "gssapi64")
          else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `gssapi_generic`

```
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
      check_include_files( "gssapi/gssapi_generic.h;gssapi/gssapi_krb5.h" _GSS_HAVE_MIT_HEADE...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `gssapi_krb5`

```
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
      check_include_files( "gssapi/gssapi_generic.h;gssapi/gssapi_krb5.h" _GSS_HAVE_MIT_HEADE...
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## H

### `HEIMDAL_MANIFEST_FILE`

```
    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
      set(HEIMDAL_MANIFEST_FILE "Heimdal.Application.amd64.manifest")
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `HINTS`

```

set(_GSS_ROOT_HINTS
  "${GSS_ROOT_DIR}"
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `HKEY_LOCAL_MACHINE`

```
  elseif(WIN32)
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;InstallDir]")
  endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Heimdal`

```
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `has`

```
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `have`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `haxx`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `header`

```
      else()
        # prevent compiling the header - just check if we can include it
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `headers`

```

    # if we have headers, check if we can link libraries
    if(GSS_FLAVOUR)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `heimdal`

```
set(_MIT_MODNAME mit-krb5-gssapi)
set(_HEIMDAL_MODNAME heimdal-gssapi)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `heimdal_version_str`

```
    if(EXISTS "${GSS_INCLUDE_DIR}/${HEIMDAL_MANIFEST_FILE}")
      file(STRINGS "${GSS_INCLUDE_DIR}/${HEIMDAL_MANIFEST_FILE}" heimdal_version_str
    ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `html`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `https`

```
# you should have received as part of this distribution. The terms
# are also available at https://curl.se/docs/copyright.html.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## I

### `Identifier`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `InstallDir`

```
  elseif(WIN32)
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;InstallDir]")
  endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `i386`

```
        else()
          list(APPEND _GSS_LIBDIR_SUFFIXES "lib/i386")
          if(GSS_FLAVOUR STREQUAL "MIT")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `implied`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `inc`

```
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to u...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `include`

```
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to u...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `info`

```
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#                In case the library is found but no version i...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `installation`

```
#
#  GSS_ROOT_DIR - Set this variable to the root installation of GSS
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## J

### `jay`

```

    if(_GSS_INCLUDE_DIR) #jay, we've found something
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `just`

```

    # older versions may not have the "--version" parameter. In this case we just don't care.
    if(_GSS_CONFIGURE_FAILED)
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## K

### `KIND`

```
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Kerberos`

```
###########################################################################
# - Try to find the GSS Kerberos library
# Once done this will define
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `knows`

```

  # if not found in user-supplied directories, maybe system knows better
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `krb5`

```

set(_MIT_MODNAME mit-krb5-gssapi)
set(_HEIMDAL_MODNAME heimdal-gssapi)
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## L

### `LDFLAGS`

```
    )
    message(STATUS "LDFLAGS: ${_GSS_LIB_FLAGS}")

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Let`

```

if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `License`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `lib`

```
###########################################################################
# - Try to find the GSS Kerberos library
# Once done this will define
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `lib64`

```
      else()
        list(APPEND _GSS_LIBDIR_SUFFIXES "lib;lib64") # those suffixes are not checked for HINTS
        if(GSS_FLAVOUR STREQUAL "MIT")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `libgssapi`

```
          else()
            set(_GSS_LIBNAME "libgssapi")
          endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `libraries`

```
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `library`

```
###########################################################################
# - Try to find the GSS Kerberos library
# Once done this will define
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `libs`

```
    execute_process(
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--libs" "gssapi"
      OUTPUT_VARIABLE _GSS_LIB_FLAGS
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `licensed`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `link`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `linker`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `list`

```
    pkg_search_module(_GSS_PKG ${_MIT_MODNAME} ${_HEIMDAL_MODNAME})
    list(APPEND _GSS_ROOT_HINTS "${_GSS_PKG_PREFIX}")
  elseif(WIN32)
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## M

### `MATCH`

```
      foreach(_flag ${_GSS_CFLAGS})
        if(_flag MATCHES "^-I.*")
          string(REGEX REPLACE "^-I" "" _val "${_flag}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `MATCHES`

```
      foreach(_flag ${_GSS_CFLAGS})
        if(_flag MATCHES "^-I.*")
          string(REGEX REPLACE "^-I" "" _val "${_flag}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `MIT`

```
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
#  GSS_INCLUDE_DIR - the Heimdal include director...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `manifest`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `mark_as_advanced`

```

mark_as_advanced(GSS_INCLUDE_DIR GSS_LIBRARIES)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `matter`

```
    if(_GSS_CONFIGURE_FAILED)
      set(GSS_FLAVOUR "Heimdal") # most probably, shouldn't really matter
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `may`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `maybe`

```

  # if not found in user-supplied directories, maybe system knows better
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `means`

```
    message(STATUS "CFLAGS: ${_GSS_CFLAGS}")
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `merge`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `message`

```
      )
    message(STATUS "CFLAGS: ${_GSS_CFLAGS}")
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `mit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `modify`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `moment`

```
    else()
      # I'm not convinced if this is the right way but this is what autotools do at the moment
      find_path(_GSS_INCLUDE_DIR
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `more`

```

if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `most`

```
    if(_GSS_CONFIGURE_FAILED)
      set(GSS_FLAVOUR "Heimdal") # most probably, shouldn't really matter
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `multiple`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple directories are given
      string(STRIP "${...
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## N

### `NAME`

```

set(_MIT_MODNAME mit-krb5-gssapi)
set(_HEIMDAL_MODNAME heimdal-gssapi)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `NAMES`

```
  find_file(_GSS_CONFIGURE_SCRIPT
    NAMES
      "krb5-config"
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `NOT`

```
# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
  if(UNIX)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `NO_CMAKE_ENVIRONMENT_PATH`

```
    NO_CMAKE_PATH
    NO_CMAKE_ENVIRONMENT_PATH
  )
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `NO_CMAKE_PATH`

```
      bin
    NO_CMAKE_PATH
    NO_CMAKE_ENVIRONMENT_PATH
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `needed`

```
#  GSS_INCLUDE_DIR - the Heimdal include directory
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `not`

```

if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## O

### `OUTPUT_STRIP_TRAILING_WHITESPACE`

```
      RESULT_VARIABLE _GSS_CONFIGURE_FAILED
      OUTPUT_STRIP_TRAILING_WHITESPACE
      )
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `OUTPUT_VARIABLE`

```
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--cflags" "gssapi"
      OUTPUT_VARIABLE _GSS_CFLAGS
      RESULT_VARIABLE _GSS_CONFIGURE_FAILED
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Once`

```
# - Try to find the GSS Kerberos library
# Once done this will define
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Only`

```
#
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `odd`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple directories are given
      string(STRIP "${...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `older`

```

    # older versions may not have the "--version" parameter. In this case we just don't care.
    if(_GSS_CONFIGURE_FAILED)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `one`

```
# - Try to find the GSS Kerberos library
# Once done this will define
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `opt`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## P

### `PATH`

```
      ${_GSS_ROOT_HINTS}
    PATH_SUFFIXES
      bin
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `PATH_SUFFIXES`

```
      ${_GSS_ROOT_HINTS}
    PATH_SUFFIXES
      bin
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `PkgConfig`

```
  if(UNIX)
    find_package(PkgConfig QUIET)
    pkg_search_module(_GSS_PKG ${_MIT_MODNAME} ${_HEIMDAL_MODNAME})
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Project`

```
#                                  _   _ ____  _
#  Project                     ___| | | |  _ \| |
#                             / __| | | | |_) | |
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `parameter`

```

    # older versions may not have the "--version" parameter. In this case we just don't care.
    if(_GSS_CONFIGURE_FAILED)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `part`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `path`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `permit`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `persons`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `pkg`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `pkg_search_module`

```
    find_package(PkgConfig QUIET)
    pkg_search_module(_GSS_PKG ${_MIT_MODNAME} ${_HEIMDAL_MODNAME})
    list(APPEND _GSS_ROOT_HINTS "${_GSS_PKG_PREF...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `platform`

```

  else() # either there is no config script or we are on a platform that doesn't provide one (Windows?)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `prevent`

```
      else()
        # prevent compiling the header - just check if we can include it
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `probably`

```
    if(_GSS_CONFIGURE_FAILED)
      set(GSS_FLAVOUR "Heimdal") # most probably, shouldn't really matter
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `provide`

```

  else() # either there is no config script or we are on a platform that doesn't provide one (Windows?)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `publish`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## Q

### `QUIET`

```
  if(UNIX)
    find_package(PkgConfig QUIET)
    pkg_search_module(_GSS_PKG ${_MIT_MODNAME} ${_HEIMDAL_MODNAME})
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## R

### `REGEX`

```
      string(STRIP "${_GSS_CFLAGS}" _GSS_CFLAGS)
      string(REGEX REPLACE " +-I" ";" _GSS_CFLAGS "${_GSS_CFLAGS}")
      string(REGEX REPLACE " +-([...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `REMOVE_ITEM`

```
        endif()
        list(REMOVE_ITEM CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
      endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `REPLACE`

```
      string(STRIP "${_GSS_CFLAGS}" _GSS_CFLAGS)
      string(REGEX REPLACE " +-I" ";" _GSS_CFLAGS "${_GSS_CFLAGS}")
      string(REGEX REPLACE " +-([...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `REQUIRED_VARS`

```

set(_GSS_REQUIRED_VARS GSS_LIBRARIES GSS_FLAVOUR)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `RESULT_VARIABLE`

```
      OUTPUT_VARIABLE _GSS_CFLAGS
      RESULT_VARIABLE _GSS_CONFIGURE_FAILED
      OUTPUT_STRIP_TRAILING_WHITESPACE
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Read`

```
#
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `read`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `really`

```
    if(_GSS_CONFIGURE_FAILED)
      set(GSS_FLAVOUR "Heimdal") # most probably, shouldn't really matter
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `received`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `right`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `roken`

```
        list(APPEND CMAKE_REQUIRED_DEFINITIONS -D__ROKEN_H__)
        check_include_file( "roken.h" _GSS_HAVE_ROKEN_H)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `root`

```
#
#  GSS_ROOT_DIR - Set this variable to the root installation of GSS
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## S

### `SDK`

```
  elseif(NOT GSS_VERSION AND GSS_FLAVOUR STREQUAL "MIT")
    get_filename_component(_MIT_VERSION "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos\\SDK\\C...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `SOFTWARE`

```
  elseif(WIN32)
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;InstallDir]")
  endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `SPDX`

```
#
# SPDX-License-Identifier: curl
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `STATUS`

```
      )
    message(STATUS "CFLAGS: ${_GSS_CFLAGS}")
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `STREQUAL`

```
          list(APPEND _GSS_LIBDIR_SUFFIXES "lib/AMD64")
          if(GSS_FLAVOUR STREQUAL "MIT")
            set(_GSS_LIBNAME "gssapi64")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `STRINGS`

```
    if(EXISTS "${GSS_INCLUDE_DIR}/${HEIMDAL_MANIFEST_FILE}")
      file(STRINGS "${GSS_INCLUDE_DIR}/${HEIMDAL_MANIFEST_FILE}" heimdal_version_str
    ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `STRIP`

```
      RESULT_VARIABLE _GSS_CONFIGURE_FAILED
      OUTPUT_STRIP_TRAILING_WHITESPACE
      )
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Set`

```
#
#  GSS_ROOT_DIR - Set this variable to the root installation of GSS
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Software`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Stenberg`

```
#
# Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `script`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # this script gives us libraries and link directories. Blah. We have to deal with it.
      ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `search`

```
#  GSS_LIBRARIES - The libraries needed to use GSS
#  GSS_LINK_DIRECTORIES - Directories to add to linker search path
#  GSS_LINKER_FLAGS - Additional...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `sell`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `set`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `should`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `shouldn`

```
    if(_GSS_CONFIGURE_FAILED)
      set(GSS_FLAVOUR "Heimdal") # most probably, shouldn't really matter
    else()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `software`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `something`

```

    if(_GSS_INCLUDE_DIR) #jay, we've found something
      set(CMAKE_REQUIRED_INCLUDES "${_GSS_INCLUDE_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `specify`

```

# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `string`

```
      # should also work in an odd case when multiple directories are given
      string(STRIP "${_GSS_CFLAGS}" _GSS_CFLAGS)
      string(REGEX REPLAC...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `success`

```
    message(STATUS "CFLAGS: ${_GSS_CFLAGS}")
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `suffixes`

```
      else()
        list(APPEND _GSS_LIBDIR_SUFFIXES "lib;lib64") # those suffixes are not checked for HINTS
        if(GSS_FLAVOUR STREQUAL "MIT")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `supplied`

```

  # if not found in user-supplied directories, maybe system knows better
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `system`

```
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
#  GSS_FLAVOUR - "MIT" or "Heimdal" if anything found.
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## T

### `The`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `This`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Try`

```
###########################################################################
# - Try to find the GSS Kerberos library
# Once done this will define
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `take`

```

if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `terms`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `that`

```

  else() # either there is no config script or we are on a platform that doesn't provide one (Windows?)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `the`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `there`

```

  else() # either there is no config script or we are on a platform that doesn't provide one (Windows?)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `this`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `those`

```
      else()
        list(APPEND _GSS_LIBDIR_SUFFIXES "lib;lib64") # those suffixes are not checked for HINTS
        if(GSS_FLAVOUR STREQUAL "MIT")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `traditional`

```

if(NOT _GSS_FOUND) #not found by pkg-config. Let's take more traditional approach.
  find_file(_GSS_CONFIGURE_SCRIPT
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `try`

```

# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## U

### `UNIX`

```
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
  if(UNIX)
    find_package(PkgConfig QUIET)
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Unknown`

```
    if(NOT GSS_VERSION)
      set(GSS_VERSION "Heimdal Unknown")
    endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `under`

```
# copies of the Software, and permit persons to whom the Software is
# furnished to do so, under the terms of the COPYING file.
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `unknown`

```
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#                In case the library is found but no version i...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `use`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `user`

```

# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `using`

```

# try to find library using system pkg-config if user didn't specify root dir
if(NOT GSS_ROOT_DIR AND NOT "$ENV{GSS_ROOT_DIR}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## V

### `VERSION_VAR`

```
    ${_GSS_REQUIRED_VARS}
  VERSION_VAR
    GSS_VERSION
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `VersionString`

```
  elseif(NOT GSS_VERSION AND GSS_FLAVOUR STREQUAL "MIT")
    get_filename_component(_MIT_VERSION "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos\\SDK\\C...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `variable`

```
#
#  GSS_ROOT_DIR - Set this variable to the root installation of GSS
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `variables`

```
#
# Read-Only variables:
#  GSS_FOUND - system has the Heimdal library
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `vendor`

```
    execute_process(
      COMMAND ${_GSS_CONFIGURE_SCRIPT} "--vendor"
      OUTPUT_VARIABLE _GSS_VENDOR
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `version`

```
#  GSS_COMPILER_FLAGS - Additional compiler flags
#  GSS_VERSION - This is set to version advertised by pkg-config or read from manifest.
#           ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `versions`

```

    # older versions may not have the "--version" parameter. In this case we just don't care.
    if(_GSS_CONFIGURE_FAILED)
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## W

### `WARRANTY`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `WIN32`

```
    list(APPEND _GSS_ROOT_HINTS "${_GSS_PKG_PREFIX}")
  elseif(WIN32)
    list(APPEND _GSS_ROOT_HINTS "[HKEY_LOCAL_MACHINE\\SOFTWARE\\MIT\\Kerberos;In...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `WITHOUT`

```
#
# This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
# KIND, either express or implied.
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `Windows`

```

  else() # either there is no config script or we are on a platform that doesn't provide one (Windows?)

```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `way`

```
    else()
      # I'm not convinced if this is the right way but this is what autotools do at the moment
      find_path(_GSS_INCLUDE_DIR
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `what`

```
    else()
      # I'm not convinced if this is the right way but this is what autotools do at the moment
      find_path(_GSS_INCLUDE_DIR
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `when`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple directories are given
      string(STRIP "${...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `which`

```
#
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `whom`

```
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
# furn...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `will`

```
# - Try to find the GSS Kerberos library
# Once done this will define
#
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `with`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # this script gives us libraries and link directories. Blah. We have to deal with it.
      ...
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `work`

```
    if(NOT _GSS_CONFIGURE_FAILED) # 0 means success
      # should also work in an odd case when multiple directories are given
      string(STRIP "${...
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## X

### `x86`

```
    else()
      set(HEIMDAL_MANIFEST_FILE "Heimdal.Application.x86.manifest")
    endif()
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## Y

### `You`

```
#
# You may opt to use, copy, modify, merge, publish, distribute and/or sell
# copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `you`

```
# This software is licensed as described in the file COPYING, which
# you should have received as part of this distribution. The terms
# are also avai...
```

[↑ Back to docs](FindGSS_cmake_docs.md)


## _

### `_flag`

```

      foreach(_flag ${_GSS_CFLAGS})
        if(_flag MATCHES "^-I.*")
```

[↑ Back to docs](FindGSS_cmake_docs.md)

### `_val`

```
        if(_flag MATCHES "^-I.*")
          string(REGEX REPLACE "^-I" "" _val "${_flag}")
          list(APPEND _GSS_INCLUDE_DIR "${_val}")
```

[↑ Back to docs](FindGSS_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
