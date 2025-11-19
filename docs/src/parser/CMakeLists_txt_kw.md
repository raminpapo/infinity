# Keywords Index: CMakeLists.txt

**Source:** `src/parser/CMakeLists.txt`
**Total Keywords:** 45

---


## A

### `a_files_interface`

```
#file(GLOB_RECURSE
#        a_files_interface
#        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `a_impl_cpp`

```
#
#        ${a_impl_cpp}
#)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `a_impl_files`

```
#file(GLOB_RECURSE
#        a_impl_files
#        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `access`

```

# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```

add_library(sql_parser
        STATIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `against`

```

# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_CURRENT_SOURCE_DIR`

```

# execute_process(COMMAND ./generate_parser.sh WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```
target_include_directories(sql_parser PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_include_directories(sql_parser PUBLIC "${CMAKE_SOURCE_DIR}/third_pa...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```

# execute_process(COMMAND ./generate_parser.sh WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIGURE_DEPENDS`

```
#        a_files_interface
#        CONFIGURE_DEPENDS
#        ${CMAKE_CURRENT_SOURCE_DIR}/search_scanner.cppm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX_MODULES`

```
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
#        CONFIGURE_DEPENDS
#        ${CMAKE_CURRENT_SOURCE_DIR}/search_scanner.cppm
#)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cppm`

```
#        CONFIGURE_DEPENDS
#        ${CMAKE_CURRENT_SOURCE_DIR}/search_scanner.cppm
#)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `EXCLUDE`

```

list(FILTER parser_files EXCLUDE REGEX .*main.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `execute_process`

```

# execute_process(COMMAND ./generate_parser.sh WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FILES`

```
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILE_SET`

```
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILTER`

```

list(FILTER parser_files EXCLUDE REGEX .*main.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```

#file(GLOB_RECURSE
#        a_files_interface
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GLOB_RECURSE`

```

#file(GLOB_RECURSE
#        a_files_interface
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `generate_parser`

```

# execute_process(COMMAND ./generate_parser.sh WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `include`

```

target_include_directories(sql_parser PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_include_directories(sql_parser PUBLIC "${CMAKE_SOURCE_DIR}/third_p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_core`

```

# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `its`

```

# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `Link`

```

# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```

list(FILTER parser_files EXCLUDE REGEX .*main.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `main`

```

list(FILTER parser_files EXCLUDE REGEX .*main.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `modules`

```
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PRIVATE`

```
# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
#target_sources(sql_parser
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parser_cxx_modules`

```
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `parser_files`

```
file(GLOB_RECURSE
        parser_files
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `project`

```
project("sql_parser")

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `REGEX`

```

list(FILTER parser_files EXCLUDE REGEX .*main.cpp)

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `STATIC`

```
add_library(sql_parser
        STATIC
        ${parser_files}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `search_parser`

```
#        CONFIGURE_DEPENDS
#       search_parser.cpp
#)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `search_scanner`

```
#        CONFIGURE_DEPENDS
#        ${CMAKE_CURRENT_SOURCE_DIR}/search_scanner.cppm
#)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `spdlog`

```
target_include_directories(sql_parser PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_include_directories(sql_parser PUBLIC "${CMAKE_SOURCE_DIR}/third_pa...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `sql_parser`

```
project("sql_parser")

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TYPE`

```
#        PUBLIC
#        FILE_SET parser_cxx_modules TYPE CXX_MODULES FILES
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```

target_include_directories(sql_parser PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_include_directories(sql_parser PUBLIC "${CMAKE_SOURCE_DIR}/third_p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```
# Link against infinity_core to access its modules
target_link_libraries(sql_parser PRIVATE infinity_core)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_sources`

```

#target_sources(sql_parser
#        PUBLIC
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
target_include_directories(sql_parser PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_include_directories(sql_parser PUBLIC "${CMAKE_SOURCE_DIR}/third_pa...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WORKING_DIRECTORY`

```

# execute_process(COMMAND ./generate_parser.sh WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})

```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
