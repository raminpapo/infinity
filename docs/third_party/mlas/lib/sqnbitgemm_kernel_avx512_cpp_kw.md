# Keywords Index: sqnbitgemm_kernel_avx512.cpp

**Source:** `third_party/mlas/lib/sqnbitgemm_kernel_avx512.cpp`
**Total Keywords:** 133

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `abs`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `assert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `avx512`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## B

### `Bias`

```
    size_t BlockStrideQuantB,
    const float* Bias
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `BlkLen`

```
SQ4BitGemmM1Kernel_CompFp32_avx512(
    size_t BlkLen,
    const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `BlockStrideQuantB`

```
    size_t CountK,
    size_t BlockStrideQuantB,
    const float* Bias
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `bit`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `blob`

```
    const __m512 signBit = _mm512_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
    for (size_t k = 0; k < CountK; k += BlkLen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `block`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `byte`

```
    const float* A,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## C

### `CompFp32`

```
//
// CompFp32 kernel implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `CompInt8`

```
//
// CompInt8 kernel implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Compute`

```

            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Convert`

```

            // Convert floats to integers
            __m512i i0 = _mm512_cvtps_epi32(v0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `CountK`

```
    size_t CountN,
    size_t CountK,
    size_t BlockStrideQuantB,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `CountN`

```
    float* C,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>
#include <utility>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `const`

```
    size_t BlkLen,
    const float* A,
    const std::byte* QuantBData,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `cpp`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## D

### `dst`

```
        const __m512 mul = _mm512_set1_ps(inverse_scale);
        __m128i* dst = reinterpret_cast<__m128i*>(blob);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## E

### `else`

```
            );
        } else {
            MlasQ4GemmKernelBlkLen16Avx512f<false>(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## F

### `false`

```
        } else {
            MlasQ4GemmKernelBlkLen16Avx512f<false>(
                A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `float`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `floats`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `for`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `from`

```
{
    // port from MlasQ80BlkQuantRow
    assert(BlkLen % 16 == 0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## I

### `i0_8`

```
            // Convert int32 to int8
            __m128i i0_8 = _mm512_cvtepi32_epi8(i0);
            _mm_storeu_si128(dst++, i0_8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `implementation`

```
//
// CompFp32 kernel implementation.
//
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `implements`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `include`

```

#include <algorithm>
#include <cassert>
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `int32`

```

            uint32_t mask = 0xffff >> (16 - klen);
            __m512 v0 = _mm512_maskz_loadu_ps(__mmask16(mask), A + k + kk);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `int8`

```
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `int8_t`

```
    const __m512 signBit = _mm512_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
    for (size_t k = 0; k < CountK; k += BlkLen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `integer`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `integers`

```

            // Convert floats to integers
            __m512i i0 = _mm512_cvtps_epi32(v0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `inverse_scale`

```

        const float inverse_scale = (maxScalar != 0.0f) ? 127.f / maxScalar : 0.0f;
        const __m512 mul = _mm512_set1_ps(inverse_scale);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## K

### `kernel`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `kernels`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `klen`

```
        for (size_t kk = 0; kk < step; kk += 16) {
            const size_t klen = std::min(size_t(16), step - kk);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MLASCALL`

```

void MLASCALL
MlasQ80BlkQuantRow_avx512(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32_avx512(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MLAS_SQNBIT_GEMM_DISPATCH`

```

const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx512 = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MlasQ4GemmKernelBlkLen16Avx512f`

```
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen16Avx512f<true>(
                A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MlasQ4GemmKernelBlkLen32PlusAvx512f`

```
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen32PlusAvx512f<true, false>(
                BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MlasQ80BlkQuantRow`

```
void MLASCALL
MlasQ80BlkQuantRow_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MlasQ80BlkQuantRow_avx512`

```
void MLASCALL
MlasQ80BlkQuantRow_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `MlasSQNBitGemmDispatchAvx512`

```

const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx512 = []() {
    MLAS_SQNBIT_GEMM_DISPATCH d;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `mask`

```

            uint32_t mask = 0xffff >> (16 - klen);
            __m512 v0 = _mm512_maskz_loadu_ps(__mmask16(mask), A + k + kk);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `matrix`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `max`

```

        __m512 maxAbs = _mm512_setzero_ps();
        for (size_t kk = 0; kk < step; kk += 16) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `max4`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `max8`

```

        __m256 max8 =
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `memset`

```
        if (step < BlkLen) {
            memset(blob + step, 0, BlkLen - step);
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `min`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const size_t step = std::min(BlkLen, CountK - k);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `module`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `mul`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `multiplication`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `nearest`

```

            // Round to nearest integer
            v0 = _mm512_roundscale_ps(v0, _MM_ROUND_NEAREST);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `nullptr`

```
    if (BlkLen == 16) {
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen16Avx512f<true>(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## P

### `port`

```
{
    // port from MlasQ80BlkQuantRow
    assert(BlkLen % 16 == 0);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## Q

### `Q4BitBlkDequantBForSgemm_CompFp32`

```
    d.SQ4BitGemmM1Kernel_CompFp32 = SQ4BitGemmM1Kernel_CompFp32_avx512;
    d.Q4BitBlkDequantBForSgemm_CompFp32 = Q4BitBlkDequantBForSgemm_CompFp32_av...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Q4BitBlkDequantBForSgemm_CompFp32_avx2`

```
    d.SQ4BitGemmM1Kernel_CompFp32 = SQ4BitGemmM1Kernel_CompFp32_avx512;
    d.Q4BitBlkDequantBForSgemm_CompFp32 = Q4BitBlkDequantBForSgemm_CompFp32_av...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `QuantA`

```
    size_t CountK,
    std::byte* QuantA
)
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `QuantBData`

```
    const float* A,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `QuantBScale`

```
    const std::byte* QuantBData,
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `QuantBZeroPoint`

```
    const float* QuantBScale,
    const std::byte* QuantBZeroPoint,
    float* C,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `Quantize`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `QuantizeARow_CompInt8`

```
void MLASCALL
QuantizeARow_CompInt8_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `QuantizeARow_CompInt8_avx512`

```
void MLASCALL
QuantizeARow_CompInt8_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `quantized`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## R

### `Round`

```

            // Round to nearest integer
            v0 = _mm512_roundscale_ps(v0, _MM_ROUND_NEAREST);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `reinterpret_cast`

```
    const __m512 signBit = _mm512_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
    for (size_t k = 0; k < CountK; k += BlkLen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `return`

```

    return d;
}();
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## S

### `SQ4BitGemmM1Kernel_CompFp32`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompFp32_avx512`

```
MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32_avx512(
    size_t BlkLen,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8`

```

    d.SQ4BitGemmM1Kernel_CompInt8 = SQ4BitGemmM1Kernel_CompInt8_avx2;
    d.QuantizeARow_CompInt8 = QuantizeARow_CompInt8_avx512;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmM1Kernel_CompInt8_avx2`

```

    d.SQ4BitGemmM1Kernel_CompInt8 = SQ4BitGemmM1Kernel_CompInt8_avx2;
    d.QuantizeARow_CompInt8 = QuantizeARow_CompInt8_avx512;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmPackQuantBData`

```

    d.SQ4BitGemmPackQuantBDataSize = SQ4BitGemmPackQuantBDataSize;
    d.SQ4BitGemmPackQuantBData = SQ4BitGemmPackQuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmPackQuantBDataSize`

```

    d.SQ4BitGemmPackQuantBDataSize = SQ4BitGemmPackQuantBDataSize;
    d.SQ4BitGemmPackQuantBData = SQ4BitGemmPackQuantBData;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceAlignment`

```
    d.SQ4BitGemmPerGemmWorkspaceSize = SQ4BitGemmPerGemmWorkspaceSize;
    d.SQ4BitGemmPerGemmWorkspaceAlignment = SQ4BitGemmPerGemmWorkspaceAlignment...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `SQ4BitGemmPerGemmWorkspaceSize`

```

    d.SQ4BitGemmPerGemmWorkspaceSize = SQ4BitGemmPerGemmWorkspaceSize;
    d.SQ4BitGemmPerGemmWorkspaceAlignment = SQ4BitGemmPerGemmWorkspaceAlignmen...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `scale`

```
        // Quantize these floats
        const float scale = maxScalar / 127.f;
        *reinterpret_cast<float*>(blob) = scale;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `size_t`

```
SQ4BitGemmM1Kernel_CompFp32_avx512(
    size_t BlkLen,
    const float* A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `sizeof`

```
        *reinterpret_cast<float*>(blob) = scale;
        blob += sizeof(float);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `sqnbitgemm`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `sqnbitgemm_kernel_avx512`

```

    sqnbitgemm_kernel_avx512.cpp.h

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common`

```
#include "sqnbitgemm.h"
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common_fp32`

```

#include "sqnbitgemm_kernel_avx_common_fp32.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `sqnbitgemm_kernel_avx_common_int8`

```
#include "sqnbitgemm_kernel_avx_common.h"
#include "sqnbitgemm_kernel_avx_common_int8.h"

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `std`

```
    const float* A,
    const std::byte* QuantBData,
    const float* QuantBScale,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `step`

```
    for (size_t k = 0; k < CountK; k += BlkLen) {
        const size_t step = std::min(BlkLen, CountK - k);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## T

### `This`

```

    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `these`

```

        // Quantize these floats
        const float scale = maxScalar / 127.f;
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `true`

```
        if (QuantBZeroPoint != nullptr) {
            MlasQ4GemmKernelBlkLen16Avx512f<true>(
                A,
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## U

### `uint32_t`

```

            uint32_t mask = 0xffff >> (16 - klen);
            __m512 v0 = _mm512_maskz_loadu_ps(__mmask16(mask), A + k + kk);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `utility`

```
#include <cassert>
#include <utility>

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## V

### `void`

```

MLAS_FORCEINLINE void
SQ4BitGemmM1Kernel_CompFp32_avx512(
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## X

### `x64`

```
    This module implements the float/quantized n-bit integer matrix
    multiplication kernels for x64 avx512.

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


## _

### `__m512`

```
    assert(BlkLen % 16 == 0);
    const __m512 signBit = _mm512_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm256_castps256_ps128`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm256_extractf128_ps`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm256_max_ps`

```
        __m256 max8 =
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_andnot_ps`

```
            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_cvtepi32_epi8`

```
            // Convert int32 to int8
            __m128i i0_8 = _mm512_cvtepi32_epi8(i0);
            _mm_storeu_si128(dst++, i0_8);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_cvtps_epi32`

```
            // Convert floats to integers
            __m512i i0 = _mm512_cvtps_epi32(v0);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_extractf32x8_ps`

```
        __m256 max8 =
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_maskz_loadu_ps`

```
            uint32_t mask = 0xffff >> (16 - klen);
            __m512 v0 = _mm512_maskz_loadu_ps(__mmask16(mask), A + k + kk);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_max_ps`

```
            // Compute max(abs(e)) for the block
            maxAbs = _mm512_max_ps(maxAbs, _mm512_andnot_ps(signBit, v0));
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_mul_ps`

```
            __m512 v0 = _mm512_maskz_loadu_ps(__mmask16(mask), A + k + kk);
            v0 = _mm512_mul_ps(v0, mul);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_roundscale_ps`

```
            // Round to nearest integer
            v0 = _mm512_roundscale_ps(v0, _MM_ROUND_NEAREST);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_set1_ps`

```
    assert(BlkLen % 16 == 0);
    const __m512 signBit = _mm512_set1_ps(-0.0f);
    int8_t* blob = reinterpret_cast<int8_t*>(QuantA);
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm512_setzero_ps`

```

        __m512 maxAbs = _mm512_setzero_ps();
        for (size_t kk = 0; kk < step; kk += 16) {
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm_cvtss_f32`

```
        max4 = _mm_max_ss(max4, _mm_movehdup_ps(max4));
        const float maxScalar = _mm_cvtss_f32(max4);

```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm_max_ps`

```
            _mm256_max_ps(_mm512_extractf32x8_ps(maxAbs, 1), _mm512_extractf32x8_ps(maxAbs, 0));
        __m128 max4 = _mm_max_ps(_mm256_extractf128_p...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm_max_ss`

```
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, max4));
        max4 = _mm_max_ss(max4, _mm_movehdup_ps(max4));
        const float maxScalar = _m...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm_movehdup_ps`

```
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, max4));
        max4 = _mm_max_ss(max4, _mm_movehdup_ps(max4));
        const float maxScalar = _m...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm_movehl_ps`

```
        __m128 max4 = _mm_max_ps(_mm256_extractf128_ps(max8, 1), _mm256_castps256_ps128(max8));
        max4 = _mm_max_ps(max4, _mm_movehl_ps(max4, ma...
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)

### `_mm_storeu_si128`

```
            __m128i i0_8 = _mm512_cvtepi32_epi8(i0);
            _mm_storeu_si128(dst++, i0_8);
        }
```

[↑ Back to docs](sqnbitgemm_kernel_avx512_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
