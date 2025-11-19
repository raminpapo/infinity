# Keywords Index: qgemm_kernel_avx2.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_avx2.cpp`
**Total Keywords:** 105

---


## A

### `AIsSigned`

```
    size_t CountN,
    bool AIsSigned,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `AVX2`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `AVX512`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `assembly`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `avx2`

```

    qgemm_kernel_avx2.cpp

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## B

### `BIsSigned`

```
        int32_t* ColumnSumBuffer,
        bool BIsSigned
        );
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `bool`

```
        int32_t* ColumnSumBuffer,
        bool BIsSigned
        );
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `byte`

```
//
// Stores a vector to transpose a 4x4 byte vector using vpshufb.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## C

### `ColumnSumBuffer`

```
        size_t CountK,
        int32_t* ColumnSumBuffer,
        bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `CountK`

```
        size_t CountM,
        size_t CountK,
        int32_t* RowSumBuffer
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `CountM`

```
        size_t lda,
        size_t CountM,
        size_t CountK,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `CountN`

```
        size_t ldb,
        size_t CountN,
        size_t CountK,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `const`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint8_t MlasTranspose4x4BytesAvx[16], 16) =
{ 0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 256, 128 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_avx2.cpp

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## D

### `Define`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## E

### `extern`

```

extern "C" {

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## F

### `false`

```

    return false;
}
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `for`

```

    This module implements QGEMM kernels for avx2.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## G

### `GemmU8S8Kernel`

```
{
    return GetMlasPlatform().GemmU8S8Kernel(A, B, C, PackedCountK, CountM, CountN, ldc,
                                            RowSumBuffer, Co...
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `GemmU8U8Kernel`

```
{
    return GetMlasPlatform().GemmU8U8Kernel(A, B, C, PackedCountK, CountM, CountN, ldc,
                                            RowSumBuffer, Co...
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `GemvU8S8Kernel`

```
    if (!AIsSigned && BIsSigned) {
        GetMlasPlatform().GemvU8S8Kernel(A, B, C, CountK, CountN, ldb);
        return true;
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `GetMlasPlatform`

```
    if (!AIsSigned && BIsSigned) {
        GetMlasPlatform().GemvU8S8Kernel(A, B, C, CountK, CountN, ldb);
        return true;
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## I

### `implements`

```

    This module implements QGEMM kernels for avx2.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `int16_t`

```
    MlasGemmU8U8CopyPackAAvx2(
        int16_t* D,
        const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `int32_t`

```
        size_t CountK,
        int32_t* RowSumBuffer
        );
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `int8_t`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint8_t MlasTranspose4x4BytesAvx[16], 16) =
{ 0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_avx2.cpp

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `kernels`

```

    This module implements QGEMM kernels for avx2.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `lda`

```
        const uint8_t* A,
        size_t lda,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `ldb`

```
        const uint8_t* B,
        size_t ldb,
        size_t CountN,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLASCALL`

```
    void
    MLASCALL
    MlasGemmU8S8CopyPackAAvx2(
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint8_t MlasTranspose4x4BytesAvx[16], 16) =
{ 0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE
bool
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAvx2 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AVX2>,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 256, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_GEMM_U8S8_KERNEL_AVX2`

```

struct MLAS_GEMM_U8S8_KERNEL_AVX2
{
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_GEMM_U8U8_KERNEL_AVX2`

```

struct MLAS_GEMM_U8U8_KERNEL_AVX2
{
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_INTERNAL_DATA`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint8_t MlasTranspose4x4BytesAvx[16], 16) =
{ 0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    MlasGemmU8S8CopyPackAAvx2(D, A, lda, CountM, CountK, RowSumBuffer);
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_U8S8_KERNEL_AVX2>(
    MLAS_GEMM_U8S8_KERNEL_AVX2::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_U8S8_KERNEL_AVX2>(
    MLAS_GEMM_U8S8_KERNEL_AVX2::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8S8_KERNEL_AVX2>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_U8S8_KERNEL_AVX2>(
    const MLAS_GEMM_U8S8_KERNEL_AVX2::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAvx2 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AVX2>,
    MlasGemmQuantPackedOperation<M...
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AVX2>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_U8S8_KERNEL_AVX2>,
    MlasGemmQuantCopyPackB<MLAS_...
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmQuantTryGemvKernel`

```
bool
MlasGemmQuantTryGemvKernel<MLAS_GEMM_U8S8_KERNEL_AVX2>(
    const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmU8S8CopyPackAAvx2`

```
    MLASCALL
    MlasGemmU8S8CopyPackAAvx2(
        uint8_t* D,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmU8S8CopyPackBAvx2`

```
    MLASCALL
    MlasGemmU8S8CopyPackBAvx2(
        uint8_t* D,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmU8S8DispatchAvx2`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAvx2 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8S8_KERNEL_AVX2>,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmU8U8CopyPackAAvx2`

```
    MLASCALL
    MlasGemmU8U8CopyPackAAvx2(
        int16_t* D,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmU8U8CopyPackBAvx2`

```
    MLASCALL
    MlasGemmU8U8CopyPackBAvx2(
        uint8_t* D,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasGemmU8U8DispatchAvx2`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8U8DispatchAvx2 = {
    MlasGemmQuantOperation<MLAS_GEMM_U8U8_KERNEL_AVX2>,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `MlasTranspose4x4BytesAvx`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint8_t MlasTranspose4x4BytesAvx[16], 16) =
{ 0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `module`

```

    This module implements QGEMM kernels for avx2.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef int8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 256, 128 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 256, 128 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 48, 256, 384 };
};
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements QGEMM kernels for avx2.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_avx2.cpp

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `qgemm_kernel_avx2`

```

    qgemm_kernel_avx2.cpp

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## R

### `RowSumBuffer`

```
        size_t CountK,
        int32_t* RowSumBuffer
        );
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `return`

```
        GetMlasPlatform().GemvU8S8Kernel(A, B, C, CountK, CountN, ldb);
        return true;
    }
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## S

### `Stores`

```
//
// Stores a vector to transpose a 4x4 byte vector using vpshufb.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 256, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `size_t`

```
        const uint8_t* A,
        size_t lda,
        size_t CountM,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 24, 256, 128 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `stride`

```
    MLAS_GEMM_U8S8_KERNEL_AVX2::PackedStrides.K,
    6  // assembly kernel M stride
};
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_U8S8_KERNEL_AVX2
{
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## T

### `This`

```

    This module implements QGEMM kernels for avx2.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `transpose`

```
//
// Stores a vector to transpose a 4x4 byte vector using vpshufb.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `true`

```
        GetMlasPlatform().GemvU8S8Kernel(A, B, C, CountK, CountN, ldb);
        return true;
    }
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `typedef`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## U

### `uint8_t`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint8_t MlasTranspose4x4BytesAvx[16], 16) =
{ 0, 4, 8, 12, 1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15 };
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `using`

```
//
// Stores a vector to transpose a 4x4 byte vector using vpshufb.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## V

### `vector`

```
//
// Stores a vector to transpose a 4x4 byte vector using vpshufb.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `void`

```

    void
    MLASCALL
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `vpshufb`

```
//
// Stores a vector to transpose a 4x4 byte vector using vpshufb.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## W

### `written`

```
//
// Define the prototypes of the AVX2/AVX512 routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


## Z

### `ZeroMode`

```
    const int32_t* ZeroPointB,
    bool ZeroMode
    )
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)

### `ZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_U8S8_KERNEL_AVX2>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_avx2_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
