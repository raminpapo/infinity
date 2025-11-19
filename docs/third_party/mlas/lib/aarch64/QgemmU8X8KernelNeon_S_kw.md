# Keywords Index: QgemmU8X8KernelNeon.S

**Source:** `third_party/mlas/lib/aarch64/QgemmU8X8KernelNeon.S`
**Total Keywords:** 213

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
        cbz     x13,.LGemmU8X8.M4.StoreOutputPartial.AddMode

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

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `adjust`

```
        umlal2  v23.4s,v1.8h,v3.h[7]
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputP...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `and`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `are`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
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

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `beq`

```
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        dup     v25.4s,v27.s[1]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `blo`

```
        cmp     x4,#4                       // CountM < 4?
        blo     .LGemmU8X8.M2.ProcessNextColumnLoop
        dup     v26.4s,v27.s[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `broadcast`

```
        mov     x15,x3
        dup     v24.4s,v27.s[0]             // broadcast row fixups
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## C

### `ColumnSumBuffer`

```

        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 0
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ColumnSumBuffer0`

```
        mov     x0,x14                      // reload matrix A
        ld1     {v2.4s},[x8],#16            // load ColumnSumBuffer0
        mov     x3...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ColumnSumBuffer1`

```
        mov     x3,x15                      // reload PackedCountK
        ld1     {v3.4s},[x8],#16            // load ColumnSumBuffer1
        uxtl  ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ComputeBlockLoop`

```
        add     v23.4s,v3.4s,v23.4s
        b       .LGemmU8X8.M4.ComputeBlockLoop

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ComputeBlockLoopFinish`

```
        sub     x3,x3,#1
        cbz     x3,.LGemmU8X8.M4.ComputeBlockLoopFinish
        umlal   v16.4s,v0.4h,v2.h[2]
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

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `cbnz`

```
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    x13,.LGemmU8X8.M4.SkipAccumulateOutput
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `cbz`

```
        uxtl    v0.8h,v0.8b
        cbz     x9,.LGemmU8X8.M4.SkipScaleByZeroPointB
        ld1     {v28.4s},[x9],#16           // load ZeroPointB0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `cmp`

```
        dup     v24.4s,v27.s[0]             // broadcast row fixups
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemm...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `column`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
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
        umlal   v16.4s,v0.4h,v2.h[2]        // finish computing tail vectors
        umlal2  v17.4s,v0.8h,v2.h[2...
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

### `data`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `down`

```
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift remaining elements down
        st1     {v18.4s},[x10],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `dup`

```
        mov     x15,x3
        dup     v24.4s,v27.s[0]             // broadcast row fixups
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## E

### `ExitKernel`

```

.LGemmU8X8.M4.ExitKernel:
        mov     x0,#4                       // return number of rows handled
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `each`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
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
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift remaining elements down
        st1     {v18.4s},[x10],#16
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
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `equ`

```

        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 0
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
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
        umlal   v16.4s,v0.4h,v2.h[2]        // finish computing tail vectors
        umlal2  v17.4s,v0.8h,v2.h[2...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `fixups`

```
        mov     x15,x3
        dup     v24.4s,v27.s[0]             // broadcast row fixups
        cmp     x4,#1                       // CountM == 1?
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

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## H

### `handled`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `has`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `have`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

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
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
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

        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 0
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ColumnSumBuffer`

```

        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 0
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 16

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 0
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
        .equ    .LGemmU8X8KernelFrame_Zer...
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

### `ld1`

```
        mov     x14,x0
        ld1     {v27.4s},[x7]
        mov     x15,x3
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ldp`

```
        cbnz    x13,.LGemmU8X8.M4.SkipAccumulateOutput
        ldp     q0,q1,[x2]
        ldp     q2,q3,[x10]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ldr`

```

        ldr     x8,[sp,#.LGemmU8X8KernelFrame_ColumnSumBuffer]
        ldr     x9,[sp,#.LGemmU8X8KernelFrame_ZeroPointB]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ldrb`

```
        ldr     x9,[sp,#.LGemmU8X8KernelFrame_ZeroPointB]
        ldrb    w13,[sp,#.LGemmU8X8KernelFrame_ZeroMode]
        mov     x14,x0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `load`

```
.LGemmU8X8.M4.ProcessNextColumnLoop:
        ld1     {v0.8b},[x1],#8             // load packed B0
        mov     x0,x14                      // relo...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `lsl`

```
        umlal2  v17.4s,v0.8h,v2.h[2]
        add     x10,x2,x6,lsl #2            // compute output row 2
        umlal   v18.4s,v0.4h,v2.h[6]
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
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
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
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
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

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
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
        ldrb    w13,[sp,#.LGemmU8X8KernelFrame_ZeroMode]
        mov     x14,x0
        ld1     {v27.4s},[x7]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `mul`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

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
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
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
        uxtl    v1.8h,v1.8b
        ld1     {v4.8b},[x0],#8             // load next packed A0
        umlal   v20.4s,v0.4h,v3.h[2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `nullptr`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `number`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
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
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `offset`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `offsets`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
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
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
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

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Process`

```
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        dup     v25.4s,v27.s[1]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ProcessNextColumnLoop`

```
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        dup     v25.4s,v27.s[1]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `packed`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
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
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `pre`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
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

### `q16`

```
.LGemmU8X8.M4.SkipAccumulateOutput:
        stp     q16,q17,[x2],#32
        stp     q18,q19,[x10]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q17`

```
.LGemmU8X8.M4.SkipAccumulateOutput:
        stp     q16,q17,[x2],#32
        stp     q18,q19,[x10]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q18`

```
        stp     q16,q17,[x2],#32
        stp     q18,q19,[x10]
        stp     q20,q21,[x11]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q19`

```
        stp     q16,q17,[x2],#32
        stp     q18,q19,[x10]
        stp     q20,q21,[x11]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q20`

```
        stp     q18,q19,[x10]
        stp     q20,q21,[x11]
        stp     q22,q23,[x12]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q21`

```
        stp     q18,q19,[x10]
        stp     q20,q21,[x11]
        stp     q22,q23,[x12]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q22`

```
        stp     q20,q21,[x11]
        stp     q22,q23,[x12]
        cbnz    x5,.LGemmU8X8.M4.ProcessNextColumnLoop
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `q23`

```
        stp     q20,q21,[x11]
        stp     q22,q23,[x12]
        cbnz    x5,.LGemmU8X8.M4.ProcessNextColumnLoop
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

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `reload`

```
        ld1     {v0.8b},[x1],#8             // load packed B0
        mov     x0,x14                      // reload matrix A
        ld1     {v2.4s},[...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `remaining`

```
        umlal2  v23.4s,v1.8h,v3.h[7]
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputP...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ret`

```
.LGemmU8X8.M4.ExitKernel:
        mov     x0,#4                       // return number of rows handled
        ret
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `return`

```
.LGemmU8X8.M4.ExitKernel:
        mov     x0,#4                       // return number of rows handled
        ret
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
        cbnz    x13,.LGemmU8X8.M4.SkipAccumulateOutput
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `SkipScaleByZeroPointB`

```
        uxtl    v0.8h,v0.8b
        cbz     x9,.LGemmU8X8.M4.SkipScaleByZeroPointB
        ld1     {v28.4s},[x9],#16           // load ZeroPointB0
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
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    x13,.LGemmU8X8...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `StoreOutputPartial`

```
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    x13,.LGemmU8X8...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `StoreOutputPartial1`

```
.LGemmU8X8.M4.StoreOutputPartial2.ZeroMode:
        tbz     x5,#1,.LGemmU8X8.M4.StoreOutputPartial1.ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `StoreOutputPartial2`

```
.LGemmU8X8.M4.StoreOutputPartial.ZeroMode:
        tbz     x5,#2,.LGemmU8X8.M4.StoreOutputPartial2.ZeroMode
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `scaled`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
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
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift remaining elements down
        st1     {v18.4s},[x10],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `st1`

```
        tbz     x5,#2,.LGemmU8X8.M4.StoreOutputPartial2.ZeroMode
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shif...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `stp`

```
.LGemmU8X8.M4.SkipAccumulateOutput:
        stp     q16,q17,[x2],#32
        stp     q18,q19,[x10]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `sub`

```
        ld1     {v1.8b},[x1],#8             // load packed B3
        sub     x3,x3,#1
        cbz     x3,.LGemmU8X8.M4.ComputeBlockLoopFinish
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `subs`

```
        umlal2  v23.4s,v1.8h,v3.h[7]
        subs    x5,x5,#8                    // adjust CountN remaining
        blo     .LGemmU8X8.M4.StoreOutputP...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `sum`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## T

### `The`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `These`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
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
        umlal   v16.4s,v0.4h,v2.h[2]        // finish computing tail vectors
        umlal2  v17.4s,v0.8h,v2.h[2...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `tbz`

```
.LGemmU8X8.M4.StoreOutputPartial.ZeroMode:
        tbz     x5,#2,.LGemmU8X8.M4.StoreOutputPartial2.ZeroMode
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `tensor`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `these`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## U

### `U8X8`

```

    QgemmU8X8KernelNeon.s

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `umlal`

```
        ld1     {v1.8b},[x1],#8             // load packed B1
        umlal   v16.4s,v0.4h,v2.h[0]
        umlal2  v17.4s,v0.8h,v2.h[0]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `umlal2`

```
        umlal   v16.4s,v0.4h,v2.h[0]
        umlal2  v17.4s,v0.8h,v2.h[0]
        umlal   v18.4s,v0.4h,v2.h[4]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `using`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_U8X8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `uxtl`

```
        ld1     {v3.4s},[x8],#16            // load ColumnSumBuffer1
        uxtl    v0.8h,v0.8b
        cbz     x9,.LGemmU8X8.M4.SkipScaleByZeroPoint...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v16`

```
        ld1     {v29.4s},[x9],#16           // load ZeroPointB1
        mul     v16.4s,v24.4s,v28.4s
        mul     v17.4s,v24.4s,v29.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v17`

```
        mul     v16.4s,v24.4s,v28.4s
        mul     v17.4s,v24.4s,v29.4s
        mul     v18.4s,v25.4s,v28.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v18`

```
        mul     v17.4s,v24.4s,v29.4s
        mul     v18.4s,v25.4s,v28.4s
        mul     v19.4s,v25.4s,v29.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v19`

```
        mul     v18.4s,v25.4s,v28.4s
        mul     v19.4s,v25.4s,v29.4s
        mul     v20.4s,v26.4s,v28.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v20`

```
        mul     v19.4s,v25.4s,v29.4s
        mul     v20.4s,v26.4s,v28.4s
        mul     v21.4s,v26.4s,v29.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v21`

```
        mul     v20.4s,v26.4s,v28.4s
        mul     v21.4s,v26.4s,v29.4s
        mul     v22.4s,v27.4s,v28.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v22`

```
        mul     v21.4s,v26.4s,v29.4s
        mul     v22.4s,v27.4s,v28.4s
        mul     v23.4s,v27.4s,v29.4s
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v23`

```
        mul     v22.4s,v27.4s,v28.4s
        mul     v23.4s,v27.4s,v29.4s
        ld1     {v4.8b},[x0],#8             // load first packed A0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v24`

```
        mov     x15,x3
        dup     v24.4s,v27.s[0]             // broadcast row fixups
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v25`

```
        beq     .LGemmU8X8.M1.ProcessNextColumnLoop
        dup     v25.4s,v27.s[1]
        cmp     x4,#4                       // CountM < 4?
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v26`

```
        blo     .LGemmU8X8.M2.ProcessNextColumnLoop
        dup     v26.4s,v27.s[2]
        dup     v27.4s,v27.s[3]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v27`

```
        mov     x14,x0
        ld1     {v27.4s},[x7]
        mov     x15,x3
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v28`

```
        cbz     x9,.LGemmU8X8.M4.SkipScaleByZeroPointB
        ld1     {v28.4s},[x9],#16           // load ZeroPointB0
        ld1     {v29.4s},[x9],#...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `v29`

```
        ld1     {v28.4s},[x9],#16           // load ZeroPointB0
        ld1     {v29.4s},[x9],#16           // load ZeroPointB1
        mul     v16.4s...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `values`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `vectors`

```
.LGemmU8X8.M4.ComputeBlockLoopFinish:
        umlal   v16.4s,v0.4h,v2.h[2]        // finish computing tail vectors
        umlal2  v17.4s,v0.8h,v2.h[2...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## W

### `w13`

```
        ldr     x9,[sp,#.LGemmU8X8KernelFrame_ZeroPointB]
        ldrb    w13,[sp,#.LGemmU8X8KernelFrame_ZeroMode]
        mov     x14,x0
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## X

### `x10`

```
        umlal2  v17.4s,v0.8h,v2.h[2]
        add     x10,x2,x6,lsl #2            // compute output row 2
        umlal   v18.4s,v0.4h,v2.h[6]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `x11`

```
        umlal2  v23.4s,v0.8h,v3.h[6]
        add     x11,x10,x6,lsl #2           // compute output row 3
        umlal   v16.4s,v1.4h,v2.h[3]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `x12`

```
        umlal2  v21.4s,v1.8h,v3.h[3]
        add     x12,x11,x6,lsl #2           // compute output row 4
        umlal   v22.4s,v1.4h,v3.h[7]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `x13`

```
        blo     .LGemmU8X8.M4.StoreOutputPartial
        cbnz    x13,.LGemmU8X8.M4.SkipAccumulateOutput
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `x14`

```
        ldrb    w13,[sp,#.LGemmU8X8KernelFrame_ZeroMode]
        mov     x14,x0
        ld1     {v27.4s},[x7]
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `x15`

```
        ld1     {v27.4s},[x7]
        mov     x15,x3
        dup     v24.4s,v27.s[0]             // broadcast row fixups
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


## Z

### `ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 16

```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 0
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 8
        .equ    .LGemmU8X8KernelFrame_Zer...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ZeroPointB0`

```
        cbz     x9,.LGemmU8X8.M4.SkipScaleByZeroPointB
        ld1     {v28.4s},[x9],#16           // load ZeroPointB0
        ld1     {v29.4s},[x9],#...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `ZeroPointB1`

```
        ld1     {v28.4s},[x9],#16           // load ZeroPointB0
        ld1     {v29.4s},[x9],#16           // load ZeroPointB1
        mul     v16.4s...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)

### `zero`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmU8X8KernelNeon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
