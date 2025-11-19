# Keywords Index: QgemmU8X8KernelNeon.S

**Source:** `third_party/mlas/lib/aarch32/QgemmU8X8KernelNeon.S`
**Total Keywords:** 223

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `AddMode`

```
.LGemmU8X8.M4.StoreOutputPartial:
        cbz     r5,.LGemmU8X8.M4.StoreOutputPartial.AddMode

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `accumulated`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `accumulating`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `accumulators`

```
//      q6-q7 (d12-d15)     ColumnSumBuffer data
//      q8-q15              accumulators[4][2]
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this i...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `add`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `address`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `adjust`

```
        vmlal.u16 q15,d3,d7[3]
        subs    r12,#8                      // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputPartial
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `and`

```

    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `arch`

```
        .syntax unified
        .arch   armv7-a
        .thumb
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `are`

```
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `armv7`

```
        .syntax unified
        .arch   armv7-a
        .thumb
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## B

### `been`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `beq`

```
        cmp     r4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        cmp     r4,#4                 ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `blo`

```
        cmp     r4,#4                       // CountM < 4?
        blo     .LGemmU8X8.M2.ProcessNextColumnLoop

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `bne`

```
        cmp     r12,#0
        bne     .LGemmU8X8.M4.ProcessNextColumnLoop

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## C

### `ColumnSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 12 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 1...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ComputeBlockLoop`

```
        vadd.u32 q15,q15,q7
        b       .LGemmU8X8.M4.ComputeBlockLoop

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ComputeBlockLoopFinish`

```
        subs    r3,#1
        beq     .LGemmU8X8.M4.ComputeBlockLoopFinish
        vmlal.u16 q8,d0,d4[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `CountM`

```
        .equ    .LGemmU8X8KernelFrame_SavedRegisters, .LGemmU8X8KernelFrame_SavedGeneralRegisters + .LGemmU8X8KernelFrame_SavedNeonRegisters
        ....
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `CountN`

```
        .equ    .LGemmU8X8KernelFrame_CountM, 0 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_CountN, 4 + .LGemmU8X8Ker...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `cbnz`

```
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    r5,.LGemmU8X8.M4.SkipAccumulateOutput
        vld1.32 {d0-d3},[r2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `cbz`

```
        vdup.32 q15,d11[1]
        cbz     r7,.LGemmU8X8.M4.SkipScaleByZeroPointB
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `cmp`

```
        mov     r9,r3
        cmp     r4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `column`

```

    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `columns`

```

    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `computing`

```
.LGemmU8X8.M4.ComputeBlockLoopFinish:
        vmlal.u16 q8,d0,d4[2]               // finish computing tail vectors
        vmlal.u16 q9,d1,d4[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `contents`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d10`

```
//      q4 (d8-d9)          packed matrix A data
//      q5 (d10-d11)        RowSumBuffer data
//      q6-q7 (d12-d15)     ColumnSumBuffer data
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d11`

```
//      q4 (d8-d9)          packed matrix A data
//      q5 (d10-d11)        RowSumBuffer data
//      q6-q7 (d12-d15)     ColumnSumBuffer data
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d12`

```
//      q5 (d10-d11)        RowSumBuffer data
//      q6-q7 (d12-d15)     ColumnSumBuffer data
//      q8-q15              accumulators[4][2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d15`

```
//      q5 (d10-d11)        RowSumBuffer data
//      q6-q7 (d12-d15)     ColumnSumBuffer data
//      q8-q15              accumulators[4][2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d16`

```
.LGemmU8X8.M4.SkipAccumulateOutput:
        vst1.32 {d16-d19},[r2]!
        vst1.32 {d20-d23},[r0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d17`

```
        beq     .LGemmU8X8.M4.StoreOutputPartial2.ZeroMode
        vst1.32 {d16-d17},[r2]!
        vmov    q8,q9                       // shift remain...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d19`

```
.LGemmU8X8.M4.SkipAccumulateOutput:
        vst1.32 {d16-d19},[r2]!
        vst1.32 {d20-d23},[r0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d20`

```
        vst1.32 {d16-d19},[r2]!
        vst1.32 {d20-d23},[r0]
        vst1.32 {d24-d27},[r3]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d21`

```
        vmov    q8,q9                       // shift remaining elements down
        vst1.32 {d20-d21},[r0]!
        vmov    q10,q11
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d23`

```
        vst1.32 {d16-d19},[r2]!
        vst1.32 {d20-d23},[r0]
        vst1.32 {d24-d27},[r3]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d24`

```
        vst1.32 {d20-d23},[r0]
        vst1.32 {d24-d27},[r3]
        vst1.32 {d28-d31},[r4]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d25`

```
        vmov    q10,q11
        vst1.32 {d24-d25},[r3]!
        vmov    q12,q13
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d27`

```
        vst1.32 {d20-d23},[r0]
        vst1.32 {d24-d27},[r3]
        vst1.32 {d28-d31},[r4]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d28`

```
        vst1.32 {d24-d27},[r3]
        vst1.32 {d28-d31},[r4]
        cmp     r12,#0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d29`

```
        vmov    q12,q13
        vst1.32 {d28-d29},[r4]!
        vmov    q14,q15
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `d31`

```
        vst1.32 {d24-d27},[r3]
        vst1.32 {d28-d31},[r4]
        cmp     r12,#0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `data`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `depends`

```
        A and matrix C. The actual number of rows handled for this invocation
        depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `dimension`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `down`

```
        vst1.32 {d16-d17},[r2]!
        vmov    q8,q9                       // shift remaining elements down
        vst1.32 {d20-d21},[r0]!
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## E

### `ExitKernel`

```

.LGemmU8X8.M4.ExitKernel:
        mov     r0,#4                       // return number of rows handled
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `each`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `either`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `elements`

```
        vst1.32 {d16-d17},[r2]!
        vmov    q8,q9                       // shift remaining elements down
        vst1.32 {d20-d21},[r0]!
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `else`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `end`

```
        A and matrix C. The actual number of rows handled for this invocation
        depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `equ`

```

        .equ    .LGemmU8X8KernelFrame_SavedGeneralRegisters, (7 * 4)
        .equ    .LGemmU8X8KernelFrame_SavedNeonRegisters, (8 * 8)
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `every`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `existing`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmU8X8KernelNeon

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `finish`

```
.LGemmU8X8.M4.ComputeBlockLoopFinish:
        vmlal.u16 q8,d0,d4[2]               // finish computing tail vectors
        vmlal.u16 q9,d1,d4[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `first`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `frame`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `from`

```

    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## H

### `handled`

```
    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this i...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `has`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `have`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## I

### `implementation`

```
        A and matrix C. The actual number of rows handled for this invocation
        depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `into`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `invocation`

```
    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this i...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `iterate`

```
    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## L

### `LGemmU8X8`

```

        .equ    .LGemmU8X8KernelFrame_SavedGeneralRegisters, (7 * 4)
        .equ    .LGemmU8X8KernelFrame_SavedNeonRegisters, (8 * 8)
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ColumnSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 12 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 1...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_CountM`

```
        .equ    .LGemmU8X8KernelFrame_SavedRegisters, .LGemmU8X8KernelFrame_SavedGeneralRegisters + .LGemmU8X8KernelFrame_SavedNeonRegisters
        ....
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_CountN`

```
        .equ    .LGemmU8X8KernelFrame_CountM, 0 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_CountN, 4 + .LGemmU8X8Ker...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_RowSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_ldc, 8 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 12 + .LGemmU8X...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_SavedGeneralRegisters`

```

        .equ    .LGemmU8X8KernelFrame_SavedGeneralRegisters, (7 * 4)
        .equ    .LGemmU8X8KernelFrame_SavedNeonRegisters, (8 * 8)
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_SavedNeonRegisters`

```
        .equ    .LGemmU8X8KernelFrame_SavedGeneralRegisters, (7 * 4)
        .equ    .LGemmU8X8KernelFrame_SavedNeonRegisters, (8 * 8)
        .equ   ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_SavedRegisters`

```
        .equ    .LGemmU8X8KernelFrame_SavedNeonRegisters, (8 * 8)
        .equ    .LGemmU8X8KernelFrame_SavedRegisters, .LGemmU8X8KernelFrame_SavedGen...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 20 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 24 + .LGem...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 16 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 20 ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ldc`

```
        .equ    .LGemmU8X8KernelFrame_CountN, 4 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ldc, 8 + .LGemmU8X8Kernel...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `layout`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ldc`

```
        .equ    .LGemmU8X8KernelFrame_CountN, 4 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ldc, 8 + .LGemmU8X8Kernel...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ldr`

```
        vpush   {d8-d15}
        ldr     r4,[sp,#.LGemmU8X8KernelFrame_CountM]
        ldr     r5,[sp,#.LGemmU8X8KernelFrame_ZeroMode]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `load`

```
        ldr     r12,[sp,#.LGemmU8X8KernelFrame_CountN]
        vld1.32 {d10-d11},[r9]              // load RowSumBuffer
        mov     r6,r0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `lsl`

```
        vmlal.u16 q9,d1,d4[2]
        add     r0,r2,r10,lsl #2            // compute output row 2
        vmlal.u16 q10,d0,d5[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `MLAS_GEMM_U8X8_KERNEL_NEON`

```
    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `MlasGemmQuantCopyPackA`

```
    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (r1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_U8X8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `MlasGemmU8X8KernelNeon`

```

        FUNCTION_ENTRY MlasGemmU8X8KernelNeon

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `mov`

```
        vld1.32 {d10-d11},[r9]              // load RowSumBuffer
        mov     r6,r0
        mov     r9,r3
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `must`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `next`

```
        vmovl.u8 q1,d2
        vldr    d8,[r0]                     // load next packed A0
        vmlal.u16 q12,d0,d6[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `nullptr`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `number`

```

    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## O

### `Optionally`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Otherwise`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `offset`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `offsets`

```
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `output`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `over`

```
    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `overwriting`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## P

### `PackedCountK`

```

    PackedCountK (r3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Process`

```
        cmp     r4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        cmp     r4,#4                 ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ProcessNextColumnLoop`

```
        cmp     r4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        cmp     r4,#4                 ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `packed`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `partial`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `per`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `point`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `pop`

```
        mov     r0,#4                       // return number of rows handled
        vpop    {d8-d15}
        pop     {r4,r5,r6,r7,r8,r9,r10}
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `pre`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `push`

```

        push    {r4,r5,r6,r7,r8,r9,r10}
        vpush   {d8-d15}
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `QgemmU8X8KernelNeon`

```

    QgemmU8X8KernelNeon.s

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q10`

```
        vmul.u32 q8,q9,q4
        vmul.u32 q10,q11,q4
        vmul.u32 q12,q13,q4
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q11`

```
        vdup.32 q9,d10[0]
        vdup.32 q11,d10[1]
        vdup.32 q13,d11[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q12`

```
        vmul.u32 q10,q11,q4
        vmul.u32 q12,q13,q4
        vmul.u32 q14,q15,q4
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q13`

```
        vdup.32 q11,d10[1]
        vdup.32 q13,d11[0]
        vdup.32 q15,d11[1]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q14`

```
        vmul.u32 q12,q13,q4
        vmul.u32 q14,q15,q4
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB1
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q15`

```
//      q6-q7 (d12-d15)     ColumnSumBuffer data
//      q8-q15              accumulators[4][2]
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `quantization`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## R

### `Register`

```

        .equ    .LGemmU8X8KernelFrame_SavedGeneralRegisters, (7 * 4)
        .equ    .LGemmU8X8KernelFrame_SavedNeonRegisters, (8 * 8)
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `RowSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_ldc, 8 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 12 + .LGemmU8X...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `r10`

```

        push    {r4,r5,r6,r7,r8,r9,r10}
        vpush   {d8-d15}
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `r12`

```
        ldr     r10,[sp,#.LGemmU8X8KernelFrame_ldc]
        ldr     r12,[sp,#.LGemmU8X8KernelFrame_CountN]
        vld1.32 {d10-d11},[r9]             ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `reload`

```
        vldr    d0,[r1]                     // load packed B0
        mov     r0,r6                       // reload matrix A
        vld1.32 {d12-d15}...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `remaining`

```
        vmlal.u16 q15,d3,d7[3]
        subs    r12,#8                      // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputPartial
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `return`

```
.LGemmU8X8.M4.ExitKernel:
        mov     r0,#4                       // return number of rows handled
        vpop    {d8-d15}
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## S

### `SkipAccumulateOutput`

```
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    r5,.LGemmU8X8.M4.SkipAccumulateOutput
        vld1.32 {d0-d3},[r2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `SkipScaleByZeroPointB`

```
        vdup.32 q15,d11[1]
        cbz     r7,.LGemmU8X8.M4.SkipScaleByZeroPointB
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Store`

```
        subs    r12,#8                      // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    r5,.LGemmU8X8....
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `StoreOutputPartial`

```
        subs    r12,#8                      // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    r5,.LGemmU8X8....
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `StoreOutputPartial1`

```
        tst     r12,#2
        beq     .LGemmU8X8.M4.StoreOutputPartial1.ZeroMode
        vst1.32 {d16},[r2]!
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `StoreOutputPartial2`

```
        tst     r12,#4
        beq     .LGemmU8X8.M4.StoreOutputPartial2.ZeroMode
        vst1.32 {d16-d17},[r2]!
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Supplies`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `scaled`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `shift`

```
        vst1.32 {d16-d17},[r2]!
        vmov    q8,q9                       // shift remaining elements down
        vst1.32 {d20-d21},[r0]!
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `subs`

```
        add     r1,#32
        subs    r3,#1
        beq     .LGemmU8X8.M4.ComputeBlockLoopFinish
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `sum`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `syntax`

```

        .syntax unified
        .arch   armv7-a
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## T

### `The`

```

    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `These`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `tail`

```
.LGemmU8X8.M4.ComputeBlockLoopFinish:
        vmlal.u16 q8,d0,d4[2]               // finish computing tail vectors
        vmlal.u16 q9,d1,d4[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `tensor`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `these`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for matrix
        A and matrix C. The actual number of rows handled for this i...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `thumb`

```
        .arch   armv7-a
        .thumb

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `tst`

```
.LGemmU8X8.M4.StoreOutputPartial.ZeroMode:
        tst     r12,#4
        beq     .LGemmU8X8.M4.StoreOutputPartial2.ZeroMode
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## U

### `U8X8`

```

    QgemmU8X8KernelNeon.s

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `u16`

```
        vldr    d2,[r1,#8]                  // load packed B1
        vmlal.u16 q8,d0,d4[0]
        vmlal.u16 q9,d1,d4[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `u32`

```
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB0
        vmul.u32 q8,q9,q4
        vmul.u32 q10,q11,q4
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `unified`

```

        .syntax unified
        .arch   armv7-a
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `usage`

```
//
// Register usage:
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `using`

```
    A (r0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vadd`

```
        vldr    d8,[r0]                     // load first packed A0
        vadd.u32 q8,q8,q6
        vadd.u32 q9,q9,q7
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `values`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vdup`

```
        vmovl.u8 q0,d0
        vdup.32 q9,d10[0]
        vdup.32 q11,d10[1]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vectors`

```
.LGemmU8X8.M4.ComputeBlockLoopFinish:
        vmlal.u16 q8,d0,d4[2]               // finish computing tail vectors
        vmlal.u16 q9,d1,d4[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vld1`

```
        ldr     r12,[sp,#.LGemmU8X8KernelFrame_CountN]
        vld1.32 {d10-d11},[r9]              // load RowSumBuffer
        mov     r6,r0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vldr`

```
.LGemmU8X8.M4.ProcessNextColumnLoop:
        vldr    d0,[r1]                     // load packed B0
        mov     r0,r6                       // relo...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vmlal`

```
        vldr    d2,[r1,#8]                  // load packed B1
        vmlal.u16 q8,d0,d4[0]
        vmlal.u16 q9,d1,d4[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vmov`

```
        mov     r3,r9                       // reload PackedCountK
        vmovl.u8 q0,d0
        vdup.32 q9,d10[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vmovl`

```
        mov     r3,r9                       // reload PackedCountK
        vmovl.u8 q0,d0
        vdup.32 q9,d10[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vmul`

```
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB0
        vmul.u32 q8,q9,q4
        vmul.u32 q10,q11,q4
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vpop`

```
        mov     r0,#4                       // return number of rows handled
        vpop    {d8-d15}
        pop     {r4,r5,r6,r7,r8,r9,r10}
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vpush`

```
        push    {r4,r5,r6,r7,r8,r9,r10}
        vpush   {d8-d15}
        ldr     r4,[sp,#.LGemmU8X8KernelFrame_CountM]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vst1`

```
.LGemmU8X8.M4.SkipAccumulateOutput:
        vst1.32 {d16-d19},[r2]!
        vst1.32 {d20-d23},[r0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## Z

### `ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 20 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 24 + .LGem...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 16 + .LGemmU8X8KernelFrame_SavedRegisters
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 20 ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ZeroPointB0`

```
        cbz     r7,.LGemmU8X8.M4.SkipScaleByZeroPointB
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB0
        vmul.u32 q8,q9,q4
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ZeroPointB1`

```
        vmul.u32 q14,q15,q4
        vld1.32 {d8-d9},[r7]!               // load ZeroPointB1
        vmul.u32 q9,q9,q4
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `zero`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
