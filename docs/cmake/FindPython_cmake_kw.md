# Keywords Index: FindPython.cmake

**Source:** `cmake/FindPython.cmake`
**Total Keywords:** 112

---


## A

### `AND`

```
        execute_process(
                COMMAND which python3
                RESULT_VARIABLE STATUS
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Also`

```
    set(Python3_LIBRARIES ${Python3_LIBRARY})
    # Also set the CMake cache variables that FindPython3 uses
    set(Python3_LIBRARY_RELEASE ${Python3...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `and`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)


## B

### `base`

```
            libpython_name = f'lib{python_version}.{libpython_suffix}'
            base_dir = sysconfig.get_config_var('base')
            platform_di...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `base_dir`

```
            libpython_name = f'lib{python_version}.{libpython_suffix}'
            base_dir = sysconfig.get_config_var('base')
            platform_di...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `before`

```

# Set library paths before calling find_package
if(DEFINED Python3_LIBRARY)
```

[↑ Back to docs](FindPython_cmake_docs.md)


## C

### `CACHE`

```
    # Set the CMake cache variable that FindPython3 uses
    set(Python3_INCLUDE_DIR ${Python3_INCLUDE_DIR} CACHE PATH "Python3 include directory" FOR...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `CMake`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `COMMAND`

```
        execute_process(
                COMMAND which python3
                RESULT_VARIABLE STATUS
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `COMPONENTS`

```
set (Python3_USE_STATIC_LIBS "ON")
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found:...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Cannot`

```
if(NOT Python_INCLUDE_DIRS)
    message(FATAL_ERROR "Cannot find python include directory")
endif()
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Check`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `cache`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `calling`

```

# Set library paths before calling find_package
if(DEFINED Python3_LIBRARY)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `check`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
    if(DEFINED ENV{Python3_EXECUTABLE})
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `config`

```
if(NOT Python_INCLUDE_DIRS)
    message(STATUS "Getting python include directory from sysconfig..")
    execute_process(
```

[↑ Back to docs](FindPython_cmake_docs.md)


## D

### `DEFINED`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Development`

```
set (Python3_USE_STATIC_LIBS "ON")
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found:...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `dir`

```
    set(Python3_INCLUDE_DIR $ENV{Python3_INCLUDE_DIR})
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `directory`

```
    # Set the CMake cache variable that FindPython3 uses
    set(Python3_INCLUDE_DIR ${Python3_INCLUDE_DIR} CACHE PATH "Python3 include directory" FOR...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `dll`

```
            if platform.system() == 'Windows':
                libpython_suffix = 'dll'
            else:
```

[↑ Back to docs](FindPython_cmake_docs.md)


## E

### `ENV`

```
    # First check environment variable
    if(DEFINED ENV{Python3_EXECUTABLE})
        set(Python3_EXECUTABLE $ENV{Python3_EXECUTABLE})
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `EQUAL`

```
                ERROR_QUIET)
        if(STATUS EQUAL 0)
            string(STRIP ${OUTPUT} STRIPPED)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `ERROR_QUIET`

```
                OUTPUT_VARIABLE OUTPUT
                ERROR_QUIET)
        if(STATUS EQUAL 0)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `EXISTS`

```
    if((NOT (ret_code EQUAL "0")) OR (NOT IS_DIRECTORY ${Python_INCLUDE_DIRS})
            OR (NOT EXISTS ${Python_INCLUDE_DIRS}/Python.h))
        se...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `else`

```
        message(STATUS "Using Python3 from environment variable: ${Python3_EXECUTABLE}")
    else()
        execute_process(
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `endif`

```
            set(Python3_EXECUTABLE ${STRIPPED})
        endif()
    endif()
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `environment`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
    if(DEFINED ENV{Python3_EXECUTABLE})
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `executable`

```
set(Python_EXECUTABLE ${Python3_EXECUTABLE})
message(STATUS "Using Python executable: " ${Python_EXECUTABLE})

```

[↑ Back to docs](FindPython_cmake_docs.md)

### `execute_process`

```
    else()
        execute_process(
                COMMAND which python3
```

[↑ Back to docs](FindPython_cmake_docs.md)


## F

### `FATAL_ERROR`

```
if(NOT Python_INCLUDE_DIRS)
    message(FATAL_ERROR "Cannot find python include directory")
endif()
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `FILEPATH`

```
    # Also set the CMake cache variables that FindPython3 uses
    set(Python3_LIBRARY_RELEASE ${Python3_LIBRARY} CACHE FILEPATH "Python3 library" FOR...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `FORCE`

```
    # Set the CMake cache variable that FindPython3 uses
    set(Python3_INCLUDE_DIR ${Python3_INCLUDE_DIR} CACHE PATH "Python3 include directory" FOR...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `FindPython3`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `First`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
    if(DEFINED ENV{Python3_EXECUTABLE})
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Found`

```

message(STATUS "Found python include directory ${Python_INCLUDE_DIRS}")

```

[↑ Back to docs](FindPython_cmake_docs.md)

### `find`

```

# Set library paths before calling find_package
if(DEFINED Python3_LIBRARY)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `find_package`

```

# Set library paths before calling find_package
if(DEFINED Python3_LIBRARY)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `for`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `found`

```
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found: " ${Python3_VERSION})
set(Python_E...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `from`

```
        set(Python3_EXECUTABLE $ENV{Python3_EXECUTABLE})
        message(STATUS "Using Python3 from environment variable: ${Python3_EXECUTABLE}")
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## G

### `Getting`

```
if(NOT Python_INCLUDE_DIRS)
    message(STATUS "Getting python include directory from sysconfig..")
    execute_process(
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `get_config_var`

```
            import sys
            vars = sysconfig.get_config_vars()
            if platform.system() == 'Windows':
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `get_config_vars`

```
            import sys
            vars = sysconfig.get_config_vars()
            if platform.system() == 'Windows':
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `get_paths`

```
    execute_process(
            COMMAND ${Python_EXECUTABLE} -c "import sysconfig; print(sysconfig.get_paths()['include'])"
            OUTPUT_VARIAB...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `gnu`

```
            base_dir = sysconfig.get_config_var('base')
            platform_dir = f'config-{sys.version_info.major}.{sys.version_info.minor}-{platfor...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## I

### `IS_DIRECTORY`

```
    string(STRIP "${Python_INCLUDE_DIRS}" Python_INCLUDE_DIRS)
    if((NOT (ret_code EQUAL "0")) OR (NOT IS_DIRECTORY ${Python_INCLUDE_DIRS})
        ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Interpreter`

```
set (Python3_USE_STATIC_LIBS "ON")
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found:...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `import`

```
    execute_process(
            COMMAND ${Python_EXECUTABLE} -c "import sysconfig; print(sysconfig.get_paths()['include'])"
            OUTPUT_VARIAB...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `include`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)


## J

### `join`

```
            platform_dir = f'config-{sys.version_info.major}.{sys.version_info.minor}-{platform.machine()}-linux-gnu'
            libpython_path = os....
```

[↑ Back to docs](FindPython_cmake_docs.md)


## L

### `lib`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `libpython_name`

```
            python_version = f'python{sys.version_info.major}.{sys.version_info.minor}'
            libpython_name = f'lib{python_version}.{libpython_...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `libpython_path`

```
            platform_dir = f'config-{sys.version_info.major}.{sys.version_info.minor}-{platform.machine()}-linux-gnu'
            libpython_path = os....
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `libpython_suffix`

```
            if platform.system() == 'Windows':
                libpython_suffix = 'dll'
            else:
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `library`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `linux`

```
            base_dir = sysconfig.get_config_var('base')
            platform_dir = f'config-{sys.version_info.major}.{sys.version_info.minor}-{platfor...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## M

### `Module`

```

find_package(Python3 COMPONENTS Development Module)
if(Python3_Development_FOUND AND Python3_INCLUDE_DIRS)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `machine`

```
            base_dir = sysconfig.get_config_var('base')
            platform_dir = f'config-{sys.version_info.major}.{sys.version_info.minor}-{platfor...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `major`

```
                libpython_suffix = 'a'
            python_version = f'python{sys.version_info.major}.{sys.version_info.minor}'
            libpython_n...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `message`

```
        set(Python3_EXECUTABLE $ENV{Python3_EXECUTABLE})
        message(STATUS "Using Python3 from environment variable: ${Python3_EXECUTABLE}")
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `minor`

```
                libpython_suffix = 'a'
            python_version = f'python{sys.version_info.major}.{sys.version_info.minor}'
            libpython_n...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## N

### `NOT`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
```

[↑ Back to docs](FindPython_cmake_docs.md)


## O

### `OUTPUT`

```
                RESULT_VARIABLE STATUS
                OUTPUT_VARIABLE OUTPUT
                ERROR_QUIET)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `OUTPUT_VARIABLE`

```
                RESULT_VARIABLE STATUS
                OUTPUT_VARIABLE OUTPUT
                ERROR_QUIET)
```

[↑ Back to docs](FindPython_cmake_docs.md)


## P

### `PATH`

```
    # Set the CMake cache variable that FindPython3 uses
    set(Python3_INCLUDE_DIR ${Python3_INCLUDE_DIR} CACHE PATH "Python3 include directory" FOR...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_Development_FOUND`

```
find_package(Python3 COMPONENTS Development Module)
if(Python3_Development_FOUND AND Python3_INCLUDE_DIRS)
    set(Python_INCLUDE_DIRS ${Python3_INCLU...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_EXECUTABLE`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_INCLUDE_DIR`

```
# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
    set(Pytho...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_INCLUDE_DIRS`

```
find_package(Python3 COMPONENTS Development Module)
if(Python3_Development_FOUND AND Python3_INCLUDE_DIRS)
    set(Python_INCLUDE_DIRS ${Python3_INCLU...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_LIBRARIES`

```
if(DEFINED Python3_LIBRARY)
    set(Python3_LIBRARIES ${Python3_LIBRARY})
    # Also set the CMake cache variables that FindPython3 uses
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_LIBRARY`

```

if(DEFINED ENV{Python3_LIBRARY} AND NOT DEFINED Python3_LIBRARY)
    set(Python3_LIBRARY $ENV{Python3_LIBRARY})
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_LIBRARY_RELEASE`

```
    # Also set the CMake cache variables that FindPython3 uses
    set(Python3_LIBRARY_RELEASE ${Python3_LIBRARY} CACHE FILEPATH "Python3 library" FOR...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_USE_STATIC_LIBS`

```

set (Python3_USE_STATIC_LIBS "ON")
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python3_VERSION`

```
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found: " ${Python3_VERSION})
set(Python_E...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python_EXECUTABLE`

```
message(STATUS "Python3 specified. Version found: " ${Python3_VERSION})
set(Python_EXECUTABLE ${Python3_EXECUTABLE})
message(STATUS "Using Python exec...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Python_INCLUDE_DIRS`

```
if(Python3_Development_FOUND AND Python3_INCLUDE_DIRS)
    set(Python_INCLUDE_DIRS ${Python3_INCLUDE_DIRS})
endif()
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `path`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `paths`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `platform`

```
            import os
            import platform
            import sys
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `platform_dir`

```
            base_dir = sysconfig.get_config_var('base')
            platform_dir = f'config-{sys.version_info.major}.{sys.version_info.minor}-{platfor...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `print`

```
    execute_process(
            COMMAND ${Python_EXECUTABLE} -c "import sysconfig; print(sysconfig.get_paths()['include'])"
            OUTPUT_VARIAB...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `python`

```
        execute_process(
                COMMAND which python3
                RESULT_VARIABLE STATUS
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `python3`

```
        execute_process(
                COMMAND which python3
                RESULT_VARIABLE STATUS
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `python_version`

```
                libpython_suffix = 'a'
            python_version = f'python{sys.version_info.major}.{sys.version_info.minor}'
            libpython_n...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## R

### `REQUIRED`

```
set (Python3_USE_STATIC_LIBS "ON")
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found:...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `RESULT_VARIABLE`

```
                COMMAND which python3
                RESULT_VARIABLE STATUS
                OUTPUT_VARIABLE OUTPUT
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `ret_code`

```
            COMMAND ${Python_EXECUTABLE} -c "import sysconfig; print(sysconfig.get_paths()['include'])"
            OUTPUT_VARIABLE Python_INCLUDE_DIR...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## S

### `STATUS`

```
        set(Python3_EXECUTABLE $ENV{Python3_EXECUTABLE})
        message(STATUS "Using Python3 from environment variable: ${Python3_EXECUTABLE}")
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `STRIP`

```
        if(STATUS EQUAL 0)
            string(STRIP ${OUTPUT} STRIPPED)
            message(STATUS "Using Python3 from 'which python3': ${STRIPPED}")
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `STRIPPED`

```
        if(STATUS EQUAL 0)
            string(STRIP ${OUTPUT} STRIPPED)
            message(STATUS "Using Python3 from 'which python3': ${STRIPPED}")
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `Set`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `set`

```
    if(DEFINED ENV{Python3_EXECUTABLE})
        set(Python3_EXECUTABLE $ENV{Python3_EXECUTABLE})
        message(STATUS "Using Python3 from environmen...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `specified`

```
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found: " ${Python3_VERSION})
set(Python_E...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `static`

```
if(NOT Python3_LIBRARIES)
    message(FATAL_ERROR "Cannot find python static library")
endif()
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `string`

```
        if(STATUS EQUAL 0)
            string(STRIP ${OUTPUT} STRIPPED)
            message(STATUS "Using Python3 from 'which python3': ${STRIPPED}")
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `sys`

```
if(NOT Python_INCLUDE_DIRS)
    message(STATUS "Getting python include directory from sysconfig..")
    execute_process(
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `sysconfig`

```
if(NOT Python_INCLUDE_DIRS)
    message(STATUS "Getting python include directory from sysconfig..")
    execute_process(
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `system`

```
            vars = sysconfig.get_config_vars()
            if platform.system() == 'Windows':
                libpython_suffix = 'dll'
```

[↑ Back to docs](FindPython_cmake_docs.md)


## T

### `that`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `the`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## U

### `Using`

```
        set(Python3_EXECUTABLE $ENV{Python3_EXECUTABLE})
        message(STATUS "Using Python3 from environment variable: ${Python3_EXECUTABLE}")
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `uses`

```
    message(STATUS "Using Python3 include dir from environment: ${Python3_INCLUDE_DIR}")
    # Set the CMake cache variable that FindPython3 uses
    ...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## V

### `Version`

```
find_package(Python3 COMPONENTS Interpreter Development REQUIRED)
message(STATUS "Python3 specified. Version found: " ${Python3_VERSION})
set(Python_E...
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `variable`

```
if(NOT DEFINED Python3_EXECUTABLE)
    # First check environment variable
    if(DEFINED ENV{Python3_EXECUTABLE})
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `variables`

```

# Check for environment variables for include and library paths
if(DEFINED ENV{Python3_INCLUDE_DIR} AND NOT DEFINED Python3_INCLUDE_DIR)
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `vars`

```
            import sys
            vars = sysconfig.get_config_vars()
            if platform.system() == 'Windows':
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `version_info`

```
                libpython_suffix = 'a'
            python_version = f'python{sys.version_info.major}.{sys.version_info.minor}'
            libpython_n...
```

[↑ Back to docs](FindPython_cmake_docs.md)


## W

### `Windows`

```
            vars = sysconfig.get_config_vars()
            if platform.system() == 'Windows':
                libpython_suffix = 'dll'
```

[↑ Back to docs](FindPython_cmake_docs.md)

### `which`

```
        execute_process(
                COMMAND which python3
                RESULT_VARIABLE STATUS
```

[↑ Back to docs](FindPython_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
