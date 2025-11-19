# Keywords Index: halfgemm_kernel_neon.cpp

**Source:** `third_party/mlas/lib/halfgemm_kernel_neon.cpp`
**Total Keywords:** 125

---


## A

### `ARM32`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `arm_neon`

```

#include "arm_neon.h"

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `assembly`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `auto`

```
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float32x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float16x4_t*>(d...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## B

### `Bias`

```
        size_t ldc,
        const _mlas_fp16_* Bias,
        const _mlas_fp16_* A,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `been`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `beyond`

```
    MLAS_HALF_GEMM_KERNEL_NEON::KernelMaxM,
    32 // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `bool`

```
        const size_t ldb,
        const bool ZeroMode
        );
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `brief`

```
/**
 * @brief Convert a 2D matrix from float to fp16
*/
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `buf`

```

    float32x4_t buf;
    std::memcpy(&buf, src, len * sizeof(float));
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `buffer`

```
    MLAS_HALF_GEMM_KERNEL_NEON::KernelMaxM,
    32 // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `build`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `bytes`

```
    MLAS_HALF_GEMM_KERNEL_NEON::KernelMaxM,
    32 // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## C

### `CntCol`

```
    size_t CntRow,
    size_t CntCol
    )
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `CntRow`

```
    size_t stride,
    size_t CntRow,
    size_t CntCol
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Convert`

```
/**
 * @brief Convert a 2D matrix from float to fp16
*/
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `CountK`

```
        const size_t CountN,
        const size_t CountK,
        _mlas_fp16_* C,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `CountM`

```
    MlasHalfGemmKernelNeon(
        const size_t CountM,
        const size_t CountN,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `CountN`

```
        const size_t CountM,
        const size_t CountN,
        const size_t CountK,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `CvtFloat2Half`

```
void
CvtFloat2Half(
    _mlas_fp16_* dest,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `CvtFloat2Half2D`

```
void
CvtFloat2Half2D(
    _mlas_fp16_* dest,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `can`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static ...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `const`

```
    MlasHalfGemmKernelNeon(
        const size_t CountM,
        const size_t CountN,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `constexpr`

```
struct MLAS_HALF_GEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vecto...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `cpp`

```

    halfgemm_kernel_neon.cpp

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## D

### `Define`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `dest`

```
CvtFloat2Half(
    _mlas_fp16_* dest,
    const float* src,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## E

### `end`

```
    MLAS_HALF_GEMM_KERNEL_NEON::KernelMaxM,
    32 // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## F

### `false`

```
struct MLAS_HALF_GEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vecto...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `float`

```
    _mlas_fp16_* dest,
    const float* src,
    size_t len
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `float16x4_t`

```
        const auto* srcPtr = reinterpret_cast<const float32x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float16x4_t*>(dest);
        *dstPtr =...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `float32_t`

```
        auto wide = vreinterpret_f32_f16(res);
        vst1_lane_f32((float32_t*)dest, wide, 0);
        res = vreinterpret_f16_f32(vdup_lane_f32(wide...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `float32x4_t`

```
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float32x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float16x4_t*>(d...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `for`

```

    This module implements half precision GEMM kernel for neon.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `fp16`

```
        const size_t CountK,
        _mlas_fp16_* C,
        size_t ldc,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `from`

```
/**
 * @brief Convert a 2D matrix from float to fp16
*/
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## G

### `GEMM`

```

    This module implements half precision GEMM kernel for neon.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## H

### `half`

```

    halfgemm_kernel_neon.cpp

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `halfgemm`

```

    halfgemm_kernel_neon.cpp

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `halfgemm_kernel_neon`

```

    halfgemm_kernel_neon.cpp

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `has`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## I

### `implements`

```

    This module implements half precision GEMM kernel for neon.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "halfgemm.h"
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## K

### `KernelMaxM`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static ...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `kernel`

```

    halfgemm_kernel_neon.cpp

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `lda`

```
        const _mlas_fp16_* A,
        const size_t lda,
        const _mlas_fp16_* B,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `ldb`

```
        const _mlas_fp16_* B,
        const size_t ldb,
        const bool ZeroMode
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `ldc`

```
        _mlas_fp16_* C,
        size_t ldc,
        const _mlas_fp16_* Bias,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `len`

```
    const float* src,
    size_t len
)
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MLASCALL`

```
    size_t
    MLASCALL
    MlasHalfGemmKernelNeon(
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MLAS_HALFGEMM_DISPATCH`

```

const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchNeon = {
    MlasHalfGemmOperation<MLAS_HALF_GEMM_KERNEL_NEON>,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MLAS_HALF_GEMM_KERNEL_NEON`

```

struct MLAS_HALF_GEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = false;
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MLAS_HALF_GEMM_STRIDES`

```

    static constexpr MLAS_HALF_GEMM_STRIDES Strides{24, 128, 512};
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MlasHalfGemmConvertPackA`

```
void
MlasHalfGemmConvertPackA<MLAS_HALF_GEMM_KERNEL_NEON>(
    _mlas_fp16_* D,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MlasHalfGemmConvertPackB`

```
void
MlasHalfGemmConvertPackB<MLAS_HALF_GEMM_KERNEL_NEON>(
    _mlas_fp16_* D,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MlasHalfGemmDispatchNeon`

```

const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchNeon = {
    MlasHalfGemmOperation<MLAS_HALF_GEMM_KERNEL_NEON>,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MlasHalfGemmKernel`

```
    MLASCALL
    MlasHalfGemmKernelNeon(
        const size_t CountM,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MlasHalfGemmKernelNeon`

```
    MLASCALL
    MlasHalfGemmKernelNeon(
        const size_t CountM,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `MlasHalfGemmOperation`

```
const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchNeon = {
    MlasHalfGemmOperation<MLAS_HALF_GEMM_KERNEL_NEON>,
    nullptr,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `matrix`

```
/**
 * @brief Convert a 2D matrix from float to fp16
*/
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `max`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static ...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `may`

```
    MLAS_HALF_GEMM_KERNEL_NEON::KernelMaxM,
    32 // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `memcpy`

```
    float32x4_t buf;
    std::memcpy(&buf, src, len * sizeof(float));
    float16x4_t res = vcvt_f16_f32(buf);
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "halfgemm.h"
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `module`

```

    This module implements half precision GEMM kernel for neon.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## N

### `NEON`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `neon`

```

    halfgemm_kernel_neon.cpp

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `not`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `nullptr`

```
    MlasHalfGemmOperation<MLAS_HALF_GEMM_KERNEL_NEON>,
    nullptr,
    MlasHalfGemmConvertPackB<MLAS_HALF_GEMM_KERNEL_NEON>,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## P

### `PackNeeded`

```
struct MLAS_HALF_GEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vecto...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `PackedK`

```
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static constexpr size_t PackedK = 1;

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `ported`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `precision`

```

    This module implements half precision GEMM kernel for neon.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `process`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static ...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## R

### `read`

```
    MLAS_HALF_GEMM_KERNEL_NEON::KernelMaxM,
    32 // kernel may read beyond buffer end by 32 bytes
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `reinterpret_cast`

```
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float32x4_t*>(src);
        auto* dstPtr = reinterpret_cast<float16x4_t*>(d...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `res`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `return`

```
    if (0 == len) {
        return;
    }
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `rows`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static ...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## S

### `Strides`

```

    static constexpr MLAS_HALF_GEMM_STRIDES Strides{24, 128, 512};
};
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `size_t`

```

    size_t
    MLASCALL
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `sizeof`

```
    float32x4_t buf;
    std::memcpy(&buf, src, len * sizeof(float));
    float16x4_t res = vcvt_f16_f32(buf);
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `src`

```
    _mlas_fp16_* dest,
    const float* src,
    size_t len
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `static`

```
struct MLAS_HALF_GEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vecto...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `std`

```
    float32x4_t buf;
    std::memcpy(&buf, src, len * sizeof(float));
    float16x4_t res = vcvt_f16_f32(buf);
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `stride`

```
    const float* src,
    size_t stride,
    size_t CntRow,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `struct`

```

struct MLAS_HALF_GEMM_KERNEL_NEON {
    static constexpr bool PackNeeded = false;
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## T

### `The`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `This`

```

    This module implements half precision GEMM kernel for neon.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `toolset`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## V

### `vcvt_f16_f32`

```
        auto* dstPtr = reinterpret_cast<float16x4_t*>(dest);
        *dstPtr = vcvt_f16_f32(*srcPtr);
        src += 4;
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vdup_lane_f32`

```
        vst1_lane_f32((float32_t*)dest, wide, 0);
        res = vreinterpret_f16_f32(vdup_lane_f32(wide, 1));
        dest += 2;
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vectorized`

```
    static constexpr bool PackNeeded = false;
    static constexpr size_t KernelMaxM = 6;  // max # rows the vectorized kernel can process
    static ...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
CvtFloat2Half(
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vreinterpret_f16_f32`

```
        vst1_lane_f32((float32_t*)dest, wide, 0);
        res = vreinterpret_f16_f32(vdup_lane_f32(wide, 1));
        dest += 2;
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vreinterpret_f32_f16`

```
    if ((len & 2) != 0) {
        auto wide = vreinterpret_f32_f16(res);
        vst1_lane_f32((float32_t*)dest, wide, 0);
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vreinterpret_u16_f16`

```
    if ((len & 1) != 0) {
        vst1_lane_u16(dest, vreinterpret_u16_f16(res), 0);
    }
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vst1_lane_f32`

```
        auto wide = vreinterpret_f32_f16(res);
        vst1_lane_f32((float32_t*)dest, wide, 0);
        res = vreinterpret_f16_f32(vdup_lane_f32(wide...
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `vst1_lane_u16`

```
    if ((len & 1) != 0) {
        vst1_lane_u16(dest, vreinterpret_u16_f16(res), 0);
    }
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## W

### `Windows`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `while`

```
{
    while (len >= 4) {
        const auto* srcPtr = reinterpret_cast<const float32x4_t*>(src);
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `wide`

```
    if ((len & 2) != 0) {
        auto wide = vreinterpret_f32_f16(res);
        vst1_lane_f32((float32_t*)dest, wide, 0);
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `with`

```
//
// N.B. The kernel has not been ported to build with the Windows ARM32 toolset.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)

### `written`

```
//
// Define the prototypes of the NEON routines written in assembly.
//
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## Z

### `ZeroMode`

```
        const size_t ldb,
        const bool ZeroMode
        );
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


## _

### `_mlas_fp16_`

```
        const size_t CountK,
        _mlas_fp16_* C,
        size_t ldc,
```

[↑ Back to docs](halfgemm_kernel_neon_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
