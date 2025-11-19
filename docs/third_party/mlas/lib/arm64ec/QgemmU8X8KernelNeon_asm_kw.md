# Keywords Index: QgemmU8X8KernelNeon.asm

**Source:** `third_party/mlas/lib/arm64ec/QgemmU8X8KernelNeon.asm`
**Total Keywords:** 239

---


## A

### `A64NAME`

```

        NESTED_ENTRY_COMDAT A64NAME(MlasGemmU8X8KernelNeon)

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ARMASM64`

```
//
// Define instruction aliases not implemented by ARMASM64.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `accumulated`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `accumulating`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `adjust`

```
        umlal2  v15.4s,v1.8h,v3.h[7]
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `aliases`

```
//
// Define instruction aliases not implemented by ARMASM64.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `and`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `are`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `asm`

```

    QgemmU8X8KernelNeon.asm

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## B

### `been`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `beq`

```
        cmp     x4,#1                       // CountM == 1?
        beq     ProcessNextColumnLoopM1
        cmp     x4,#4                       // Cou...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `blo`

```
        cmp     x4,#4                       // CountM < 4?
        blo     ProcessNextColumnLoopM2

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## C

### `ColumnSumBuffer`

```
#define GemmU8X8KernelFrame_SavedRegisters           GemmU8X8KernelFrame_SavedNeonRegisters
#define GemmU8X8KernelFrame_ColumnSumBuffer          (0 + ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ColumnSumBuffer0`

```
        mov     x0,x16                      // reload matrix A
        ld1     {v2.4s},[x8],#16            // load ColumnSumBuffer0
        mov     x3...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ColumnSumBuffer1`

```
        mov     x3,x17                      // reload PackedCountK
        ld1     {v3.4s},[x8],#16            // load ColumnSumBuffer1
        uxtl  ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ComputeBlockLoopFinishM1`

```
        sub     x3,x3,#1
        cbz     x3,ComputeBlockLoopFinishM1
        umlal   v8.4s,v0.4h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ComputeBlockLoopFinishM2`

```
        sub     x3,x3,#1
        cbz     x3,ComputeBlockLoopFinishM2
        umlal   v8.4s,v0.4h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ComputeBlockLoopFinishM4`

```
        sub     x3,x3,#1
        cbz     x3,ComputeBlockLoopFinishM4
        umlal   v8.4s,v0.4h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ComputeBlockLoopM1`

```
        add     v9.4s,v9.4s,v3.4s
        b       ComputeBlockLoopM1

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ComputeBlockLoopM2`

```
        add     v11.4s,v11.4s,v3.4s
        b       ComputeBlockLoopM2

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ComputeBlockLoopM4`

```
        add     v15.4s,v15.4s,v3.4s
        b       ComputeBlockLoopM4

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `cbnz`

```
        blo     StoreOutputPartialM4
        cbnz    x15,SkipAccumulateOutputM4
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `cbz`

```
        dup     v15.4s,v7.s[3]
        cbz     x9,SkipScaleByZeroPointBM4
        ld1     {v6.4s},[x9],#16            // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `cmp`

```
        mov     x17,x3
        cmp     x4,#1                       // CountM == 1?
        beq     ProcessNextColumnLoopM1
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `column`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `computing`

```
ComputeBlockLoopFinishM4
        umlal   v8.4s,v0.4h,v2.h[2]         // finish computing tail vectors
        umlal2  v9.4s,v0.8h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `contents`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## D

### `Define`

```
//
// Define instruction aliases not implemented by ARMASM64.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `DestReg`

```
        MACRO
        uxtl $DestReg, $SrcReg

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `d10`

```
        PROLOG_SAVE_REG_PAIR d8,d9,#-64!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `d11`

```
        PROLOG_SAVE_REG_PAIR d8,d9,#-64!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `d12`

```
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `d13`

```
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `d14`

```
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
        ldr     x8,[sp,#GemmU8X8KernelFrame_ColumnSumBuffer]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `d15`

```
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
        ldr     x8,[sp,#GemmU8X8KernelFrame_ColumnSumBuffer]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `data`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `define`

```

#define GemmU8X8KernelFrame_SavedNeonRegisters       (8 * 8)
#define GemmU8X8KernelFrame_SavedRegisters           GemmU8X8KernelFrame_SavedNeonRegist...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `down`

```
        st1     {v8.4s},[x2],#16
        mov     v8.16b,v9.16b               // shift remaining elements down
        st1     {v10.4s},[x10],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `dup`

```
        uxtl    v0.8h,v0.8b
        dup     v9.4s,v7.s[0]
        dup     v11.4s,v7.s[1]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## E

### `END`

```

        MEND

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
        mov     x0,#4                       // return number of rows handled
        EPILOG_RESTORE_REG_PAIR d14,d15,#48
        EPILOG_RESTORE_REG_PA...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR d8,d9,#64!
        EPILOG_RETURN

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ExitKernelM1`

```

ExitKernelM1
        mov     x0,#1                       // return number of rows handled
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ExitKernelM2`

```

ExitKernelM2
        mov     x0,#2                       // return number of rows handled
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ExitKernelM4`

```

ExitKernelM4
        mov     x0,#4                       // return number of rows handled
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `each`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumula...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `either`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `elements`

```
        st1     {v8.4s},[x2],#16
        mov     v8.16b,v9.16b               // shift remaining elements down
        st1     {v10.4s},[x10],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `else`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `every`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `existing`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## F

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `finish`

```
ComputeBlockLoopFinishM4
        umlal   v8.4s,v0.4h,v2.h[2]         // finish computing tail vectors
        umlal2  v9.4s,v0.8h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `from`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## G

### `GemmU8X8KernelFrame_ColumnSumBuffer`

```
#define GemmU8X8KernelFrame_SavedRegisters           GemmU8X8KernelFrame_SavedNeonRegisters
#define GemmU8X8KernelFrame_ColumnSumBuffer          (0 + ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `GemmU8X8KernelFrame_SavedNeonRegisters`

```

#define GemmU8X8KernelFrame_SavedNeonRegisters       (8 * 8)
#define GemmU8X8KernelFrame_SavedRegisters           GemmU8X8KernelFrame_SavedNeonRegist...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `GemmU8X8KernelFrame_SavedRegisters`

```
#define GemmU8X8KernelFrame_SavedNeonRegisters       (8 * 8)
#define GemmU8X8KernelFrame_SavedRegisters           GemmU8X8KernelFrame_SavedNeonRegiste...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `GemmU8X8KernelFrame_ZeroMode`

```
#define GemmU8X8KernelFrame_ZeroPointB               (8 + GemmU8X8KernelFrame_SavedRegisters)
#define GemmU8X8KernelFrame_ZeroMode                 (16...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `GemmU8X8KernelFrame_ZeroPointB`

```
#define GemmU8X8KernelFrame_ColumnSumBuffer          (0 + GemmU8X8KernelFrame_SavedRegisters)
#define GemmU8X8KernelFrame_ZeroPointB               (8 ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## H

### `handled`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `has`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `implemented`

```
//
// Define instruction aliases not implemented by ARMASM64.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `instruction`

```
//
// Define instruction aliases not implemented by ARMASM64.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `into`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ld1`

```
        mov     x16,x0
        ld1     {v7.4s},[x7]                // load RowSumBuffer
        mov     x17,x3
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ldp`

```
        cbnz    x15,SkipAccumulateOutputM4
        ldp     q0,q1,[x2]
        ldp     q2,q3,[x10]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG_PAIR d14,d15,#48
        ldr     x8,[sp,#GemmU8X8KernelFrame_ColumnSumBuffer]
        ldr     x9,[sp,#GemmU8X8KernelFrame_Zero...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ldrb`

```
        ldr     x9,[sp,#GemmU8X8KernelFrame_ZeroPointB]
        ldrb    w15,[sp,#GemmU8X8KernelFrame_ZeroMode]
        mov     x16,x0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `load`

```
        mov     x16,x0
        ld1     {v7.4s},[x7]                // load RowSumBuffer
        mov     x17,x3
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `lsl`

```
        umlal2  v9.4s,v0.8h,v2.h[2]
        add     x10,x2,x6,lsl #2            // compute output row 2
        umlal   v10.4s,v0.4h,v2.h[6]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## M

### `MACRO`

```

        MACRO
        uxtl $DestReg, $SrcReg
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `MEND`

```

        MEND

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `MlasGemmU8X8CopyPackANeon`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `MlasGemmU8X8CopyPackBNeon`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmU8X8CopyPackBNeon.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `MlasGemmU8X8KernelNeon`

```

        NESTED_ENTRY_COMDAT A64NAME(MlasGemmU8X8KernelNeon)

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `mov`

```
        ldrb    w15,[sp,#GemmU8X8KernelFrame_ZeroMode]
        mov     x16,x0
        ld1     {v7.4s},[x7]                // load RowSumBuffer
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `mul`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `multiplied`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumula...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemmU8X8KernelNeon

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `NESTED_ENTRY_COMDAT`

```

        NESTED_ENTRY_COMDAT A64NAME(MlasGemmU8X8KernelNeon)

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `next`

```
        uxtl    v1.8h,v1.8b
        ld1     {v4.8b},[x0],#8             // load next packed A0
        umlal   v12.4s,v0.4h,v3.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `not`

```
//
// Define instruction aliases not implemented by ARMASM64.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `number`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## O

### `offset`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `output`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `over`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `overwriting`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## P

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR d8,d9,#-64!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `PackedCountK`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Process`

```
        cmp     x4,#1                       // CountM == 1?
        beq     ProcessNextColumnLoopM1
        cmp     x4,#4                       // Cou...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ProcessNextColumnLoopM1`

```
        cmp     x4,#1                       // CountM == 1?
        beq     ProcessNextColumnLoopM1
        cmp     x4,#4                       // Cou...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ProcessNextColumnLoopM2`

```
        cmp     x4,#4                       // CountM < 4?
        blo     ProcessNextColumnLoopM2

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ProcessNextColumnLoopM4`

```

ProcessNextColumnLoopM4
        ld1     {v0.8b},[x1],#8             // load packed B0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `packed`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `partial`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `point`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `QgemmU8X8KernelNeon`

```

    QgemmU8X8KernelNeon.asm

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `q10`

```
        stp     q8,q9,[x2],#32
        stp     q10,q11,[x10]
        stp     q12,q13,[x11]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `q11`

```
        stp     q8,q9,[x2],#32
        stp     q10,q11,[x10]
        stp     q12,q13,[x11]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `q12`

```
        stp     q10,q11,[x10]
        stp     q12,q13,[x11]
        stp     q14,q15,[x12]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `q13`

```
        stp     q10,q11,[x10]
        stp     q12,q13,[x11]
        stp     q14,q15,[x12]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `q14`

```
        stp     q12,q13,[x11]
        stp     q14,q15,[x12]
        cbnz    x5,ProcessNextColumnLoopM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `q15`

```
        stp     q12,q13,[x11]
        stp     q14,q15,[x12]
        cbnz    x5,ProcessNextColumnLoopM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `RowSumBuffer`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumula...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `reload`

```
        ld1     {v0.8b},[x1],#8             // load packed B0
        mov     x0,x16                      // reload matrix A
        ld1     {v2.4s},[...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `remaining`

```
        umlal2  v15.4s,v1.8h,v3.h[7]
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `return`

```
ExitKernelM4
        mov     x0,#4                       // return number of rows handled
        EPILOG_RESTORE_REG_PAIR d14,d15,#48
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## S

### `SkipAccumulateOutputM1`

```
        blo     StoreOutputPartialM1
        cbnz    x15,SkipAccumulateOutputM1
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `SkipAccumulateOutputM2`

```
        blo     StoreOutputPartialM2
        cbnz    x15,SkipAccumulateOutputM2
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `SkipAccumulateOutputM4`

```
        blo     StoreOutputPartialM4
        cbnz    x15,SkipAccumulateOutputM4
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `SkipScaleByZeroPointBM1`

```
        dup     v9.4s,v7.s[0]
        cbz     x9,SkipScaleByZeroPointBM1
        ld1     {v14.4s},[x9],#16           // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `SkipScaleByZeroPointBM2`

```
        dup     v11.4s,v7.s[1]
        cbz     x9,SkipScaleByZeroPointBM2
        ld1     {v14.4s},[x9],#16           // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `SkipScaleByZeroPointBM4`

```
        dup     v15.4s,v7.s[3]
        cbz     x9,SkipScaleByZeroPointBM4
        ld1     {v6.4s},[x9],#16            // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `SrcReg`

```
        MACRO
        uxtl $DestReg, $SrcReg

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Stack`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Store`

```
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM4
        cbnz    x15,SkipAccumulateOutputM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial1AddModeM1`

```
StoreOutputPartial2AddModeM1
        tbz     x5,#1,StoreOutputPartial1AddModeM1
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial1AddModeM2`

```
StoreOutputPartial2AddModeM2
        tbz     x5,#1,StoreOutputPartial1AddModeM2
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial1AddModeM4`

```
StoreOutputPartial2AddModeM4
        tbz     x5,#1,StoreOutputPartial1AddModeM4
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial1ZeroModeM1`

```
StoreOutputPartial2ZeroModeM1
        tbz     x5,#1,StoreOutputPartial1ZeroModeM1
        st1     {v8.2s},[x2],#8
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial1ZeroModeM2`

```
StoreOutputPartial2ZeroModeM2
        tbz     x5,#1,StoreOutputPartial1ZeroModeM2
        st1     {v8.2s},[x2],#8
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial1ZeroModeM4`

```
StoreOutputPartial2ZeroModeM4
        tbz     x5,#1,StoreOutputPartial1ZeroModeM4
        st1     {v8.2s},[x2],#8
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial2AddModeM1`

```
StoreOutputPartialAddModeM1
        tbz     x5,#2,StoreOutputPartial2AddModeM1
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial2AddModeM2`

```
StoreOutputPartialAddModeM2
        tbz     x5,#2,StoreOutputPartial2AddModeM2
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial2AddModeM4`

```
StoreOutputPartialAddModeM4
        tbz     x5,#2,StoreOutputPartial2AddModeM4
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial2ZeroModeM1`

```
StoreOutputPartialZeroModeM1
        tbz     x5,#2,StoreOutputPartial2ZeroModeM1
        st1     {v8.4s},[x2],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial2ZeroModeM2`

```
StoreOutputPartialZeroModeM2
        tbz     x5,#2,StoreOutputPartial2ZeroModeM2
        st1     {v8.4s},[x2],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartial2ZeroModeM4`

```
StoreOutputPartialZeroModeM4
        tbz     x5,#2,StoreOutputPartial2ZeroModeM4
        st1     {v8.4s},[x2],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialAddModeM1`

```
StoreOutputPartialM1
        cbz     x15,StoreOutputPartialAddModeM1

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialAddModeM2`

```
StoreOutputPartialM2
        cbz     x15,StoreOutputPartialAddModeM2

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialAddModeM4`

```
StoreOutputPartialM4
        cbz     x15,StoreOutputPartialAddModeM4

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialM1`

```
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM1
        cbnz    x15,SkipAccumulateOutputM1
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialM2`

```
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM2
        cbnz    x15,SkipAccumulateOutputM2
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialM4`

```
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM4
        cbnz    x15,SkipAccumulateOutputM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialZeroModeM1`

```

StoreOutputPartialZeroModeM1
        tbz     x5,#2,StoreOutputPartial2ZeroModeM1
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialZeroModeM2`

```

StoreOutputPartialZeroModeM2
        tbz     x5,#2,StoreOutputPartial2ZeroModeM2
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `StoreOutputPartialZeroModeM4`

```

StoreOutputPartialZeroModeM4
        tbz     x5,#2,StoreOutputPartial2ZeroModeM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `shift`

```
        st1     {v8.4s},[x2],#16
        mov     v8.16b,v9.16b               // shift remaining elements down
        st1     {v10.4s},[x10],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `st1`

```
        tbz     x5,#2,StoreOutputPartial2ZeroModeM4
        st1     {v8.4s},[x2],#16
        mov     v8.16b,v9.16b               // shift remaining el...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `stp`

```
SkipAccumulateOutputM4
        stp     q8,q9,[x2],#32
        stp     q10,q11,[x10]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `sub`

```
        ld1     {v1.8b},[x1],#8             // load packed B3
        sub     x3,x3,#1
        cbz     x3,ComputeBlockLoopFinishM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `subs`

```
        umlal2  v15.4s,v1.8h,v3.h[7]
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     StoreOutputPartialM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `sum`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumula...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `The`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `These`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `tail`

```
ComputeBlockLoopFinishM4
        umlal   v8.4s,v0.4h,v2.h[2]         // finish computing tail vectors
        umlal2  v9.4s,v0.8h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `tbz`

```
StoreOutputPartialZeroModeM4
        tbz     x5,#2,StoreOutputPartial2ZeroModeM4
        st1     {v8.4s},[x2],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## U

### `U8X8`

```

    QgemmU8X8KernelNeon.asm

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `umlal`

```
        ld1     {v1.8b},[x1],#8             // load packed B1
        umlal   v8.4s,v0.4h,v2.h[0]
        umlal2  v9.4s,v0.8h,v2.h[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `umlal2`

```
        umlal   v8.4s,v0.4h,v2.h[0]
        umlal2  v9.4s,v0.8h,v2.h[0]
        umlal   v10.4s,v0.4h,v2.h[4]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ushll`

```

        ushll   $DestReg.,$SrcReg.,#0

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `using`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackANeon.

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `uxtl`

```
        MACRO
        uxtl $DestReg, $SrcReg

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `v10`

```
        mul     v8.4s,v9.4s,v6.4s
        mul     v10.4s,v11.4s,v6.4s
        mul     v12.4s,v13.4s,v6.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `v11`

```
        dup     v9.4s,v7.s[0]
        dup     v11.4s,v7.s[1]
        dup     v13.4s,v7.s[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `v12`

```
        mul     v10.4s,v11.4s,v6.4s
        mul     v12.4s,v13.4s,v6.4s
        mul     v14.4s,v15.4s,v6.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `v13`

```
        dup     v11.4s,v7.s[1]
        dup     v13.4s,v7.s[2]
        dup     v15.4s,v7.s[3]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `v14`

```
        mul     v12.4s,v13.4s,v6.4s
        mul     v14.4s,v15.4s,v6.4s
        ld1     {v6.4s},[x9],#16            // load ZeroPointB1
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `v15`

```
        dup     v13.4s,v7.s[2]
        dup     v15.4s,v7.s[3]
        cbz     x9,SkipScaleByZeroPointBM4
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `values`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `vectors`

```
ComputeBlockLoopFinishM4
        umlal   v8.4s,v0.4h,v2.h[2]         // finish computing tail vectors
        umlal2  v9.4s,v0.8h,v2.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## W

### `w15`

```
        ldr     x9,[sp,#GemmU8X8KernelFrame_ZeroPointB]
        ldrb    w15,[sp,#GemmU8X8KernelFrame_ZeroMode]
        mov     x16,x0
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## X

### `x10`

```
        umlal2  v9.4s,v0.8h,v2.h[2]
        add     x10,x2,x6,lsl #2            // compute output row 2
        umlal   v10.4s,v0.4h,v2.h[6]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `x11`

```
        umlal2  v15.4s,v0.8h,v3.h[6]
        add     x11,x10,x6,lsl #2           // compute output row 3
        umlal   v8.4s,v1.4h,v2.h[3]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `x12`

```
        umlal2  v13.4s,v1.8h,v3.h[3]
        add     x12,x11,x6,lsl #2           // compute output row 4
        umlal   v14.4s,v1.4h,v3.h[7]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `x15`

```
        blo     StoreOutputPartialM4
        cbnz    x15,SkipAccumulateOutputM4
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `x16`

```
        ldrb    w15,[sp,#GemmU8X8KernelFrame_ZeroMode]
        mov     x16,x0
        ld1     {v7.4s},[x7]                // load RowSumBuffer
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `x17`

```
        ld1     {v7.4s},[x7]                // load RowSumBuffer
        mov     x17,x3
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


## Z

### `ZeroMode`

```
#define GemmU8X8KernelFrame_ZeroPointB               (8 + GemmU8X8KernelFrame_SavedRegisters)
#define GemmU8X8KernelFrame_ZeroMode                 (16...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ZeroPointB0`

```
        cbz     x9,SkipScaleByZeroPointBM4
        ld1     {v6.4s},[x9],#16            // load ZeroPointB0
        mul     v8.4s,v9.4s,v6.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `ZeroPointB1`

```
        mul     v14.4s,v15.4s,v6.4s
        ld1     {v6.4s},[x9],#16            // load ZeroPointB1
        mul     v9.4s,v9.4s,v6.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)

### `zero`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A multiplied by
        the zero point offset of matrix B. These values are accumulat...
```

[↑ Back to docs](QgemmU8X8KernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
