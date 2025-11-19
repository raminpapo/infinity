# Keywords Index: CMakeLists.txt

**Source:** `client/cpp/CMakeLists.txt`
**Total Keywords:** 28

---


## A

### `add_executable`

```

add_executable(infinity_client_test
        ${client_test_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```

add_library(infinity_client
        infinity_client.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `CMAKE_BINARY_DIR`

```
target_include_directories(infinity_client PUBLIC "${CMAKE_SOURCE_DIR}/third_party/thrift/lib/cpp/src")
target_include_directories(infinity_client PUB...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```
        infinity_client.h
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIGURE_DEPENDS`

```
        client_test_cpp
        CONFIGURE_DEPENDS
        test/*.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `client`

```

add_library(infinity_client
        infinity_client.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `client_test_cpp`

```
file(GLOB_RECURSE
        client_test_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
add_library(infinity_client
        infinity_client.cpp
        infinity_client.h
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `file`

```

file(GLOB_RECURSE
        client_test_cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GLOB_RECURSE`

```

file(GLOB_RECURSE
        client_test_cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `InfinityService`

```
        infinity_client.h
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_client`

```

add_library(infinity_client
        infinity_client.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_client_test`

```

add_executable(infinity_client_test
        ${client_test_cpp}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_thrift`

```
        infinity_client.h
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `infinity_types`

```
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/infinity_types.cpp...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `lib`

```

add_library(infinity_client
        infinity_client.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `network`

```
        infinity_client.h
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PUBLIC`

```

target_include_directories(infinity_client PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_include_directories(infinity_client PUBLIC "${CMAKE_SOURCE_DIR}/s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `STDCXX15EXP_STATIC`

```
        thriftnb.a
        ${STDCXX15EXP_STATIC}
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `src`

```
        infinity_client.h
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `table_info`

```
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/infinity_types.cpp
        table_info.h
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_include_directories`

```

target_include_directories(infinity_client PUBLIC "${CMAKE_SOURCE_DIR}/src")
target_include_directories(infinity_client PUBLIC "${CMAKE_SOURCE_DIR}/s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_directories`

```
target_include_directories(infinity_client_test PUBLIC "${CMAKE_SOURCE_DIR}/client/cpp")
target_link_directories(infinity_client_test PUBLIC "${CMAKE_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `target_link_libraries`

```

target_link_libraries(
        infinity_client_test
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `test`

```
file(GLOB_RECURSE
        client_test_cpp
        CONFIGURE_DEPENDS
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `third_party`

```
target_include_directories(infinity_client PUBLIC "${CMAKE_SOURCE_DIR}/src/network/infinity_thrift")
target_include_directories(infinity_client PUBLIC...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `thrift`

```
        infinity_client.h
        ${CMAKE_SOURCE_DIR}/src/network/infinity_thrift/InfinityService.cpp
        ${CMAKE_SOURCE_DIR}/src/network/infinity...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `thriftnb`

```
        thrift.a
        thriftnb.a
        ${STDCXX15EXP_STATIC}
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
