# Keywords Index: SymQgemmS8KernelSdotLd64.S

**Source:** `third_party/mlas/lib/aarch64/SymQgemmS8KernelSdotLd64.S`
**Total Keywords:** 260

---


## A

### `A55`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `AssembleDotProduct`

```
#include "asmmacro.h"
#include "AssembleDotProduct.h"

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `accumulated`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `accumulating`

```
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `accumulators`

```
ProcessNextColumnLoop:
        ldr     q16,[x8],#16            // Init accumulators with column sums
        ldr     q20,[x8],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `achieves`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `adjust`

```
        SdotByElement    29, 7, 9,1
        subs    x5,x5,#16               // adjust CountN remaining
        SdotByElement    30, 7,10,1
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `all`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `and`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `are`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "AssembleDotProduct.h"
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `avoid`

```
    constant. When the packed right hand side is cached, we achieves higher performance
    by avoid packing all together.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## B

### `BlockLoop`

```
        mov     v31.16b,v28.16b
        b.lo    BlockLoopEpilogue       // Need 32 k for main loop

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `BlockLoopEpilogue`

```
        mov     v31.16b,v28.16b
        b.lo    BlockLoopEpilogue       // Need 32 k for main loop

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `been`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `being`

```
    multiply operation (QGEMM), where the right hand side is symmetrically quantized,
    i.e. zero point being zero.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `better`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `blo`

```
        csel    x12,x0,x12,lo           // if M < 2  A1 -> A0
        ldr     d0,[x0],#8              // Load A0  1st/2nd block of 4
        csel    x...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `block`

```
        csel    x12,x0,x12,lo           // if M < 2  A1 -> A0
        ldr     d0,[x0],#8              // Load A0  1st/2nd block of 4
        csel    x...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## C

### `ColumnSumBuffer`

```
        .equ    .LGemmS8S8KernelFrame_SavedRegisters,   (6 * 8)
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer,  (0 + .LGemmS8S8KernelFrame_Sav...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `cached`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `cbnz`

```
        stp     q27,q31,[x6],#32
        cbnz    x5,ProcessNextColumnLoop

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `cmp`

```
        ldr     x8,[sp,#.LGemmS8S8KernelFrame_ColumnSumBuffer]
        cmp     x4,#2                   // M < 2 ?
        stp     d10,d11,[sp,#16]
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `column`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `constant`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `consume`

```
        mov     v29.16b,v28.16b
        subs    x3,x10,#2               // one loop iteration and epilogue consume k = 32
        mov     v30.16b,v28....
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `contents`

```
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `cores`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `csel`

```
        stp     x20,x21,[sp,#32]
        csel    x16,x2,x16,lo           // if M < 2  x16/C1 -> C0
        mov     x12,#4                  // set max ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `d10`

```
        cmp     x4,#2                   // M < 2 ?
        stp     d10,d11,[sp,#16]
        add     x16,x2,x6,lsl #2        // x16 -> C1
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `d11`

```
        cmp     x4,#2                   // M < 2 ?
        stp     d10,d11,[sp,#16]
        add     x16,x2,x6,lsl #2        // x16 -> C1
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `d15`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `data`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `dot`

```

    SymQgemmS8KernelSdot.S

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `down`

```
        stp     q16,q20,[x2],#32
        mov     v16.16b,v24.16b             // shift remaining elements down
        mov     v20.16b,v28.16b
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `dup`

```
        st1     {v16.2s},[x2],#8
        dup     v16.4s,v16.s[2]             // shift remaining elements down
        st1     {v17.2s},[x16],#8
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## E

### `ExitKernel`

```

ExitKernel:
        mov     x0,x4                   // return number of rows handled
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `each`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `either`

```
//
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `elements`

```
        stp     q16,q20,[x2],#32
        mov     v16.16b,v24.16b             // shift remaining elements down
        mov     v20.16b,v28.16b
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `end`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `epilogue`

```
        mov     v29.16b,v28.16b
        subs    x3,x10,#2               // one loop iteration and epilogue consume k = 32
        mov     v30.16b,v28....
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `equ`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `every`

```
        by the zero point offset of matrix A. These values are accumulated into
        every column of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `existing`

```
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSymQgemmS8KernelSdotLd64

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `frame`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `from`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## H

### `hand`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `handled`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `has`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `higher`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## I

### `Init`

```
ProcessNextColumnLoop:
        ldr     q16,[x8],#16            // Init accumulators with column sums
        ldr     q20,[x8],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "AssembleDotProduct.h"
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `ins`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `instructions`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `interface`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `into`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
     ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `iteration`

```
        mov     v29.16b,v28.16b
        subs    x3,x10,#2               // one loop iteration and epilogue consume k = 32
        mov     v30.16b,v28....
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## L

### `LGemmS8S8KernelFrame_ColumnSumBuffer`

```
        .equ    .LGemmS8S8KernelFrame_SavedRegisters,   (6 * 8)
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer,  (0 + .LGemmS8S8KernelFrame_Sav...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `LGemmS8S8KernelFrame_SavedRegisters`

```
//
        .equ    .LGemmS8S8KernelFrame_SavedRegisters,   (6 * 8)
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer,  (0 + .LGemmS8S8KernelFrame_...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Load`

```
        cmp     x4,#2                   // M < 2 ?
        ldr     q4,[x1],#16             // Load B
        add     x12,x9,x7               // x12 ->...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `layout`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `lda`

```

    lda (x7) - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `ldp`

```
        mov     x0,x4                   // return number of rows handled
        ldp     x20,x21,[sp,#32]
        ldp     d10,d11,[sp,#16]
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `ldr`

```
        stp     d8,d9,[sp,#-.LGemmS8S8KernelFrame_SavedRegisters]!
        ldr     x8,[sp,#.LGemmS8S8KernelFrame_ColumnSumBuffer]
        cmp     x4,#...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `loads`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `loop`

```
        mov     v29.16b,v28.16b
        subs    x3,x10,#2               // one loop iteration and epilogue consume k = 32
        mov     v30.16b,v28....
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `lsl`

```
        stp     d10,d11,[sp,#16]
        add     x16,x2,x6,lsl #2        // x16 -> C1
        add     x17,x2,x6,lsl #3        // x17 -> C2
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `MlasSymQgemmS8KernelSdotLd64`

```

        FUNCTION_ENTRY MlasSymQgemmS8KernelSdotLd64

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `main`

```
        mov     v31.16b,v28.16b
        b.lo    BlockLoopEpilogue       // Need 32 k for main loop

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `max`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `memory`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `mov`

```
        csel    x16,x2,x16,lo           // if M < 2  x16/C1 -> C0
        mov     x12,#4                  // set max M to 4
        csel    x17,x16,x1...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Need`

```
        mov     v31.16b,v28.16b
        b.lo    BlockLoopEpilogue       // Need 32 k for main loop

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `narrow`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `need`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `number`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## O

### `offset`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `one`

```
        mov     v29.16b,v28.16b
        subs    x3,x10,#2               // one loop iteration and epilogue consume k = 32
        mov     v30.16b,v28....
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `only`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `output`

```
//
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `over`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
     ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `overwriting`

```
//
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## P

### `Packed`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `PackedCountK`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `ProcessNextColumnLoop`

```

ProcessNextColumnLoop:
        ldr     q16,[x8],#16            // Init accumulators with column sums
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `packed`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `packing`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `partial`

```
//
// Store the partial 1 to 15 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `performance`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `performs`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `point`

```
    multiply operation (QGEMM), where the right hand side is symmetrically quantized,
    i.e. zero point being zero.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `prepacking`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `preserved`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `product`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q16`

```
ProcessNextColumnLoop:
        ldr     q16,[x8],#16            // Init accumulators with column sums
        ldr     q20,[x8],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q17`

```
        stp     q24,q28,[x2],#32
        stp     q17,q21,[x16],#32
        stp     q25,q29,[x16],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q18`

```
        stp     q25,q29,[x16],#32
        stp     q18,q22,[x17],#32
        stp     q26,q30,[x17],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q19`

```
        stp     q26,q30,[x17],#32
        stp     q19,q23,[x6],#32
        stp     q27,q31,[x6],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q20`

```
        ldr     q16,[x8],#16            // Init accumulators with column sums
        ldr     q20,[x8],#16
        ldr     q24,[x8],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q21`

```
        stp     q24,q28,[x2],#32
        stp     q17,q21,[x16],#32
        stp     q25,q29,[x16],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q22`

```
        stp     q25,q29,[x16],#32
        stp     q18,q22,[x17],#32
        stp     q26,q30,[x17],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q23`

```
        stp     q26,q30,[x17],#32
        stp     q19,q23,[x6],#32
        stp     q27,q31,[x6],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q24`

```
        ldr     q20,[x8],#16
        ldr     q24,[x8],#16
        ldr     q28,[x8],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q25`

```
        stp     q17,q21,[x16],#32
        stp     q25,q29,[x16],#32
        stp     q18,q22,[x17],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q26`

```
        stp     q18,q22,[x17],#32
        stp     q26,q30,[x17],#32
        stp     q19,q23,[x6],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q27`

```
        stp     q19,q23,[x6],#32
        stp     q27,q31,[x6],#32
        cbnz    x5,ProcessNextColumnLoop
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q28`

```
        ldr     q24,[x8],#16
        ldr     q28,[x8],#16
        mov     x0,x9                   // reload A0
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q29`

```
        stp     q17,q21,[x16],#32
        stp     q25,q29,[x16],#32
        stp     q18,q22,[x17],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q30`

```
        stp     q18,q22,[x17],#32
        stp     q26,q30,[x17],#32
        stp     q19,q23,[x6],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `q31`

```
        stp     q19,q23,[x6],#32
        stp     q27,q31,[x6],#32
        cbnz    x5,ProcessNextColumnLoop
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## R

### `Register`

```
//
        .equ    .LGemmS8S8KernelFrame_SavedRegisters,   (6 * 8)
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer,  (0 + .LGemmS8S8KernelFrame_...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `reload`

```
        ldr     q28,[x8],#16
        mov     x0,x9                   // reload A0
        cmp     x4,#2                   // M < 2 ?
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `remaining`

```
        SdotByElement    29, 7, 9,1
        subs    x5,x5,#16               // adjust CountN remaining
        SdotByElement    30, 7,10,1
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `requires`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `ret`

```
ExitKernel:
        mov     x0,x4                   // return number of rows handled
        ldp     x20,x21,[sp,#32]
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `return`

```
ExitKernel:
        mov     x0,x4                   // return number of rows handled
        ldp     x20,x21,[sp,#32]
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## S

### `SdotByElement`

```
        ldr     d7,[x1],#8
        SdotByElement    16, 4, 0,0
        ldr     x21,[x1],#8
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Stack`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Store`

```
        SdotByElement    31, 7,11,1
        blo     StoreOutputPartial
        stp     q16,q20,[x2],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `StoreOutputPartial`

```
        SdotByElement    31, 7,11,1
        blo     StoreOutputPartial
        stp     q16,q20,[x2],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `StoreOutputPartial1`

```
StoreOutputPartial2:
        tbz     x5,#1,StoreOutputPartial1
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `StoreOutputPartial2`

```
StoreOutputPartial4:
        tbz     x5,#2,StoreOutputPartial2
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `StoreOutputPartial4`

```
StoreOutputPartial:
        tbz     x5,#3,StoreOutputPartial4
        stp     q16,q20,[x2],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `SymQgemmS8KernelSdot`

```

    SymQgemmS8KernelSdot.S

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `save`

```
        add     x6,x16,x6,lsl #3        // x6 -> C3
        mov     x9,x0                   // save A0
        mov     x10,x3                  // save...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `shift`

```
        stp     q16,q20,[x2],#32
        mov     v16.16b,v24.16b             // shift remaining elements down
        mov     v20.16b,v28.16b
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `should`

```
        the number of packed rows from matrix B to iterate over.
        Packed K should be 16x

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `side`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `st1`

```
        tbz     x5,#2,StoreOutputPartial2
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v20.16b             // shift remaining elements do...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `stp`

```

        stp     d8,d9,[sp,#-.LGemmS8S8KernelFrame_SavedRegisters]!
        ldr     x8,[sp,#.LGemmS8S8KernelFrame_ColumnSumBuffer]
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `subs`

```
        mov     v29.16b,v28.16b
        subs    x3,x10,#2               // one loop iteration and epilogue consume k = 32
        mov     v30.16b,v28....
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `such`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `sum`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `sums`

```
ProcessNextColumnLoop:
        ldr     q16,[x8],#16            // Init accumulators with column sums
        ldr     q20,[x8],#16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `symmetrically`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## T

### `The`

```

    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `These`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetric...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `tbz`

```
StoreOutputPartial:
        tbz     x5,#3,StoreOutputPartial4
        stp     q16,q20,[x2],#32
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `that`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `together`

```
    constant. When the packed right hand side is cached, we achieves higher performance
    by avoid packing all together.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## U

### `Usage`

```

// Register Usage
//                                            B (x1) -> 4x16
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `used`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `uses`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `using`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_SYMM_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `usually`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `utilizes`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v16`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v17`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v18`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v19`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v20`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v21`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v22`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v23`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v24`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v25`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v26`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v27`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v28`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v29`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v30`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `v31`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `values`

```
    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumula...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `version`

```

    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A5...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## W

### `When`

```
    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieves...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `where`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM), where the right hand side is symmetrica...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `which`

```

    This kernel only requires prepacking of the right hand side, which is usually
    constant. When the packed right hand side is cached, we achieve...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `with`

```
    This version utilizes dot product instructions, and uses only 64b loads that performs
    better on cores with narrow memory interface such as A55...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## X

### `x10`

```
        mov     x9,x0                   // save A0
        mov     x10,x3                  // save K
        csel    x6,x17,x6,lo            // if M <...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x11`

```
        SdotByElement    20, 5, 0,0
        ldr     x11,[x1],#8
        SdotByElement    21, 5, 1,0
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x12`

```
        csel    x16,x2,x16,lo           // if M < 2  x16/C1 -> C0
        mov     x12,#4                  // set max M to 4
        csel    x17,x16,x1...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x13`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x14`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x15`

```
        mov     v18.16b,v16.16b
        ldr     x15,[x1],#8
        mov     v19.16b,v16.16b
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x16`

```
        stp     d10,d11,[sp,#16]
        add     x16,x2,x6,lsl #2        // x16 -> C1
        add     x17,x2,x6,lsl #3        // x17 -> C2
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x17`

```
        add     x16,x2,x6,lsl #2        // x16 -> C1
        add     x17,x2,x6,lsl #3        // x17 -> C2
        stp     x20,x21,[sp,#32]
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x19`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x20`

```
        add     x17,x2,x6,lsl #3        // x17 -> C2
        stp     x20,x21,[sp,#32]
        csel    x16,x2,x16,lo           // if M < 2  x16/C1 -> C...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x21`

```
        add     x17,x2,x6,lsl #3        // x17 -> C2
        stp     x20,x21,[sp,#32]
        csel    x16,x2,x16,lo           // if M < 2  x16/C1 -> C...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `x30`

```
//
// Stack frame layout, d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## Z

### `zero`

```
    multiply operation (QGEMM), where the right hand side is symmetrically quantized,
    i.e. zero point being zero.

```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


## _

### `_v16`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v17`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v18`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v19`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v20`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v21`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v22`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v23`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v24`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v25`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v26`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v27`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v28`

```
//     ------------------ ----------------------------------------------------------------------------
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v29`

```
// x0  |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]| x2
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3]...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v30`

```
// x12 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)

### `_v31`

```
// x13 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v22.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v30.s[3]| x17
// x14 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](SymQgemmS8KernelSdotLd64_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
