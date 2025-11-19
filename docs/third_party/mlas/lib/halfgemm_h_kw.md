# Keywords Index: halfgemm.h

**Source:** `third_party/mlas/lib/halfgemm.h`
**Total Keywords:** 235

---


## A

### `AIsfp32`

```

    if (!Data->AIsfp32 && (ldb == 0 || (!KernelType::PackNeeded && !Data->BIsfp32))) {
        // !Data->AIsfp32 => A is fp16, no packing on the left...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Address`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B
```

[↑ Back to docs](halfgemm_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Already`

```
            if (ldb == 0) {
                // Already packed
                pb = MlasHalfGemmPackedBOffset<KernelType>(
```

[↑ Back to docs](halfgemm_h_docs.md)

### `alignment`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `along`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `already`

```
        // !Data->AIsfp32 => A is fp16, no packing on the left hand side
        // ldb == 0 => B is already packed, no packing on the right hand side...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `and`

```
/**
 * @brief Convert fp32 matrix A to fp16 and pack the data
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `are`

```

    MlasHalfGemmOperation is the shared kernel driver.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `auto`

```

    const auto* pa = reinterpret_cast<const _mlas_fp16_*>(Data->A)
        + RangeStartM * lda;
```

[↑ Back to docs](halfgemm_h_docs.md)


## B

### `BIsfp32`

```

    if (!Data->AIsfp32 && (ldb == 0 || (!KernelType::PackNeeded && !Data->BIsfp32))) {
        // !Data->AIsfp32 => A is fp16, no packing on the left...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Bias`

```
    size_t ldc,
    const _mlas_fp16_* Bias,
    const _mlas_fp16_* A,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `BufOverRead`

```
    size_t StrideM;
    size_t BufOverRead;
};
```

[↑ Back to docs](halfgemm_h_docs.md)

### `below`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `bool`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `brief`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `buffer`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B
```

[↑ Back to docs](halfgemm_h_docs.md)


## C

### `Convert`

```
       MlasHalfGemmCopyPackB
       MlasHalfGemmConvertPackA
       MlasHalfGemmConvertPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `ConvertPackBRoutine`

```
    MLAS_HALFGEMM_COPYPACKB_ROUTINE* CopyPackBRoutine;  /**< Pack function for B */
    MLAS_HALFGEMM_CONVERTPACKB_ROUTINE* ConvertPackBRoutine; /**< ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `CopyPackBRoutine`

```
    MLAS_HALFGEMM_OPERATION* Operation;   /**< HalfGemm driver */
    MLAS_HALFGEMM_COPYPACKB_ROUTINE* CopyPackBRoutine;  /**< Pack function for B */
...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `CountK`

```
 * @param[in]  CountN    # of column to pack
 * @param[in]  CountK    # of rows to pack
*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `CountM`

```
 * @param[in]  lda      leading dimension of A
 * @param[in]  CountM   # of rows to pack
 * @param[in]  CountK   # of columns to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `CountN`

```
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pack
 * @param[in]  CountK    # of rows to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `can`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `case`

```
    //
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
```

[↑ Back to docs](halfgemm_h_docs.md)

### `cassert`

```
#include <cstdlib>
#include <cassert>
#include <string>
```

[↑ Back to docs](halfgemm_h_docs.md)

### `column`

```
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pack
 * @param[in]  CountK    # of rows to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `columns`

```
 * @param[in]  CountM   # of rows to pack
 * @param[in]  CountK   # of columns to pack
*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `const`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
```

[↑ Back to docs](halfgemm_h_docs.md)

### `constants`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
```

[↑ Back to docs](halfgemm_h_docs.md)

### `constexpr`

```
#pragma warning(push)
/*No it can NOT be constexpr!.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](halfgemm_h_docs.md)

### `conversion`

```
            } else if (Data->BIsfp32) {
                // fp32, need conversion and packing
                MlasHalfGemmConvertPackB<KernelType>(
```

[↑ Back to docs](halfgemm_h_docs.md)

### `cstdlib`

```

#include <cstdlib>
#include <cassert>
```

[↑ Back to docs](halfgemm_h_docs.md)


## D

### `Data`

```
    const size_t K,
    const MLAS_HALF_GEMM_DATA_PARAMS* Data,
    const size_t RangeStartM,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Define`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `DimK`

```
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
 * @param StartN
```

[↑ Back to docs](halfgemm_h_docs.md)

### `DimN`

```
 * @param PackedB
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
```

[↑ Back to docs](halfgemm_h_docs.md)

### `data`

```
/**
 * @brief Convert fp32 matrix A to fp16 and pack the data
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `default`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `define`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `defined`

```

#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
```

[↑ Back to docs](halfgemm_h_docs.md)

### `defines`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `dependent`

```
/**
 * @brief Hardware dependent dispatch for half precision GEMM
*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `dim`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `dimension`

```
 * @param[in]  B         Address of source matrix B
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `dimensional`

```
    //
    // Three dimensional tiling due to limited packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `disable`

```
/*No it can NOT be constexpr!.*/
#pragma warning(disable : 26497)
#endif
```

[↑ Back to docs](halfgemm_h_docs.md)

### `dispatch`

```
//
// dispatch structure.
//
```

[↑ Back to docs](halfgemm_h_docs.md)

### `does`

```
        // !KernelType::PackNeeded && !Data->BIsfp32  => B is fp16 and the kernel
        //      does not require packing
        //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `driver`

```

    MlasHalfGemmOperation is the shared kernel driver.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `due`

```
    //
    // Three dimensional tiling due to limited packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)


## E

### `each`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `either`

```
        //
        // So no packing needed on either A or B, use a simpler driver instead

```

[↑ Back to docs](halfgemm_h_docs.md)

### `else`

```
        ldb = MlasHalfGemmPackedBLeadingDim<KernelType>(N, K);
    } else {
        pb = reinterpret_cast<const _mlas_fp16_*>(Data->B) + RangeStartN;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `endif`

```
#pragma warning(disable : 26497)
#endif

```

[↑ Back to docs](halfgemm_h_docs.md)

### `extern`

```

extern const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchDefault;

```

[↑ Back to docs](halfgemm_h_docs.md)


## F

### `FP16_SIZE`

```
    constexpr MLAS_HALF_GEMM_STRIDES Strides = KernelType::Strides;
    constexpr size_t packASize = UpAlignSize(Strides.M * Strides.K * FP16_SIZE);
 ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Find`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `float`

```
#include "mlasi.h"
#include "mlas_float16.h"

```

[↑ Back to docs](halfgemm_h_docs.md)

### `following`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
```

[↑ Back to docs](halfgemm_h_docs.md)

### `for`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `fp16`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `fp32`

```
/**
 * @brief Convert fp32 matrix A to fp16 and pack the data
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `function`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `functions`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)


## G

### `GEMM`

```
    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](halfgemm_h_docs.md)

### `gemm`

```

    halfgemm.h

```

[↑ Back to docs](halfgemm_h_docs.md)

### `get`

```

    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelA = reinterpret_cast<_mlas_fp16_*>(p);
```

[↑ Back to docs](halfgemm_h_docs.md)


## H

### `HalfGemm`

```
    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
       MlasHalfGemmConvertPackA
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Hardware`

```
/**
 * @brief Hardware dependent dispatch for half precision GEMM
*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `half`

```

    halfgemm.h

```

[↑ Back to docs](halfgemm_h_docs.md)

### `halfgemm`

```

    halfgemm.h

```

[↑ Back to docs](halfgemm_h_docs.md)

### `hand`

```
    if (!Data->AIsfp32 && (ldb == 0 || (!KernelType::PackNeeded && !Data->BIsfp32))) {
        // !Data->AIsfp32 => A is fp16, no packing on the left ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `how`

```
 * @brief leading dimension of the packed B buffer
 *        Related to how B is packed
 * @tparam KernelType
```

[↑ Back to docs](halfgemm_h_docs.md)


## I

### `implement`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `include`

```

#include <cstdlib>
#include <cassert>
```

[↑ Back to docs](halfgemm_h_docs.md)

### `instead`

```
        //
        // So no packing needed on either A or B, use a simpler driver instead

```

[↑ Back to docs](halfgemm_h_docs.md)


## J

### `just`

```
{
    // By default the packed buffer is just a row major
    // K row by N column buffer
```

[↑ Back to docs](halfgemm_h_docs.md)


## K

### `KernelMaxM`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `KernelType`

```
 *
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
```

[↑ Back to docs](halfgemm_h_docs.md)

### `kernel`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
```

[↑ Back to docs](halfgemm_h_docs.md)


## L

### `Leading`

```
       MlasHalfGemmPackedBOffset
       MlasHalfGemmPackedBLeadingDim
       MlasHalfGemmKernel
```

[↑ Back to docs](halfgemm_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `ld_pa`

```
                const _mlas_fp16_* pa;
                size_t ld_pa;
                if (Data->AIsfp32) {
```

[↑ Back to docs](halfgemm_h_docs.md)

### `ld_pb`

```
            //
            size_t ld_pb;
            const _mlas_fp16_* pb;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `lda`

```
 * @param[in]  A        Address of fp32 matrix A
 * @param[in]  lda      leading dimension of A
 * @param[in]  CountM   # of rows to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `ldb`

```
 * @param[in]  B         Address of source matrix B
 * @param[in]  ldb       Leading dimension of B
 * @param[in]  CountN    # of column to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `ldc`

```
    _mlas_fp16_* C,
    size_t ldc,
    const _mlas_fp16_* Bias,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `leading`

```
 * @param[in]  A        Address of fp32 matrix A
 * @param[in]  lda      leading dimension of A
 * @param[in]  CountM   # of rows to pack
```

[↑ Back to docs](halfgemm_h_docs.md)

### `left`

```
    if (!Data->AIsfp32 && (ldb == 0 || (!KernelType::PackNeeded && !Data->BIsfp32))) {
        // !Data->AIsfp32 => A is fp16, no packing on the left ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `limited`

```
    //
    // Three dimensional tiling due to limited packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `local`

```
            //
            // Copy a panel of matrix B to a local packed buffer.
            //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `location`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](halfgemm_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```

#if defined(MLAS_F16VEC_INTRINSICS_SUPPORTED) && defined(MLAS_TARGET_ARM64)
extern const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchNeon;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_FORCEINLINE`

```
template<typename KernelType>
MLAS_FORCEINLINE
void
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_HALFGEMM_CONVERTPACKB_ROUTINE`

```
void
(MLAS_HALFGEMM_CONVERTPACKB_ROUTINE)(
    _mlas_fp16_* D,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_HALFGEMM_COPYPACKB_ROUTINE`

```
void
(MLAS_HALFGEMM_COPYPACKB_ROUTINE)(
    _mlas_fp16_* D,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_HALFGEMM_DISPATCH`

```
*/
struct MLAS_HALFGEMM_DISPATCH {
    MLAS_HALFGEMM_OPERATION* Operation;   /**< HalfGemm driver */
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_HALFGEMM_OPERATION`

```
void
(MLAS_HALFGEMM_OPERATION)(
    const size_t N,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_HALF_GEMM_DATA_PARAMS`

```
    const size_t K,
    const MLAS_HALF_GEMM_DATA_PARAMS* Data,
    const size_t RangeStartM,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_HALF_GEMM_STRIDES`

```
        size_t PackedK;          Packed alignment on the K dim (power of 2)
        MLAS_HALF_GEMM_STRIDES Strides{128, 128, 128};
--*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_TARGET_ARM64`

```

#if defined(MLAS_F16VEC_INTRINSICS_SUPPORTED) && defined(MLAS_TARGET_ARM64)
extern const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchNeon;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(D);
    MLAS_UNREFERENCED_PARAMETER(B);
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Max`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmConvertPackA`

```
       MlasHalfGemmCopyPackB
       MlasHalfGemmConvertPackA
       MlasHalfGemmConvertPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmConvertPackB`

```
       MlasHalfGemmConvertPackA
       MlasHalfGemmConvertPackB
       MlasHalfGemmPackedBOffset
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmCopyPackB`

```
    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
       MlasHalfGemmConvertPackA
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmDispatchDefault`

```

extern const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchDefault;

```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmDispatchNeon`

```
#if defined(MLAS_F16VEC_INTRINSICS_SUPPORTED) && defined(MLAS_TARGET_ARM64)
extern const MLAS_HALFGEMM_DISPATCH MlasHalfGemmDispatchNeon;
#endif
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmGetDispatch`

```
const MLAS_HALFGEMM_DISPATCH*
MlasHalfGemmGetDispatch()
{
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmKernel`

```
       MlasHalfGemmPackedBLeadingDim
       MlasHalfGemmKernel

```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmNoPackOperation`

```
void
MlasHalfGemmNoPackOperation(
    const size_t N,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmOperation`

```

    MlasHalfGemmOperation is the shared kernel driver.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmPackedBLeadingDim`

```
       MlasHalfGemmPackedBOffset
       MlasHalfGemmPackedBLeadingDim
       MlasHalfGemmKernel
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasHalfGemmPackedBOffset`

```
       MlasHalfGemmConvertPackB
       MlasHalfGemmPackedBOffset
       MlasHalfGemmPackedBLeadingDim
```

[↑ Back to docs](halfgemm_h_docs.md)

### `MlasThreadedBufAlloc`

```
    constexpr size_t packBSize = UpAlignSize(Strides.N * Strides.K * FP16_SIZE);
    MlasThreadedBufAlloc(packASize + packBSize);

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](halfgemm_h_docs.md)

### `major`

```
{
    // By default the packed buffer is just a row major
    // K row by N column buffer
```

[↑ Back to docs](halfgemm_h_docs.md)

### `matrix`

```
    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](halfgemm_h_docs.md)

### `min`

```

        size_t RowsHandled = std::min(RowsRemaining, KernelType::KernelMaxM);

```

[↑ Back to docs](halfgemm_h_docs.md)

### `mlas_float16`

```
#include "mlasi.h"
#include "mlas_float16.h"

```

[↑ Back to docs](halfgemm_h_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "mlas_float16.h"
```

[↑ Back to docs](halfgemm_h_docs.md)

### `module`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `multiply`

```
    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](halfgemm_h_docs.md)


## N

### `NOT`

```
#pragma warning(push)
/*No it can NOT be constexpr!.*/
#pragma warning(disable : 26497)
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](halfgemm_h_docs.md)

### `need`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `needed`

```
    MLAS_UNREFERENCED_PARAMETER(CountK);
    // No packing needed by default
}
```

[↑ Back to docs](halfgemm_h_docs.md)

### `needs`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `new`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `not`

```
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `nullptr`

```

    const _mlas_fp16_* Bias = (nullptr == Data->Bias)
        ? nullptr
```

[↑ Back to docs](halfgemm_h_docs.md)


## O

### `Operation`

```

    MlasHalfGemmOperation is the shared kernel driver.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Optimize`

```
    //
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
```

[↑ Back to docs](halfgemm_h_docs.md)

### `OutputProcessor`

```

        if (Data->OutputProcessor != nullptr) {
            Data->OutputProcessor->Process(
```

[↑ Back to docs](halfgemm_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](halfgemm_h_docs.md)

### `operation`

```
    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](halfgemm_h_docs.md)

### `out`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B
```

[↑ Back to docs](halfgemm_h_docs.md)


## P

### `Pack`

```
    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
       MlasHalfGemmConvertPackA
```

[↑ Back to docs](halfgemm_h_docs.md)

### `PackNeeded`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Packed`

```
       MlasHalfGemmConvertPackB
       MlasHalfGemmPackedBOffset
       MlasHalfGemmPackedBLeadingDim
```

[↑ Back to docs](halfgemm_h_docs.md)

### `PackedB`

```
       MlasHalfGemmConvertPackB
       MlasHalfGemmPackedBOffset
       MlasHalfGemmPackedBLeadingDim
```

[↑ Back to docs](halfgemm_h_docs.md)

### `PackedCountK`

```
        CountK = std::min(K - k, Strides.K);
        const size_t PackedCountK = (CountK + KernelType::PackedK - 1) / KernelType::PackedK;

```

[↑ Back to docs](halfgemm_h_docs.md)

### `PackedK`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `PackededK`

```
    MLAS_HALFGEMM_CONVERTPACKB_ROUTINE* ConvertPackBRoutine; /**< Convert and pack function for B */
    size_t PackededK;
    size_t StrideM;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Packing`

```
/**
 * @brief Packing function for fp16 B matrix
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `PanelA`

```
    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelA = reinterpret_cast<_mlas_fp16_*>(p);
    p += packASize;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `PanelB`

```
    p += packASize;
    auto* PanelB = reinterpret_cast<_mlas_fp16_*>(p);

```

[↑ Back to docs](halfgemm_h_docs.md)

### `PostProcess`

```
                bool ZeroMode = (k == 0);
                bool PostProcess = (k + CountK == K);

```

[↑ Back to docs](halfgemm_h_docs.md)

### `Process`

```

        if (Data->OutputProcessor != nullptr) {
            Data->OutputProcessor->Process(
```

[↑ Back to docs](halfgemm_h_docs.md)

### `pack`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `packed`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `packing`

```
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B
```

[↑ Back to docs](halfgemm_h_docs.md)

### `panel`

```
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `param`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `parameters`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `pbias`

```
            auto* c = C + n;
            const auto* pbias = (nullptr == Bias) ? nullptr : Bias + RangeStartN + n;
            size_t CountM;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `pop`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(pop)
#endif
```

[↑ Back to docs](halfgemm_h_docs.md)

### `power`

```
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
        size_t PackedK;          Packed alignment on the K dim (power of...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](halfgemm_h_docs.md)

### `precision`

```
    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](halfgemm_h_docs.md)

### `prepacked`

```
    const size_t lda = Data->lda;
    size_t ldb = Data->ldb;  // 0 if prepacked
    const size_t ldc = Data->ldc;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `process`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `push`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
/*No it can NOT be constexpr!.*/
```

[↑ Back to docs](halfgemm_h_docs.md)


## Q

### `QGEMM`

```
    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).

```

[↑ Back to docs](halfgemm_h_docs.md)


## R

### `RangeCountM`

```
    const size_t RangeStartM,
    const size_t RangeCountM,
    const size_t RangeStartN,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `RangeCountN`

```
    const size_t RangeStartN,
    const size_t RangeCountN
    )
```

[↑ Back to docs](halfgemm_h_docs.md)

### `RangeStartM`

```
    const MLAS_HALF_GEMM_DATA_PARAMS* Data,
    const size_t RangeStartM,
    const size_t RangeCountM,
```

[↑ Back to docs](halfgemm_h_docs.md)

### `RangeStartN`

```
    const size_t RangeCountM,
    const size_t RangeStartN,
    const size_t RangeCountN
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Related`

```
 * @brief leading dimension of the packed B buffer
 *        Related to how B is packed
 * @tparam KernelType
```

[↑ Back to docs](halfgemm_h_docs.md)

### `RowsHandled`

```

        size_t RowsHandled = std::min(RowsRemaining, KernelType::KernelMaxM);

```

[↑ Back to docs](halfgemm_h_docs.md)

### `RowsRemaining`

```

    size_t RowsRemaining = RangeCountM;
    while (RowsRemaining > 0) {
```

[↑ Back to docs](halfgemm_h_docs.md)

### `reinterpret_cast`

```

    const auto* pa = reinterpret_cast<const _mlas_fp16_*>(Data->A)
        + RangeStartM * lda;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `require`

```
        // !KernelType::PackNeeded && !Data->BIsfp32  => B is fp16 and the kernel
        //      does not require packing
        //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `restricted`

```
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `return`

```
 * @param StartK
 * @return  Address of PackedB[StartK, StartN]
*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `row`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `rows`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)


## S

### `Simpler`

```
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `StartK`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `StartN`

```
/**
 * @brief Find the location of PackedB[StartK, StartN]
 *
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Step`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `StrideM`

```
    size_t PackededK;
    size_t StrideM;
    size_t BufOverRead;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Strides`

```
        size_t PackedK;          Packed alignment on the K dim (power of 2)
        MLAS_HALF_GEMM_STRIDES Strides{128, 128, 128};
--*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `set`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `shared`

```

    MlasHalfGemmOperation is the shared kernel driver.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `should`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
```

[↑ Back to docs](halfgemm_h_docs.md)

### `side`

```
    if (!Data->AIsfp32 && (ldb == 0 || (!KernelType::PackNeeded && !Data->BIsfp32))) {
        // !Data->AIsfp32 => A is fp16, no packing on the left ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `simpler`

```
        //
        // So no packing needed on either A or B, use a simpler driver instead

```

[↑ Back to docs](halfgemm_h_docs.md)

### `size`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `size_t`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `slice`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `source`

```
 * @param[out] D         Address of packing buffer
 * @param[in]  B         Address of source matrix B
 * @param[in]  ldb       Leading dimension of B
```

[↑ Back to docs](halfgemm_h_docs.md)

### `special`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `specialized`

```

    To implement a new kernel, template functions below need to be specialized:
       MlasHalfGemmCopyPackB
```

[↑ Back to docs](halfgemm_h_docs.md)

### `std`

```

#include <cstdlib>
#include <cassert>
```

[↑ Back to docs](halfgemm_h_docs.md)

### `striding`

```
/**
 * @brief Define the default striding parameters for
 *        the half precision gemm operation
```

[↑ Back to docs](halfgemm_h_docs.md)

### `string`

```
#include <cassert>
#include <string>

```

[↑ Back to docs](halfgemm_h_docs.md)

### `struct`

```
 */
struct MLAS_HALF_GEMM_STRIDES {
    size_t M;
```

[↑ Back to docs](halfgemm_h_docs.md)

### `structure`

```
//
// dispatch structure.
//
```

[↑ Back to docs](halfgemm_h_docs.md)


## T

### `This`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `ThreadedBufHolder`

```

    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelA = reinterpret_cast<_mlas_fp16_*>(p);
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Three`

```
    //
    // Three dimensional tiling due to limited packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `Total`

```
 * @param PackedB
 * @param DimN       Total columns of the packing buffer
 * @param DimK       Total rows of the packing buffer
```

[↑ Back to docs](halfgemm_h_docs.md)

### `template`

```

    This module defines the set of template functions to implement half
    precision matrix/matrix multiply operation (QGEMM).
```

[↑ Back to docs](halfgemm_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `through`

```
    //
    // Step through each slice of matrix B along the K dimension.
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `tiling`

```
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
    //
```

[↑ Back to docs](halfgemm_h_docs.md)

### `tparam`

```
 *
 * @tparam KernelType
 * @param[out] D         Address of packing buffer
```

[↑ Back to docs](halfgemm_h_docs.md)

### `true`

```
            ldb,
            true);

```

[↑ Back to docs](halfgemm_h_docs.md)

### `type`

```

    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
```

[↑ Back to docs](halfgemm_h_docs.md)

### `typedef`

```

typedef
void
```

[↑ Back to docs](halfgemm_h_docs.md)

### `typename`

```
*/
template<typename KernelType>
MLAS_FORCEINLINE
```

[↑ Back to docs](halfgemm_h_docs.md)


## U

### `UpAlignSize`

```
    constexpr MLAS_HALF_GEMM_STRIDES Strides = KernelType::Strides;
    constexpr size_t packASize = UpAlignSize(Strides.M * Strides.K * FP16_SIZE);
 ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `uint8_t`

```

    uint8_t* p = ThreadedBufHolder.get();
    auto* PanelA = reinterpret_cast<_mlas_fp16_*>(p);
```

[↑ Back to docs](halfgemm_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](halfgemm_h_docs.md)

### `use`

```
        //
        // So no packing needed on either A or B, use a simpler driver instead

```

[↑ Back to docs](halfgemm_h_docs.md)


## V

### `vectorized`

```
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;       Max # rows the vectorized kernel can process
     ...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
MlasHalfGemmCopyPackB(
```

[↑ Back to docs](halfgemm_h_docs.md)


## W

### `Whether`

```
    A kernel type should define the following constants:
        bool PackNeeded;         Whether fp16 B needs to be packed
        size_t KernelMaxM;...
```

[↑ Back to docs](halfgemm_h_docs.md)

### `warning`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
/*No it can NOT be constexpr!.*/
```

[↑ Back to docs](halfgemm_h_docs.md)

### `where`

```
    //
    // Optimize for the special case where no packing is needed.
    // Simpler tiling as we are not restricted by packing panel size
```

[↑ Back to docs](halfgemm_h_docs.md)

### `while`

```
    size_t RowsRemaining = RangeCountM;
    while (RowsRemaining > 0) {
        MlasHalfGemmKernel<KernelType>(
```

[↑ Back to docs](halfgemm_h_docs.md)


## Z

### `ZeroMode`

```
    const size_t ldb,
    const bool ZeroMode
);
```

[↑ Back to docs](halfgemm_h_docs.md)


## _

### `_mlas_fp16_`

```
MlasHalfGemmCopyPackB(
    _mlas_fp16_* D,
    const _mlas_fp16_* B,
```

[↑ Back to docs](halfgemm_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
