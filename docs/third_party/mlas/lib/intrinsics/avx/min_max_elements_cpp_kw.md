# Keywords Index: min_max_elements.cpp

**Source:** `third_party/mlas/lib/intrinsics/avx/min_max_elements.cpp`
**Total Keywords:** 69

---


## A

### `AVX`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `and`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `const`

```
MlasReduceMinimumMaximumF32KernelAvx(
    const float* Input,
    float* Min,
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `cpp`

```

    min_max_elements.cpp

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## E

### `elements`

```

    min_max_elements.cpp

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## F

### `find`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `float`

```
MlasReduceMinimumMaximumF32KernelAvx(
    const float* Input,
    float* Min,
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## H

### `high`

```
        __m128 low = _mm256_castps256_ps128(MaximumVector0);
        __m128 high = _mm256_extractf128_ps(MaximumVector0, 1);
        tmp_max = MlasRed...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## I

### `Input`

```
MlasReduceMinimumMaximumF32KernelAvx(
    const float* Input,
    float* Min,
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `InputVector0`

```

                __m256 InputVector0 = _mm256_loadu_ps(Input);
                __m256 InputVector1 = _mm256_loadu_ps(Input + 8);
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `InputVector1`

```
                __m256 InputVector0 = _mm256_loadu_ps(Input);
                __m256 InputVector1 = _mm256_loadu_ps(Input + 8);
                __m256...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `InputVector2`

```
                __m256 InputVector1 = _mm256_loadu_ps(Input + 8);
                __m256 InputVector2 = _mm256_loadu_ps(Input + 16);
                _...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `InputVector3`

```
                __m256 InputVector2 = _mm256_loadu_ps(Input + 16);
                __m256 InputVector3 = _mm256_loadu_ps(Input + 24);

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `implements`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `instructions`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `logic`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `low`

```
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `lowest`

```
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasReduceMinimumMaximumF32KernelAvx(
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Max`

```
MLASCALL
MlasReduceMinimumMaximumF32KernelAvx(
    const float* Input,
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MaximumVector0`

```

        __m256 MaximumVector0 = _mm256_set1_ps(tmp_max);
        __m256 MinimumVector0 = _mm256_set1_ps(tmp_min);
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MaximumVector1`

```

            __m256 MaximumVector1 = MaximumVector0;
            __m256 MaximumVector2 = MaximumVector0;
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MaximumVector2`

```
            __m256 MaximumVector1 = MaximumVector0;
            __m256 MaximumVector2 = MaximumVector0;
            __m256 MaximumVector3 = MaximumVec...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MaximumVector3`

```
            __m256 MaximumVector2 = MaximumVector0;
            __m256 MaximumVector3 = MaximumVector0;

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Min`

```
MLASCALL
MlasReduceMinimumMaximumF32KernelAvx(
    const float* Input,
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MinimumVector0`

```
        __m256 MaximumVector0 = _mm256_set1_ps(tmp_max);
        __m256 MinimumVector0 = _mm256_set1_ps(tmp_min);

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MinimumVector1`

```

            __m256 MinimumVector1 = MinimumVector0;
            __m256 MinimumVector2 = MinimumVector0;
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MinimumVector2`

```
            __m256 MinimumVector1 = MinimumVector0;
            __m256 MinimumVector2 = MinimumVector0;
            __m256 MinimumVector3 = MinimumVec...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MinimumVector3`

```
            __m256 MinimumVector2 = MinimumVector0;
            __m256 MinimumVector3 = MinimumVector0;

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MlasMaximumFloat32x4`

```
        __m128 high = _mm256_extractf128_ps(MaximumVector0, 1);
        tmp_max = MlasReduceMaximumFloat32x4(MlasMaximumFloat32x4(low, high));

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MlasMinimumFloat32x4`

```
        high = _mm256_extractf128_ps(MinimumVector0, 1);
        tmp_min = MlasReduceMinimumFloat32x4(MlasMinimumFloat32x4(low, high));
    }
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MlasReduceMaximumFloat32x4`

```
        __m128 high = _mm256_extractf128_ps(MaximumVector0, 1);
        tmp_max = MlasReduceMaximumFloat32x4(MlasMaximumFloat32x4(low, high));

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MlasReduceMinimumFloat32x4`

```
        high = _mm256_extractf128_ps(MinimumVector0, 1);
        tmp_min = MlasReduceMinimumFloat32x4(MlasMinimumFloat32x4(low, high));
    }
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `MlasReduceMinimumMaximumF32KernelAvx`

```
MLASCALL
MlasReduceMinimumMaximumF32KernelAvx(
    const float* Input,
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `max`

```

    min_max_elements.cpp

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `min`

```

    min_max_elements.cpp

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `min_max_elements`

```

    min_max_elements.cpp

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `module`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `numeric_limits`

```
{
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## S

### `size_t`

```
    float* Max,
    size_t N
    )
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `std`

```
{
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## T

### `This`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `tmp_max`

```
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `tmp_min`

```
{
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## V

### `void`

```

void
MLASCALL
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## W

### `while`

```

            while (N >= 32) {

```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `with`

```

    This module implements the logic to find min and max elements with AVX instructions.

```

[↑ Back to docs](min_max_elements_cpp_docs.md)


## _

### `_mm256_castps256_ps128`

```

        __m128 low = _mm256_castps256_ps128(MaximumVector0);
        __m128 high = _mm256_extractf128_ps(MaximumVector0, 1);
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `_mm256_extractf128_ps`

```
        __m128 low = _mm256_castps256_ps128(MaximumVector0);
        __m128 high = _mm256_extractf128_ps(MaximumVector0, 1);
        tmp_max = MlasRed...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `_mm256_loadu_ps`

```

                __m256 InputVector0 = _mm256_loadu_ps(Input);
                __m256 InputVector1 = _mm256_loadu_ps(Input + 8);
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `_mm256_max_ps`

```

                MaximumVector0 = _mm256_max_ps(MaximumVector0, InputVector0);
                MaximumVector1 = _mm256_max_ps(MaximumVector1, InputVec...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `_mm256_min_ps`

```

                MinimumVector0 = _mm256_min_ps(MinimumVector0, InputVector0);
                MinimumVector1 = _mm256_min_ps(MinimumVector1, InputVec...
```

[↑ Back to docs](min_max_elements_cpp_docs.md)

### `_mm256_set1_ps`

```

        __m256 MaximumVector0 = _mm256_set1_ps(tmp_max);
        __m256 MinimumVector0 = _mm256_set1_ps(tmp_min);
```

[↑ Back to docs](min_max_elements_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
