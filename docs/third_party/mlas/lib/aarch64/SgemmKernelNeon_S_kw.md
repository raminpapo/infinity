# Keywords Index: SgemmKernelNeon.S

**Source:** `third_party/mlas/lib/aarch64/SgemmKernelNeon.S`
**Total Keywords:** 216

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Add`

```

        .macro  OutputRow1Element Mode, AddrReg, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `AddrReg`

```

        .macro  OutputRow1Element Mode, AddrReg, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Alpha`

```
//
// MultiplyAlphaRow
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `above`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#4                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `accumulate`

```
//
// Generates the code to multiply and accumulate a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `accumulators`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `add`

```
.if \Rows\() >= 2
        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `alpha`

```
//
// Generates the code to multiply a single row of the output block by the alpha
// value.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `and`

```
//
// Generates the code to multiply and accumulate a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## B

### `Block`

```
//
// ClearBlockAccumulators
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `BlockBy1Loop`

```

.L\Mode\().Compute\Columns\().x\Rows\().BlockBy1Loop:
        LoadMatrixAElementsBy1 \Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `BlockBy4Loop`

```

.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4Loop:
        LoadMatrixAElementsBy4 \Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Blocks`

```
        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\(...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Broadcast`

```

        .macro  MultiplyAccumulateRow Columns, MatrixAReg, Broadcast, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `been`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `bgt`

```
        cmp     x5,#8
        bgt     .L\Mode\().ProcessNextColumnLoop16x\Rows\()
        cbz     x5,.L\Mode\().ExitKernel
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ble`

```
        cmp     x5,#8
        ble     .L\Mode\().ProcessRemainingCountN\Rows\()

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `block`

```
// Generates the code to clear the accumulators for a single row of the output
// block.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `blt`

```
        cmp     x4,#4
        blt     .L\Mode\().ProcessCountMLessThan4
        ProcessRows \Mode\(),4
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## C

### `ClearBlockAccumulators`

```
//
// ClearBlockAccumulators
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ClearRowAccumulators`

```
//
// ClearRowAccumulators
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Columns`

```

        .macro  ClearRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Compute`

```
//
// ComputeBlockLoop
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ComputeBlockLoop`

```
//
// ComputeBlockLoop
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `CountK`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `CountN`

```
        cmp     x5,#8
        ble     .L\Mode\().ProcessRemainingCountN\Rows\()

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `cbnz`

```
        sub     x9,x9,#1
        cbnz    x9,.L\Mode\().Compute\Columns\().x\Rows\().BlockBy1Loop

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `cbz`

```
        add     x9,x9,#4                    // correct for over-subtract above
        cbz     x9,.L\Mode\().Output\Columns\().x\Rows\().Block

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `clear`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `cmp`

```
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#8
        ble     .L\Mode\().ProcessRemainingCount...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `code`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `columns`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `compute`

```
.if \Rows\() >= 2
        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `correct`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#4                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `count`

```

        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `d10`

```
        stp     d8,d9,[sp,#-32]!
        stp     d10,d11,[sp,#16]

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `d11`

```
        stp     d8,d9,[sp,#-32]!
        stp     d10,d11,[sp,#16]

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `data`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `decrement`

```

        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `definition`

```

    Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `dimension`

```

    lda (x6) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `down`

```
.endif
        dup     v\Vec1Reg\().4s,v\Vec1Reg\().s[2] // shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `dup`

```
.endif
        dup     v\Vec1Reg\().4s,v\Vec1Reg\().s[2] // shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## E

### `Element`

```
//
// LoadMatrixAElementsBy4
// LoadMatrixAElementsBy1
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ExitKernel`

```
        bgt     .L\Mode\().ProcessNextColumnLoop16x\Rows\()
        cbz     x5,.L\Mode\().ExitKernel

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `element`

```
//
// Generates the code to load 1 or 4 elements from matrix A.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `elements`

```
//
// Generates the code to load 1 or 4 elements from matrix A.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `elif`

```
        fmul    v\Vec1Reg\().4s,v\Vec1Reg\().4s,v0.s[0]
.elif \Columns\() <= 8
        fmul    v\Vec1Reg\().4s,v\Vec1Reg\().4s,v0.s[0]
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `else`

```
        fmul    v\Vec3Reg\().4s,v\Vec3Reg\().4s,v0.s[0]
.else
        fmul    v\Vec1Reg\().4s,v\Vec1Reg\().4s,v0.s[0]
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `end`

```
        movi    v\Vec4Reg\().16b,#0
.endif

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `endif`

```
        movi    v\Vec4Reg\().16b,#0
.endif

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `entries`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSgemmKernel\Mode\()

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `first`

```

    lda (x6) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `fixed`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `fmla`

```

        fmla    v\Vec1Reg\().4s,v4.4s,\MatrixAReg\().s[\Broadcast\()]
        fmla    v\Vec2Reg\().4s,v5.4s,\MatrixAReg\().s[\Broadcast\()]
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `fmul`

```
.if \Columns\() <= 4
        fmul    v\Vec1Reg\().4s,v\Vec1Reg\().4s,v0.s[0]
.elif \Columns\() <= 8
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `from`

```
//
// Generates the code to load 1 or 4 elements from matrix A.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## G

### `Generates`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## H

### `handled`

```

        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `has`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## I

### `ifeqs`

```

.ifeqs "\Mode\()","Add"
        ld1     {v4.s}[0],[\AddrReg\()]
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `increment`

```
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
        st1     {v4.s}[0],[\AddrReg\()]         // post-increment not needed for last element
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `input`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `into`

```
//
// Generates the code to multiply and accumulate into the output block.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `iterate`

```
    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `LoadMatrixAElementsBy1`

```
// LoadMatrixAElementsBy4
// LoadMatrixAElementsBy1
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `LoadMatrixAElementsBy4`

```
//
// LoadMatrixAElementsBy4
// LoadMatrixAElementsBy1
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `last`

```
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
        st1     {v4.s}[0],[\AddrReg\()]         // post-increment not needed for last element
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ld1`

```
.ifeqs "\Mode\()","Add"
        ld1     {v4.s}[0],[\AddrReg\()]
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `lda`

```

    lda (x6) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ldc`

```

    ldc (x7) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ldp`

```
        LoadMatrixAElementsBy4 \Rows\()
        ldp     q4,q5,[x1],#64*4
.if \Columns\() > 8
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ldr`

```

        ldr     q8,[x0],#16
.if \Rows\() >= 2
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `load`

```
//
// Generates the code to load 1 or 4 elements from matrix A.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `loop`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `lsl`

```
.if \Rows\() >= 2
        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MatrixAReg`

```

        .macro  MultiplyAccumulateRow Columns, MatrixAReg, Broadcast, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MlasSgemmCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MlasSgemmKernel`

```

        FUNCTION_ENTRY MlasSgemmKernel\Mode\()

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MlasSgemmTransposePackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Mode`

```

        .macro  ComputeBlockLoop Mode, Columns, Rows

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MultiplyAccumulateBlock`

```
//
// MultiplyAccumulateBlock
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MultiplyAccumulateRow`

```
//
// MultiplyAccumulateRow
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MultiplyAlphaBlock`

```
//
// MultiplyAlphaBlock
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `MultiplyAlphaRow`

```
//
// MultiplyAlphaRow
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `matrices`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `mov`

```

        movi    v\Vec1Reg\().16b,#0
        movi    v\Vec2Reg\().16b,#0
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `movi`

```

        movi    v\Vec1Reg\().16b,#0
        movi    v\Vec2Reg\().16b,#0
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `multiplier`

```

    Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `needed`

```
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
        st1     {v4.s}[0],[\AddrReg\()]         // post-increment not needed for last element
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `not`

```
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
        st1     {v4.s}[0],[\AddrReg\()]         // post-increment not needed for last element
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `number`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## O

### `Output`

```
        add     x9,x9,#4                    // correct for over-subtract above
        cbz     x9,.L\Mode\().Output\Columns\().x\Rows\().Block

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputBlock`

```
//
// OutputBlock
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputMasked16x`

```
        sub     x5,x5,#16
        tbnz    x5,#63,.L\Mode\().OutputMasked16x\Rows\().Block
        OutputBlock \Mode\(),16,\Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRemaining1x`

```
.L\Mode\().OutputRemaining3x\Rows\().Block:
        tbz     x5,#1,.L\Mode\().OutputRemaining1x\Rows\().Block
        OutputBlock \Mode\(),2,\Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRemaining3x`

```
.L\Mode\().OutputRemaining7x\Rows\().Block:
        tbz     x5,#2,.L\Mode\().OutputRemaining3x\Rows\().Block
        OutputBlock \Mode\(),4,\Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRemaining7x`

```
.L\Mode\().OutputMasked16x\Rows\().Block:
        tbz     x5,#3,.L\Mode\().OutputRemaining7x\Rows\().Block
        OutputBlock \Mode\(),8,\Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRow`

```
//
// OutputRow1Element
// OutputRow2Element
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRow16Element`

```
// OutputRow8Element
// OutputRow16Element
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRow1Element`

```
//
// OutputRow1Element
// OutputRow2Element
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRow2Element`

```
// OutputRow1Element
// OutputRow2Element
// OutputRow4Element
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRow4Element`

```
// OutputRow2Element
// OutputRow4Element
// OutputRow8Element
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `OutputRow8Element`

```
// OutputRow4Element
// OutputRow8Element
// OutputRow16Element
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `output`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `over`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## P

### `Process`

```
        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\(...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ProcessCountMLessThan2`

```
        cmp     x4,#2
        blt     .L\Mode\().ProcessCountMLessThan2
        ProcessRows \Mode\(),2
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ProcessCountMLessThan4`

```
        cmp     x4,#4
        blt     .L\Mode\().ProcessCountMLessThan4
        ProcessRows \Mode\(),4
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ProcessNextColumnLoop16x`

```

.L\Mode\().ProcessNextColumnLoop16x\Rows\():
        ComputeBlockLoop \Mode\(),16,\Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ProcessRemaining`

```
        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\(...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ProcessRemainingCountN`

```
        cmp     x5,#8
        ble     .L\Mode\().ProcessRemainingCountN\Rows\()

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ProcessRows`

```
//
// ProcessRows
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `packed`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `plus`

```
.if \Rows\() >= 2
        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `post`

```
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
        st1     {v4.s}[0],[\AddrReg\()]         // post-increment not needed for last element
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `process`

```

        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `produce`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## Q

### `q10`

```
.if \Rows\() >= 4
        ldr     q10,[x11],#16
        ldr     q11,[x12],#16
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `q11`

```
        ldr     q10,[x11],#16
        ldr     q11,[x12],#16
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Rows`

```

        .macro  ClearBlockAccumulators Columns, Rows

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `reload`

```
        OutputBlock \Mode\(),16,\Rows\()
        mov     x0,x8                       // reload matrix A
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `remaining`

```
.endif
        dup     v\Vec1Reg\().4s,v\Vec1Reg\().s[2] // shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `ret`

```

        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `return`

```

        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `row`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `rows`

```
.if \Rows\() >= 4
        add     x11,x10,x6,lsl #2           // compute matrix A plus 2 rows
        add     x12,x11,x6,lsl #2           // compute m...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `SgemmKernelNeon`

```

    SgemmKernelNeon.s

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `SgemmKernelNeonFunction`

```

        .macro  SgemmKernelNeonFunction Mode

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `s10`

```
.if \Rows\() >= 4
        ldr     s10,[x11],#4
        ldr     s11,[x12],#4
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `s11`

```
        ldr     s10,[x11],#4
        ldr     s11,[x12],#4
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `save`

```
        add     x15,x14,x7,lsl #2           // compute matrix C plus 3 rows
        mov     x8,x0                       // save matrix A

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `scalar`

```

    Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `see`

```

    Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `shift`

```
.endif
        dup     v\Vec1Reg\().4s,v\Vec1Reg\().s[2] // shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `st1`

```
        fmla    v4.2s,v\Vec1Reg\().2s,v0.s[0]
        st1     {v4.s}[0],[\AddrReg\()]         // post-increment not needed for last element
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `store`

```
//
// Generates the code to store elements to the output block.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `stp`

```
        fmla    v5.4s,v\Vec2Reg\().4s,v0.s[0]
        stp     q4,q5,[\AddrReg\()],#8*4
.else
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `sub`

```

        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `subtract`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#4                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## T

### `The`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `tbnz`

```
        sub     x9,x3,#4                    // decrement block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\(...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `tbz`

```
        sub     x9,x9,#4
        tbz     x9,#63,.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4Loop

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `using`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Vec1Reg`

```

        .macro  ClearRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Vec2Reg`

```

        .macro  ClearRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Vec3Reg`

```

        .macro  ClearRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `Vec4Reg`

```

        .macro  ClearRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `v10`

```
.if \Rows\() >= 4
        MultiplyAccumulateRow \Columns\(),v10,\Broadcast\(),24,25,26,27
        MultiplyAccumulateRow \Columns\(),v11,\Broadcast\(),...
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `v11`

```
        MultiplyAccumulateRow \Columns\(),v10,\Broadcast\(),24,25,26,27
        MultiplyAccumulateRow \Columns\(),v11,\Broadcast\(),28,29,30,31
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `value`

```
// Generates the code to multiply a single row of the output block by the alpha
// value.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## X

### `x10`

```
.if \Rows\() >= 2
        ldr     q9,[x10],#16
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `x11`

```
.if \Rows\() >= 4
        ldr     q10,[x11],#16
        ldr     q11,[x12],#16
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `x12`

```
        ldr     q10,[x11],#16
        ldr     q11,[x12],#16
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `x13`

```
.if \Rows\() >= 2
        OutputRow\Columns\()Element \Mode\(),x13,20,21,22,23
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `x14`

```
.if \Rows\() >= 4
        OutputRow\Columns\()Element \Mode\(),x14,24,25,26,27
        OutputRow\Columns\()Element \Mode\(),x15,28,29,30,31
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)

### `x15`

```
        OutputRow\Columns\()Element \Mode\(),x14,24,25,26,27
        OutputRow\Columns\()Element \Mode\(),x15,28,29,30,31
.endif
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


## Z

### `Zero`

```
        ComputeBlockLoop \Mode\(),16,\Rows\()
.ifeqs "\Mode\()","Zero"
        MultiplyAlphaBlock 16,\Rows\()
```

[↑ Back to docs](SgemmKernelNeon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
