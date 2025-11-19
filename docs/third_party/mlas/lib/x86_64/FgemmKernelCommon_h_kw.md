# Keywords Index: FgemmKernelCommon.h

**Source:** `third_party/mlas/lib/x86_64/FgemmKernelCommon.h`
**Total Keywords:** 136

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `AdvanceMatrixAPlusRows`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `above`

```
.LProcessRemainingBlocks\@:
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `accumulators`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `add`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `add_immed`

```
        \ComputeBlock\() \RowCount\(), 2*32, .LFgemmElementSize*1, 64*4
        add_immed rsi,2*2*32                # advance matrix B by 128 bytes
  ...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `address`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `advance`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `advanced`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `also`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## B

### `block`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `bytes`

```
        \ComputeBlock\() \RowCount\(), 2*32, .LFgemmElementSize*1, 64*4
        add_immed rsi,2*2*32                # advance matrix B by 128 bytes
  ...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## C

### `ComputeBlock`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `ComputeBlockLoop`

```

        .macro ComputeBlockLoop ComputeBlock, RowCount, AdvanceMatrixAPlusRows

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `CountK`

```

        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `columns`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `correct`

```
.LProcessRemainingBlocks\@:
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## D

### `DGEMM`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Define`

```
//
// Define the number of elements per vector register.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `data`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `dec`

```
.endif
        dec     rbp
        jne     .LComputeBlockBy1Loop\@
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `define`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## E

### `element`

```
//
// Define the number of elements per vector register.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `elements`

```
//
// Define the number of elements per vector register.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `endif`

```
        add     r14,4*.LFgemmElementSize
.endif
.endif
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `endm`

```
#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `equ`

```

        .equ    .LFgemmKernelFrame_SavedR12, -32
        .equ    .LFgemmKernelFrame_SavedR13, -24
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## F

### `FGEMM_TYPED_INSTRUCTION`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `FgemmKernelCommon`

```

    FgemmKernelCommon.h

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `floating`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `frame`

```
//
// Stack frame layout for the floating point kernels.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `from`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## G

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `instruction`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `into`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `iterate`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## J

### `jae`

```
        sub     rbp,4
        jae     .LComputeBlockBy4Loop\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `jne`

```
        dec     rbp
        jne     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `kernels`

```
//
// Stack frame layout for the floating point kernels.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## L

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        \ComputeBlock\() \RowCount\(), 0, 0
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        \ComputeBlock\() \RowCount\(), 0, .LFgemmElementSize*0, 64*4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmElementSize`

```

        .equ    .LFgemmXmmElementCount, 16 / .LFgemmElementSize
        .equ    .LFgemmYmmElementCount, 32 / .LFgemmElementSize
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_ReturnAddress`

```
        .equ    .LFgemmKernelFrame_SavedRbp, 16
        .equ    .LFgemmKernelFrame_ReturnAddress, 24
        .equ    .LFgemmKernelFrame_lda, 32
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR12`

```

        .equ    .LFgemmKernelFrame_SavedR12, -32
        .equ    .LFgemmKernelFrame_SavedR13, -24
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR13`

```
        .equ    .LFgemmKernelFrame_SavedR12, -32
        .equ    .LFgemmKernelFrame_SavedR13, -24
        .equ    .LFgemmKernelFrame_SavedR14, -16
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR14`

```
        .equ    .LFgemmKernelFrame_SavedR13, -24
        .equ    .LFgemmKernelFrame_SavedR14, -16
        .equ    .LFgemmKernelFrame_alpha, -8
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR15`

```
        .equ    .LFgemmKernelFrame_alpha, -8
        .equ    .LFgemmKernelFrame_SavedR15, 0
        .equ    .LFgemmKernelFrame_SavedRbx, 8
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_SavedRbp`

```
        .equ    .LFgemmKernelFrame_SavedRbx, 8
        .equ    .LFgemmKernelFrame_SavedRbp, 16
        .equ    .LFgemmKernelFrame_ReturnAddress, 24
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_SavedRbx`

```
        .equ    .LFgemmKernelFrame_SavedR15, 0
        .equ    .LFgemmKernelFrame_SavedRbx, 8
        .equ    .LFgemmKernelFrame_SavedRbp, 16
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_ZeroMode`

```
        .equ    .LFgemmKernelFrame_ldc, 40
        .equ    .LFgemmKernelFrame_ZeroMode, 48

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_alpha`

```
        .equ    .LFgemmKernelFrame_SavedR14, -16
        .equ    .LFgemmKernelFrame_alpha, -8
        .equ    .LFgemmKernelFrame_SavedR15, 0
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_lda`

```
        .equ    .LFgemmKernelFrame_ReturnAddress, 24
        .equ    .LFgemmKernelFrame_lda, 32
        .equ    .LFgemmKernelFrame_ldc, 40
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmKernelFrame_ldc`

```
        .equ    .LFgemmKernelFrame_lda, 32
        .equ    .LFgemmKernelFrame_ldc, 40
        .equ    .LFgemmKernelFrame_ZeroMode, 48
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmXmmElementCount`

```

        .equ    .LFgemmXmmElementCount, 16 / .LFgemmElementSize
        .equ    .LFgemmYmmElementCount, 32 / .LFgemmElementSize
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmYmmElementCount`

```
        .equ    .LFgemmXmmElementCount, 16 / .LFgemmElementSize
        .equ    .LFgemmYmmElementCount, 32 / .LFgemmElementSize
        .equ    .LFgem...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmZmmElementCount`

```
        .equ    .LFgemmYmmElementCount, 32 / .LFgemmElementSize
        .equ    .LFgemmZmmElementCount, 64 / .LFgemmElementSize

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LOutputBlock`

```
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutputBlock\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LProcessRemainingBlocks`

```
        sub     rbp,4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `layout`

```
//
// Stack frame layout for the floating point kernels.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `loop`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `matrix`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `mov`

```

        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `multiply`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `non`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `number`

```
//
// Define the number of elements per vector register.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## O

### `Operand`

```
#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `over`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## P

### `part`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `per`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `plus`

```

    rbx - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `point`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `pointer`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## R

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `r13`

```
.if \RowCount\() == 12
        add     r13,4*.LFgemmElementSize
        add     r14,4*.LFgemmElementSize
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `r14`

```
        add     r13,4*.LFgemmElementSize
        add     r14,4*.LFgemmElementSize
.endif
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rbp`

```

        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rbx`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rcx`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rdi`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `register`

```
//
// Define the number of elements per vector register.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `reload`

```

        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## S

### `SGEMM`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Stack`

```
//
// Stack frame layout for the floating point kernels.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Supplies`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `should`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `single`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `sub`

```
        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
        jb      .LProcessRemainingBlocks\@
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `subtract`

```
.LProcessRemainingBlocks\@:
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Typed`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `template`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `typed`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## U

### `Untyped`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## V

### `value`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `vararg`

```
#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `vector`

```
//
// Define the number of elements per vector register.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## Y

### `ymm15`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `ymm4`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## Z

### `zero`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
