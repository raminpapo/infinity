# Keywords Index: QgemmS8S8KernelNeon.asm

**Source:** `third_party/mlas/lib/arm64/QgemmS8S8KernelNeon.asm`
**Total Keywords:** 256

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Accumulators`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `accumulated`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `accumulator`

```

        // accumulator = zero point B * row sum A + column sum B
        ld1     {v30.4s},[x9],#16           // load ZeroPointB
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `addp`

```
        sadalp  v31.4s,v15.8h
        addp    v16.4s,v16.4s,v17.4s
        addp    v18.4s,v18.4s,v19.4s
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `adjust`

```
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     GemmS8S8_M4_StoreOutputPartia...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `aggregated`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `all`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `and`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `are`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `asm`

```

    QgemmS8S8KernelNeon.asm

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## B

### `been`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `beq`

```
        cmp     x4,#1                       // CountM == 1?
        beq     GemmS8S8_M1_ProcessLoop
        cmp     x4,#4                       // Cou...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `blo`

```
        cmp     x4,#4                       // CountM < 4?
        blo     GemmS8S8_M2_ProcessLoop

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `broadcast`

```
        addp    v28.4s,v28.4s,v30.4s
        dup     v8.4s,v0.s[0]              // broadcast row fixups
        dup     v9.4s,v0.s[1]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## C

### `Column`

```
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegisters
#define  GemmS8S8KernelFrame_ColumnSumBuffer       0 + G...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ColumnSumBuffer`

```
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegisters
#define  GemmS8S8KernelFrame_ColumnSumBuffer       0 + G...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `cbnz`

```
        blo     GemmS8S8_M4_StoreOutputPartial
        cbnz    x13,GemmS8S8_M4_SkipAccumulateOutput
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `cbz`

```
        sadalp  v23.4s,v15.8h
        cbz     x3,GemmS8S8_M4_ComputeBlockLoopFinish
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `cmp`

```
        mov     x15,x3
        cmp     x4,#1                       // CountM == 1?
        beq     GemmS8S8_M1_ProcessLoop
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `column`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d10`

```
        PROLOG_SAVE_REG_PAIR d8,d9,#-64!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d11`

```
        PROLOG_SAVE_REG_PAIR d8,d9,#-64!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d12`

```
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d13`

```
        PROLOG_SAVE_REG_PAIR d10,d11,#16
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d14`

```
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
        ldr     x8,[sp,#GemmS8S8KernelFrame_ColumnSumBuffer]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d15`

```
        PROLOG_SAVE_REG_PAIR d12,d13,#32
        PROLOG_SAVE_REG_PAIR d14,d15,#48
        ldr     x8,[sp,#GemmS8S8KernelFrame_ColumnSumBuffer]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d24`

```
GemmS8S8_M2_ProcessNextColumnLoop
        ldp     d4,d24,[x1],#16             // B
        mov     x0,x14                      // reload matrix A
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d25`

```
        movi    v17.4s,#0
        ldp     d5,d25,[x1],#16
        movi    v18.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d26`

```
        movi    v19.4s,#0
        ldp     d6,d26,[x1],#16
        movi    v20.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d27`

```
        movi    v21.4s,#0
        ldp     d7,d27,[x1],#16
        movi    v22.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `d31`

```
GemmS8S8_M1_ProcessLoop
        ldr     d31,[x7]
        dup     v31.4s,v31.s[0]              // broadcast row fixups
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `data`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `define`

```

#define  GemmS8S8KernelFrame_SavedNeonRegisters    (8 * 8)
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegist...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `down`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `dup`

```
        addp    v28.4s,v28.4s,v30.4s
        dup     v8.4s,v0.s[0]              // broadcast row fixups
        dup     v9.4s,v0.s[1]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## E

### `END`

```

        NESTED_END MlasGemmS8S8KernelNeon

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
        mov     x0,#4                       // return number of rows handled
        EPILOG_RESTORE_REG_PAIR d14,d15,#48
        EPILOG_RESTORE_REG_PA...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR d8,d9,#64!
        EPILOG_RETURN

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Each`

```
// Column Sum v2.s[0] v2.s[4]
// Each row sum replicated to all 4 elements of a vector register 
// v30 v31
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `each`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `elements`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `else`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `every`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## F

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `fixups`

```
        addp    v28.4s,v28.4s,v30.4s
        dup     v8.4s,v0.s[0]              // broadcast row fixups
        dup     v9.4s,v0.s[1]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the S8S8 kernel.
//
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `from`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## G

### `GemmS8S8KernelFrame_ColumnSumBuffer`

```
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegisters
#define  GemmS8S8KernelFrame_ColumnSumBuffer       0 + G...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8KernelFrame_SavedNeonRegisters`

```

#define  GemmS8S8KernelFrame_SavedNeonRegisters    (8 * 8)
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegist...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8KernelFrame_SavedRegisters`

```
#define  GemmS8S8KernelFrame_SavedNeonRegisters    (8 * 8)
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegiste...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8KernelFrame_ZeroMode`

```
#define  GemmS8S8KernelFrame_ZeroPointB            8 + GemmS8S8KernelFrame_SavedRegisters
#define  GemmS8S8KernelFrame_ZeroMode             16 + GemmS...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8KernelFrame_ZeroPointB`

```
#define  GemmS8S8KernelFrame_ColumnSumBuffer       0 + GemmS8S8KernelFrame_SavedRegisters
#define  GemmS8S8KernelFrame_ZeroPointB            8 + GemmS...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_ComputeBlockLoop`

```

GemmS8S8_M1_ComputeBlockLoop
        sub     x3,x3,#1
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_ComputeBlockLoopFinish`

```
        smull   v21.8h,v0.8b,v5.8b
        cbz     x3,GemmS8S8_M1_ComputeBlockLoopFinish
        smull   v22.8h,v0.8b,v6.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_ExitKernel`

```

GemmS8S8_M1_ExitKernel
        mov     x0,#1                       // return number of rows handled
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_ProcessLoop`

```
        cmp     x4,#1                       // CountM == 1?
        beq     GemmS8S8_M1_ProcessLoop
        cmp     x4,#4                       // Cou...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_ProcessNextColumnLoop`

```

GemmS8S8_M1_ProcessNextColumnLoop
        ldp     d4,d24,[x1],#16             // B
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_SkipAccumulateOutput`

```
        blo     GemmS8S8_M1_StoreOutputPartial
        cbnz    x13,GemmS8S8_M1_SkipAccumulateOutput
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_SkipScaleByZeroPointB`

```
        addp    v16.4s,v16.4s,v18.4s
        cbz     x9,GemmS8S8_M1_SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_StoreOutput`

```
        add     v16.4s,v16.4s,v4.4s
        b       GemmS8S8_M1_StoreOutput
GemmS8S8_M1_SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_StoreOutputPartial`

```
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     GemmS8S8_M1_StoreOutputPartial
        cbnz    x13,GemmS8S8_M1_...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_StoreOutputPartial1_AddMode`

```
GemmS8S8_M1_StoreOutputPartial_AddMode
        tbz     x5,#1,GemmS8S8_M1_StoreOutputPartial1_AddMode
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_StoreOutputPartial1_ZeroMode`

```
GemmS8S8_M1_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,GemmS8S8_M1_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_StoreOutputPartial_AddMode`

```
GemmS8S8_M1_StoreOutputPartial
        cbz     x13,GemmS8S8_M1_StoreOutputPartial_AddMode

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M1_StoreOutputPartial_ZeroMode`

```

GemmS8S8_M1_StoreOutputPartial_ZeroMode:
        tbz     x5,#1,GemmS8S8_M1_StoreOutputPartial1_ZeroMode
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_ComputeBlockLoop`

```

GemmS8S8_M2_ComputeBlockLoop

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_ComputeBlockLoopFinish`

```
        smull   v31.8h,v0.8b,v7.8b
        cbz     x3,GemmS8S8_M2_ComputeBlockLoopFinish
        smlal   v28.8h,v2.8b,v24.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_ExitKernel`

```

GemmS8S8_M2_ExitKernel
        mov     x0,#2                       // return number of rows handled
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_ProcessLoop`

```
        cmp     x4,#4                       // CountM < 4?
        blo     GemmS8S8_M2_ProcessLoop

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_ProcessNextColumnLoop`

```

GemmS8S8_M2_ProcessNextColumnLoop
        ldp     d4,d24,[x1],#16             // B
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_SkipAccumulateOutput`

```
        blo     GemmS8S8_M2_StoreOutputPartial
        cbnz    x13,GemmS8S8_M2_SkipAccumulateOutput
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_SkipScaleByZeroPointB`

```
        addp    v20.4s,v20.4s,v22.4s
        cbz     x9,GemmS8S8_M2_SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_StoreOutput`

```
        add     v20.4s,v20.4s,v21.4s
        b       GemmS8S8_M2_StoreOutput

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_StoreOutputPartial`

```
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     GemmS8S8_M2_StoreOutputPartial
        cbnz    x13,GemmS8S8_M2_...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_StoreOutputPartial1_AddMode`

```
GemmS8S8_M2_StoreOutputPartial_AddMode
        tbz     x5,#1,GemmS8S8_M2_StoreOutputPartial1_AddMode
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_StoreOutputPartial1_ZeroMode`

```
GemmS8S8_M2_StoreOutputPartial_ZeroMode
        tbz     x5,#1,GemmS8S8_M2_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_StoreOutputPartial_AddMode`

```
GemmS8S8_M2_StoreOutputPartial
        cbz     x13,GemmS8S8_M2_StoreOutputPartial_AddMode

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M2_StoreOutputPartial_ZeroMode`

```

GemmS8S8_M2_StoreOutputPartial_ZeroMode
        tbz     x5,#1,GemmS8S8_M2_StoreOutputPartial1_ZeroMode
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_ComputeBlockLoop`

```

GemmS8S8_M4_ComputeBlockLoop
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_ComputeBlockLoopFinish`

```
        sadalp  v23.4s,v15.8h
        cbz     x3,GemmS8S8_M4_ComputeBlockLoopFinish
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_ExitKernel`

```

GemmS8S8_M4_ExitKernel
        mov     x0,#4                       // return number of rows handled
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_ProcessNextColumnLoop`

```

GemmS8S8_M4_ProcessNextColumnLoop
        mov     x0,x14                      // reload matrix A
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_SkipAccumulateOutput`

```
        blo     GemmS8S8_M4_StoreOutputPartial
        cbnz    x13,GemmS8S8_M4_SkipAccumulateOutput
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_SkipScaleByZeroPointB`

```
        dup     v11.4s,v0.s[3]
        cbz     x9,GemmS8S8_M4_SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_StoreOutput`

```
        add     v28.4s,v28.4s,v2.4s
        b GemmS8S8_M4_StoreOutput

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_StoreOutputPartial`

```
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     GemmS8S8_M4_StoreOutputPartial
        cbnz    x13,GemmS8S8_M4_...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_StoreOutputPartial1_AddMode`

```
GemmS8S8_M4_StoreOutputPartial_AddMode
        tbz     x5,#1,GemmS8S8_M4_StoreOutputPartial1_AddMode
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_StoreOutputPartial1_ZeroMode`

```
GemmS8S8_M4_StoreOutputPartial_ZeroMode
        tbz     x5,#1,GemmS8S8_M4_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_StoreOutputPartial_AddMode`

```
GemmS8S8_M4_StoreOutputPartial
        cbz     x13,GemmS8S8_M4_StoreOutputPartial_AddMode

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `GemmS8S8_M4_StoreOutputPartial_ZeroMode`

```

GemmS8S8_M4_StoreOutputPartial_ZeroMode
        tbz     x5,#1,GemmS8S8_M4_StoreOutputPartial1_ZeroMode
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## H

### `handled`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `has`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `have`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `horizontally`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `into`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the S8S8 kernel.
//
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ld1`

```
        smull   v15.8h,v0.8b,v7.8b
        ld1     {v0.4s},[x7]
        smlal   v12.8h,v2.8b,v8.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ldp`

```
        mov     x3,x15                      // reload PackedCountK
        ldp     d0,d2,[x0],#64              // A0
        movi    v16.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG_PAIR d14,d15,#48
        ldr     x8,[sp,#GemmS8S8KernelFrame_ColumnSumBuffer]
        ldr     x9,[sp,#GemmS8S8KernelFrame_Zero...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ldrb`

```
        ldr     x9,[sp,#GemmS8S8KernelFrame_ZeroPointB]
        ldrb    w13,[sp,#GemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `left`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `load`

```
GemmS8S8_M4_ProcessNextColumnLoop
        mov     x0,x14                      // reload matrix A
        mov     x3,x15                      // reload...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `lsl`

```
GemmS8S8_M4_StoreOutput
        add     x10,x2,x6,lsl #2
        add     x11,x10,x6,lsl #2
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `MLAS_GEMM_X8S8_KERNEL_NEON`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `MlasGemmQuantCopyPackA`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `MlasGemmS8S8KernelNeon`

```

        NESTED_ENTRY MlasGemmS8S8KernelNeon

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices.
//
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `most`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `mov`

```
        ldrb    w13,[sp,#GemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
        mov     x15,x3
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `movi`

```
        ldp     d0,d2,[x0],#64              // A0
        movi    v16.4s,#0
        movi    v17.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `mul`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `must`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemmS8S8KernelNeon

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemmS8S8KernelNeon

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `nullptr`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `number`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## O

### `Optionally`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Otherwise`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `offset`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `offsets`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `output`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `over`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## P

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR d8,d9,#-64!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `PackedCountK`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Process`

```
        cmp     x4,#1                       // CountM == 1?
        beq     GemmS8S8_M1_ProcessLoop
        cmp     x4,#4                       // Cou...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `packed`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `per`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `point`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `pre`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `QgemmS8S8KernelNeon`

```

    QgemmS8S8KernelNeon.asm

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `quantization`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `RowSumBuffer`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `register`

```
//
// Accumulators are horizontally aggregated to the left most register
// for each row. e.g. (v16.s[0], v16.s[1], v16.s[2], v16.s[3]) <- (v16, v17, ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `reload`

```
GemmS8S8_M4_ProcessNextColumnLoop
        mov     x0,x14                      // reload matrix A
        mov     x3,x15                      // reload...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `remaining`

```
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     GemmS8S8_M4_StoreOutputPartia...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `replicated`

```
// Column Sum v2.s[0] v2.s[4]
// Each row sum replicated to all 4 elements of a vector register 
// v30 v31
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `return`

```
GemmS8S8_M4_ExitKernel
        mov     x0,#4                       // return number of rows handled
        EPILOG_RESTORE_REG_PAIR d14,d15,#48
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## S

### `S8S8`

```

    QgemmS8S8KernelNeon.asm

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Stack`

```
//
// Stack frame layout for the S8S8 kernel.
//
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Sum`

```
#define  GemmS8S8KernelFrame_SavedRegisters            GemmS8S8KernelFrame_SavedNeonRegisters
#define  GemmS8S8KernelFrame_ColumnSumBuffer       0 + G...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `sadalp`

```
        ldp     d0,d2,[x0,#-32]
        sadalp  v16.4s,v12.8h
        sadalp  v17.4s,v13.8h
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `scaled`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `shift`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v20.2s},[x10],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `smlal`

```
        smull   v15.8h,v0.8b,v7.8b
        smlal   v12.8h,v2.8b,v8.8b
        smlal   v13.8h,v2.8b,v9.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `smull`

```
GemmS8S8_M4_ComputeBlockLoop
        smull   v12.8h,v0.8b,v4.8b
        smull   v13.8h,v0.8b,v5.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `st1`

```
GemmS8S8_M4_SkipAccumulateOutput
        st1     {v16.4s},[x2],#16
        st1     {v20.4s},[x10]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `sub`

```
        sadalp  v19.4s,v15.8h
        sub     x3,x3,#1
        smull   v12.8h,v1.8b,v4.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `subs`

```
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
        blo     GemmS8S8_M4_StoreOutputPartia...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `sum`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `sums`

```
        smlal   v31.8h,v2.8b,v27.8b
        ldr     d2,[x7]                     // load row sums
        sadalp  v16.4s,v28.8h
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `The`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `These`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `tbz`

```
GemmS8S8_M4_StoreOutputPartial_ZeroMode
        tbz     x5,#1,GemmS8S8_M4_StoreOutputPartial1_ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `tensor`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `these`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `using`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_X8S8_KERNEL_NEON>.

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v10`

```
//                                      |v4.b[7]   v5.b[7]   v6.b[7]   v7.b[7] |
//                                      |v8.b[0]   v9.b[0]   v10.b[0]...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v11`

```
//                                      |v4.b[7]   v5.b[7]   v6.b[7]   v7.b[7] |
//                                      |v8.b[0]   v9.b[0]   v10.b[0]...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v12`

```
GemmS8S8_M4_ComputeBlockLoop
        smull   v12.8h,v0.8b,v4.8b
        smull   v13.8h,v0.8b,v5.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v13`

```
        smull   v12.8h,v0.8b,v4.8b
        smull   v13.8h,v0.8b,v5.8b
        smull   v14.8h,v0.8b,v6.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v14`

```
        smull   v13.8h,v0.8b,v5.8b
        smull   v14.8h,v0.8b,v6.8b
        smull   v15.8h,v0.8b,v7.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v15`

```
        smull   v14.8h,v0.8b,v6.8b
        smull   v15.8h,v0.8b,v7.8b
        smlal   v12.8h,v2.8b,v8.8b
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v16`

```
// /---------------------------------\  /--------------------------------------\
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v17`

```
// /---------------------------------\  /--------------------------------------\
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v18`

```
// /---------------------------------\  /--------------------------------------\
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v19`

```
// /---------------------------------\  /--------------------------------------\
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v20`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v21`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v22`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v23`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v16.4s    v17.4s    v18.4s    v19.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v24`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v25`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v26`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v27`

```
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v20.4s    v21.4s    v22.4s    v23.4s  |
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v28`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v29`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v30`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `v31`

```
// |v0.b[0]..v0.b[7] v2.b[0]..v2.b[7]|  |v24.4s    v25.4s    v26.4s    v27.4s  |
// |v1.b[0]..v1.b[7] v3.b[0]..v3.b[7]|  |v28.4s    v29.4s    v30.4s  ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `values`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `vector`

```
// Column Sum v2.s[0] v2.s[4]
// Each row sum replicated to all 4 elements of a vector register 
// v30 v31
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## W

### `w13`

```
        ldr     x9,[sp,#GemmS8S8KernelFrame_ZeroPointB]
        ldrb    w13,[sp,#GemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## X

### `x10`

```
GemmS8S8_M4_StoreOutput
        add     x10,x2,x6,lsl #2
        add     x11,x10,x6,lsl #2
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `x11`

```
        add     x10,x2,x6,lsl #2
        add     x11,x10,x6,lsl #2
        add     x12,x11,x6,lsl #2
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `x12`

```
        add     x11,x10,x6,lsl #2
        add     x12,x11,x6,lsl #2
        subs    x5,x5,#4                    // adjust CountN remaining
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `x13`

```
        blo     GemmS8S8_M4_StoreOutputPartial
        cbnz    x13,GemmS8S8_M4_SkipAccumulateOutput
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `x14`

```
        ldrb    w13,[sp,#GemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
        mov     x15,x3
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `x15`

```
        mov     x14,x0
        mov     x15,x3
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


## Z

### `ZeroMode`

```
#define  GemmS8S8KernelFrame_ZeroPointB            8 + GemmS8S8KernelFrame_SavedRegisters
#define  GemmS8S8KernelFrame_ZeroMode             16 + GemmS...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `ZeroPointB`

```
#define  GemmS8S8KernelFrame_ColumnSumBuffer       0 + GemmS8S8KernelFrame_SavedRegisters
#define  GemmS8S8KernelFrame_ZeroPointB            8 + GemmS...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)

### `zero`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
