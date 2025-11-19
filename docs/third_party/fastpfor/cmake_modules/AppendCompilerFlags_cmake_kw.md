# Keywords Index: AppendCompilerFlags.cmake

**Source:** `third_party/fastpfor/cmake_modules/AppendCompilerFlags.cmake`
**Total Keywords:** 30

---


## A

### `append_c_compiler_flags`

```

macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `append_cxx_compiler_flags`

```

macro(append_cxx_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## C

### `CMAKE_REQUIRED_FLAGS`

```
macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname...
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `CheckCSourceCompiles`

```
include(CheckCSourceCompiles)
include(CheckCXXSourceCompiles)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `CheckCXXSourceCompiles`

```
include(CheckCSourceCompiles)
include(CheckCXXSourceCompiles)

```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `check_c_source_compiles`

```
    set(CMAKE_REQUIRED_FLAGS "${flag}")
    check_c_source_compiles("int main() { return 0; }" ${have_flag})
    if(${have_flag})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `check_cxx_source_compiles`

```
    set(CMAKE_REQUIRED_FLAGS "${flag}")
    check_cxx_source_compiles("int main() { return 0; }" ${have_flag})
    if(${have_flag})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `cname`

```
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname "${_name}")
  string(TOUPPER "${cname}" cname)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## E

### `endforeach`

```
    endif(${have_flag})
  endforeach(flag)
  set(CMAKE_REQUIRED_FLAGS ${SAFE_CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `endif`

```
      set(${_result} "${${_result}} ${flag}")
    endif(${have_flag})
  endforeach(flag)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `endmacro`

```
  set(CMAKE_REQUIRED_FLAGS ${SAFE_CMAKE_REQUIRED_FLAGS})
endmacro(append_c_compiler_flags)

```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## F

### `flag`

```

macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `flagname`

```
  foreach(flag ${_flags})
    string(REGEX REPLACE "^[-+/ ]+(.*)[-+/ ]*$" "\\1" flagname "${flag}")
    string(REGEX REPLACE "[-+/ ]" "_" flagname "${...
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `foreach`

```
  string(TOUPPER "${cname}" cname)
  foreach(flag ${_flags})
    string(REGEX REPLACE "^[-+/ ]+(.*)[-+/ ]*$" "\\1" flagname "${flag}")
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## H

### `HAVE_`

```
    string(TOUPPER "${flagname}" flagname)
    set(have_flag "HAVE_${cname}_${flagname}")
    set(CMAKE_REQUIRED_FLAGS "${flag}")
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `have_flag`

```
    string(TOUPPER "${flagname}" flagname)
    set(have_flag "HAVE_${cname}_${flagname}")
    set(CMAKE_REQUIRED_FLAGS "${flag}")
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## I

### `include`

```
include(CheckCSourceCompiles)
include(CheckCXXSourceCompiles)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `int`

```
    set(CMAKE_REQUIRED_FLAGS "${flag}")
    check_c_source_compiles("int main() { return 0; }" ${have_flag})
    if(${have_flag})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## M

### `macro`

```

macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `main`

```
    set(CMAKE_REQUIRED_FLAGS "${flag}")
    check_c_source_compiles("int main() { return 0; }" ${have_flag})
    if(${have_flag})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## R

### `REGEX`

```
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname "${_name}")
  string(TOUPPER "${cname}" cname)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `REPLACE`

```
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname "${_name}")
  string(TOUPPER "${cname}" cname)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `return`

```
    set(CMAKE_REQUIRED_FLAGS "${flag}")
    check_c_source_compiles("int main() { return 0; }" ${have_flag})
    if(${have_flag})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## S

### `SAFE_CMAKE_REQUIRED_FLAGS`

```
macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname...
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `set`

```
macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname...
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `string`

```
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
  string(REGEX REPLACE "[-+/ ]" "_" cname "${_name}")
  string(TOUPPER "${cname}" cname)
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## T

### `TOUPPER`

```
  string(REGEX REPLACE "[-+/ ]" "_" cname "${_name}")
  string(TOUPPER "${cname}" cname)
  foreach(flag ${_flags})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


## _

### `_flags`

```

macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `_name`

```

macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)

### `_result`

```

macro(append_c_compiler_flags _flags _name _result)
  set(SAFE_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})
```

[↑ Back to docs](AppendCompilerFlags_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
