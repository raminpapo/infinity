# Keywords Index: QgemmS8S8KernelSmmla.S

**Source:** `third_party/mlas/lib/aarch64/QgemmS8S8KernelSmmla.S`
**Total Keywords:** 307

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Accumulators`

```
//
// Init Row Accumulators
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Add`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `AddrReg1`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `AddrReg2`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Amazon`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `above`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#1                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `accumulate`

```
//
// Generates the code to multiply and accumulate a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `accumulated`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `accumulators`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `add`

```
        mov     v\Vec1Reg\().16b, v7.16b
        add     v\Vec1Reg\().4s, v\Vec1Reg\().4s, v0.4s
.if \Columns\() > 2
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `affiliates`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `after`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `and`

```
//
// Generates the code to multiply and accumulate a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `anyway`

```

        // v8~v11 will anyway get set in MatrixA loading, so they are free to use now
        movi    v8.4s, #1
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `are`

```
//
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## B

### `Block`

```
//
// InitBlockAccumulators
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `BlockBy4Loop`

```

.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4Loop:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `BlockBy4PaddedLoop`

```

.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4PaddedLoop:
        LoadPackedMatrixABy16Elements \Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Blocks`

```
        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `been`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `bgt`

```
        cmp     x5,#6
        bgt     .L\Mode\().ProcessNextColumnLoop8x\Rows\()
        cbz     x5,.L\Mode\().ExitKernel
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ble`

```
        cmp     x5,#6
        ble     .L\Mode\().ProcessNextColumnLoop6x\Rows\()

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `block`

```
// Generates the code to initialize the accumulators for a single row of the output
// block.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `blt`

```
        cmp     x5,#0
        blt     .L\Mode\().Output14ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),16,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `boardcast`

```
.L\Mode\().InitBlock\Columns\().x\Rows\().SkipScaleByZeroPointB:
        dup     v4.4s, v12.s[0]           //boardcast RowSums
        dup     v5.4s, ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `broadcast`

```
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
        dup ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `buffer`

```
//  x10 for ColumnSumBuffer pointer
//  x11 for ZeroPointB buffer pointer
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## C

### `ColumnSum`

```
//
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ColumnSumBuffer`

```
//  x7 for RowSumsBuffer pointer
//  x10 for ColumnSumBuffer pointer
//  x11 for ZeroPointB buffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ColumnSums`

```
//  v12~v13 for RowSums values
//  v14~v15 for ColumnSums values
//  v0~v3 for ZeroPointB values
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Columns`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Compute`

```
//
// ComputeBlockLoop
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ComputeBlockLoop`

```
//
// ComputeBlockLoop
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `can`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `cbz`

```

        cbz     x11,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `cmp`

```
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
        ble     .L\Mode\().ProcessNextColumnLoop...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `code`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `column`

```
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
        dup ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `com`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `compute`

```
//
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `correct`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#1                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `count`

```

        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `d10`

```
        .equ  .LMlasQgemmKernel_backup_d8_d9,      80
        .equ  .LMlasQgemmKernel_backup_d10_d11,    96
        .equ  .LMlasQgemmKernel_backup_d12...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `d11`

```
        .equ  .LMlasQgemmKernel_backup_d8_d9,      80
        .equ  .LMlasQgemmKernel_backup_d10_d11,    96
        .equ  .LMlasQgemmKernel_backup_d12...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `d12`

```
        .equ  .LMlasQgemmKernel_backup_d10_d11,    96
        .equ  .LMlasQgemmKernel_backup_d12_d13,    112
        .equ  .LMlasQgemmKernel_backup_d1...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `d13`

```
        .equ  .LMlasQgemmKernel_backup_d10_d11,    96
        .equ  .LMlasQgemmKernel_backup_d12_d13,    112
        .equ  .LMlasQgemmKernel_backup_d1...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `d14`

```
        .equ  .LMlasQgemmKernel_backup_d12_d13,    112
        .equ  .LMlasQgemmKernel_backup_d14_d15,    128
        .equ  .LMlasQgemmKernel_SavedReg...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `d15`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `data`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `dup`

```
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
        dup ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## E

### `Element`

```

// LoadPackedMatrixABy16Elements
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ExitKernel`

```
        bgt     .L\Mode\().ProcessNextColumnLoop8x\Rows\()
        cbz     x5,.L\Mode\().ExitKernel

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `each`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `elements`

```
//
// Generates the code to load 16 elements from matrix A.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `else`

```
        ldr     q8,[x0],#8
.else
        ldr     q8,[x0],#16
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `end`

```
        add     v\Vec2Reg\().4s, v\Vec2Reg\().4s, v1.4s
.endif
.if \Columns\() > 4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `endif`

```
        add     v\Vec2Reg\().4s, v\Vec2Reg\().4s, v1.4s
.endif
.if \Columns\() > 4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `entries`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `equ`

```
//
        .equ  .LMlasQgemmKernel_backup_x19_x20,    0
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `every`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmS8S8KernelSmmla\Mode\()

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `fixed`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `for`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `frame`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `free`

```

        // v8~v11 will anyway get set in MatrixA loading, so they are free to use now
        movi    v8.4s, #1
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `from`

```
//
// Generates the code to load 16 elements from matrix A.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## G

### `Generates`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `get`

```

        // v8~v11 will anyway get set in MatrixA loading, so they are free to use now
        movi    v8.4s, #1
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## H

### `handled`

```
        .macro  ProcessRows Mode, Rows
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `has`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `have`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## I

### `Inc`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Init`

```
//
// Init Row Accumulators
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `InitBlock`

```
//
// InitBlockAccumulators
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `InitBlockAccumulators`

```
//
// InitBlockAccumulators
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `InitRowAccumulators`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Int8`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ifeqs`

```

.ifeqs "\Mode\()","Add"
        ldr     s8,[\AddrReg1\()],#0
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `implements`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `initialize`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `initialized`

```
//
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `input`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `into`

```
//
// Generates the code to multiply and accumulate into the output block.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `its`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `kernels`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## L

### `LMlasQgemmKernel_SavedRegisters`

```
        .equ  .LMlasQgemmKernel_backup_d14_d15,    128
        .equ  .LMlasQgemmKernel_SavedRegisters,    144
        .equ  .LMlasQgemmKernel_SavedReg...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_SavedRegisters_Neg`

```
        .equ  .LMlasQgemmKernel_SavedRegisters,    144
        .equ  .LMlasQgemmKernel_SavedRegisters_Neg, -144

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_d10_d11`

```
        .equ  .LMlasQgemmKernel_backup_d8_d9,      80
        .equ  .LMlasQgemmKernel_backup_d10_d11,    96
        .equ  .LMlasQgemmKernel_backup_d12...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_d12_d13`

```
        .equ  .LMlasQgemmKernel_backup_d10_d11,    96
        .equ  .LMlasQgemmKernel_backup_d12_d13,    112
        .equ  .LMlasQgemmKernel_backup_d1...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_d14_d15`

```
        .equ  .LMlasQgemmKernel_backup_d12_d13,    112
        .equ  .LMlasQgemmKernel_backup_d14_d15,    128
        .equ  .LMlasQgemmKernel_SavedReg...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_d8_d9`

```
        .equ  .LMlasQgemmKernel_backup_x27_x28,    64
        .equ  .LMlasQgemmKernel_backup_d8_d9,      80
        .equ  .LMlasQgemmKernel_backup_d10...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_x19_x20`

```
//
        .equ  .LMlasQgemmKernel_backup_x19_x20,    0
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_x21_x22`

```
        .equ  .LMlasQgemmKernel_backup_x19_x20,    0
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
        .equ  .LMlasQgemmKernel_backup_x23_...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_x23_x24`

```
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
        .equ  .LMlasQgemmKernel_backup_x23_x24,    32
        .equ  .LMlasQgemmKernel_backup_x25...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_x25_x26`

```
        .equ  .LMlasQgemmKernel_backup_x23_x24,    32
        .equ  .LMlasQgemmKernel_backup_x25_x26,    48
        .equ  .LMlasQgemmKernel_backup_x27...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LMlasQgemmKernel_backup_x27_x28`

```
        .equ  .LMlasQgemmKernel_backup_x25_x26,    48
        .equ  .LMlasQgemmKernel_backup_x27_x28,    64
        .equ  .LMlasQgemmKernel_backup_d8_...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `LoadPackedMatrixABy16Elements`

```

// LoadPackedMatrixABy16Elements
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `last`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `last_row`

```

        .macro  OutputRow2Element Mode, AddrReg1, AddrReg2, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, last_row

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `layout`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ld1`

```

        ld1     {v14.4s},[x10],#16            // load ColumnSumBuffer[0]
.if \Columns\() > 4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ldp`

```
.ifeqs "\Mode\()","Add"
        ldp     q8,q10,[\AddrReg1\()],#0
.if \last_row\() == 0
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ldr`

```
.if \Rows\() == 1
        ldr     q8,[x0],#8
.else
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `load`

```

        ld1     {v14.4s},[x10],#16            // load ColumnSumBuffer[0]
.if \Columns\() > 4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `loading`

```

        // v8~v11 will anyway get set in MatrixA loading, so they are free to use now
        movi    v8.4s, #1
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `loop`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `lsl`

```

        add     x13,x2,x6,lsl #2            // compute matrix C plus 1 row
        add     x14,x13,x6,lsl #2           // compute matrix C plus 2 row...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MLAS_GEMM_S8S8_KERNEL_SMMLA`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MatrixA`

```

        // v8~v11 will anyway get set in MatrixA loading, so they are free to use now
        movi    v8.4s, #1
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MatrixAReg`

```

        .macro  MultiplyAccumulateRow Columns, MatrixAReg, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MlasGemmQuantCopyPackA`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SMMLA>.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MlasGemmS8S8KernelSmmla`

```

        FUNCTION_ENTRY MlasGemmS8S8KernelSmmla\Mode\()

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Mode`

```
//
        .macro  InitBlockAccumulators Mode, Columns, Rows

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MultiplyAccumulateBlock`

```
//
// MultiplyAccumulateBlock
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `MultiplyAccumulateRow`

```
//
// MultiplyAccumulateRow
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `matrices`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `matrix`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `module`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `mov`

```
        mul     v7.4s, v\RowSumReg\().4s, v8.4s
        mov     v\Vec1Reg\().16b, v7.16b
        add     v\Vec1Reg\().4s, v\Vec1Reg\().4s, v0.4s
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `movi`

```
        // v8~v11 will anyway get set in MatrixA loading, so they are free to use now
        movi    v8.4s, #1
        movi    v9.4s, #1
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `mul`

```
    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `multiply`

```
    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `must`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `need`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `now`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `nullptr`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `number`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## O

### `Optionally`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Otherwise`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Output`

```
        add     x9,x9,#1                    // correct for over-subtract above
        cbz     x9,.L\Mode\().Output\Columns\().x\Rows\().Block

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Output10ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output10ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),12,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Output14ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output14ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),16,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Output2ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output2ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),4,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Output6ElementsOnlyFor`

```
        cmp     x5,#0
        blt     .L\Mode\().Output6ElementsOnlyFor\Rows\()
        OutputBlock \Mode\(),8,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputBlock`

```
//
// OutputBlock
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow`

```
//
// OutputRow2Element
// OutputRow4Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow10Element`

```
// OutputRow8Element
// OutputRow10Element
// OutputRow12Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow12Element`

```
// OutputRow10Element
// OutputRow12Element
// OutputRow14Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow14Element`

```
// OutputRow12Element
// OutputRow14Element
// OutputRow16Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow16Element`

```
// OutputRow14Element
// OutputRow16Element
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow2Element`

```
//
// OutputRow2Element
// OutputRow4Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow4Element`

```
// OutputRow2Element
// OutputRow4Element
// OutputRow6Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow6Element`

```
// OutputRow4Element
// OutputRow6Element
// OutputRow8Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `OutputRow8Element`

```
// OutputRow6Element
// OutputRow8Element
// OutputRow10Element
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `offset`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `offsets`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `operation`

```
    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `output`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `over`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## P

### `PackedCountK`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Process`

```
        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessCountMLessThan2`

```
        cmp     x4,#2
        blt     .L\Mode\().ProcessCountMLessThan2

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessCountMLessThan4`

```
        cmp     x4,#4
        blt     .L\Mode\().ProcessCountMLessThan4
        ProcessRows \Mode\(),4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessCountMLessThan8`

```
        cmp     x4,#8
        blt     .L\Mode\().ProcessCountMLessThan8
        ld1     {v13.4s},[x7],#16            // load row sum 5 ~ 8
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessNextColumnLoop2x`

```
        cmp     x5,#2
        ble     .L\Mode\().ProcessNextColumnLoop2x\Rows\()
        ComputeBlockLoop \Mode\(),4,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessNextColumnLoop4x`

```
        cmp     x5,#4
        ble     .L\Mode\().ProcessNextColumnLoop4x\Rows\()
        ComputeBlockLoop \Mode\(),6,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessNextColumnLoop6x`

```
        cmp     x5,#6
        ble     .L\Mode\().ProcessNextColumnLoop6x\Rows\()

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessNextColumnLoop8x`

```

.L\Mode\().ProcessNextColumnLoop8x\Rows\():
        ComputeBlockLoop \Mode\(),8,\Rows\()
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessRemaining`

```
        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ProcessRows`

```
//
// ProcessRows
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `packed`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `per`

```
    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `plus`

```

        add     x13,x2,x6,lsl #2            // compute matrix C plus 1 row
        add     x14,x13,x6,lsl #2           // compute matrix C plus 2 row...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `point`

```
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
//  x10 for ColumnSumBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `pointer`

```
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
//  x10 for ColumnSumBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `pre`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `precision`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `process`

```

        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `produce`

```
//
// Generates the code to loop over K entries of the input matrices to produce
// the output block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `QgemmS8S8KernelSmmla`

```

    QgemmS8S8KernelSmmla.s

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `QgemmS8S8KernelSmmlaFunction`

```

       .macro  QgemmS8S8KernelSmmlaFunction Mode

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `q10`

```
.if \Rows\() > 4
        ldr     q10,[x0],#16
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `q11`

```
.if \Rows\() > 6
        ldr     q11,[x0],#16
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `quantization`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## R

### `Reserved`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Rights`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Row`

```
//
// Init Row Accumulators
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `RowSum`

```
//
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `RowSumBuffer`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `RowSumReg`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `RowSums`

```
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
//  x10 for ColumnSumBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `RowSumsBuffer`

```
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
//  x10 for ColumnSumBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Rows`

```
//
        .macro  InitBlockAccumulators Mode, Columns, Rows

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `reload`

```
        OutputBlock \Mode\(),16,\Rows\()
        mov     x0,x8               // reload matrix A
        cmp     x5,#6
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ret`

```
        .macro  ProcessRows Mode, Rows
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `return`

```
        .macro  ProcessRows Mode, Rows
        mov     x4,#\Rows\()                   // return number of rows handled
        cmp     x5,#6
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `row`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `rows`

```
// Generates the code to process a compute and store the output block for a
// fixed number of rows.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## S

### `SkipScaleByZeroPointB`

```

        cbz     x11,.L\Mode\().InitBlock\Columns\().x\Rows\().SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `save`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `scaled`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `set`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `single`

```
//
// Generates the code to initialize the accumulators for a single row of the output
// block.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `smmla`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `store`

```
//
// Generates the code to store elements to the output block.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `stp`

```

        stp     q8,q10,[\AddrReg1\()],#32
.if \last_row\() == 0
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `sub`

```

        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `subtract`

```
.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks:
        add     x9,x9,#1                    // correct for over-subtract above
        cbz   ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `sum`

```
.if \Rows\() > 4
        dup     v4.4s,v13.s[0]         // broadcast row sums
        dup     v5.4s,v13.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `sums`

```
.if \Rows\() > 4
        dup     v4.4s,v13.s[0]         // broadcast row sums
        dup     v5.4s,v13.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## T

### `The`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `These`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `This`

```

    This module implements the kernels for the Int8 precision matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `tbnz`

```
        sub     x9,x3,#1                   //  block count to process
        tbnz    x9,#63,.L\Mode\().ProcessRemaining\Columns\().x\Rows\().Blocks

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `tbz`

```
        sub     x9,x9,#1
        tbz     x9,#63,.L\Mode\().Compute\Columns\().x\Rows\().BlockBy4Loop
.L\Mode\().ProcessRemaining\Columns\().x\Rows\()....
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `tensor`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `these`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `they`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `this`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `use`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `used`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `using`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>.

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `uzp1`

```

        uzp1    v6.2d, v4.2d, v5.2d

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `uzp2`

```
        uzp1    v4.2d,v\Vec1Reg\().2d,v\Vec2Reg\().2d
        uzp2    v5.2d,v\Vec1Reg\().2d,v\Vec2Reg\().2d

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Vec1Reg`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Vec2Reg`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Vec3Reg`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `Vec4Reg`

```
//
        .macro  InitRowAccumulators Columns, Vec1Reg, Vec2Reg, Vec3Reg, Vec4Reg, RowSumReg

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `v10`

```
.if \Columns\() > 4
        mul     v7.4s, v\RowSumReg\().4s, v10.4s
        mov     v\Vec3Reg\().16b, v7.16b
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `v11`

```
.if \Columns\() > 6
        mul     v7.4s, v\RowSumReg\().4s, v11.4s
        mov     v\Vec4Reg\().16b, v7.16b
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `v12`

```
//
//  v12~v13 for RowSums values
//  v14~v15 for ColumnSums values
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `v13`

```
//
//  v12~v13 for RowSums values
//  v14~v15 for ColumnSums values
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `v14`

```
//  v12~v13 for RowSums values
//  v14~v15 for ColumnSums values
//  v0~v3 for ZeroPointB values
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `v15`

```
//  v12~v13 for RowSums values
//  v14~v15 for ColumnSums values
//  v0~v3 for ZeroPointB values
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `values`

```
//
//  v12~v13 for RowSums values
//  v14~v15 for ColumnSums values
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## W

### `w27`

```

        mov     w27, v8.S[0]
        str     w27, [\AddrReg1\()],#4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `w28`

```
        ldr     d8,[\AddrReg1\()],#8
        ldr     w28,[\AddrReg1\()],#-8
        mov     v8.S[2], w28
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `will`

```
.endif
        // v4~v7 will be set to matrixB after this, so, they can used now
        dup     v4.4s,v14.s[0]              // broadcast column
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## X

### `x10`

```
//  x7 for RowSumsBuffer pointer
//  x10 for ColumnSumBuffer pointer
//  x11 for ZeroPointB buffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x11`

```
//  x10 for ColumnSumBuffer pointer
//  x11 for ZeroPointB buffer pointer
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x13`

```

        OutputRow\Columns\()Element \Mode\(),x2,x13,16,17,18,19,(\Rows\() == 1)

```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x14`

```
.if \Rows\() > 2
        OutputRow\Columns\()Element \Mode\(),x14,x15,20,21,22,23,(\Rows\() == 3)
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x15`

```
.if \Rows\() > 2
        OutputRow\Columns\()Element \Mode\(),x14,x15,20,21,22,23,(\Rows\() == 3)
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x16`

```
.if \Rows\() > 4
        OutputRow\Columns\()Element \Mode\(),x16,x17,24,25,26,27,(\Rows\() == 5)
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x17`

```
.if \Rows\() > 4
        OutputRow\Columns\()Element \Mode\(),x16,x17,24,25,26,27,(\Rows\() == 5)
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x18`

```
.if \Rows\() > 6
        OutputRow\Columns\()Element \Mode\(),x18,x19,28,29,30,31,(\Rows\() == 7)
.endif
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x19`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x20`

```
//
        .equ  .LMlasQgemmKernel_backup_x19_x20,    0
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x21`

```
        .equ  .LMlasQgemmKernel_backup_x19_x20,    0
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
        .equ  .LMlasQgemmKernel_backup_x23_...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x22`

```
        .equ  .LMlasQgemmKernel_backup_x19_x20,    0
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
        .equ  .LMlasQgemmKernel_backup_x23_...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x23`

```
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
        .equ  .LMlasQgemmKernel_backup_x23_x24,    32
        .equ  .LMlasQgemmKernel_backup_x25...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x24`

```
        .equ  .LMlasQgemmKernel_backup_x21_x22,    16
        .equ  .LMlasQgemmKernel_backup_x23_x24,    32
        .equ  .LMlasQgemmKernel_backup_x25...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x25`

```
        .equ  .LMlasQgemmKernel_backup_x23_x24,    32
        .equ  .LMlasQgemmKernel_backup_x25_x26,    48
        .equ  .LMlasQgemmKernel_backup_x27...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x26`

```
        .equ  .LMlasQgemmKernel_backup_x23_x24,    32
        .equ  .LMlasQgemmKernel_backup_x25_x26,    48
        .equ  .LMlasQgemmKernel_backup_x27...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x27`

```
        .equ  .LMlasQgemmKernel_backup_x25_x26,    48
        .equ  .LMlasQgemmKernel_backup_x27_x28,    64
        .equ  .LMlasQgemmKernel_backup_d8_...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x28`

```
        .equ  .LMlasQgemmKernel_backup_x25_x26,    48
        .equ  .LMlasQgemmKernel_backup_x27_x28,    64
        .equ  .LMlasQgemmKernel_backup_d8_...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `x30`

```
//
// Stack frame layout for the smmla kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


## Z

### `Zero`

```
//
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `ZeroPointB`

```
//
//  Accumulators are initialized to ZeroPointB * RowSum + ColumnSum
//  x7 for RowSumsBuffer pointer
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `zero`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `zip1`

```

        zip1    v0.4s, v4.4s, v5.4s
        zip2    v1.4s, v6.4s, v7.4s
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)

### `zip2`

```
        zip1    v0.4s, v4.4s, v5.4s
        zip2    v1.4s, v6.4s, v7.4s
.if \Columns\() > 4
```

[↑ Back to docs](QgemmS8S8KernelSmmla_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
