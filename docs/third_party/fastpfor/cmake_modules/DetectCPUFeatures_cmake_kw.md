# Keywords Index: DetectCPUFeatures.cmake

**Source:** `third_party/fastpfor/cmake_modules/DetectCPUFeatures.cmake`
**Total Keywords:** 40

---


## A

### `AVX`

```

set(AVXPROG "

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `AVX2`

```

set(AVX2PROG "

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `AVX2PROG`

```

set(AVX2PROG "

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `AVXPROG`

```

set(AVXPROG "

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `arch`

```
	message(STATUS "TEST 2")
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## C

### `CMAKE_REQUIRED_FLAGS`

```

set(OLD_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `CheckCXXSourceCompiles`

```
include(CheckCXXSourceCompiles)

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `check_cxx_source_compiles`

```
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
	message(STATUS "SUPPORT_SSE42 ${SUPPORT_SSE42}"...
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## E

### `EHsc`

```
	message(STATUS "TEST 2")
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `else`

```
	message(STATUS "SUPPORT_AVX2 ${SUPPORT_AVX2}")
else()
	set(CMAKE_REQUIRED_FLAGS "-march=native -msse4.2")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `endif`

```
	check_cxx_source_compiles("${AVX2PROG}" SUPPORT_AVX2)
endif()	

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## I

### `immintrin`

```

#include<immintrin.h>
int main(){
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `include`

```
include(CheckCXXSourceCompiles)

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `int`

```

#include<smmintrin.h>
int main(){
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## M

### `MSVC`

```

if(MSVC)
	message(STATUS "TEST 2")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `main`

```
#include<smmintrin.h>
int main(){
__m128 x=_mm_set1_ps(0.5);
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `march`

```
else()
	set(CMAKE_REQUIRED_FLAGS "-march=native -msse4.2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `mavx`

```
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
	set(CMAKE_REQUIRED_FLAGS "-march=native -mavx")
	check_cxx_source_compiles("${AVXPROG}" SUPPO...
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `mavx2`

```
	check_cxx_source_compiles("${AVXPROG}" SUPPORT_AVX)
	set(CMAKE_REQUIRED_FLAGS "-march=native -mavx2")
	check_cxx_source_compiles("${AVX2PROG}" SUPPOR...
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `message`

```
if(MSVC)
	message(STATUS "TEST 2")
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `msse4`

```
else()
	set(CMAKE_REQUIRED_FLAGS "-march=native -msse4.2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## N

### `native`

```
else()
	set(CMAKE_REQUIRED_FLAGS "-march=native -msse4.2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## O

### `OLD_CMAKE_REQUIRED_FLAGS`

```

set(OLD_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## R

### `return`

```
x=_mm_dp_ps(x,x,0x77);
return _mm_movemask_ps(x);
}")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## S

### `SSE2`

```
	message(STATUS "TEST 2")
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `SSE4PROG`

```

set(SSE4PROG "

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `STATUS`

```
if(MSVC)
	message(STATUS "TEST 2")
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `SUPPORT_AVX`

```
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:AVX")
	check_cxx_source_compiles("${AVXPROG}" SUPPORT_AVX)
	message(STATUS "SUPPORT_AVX ${SUPPORT_AVX}")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `SUPPORT_AVX2`

```
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:AVX2")
	check_cxx_source_compiles("${AVX2PROG}" SUPPORT_AVX2)
	message(STATUS "SUPPORT_AVX2 ${SUPPORT_AVX2}")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `SUPPORT_SSE42`

```
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
	check_cxx_source_compiles("${SSE4PROG}" SUPPORT_SSE42)
	message(STATUS "SUPPORT_SSE42 ${SUPPORT_SSE42}"...
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `set`

```

set(OLD_CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS})

```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `smmintrin`

```

#include<smmintrin.h>
int main(){
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## T

### `TEST`

```
if(MSVC)
	message(STATUS "TEST 2")
	set(CMAKE_REQUIRED_FLAGS "/EHsc /arch:SSE2")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


## _

### `_mm256_add_epi32`

```
__m256i x=_mm256_set1_epi32(5);
x=_mm256_add_epi32(x,x);
return _mm256_movemask_epi8(x);
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `_mm256_movemask_epi8`

```
x=_mm256_add_epi32(x,x);
return _mm256_movemask_epi8(x);
}")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `_mm256_set1_epi32`

```
int main(){
__m256i x=_mm256_set1_epi32(5);
x=_mm256_add_epi32(x,x);
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `_mm_dp_ps`

```
__m128 x=_mm_set1_ps(0.5);
x=_mm_dp_ps(x,x,0x77);
return _mm_movemask_ps(x);
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `_mm_movemask_ps`

```
x=_mm_dp_ps(x,x,0x77);
return _mm_movemask_ps(x);
}")
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `_mm_permute_ps`

```
__m128 x=_mm_set1_ps(0.5);
x=_mm_permute_ps(x,1);
return _mm_movemask_ps(x);
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)

### `_mm_set1_ps`

```
int main(){
__m128 x=_mm_set1_ps(0.5);
x=_mm_dp_ps(x,x,0x77);
```

[↑ Back to docs](DetectCPUFeatures_cmake_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
