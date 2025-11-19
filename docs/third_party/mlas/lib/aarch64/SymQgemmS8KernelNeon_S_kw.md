# Keywords Index: SymQgemmS8KernelNeon.S

**Source:** `third_party/mlas/lib/aarch64/SymQgemmS8KernelNeon.S`
**Total Keywords:** 238

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Accumulators`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `accumulated`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `accumulator`

```

        // accumulator += column sum B 
        add     v16.4s,v16.4s,v2.4s
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `achieves`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `addp`

```
        sadalp  v31.4s,v15.8h
        addp    v16.4s,v16.4s,v17.4s
        addp    v18.4s,v18.4s,v19.4s
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `adjust`

```
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     M4_StoreOutputPartial
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `aggregated`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `all`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `and`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `are`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `avoid`

```
    constant. When the packed right hand side is cached, we achieves higher performance
    by avoid packing all together.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## B

### `been`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `being`

```
    multiply operation (QGEMM), where the right hand side is symmetrically quantized,
    i.e. zero point being zero.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `beq`

```
        cmp     x4,#1                       // CountM == 1?
        beq     M1_ProcessLoop
        cmp     x4,#4                       // CountM < 4?
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `blo`

```
        cmp     x4,#4                       // CountM < 4?
        blo     M2_ProcessLoop

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## C

### `Column`

```
        .equ    .LSQGemmS8Frame_SavedRegisters,     (8 * 8)
        .equ    .LSQGemmS8Frame_ColumnSumBuffer,    0 + .LSQGemmS8Frame_SavedRegisters

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `ColumnSumBuffer`

```
        .equ    .LSQGemmS8Frame_SavedRegisters,     (8 * 8)
        .equ    .LSQGemmS8Frame_ColumnSumBuffer,    0 + .LSQGemmS8Frame_SavedRegisters

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `cached`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `cbnz`

```
        st1     {v28.4s},[x12]
        cbnz    x5,M4_ProcessNextColumnLoop

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `cbz`

```
        sadalp  v23.4s,v15.8h
        cbz     x3,M4_ComputeBlockLoopFinish
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `cmp`

```
        mov     x15,x3
        cmp     x4,#1                       // CountM == 1?
        beq     M1_ProcessLoop
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `column`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `constant`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d10`

```
        stp     d8,d9,[sp,#-.LSQGemmS8Frame_SavedRegisters]!
        stp     d10,d11,[sp,#16]
        stp     d12,d13,[sp,#32]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d11`

```
        stp     d8,d9,[sp,#-.LSQGemmS8Frame_SavedRegisters]!
        stp     d10,d11,[sp,#16]
        stp     d12,d13,[sp,#32]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d12`

```
        stp     d10,d11,[sp,#16]
        stp     d12,d13,[sp,#32]
        stp     d14,d15,[sp,#48]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d13`

```
        stp     d10,d11,[sp,#16]
        stp     d12,d13,[sp,#32]
        stp     d14,d15,[sp,#48]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d14`

```
        stp     d12,d13,[sp,#32]
        stp     d14,d15,[sp,#48]
        ldr     x13,[sp,#.LSQGemmS8Frame_ColumnSumBuffer]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d15`

```
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d24`

```
M2_ProcessNextColumnLoop:
        ldp     d4,d24,[x1],#16             // B
        mov     x0,x14                      // reload matrix A
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d25`

```
        movi    v17.4s,#0
        ldp     d5,d25,[x1],#16
        movi    v18.4s,#0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d26`

```
        movi    v19.4s,#0
        ldp     d6,d26,[x1],#16
        movi    v20.4s,#0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `d27`

```
        movi    v21.4s,#0
        ldp     d7,d27,[x1],#16
        movi    v22.4s,#0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `data`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `down`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `dup`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## E

### `Each`

```
// Column Sum v2.s[0] v2.s[4]
// Each row sum replicated to all 4 elements of a vector register 
// v30 v31
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `each`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `elements`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `end`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `equ`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `every`

```
        by the zero point offset of matrix A. These values are accumulated into
        every column of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSymQgemmS8KernelNeon

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `frame`

```
//
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `from`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## H

### `hand`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `handled`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `has`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `higher`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `horizontally`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `into`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `iter`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## L

### `LSQGemmS8Frame_ColumnSumBuffer`

```
        .equ    .LSQGemmS8Frame_SavedRegisters,     (8 * 8)
        .equ    .LSQGemmS8Frame_ColumnSumBuffer,    0 + .LSQGemmS8Frame_SavedRegisters

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `LSQGemmS8Frame_SavedRegisters`

```

        .equ    .LSQGemmS8Frame_SavedRegisters,     (8 * 8)
        .equ    .LSQGemmS8Frame_ColumnSumBuffer,    0 + .LSQGemmS8Frame_SavedRegisters
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Load`

```
        mov     x3,x15                      // reload PackedCountK
        ldr     d0,[x0],#8                  // Load A0
        add     x9,x14,x7   ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `layout`

```
//
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `ld1`

```
        smlal   v15.8h,v2.8b,v11.8b
        ld1     {v2.4s},[x13],#16           // load ColumnSumBuffer[0]
        sadalp  v24.4s,v12.8h
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `lda`

```

    lda (x7) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `ldp`

```
        movi    v17.4s,#0
        ldp     d4,d8,[x1],#64              // B
        movi    v18.4s,#0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `ldr`

```
        stp     d14,d15,[sp,#48]
        ldr     x13,[sp,#.LSQGemmS8Frame_ColumnSumBuffer]
        mov     x14,x0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `left`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `load`

```
M4_ProcessNextColumnLoop:
        mov     x0,x14                      // reload matrix A0
        mov     x3,x15                      // reload Packed...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `lsl`

```
M4_StoreOutput:
        add     x10,x2,x6,lsl #2
        add     x11,x10,x6,lsl #2
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## M

### `M1_ComputeBlockLoop`

```

M1_ComputeBlockLoop:
        sub     x3,x3,#1
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_ComputeBlockLoopFinish`

```
        smull   v21.8h,v0.8b,v5.8b
        cbz    x3,M1_ComputeBlockLoopFinish
        smull   v22.8h,v0.8b,v6.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_ExitKernel`

```

M1_ExitKernel:
        mov     x0,#1                       // return number of rows handled
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_ProcessLoop`

```
        cmp     x4,#1                       // CountM == 1?
        beq     M1_ProcessLoop
        cmp     x4,#4                       // CountM < 4?
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_ProcessNextColumnLoop`

```

M1_ProcessNextColumnLoop:
        ldp     d4,d24,[x1],#16             // B
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_StoreOutput`

```

M1_StoreOutput:
        subs    x5,x5,#4                    // adjust CountN remaining
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_StoreOutputPartial`

```
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     M1_StoreOutputPartial
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_StoreOutputPartial1_ZeroMode`

```
M1_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M1_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M1_StoreOutputPartial_ZeroMode`

```

M1_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M1_StoreOutputPartial1_ZeroMode
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_ComputeBlockLoop`

```

M2_ComputeBlockLoop:
        sub     x3,x3,#1
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_ComputeBlockLoopFinish`

```
        smull   v31.8h,v0.8b,v7.8b
        cbz     x3,M2_ComputeBlockLoopFinish
        smlal   v28.8h,v2.8b,v24.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_ExitKernel`

```

M2_ExitKernel:
        mov     x0,#2                       // return number of rows handled
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_ProcessLoop`

```
        cmp     x4,#4                       // CountM < 4?
        blo     M2_ProcessLoop

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_ProcessNextColumnLoop`

```

M2_ProcessNextColumnLoop:
        ldp     d4,d24,[x1],#16             // B
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_StoreOutput`

```

M2_StoreOutput:
        add     x10,x2,x6,lsl #2
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_StoreOutputPartial`

```
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     M2_StoreOutputPartial
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_StoreOutputPartial1_ZeroMode`

```
M2_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M2_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M2_StoreOutputPartial_ZeroMode`

```

M2_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M2_StoreOutputPartial1_ZeroMode
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_ComputeBlockLoop`

```

M4_ComputeBlockLoop:
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_ComputeBlockLoopFinish`

```
        sadalp  v23.4s,v15.8h
        cbz     x3,M4_ComputeBlockLoopFinish
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_ExitKernel`

```

M4_ExitKernel:
        mov     x0,#4                       // return number of rows handled
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_ProcessNextColumnLoop`

```

M4_ProcessNextColumnLoop:
        mov     x0,x14                      // reload matrix A0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_StoreOutput`

```

M4_StoreOutput:
        add     x10,x2,x6,lsl #2
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_StoreOutputPartial`

```
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     M4_StoreOutputPartial
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_StoreOutputPartial1_ZeroMode`

```
M4_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M4_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `M4_StoreOutputPartial_ZeroMode`

```

M4_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M4_StoreOutputPartial1_ZeroMode
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `MLAS_GEMM_X8S8_KERNEL_NEON`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `MlasSymQgemmS8KernelNeon`

```

        FUNCTION_ENTRY MlasSymQgemmS8KernelNeon

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices.
//                                            B 16x4
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `most`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `mov`

```
        ldr     x13,[sp,#.LSQGemmS8Frame_ColumnSumBuffer]
        mov     x14,x0
        mov     x15,x3
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `movi`

```
        ldr     d2,[x0],#8                  // Load A0
        movi    v16.4s,#0
        movi    v17.4s,#0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `need`

```
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `next`

```
        smlal   v15.8h,v2.8b,v11.8b
        ldp     d0,d2,[x0],#16              // Load A0 next iter
        sadalp  v24.4s,v12.8h
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `number`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## O

### `offset`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `only`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `over`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## P

### `PackedCountK`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Process`

```
        cmp     x4,#1                       // CountM == 1?
        beq     M1_ProcessLoop
        cmp     x4,#4                       // CountM < 4?
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `packed`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `packing`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `performance`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `point`

```
    multiply operation (QGEMM), where the right hand side is symmetrically quantized,
    i.e. zero point being zero.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `prepacking`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `preserved`

```
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `register`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `reload`

```
M4_ProcessNextColumnLoop:
        mov     x0,x14                      // reload matrix A0
        mov     x3,x15                      // reload Packed...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `remaining`

```
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     M4_StoreOutputPartial
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `replicated`

```
// Column Sum v2.s[0] v2.s[4]
// Each row sum replicated to all 4 elements of a vector register 
// v30 v31
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `requires`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `ret`

```
M4_ExitKernel:
        mov     x0,#4                       // return number of rows handled
        ldp     d14,d15,[sp,#48]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `return`

```
M4_ExitKernel:
        mov     x0,#4                       // return number of rows handled
        ldp     d14,d15,[sp,#48]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## S

### `S8S8`

```
//
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Sum`

```
        .equ    .LSQGemmS8Frame_SavedRegisters,     (8 * 8)
        .equ    .LSQGemmS8Frame_ColumnSumBuffer,    0 + .LSQGemmS8Frame_SavedRegisters

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `SymQgemmS8KernelNeon`

```

    SymQgemmS8KernelNeon.S

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `sadalp`

```
        ldp     d0,d2,[x10],#16             // Load A2
        sadalp  v16.4s,v12.8h
        sadalp  v17.4s,v13.8h
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `shift`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `side`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `smlal`

```
        smull   v15.8h,v0.8b,v7.8b
        smlal   v12.8h,v2.8b,v8.8b
        smlal   v13.8h,v2.8b,v9.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `smull`

```
M4_ComputeBlockLoop:
        smull   v12.8h,v0.8b,v4.8b
        smull   v13.8h,v0.8b,v5.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `st1`

```
        blo     M4_StoreOutputPartial
        st1     {v16.4s},[x2],#16
        st1     {v20.4s},[x10]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `stp`

```

        stp     d8,d9,[sp,#-.LSQGemmS8Frame_SavedRegisters]!
        stp     d10,d11,[sp,#16]
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `sub`

```
        sadalp  v19.4s,v15.8h
        sub     x3,x3,#1
        smull   v12.8h,v1.8b,v4.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `subs`

```
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     M4_StoreOutputPartial
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `sum`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `symmetrically`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## T

### `The`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `These`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `tbz`

```
M4_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,M4_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `together`

```
    constant. When the packed right hand side is cached, we achieves higher performance
    by avoid packing all together.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `used`

```
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `using`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `usually`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v10`

```
//                                      |v4.b[7]   v5.b[7]   v6.b[7]   v7.b[7] |
//                                      |v8.b[0]   v9.b[0]   v10.b[0]...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v11`

```
//                                      |v4.b[7]   v5.b[7]   v6.b[7]   v7.b[7] |
//                                      |v8.b[0]   v9.b[0]   v10.b[0]...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v12`

```
M4_ComputeBlockLoop:
        smull   v12.8h,v0.8b,v4.8b
        smull   v13.8h,v0.8b,v5.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v13`

```
        smull   v12.8h,v0.8b,v4.8b
        smull   v13.8h,v0.8b,v5.8b
        smull   v14.8h,v0.8b,v6.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v14`

```
        smull   v13.8h,v0.8b,v5.8b
        smull   v14.8h,v0.8b,v6.8b
        smull   v15.8h,v0.8b,v7.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v15`

```
        smull   v14.8h,v0.8b,v6.8b
        smull   v15.8h,v0.8b,v7.8b
        smlal   v12.8h,v2.8b,v8.8b
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v16`

```
// -----------------------------------  ----------------------------------------
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v17`

```
// -----------------------------------  ----------------------------------------
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v18`

```
// -----------------------------------  ----------------------------------------
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v19`

```
// -----------------------------------  ----------------------------------------
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v20`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v21`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v22`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v23`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v24`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v25`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v26`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v27`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v28`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v29`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v30`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `v31`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `values`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `vector`

```
// Column Sum v2.s[0] v2.s[4]
// Each row sum replicated to all 4 elements of a vector register 
// v30 v31
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## W

### `When`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `where`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `which`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## X

### `x10`

```
        movi    v25.4s,#0
        add     x10,x9,x7                   // A2
        ldp     d1,d3,[x9],#16              // Load A1
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x11`

```
        movi    v31.4s,#0
        add     x11,x10,x7                  // A3

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x12`

```
        add     x11,x10,x6,lsl #2
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x13`

```
        stp     d14,d15,[sp,#48]
        ldr     x13,[sp,#.LSQGemmS8Frame_ColumnSumBuffer]
        mov     x14,x0
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x14`

```
        ldr     x13,[sp,#.LSQGemmS8Frame_ColumnSumBuffer]
        mov     x14,x0
        mov     x15,x3
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x15`

```
        mov     x14,x0
        mov     x15,x3
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x19`

```
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)

### `x30`

```
// Stack frame layout for the S8S8 kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


## Z

### `zero`

```
    multiply operation (QGEMM), where the right hand side is symmetrically quantized,
    i.e. zero point being zero.

```

[↑ Back to docs](SymQgemmS8KernelNeon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
