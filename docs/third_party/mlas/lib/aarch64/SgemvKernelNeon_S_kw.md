# Keywords Index: SgemvKernelNeon.S

**Source:** `third_party/mlas/lib/aarch64/SgemvKernelNeon.S`
**Total Keywords:** 182

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `AdvancePartialRow`

```
.LSgemvN.MultiplyAccumulatePartial1:
        tbz     x4,#0,.LSgemvN.AdvancePartialRow
        ldr     s4,[x15]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `accumulated`

```
    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `advance`

```
        ld1r    {v0.4s},[x0]                // broadcast next vector A element
        add     x0,x0,4                     // advance vector A by 1 el...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `and`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `are`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## B

### `beq`

```
        ldr     q6,[x1,#32]
        beq     .LSgemvN.LoadOutputBy64
        movi    v16.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `bhs`

```
        cmp     x4,#64
        bhs     .LSgemvN.ProcessColumnLoopBy64

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `blo`

```
        cmp     x4,#64
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `broadcast`

```
.LSgemvN.MultiplyAccumulateBy64:
        ld1r    {v0.4s},[x0]                // broadcast next vector A element
        add     x0,x0,4               ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `CountK`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `CountN`

```

    CountN (x4) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `case`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `cbnz`

```
        add     x1,x1,x5,lsl #2             // compute next matrix B row address
        cbnz    x3,.LSgemvN.ProcessNextPartialRow

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `cbz`

```
        add     x1,x1,x5,lsl #2             // compute next matrix B row address
        cbz     x13,.LSgemvN.StoreOutputBy64
        ldr     q4,[x1] ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `cmp`

```

        cmp     x4,#64
        blo     .LSgemvN.ProcessRemainingCountN
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `columns`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `computing`

```
        stp     q16,q17,[x2]
        fmla    v29.4s,v5.4s,v0.4s          // finish computing tail vectors
        stp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `d31`

```
        tbz     x4,#1,.LSgemvN.LoadOutputPartial1
        ldr     d31,[x15],#8

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `data`

```
        cbz     x13,.LSgemvN.StoreOutputBy64
        ldr     q4,[x1]                     // load data for next iteration
        fmla    v29.4s,v5.4s,...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `decrement`

```
        add     x0,x0,4                     // advance vector A by 1 element
        sub     x13,x13,#1                  // decrement K remaining
    ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `dimension`

```

    ldb (x5) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## E

### `ExitKernel`

```
        add     x2,x2,#256                  // advance vector C by 64 columns
        cbz     x4,.LSgemvN.ExitKernel
        cmp     x4,#64
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `element`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `elements`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `else`

```
    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemvFloatKernel

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `false`

```
    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `finish`

```
        stp     q16,q17,[x2]
        fmla    v29.4s,v5.4s,v0.4s          // finish computing tail vectors
        stp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `first`

```

    ldb (x5) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `float`

```
        movi    v30.4s,#0
        movi    v31.4s,#0                   // trailing float[2]
        movi    v1.4s,#0                    // trailing flo...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `fmla`

```
        sub     x13,x13,#1                  // decrement K remaining
        fmla    v16.4s,v4.4s,v0.4s
        ldr     q7,[x1,#48]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `from`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## H

### `handles`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## I

### `implements`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `initialized`

```

    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `into`

```
    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `iterate`

```
    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `iteration`

```
        cbz     x13,.LSgemvN.StoreOutputBy64
        ldr     q4,[x1]                     // load data for next iteration
        fmla    v29.4s,v5.4s,...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## L

### `LSgemvN`

```
        cmp     x4,#64
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputBy64`

```
        ldr     q6,[x1,#32]
        beq     .LSgemvN.LoadOutputBy64
        movi    v16.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputPartial1`

```
        mov     x15,x2
        tbz     x4,#5,.LSgemvN.LoadOutputPartial16
        ldp     q16,q17,[x15],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputPartial16`

```
        mov     x15,x2
        tbz     x4,#5,.LSgemvN.LoadOutputPartial16
        ldp     q16,q17,[x15],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputPartial2`

```
.LSgemvN.LoadOutputPartial4:
        tbz     x4,#2,.LSgemvN.LoadOutputPartial2
        ldr     q30,[x15],#16
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputPartial32`

```
        tst     w6,0xFF                     // ZeroMode?
        beq     .LSgemvN.LoadOutputPartial32
        movi    v16.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputPartial4`

```
.LSgemvN.LoadOutputPartial8:
        tbz     x4,#3,.LSgemvN.LoadOutputPartial4
        ldp     q28,q29,[x15],#32
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `LoadOutputPartial8`

```
.LSgemvN.LoadOutputPartial16:
        tbz     x4,#4,.LSgemvN.LoadOutputPartial8
        ldp     q24,q25,[x15],#64
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ld1r`

```
.LSgemvN.MultiplyAccumulateBy64:
        ld1r    {v0.4s},[x0]                // broadcast next vector A element
        add     x0,x0,4               ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ldb`

```

    ldb (x5) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ldp`

```
.LSgemvN.LoadOutputBy64:
        ldp     q16,q17,[x2]
        ldp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ldr`

```
.LSgemvN.ProcessColumnLoopBy64:
        ldr     q4,[x1]
        add     x15,x1,#256                 // compute next matrix B
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `load`

```
        tst     w6,0xFF                     // ZeroMode?
        mov     x13,x3                      // reload CountK
        ldr     q6,[x1,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `loop`

```
//
// Process 64 columns at a time in a loop.
//
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `lsl`

```
        ldr     q7,[x1,#240]
        add     x1,x1,x5,lsl #2             // compute next matrix B row address
        cbz     x13,.LSgemvN.StoreOutput...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MlasGemvFloatKernel`

```

        FUNCTION_ENTRY MlasGemvFloatKernel

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulateBy64`

```
        movi    v31.4s,#0
        b       .LSgemvN.MultiplyAccumulateBy64

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulatePartial1`

```
.LSgemvN.MultiplyAccumulatePartial32:
        tbz     x4,#5,.LSgemvN.MultiplyAccumulatePartial16
        ldp     q4,q5,[x15],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulatePartial16`

```
.LSgemvN.MultiplyAccumulatePartial32:
        tbz     x4,#5,.LSgemvN.MultiplyAccumulatePartial16
        ldp     q4,q5,[x15],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulatePartial2`

```
.LSgemvN.MultiplyAccumulatePartial4:
        tbz     x4,#2,.LSgemvN.MultiplyAccumulatePartial2
        ldr     q4,[x15],#16
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulatePartial32`

```

.LSgemvN.MultiplyAccumulatePartial32:
        tbz     x4,#5,.LSgemvN.MultiplyAccumulatePartial16
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulatePartial4`

```
.LSgemvN.MultiplyAccumulatePartial8:
        tbz     x4,#3,.LSgemvN.MultiplyAccumulatePartial4
        ldp     q4,q5,[x15],#32
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `MultiplyAccumulatePartial8`

```
.LSgemvN.MultiplyAccumulatePartial16:
        tbz     x4,#4,.LSgemvN.MultiplyAccumulatePartial8
        ldp     q4,q5,[x15],#64
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `mov`

```
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `movi`

```
        beq     .LSgemvN.LoadOutputBy64
        movi    v16.4s,#0
        movi    v17.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `must`

```

    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `next`

```
        ldr     q4,[x1]
        add     x15,x1,#256                 // compute next matrix B
        ldr     q5,[x1,#16]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `not`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `number`

```

    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `output`

```

    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `over`

```
    CountK (x3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## P

### `Process`

```
        cmp     x4,#64
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ProcessColumnLoopBy64`

```

.LSgemvN.ProcessColumnLoopBy64:
        ldr     q4,[x1]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ProcessNextPartialRow`

```
        movi    v1.4s,#0                    // trailing float[1]
        b       .LSgemvN.ProcessNextPartialRow

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ProcessRemainingCountN`

```
        cmp     x4,#64
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `preserve`

```
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## Q

### `q16`

```
.LSgemvN.LoadOutputBy64:
        ldp     q16,q17,[x2]
        ldp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q17`

```
.LSgemvN.LoadOutputBy64:
        ldp     q16,q17,[x2]
        ldp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q18`

```
        ldp     q16,q17,[x2]
        ldp     q18,q19,[x2,#32]
        ldp     q20,q21,[x2,#64]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q19`

```
        ldp     q16,q17,[x2]
        ldp     q18,q19,[x2,#32]
        ldp     q20,q21,[x2,#64]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q20`

```
        ldp     q18,q19,[x2,#32]
        ldp     q20,q21,[x2,#64]
        ldp     q22,q23,[x2,#96]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q21`

```
        ldp     q18,q19,[x2,#32]
        ldp     q20,q21,[x2,#64]
        ldp     q22,q23,[x2,#96]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q22`

```
        ldp     q20,q21,[x2,#64]
        ldp     q22,q23,[x2,#96]
        ldp     q24,q25,[x2,#128]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q23`

```
        ldp     q20,q21,[x2,#64]
        ldp     q22,q23,[x2,#96]
        ldp     q24,q25,[x2,#128]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q24`

```
        ldp     q22,q23,[x2,#96]
        ldp     q24,q25,[x2,#128]
        ldp     q26,q27,[x2,#160]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q25`

```
        ldp     q22,q23,[x2,#96]
        ldp     q24,q25,[x2,#128]
        ldp     q26,q27,[x2,#160]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q26`

```
        ldp     q24,q25,[x2,#128]
        ldp     q26,q27,[x2,#160]
        ldp     q28,q29,[x2,#192]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q27`

```
        ldp     q24,q25,[x2,#128]
        ldp     q26,q27,[x2,#160]
        ldp     q28,q29,[x2,#192]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q28`

```
        ldp     q26,q27,[x2,#160]
        ldp     q28,q29,[x2,#192]
        ldp     q30,q31,[x2,#224]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q29`

```
        ldp     q26,q27,[x2,#160]
        ldp     q28,q29,[x2,#192]
        ldp     q30,q31,[x2,#224]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q30`

```
        ldp     q28,q29,[x2,#192]
        ldp     q30,q31,[x2,#224]

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `q31`

```
        ldp     q28,q29,[x2,#192]
        ldp     q30,q31,[x2,#224]

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `reload`

```
        tst     w6,0xFF                     // ZeroMode?
        mov     x13,x3                      // reload CountK
        ldr     q6,[x1,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `remaining`

```
        add     x0,x0,4                     // advance vector A by 1 element
        sub     x13,x13,#1                  // decrement K remaining
    ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `ret`

```
.LSgemvN.ExitKernel:
        ret

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## S

### `SGEMV`

```
    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `SgemvKernelNeon`

```

    SgemvKernelNeon.s

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputBy64`

```
        add     x1,x1,x5,lsl #2             // compute next matrix B row address
        cbz     x13,.LSgemvN.StoreOutputBy64
        ldr     q4,[x1] ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputPartial1`

```
.LSgemvN.StoreOutputPartial32:
        tbz     x4,#5,.LSgemvN.StoreOutputPartial16
        stp     q16,q17,[x2],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputPartial16`

```
.LSgemvN.StoreOutputPartial32:
        tbz     x4,#5,.LSgemvN.StoreOutputPartial16
        stp     q16,q17,[x2],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputPartial2`

```
.LSgemvN.StoreOutputPartial4:
        tbz     x4,#2,.LSgemvN.StoreOutputPartial2
        str     q30,[x2],#16
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputPartial32`

```

.LSgemvN.StoreOutputPartial32:
        tbz     x4,#5,.LSgemvN.StoreOutputPartial16
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputPartial4`

```
.LSgemvN.StoreOutputPartial8:
        tbz     x4,#3,.LSgemvN.StoreOutputPartial4
        stp     q28,q29,[x2],#32
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `StoreOutputPartial8`

```
.LSgemvN.StoreOutputPartial16:
        tbz     x4,#4,.LSgemvN.StoreOutputPartial8
        stp     q24,q25,[x2],#64
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `special`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `stp`

```
.LSgemvN.StoreOutputBy64:
        stp     q16,q17,[x2]
        fmla    v29.4s,v5.4s,v0.4s          // finish computing tail vectors
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `sub`

```
        add     x0,x0,4                     // advance vector A by 1 element
        sub     x13,x13,#1                  // decrement K remaining
    ...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `subtract`

```
        stp     q22,q23,[x2,#96]
        sub     x4,x4,#64                   // subtract 64 columns
        stp     q24,q25,[x2,#128]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## T

### `The`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `tail`

```
        stp     q16,q17,[x2]
        fmla    v29.4s,v5.4s,v0.4s          // finish computing tail vectors
        stp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `tbz`

```
        mov     x15,x2
        tbz     x4,#5,.LSgemvN.LoadOutputPartial16
        ldp     q16,q17,[x15],#128
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `time`

```
//
// Process 64 columns at a time in a loop.
//
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `trailing`

```
        movi    v30.4s,#0
        movi    v31.4s,#0                   // trailing float[2]
        movi    v1.4s,#0                    // trailing flo...
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `transposed`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `true`

```

    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `tst`

```
        ldr     q5,[x1,#16]
        tst     w6,0xFF                     // ZeroMode?
        mov     x13,x3                      // reload CountK
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v16`

```
        beq     .LSgemvN.LoadOutputBy64
        movi    v16.4s,#0
        movi    v17.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v17`

```
        movi    v16.4s,#0
        movi    v17.4s,#0
        movi    v18.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v18`

```
        movi    v17.4s,#0
        movi    v18.4s,#0
        movi    v19.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v19`

```
        movi    v18.4s,#0
        movi    v19.4s,#0
        movi    v20.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v20`

```
        movi    v19.4s,#0
        movi    v20.4s,#0
        movi    v21.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v21`

```
        movi    v20.4s,#0
        movi    v21.4s,#0
        movi    v22.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v22`

```
        movi    v21.4s,#0
        movi    v22.4s,#0
        movi    v23.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v23`

```
        movi    v22.4s,#0
        movi    v23.4s,#0
        movi    v24.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v24`

```
        movi    v23.4s,#0
        movi    v24.4s,#0
        movi    v25.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v25`

```
        movi    v24.4s,#0
        movi    v25.4s,#0
        movi    v26.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v26`

```
        movi    v25.4s,#0
        movi    v26.4s,#0
        movi    v27.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v27`

```
        movi    v26.4s,#0
        movi    v27.4s,#0
        movi    v28.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v28`

```
        movi    v27.4s,#0
        movi    v28.4s,#0
        movi    v29.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v29`

```
        movi    v28.4s,#0
        movi    v29.4s,#0
        movi    v30.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v30`

```
        movi    v29.4s,#0
        movi    v30.4s,#0
        movi    v31.4s,#0
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `v31`

```
        movi    v30.4s,#0
        movi    v31.4s,#0
        b       .LSgemvN.MultiplyAccumulateBy64
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `vector`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `vectors`

```
        stp     q16,q17,[x2]
        fmla    v29.4s,v5.4s,v0.4s          // finish computing tail vectors
        stp     q18,q19,[x2,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## X

### `x13`

```
        tst     w6,0xFF                     // ZeroMode?
        mov     x13,x3                      // reload CountK
        ldr     q6,[x1,#32]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `x14`

```
        blo     .LSgemvN.ProcessRemainingCountN
        mov     x14,x0                      // preserve vector A

```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `x15`

```
        ldr     q4,[x1]
        add     x15,x1,#256                 // compute next matrix B
        ldr     q5,[x1,#16]
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


## Z

### `ZeroMode`

```

    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)

### `zero`

```

    ZeroMode (x6) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelNeon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
