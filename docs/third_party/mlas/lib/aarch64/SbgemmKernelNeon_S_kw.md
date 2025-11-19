# Keywords Index: SbgemmKernelNeon.S

**Source:** `third_party/mlas/lib/aarch64/SbgemmKernelNeon.S`
**Total Keywords:** 272

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Add`

```
        //check if the Bias != nullptr
        cbz     x8,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `AddrReg1`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `AddrReg2`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Amazon`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `above`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#4                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `accumulate`

```
//
// Generates the code to multiply and accumulate a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `accumulators`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `add`

```

        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.if \Rows\() > 2
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `affiliates`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `after`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `and`

```
//
// Generates the code to multiply and accumulate a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## B

### `Bias`

```

        //check if the Bias != nullptr
        cbz     x8,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Block`

```
//
// InitBlockAccumulators
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `BlockBy4Loop`

```

.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4Loop:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `BlockBy4PaddedLoop`

```

.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4PaddedLoop:
        LoadMatrixAElementsBy8 \Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Blocks`

```
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `been`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `bfcvtn`

```
        ldr     q8,[x0],#16
        bfcvtn  v8.4h, v8.4s
.if \Rows\() > 1
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `bfcvtn2`

```
        ldr     q1,[x10],#16
        bfcvtn2 v8.8h, v1.4s
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `bfloat16`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `bfmmla`

```

        bfmmla  v\Vec1Reg\().4s, \MatrixAReg\().8h, v4.8h
.if \Columns\() > 2
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `bgt`

```
        cmp     x5,#6
        bgt     .L\Mode\().ProcessNextColumnLoop8x\Rows\()
        cbz     x5,.L\Mode\().ExitKernel
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `bias`

```
.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd:
        eor     v0.16b,v0.16b,v0.16b // No bias, reset regs
        eor     v1.16b,v1.16b,v1.16...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ble`

```
        cmp     x5,#6
        ble     .L\Mode\().ProcessNextColumnLoop6x\Rows\()

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `block`

```
// Generates the code to clear the accumulators for a single row of the output
// block.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `blt`

```
        cmp     x5,#0
        blt     .L\Mode\().Output14ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),16,\Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `broadcast`

```
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast Bias
        dup   ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## C

### `ClearRowAccumulators`

```
//
// ClearRowAccumulators
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Columns`

```

        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Compute`

```
//
// ComputeBlockLoop
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ComputeBlockLoop`

```
//
// ComputeBlockLoop
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `CountK`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `can`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `cbz`

```
        //check if the Bias != nullptr
        cbz     x8,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `check`

```

        //check if the Bias != nullptr
        cbz     x8,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `clear`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `cmp`

```
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
        ble     .L\Mode\().ProcessNextColumnLoop...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `code`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `columns`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `com`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `compute`

```

        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.if \Rows\() > 2
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `correct`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#4                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `count`

```
.endif
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().B...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `d10`

```
        .equ  .LMlasSbgemmKernel_backup_d8_d9,      80
        .equ  .LMlasSbgemmKernel_backup_d10_d11,    96
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `d11`

```
        .equ  .LMlasSbgemmKernel_backup_d8_d9,      80
        .equ  .LMlasSbgemmKernel_backup_d10_d11,    96
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `d12`

```
        .equ  .LMlasSbgemmKernel_backup_d10_d11,    96
        .equ  .LMlasSbgemmKernel_backup_d12_d13,    112
        .equ  .LMlasSbgemmKernel_backup...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `d13`

```
        .equ  .LMlasSbgemmKernel_backup_d10_d11,    96
        .equ  .LMlasSbgemmKernel_backup_d12_d13,    112
        .equ  .LMlasSbgemmKernel_backup...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `d14`

```
        .equ  .LMlasSbgemmKernel_backup_d12_d13,    112
        .equ  .LMlasSbgemmKernel_backup_d14_d15,    128
        .equ  .LMlasSbgemmKernel_Saved...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `d15`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `data`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `dimension`

```

    lda (x6) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `dup`

```
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast Bias
        dup   ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## E

### `Element`

```

// LoadMatrixAElementsBy8
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ExitKernel`

```
        bgt     .L\Mode\().ProcessNextColumnLoop8x\Rows\()
        cbz     x5,.L\Mode\().ExitKernel

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `elements`

```
//
// Generates the code to load 4 or 8 elements from matrix A.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `else`

```
        ldr     s9,[\AddrReg2\()],#0
.else
        mov     x27,#0
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `endif`

```
        mov     v\Vec2Reg\().16b,v1.16b
.endif
.if \Columns\() > 4
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `entries`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `eor`

```
.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd:
        eor     v0.16b,v0.16b,v0.16b // No bias, reset regs
        eor     v1.16b,v1.16b,v1.16...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `equ`

```
//
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSbgemmKernel\Mode\()

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `fadd`

```

        fadd    v8.4s,v8.4s,v\Vec1Reg\().4s

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `first`

```

    lda (x6) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `fixed`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `for`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `frame`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `from`

```
//
// Generates the code to load 4 or 8 elements from matrix A.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## G

### `Generates`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## H

### `half`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `handled`

```
        .macro  ProcessRows Mode, Rows
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `has`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## I

### `Inc`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `InitBlock`

```
//
// InitBlockAccumulators
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `InitBlockAccumulators`

```
//
// InitBlockAccumulators
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `InitRowAccumulators`

```

        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ifeqs`

```

.ifeqs "\Mode\()","Add"
        ldr     s8,[\AddrReg1\()],#0
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `implements`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `init`

```
//
// Generates the code to init the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `input`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `into`

```
//
// Generates the code to multiply and accumulate into the output block.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `iterate`

```
    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `its`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `kernels`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## L

### `LMlasSbgemmKernel_SavedRegisters`

```
        .equ  .LMlasSbgemmKernel_backup_d14_d15,    128
        .equ  .LMlasSbgemmKernel_SavedRegisters,    144
        .equ  .LMlasSbgemmKernel_Saved...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_SavedRegisters_Neg`

```
        .equ  .LMlasSbgemmKernel_SavedRegisters,    144
        .equ  .LMlasSbgemmKernel_SavedRegisters_Neg, -144

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_d10_d11`

```
        .equ  .LMlasSbgemmKernel_backup_d8_d9,      80
        .equ  .LMlasSbgemmKernel_backup_d10_d11,    96
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_d12_d13`

```
        .equ  .LMlasSbgemmKernel_backup_d10_d11,    96
        .equ  .LMlasSbgemmKernel_backup_d12_d13,    112
        .equ  .LMlasSbgemmKernel_backup...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_d14_d15`

```
        .equ  .LMlasSbgemmKernel_backup_d12_d13,    112
        .equ  .LMlasSbgemmKernel_backup_d14_d15,    128
        .equ  .LMlasSbgemmKernel_Saved...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_d8_d9`

```
        .equ  .LMlasSbgemmKernel_backup_x27_x28,    64
        .equ  .LMlasSbgemmKernel_backup_d8_d9,      80
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_x19_x20`

```
//
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_x21_x22`

```
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
        .equ  .LMlasSbgemmKernel_backup_x...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_x23_x24`

```
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
        .equ  .LMlasSbgemmKernel_backup_x23_x24,    32
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_x25_x26`

```
        .equ  .LMlasSbgemmKernel_backup_x23_x24,    32
        .equ  .LMlasSbgemmKernel_backup_x25_x26,    48
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LMlasSbgemmKernel_backup_x27_x28`

```
        .equ  .LMlasSbgemmKernel_backup_x25_x26,    48
        .equ  .LMlasSbgemmKernel_backup_x27_x28,    64
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `LoadMatrixAElementsBy8`

```

// LoadMatrixAElementsBy8
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `last`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `last_row`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `layout`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ld1`

```

        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `lda`

```

    lda (x6) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ldc`

```

    ldc (x7) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ldp`

```
.ifeqs "\Mode\()","Add"
        ldp     q8,q10,[\AddrReg1\()],#0
.if \last_row\() == 0
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ldr`

```

        ldr     q8,[x0],#16
        bfcvtn  v8.4h, v8.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `load`

```

        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `loop`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `lsl`

```

        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.if \Rows\() > 2
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `MatrixAReg`

```

        .macro  MultiplyAccumulateRow Columns, MatrixAReg, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `MlasSbgemmCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `MlasSbgemmKernel`

```
//
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `MlasSbgemmTransposePackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Mode`

```

        .macro  InitBlockAccumulators Mode, Columns, Rows

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `MultiplyAccumulateBlock`

```
//
// MultiplyAccumulateBlock
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `MultiplyAccumulateRow`

```
//
// MultiplyAccumulateRow
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `matrices`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `matrix`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `module`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `mov`

```

        mov     v\Vec1Reg\().16b,v0.16b
.if \Columns\() > 2
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `multiply`

```
    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `need`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `now`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `nullptr`

```

        //check if the Bias != nullptr
        cbz     x8,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `number`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## O

### `Output`

```
        add     x9,x9,#4                    // correct for over-subtract above
        cbz     x9,.L\Mode\().Output\Columns\().x\Rows\().Block

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Output10ElementsOnlyFor`

```
                cmp   x5,#0
        blt     .L\Mode\().Output10ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),12,\Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Output14ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output14ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),16,\Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Output2ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output2ElementsOnlyFor\Rows\()

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Output6ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output6ElementsOnlyFor\Rows\()

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputBlock`

```
//
// OutputBlock
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow`

```
//
// OutputRow2Element
// OutputRow4Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow10Element`

```
// OutputRow8Element
// OutputRow10Element
// OutputRow12Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow12Element`

```
// OutputRow10Element
// OutputRow12Element
// OutputRow14Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow14Element`

```
// OutputRow12Element
// OutputRow14Element
// OutputRow16Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow16Element`

```
// OutputRow14Element
// OutputRow16Element
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow2Element`

```
//
// OutputRow2Element
// OutputRow4Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow4Element`

```
// OutputRow2Element
// OutputRow4Element
// OutputRow6Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow6Element`

```
// OutputRow4Element
// OutputRow6Element
// OutputRow8Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `OutputRow8Element`

```
// OutputRow6Element
// OutputRow8Element
// OutputRow10Element
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `operation`

```
    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `output`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `over`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## P

### `PopulateAccumulators`

```

        b       .L\Mode\().PopulateAccumulators\Columns\().x\Rows\()

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Process`

```
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessCountMLessThan2`

```
        cmp     x4,#2
        blt     .L\Mode\().ProcessCountMLessThan2

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessCountMLessThan4`

```
        cmp     x4,#4
        blt     .L\Mode\().ProcessCountMLessThan4
        ProcessRows \Mode\(),4
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessCountMLessThan8`

```
        cmp     x4,#8
        blt     .L\Mode\().ProcessCountMLessThan8
        ProcessRows \Mode\(),8
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessNextColumnLoop2x`

```
        cmp     x5,#2
        ble     .L\Mode\().ProcessNextColumnLoop2x\Rows\()
        ComputeBlockLoop \Mode\(),4,\Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessNextColumnLoop4x`

```
        cmp     x5,#4
        ble     .L\Mode\().ProcessNextColumnLoop4x\Rows\()
        ComputeBlockLoop \Mode\(),6,\Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessNextColumnLoop6x`

```
        cmp     x5,#6
        ble     .L\Mode\().ProcessNextColumnLoop6x\Rows\()

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessNextColumnLoop8x`

```

.L\Mode\().ProcessNextColumnLoop8x\Rows\():
        ComputeBlockLoop \Mode\(),8,\Rows\()
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessRemaining`

```
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ProcessRows`

```
//
// ProcessRows
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `packed`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `plus`

```

        add     x10,x0,x6,lsl #2            // compute matrix A plus 1 row
.if \Rows\() > 2
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `precision`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `process`

```
.endif
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().B...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `produce`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## Q

### `q10`

```
.if \Rows\() > 4
        ldr     q10,[x20],#16
        bfcvtn  v10.4h, v10.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `q11`

```
.if \Rows\() > 6
        ldr     q11,[x22],#16
        bfcvtn  v11.4h, v11.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## R

### `Reserved`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Rights`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Rows`

```

        .macro  InitBlockAccumulators Mode, Columns, Rows

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `regs`

```
.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd:
        eor     v0.16b,v0.16b,v0.16b // No bias, reset regs
        eor     v1.16b,v1.16b,v1.16...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `reload`

```
        OutputBlock \Mode\(),16,\Rows\()
        mov     x0,x26               // reload matrix A
        cmp     x5,#6
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `reset`

```
.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd:
        eor     v0.16b,v0.16b,v0.16b // No bias, reset regs
        eor     v1.16b,v1.16b,v1.16...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `ret`

```
        .macro  ProcessRows Mode, Rows
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `return`

```
        .macro  ProcessRows Mode, Rows
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `row`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `rows`

```
.if \Rows\() > 2
        add     x11,x10,x6,lsl #2           // compute matrix A plus 2 rows
        add     x12,x11,x6,lsl #2           // compute ma...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## S

### `SBGEMM`

```
    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `SbgemmKernelNeon`

```

    SbgemmKernelNeon.s

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `SbgemmKernelNeonFunction`

```
--*/
        .macro  SbgemmKernelNeonFunction Mode

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `SkipBiasAdd`

```
        //check if the Bias != nullptr
        cbz     x8,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipBiasAdd

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `save`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `sbgemm`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `set`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `single`

```
//
// Generates the code to clear the accumulators for a single row of the output
// block.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `store`

```
//
// Generates the code to store elements to the output block.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `stp`

```

        stp     q8,q10,[\AddrReg1\()],#32
.if \last_row\() == 0
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `sub`

```
.endif
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().B...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `subtract`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#4                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## T

### `The`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `This`

```

    This module implements the kernels for the bfloat16 half precision matrix/matrix
    multiply operation (SBGEMM).
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `tbnz`

```
        sub     x9,x3,#4                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `tbz`

```
        sub     x9,x9,#4
        tbz     x9,#63,.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4Loop
.L\Mode\().ProcessRemaining\Columns\().x\Rows\()....
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `they`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `this`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `used`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `using`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSbgemmCopyPackB or MlasSbgemmTransposePackB.

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `uzp1`

```
.endif
        uzp1    v4.2d,v\Vec1Reg\().2d,v\Vec2Reg\().2d
        uzp2    v5.2d,v\Vec1Reg\().2d,v\Vec2Reg\().2d
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `uzp2`

```
        uzp1    v4.2d,v\Vec1Reg\().2d,v\Vec2Reg\().2d
        uzp2    v5.2d,v\Vec1Reg\().2d,v\Vec2Reg\().2d

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Vec1Reg`

```

        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Vec2Reg`

```

        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Vec3Reg`

```

        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Vec4Reg`

```

        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `Vector`

```

    Bias -  Supplies the address of Bias Vector [1xn]

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `v10`

```
        ldr     q10,[x20],#16
        bfcvtn  v10.4h, v10.4s
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `v11`

```
        ldr     q11,[x22],#16
        bfcvtn  v11.4h, v11.4s
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `v14`

```

        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `v15`

```
.if \Columns\() > 4
        ld1     {v15.4s},[x8],#16            // load Bias[4]
        dup     v4.4s,v15.s[0]              // broadcast Bias
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `vector`

```

        ldr     x8, [sp, #0]   //Bias vector

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## W

### `w27`

```

        mov     w27, v8.S[0]
        str     w27, [\AddrReg1\()],#4
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `w28`

```
        ldr     d8,[\AddrReg1\()],#8
        ldr     w28,[\AddrReg1\()],#-8
        mov     v8.S[2], w28
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `will`

```
        ld1     {v14.4s},[x8],#16            // load Bias[0]
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup    ...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## X

### `x10`

```
.if \Rows\() > 1
        ldr     q1,[x10],#16
        bfcvtn2 v8.8h, v1.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x11`

```
.if \Rows\() > 2
        ldr     q9,[x11],#16
        bfcvtn  v9.4h, v9.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x12`

```
.if \Rows\() > 3
        ldr     q1,[x12],#16
        bfcvtn2 v9.8h, v1.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x13`

```

        OutputRow\Columns\()Element \Mode\(),x2,x13,16,17,18,19,(\Rows\() == 1)

```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x14`

```
.if \Rows\() > 2
        OutputRow\Columns\()Element \Mode\(),x14,x15,20,21,22,23,(\Rows\() == 3)
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x15`

```
.if \Rows\() > 2
        OutputRow\Columns\()Element \Mode\(),x14,x15,20,21,22,23,(\Rows\() == 3)
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x16`

```
.if \Rows\() > 4
        OutputRow\Columns\()Element \Mode\(),x16,x17,24,25,26,27,(\Rows\() == 5)
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x17`

```
.if \Rows\() > 4
        OutputRow\Columns\()Element \Mode\(),x16,x17,24,25,26,27,(\Rows\() == 5)
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x18`

```
.if \Rows\() > 6
        OutputRow\Columns\()Element \Mode\(),x18,x19,28,29,30,31,(\Rows\() == 7)
.endif
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x19`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x20`

```
//
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x21`

```
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
        .equ  .LMlasSbgemmKernel_backup_x...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x22`

```
        .equ  .LMlasSbgemmKernel_backup_x19_x20,    0
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
        .equ  .LMlasSbgemmKernel_backup_x...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x23`

```
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
        .equ  .LMlasSbgemmKernel_backup_x23_x24,    32
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x24`

```
        .equ  .LMlasSbgemmKernel_backup_x21_x22,    16
        .equ  .LMlasSbgemmKernel_backup_x23_x24,    32
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x25`

```
        .equ  .LMlasSbgemmKernel_backup_x23_x24,    32
        .equ  .LMlasSbgemmKernel_backup_x25_x26,    48
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x26`

```
        .equ  .LMlasSbgemmKernel_backup_x23_x24,    32
        .equ  .LMlasSbgemmKernel_backup_x25_x26,    48
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x27`

```
        .equ  .LMlasSbgemmKernel_backup_x25_x26,    48
        .equ  .LMlasSbgemmKernel_backup_x27_x28,    64
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x28`

```
        .equ  .LMlasSbgemmKernel_backup_x25_x26,    48
        .equ  .LMlasSbgemmKernel_backup_x27_x28,    64
        .equ  .LMlasSbgemmKernel_backup_...
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `x30`

```
//
// Stack frame layout for the sbgemm kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


## Z

### `Zero`

```

        SbgemmKernelNeonFunction Zero
        SbgemmKernelNeonFunction Add
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `zip1`

```

        zip1    v0.4s, v4.4s, v5.4s
        zip2    v1.4s, v6.4s, v7.4s
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)

### `zip2`

```
        zip1    v0.4s, v4.4s, v5.4s
        zip2    v1.4s, v6.4s, v7.4s
.if \Columns\() > 4
```

[↑ Back to docs](SbgemmKernelNeon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
