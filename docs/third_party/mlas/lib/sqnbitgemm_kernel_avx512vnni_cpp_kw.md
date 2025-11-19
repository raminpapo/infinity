# Keywords Index: sqnbitgemm_kernel_avx512vnni.cpp

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_avx512vnni.cpp`
**Total Keywords:** 85

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `accumulate_mul_sum_avx512vnni`

```
        } else if (BlkLen == 32) {
            SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl<HasZeroPoint, accumulate_mul_sum_avx512vnni<HasZeroPoint>>(
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `avx512vnni`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## B

### `Bias`

```
    size_t BlockStrideQuantB,
    const float* Bias
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `BlkLen`

```
SQ4BitGemmM1Kernel_CompFp32(
    size_t BlkLen,
    const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `BlockStrideQuantB`

```
    size_t CountK,
    size_t BlockStrideQuantB,
    const float* Bias
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `bit`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `bool`

```
    if (QuantBZeroPoint != nullptr) {
        constexpr bool HasZeroPoint = true;
        if (BlkLen == 16) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `byte`

```
    const float* A,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `CountK`

```
    size_t CountN,
    size_t CountK,
    size_t BlockStrideQuantB,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `CountN`

```
    float* C,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `const`

```
    size_t BlkLen,
    const float* A,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `constexpr`

```
    if (QuantBZeroPoint != nullptr) {
        constexpr bool HasZeroPoint = true;
        if (BlkLen == 16) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `cpp`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## D

### `definition`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `dispatch`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `dot_quad_avx512vnni`

```
        } else {
            SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl<HasZeroPoint, dot_quad_avx512vnni>(
                BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## E

### `else`

```
            );
        } else {
            MlasQ4GemmKernelBlkLen16Avx512f<false>(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## F

### `false`

```
        } else {
            MlasQ4GemmKernelBlkLen16Avx512f<false>(
                A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `float`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `for`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## H

### `HasZeroPoint`

```
    if (QuantBZeroPoint != nullptr) {
        constexpr bool HasZeroPoint = true;
        if (BlkLen == 16) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## I

### `implements`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `include`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `integer`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## K

### `Kernel`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `kernels`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MLASCALL`

```

void MLASCALL
MlasQ80BlkQuantRow_avx512(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_DISPATCH`

```
//
const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx512vnni = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MlasQ4GemmKernelBlkLen16Avx512f`

```
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen16Avx512f<true>(
                A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MlasQ4GemmKernelBlkLen32PlusAvx512f`

```
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen32PlusAvx512f<true, false>(
                BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MlasQ80BlkQuantRow_avx512`

```
void MLASCALL
MlasQ80BlkQuantRow_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `MlasSQNBitGemmDispatchAvx512vnni`

```
//
const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx512vnni = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `matrix`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `module`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `multiplication`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `nullptr`

```
    if (BlkLen == 16) {
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen16Avx512f<true>(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## Q

### `Q4BitBlkDequantBForSgemm_CompFp32`

```
    d.SQ4BitGemmM1Kernel_CompFp32 = SQ4BitGemmM1Kernel_CompFp32;
    d.Q4BitBlkDequantBForSgemm_CompFp32 = Q4BitBlkDequantBForSgemm_CompFp32_avx2;

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `Q4BitBlkDequantBForSgemm_CompFp32_avx2`

```
    d.SQ4BitGemmM1Kernel_CompFp32 = SQ4BitGemmM1Kernel_CompFp32;
    d.Q4BitBlkDequantBForSgemm_CompFp32 = Q4BitBlkDequantBForSgemm_CompFp32_avx2;

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `QuantA`

```
    size_t BlkLen,
    const std::byte* QuantA,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `QuantBData`

```
    const float* A,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBData,
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
    float* C,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `QuantizeARow_CompInt8`

```
    d.SQ4BitGemmM1Kernel_CompInt8 = SQ4BitGemmM1Kernel_CompInt8_avx512vnni;
    d.QuantizeARow_CompInt8 = MlasQ80BlkQuantRow_avx512;

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `quantized`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `return`

```

    return d;
}();
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## S

### `SQ4BitGemmM1Kernel_BlkLen16_CompInt8_Impl`

```
        if (BlkLen == 16) {
            SQ4BitGemmM1Kernel_BlkLen16_CompInt8_Impl<HasZeroPoint>(
                QuantA,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl`

```
        } else if (BlkLen == 32) {
            SQ4BitGemmM1Kernel_BlkLen32_CompInt8_Impl<HasZeroPoint, accumulate_mul_sum_avx512vnni<HasZeroPoint>>(
 ...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl`

```
        } else {
            SQ4BitGemmM1Kernel_BlkLen64Plus_CompInt8_Impl<HasZeroPoint, dot_quad_avx512vnni>(
                BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8`

```
void
SQ4BitGemmM1Kernel_CompInt8_avx512vnni(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_avx512vnni`

```
void
SQ4BitGemmM1Kernel_CompInt8_avx512vnni(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmPackQuantBData`

```

    d.SQ4BitGemmPackQuantBDataSize = SQ4BitGemmPackQuantBDataSize;
    d.SQ4BitGemmPackQuantBData = SQ4BitGemmPackQuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```

    d.SQ4BitGemmPackQuantBDataSize = SQ4BitGemmPackQuantBDataSize;
    d.SQ4BitGemmPackQuantBData = SQ4BitGemmPackQuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```
    d.SQ4BitGemmPerGemmWorkspaceSize = SQ4BitGemmPerGemmWorkspaceSize;
    d.SQ4BitGemmPerGemmWorkspaceAlignment = SQ4BitGemmPerGemmWorkspaceAlignment...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```

    d.SQ4BitGemmPerGemmWorkspaceSize = SQ4BitGemmPerGemmWorkspaceSize;
    d.SQ4BitGemmPerGemmWorkspaceAlignment = SQ4BitGemmPerGemmWorkspaceAlignmen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `size_t`

```
SQ4BitGemmM1Kernel_CompFp32(
    size_t BlkLen,
    const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `sqnbitgemm`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `sqnbitgemm_kernel_avx512`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_fp32.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common_fp32`

```
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_fp32.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common_int8`

```
#include "sqnbitgemm_kernel_avx_common_fp32.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `std`

```
    const float* A,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `structure`

```
//
// Kernel dispatch structure definition.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## T

### `This`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `true`

```
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen16Avx512f<true>(
                A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)

### `utility`

```
#include <cassert>
#include <utility>

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## V

### `void`

```

MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


## X

### `x64`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512vnni.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512vnni_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
