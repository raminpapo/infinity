# Keywords Index: qgemm_kernel_default.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_default.cpp`
**Total Keywords:** 90

---


## A

### `AIsSigned`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Accumulator`

```

        int32_t Accumulator = *RowSumBuffer;

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `AlignedCountK`

```
{
    const size_t AlignedCountK = (CountK + MLAS_GEMM_QUANT_KERNEL_DEFAULT::PackedK - 1) &
                                 ~(MLAS_GEMM_QUANT_KERNEL_...
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `auto`

```

        const auto* a = A;

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## B

### `BIsSigned`

```
    int32_t ZeroPointB,
    bool BIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `BitFlipValue`

```

    const uint8_t BitFlipValue = (AIsSigned ? 0x80 : 0);

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `bool`

```
    int32_t ZeroPointA,
    bool AIsSigned
    )
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `buffer`

```
        //
        // Transpose the data from matrix B to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## C

### `ColumnSum`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `CountK`

```
    size_t CountM,
    size_t CountK,
    int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `CountM`

```
    size_t lda,
    size_t CountM,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `CountN`

```
    size_t ldb,
    size_t CountN,
    size_t CountK,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `column`

```
    //
    // Process a single column of matrix B in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `const`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_default.cpp

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## D

### `data`

```
        //
        // Transpose the data from matrix B to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `default`

```

    qgemm_kernel_default.cpp

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## F

### `for`

```

        for (size_t k = 0; k < CountK; k++) {

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `from`

```
        //
        // Transpose the data from matrix B to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## I

### `implements`

```

    This module implements default QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `int32_t`

```
MLAS_FORCEINLINE constexpr
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_default.cpp

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    size_t CountN,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `loop`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template<>
MLAS_FORCEINLINE constexpr
int32_t
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmQuantDispatchDefault = {
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_DEFAULT>,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MLAS_GEMM_QUANT_KERNEL_DEFAULT`

```

struct MLAS_GEMM_QUANT_KERNEL_DEFAULT
{
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(CountM);
    MLAS_UNREFERENCED_PARAMETER(ldc);
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    MLAS_GEMM_QUANT_KERNEL_DEFAULT::PackedAType* D,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    MLAS_GEMM_QUANT_KERNEL_DEFAULT::PackedBType* D,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantDispatchDefault`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmQuantDispatchDefault = {
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_DEFAULT>,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantKernel`

```
size_t
MlasGemmQuantKernel<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    const MLAS_GEMM_QUANT_KERNEL_DEFAULT::PackedAType* A,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmQuantDispatchDefault = {
    MlasGemmQuantOperation<MLAS_GEMM_QUANT_KERNEL_DEFAULT>,
    nullptr,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `matrix`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `module`

```

    This module implements default QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `nullptr`

```

        if (ZeroPointB != nullptr) {
            Accumulator *= *ZeroPointB++;
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
    typedef uint8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `OffsetBType`

```
    typedef uint8_t OffsetAType;
    typedef uint8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## P

### `PackedAType`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef uint8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{ 16, 128, 128 };
};
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Process`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `packed`

```
        //
        // Transpose the data from matrix B to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements default QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_default.cpp

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `qgemm_kernel_default`

```

    qgemm_kernel_default.cpp

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## R

### `RowSum`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `return`

```

    return ZeroPointA;
}
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `row`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## S

### `Strides`

```
    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
    static constexpr MLAS_GEMM_QUANT_ST...
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `single`

```
    //
    // Process a single row of matrix A in a loop.
    //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `size_t`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 4;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{ 16, 128, 128 };
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_QUANT_KERNEL_DEFAULT
{
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## T

### `This`

```

    This module implements default QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `Transpose`

```
        //
        // Transpose the data from matrix B to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `template`

```

template<>
MLAS_FORCEINLINE constexpr
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `typedef`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## U

### `uint8_t`

```
{
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## V

### `void`

```
template<>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## W

### `while`

```

    while (CountM-- > 0) {

```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


## Z

### `ZeroMode`

```
    const int32_t* ZeroPointB,
    bool ZeroMode
    )
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `ZeroPointA`

```
int32_t
MlasGemmQuantFixupZeroPointA<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    int32_t ZeroPointA,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)

### `ZeroPointB`

```
int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_QUANT_KERNEL_DEFAULT>(
    int32_t ZeroPointB,
```

[↑ Back to docs](qgemm_kernel_default_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
