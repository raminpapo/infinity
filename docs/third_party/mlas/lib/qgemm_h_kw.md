# Keywords Index: qgemm.h

**Source:** `third_party/mlas/lib/qgemm.h`
**Total Keywords:** 324

---


## A

### `AIsSigned`

```
    size_t CountN,
    bool AIsSigned,
    bool BIsSigned
```

[↑ Back to docs](qgemm_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_h_docs.md)

### `AlignedN`

```

    size_t AlignedN = (N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) & ~(MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1);

```

[↑ Back to docs](qgemm_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Apply`

```
                //
                // Apply the global depth value constant without the ZeroPointB scaling from:
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](qgemm_h_docs.md)

### `against`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `also`

```

    It also includes the dispatcher logics.

```

[↑ Back to docs](qgemm_h_docs.md)

### `and`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `applied`

```
                //
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or i...
```

[↑ Back to docs](qgemm_h_docs.md)

### `are`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `assembly`

```
/**
 * @brief Usually a wrapper of assembly/intrinsic kernel
 *        of symmetric quant gemm
```

[↑ Back to docs](qgemm_h_docs.md)

### `auto`

```

    auto pa = PanelA;
    size_t RowsRemaining = RangeCountM;
```

[↑ Back to docs](qgemm_h_docs.md)


## B

### `BIsSigned`

```
    bool AIsSigned,
    bool BIsSigned
)
```

[↑ Back to docs](qgemm_h_docs.md)

### `BigOperation`

```
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM_OPERATION* BigOperation; /// runn...
```

[↑ Back to docs](qgemm_h_docs.md)

### `below`

```

    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
```

[↑ Back to docs](qgemm_h_docs.md)

### `big`

```
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM_OPERATION* BigOperation; /// runn...
```

[↑ Back to docs](qgemm_h_docs.md)

### `bit`

```
    //
    // Fixup the sign bit of the per-matrix zero point offset of matrix A if the
    // kernel requires signed data.
```

[↑ Back to docs](qgemm_h_docs.md)

### `bool`

```
MLAS_FORCEINLINE
bool
MlasGemmQuantTryGemvKernel(
```

[↑ Back to docs](qgemm_h_docs.md)

### `brief`

```
/**
 * @brief Usually a wrapper of assembly/intrinsic kernel
 *        of symmetric quant gemm
```

[↑ Back to docs](qgemm_h_docs.md)

### `buffer`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `bufsize`

```

    constexpr size_t bufsize = std::max(packASize + packBSize, packedASize) + rowSumSize + colSumSize + zpbSize;

```

[↑ Back to docs](qgemm_h_docs.md)


## C

### `Column`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_h_docs.md)

### `ColumnSumBuffer`

```
    size_t CountK,
    int32_t* ColumnSumBuffer,
    bool BIsSigned
```

[↑ Back to docs](qgemm_h_docs.md)

### `ColumnSumVector`

```
 * @param lda                 Row stride of A
 * @param ColumnSumVector     Column sum of B scaled by zero point A
 * @return                    Numbe...
```

[↑ Back to docs](qgemm_h_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `CopyPackBRoutine`

```
    MLAS_GEMM_QUANT_OPERATION* PackedOperation;
    MLAS_GEMM_QUANT_COPY_PACKB_ROUTINE* CopyPackBRoutine;
    size_t PackedK;
```

[↑ Back to docs](qgemm_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `CountK`

```
    int32_t* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](qgemm_h_docs.md)

### `CountM`

```
    size_t lda,
    size_t CountM,
    size_t CountK,
```

[↑ Back to docs](qgemm_h_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    bool AIsSigned,
```

[↑ Back to docs](qgemm_h_docs.md)

### `check`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `column`

```
 * @param CountM              Number of rows to process
 * @param CountN              Number of columns to process
 * @param ldc                 Row s...
```

[↑ Back to docs](qgemm_h_docs.md)

### `columns`

```
 * @param CountM              Number of rows to process
 * @param CountN              Number of columns to process
 * @param ldc                 Row s...
```

[↑ Back to docs](qgemm_h_docs.md)

### `const`

```
MlasGemmQuantTryGemvKernel(
    const uint8_t* A,
    const uint8_t* B,
```

[↑ Back to docs](qgemm_h_docs.md)

### `constant`

```
                //
                // Apply the global depth value constant without the ZeroPointB scaling from:
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `constexpr`

```
template <typename KernelType>
MLAS_FORCEINLINE constexpr
int32_t
```

[↑ Back to docs](qgemm_h_docs.md)

### `containing`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_h_docs.md)

### `cores`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)

### `cstdlib`

```
#include <string>
#include <cstdlib>

```

[↑ Back to docs](qgemm_h_docs.md)


## D

### `Data`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
    const size_t RangeStartM,
```

[↑ Back to docs](qgemm_h_docs.md)

### `Define`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](qgemm_h_docs.md)

### `data`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `default`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `defined`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_LARCH64)
    if (!AIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `defines`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `depth`

```
                //
                // Apply the global depth value constant without the ZeroPointB scaling from:
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `device`

```
        ss << "Quant GEMM format: AIsSigned(" << AIsSigned << "), BIsSigned(" << BIsSigned
           << ") is not supported on this device";
        ...
```

[↑ Back to docs](qgemm_h_docs.md)

### `dimension`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `dispatch`

```

    It also includes the dispatcher logics.

```

[↑ Back to docs](qgemm_h_docs.md)

### `dispatcher`

```

    It also includes the dispatcher logics.

```

[↑ Back to docs](qgemm_h_docs.md)

### `drivers`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)


## E

### `Extract`

```
    //
    // Extract the pointer to the column sum buffer from the packed matrix.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `each`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `either`

```
                //
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or i...
```

[↑ Back to docs](qgemm_h_docs.md)

### `elif`

```
    }
#elif defined(MLAS_TARGET_ARM64)
    if(BIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `else`

```
        }
        else {
            GemmQuantDispatch = GetMlasPlatform().GemmU8U8Dispatch;
```

[↑ Back to docs](qgemm_h_docs.md)

### `endif`

```
    }
#endif

```

[↑ Back to docs](qgemm_h_docs.md)


## F

### `Fill`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `Fixup`

```
    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
        MlasGemmQuantFixupZeroPoi...
```

[↑ Back to docs](qgemm_h_docs.md)

### `factored`

```
                //
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or i...
```

[↑ Back to docs](qgemm_h_docs.md)

### `false`

```

    return false;
}
```

[↑ Back to docs](qgemm_h_docs.md)

### `fill_n`

```
        if (k > 0) {
            std::fill_n(ColumnSumBuffer, Strides.N, 0);
        }
```

[↑ Back to docs](qgemm_h_docs.md)

### `for`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `format`

```
    // Fixup the sign bit of the per-matrix zero point offset of matrix B if the
    // data is the opposite format of the kernel implementation. This...
```

[↑ Back to docs](qgemm_h_docs.md)

### `from`

```
 * @param C                   Result matrix
 * @param PackedCountK        Number of packed rows from B
 * @param CountM              Number of rows to...
```

[↑ Back to docs](qgemm_h_docs.md)

### `function`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `functions`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)


## G

### `GEMM`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `GEMV`

```
    //
    // Try to use a GEMV kernel if supported by this kernel type.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `GemmQuantDispatch`

```
{
    const MLAS_GEMM_QUANT_DISPATCH* GemmQuantDispatch = nullptr;

```

[↑ Back to docs](qgemm_h_docs.md)

### `GemmS8S8Dispatch`

```
    if(BIsSigned) {
        GemmQuantDispatch = AIsSigned ? GetMlasPlatform().GemmS8S8Dispatch : GetMlasPlatform().GemmU8S8Dispatch;
    } else if(!AI...
```

[↑ Back to docs](qgemm_h_docs.md)

### `GemmU8S8Dispatch`

```
        if (BIsSigned) {
            GemmQuantDispatch = GetMlasPlatform().GemmU8S8Dispatch;
        }
```

[↑ Back to docs](qgemm_h_docs.md)

### `GemmU8U8Dispatch`

```
        else {
            GemmQuantDispatch = GetMlasPlatform().GemmU8U8Dispatch;
        }
```

[↑ Back to docs](qgemm_h_docs.md)

### `GemmU8X8Dispatch`

```
    if(BIsSigned || !AIsSigned) {
        GemmQuantDispatch = &MlasGemmU8X8DispatchNeon;
    }
```

[↑ Back to docs](qgemm_h_docs.md)

### `GetMlasPlatform`

```
        if (BIsSigned) {
            GemmQuantDispatch = GetMlasPlatform().GemmU8S8Dispatch;
        }
```

[↑ Back to docs](qgemm_h_docs.md)

### `gemm`

```

    qgemm.h

```

[↑ Back to docs](qgemm_h_docs.md)

### `get`

```

    uint8_t* p = ThreadedBufHolder.get();
    typename KernelType::PackedAType* PanelA =
```

[↑ Back to docs](qgemm_h_docs.md)

### `global`

```
                //
                // Apply the global depth value constant without the ZeroPointB scaling from:
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `guard`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)


## H

### `hand`

```
 * @tparam KernelType
 * @param A                   Left hand side matrix
 * @param B                   Prepacked right hand side matrix
```

[↑ Back to docs](qgemm_h_docs.md)

### `helper`

```
    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.

```

[↑ Back to docs](qgemm_h_docs.md)


## I

### `Input`

```
    int32_t* Output,
    const int32_t* Input,
    size_t N,
```

[↑ Back to docs](qgemm_h_docs.md)

### `IsAccumulateMode`

```
        Data->ZeroPointB + RangeStartN : nullptr;
    bool IsAccumulateMode = Shape->IsAccumulateMode;

```

[↑ Back to docs](qgemm_h_docs.md)

### `ignored`

```
    // data is the opposite format of the kernel implementation. This value is
    // ignored if per-column zero point offsets are used instead.
    /...
```

[↑ Back to docs](qgemm_h_docs.md)

### `implement`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `implementation`

```
    // Fixup the sign bit of the per-matrix zero point offset of matrix B if the
    // data is the opposite format of the kernel implementation. This...
```

[↑ Back to docs](qgemm_h_docs.md)

### `implements`

```

    This routine implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `include`

```

    It also includes the dispatcher logics.

```

[↑ Back to docs](qgemm_h_docs.md)

### `includes`

```

    It also includes the dispatcher logics.

```

[↑ Back to docs](qgemm_h_docs.md)

### `index`

```

    RangeStartM - Supplies the starting row index to output.

```

[↑ Back to docs](qgemm_h_docs.md)

### `inline`

```

inline
void
```

[↑ Back to docs](qgemm_h_docs.md)

### `input`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_h_docs.md)

### `inside`

```
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or inside the kernel fo...
```

[↑ Back to docs](qgemm_h_docs.md)

### `instead`

```
    // data is the opposite format of the kernel implementation. This value is
    // ignored if per-column zero point offsets are used instead.
    /...
```

[↑ Back to docs](qgemm_h_docs.md)

### `int32_t`

```
    size_t ldb,
    int32_t* C,
    size_t CountK,
```

[↑ Back to docs](qgemm_h_docs.md)

### `int8_t`

```
MlasGemmQuantTryGemvKernel(
    const uint8_t* A,
    const uint8_t* B,
```

[↑ Back to docs](qgemm_h_docs.md)

### `integer`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `intrinsic`

```
/**
 * @brief Usually a wrapper of assembly/intrinsic kernel
 *        of symmetric quant gemm
```

[↑ Back to docs](qgemm_h_docs.md)

### `invalid_argument`

```
           << ") is not supported on this device";
        MLAS_THROW_EX(std::invalid_argument, ss.str());
    }
```

[↑ Back to docs](qgemm_h_docs.md)


## K

### `KernelType`

```

template<typename KernelType>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_h_docs.md)

### `kernel`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)


## L

### `Left`

```
 * @tparam KernelType
 * @param A                   Left hand side matrix
 * @param B                   Prepacked right hand side matrix
```

[↑ Back to docs](qgemm_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_h_docs.md)

### `LitOperation`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)

### `layout`

```

    Data  - Supplies the structure containing the GEMM input and output data layout

```

[↑ Back to docs](qgemm_h_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_h_docs.md)

### `ldb`

```
    const uint8_t* B,
    size_t ldb,
    int32_t* C,
```

[↑ Back to docs](qgemm_h_docs.md)

### `ldc`

```
    size_t CountN,
    size_t ldc,
    const int32_t* RowSumBuffer,
```

[↑ Back to docs](qgemm_h_docs.md)

### `little`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)

### `load`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)

### `local`

```
            //
            // Copy a panel of matrix B to a local packed buffer.
            //
```

[↑ Back to docs](qgemm_h_docs.md)

### `logics`

```

    It also includes the dispatcher logics.

```

[↑ Back to docs](qgemm_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_FORCEINLINE`

```
template<typename KernelType>
MLAS_FORCEINLINE
bool
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_GEMM_QUANT_COPY_PACKB_ROUTINE`

```
void
(MLAS_GEMM_QUANT_COPY_PACKB_ROUTINE)(
    uint8_t* D,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_GEMM_QUANT_DATA_PARAMS`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
    const size_t RangeStartM,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

struct MLAS_GEMM_QUANT_DISPATCH {
    MLAS_GEMM_QUANT_OPERATION* Operation;
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_GEMM_QUANT_OPERATION`

```
void
(MLAS_GEMM_QUANT_OPERATION)(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_GEMM_QUANT_SHAPE_PARAMS`

```
MlasGemmQuantOperation(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```

struct MLAS_GEMM_QUANT_STRIDES {
    size_t M;
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_QGEMM_STRIDEN_THREAD_ALIGN`

```

    size_t AlignedN = (N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) & ~(MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1);

```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_SYMM_QGEMM_DATA_PARAMS`

```
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_SYMM_QGEMM_DATA_PARAMS* Data,
    const size_t RangeStartM,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_SYMM_QGEMM_DISPATCH`

```

struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_SYMM_QGEMM_OPERATION`

```
void
(MLAS_SYMM_QGEMM_OPERATION)(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_LARCH64)
    if (!AIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_ARM`

```
    }
#elif defined(MLAS_TARGET_ARM64)
    if(BIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_ARM64`

```
    }
#elif defined(MLAS_TARGET_ARM64)
    if(BIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_ARM64EC`

```
    }
#elif defined(MLAS_TARGET_ARM64EC) || (defined(MLAS_TARGET_ARM) && !defined(_MSC_VER))
    if(BIsSigned || !AIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_LARCH64`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_LARCH64)
    if (!AIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_POWER`

```
    }
#elif defined(MLAS_TARGET_POWER) && defined(__linux__)  && defined(POWER10) && \
    ((defined(__GNUC__) && ((__GNUC__ > 10) || (__GNUC__== 10 &...
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_TARGET_WASM_SIMD`

```
    }
#elif defined(MLAS_TARGET_WASM_SIMD)
    if (!AIsSigned) {
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_THROW_EX`

```
           << ") is not supported on this device";
        MLAS_THROW_EX(std::invalid_argument, ss.str());
    }
```

[↑ Back to docs](qgemm_h_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(A);
    MLAS_UNREFERENCED_PARAMETER(B);
```

[↑ Back to docs](qgemm_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemm8X8DispatchPOWER10`

```
    (defined(__clang__) && (__clang_major__ >= 12)))
    if (GetMlasPlatform().GemmU8X8Dispatch == &MlasGemm8X8DispatchPOWER10) {
        GemmQuantDis...
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantCopyPackA`

```
        MlasGemmQuantFixupZeroPointB
        MlasGemmQuantCopyPackA
        MlasGemmQuantCopyPackB
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantCopyPackB`

```
        MlasGemmQuantCopyPackA
        MlasGemmQuantCopyPackB
        MlasGemmQuantKernel
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantDispatchDefault`

```
    if (!AIsSigned || BIsSigned) {
        GemmQuantDispatch = &MlasGemmQuantDispatchDefault;
    }
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantFixupZeroPointA`

```
    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
        MlasGemmQuantFixupZeroPoi...
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
        MlasGemmQuantFixupZeroPointA
        MlasGemmQuantFixupZeroPointB
        MlasGemmQuantCopyPackA
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantGetDispatch`

```
const MLAS_GEMM_QUANT_DISPATCH*
MlasGemmQuantGetDispatch(
    bool AIsSigned,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantKernel`

```
        MlasGemmQuantCopyPackB
        MlasGemmQuantKernel
    Specialization of MlasGemmQuantTryGemvKernel is optional.
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantOperation`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantPackedOperation`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantScaleSumBuffer`

```
    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.

```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantThreadInit`

```
void
MlasGemmQuantThreadInit()
{
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmQuantTryGemvKernel`

```
        MlasGemmQuantKernel
    Specialization of MlasGemmQuantTryGemvKernel is optional.

```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmU8X8DispatchNeon`

```
    if(BIsSigned || !AIsSigned) {
        GemmQuantDispatch = &MlasGemmU8X8DispatchNeon;
    }
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasGemmU8X8DispatchWasmSimd`

```
    if (!AIsSigned) {
        GemmQuantDispatch = &MlasGemmU8X8DispatchWasmSimd;
    }
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasSymmQGemmKernel`

```
size_t
MlasSymmQGemmKernel(
    const int8_t* A,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasSymmQGemmPackedOperation`

```
void
MlasSymmQGemmPackedOperation(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
```

[↑ Back to docs](qgemm_h_docs.md)

### `MlasThreadedBufAlloc`

```

    MlasThreadedBufAlloc(bufsize);
}
```

[↑ Back to docs](qgemm_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_h_docs.md)

### `makes`

```
    //
    // ZeroPointB is zero, which makes this much simpler
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `matrix`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `max`

```

    constexpr size_t bufsize = std::max(packASize + packBSize, packedASize) + rowSumSize + colSumSize + zpbSize;

```

[↑ Back to docs](qgemm_h_docs.md)

### `memory`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)

### `min`

```

        CountK = std::min(K - k, Strides.K);

```

[↑ Back to docs](qgemm_h_docs.md)

### `misaligned`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](qgemm_h_docs.md)

### `module`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `much`

```
    //
    // ZeroPointB is zero, which makes this much simpler
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `multiply`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Number`

```
 * @param C                   Result matrix
 * @param PackedCountK        Number of packed rows from B
 * @param CountM              Number of rows to...
```

[↑ Back to docs](qgemm_h_docs.md)

### `narrow`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)

### `need`

```

    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
```

[↑ Back to docs](qgemm_h_docs.md)

### `new`

```

    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
```

[↑ Back to docs](qgemm_h_docs.md)

### `not`

```
        ss << "Quant GEMM format: AIsSigned(" << AIsSigned << "), BIsSigned(" << BIsSigned
           << ") is not supported on this device";
        ...
```

[↑ Back to docs](qgemm_h_docs.md)

### `nullptr`

```
    const uint8_t* PackedZeroPointB = Data->PerColumnZeroPoints ?
        Data->ZeroPointB + RangeStartN : nullptr;
    bool IsAccumulateMode = Shape-...
```

[↑ Back to docs](qgemm_h_docs.md)

### `num`

```

    RangeCountM - Supplies the number of rows to output.

```

[↑ Back to docs](qgemm_h_docs.md)

### `number`

```

    RangeCountM - Supplies the number of rows to output.

```

[↑ Back to docs](qgemm_h_docs.md)


## O

### `OffsetAType`

```

    int32_t ZeroPointA = typename KernelType::OffsetAType(Data->ZeroPointA);
    int32_t ZeroPointB = typename KernelType::OffsetBType(*Data->ZeroPoi...
```

[↑ Back to docs](qgemm_h_docs.md)

### `OffsetBType`

```

        ZeroPointB = typename KernelType::OffsetBType(PackedZeroPointB[n]);
        ZeroPointB = MlasGemmQuantFixupZeroPointB<KernelType>(ZeroPointB,...
```

[↑ Back to docs](qgemm_h_docs.md)

### `Operation`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `Output`

```
MlasGemmQuantScaleSumBuffer(
    int32_t* Output,
    const int32_t* Input,
```

[↑ Back to docs](qgemm_h_docs.md)

### `OutputProcessor`

```
        (ZeroPointA == 0) && (PackedZeroPointB == nullptr) && (ZeroPointB == 0) &&
        (Data->OutputProcessor == nullptr)) {
        if (MlasGemmQ...
```

[↑ Back to docs](qgemm_h_docs.md)

### `offset`

```
    //
    // Fixup the sign bit of the per-matrix zero point offset of matrix A if the
    // kernel requires signed data.
```

[↑ Back to docs](qgemm_h_docs.md)

### `offsets`

```
    // data is the opposite format of the kernel implementation. This value is
    // ignored if per-column zero point offsets are used instead.
    /...
```

[↑ Back to docs](qgemm_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](qgemm_h_docs.md)

### `operation`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `opposite`

```
    // Fixup the sign bit of the per-matrix zero point offset of matrix B if the
    // data is the opposite format of the kernel implementation. This...
```

[↑ Back to docs](qgemm_h_docs.md)

### `optional`

```
        MlasGemmQuantKernel
    Specialization of MlasGemmQuantTryGemvKernel is optional.

```

[↑ Back to docs](qgemm_h_docs.md)

### `out`

```

Routine Description:

```

[↑ Back to docs](qgemm_h_docs.md)

### `output`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_h_docs.md)


## P

### `POWER10`

```
    }
#elif defined(MLAS_TARGET_POWER) && defined(__linux__)  && defined(POWER10) && \
    ((defined(__GNUC__) && ((__GNUC__ > 10) || (__GNUC__== 10 &...
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedAType`

```
MlasGemmQuantCopyPackA(
    typename KernelType::PackedAType* D,
    const uint8_t* A,
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedB`

```
MlasGemmQuantCopyPackB(
    typename KernelType::PackedBType* D,
    const uint8_t* B,
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedBType`

```
MlasGemmQuantCopyPackB(
    typename KernelType::PackedBType* D,
    const uint8_t* B,
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedColumnSumBuffer`

```
        (Shape->N + MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1) & ~(MLAS_QGEMM_STRIDEN_THREAD_ALIGN - 1);
    const int32_t* PackedColumnSumBuffer = (const i...
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedK`

```

        const size_t PackedCountK = (CountK + KernelType::PackedK - 1) / KernelType::PackedK;

```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedOperation`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedStrideK`

```
    size_t PackedK;
    size_t PackedStrideK;
    size_t StrideM;
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedStrides`

```

    constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides = KernelType::PackedStrides;
    constexpr size_t packedASize =
```

[↑ Back to docs](qgemm_h_docs.md)

### `PackedZeroPointB`

```
MlasGemmQuantFixupZeroPointB(
    const uint8_t* PackedZeroPointB,
    int32_t* ZeroPointBBuffer,
```

[↑ Back to docs](qgemm_h_docs.md)

### `PanelA`

```
    uint8_t* p = ThreadedBufHolder.get();
    typename KernelType::PackedAType* PanelA =
        reinterpret_cast<typename KernelType::PackedAType*>(p...
```

[↑ Back to docs](qgemm_h_docs.md)

### `PanelB`

```
    p += packASize;
    typename KernelType::PackedBType* PanelB =
        reinterpret_cast<typename KernelType::PackedBType*>(p);
```

[↑ Back to docs](qgemm_h_docs.md)

### `PerColumnZeroPoints`

```
    int32_t* C = Data->C + RangeStartM * ldc + RangeStartN;
    const uint8_t* PackedZeroPointB = Data->PerColumnZeroPoints ?
        Data->ZeroPointB...
```

[↑ Back to docs](qgemm_h_docs.md)

### `PostProcess`

```
                bool ZeroMode = (k == 0) && !IsAccumulateMode;
                bool PostProcess = (k + CountK == K);

```

[↑ Back to docs](qgemm_h_docs.md)

### `Prepacked`

```
 * @param A                   Left hand side matrix
 * @param B                   Prepacked right hand side matrix
 * @param C                   Resul...
```

[↑ Back to docs](qgemm_h_docs.md)

### `Process`

```
        (ZeroPointA == 0) && (PackedZeroPointB == nullptr) && (ZeroPointB == 0) &&
        (Data->OutputProcessor == nullptr)) {
        if (MlasGemmQ...
```

[↑ Back to docs](qgemm_h_docs.md)

### `packed`

```
 * @param A                   Left hand side matrix
 * @param B                   Prepacked right hand side matrix
 * @param C                   Resul...
```

[↑ Back to docs](qgemm_h_docs.md)

### `panel`

```
            //
            // Copy a panel of matrix B to a local packed buffer.
            //
```

[↑ Back to docs](qgemm_h_docs.md)

### `param`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `parameters`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `per`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `point`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `pointer`

```
    //
    // Extract the pointer to the column sum buffer from the packed matrix.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](qgemm_h_docs.md)

### `process`

```
 * @param PackedCountK        Number of packed rows from B
 * @param CountM              Number of rows to process
 * @param CountN              Numbe...
```

[↑ Back to docs](qgemm_h_docs.md)

### `processed`

```
 * @param ColumnSumVector     Column sum of B scaled by zero point A
 * @return                    Number of rows processed
*/
```

[↑ Back to docs](qgemm_h_docs.md)


## Q

### `QGEMM`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `Quant`

```
    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
        MlasGemmQuantFixupZeroPoi...
```

[↑ Back to docs](qgemm_h_docs.md)

### `Quantized`

```
/**
 * @brief Operation for Quantized GEMM where B is symmetrically
 *          quantized and packed matrix
```

[↑ Back to docs](qgemm_h_docs.md)

### `qgemm`

```

    qgemm.h

```

[↑ Back to docs](qgemm_h_docs.md)

### `quant`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)

### `quantization`

```
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or inside the kernel fo...
```

[↑ Back to docs](qgemm_h_docs.md)

### `quantized`

```
    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](qgemm_h_docs.md)


## R

### `RangeCountM`

```
    const size_t RangeStartM,
    const size_t RangeCountM,
    const size_t RangeStartN,
```

[↑ Back to docs](qgemm_h_docs.md)

### `RangeCountN`

```
    const size_t RangeStartN,
    const size_t RangeCountN
    )
```

[↑ Back to docs](qgemm_h_docs.md)

### `RangeStartM`

```
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
    const size_t RangeStartM,
    const size_t RangeCountM,
```

[↑ Back to docs](qgemm_h_docs.md)

### `RangeStartN`

```
    const size_t RangeCountM,
    const size_t RangeStartN,
    const size_t RangeCountN
```

[↑ Back to docs](qgemm_h_docs.md)

### `Result`

```
 * @param B                   Prepacked right hand side matrix
 * @param C                   Result matrix
 * @param PackedCountK        Number of pac...
```

[↑ Back to docs](qgemm_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](qgemm_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](qgemm_h_docs.md)

### `Row`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_h_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned
```

[↑ Back to docs](qgemm_h_docs.md)

### `RowSums`

```
                typename KernelType::PackedAType* pa = PanelA;
                int32_t* RowSums = RowSumBuffer;
                size_t RowsRemaining =...
```

[↑ Back to docs](qgemm_h_docs.md)

### `RowsHandled`

```

                    size_t RowsHandled = MlasGemmQuantKernel<KernelType>(
                        pa,
```

[↑ Back to docs](qgemm_h_docs.md)

### `RowsRemaining`

```
                int32_t* RowSums = RowSumBuffer;
                size_t RowsRemaining = CountM;

```

[↑ Back to docs](qgemm_h_docs.md)

### `reinterpret_cast`

```
    typename KernelType::PackedAType* PanelA =
        reinterpret_cast<typename KernelType::PackedAType*>(p);
    p += packASize;
```

[↑ Back to docs](qgemm_h_docs.md)

### `requires`

```
    // Fixup the sign bit of the per-matrix zero point offset of matrix A if the
    // kernel requires signed data.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `return`

```

    return false;
}
```

[↑ Back to docs](qgemm_h_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](qgemm_h_docs.md)

### `routine`

```

    This routine implements the quantized integer matrix/matrix multiply
    operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `row`

```
 * @param C                   Result matrix
 * @param PackedCountK        Number of packed rows from B
 * @param CountM              Number of rows to...
```

[↑ Back to docs](qgemm_h_docs.md)

### `rows`

```
 * @param C                   Result matrix
 * @param PackedCountK        Number of packed rows from B
 * @param CountM              Number of rows to...
```

[↑ Back to docs](qgemm_h_docs.md)

### `running`

```
struct MLAS_SYMM_QGEMM_DISPATCH {
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM...
```

[↑ Back to docs](qgemm_h_docs.md)


## S

### `Scale`

```
    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Shape`

```
MlasGemmQuantOperation(
    const MLAS_GEMM_QUANT_SHAPE_PARAMS* Shape,
    const MLAS_GEMM_QUANT_DATA_PARAMS* Data,
```

[↑ Back to docs](qgemm_h_docs.md)

### `Specialization`

```
        MlasGemmQuantKernel
    Specialization of MlasGemmQuantTryGemvKernel is optional.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `StrideM`

```
    size_t PackedStrideK;
    size_t StrideM;
};
```

[↑ Back to docs](qgemm_h_docs.md)

### `Strides`

```
{
    constexpr MLAS_GEMM_QUANT_STRIDES Strides = KernelType::Strides;
    constexpr size_t packASize =
```

[↑ Back to docs](qgemm_h_docs.md)

### `SumBuffer`

```
    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.

```

[↑ Back to docs](qgemm_h_docs.md)

### `Supplies`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_h_docs.md)

### `scaled`

```
 * @param lda                 Row stride of A
 * @param ColumnSumVector     Column sum of B scaled by zero point A
 * @return                    Numbe...
```

[↑ Back to docs](qgemm_h_docs.md)

### `scaling`

```
                //
                // Apply the global depth value constant without the ZeroPointB scaling from:
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `set`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `shapes`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_h_docs.md)

### `shared`

```

    MlasGemmQuantOperation and MlasGemmQuantPackedOperation are shared kernel drivers.
    MlasGemmQuantScaleSumBuffer is a helper function.
```

[↑ Back to docs](qgemm_h_docs.md)

### `side`

```
 * @tparam KernelType
 * @param A                   Left hand side matrix
 * @param B                   Prepacked right hand side matrix
```

[↑ Back to docs](qgemm_h_docs.md)

### `sign`

```
    //
    // Fixup the sign bit of the per-matrix zero point offset of matrix A if the
    // kernel requires signed data.
```

[↑ Back to docs](qgemm_h_docs.md)

### `signed`

```
    // Fixup the sign bit of the per-matrix zero point offset of matrix A if the
    // kernel requires signed data.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `simpler`

```
    //
    // ZeroPointB is zero, which makes this much simpler
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `size_t`

```
struct MLAS_GEMM_QUANT_STRIDES {
    size_t M;
    size_t N;
```

[↑ Back to docs](qgemm_h_docs.md)

### `sizeof`

```
    constexpr size_t packASize =
        UpAlignSize(Strides.M * Strides.K * sizeof(typename KernelType::PackedAType));
    constexpr size_t packBSize...
```

[↑ Back to docs](qgemm_h_docs.md)

### `slice`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `slots`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `specialized`

```

    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
```

[↑ Back to docs](qgemm_h_docs.md)

### `sstream`

```

#include <sstream>
#include <string>
```

[↑ Back to docs](qgemm_h_docs.md)

### `starting`

```

    RangeStartM - Supplies the starting row index to output.

```

[↑ Back to docs](qgemm_h_docs.md)

### `std`

```
#include <string>
#include <cstdlib>

```

[↑ Back to docs](qgemm_h_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](qgemm_h_docs.md)

### `stride`

```
 * @param CountN              Number of columns to process
 * @param ldc                 Row stride of C
 * @param lda                 Row stride of A
```

[↑ Back to docs](qgemm_h_docs.md)

### `striding`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `string`

```
#include <sstream>
#include <string>
#include <cstdlib>
```

[↑ Back to docs](qgemm_h_docs.md)

### `stringstream`

```
    if (nullptr == GemmQuantDispatch) {
        std::stringstream ss;
        ss << "Quant GEMM format: AIsSigned(" << AIsSigned << "), BIsSigned(" <<...
```

[↑ Back to docs](qgemm_h_docs.md)

### `struct`

```

struct MLAS_GEMM_QUANT_STRIDES {
    size_t M;
```

[↑ Back to docs](qgemm_h_docs.md)

### `structure`

```

    Shape - Supplies the structure containing the GEMM input and output shapes.

```

[↑ Back to docs](qgemm_h_docs.md)

### `sum`

```
 * @param lda                 Row stride of A
 * @param ColumnSumVector     Column sum of B scaled by zero point A
 * @return                    Numbe...
```

[↑ Back to docs](qgemm_h_docs.md)

### `sums`

```
                //
                // Scale the row sums by the per-matrix zero point offset of matrix B.
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `supported`

```
    //
    // Try to use a GEMV kernel if supported by this kernel type.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `symmetric`

```
 * @brief Usually a wrapper of assembly/intrinsic kernel
 *        of symmetric quant gemm
 * @tparam KernelType
```

[↑ Back to docs](qgemm_h_docs.md)

### `symmetrically`

```
/**
 * @brief Operation for Quantized GEMM where B is symmetrically
 *          quantized and packed matrix
```

[↑ Back to docs](qgemm_h_docs.md)


## T

### `The`

```
                //
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or i...
```

[↑ Back to docs](qgemm_h_docs.md)

### `This`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `ThreadedBufHolder`

```

    uint8_t* p = ThreadedBufHolder.get();
    typename KernelType::PackedAType* PanelA =
```

[↑ Back to docs](qgemm_h_docs.md)

### `Try`

```
        MlasGemmQuantKernel
    Specialization of MlasGemmQuantTryGemvKernel is optional.

```

[↑ Back to docs](qgemm_h_docs.md)

### `template`

```

    This module defines the set of template functions to implement a kernel of
    quantized integer matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](qgemm_h_docs.md)

### `term`

```
                //
                // The ZeroPointB term is factored out and either applied below for per-matrix
                // quantization or i...
```

[↑ Back to docs](qgemm_h_docs.md)

### `that`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_h_docs.md)

### `this`

```
    //
    // Try to use a GEMV kernel if supported by this kernel type.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `through`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `time`

```
    MLAS_GEMM_QUANT_COPY_PACKB_ROUTINE* CopyPackBRoutine;
    size_t StrideM; /**< num of rows processed by kernel at a time */
    size_t PackedK;
```

[↑ Back to docs](qgemm_h_docs.md)

### `tools`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `tparam`

```
 *        of symmetric quant gemm
 * @tparam KernelType
 * @param A                   Left hand side matrix
```

[↑ Back to docs](qgemm_h_docs.md)

### `type`

```

template<typename KernelType>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_h_docs.md)

### `typedef`

```

typedef
void
```

[↑ Back to docs](qgemm_h_docs.md)

### `typename`

```

template<typename KernelType>
MLAS_FORCEINLINE
```

[↑ Back to docs](qgemm_h_docs.md)


## U

### `UpAlignSize`

```
    constexpr size_t packASize =
        UpAlignSize(Strides.M * Strides.K * sizeof(typename KernelType::PackedAType));
    constexpr size_t packBSize...
```

[↑ Back to docs](qgemm_h_docs.md)

### `Usually`

```
/**
 * @brief Usually a wrapper of assembly/intrinsic kernel
 *        of symmetric quant gemm
```

[↑ Back to docs](qgemm_h_docs.md)

### `uint8_t`

```
MlasGemmQuantTryGemvKernel(
    const uint8_t* A,
    const uint8_t* B,
```

[↑ Back to docs](qgemm_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_h_docs.md)

### `uninitialized`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `usage`

```
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `use`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)

### `used`

```
//
// Define the default striding parameters used for the quantized integer
// matrix/matrix multiply operation.
```

[↑ Back to docs](qgemm_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](qgemm_h_docs.md)

### `value`

```
    // Fixup the sign bit of the per-matrix zero point offset of matrix B if the
    // data is the opposite format of the kernel implementation. This...
```

[↑ Back to docs](qgemm_h_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
MlasGemmQuantFixupZeroPointB(
```

[↑ Back to docs](qgemm_h_docs.md)


## W

### `where`

```
/**
 * @brief Operation for Quantized GEMM where B is symmetrically
 *          quantized and packed matrix
```

[↑ Back to docs](qgemm_h_docs.md)

### `which`

```
    //
    // ZeroPointB is zero, which makes this much simpler
    //
```

[↑ Back to docs](qgemm_h_docs.md)

### `while`

```

                while (RowsRemaining > 0) {

```

[↑ Back to docs](qgemm_h_docs.md)

### `wider`

```
    MLAS_SYMM_QGEMM_OPERATION* LitOperation; /// running on little cores with narrow memory load
    MLAS_SYMM_QGEMM_OPERATION* BigOperation; /// runn...
```

[↑ Back to docs](qgemm_h_docs.md)

### `with`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `without`

```
                //
                // Apply the global depth value constant without the ZeroPointB scaling from:
                //
```

[↑ Back to docs](qgemm_h_docs.md)

### `wrapper`

```
/**
 * @brief Usually a wrapper of assembly/intrinsic kernel
 *        of symmetric quant gemm
```

[↑ Back to docs](qgemm_h_docs.md)


## Z

### `ZeroMode`

```
    const int32_t* ZeroPointB,
    bool ZeroMode
);
```

[↑ Back to docs](qgemm_h_docs.md)

### `ZeroPointA`

```
    To implement a new kernel, template functions below need to be specialized:
        MlasGemmQuantFixupZeroPointA
        MlasGemmQuantFixupZeroPoi...
```

[↑ Back to docs](qgemm_h_docs.md)

### `ZeroPointB`

```
        MlasGemmQuantFixupZeroPointA
        MlasGemmQuantFixupZeroPointB
        MlasGemmQuantCopyPackA
```

[↑ Back to docs](qgemm_h_docs.md)

### `ZeroPointBBuffer`

```
    const uint8_t* PackedZeroPointB,
    int32_t* ZeroPointBBuffer,
    size_t N,
```

[↑ Back to docs](qgemm_h_docs.md)

### `zero`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)

### `zeros`

```
    //
    // Fill the misaligned slots of the zero point buffer with zeros to guard
    // against tools that check for uninitialized data usage.
```

[↑ Back to docs](qgemm_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
