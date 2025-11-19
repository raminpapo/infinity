# Keywords Index: HalfGemmKernelNeon.asm

**Source:** `third_party/mlas/lib/arm64/HalfGemmKernelNeon.asm`
**Total Keywords:** 224

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `accumulate`

```
    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `accumulated`

```
    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `add`

```

    C      - (x3) the address of matrix C.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `address`

```

    C      - (x3) the address of matrix C.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `adds`

```
        fmla    v31.8h,v17.8h,v5.h[0]
        adds    x0,x0,8                 // revert k over-decrement

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `and`

```

    CountM - (x0) the number of rows for matrix A and matrix C.
            only process 6 rows
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `asm`

```

    HalfGemmKernelNeon.asm

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## B

### `Bias`

```

    Bias   - (x5) - the address of the Bias vector (optional)

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `bias`

```
M6N16SkipBias
        eor     q20.16b,q20.16b,q20.16b // No bias, reset regs
        eor     q21.16b,q21.16b,q21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `block`

```
M6N16LoopK_Epilogue
        // last block of k >= 4, no pre-load for next iter
        fmla    v20.8h,v16.8h,v0.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `bytes`

```
        mov     v28.16b,v20.16b
        subs    x0,x2,8                 // k -= 4 (8 bytes)
        mov     v29.16b,v21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## C

### `Callee`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `CountK`

```

    CountK - (x2/x0) the number of columns from matrix A and the
        number of rows from matrix B.
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `CountM`

```

    CountM - (x0) the number of rows for matrix A and matrix C.
            only process 6 rows
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `CountN`

```

    CountN - (x1) the number of columns from matrix B and matrix C

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `cbnz`

```

        cbnz    x19,M6N16SkipAccumulateOutput
        ldp     q0,q1,[x3]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `cbz`

```
M6N16OutterLoopN
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `cmp`

```
        lsl     x2,x2,#1                // k *= sizeof(fp16)
        cmp     x0,2
        add     x14,x6,x7,lsl #1        // a1 = a0 + lda
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `columns`

```

    CountN - (x1) the number of columns from matrix B and matrix C

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `compute`

```

    This routine is an inner kernel to compute 6 rows of GEMM

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `csel`

```
        ldr     x8,[sp,#HGemmKernelFrame_B]
        csel    x14,x6,x14,LO           // M < 2 ? a1 = a0
        csel    x10,x3,x10,LO           //     ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d15`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d20`

```
        fadd    v21.4h,v20.4h,v0.4h
        dup     d20,v20.d[1]
        fadd    v23.4h,v22.4h,v1.4h
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d21`

```
        dup     d30,v30.d[1]
        str     d21,[x3],8
        str     d23,[x10],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d22`

```
        fadd    v23.4h,v22.4h,v1.4h
        dup     d22,v22.d[1]
        fadd    v25.4h,v24.4h,v2.4h
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d23`

```
        str     d21,[x3],8
        str     d23,[x10],8
        str     d25,[x11],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d24`

```
        fadd    v25.4h,v24.4h,v2.4h
        dup     d24,v24.d[1]
        fadd    v27.4h,v26.4h,v3.4h
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d25`

```
        str     d23,[x10],8
        str     d25,[x11],8
        str     d27,[x12],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d26`

```
        fadd    v27.4h,v26.4h,v3.4h
        dup     d26,v26.d[1]
        fadd    v29.4h,v28.4h,v4.4h
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d27`

```
        str     d25,[x11],8
        str     d27,[x12],8
        str     d29,[x13],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d28`

```
        fadd    v29.4h,v28.4h,v4.4h
        dup     d28,v28.d[1]
        fadd    v31.4h,v30.4h,v5.4h
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d29`

```
        str     d27,[x12],8
        str     d29,[x13],8
        str     d31,[x4],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d30`

```
        fadd    v31.4h,v30.4h,v5.4h
        dup     d30,v30.d[1]
        str     d21,[x3],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `d31`

```
        str     d29,[x13],8
        str     d31,[x4],8

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `decement`

```
        ld1     {v17.16b},[x8],x9       // B0.high  x8 <- next row
        subs    x0,x0,8                 // over decement k -= 4 (8 bytes)
        l...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `decrement`

```
        fmla    v31.8h,v17.8h,v5.h[0]
        adds    x0,x0,8                 // revert k over-decrement

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `define`

```

#define HGemmKernelFrame_SavedRegs  (2 * 8)
#define HGemmKernelFrame_B          0  + HGemmKernelFrame_SavedRegs
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `depth`

```
/****
Main loop processes 6x16 tile, depth 4.
                                       B 4x16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `dimension`

```

    ldc    - (x4) - the first dimension of matrix C.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `dup`

```
        fadd    v21.4h,v20.4h,v0.4h
        dup     d20,v20.d[1]
        fadd    v23.4h,v22.4h,v1.4h
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasHalfGemmKernelNeon

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG`

```
ExitKernel
        EPILOG_RESTORE_REG       x19,#HGemmKernelFrame_SavedRegs!
        EPILOG_RETURN
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG       x19,#HGemmKernelFrame_SavedRegs!
        EPILOG_RETURN

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ExitKernel`

```

ExitKernel
        EPILOG_RESTORE_REG       x19,#HGemmKernelFrame_SavedRegs!
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `else`

```

    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `eor`

```
M6N16SkipBias
        eor     q20.16b,q20.16b,q20.16b // No bias, reset regs
        eor     q21.16b,q21.16b,q21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## F

### `fadd`

```
        ldp     q18,q19,[x4]
        fadd    v20.8h,v20.8h,v0.8h     // !ZeroMode
        fadd    v21.8h,v21.8h,v1.8h     // accumulate into C
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `first`

```

    ldc    - (x4) - the first dimension of matrix C.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `fmla`

```
M6N16InnerLoopK
        fmla    v20.8h,v16.8h,v0.h[0]
        fmla    v21.8h,v17.8h,v0.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `for`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `fp16`

```
        ldr     x9,[sp,#HGemmKernelFrame_ldb]
        lsl     x2,x2,#1                // k *= sizeof(fp16)
        cmp     x0,2
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `from`

```

    CountN - (x1) the number of columns from matrix B and matrix C

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `gemm`

```
//
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## H

### `HALF`

```
    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `HGemmKernelFrame_B`

```
#define HGemmKernelFrame_SavedRegs  (2 * 8)
#define HGemmKernelFrame_B          0  + HGemmKernelFrame_SavedRegs
#define HGemmKernelFrame_ldb        8 ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `HGemmKernelFrame_SavedRegs`

```

#define HGemmKernelFrame_SavedRegs  (2 * 8)
#define HGemmKernelFrame_B          0  + HGemmKernelFrame_SavedRegs
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `HGemmKernelFrame_ZeroMode`

```
#define HGemmKernelFrame_ldb        8  + HGemmKernelFrame_SavedRegs
#define HGemmKernelFrame_ZeroMode   16 + HGemmKernelFrame_SavedRegs

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `HGemmKernelFrame_ldb`

```
#define HGemmKernelFrame_B          0  + HGemmKernelFrame_SavedRegs
#define HGemmKernelFrame_ldb        8  + HGemmKernelFrame_SavedRegs
#define HGemmK...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `HalfGemmKernelNeon`

```

    HalfGemmKernelNeon.asm

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `h20`

```
        fadd    v30.4h,v30.4h,v5.4h
        str     h20,[x3]
        str     h22,[x10]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `h22`

```
        str     h20,[x3]
        str     h22,[x10]
        str     h24,[x11]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `h24`

```
        str     h22,[x10]
        str     h24,[x11]
        str     h26,[x12]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `h26`

```
        str     h24,[x11]
        str     h26,[x12]
        str     h28,[x13]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `h28`

```
        str     h26,[x12]
        str     h28,[x13]
        str     h30,[x4]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `h30`

```
        str     h28,[x13]
        str     h30,[x4]
        b       ExitKernel
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `half`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `high`

```
        ldr     q16,[x8],16             // B0.l
        ld1     {v17.16b},[x8],x9       // B0.high  x8 <- next row
        subs    x0,x0,8            ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## I

### `implements`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `initialized`

```

    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `inner`

```

    This routine is an inner kernel to compute 6 rows of GEMM

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `into`

```
    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `iter`

```

        ldr     q16,[x8],16             // Load B0.low for next iter
        fmla    v20.8h,v18.8h,v0.h[3]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasHalfGemmKernelNeon

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasHalfGemmKernelNeon

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Load`

```
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
        b       M6N16PopulateAccumulators
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `last`

```
M6N16LoopK_Epilogue
        // last block of k >= 4, no pre-load for next iter
        fmla    v20.8h,v16.8h,v0.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ld1`

```
        ldr     q16,[x8],16             // B0.l
        ld1     {v17.16b},[x8],x9       // B0.high  x8 <- next row
        subs    x0,x0,8            ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `lda`

```

    lda    - (x7) - the first dimension of matrix A

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ldb`

```
#define HGemmKernelFrame_B          0  + HGemmKernelFrame_SavedRegs
#define HGemmKernelFrame_ldb        8  + HGemmKernelFrame_SavedRegs
#define HGemmK...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ldc`

```

    ldc    - (x4) - the first dimension of matrix C.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ldp`

```
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
        b       M6N16PopulateAccumulators
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG     x19,#-HGemmKernelFrame_SavedRegs!
        ldr     x9,[sp,#HGemmKernelFrame_ldb]
        lsl     x2,x2,#1                //...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `ldrb`

```
        lsl     x9,x9,#1                // ldb *= sizeof(fp16)
        ldrb    w19,[sp,#HGemmKernelFrame_ZeroMode]
        sub     x9,x9,16           ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `load`

```
M6N16LoopK_Epilogue
        // last block of k >= 4, no pre-load for next iter
        fmla    v20.8h,v16.8h,v0.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `loop`

```
/****
Main loop processes 6x16 tile, depth 4.
                                       B 4x16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `low`

```
        fmla    v25.8h,v17.8h,v2.h[0]
        ldr     q18,[x8],16             // B1.low
        fmla    v26.8h,v16.8h,v3.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `lsl`

```
        ldr     x9,[sp,#HGemmKernelFrame_ldb]
        lsl     x2,x2,#1                // k *= sizeof(fp16)
        cmp     x0,2
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## M

### `M6N16InnerLoopK`

```

M6N16InnerLoopK
        fmla    v20.8h,v16.8h,v0.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16LoopK_Epilogue`

```
        ldr     d3,[x16],8              // A3
        b.LO    M6N16LoopK_Epilogue     // need k>=8 for main loop

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16OutterLoopN`

```

M6N16OutterLoopN
        cbz     x5,M6N16SkipBias
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16OutterLoopNTail`

```

M6N16OutterLoopNTail
        subs    x1,x1,16                // N -= 16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16PopulateAccumulators`

```
        ldp     q20,q21,[x5],32         // Load 16 Bias values
        b       M6N16PopulateAccumulators

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16RemainderK1`

```
        mov     v31.16b,v21.16b
        b.LO    M6N16RemainderK123      // remaining k 1~3

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16RemainderK123`

```
        mov     v31.16b,v21.16b
        b.LO    M6N16RemainderK123      // remaining k 1~3

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16SkipAccumulateOutput`

```

        cbnz    x19,M6N16SkipAccumulateOutput
        ldp     q0,q1,[x3]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6N16SkipBias`

```
M6N16OutterLoopN
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN`

```
        ldr     x8,[sp,#HGemmKernelFrame_B]
        b.LO    M6StoreRemainderN       // remaining N < 16

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN1`

```
M6StoreRemainderN2
        tbz     x1,1,M6StoreRemainderN1
        ldr     s0,[x3]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN1ZeroMode`

```
M6StoreRemainderN2ZeroMode
        tbz     x1,1,M6StoreRemainderN1ZeroMode
        str     s20,[x3],4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN2`

```
M6StoreRemainderN4
        tbz     x1,2,M6StoreRemainderN2
        ldr     d0,[x3]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN2ZeroMode`

```
M6StoreRemainderN4ZeroMode
        tbz     x1,2,M6StoreRemainderN2ZeroMode
        str     d20,[x3],8
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN4`

```
        cbnz    x19,M6StoreRemainderNZeroMode
        tbz     x1,3,M6StoreRemainderN4
        ldr     q0,[x3]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderN4ZeroMode`

```
M6StoreRemainderNZeroMode
        tbz     x1,3,M6StoreRemainderN4ZeroMode
        str     q20,[x3],16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `M6StoreRemainderNZeroMode`

```
M6StoreRemainderN
        cbnz    x19,M6StoreRemainderNZeroMode
        tbz     x1,3,M6StoreRemainderN4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Main`

```
/****
Main loop processes 6x16 tile, depth 4.
                                       B 4x16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `MlasHalfGemmKernelNeon`

```

        LEAF_ENTRY MlasHalfGemmKernelNeon

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `main`

```
        mov     v31.16b,v21.16b
        b.LO    M6N16RemainderK123      // remaining k 1~3

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `matrix`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `module`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `mov`

```
M6N16PopulateAccumulators
        mov     v22.16b,v20.16b
        mov     v23.16b,v21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `multiply`

```
    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `must`

```

    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `need`

```
        ldr     d3,[x16],8              // A3
        b.LO    M6N16LoopK_Epilogue     // need k>=8 for main loop

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `next`

```
        ldr     q16,[x8],16             // B0.l
        ld1     {v17.16b},[x8],x9       // B0.high  x8 <- next row
        subs    x0,x0,8            ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `number`

```

    CountM - (x0) the number of rows for matrix A and matrix C.
            only process 6 rows
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## O

### `only`

```
    CountM - (x0) the number of rows for matrix A and matrix C.
            only process 6 rows

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `operation`

```
    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `optional`

```

    Bias   - (x5) - the address of the Bias vector (optional)

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `output`

```

    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `over`

```
        ld1     {v17.16b},[x8],x9       // B0.high  x8 <- next row
        subs    x0,x0,8                 // over decement k -= 4 (8 bytes)
        l...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## P

### `PROLOG_SAVE_REG`

```

        PROLOG_SAVE_REG     x19,#-HGemmKernelFrame_SavedRegs!
        ldr     x9,[sp,#HGemmKernelFrame_ldb]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `pre`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `precision`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `process`

```
    CountM - (x0) the number of rows for matrix A and matrix C.
            only process 6 rows

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `processes`

```
/****
Main loop processes 6x16 tile, depth 4.
                                       B 4x16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## Q

### `q16`

```
        ldr     d0,[x6],8               // A0
        ldr     q16,[x8],16             // B0.l
        ld1     {v17.16b},[x8],x9       // B0.high  x8 <...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q17`

```
        ldp     q6,q7,[x12]
        ldp     q16,q17,[x13]
        ldp     q18,q19,[x4]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q18`

```
        fmla    v25.8h,v17.8h,v2.h[0]
        ldr     q18,[x8],16             // B1.low
        fmla    v26.8h,v16.8h,v3.h[0]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q19`

```
        ldp     q16,q17,[x13]
        ldp     q18,q19,[x4]
        fadd    v20.8h,v20.8h,v0.8h     // !ZeroMode
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q20`

```
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
        b       M6N16PopulateAccumulators
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q21`

```
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
        b       M6N16PopulateAccumulators
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q22`

```
        mov     v20.16b,v21.16b
        str     q22,[x10],16
        mov     v22.16b,v23.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q24`

```
        mov     v22.16b,v23.16b
        str     q24,[x11],16
        mov     v24.16b,v25.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q26`

```
        fadd    v30.8h,v30.8h,v5.8h
        str     q26,[x12],16
        mov     v26.16b,v27.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q28`

```
        mov     v26.16b,v27.16b
        str     q28,[x13],16
        mov     v28.16b,v29.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `q30`

```
        mov     v28.16b,v29.16b
        str     q30,[x4],16
        mov     v30.16b,v31.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## R

### `Routine`

```

Routine Description:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `registers`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `regs`

```
M6N16SkipBias
        eor     q20.16b,q20.16b,q20.16b // No bias, reset regs
        eor     q21.16b,q21.16b,q21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `remaining`

```
        mov     v31.16b,v21.16b
        b.LO    M6N16RemainderK123      // remaining k 1~3

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `reset`

```
M6N16SkipBias
        eor     q20.16b,q20.16b,q20.16b // No bias, reset regs
        eor     q21.16b,q21.16b,q21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `restore`

```
        st1     {v20.16b,v21.16b},[x3],32
        sub     x6,x6,x2                // restore a0
        st1     {v22.16b,v23.16b},[x10],32
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `revert`

```
        fmla    v31.8h,v17.8h,v5.h[0]
        adds    x0,x0,8                 // revert k over-decrement

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `routine`

```

    This routine is an inner kernel to compute 6 rows of GEMM

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `row`

```

    This routine is an inner kernel to compute 6 rows of GEMM

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `rows`

```

    This routine is an inner kernel to compute 6 rows of GEMM

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## S

### `Stack`

```
//
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s20`

```
        str     s23,[x10],4
        dup     s20,v20.s[1]
        dup     s22,v22.s[1]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s21`

```
        fadd    v31.4h,v30.4h,v5.4h
        str     s21,[x3],4
        str     s23,[x10],4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s22`

```
        dup     s20,v20.s[1]
        dup     s22,v22.s[1]
        str     s25,[x11],4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s23`

```
        str     s21,[x3],4
        str     s23,[x10],4
        dup     s20,v20.s[1]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s24`

```
        str     s27,[x12],4
        dup     s24,v24.s[1]
        dup     s26,v26.s[1]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s25`

```
        dup     s22,v22.s[1]
        str     s25,[x11],4
        str     s27,[x12],4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s26`

```
        dup     s24,v24.s[1]
        dup     s26,v26.s[1]
        str     s29,[x13],4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s27`

```
        str     s25,[x11],4
        str     s27,[x12],4
        dup     s24,v24.s[1]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s28`

```
        str     s31,[x4],4
        dup     s28,v28.s[1]
        dup     s30,v30.s[1]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s29`

```
        dup     s26,v26.s[1]
        str     s29,[x13],4
        str     s31,[x4],4
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s30`

```
        dup     s28,v28.s[1]
        dup     s30,v30.s[1]

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `s31`

```
        str     s29,[x13],4
        str     s31,[x4],4
        dup     s28,v28.s[1]
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `save`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `sizeof`

```
        ldr     x9,[sp,#HGemmKernelFrame_ldb]
        lsl     x2,x2,#1                // k *= sizeof(fp16)
        cmp     x0,2
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `st1`

```
M6N16SkipAccumulateOutput
        st1     {v20.16b,v21.16b},[x3],32
        sub     x6,x6,x2                // restore a0
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `sub`

```
        ldrb    w19,[sp,#HGemmKernelFrame_ZeroMode]
        sub     x9,x9,16                // ldb -= 16

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `subs`

```
        mov     v28.16b,v20.16b
        subs    x0,x2,8                 // k -= 4 (8 bytes)
        mov     v29.16b,v21.16b
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## T

### `This`

```

    This module implements the kernels for the half precision matrix/matrix
    multiply operation (HALF GEMM).
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `tbz`

```
M6N16RemainderK123
        tbz     x0,2,M6N16RemainderK1
        ldr     s0,[x6],4               // A0
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `tile`

```
/****
Main loop processes 6x16 tile, depth 4.
                                       B 4x16
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `true`

```

    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## V

### `v16`

```
                        ---------------------------------------
                        |v16.h[0]..v16.h[7] v17.h[0]..v17.h[7]|  x8
                  ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v17`

```
                        ---------------------------------------
                        |v16.h[0]..v16.h[7] v17.h[0]..v17.h[7]|  x8
                  ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v18`

```
                        |v16.h[0]..v16.h[7] v17.h[0]..v17.h[7]|  x8
                        |v18.h[0]..v18.h[7] v19.h[0]..v19.h[7]|  x8
              ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v19`

```
                        |v16.h[0]..v16.h[7] v17.h[0]..v17.h[7]|  x8
                        |v18.h[0]..v18.h[7] v19.h[0]..v19.h[7]|  x8
              ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v20`

```
    ------------------  ---------------------------------------
x6  |v0.h[0]..v0.h[3]|  |v20.h[0]..v20.h[7] v21.h[0]..v21.h[7]|  x3
x14 |v1.h[0]..v1.h...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v21`

```
    ------------------  ---------------------------------------
x6  |v0.h[0]..v0.h[3]|  |v20.h[0]..v20.h[7] v21.h[0]..v21.h[7]|  x3
x14 |v1.h[0]..v1.h...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v22`

```
x6  |v0.h[0]..v0.h[3]|  |v20.h[0]..v20.h[7] v21.h[0]..v21.h[7]|  x3
x14 |v1.h[0]..v1.h[3]|  |v22.h[0]..v22.h[7] v23.h[0]..v23.h[7]|  x10
x15 |v2.h[0]....
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v23`

```
x6  |v0.h[0]..v0.h[3]|  |v20.h[0]..v20.h[7] v21.h[0]..v21.h[7]|  x3
x14 |v1.h[0]..v1.h[3]|  |v22.h[0]..v22.h[7] v23.h[0]..v23.h[7]|  x10
x15 |v2.h[0]....
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v24`

```
x14 |v1.h[0]..v1.h[3]|  |v22.h[0]..v22.h[7] v23.h[0]..v23.h[7]|  x10
x15 |v2.h[0]..v2.h[3]|  |v24.h[0]..v24.h[7] v25.h[0]..v25.h[7]|  x11
x16 |v3.h[0]...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v25`

```
x14 |v1.h[0]..v1.h[3]|  |v22.h[0]..v22.h[7] v23.h[0]..v23.h[7]|  x10
x15 |v2.h[0]..v2.h[3]|  |v24.h[0]..v24.h[7] v25.h[0]..v25.h[7]|  x11
x16 |v3.h[0]...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v26`

```
x15 |v2.h[0]..v2.h[3]|  |v24.h[0]..v24.h[7] v25.h[0]..v25.h[7]|  x11
x16 |v3.h[0]..v3.h[3]|  |v26.h[0]..v26.h[7] v27.h[0]..v27.h[7]|  x12
x17 |v4.h[0]...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v27`

```
x15 |v2.h[0]..v2.h[3]|  |v24.h[0]..v24.h[7] v25.h[0]..v25.h[7]|  x11
x16 |v3.h[0]..v3.h[3]|  |v26.h[0]..v26.h[7] v27.h[0]..v27.h[7]|  x12
x17 |v4.h[0]...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v28`

```
x16 |v3.h[0]..v3.h[3]|  |v26.h[0]..v26.h[7] v27.h[0]..v27.h[7]|  x12
x17 |v4.h[0]..v4.h[3]|  |v28.h[0]..v28.h[7] v29.h[0]..v29.h[7]|  x13
x7  |v5.h[0]...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v29`

```
x16 |v3.h[0]..v3.h[3]|  |v26.h[0]..v26.h[7] v27.h[0]..v27.h[7]|  x12
x17 |v4.h[0]..v4.h[3]|  |v28.h[0]..v28.h[7] v29.h[0]..v29.h[7]|  x13
x7  |v5.h[0]...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v30`

```
x17 |v4.h[0]..v4.h[3]|  |v28.h[0]..v28.h[7] v29.h[0]..v29.h[7]|  x13
x7  |v5.h[0]..v5.h[3]|  |v30.h[0]..v30.h[7] v31.h[0]..v31.h[7]|  x4
    ---------...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `v31`

```
x17 |v4.h[0]..v4.h[3]|  |v28.h[0]..v28.h[7] v29.h[0]..v29.h[7]|  x13
x7  |v5.h[0]..v5.h[3]|  |v30.h[0]..v30.h[7] v31.h[0]..v31.h[7]|  x4
    ---------...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `values`

```
        cbz     x5,M6N16SkipBias
        ldp     q20,q21,[x5],32         // Load 16 Bias values
        b       M6N16PopulateAccumulators
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `vector`

```

    Bias   - (x5) - the address of the Bias vector (optional)

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## W

### `w19`

```
        lsl     x9,x9,#1                // ldb *= sizeof(fp16)
        ldrb    w19,[sp,#HGemmKernelFrame_ZeroMode]
        sub     x9,x9,16           ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## X

### `x10`

```
        add     x14,x6,x7,lsl #1        // a1 = a0 + lda
        add     x10,x3,x4,lsl #1        // c1 = c0 + ldc
        ldr     x8,[sp,#HGemmKernelF...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x11`

```
        add     x15,x14,x7,lsl #1       // a2 = a1 + lda
        add     x11,x10,x4,lsl #1       // c2 = c1 + ldc
        csel    x15,x14,x15,LS      ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x12`

```
        add     x16,x15,x7,lsl #1       // a3 = a2 + lda
        add     x12,x11,x4,lsl #1       // c3 = c2 + ldc
        csel    x16,x15,x16,LO      ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x13`

```
        add     x17,x16,x7,lsl #1       // a4 = a3 + lda
        add     x13,x12,x4,lsl #1       // c4 = c3 + ldc
        csel    x17,x16,x17,LS      ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x14`

```
        cmp     x0,2
        add     x14,x6,x7,lsl #1        // a1 = a0 + lda
        add     x10,x3,x4,lsl #1        // c1 = c0 + ldc
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x15`

```
        csel    x10,x3,x10,LO           //         c1 = c0
        add     x15,x14,x7,lsl #1       // a2 = a1 + lda
        add     x11,x10,x4,lsl #1 ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x16`

```
        cmp     x0,4
        add     x16,x15,x7,lsl #1       // a3 = a2 + lda
        add     x12,x11,x4,lsl #1       // c3 = c2 + ldc
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x17`

```
        csel    x12,x11,x12,LO          //         c3 = c2
        add     x17,x16,x7,lsl #1       // a4 = a3 + lda
        add     x13,x12,x4,lsl #1 ...
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x18`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x19`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `x30`

```
// Stack frame layout for the half gemm kernel.
// Callee save registers: d8-d15, x19-x30. x18 is reserved by the OS.
//
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


## Z

### `ZeroMode`

```
#define HGemmKernelFrame_ldb        8  + HGemmKernelFrame_SavedRegs
#define HGemmKernelFrame_ZeroMode   16 + HGemmKernelFrame_SavedRegs

```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)

### `zero`

```

    ZeroMode - true if the output matrix must be zero initialized, else
        if the output matrix is accumulated into
```

[↑ Back to docs](HalfGemmKernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
