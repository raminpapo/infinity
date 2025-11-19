# Keywords Index: CMakeLists.txt

**Source:** `third_party/curlpp/CMakeLists.txt`
**Total Keywords:** 203

---


## A

### `ARCHIVE`

```
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `All`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add`

```
        # since entreprise distribution tends to have 2.8 version.
        add_compile_options(-std=c++11)
    else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_compile_options`

```
        # since entreprise distribution tends to have 2.8 version.
        add_compile_options(-std=c++11)
    else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```
file(GLOB_RECURSE SourceFileList "${CMAKE_CURRENT_SOURCE_DIR}/src/*")
add_library(${PROJECT_NAME} SHARED ${HeaderFileList} ${SourceFileList})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_subdirectory`

```
# extra (pkg-config-related files)
#add_subdirectory(extras)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `and`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `anyway`

```
# This conflicts with the "curlpp.lib" import library corresponding to "curlpp.dll",
# so we add a "lib" prefix (which is default on other platforms a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `been`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `build`

```
# Conan.io integration
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
    include(${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `building`

```

# If building on windows, install path will be in build/winbuild
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `but`

```
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
        add_com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_CURRENT_SOURCE_DIR`

```
# Conan.io integration
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
    include(${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_EXTENSIONS`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_STANDARD`

```
    # c++ 11 support from cmake 3.4 or newer
    set(CMAKE_CXX_STANDARD 11) # C++11...
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_STANDARD_REQUIRED`

```
    set(CMAKE_CXX_STANDARD 11) # C++11...
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_BINDIR`

```
install(TARGETS ${PROJECT_NAME} ${PROJECT_NAME}_static
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_INCLUDEDIR`

```
# install headers
install(DIRECTORY include/utilspp/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/utilspp")
install(DIRECTORY include/curlpp/ DESTINATION ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_LIBDIR`

```
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MACOSX_RPATH`

```
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
    set(CMAKE_MACOSX_RPATH TRUE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MAJOR_VERSION`

```
  else()
    if (${CMAKE_MAJOR_VERSION}.${CMAKE_MINOR_VERSION} VERSION_LESS 3.1)
        cmake_minimum_required(VERSION 2.8)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_MINOR_VERSION`

```
  else()
    if (${CMAKE_MAJOR_VERSION}.${CMAKE_MINOR_VERSION} VERSION_LESS 3.1)
        cmake_minimum_required(VERSION 2.8)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```
add_library(${PROJECT_NAME}_static STATIC ${HeaderFileList} ${SourceFileList})
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURC...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS`

```
if(WIN32)
    # cmake 3.4 is required for CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS
    cmake_minimum_required(VERSION 3.4)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMP0042`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMake`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMake_FAQ`

```
#
#  (solution taken from https://cmake.org/Wiki/CMake_FAQ#How_do_I_make_my_shared_and_static_libraries_have_the_same_root_name.2C_but_different_suffi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMake_RPATH_handling`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONAN_LIBS`

```
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES PREFIX "lib")
#target_link_libraries(${PROJECT_NAME}_static ${CURL_LIBRARIES} ${CONAN_LIBS})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_FOUND`

```
#
#if(CURL_FOUND)
#  message(STATUS "Found CURL version: ${CURL_VERSION_STRING}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_INCLUDE_DIRS`

```
#  message(STATUS "Found CURL version: ${CURL_VERSION_STRING}")
#  message(STATUS "Using CURL include dir(s): ${CURL_INCLUDE_DIRS}")
#  message(STATUS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_LIBRARIES`

```
#  message(STATUS "Using CURL include dir(s): ${CURL_INCLUDE_DIRS}")
#  message(STATUS "Using CURL lib(s): ${CURL_LIBRARIES}")
#else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CURL_VERSION_STRING`

```
#if(CURL_FOUND)
#  message(STATUS "Found CURL version: ${CURL_VERSION_STRING}")
#  message(STATUS "Using CURL include dir(s): ${CURL_INCLUDE_DIRS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Conan`

```

# Conan.io integration
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Could`

```
#else()
#  message(FATAL_ERROR "Could not find CURL")
#endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_minimum_required`

```
    # cmake 3.4 is required for CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS
    cmake_minimum_required(VERSION 3.4)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_policy`

```
if(POLICY CMP0042)
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
    set(CMAKE_MACOSX_RPATH TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compiler`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conan_basic_setup`

```
    include(${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
    conan_basic_setup()
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conanbuildinfo`

```
# Conan.io integration
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
    include(${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `config`

```

# extra (pkg-config-related files)
#add_subdirectory(extras)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conflicts`

```
# Now the library target "curlpp_static" will be named "curlpp.lib" with MS tools.
# This conflicts with the "curlpp.lib" import library corresponding...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `corresponding`

```
# Now the library target "curlpp_static" will be named "curlpp.lib" with MS tools.
# This conflicts with the "curlpp.lib" import library corresponding...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curl`

```
project(curlpp) 

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp`

```
project(curlpp) 

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `curlpp_static`

```
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT_NAME ${PROJECT_NAME})
# Now the library target "curlpp_static" will be named "curlpp.li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DESTINATION`

```
# install headers
install(DIRECTORY include/utilspp/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/utilspp")
install(DIRECTORY include/curlpp/ DESTINATION ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DIRECTORY`

```
# install headers
install(DIRECTORY include/utilspp/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/utilspp")
install(DIRECTORY include/curlpp/ DESTINATION ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Define`

```
#########################################################################################
# Define Targets

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Documented`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `default`

```
# This conflicts with the "curlpp.lib" import library corresponding to "curlpp.dll",
# so we add a "lib" prefix (which is default on other platforms a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `define`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dependencies`

```
#########################################################################################
# Look for dependencies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `different`

```
# Make sure that on unix-platforms shared and static libraries have
# the same root name, but different suffixes.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dir`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `directories`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `distribution`

```
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
        add_com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dll`

```
# Now the library target "curlpp_static" will be named "curlpp.lib" with MS tools.
# This conflicts with the "curlpp.lib" import library corresponding...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `EXISTS`

```
# Conan.io integration
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
    include(${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `else`

```
    set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)
  else()
    if (${CMAKE_MAJOR_VERSION}.${CMAKE_MINOR_VERSION} VERSION_LESS 3.1)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
    set(CMAKE_MACOSX_RPATH TRUE)
endif()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `entreprise`

```
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
        add_com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `extensions`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `extra`

```

# extra (pkg-config-related files)
#add_subdirectory(extras)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `extras`

```
# extra (pkg-config-related files)
#add_subdirectory(extras)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FATAL_ERROR`

```
#else()
#  message(FATAL_ERROR "Could not find CURL")
#endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FindCURL`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Found`

```
#if(CURL_FOUND)
#  message(STATUS "Found CURL version: ${CURL_VERSION_STRING}")
#  message(STATUS "Using CURL include dir(s): ${CURL_INCLUDE_DIRS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```

# extra (pkg-config-related files)
#add_subdirectory(extras)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `files`

```

# extra (pkg-config-related files)
#add_subdirectory(extras)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find`

```
#include(FindCURL)
#find_package(CURL REQUIRED)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `find_package`

```
#include(FindCURL)
#find_package(CURL REQUIRED)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `following`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `found`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `from`

```

    # c++ 11 support from cmake 3.4 or newer
    set(CMAKE_CXX_STANDARD 11) # C++11...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GLOB_RECURSE`

```
# If building on windows, install path will be in build/winbuild
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
file(GLOB_R...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GNUInstallDirs`

```
# for unix platform, define install directories.
include(GNUInstallDirs)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generating`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gnu`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `HeaderFileList`

```
# If building on windows, install path will be in build/winbuild
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
file(GLOB_R...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `How_do_I_make_my_shared_and_static_libraries_have_the_same_root_name`

```
#
#  (solution taken from https://cmake.org/Wiki/CMake_FAQ#How_do_I_make_my_shared_and_static_libraries_have_the_same_root_name.2C_but_different_suffi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `have`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `headers`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `help`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `highlight`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `html`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `http`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `https`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `import`

```
# Now the library target "curlpp_static" will be named "curlpp.lib" with MS tools.
# This conflicts with the "curlpp.lib" import library corresponding...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```
# for unix platform, define install directories.
include(GNUInstallDirs)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include_directories`

```
# All following targets should search these directories for headers
include_directories( 
  ${CMAKE_CURRENT_SOURCE_DIR}/include
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `install`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `integration`

```

# Conan.io integration
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/conanbuildinfo.cmake)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## K

### `keep`

```
        #
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `LIBRARY`

```
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Look`

```
#########################################################################################
# Look for dependencies

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Looking`

```

#message(STATUS "Looking for CURL")
#include(FindCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib`

```
#  message(STATUS "Using CURL include dir(s): ${CURL_INCLUDE_DIRS}")
#  message(STATUS "Using CURL lib(s): ${CURL_LIBRARIES}")
#else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libcurl_static`

```

target_link_libraries(${PROJECT_NAME} libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libraries`

```

target_link_libraries(${PROJECT_NAME} libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `library`

```
file(GLOB_RECURSE SourceFileList "${CMAKE_CURRENT_SOURCE_DIR}/src/*")
add_library(${PROJECT_NAME} SHARED ${HeaderFileList} ${SourceFileList})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `like`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MACOSX_RPATH`

```
if(POLICY CMP0042)
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
    set(CMAKE_MACOSX_RPATH TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Mac_OS_X_and_the_RPATH`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Make`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Making`

```
# 
# Making shared and static libraries have the same root name, but different suffixes
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `message`

```

#message(STATUS "Looking for CURL")
#include(FindCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `module`

```

# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NEW`

```
if(POLICY CMP0042)
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
    set(CMAKE_MACOSX_RPATH TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Now`

```
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT_NAME ${PROJECT_NAME})
# Now the library target "curlpp_static" will be named "curlpp.li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `name`

```
# Make sure that on unix-platforms shared and static libraries have
# the same root name, but different suffixes.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `named`

```
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT_NAME ${PROJECT_NAME})
# Now the library target "curlpp_static" will be named "curlpp.li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `newer`

```

    # c++ 11 support from cmake 3.4 or newer
    set(CMAKE_CXX_STANDARD 11) # C++11...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `non`

```
        #
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `not`

```
#else()
#  message(FATAL_ERROR "Could not find CURL")
#endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `OFF`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OSX`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OUTPUT_NAME`

```
# Making shared and static libraries have the same root name, but different suffixes
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT_NA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `org`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `other`

```
# This conflicts with the "curlpp.lib" import library corresponding to "curlpp.dll",
# so we add a "lib" prefix (which is default on other platforms a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `POLICY`

```
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PREFIX`

```
# so we add a "lib" prefix (which is default on other platforms anyway):
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES PREFIX "lib")
#target...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_NAME`

```
file(GLOB_RECURSE SourceFileList "${CMAKE_CURRENT_SOURCE_DIR}/src/*")
add_library(${PROJECT_NAME} SHARED ${HeaderFileList} ${SourceFileList})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```

set_target_properties(${PROJECT_NAME} PROPERTIES SOVERSION 1 VERSION 1.0.0)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
add_library(${PROJECT_NAME}_static STATIC ${HeaderFileList} ${SourceFileList})
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURC...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `path`

```

# If building on windows, install path will be in build/winbuild
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `per`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `pkg`

```

# extra (pkg-config-related files)
#add_subdirectory(extras)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `platform`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `platforms`

```
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURCE_DIR}/third_party/curl/include")
# Make sure that on unix-platforms shared and...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `policy`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `prefix`

```
# This conflicts with the "curlpp.lib" import library corresponding to "curlpp.dll",
# so we add a "lib" prefix (which is default on other platforms a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `project`

```
project(curlpp) 

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `REQUIRED`

```
    set(CMAKE_CXX_STANDARD 11) # C++11...
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RPATH`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RUNTIME`

```
install(TARGETS ${PROJECT_NAME} ${PROJECT_NAME}_static
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `recommendations`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `regarding`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `related`

```

# extra (pkg-config-related files)
#add_subdirectory(extras)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `required`

```
if(WIN32)
    # cmake 3.4 is required for CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS
    cmake_minimum_required(VERSION 3.4)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `response`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `root`

```
# Make sure that on unix-platforms shared and static libraries have
# the same root name, but different suffixes.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SET`

```
if(POLICY CMP0042)
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
    set(CMAKE_MACOSX_RPATH TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SET_TARGET_PROPERTIES`

```
# Making shared and static libraries have the same root name, but different suffixes
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT_NA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SHARED`

```
file(GLOB_RECURSE SourceFileList "${CMAKE_CURRENT_SOURCE_DIR}/src/*")
add_library(${PROJECT_NAME} SHARED ${HeaderFileList} ${SourceFileList})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SOVERSION`

```

set_target_properties(${PROJECT_NAME} PROPERTIES SOVERSION 1 VERSION 1.0.0)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATIC`

```

add_library(${PROJECT_NAME}_static STATIC ${HeaderFileList} ${SourceFileList})
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOUR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATUS`

```

#message(STATUS "Looking for CURL")
#include(FindCURL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Seems`

```
# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SourceFileList`

```
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
file(GLOB_RECURSE SourceFileList "${CMAKE_CURRENT_SOURCE_DIR}/src/*")
add_li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `same`

```
# Make sure that on unix-platforms shared and static libraries have
# the same root name, but different suffixes.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `search`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `set_target_properties`

```

set_target_properties(${PROJECT_NAME} PROPERTIES SOVERSION 1 VERSION 1.0.0)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `settings`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `shared`

```
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURCE_DIR}/third_party/curl/include")
# Make sure that on unix-platforms shared and...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `should`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `simple`

```
# Documented at https://cmake.org/cmake/help/v3.0/module/FindCURL.html?highlight=curlpp
# Seems simple.

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `since`

```
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
        add_com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `solution`

```
#
#  (solution taken from https://cmake.org/Wiki/CMake_FAQ#How_do_I_make_my_shared_and_static_libraries_have_the_same_root_name.2C_but_different_suffi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
file(GLOB_RECURSE SourceFileList "${CMAKE_CURRENT_SOURCE_DIR}/src/*")
add_li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `static`

```

target_link_libraries(${PROJECT_NAME} libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `std`

```
        # since entreprise distribution tends to have 2.8 version.
        add_compile_options(-std=c++11)
    else()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `suffixes`

```
# Make sure that on unix-platforms shared and static libraries have
# the same root name, but different suffixes.
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `support`

```

    # c++ 11 support from cmake 3.4 or newer
    set(CMAKE_CXX_STANDARD 11) # C++11...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sure`

```
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURCE_DIR}/third_party/curl/include")
# Make sure that on unix-platforms shared and...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGETS`

```

install(TARGETS ${PROJECT_NAME} ${PROJECT_NAME}_static
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TRUE`

```
    cmake_policy(SET CMP0042 NEW) # MACOSX_RPATH
    set(CMAKE_MACOSX_RPATH TRUE)
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Targets`

```
#########################################################################################
# Define Targets

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `This`

```
# Now the library target "curlpp_static" will be named "curlpp.lib" with MS tools.
# This conflicts with the "curlpp.lib" import library corresponding...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `taken`

```
#
#  (solution taken from https://cmake.org/Wiki/CMake_FAQ#How_do_I_make_my_shared_and_static_libraries_have_the_same_root_name.2C_but_different_suffi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```
add_library(${PROJECT_NAME}_static STATIC ${HeaderFileList} ${SourceFileList})
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURC...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```

target_link_libraries(${PROJECT_NAME} libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `targets`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tends`

```
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
        add_com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `that`

```
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURCE_DIR}/third_party/curl/include")
# Make sure that on unix-platforms shared and...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `the`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `these`

```

# All following targets should search these directories for headers
include_directories( 
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
add_library(${PROJECT_NAME}_static STATIC ${HeaderFileList} ${SourceFileList})
target_include_directories(${PROJECT_NAME}_static PUBLIC "${CMAKE_SOURC...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `tools`

```
SET_TARGET_PROPERTIES(${PROJECT_NAME}_static PROPERTIES OUTPUT_NAME ${PROJECT_NAME})
# Now the library target "curlpp_static" will be named "curlpp.li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `try`

```
        #
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `Using`

```
#  message(STATUS "Found CURL version: ${CURL_VERSION_STRING}")
#  message(STATUS "Using CURL include dir(s): ${CURL_INCLUDE_DIRS}")
#  message(STATUS...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `unix`

```

# for unix platform, define install directories.
include(GNUInstallDirs)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `updated`

```
# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
# in the...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `utilspp`

```
# install headers
install(DIRECTORY include/utilspp/ DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/utilspp")
install(DIRECTORY include/curlpp/ DESTINATION ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `VERSION`

```
    # cmake 3.4 is required for CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS
    cmake_minimum_required(VERSION 3.4)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VERSION_LESS`

```
  else()
    if (${CMAKE_MAJOR_VERSION}.${CMAKE_MINOR_VERSION} VERSION_LESS 3.1)
        cmake_minimum_required(VERSION 2.8)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `version`

```
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
        add_com...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WIN32`

```

if(WIN32)
    # cmake 3.4 is required for CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wiki`

```
# the OSX RPATH settings have been updated per recommendations found
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `warnings`

```

# In response to CMake 3.0 generating warnings regarding policy CMP0042,
# the OSX RPATH settings have been updated per recommendations found
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `which`

```
# This conflicts with the "curlpp.lib" import library corresponding to "curlpp.dll",
# so we add a "lib" prefix (which is default on other platforms a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `will`

```

# If building on windows, install path will be in build/winbuild
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `winbuild`

```

# If building on windows, install path will be in build/winbuild
file(GLOB_RECURSE HeaderFileList "${CMAKE_CURRENT_SOURCE_DIR}/include/*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `windows`

```
        #
        # for non-windows platform we try to keep cmake 2.8 support
        # since entreprise distribution tends to have 2.8 version.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `with`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `without`

```
    set(CMAKE_CXX_STANDARD_REQUIRED ON) #...is required...
    set(CMAKE_CXX_EXTENSIONS OFF) #...without compiler extensions like gnu++11

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `www`

```
# in the CMake Wiki:
#  http://www.cmake.org/Wiki/CMake_RPATH_handling#Mac_OS_X_and_the_RPATH
if(POLICY CMP0042)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## _

### `_static`

```

target_link_libraries(${PROJECT_NAME} libcurl_static)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
