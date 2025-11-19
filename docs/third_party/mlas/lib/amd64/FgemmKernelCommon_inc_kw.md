# Keywords Index: FgemmKernelCommon.inc

**Source:** `third_party/mlas/lib/amd64/FgemmKernelCommon.inc`
**Total Keywords:** 219

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `AdvanceMatrixAPlusRows`

```
;
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Alpha`

```
        ldc QWORD ?
        Alpha QWORD ?
        ZeroMode QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Avx512F`

```
        alloc_stack (FgemmKernelFrame.SavedR15)
IFIDNI <Isa>, <Avx512F>
        save_reg r12,FgemmKernelFrame.SavedR12
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `above`

```
ProcessRemainingBlocks:
        add     rdi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `access`

```
;
;   RowCount - Supplies the number of rows to access from matrix A.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `accumulators`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `add`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `add_immed`

```
        ComputeBlock RowCount, 2*32, FgemmElementSize*1, 64*4
        add_immed rdx,2*2*32                ; advance matrix B by 128 bytes
        Comp...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `address`

```
;
;   rsi - Stores the address of the matrix A data.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `advance`

```
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `advanced`

```
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `alloc_stack`

```
        push_reg r15
        alloc_stack (FgemmKernelFrame.SavedR15)
IFIDNI <Isa>, <Avx512F>
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `also`

```
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `are`

```
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `argument`

```
;
;   rbp - Stores the CountN argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `available`

```
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `BYTE`

```
        mov     r11,FgemmKernelFrame.CountM[rsp]
        movzx   r15,BYTE PTR FgemmKernelFrame.ZeroMode[rsp]

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `block`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `bytes`

```
;
;   rax - Stores the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## C

### `ComputeBlock`

```
;
;   ComputeBlock - Supplies the macro to compute a single block.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ComputeBlockBy1Loop`

```
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
        LOCAL   OutputBlock
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ComputeBlockBy4Loop`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ComputeBlockLoop`

```

ComputeBlockLoop MACRO ComputeBlock, RowCount, AdvanceMatrixAPlusRows

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `CountK`

```

        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `CountM`

```
        PreviousP4Home QWORD ?
        CountM QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `CountN`

```
        CountM QWORD ?
        CountN QWORD ?
        lda QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `code`

```
;
;   This macro implements the common prologue code for the SGEMM and DGEMM
;   kernels.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `columns`

```
;
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `convert`

```
        mov     rax,FgemmKernelFrame.ldc[rsp]
        shl     rax,FgemmElementShift       ; convert ldc to bytes
        mov     r10,FgemmKernelFrame....
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `correct`

```
ProcessRemainingBlocks:
        add     rdi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## D

### `DGEMM`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Define`

```
;
; Define the number of elements per vector register.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `data`

```
;
;   rsi - Stores the address of the matrix A data.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `dec`

```
ENDIF
        dec     rdi
        jne     ComputeBlockBy1Loop
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## E

### `ENDIF`

```
        save_reg r14,FgemmKernelFrame.SavedR14
ENDIF
        save_xmm128 xmm6,FgemmKernelFrame.SavedXmm6
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ENDS`

```

FgemmKernelFrame ENDS

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `EQU`

```

FgemmXmmElementCount    EQU     (16 / FgemmElementSize)
FgemmYmmElementCount    EQU     (32 / FgemmElementSize)
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `eax`

```

        mov     eax,r11d
        movaps  xmm6,FgemmKernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `element`

```
;
; Define the number of elements per vector register.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `elements`

```
;
; Define the number of elements per vector register.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `epilogue`

```
;
;   This macro implements the common epilogue code for the SGEMM and DGEMM
;   kernels.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## F

### `FgemmElementShift`

```
        mov     rax,FgemmKernelFrame.ldc[rsp]
        shl     rax,FgemmElementShift       ; convert ldc to bytes
        mov     r10,FgemmKernelFrame....
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmElementSize`

```

FgemmXmmElementCount    EQU     (16 / FgemmElementSize)
FgemmYmmElementCount    EQU     (32 / FgemmElementSize)
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmKernelCommon`

```
;
;   FgemmKernelCommon.inc
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmKernelEntry`

```

FgemmKernelEntry MACRO Isa

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmKernelExit`

```

FgemmKernelExit MACRO Isa

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmKernelFrame`

```

FgemmKernelFrame STRUCT

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmXmmElementCount`

```

FgemmXmmElementCount    EQU     (16 / FgemmElementSize)
FgemmYmmElementCount    EQU     (32 / FgemmElementSize)
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmYmmElementCount`

```
FgemmXmmElementCount    EQU     (16 / FgemmElementSize)
FgemmYmmElementCount    EQU     (32 / FgemmElementSize)
FgemmZmmElementCount    EQU     (64 / ...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `FgemmZmmElementCount`

```
FgemmYmmElementCount    EQU     (32 / FgemmElementSize)
FgemmZmmElementCount    EQU     (64 / FgemmElementSize)

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `floating`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `frame`

```
;
; Stack frame layout for the floating point kernels.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `from`

```
;
;   rax - Stores the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## G

### `generates`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## H

### `handled`

```
;
;   r11d - Stores the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## I

### `IFDIFI`

```

IFDIFI <Isa>, <Sse>
        vzeroall
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `IFIDNI`

```
        alloc_stack (FgemmKernelFrame.SavedR15)
IFIDNI <Isa>, <Avx512F>
        save_reg r12,FgemmKernelFrame.SavedR12
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `implements`

```
;
;   This macro implements the common prologue code for the SGEMM and DGEMM
;   kernels.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `inc`

```
;
;   FgemmKernelCommon.inc
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `instruction`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `into`

```
;
;   rbx - Supplies the address into the matrix A data plus N rows.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `iterate`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## J

### `jae`

```
        sub     rdi,4
        jae     ComputeBlockBy4Loop

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `jne`

```
        dec     rdi
        jne     ComputeBlockBy1Loop

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## K

### `kernel`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `kernels`

```
;
; Stack frame layout for the floating point kernels.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `layout`

```
;
; Stack frame layout for the floating point kernels.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `lda`

```
        CountN QWORD ?
        lda QWORD ?
        ldc QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ldc`

```
        lda QWORD ?
        ldc QWORD ?
        Alpha QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `length`

```
;
;   rax - Stores the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `loop`

```
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## M

### `MACRO`

```

FgemmKernelEntry MACRO Isa

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `matrix`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `mov`

```
ENDIF
        mov     rsi,rcx
        mov     rbp,FgemmKernelFrame.CountN[rsp]
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `movaps`

```
        mov     eax,r11d
        movaps  xmm6,FgemmKernelFrame.SavedXmm6[rsp]
        movaps  xmm7,FgemmKernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `movzx`

```
        mov     r11,FgemmKernelFrame.CountM[rsp]
        movzx   r15,BYTE PTR FgemmKernelFrame.ZeroMode[rsp]

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `multiply`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `non`

```
;
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `number`

```
;
; Define the number of elements per vector register.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## O

### `OWORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `OutputBlock`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   OutputBlock

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `operation`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `over`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## P

### `PTR`

```
        mov     r11,FgemmKernelFrame.CountM[rsp]
        movzx   r15,BYTE PTR FgemmKernelFrame.ZeroMode[rsp]

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Padding`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Previous`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountM QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ProcessRemainingBlocks`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `part`

```
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `per`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `plus`

```
;
;   rbx - Supplies the address into the matrix A data plus N rows.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `point`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `pointer`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `pop`

```

        pop     r15
        pop     rdi
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `prologue`

```
;
;   This macro implements the common prologue code for the SGEMM and DGEMM
;   kernels.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## Q

### `QWORD`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## R

### `Registers`

```
;
; Return Registers:
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to access from matrix A.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r10`

```
;
;   r10 - Stores the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r11`

```
;
;   r11 - Stores the CountM argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r11d`

```
;
;   r11d - Stores the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r12`

```
IFIDNI <Isa>, <Avx512F>
        save_reg r12,FgemmKernelFrame.SavedR12
        save_reg r13,FgemmKernelFrame.SavedR13
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r13`

```
        save_reg r12,FgemmKernelFrame.SavedR12
        save_reg r13,FgemmKernelFrame.SavedR13
        save_reg r14,FgemmKernelFrame.SavedR14
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r14`

```
        save_reg r13,FgemmKernelFrame.SavedR13
        save_reg r14,FgemmKernelFrame.SavedR14
ENDIF
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rax`

```
;
;   rax - Stores the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rbp`

```
;
;   rbp - Stores the CountN argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rbx`

```
;
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rcx`

```
ENDIF
        mov     rsi,rcx
        mov     rbp,FgemmKernelFrame.CountN[rsp]
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rdi`

```
;
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `register`

```
;
; Define the number of elements per vector register.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `registers`

```
;
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `reload`

```

        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ret`

```
        pop     rbp
        ret

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `row`

```
;
;   rax - Stores the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rows`

```
;
;   r11d - Stores the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rsi`

```
;
;   rsi - Stores the address of the matrix A data.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `rsp`

```
        mov     rsi,rcx
        mov     rbp,FgemmKernelFrame.CountN[rsp]
        mov     rax,FgemmKernelFrame.ldc[rsp]
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## S

### `SGEMM`

```
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `STRUCT`

```

FgemmKernelFrame STRUCT

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedR12`

```
        Padding QWORD ?
        SavedR12 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedR13`

```
        SavedR12 QWORD ?
        SavedR13 QWORD ?
        SavedR14 QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedR14`

```
        SavedR13 QWORD ?
        SavedR14 QWORD ?
        SavedR15 QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedR15`

```
        SavedR14 QWORD ?
        SavedR15 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedRdi`

```
        SavedR15 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm11`

```
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm12`

```
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm13`

```
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm14`

```
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm15`

```
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm6`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Sse`

```

IFDIFI <Isa>, <Sse>
        vzeroall
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Stack`

```
;
; Stack frame layout for the floating point kernels.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Stores`

```
;
;   rax - Stores the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `Supplies`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `save_reg`

```
IFIDNI <Isa>, <Avx512F>
        save_reg r12,FgemmKernelFrame.SavedR12
        save_reg r13,FgemmKernelFrame.SavedR13
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `save_xmm128`

```
ENDIF
        save_xmm128 xmm6,FgemmKernelFrame.SavedXmm6
        save_xmm128 xmm7,FgemmKernelFrame.SavedXmm7
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `set`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `shl`

```
        mov     rax,FgemmKernelFrame.ldc[rsp]
        shl     rax,FgemmElementShift       ; convert ldc to bytes
        mov     r10,FgemmKernelFrame....
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `should`

```
;   AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
;       in rbx should also be advanced as part of the loop.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `single`

```
;
;   ComputeBlock - Supplies the macro to compute a single block.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `stack`

```
;
;   rbp - Stores the CountN argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `stored`

```
;
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `sub`

```
        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
        jb      ProcessRemainingBlocks
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `subtract`

```
ProcessRemainingBlocks:
        add     rdi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## T

### `This`

```
;
;   This module contains common kernel macros and structures for the floating
;   point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `temporaries`

```
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `times`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## V

### `value`

```
;
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `values`

```
;
;   rbx, rsi, rdi - Previous values stored on the stack and the registers
;       are available as temporaries.
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `vector`

```
;
; Define the number of elements per vector register.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `vzeroall`

```
IFDIFI <Isa>, <Sse>
        vzeroall
ENDIF
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## X

### `xmm10`

```
        save_xmm128 xmm9,FgemmKernelFrame.SavedXmm9
        save_xmm128 xmm10,FgemmKernelFrame.SavedXmm10
        save_xmm128 xmm11,FgemmKernelFrame.S...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,FgemmKernelFrame.SavedXmm10
        save_xmm128 xmm11,FgemmKernelFrame.SavedXmm11
        save_xmm128 xmm12,FgemmKernelFrame...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm12`

```
ENDIF
        save_xmm128 xmm6,FgemmKernelFrame.SavedXmm6
        save_xmm128 xmm7,FgemmKernelFrame.SavedXmm7
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,FgemmKernelFrame.SavedXmm12
        save_xmm128 xmm13,FgemmKernelFrame.SavedXmm13
        save_xmm128 xmm14,FgemmKernelFrame...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,FgemmKernelFrame.SavedXmm13
        save_xmm128 xmm14,FgemmKernelFrame.SavedXmm14
        save_xmm128 xmm15,FgemmKernelFrame...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,FgemmKernelFrame.SavedXmm14
        save_xmm128 xmm15,FgemmKernelFrame.SavedXmm15

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm6`

```
ENDIF
        save_xmm128 xmm6,FgemmKernelFrame.SavedXmm6
        save_xmm128 xmm7,FgemmKernelFrame.SavedXmm7
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,FgemmKernelFrame.SavedXmm6
        save_xmm128 xmm7,FgemmKernelFrame.SavedXmm7
        save_xmm128 xmm8,FgemmKernelFrame.Save...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,FgemmKernelFrame.SavedXmm7
        save_xmm128 xmm8,FgemmKernelFrame.SavedXmm8
        save_xmm128 xmm9,FgemmKernelFrame.Save...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,FgemmKernelFrame.SavedXmm8
        save_xmm128 xmm9,FgemmKernelFrame.SavedXmm9
        save_xmm128 xmm10,FgemmKernelFrame.Sav...
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## Y

### `ymm15`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `ymm4`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


## Z

### `ZeroMode`

```
        Alpha QWORD ?
        ZeroMode QWORD ?

```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)

### `zero`

```
IFDIFI <Isa>, <Sse>
        vzeroall
ENDIF
```

[↑ Back to docs](FgemmKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
