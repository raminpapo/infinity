# Keywords Index: SgemmKernelSse2.asm

**Source:** `third_party/mlas/lib/amd64/SgemmKernelSse2.asm`
**Total Keywords:** 197

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `AccumulateAndStoreBlock`

```
        jb      OutputPartial16xNBlock
        AccumulateAndStoreBlock RowCount, 4
        add     r8,16*4                     ; advance matrix C by 1...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Alpha`

```
Output16xNBlock:
        movss   xmm2,DWORD PTR FgemmKernelFrame.Alpha[rsp]
        shufps  xmm2,xmm2,0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `above`

```
ProcessRemaining16xNBlocks:
        add     rdi,4                       ; correct for over-subtract above
        jz      Output16xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `accumulators`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `add`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `addps`

```
        mulps   xmm5,xmm2
        addps   xmm8,xmm4
        addps   xmm9,xmm5
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `address`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `addss`

```
        jnz     SkipAccumulateOutput1xN
        EmitIfCountGE RowCount, 1, <addss xmm8,DWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, <addss xmm12...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `advance`

```
        ComputeBlockSseBy16 RowCount, 16*4, 055h
        sub     rdx,-32*4                   ; advance matrix B by 32 columns
        ComputeBlockSseB...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `alpha`

```
        EmitIfCountGE RowCount, 1, <mulps xmm8,xmm2>
                                            ; multiply by alpha
        EmitIfCountGE RowCount, 1...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `argument`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `asm`

```
;
;   SgemmKernelSse2.asm
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## B

### `blank`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `block`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `bytes`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## C

### `Compute16xNBlockBy1Loop`

```
        LOCAL   ProcessRemaining16xNBlocks
        LOCAL   Compute16xNBlockBy1Loop
        LOCAL   Output16xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Compute16xNBlockBy4Loop`

```
        LOCAL   ProcessNextColumnLoop16xN
        LOCAL   Compute16xNBlockBy4Loop
        LOCAL   ProcessRemaining16xNBlocks
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy16`

```

ComputeBlockSseBy16 MACRO RowCount, VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `CountK`

```
        EmitIfCountGE RowCount, 2, <xorps xmm15,xmm15>
        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `check`

```
        AccumulateAndStoreBlock RowCount, 3
        and     ebp,3                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `cmp`

```
        add     rbp,16                      ; correct for over-subtract above
        cmp     ebp,4
        jb      OutputPartialLessThan4xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `code`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `column`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `columns`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `compute`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `correct`

```
ProcessRemaining16xNBlocks:
        add     rdi,4                       ; correct for over-subtract above
        jz      Output16xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `count`

```
        AccumulateAndStoreBlock RowCount, 3
        and     ebp,3                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## D

### `DWORD`

```
Compute16xNBlockBy1Loop:
        EmitIfCountGE RowCount, 1, <movss xmm0,DWORD PTR [rcx]>
        EmitIfCountGE RowCount, 2, <movss xmm1,DWORD PTR [rcx...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `data`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `dec`

```
        add     rcx,4                       ; advance matrix A by 1 column
        dec     rdi
        jne     Compute16xNBlockBy1Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `down`

```
        EmitIfCountGE RowCount, 1, <movaps xmm8,xmm11>
                                            ; shift remaining elements down
        EmitIfCount...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## E

### `END`

```
        movaps  xmm7,xmm5
ENDIF
        mulps   xmm4,xmm2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ENDIF`

```
        movaps  xmm7,xmm5
ENDIF
        mulps   xmm4,xmm2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `EmitIfCountGE`

```
ProcessNextColumnLoop16xN:
        EmitIfCountGE RowCount, 1, <xorps xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <xorps xmm9,xmm9>
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ExitKernel`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ebp`

```
        add     rbp,16                      ; correct for over-subtract above
        cmp     ebp,4
        jb      OutputPartialLessThan4xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `element`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `extract`

```
;
;   Shuffle - Supplies the shuffle mask to extract the element from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## F

### `Fallthrough`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `FgemmKernelFrame`

```
Output16xNBlock:
        movss   xmm2,DWORD PTR FgemmKernelFrame.Alpha[rsp]
        shufps  xmm2,xmm2,0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `FgemmKernelSse2Common`

```
INCLUDE SgemmKernelCommon.inc
INCLUDE FgemmKernelSse2Common.inc
        .list
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `FgemmKernelSse2Function`

```

FgemmKernelSse2Function Float

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Float`

```

FgemmKernelSse2Function Float

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `fall`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `four`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `frame`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `from`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## G

### `GEMM`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Generate`

```
;
; Generate the GEMM kernel.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `generates`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## I

### `IFB`

```
        EmitIfCountGE RowCount, 2, <movss DWORD PTR [r8+rax],xmm12>
IFB <Fallthrough>
        jmp     ExitKernel
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `into`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `iterate`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## J

### `jae`

```
        sub     rdi,4
        jae     Compute16xNBlockBy4Loop

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jmp`

```
        jnz     ProcessNextColumnLoop16xN
        jmp     ExitKernel

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jne`

```
        dec     rdi
        jne     Compute16xNBlockBy1Loop

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jnz`

```
        test    rbp,rbp
        jnz     ProcessNextColumnLoop16xN
        jmp     ExitKernel
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessNextColumnLoop16xN
        LOCAL   Compute16xNBlockBy4Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `label`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `length`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `loaded`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## M

### `MACRO`

```

ComputeBlockSseBy16 MACRO RowCount, VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `mask`

```
;
;   Shuffle - Supplies the shuffle mask to extract the element from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `may`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `mov`

```

        movaps  xmm4,XMMWORD PTR [rdx+VectorOffset]
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movaps`

```

        movaps  xmm4,XMMWORD PTR [rdx+VectorOffset]
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movhlps`

```
        jz      ExitKernel
        EmitIfCountGE RowCount, 1, <movhlps xmm8,xmm8>
                                            ; shift third element do...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movsd`

```
        jnz     SkipAccumulateOutput2xN
        EmitIfCountGE RowCount, 1, <movsd xmm0,QWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, <movsd xmm1,...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movss`

```
Compute16xNBlockBy1Loop:
        EmitIfCountGE RowCount, 1, <movss xmm0,DWORD PTR [rcx]>
        EmitIfCountGE RowCount, 2, <movss xmm1,DWORD PTR [rcx...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movups`

```
Compute16xNBlockBy4Loop:
        EmitIfCountGE RowCount, 1, <movups xmm0,XMMWORD PTR [rcx]>
        EmitIfCountGE RowCount, 2, <movups xmm1,XMMWORD PT...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `mulps`

```
ENDIF
        mulps   xmm4,xmm2
        mulps   xmm5,xmm2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiplication`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `non`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## O

### `Output`

```
        LOCAL   Compute16xNBlockBy1Loop
        LOCAL   Output16xNBlock
        LOCAL   OutputPartial16xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Output16xNBlock`

```
        LOCAL   Compute16xNBlockBy1Loop
        LOCAL   Output16xNBlock
        LOCAL   OutputPartial16xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputPartial16xNBlock`

```
        LOCAL   Output16xNBlock
        LOCAL   OutputPartial16xNBlock
        LOCAL   OutputPartialLessThan12xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputPartial1xNBlock`

```
        LOCAL   SkipAccumulateOutput2xN
        LOCAL   OutputPartial1xNBlock
        LOCAL   SkipAccumulateOutput1xN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputPartialLessThan12xNBlock`

```
        LOCAL   OutputPartial16xNBlock
        LOCAL   OutputPartialLessThan12xNBlock
        LOCAL   OutputPartialLessThan8xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputPartialLessThan4xNBlock`

```
        LOCAL   OutputPartialLessThan8xNBlock
        LOCAL   OutputPartialLessThan4xNBlock
        LOCAL   SkipAccumulateOutput2xN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputPartialLessThan8xNBlock`

```
        LOCAL   OutputPartialLessThan12xNBlock
        LOCAL   OutputPartialLessThan8xNBlock
        LOCAL   OutputPartialLessThan4xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `odd`

```
        EmitIfCountGE RowCount, 2, <movsd QWORD PTR [r8+rax],xmm12>
        test    ebp,1                       ; check if remaining count is odd
    ...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `one`

```
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `output`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `over`

```
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## P

### `PTR`

```

        movaps  xmm4,XMMWORD PTR [rdx+VectorOffset]
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessNextColumnLoop16xN`

```

        LOCAL   ProcessNextColumnLoop16xN
        LOCAL   Compute16xNBlockBy4Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessRemaining16xNBlocks`

```
        LOCAL   Compute16xNBlockBy4Loop
        LOCAL   ProcessRemaining16xNBlocks
        LOCAL   Compute16xNBlockBy1Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `partial`

```
;
; Output a partial 16xN block to the matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `plus`

```
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `pshufd`

```
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
        pshufd  xmm2,xmm0,Shuffle
IF RowCount EQ 2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## Q

### `QWORD`

```
        jnz     SkipAccumulateOutput2xN
        EmitIfCountGE RowCount, 1, <movsd xmm0,QWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, <movsd xmm1,...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## R

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `r10`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `r15b`

```
        jz      OutputPartial1xNBlock
        test    r15b,r15b                   ; ZeroMode?
        jnz     SkipAccumulateOutput2xN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rax`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rdi`

```
        EmitIfCountGE RowCount, 2, <xorps xmm15,xmm15>
        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `reload`

```
        EmitIfCountGE RowCount, 2, <xorps xmm15,xmm15>
        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `remaining`

```
        AccumulateAndStoreBlock RowCount, 3
        and     ebp,3                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `row`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `rsp`

```
Output16xNBlock:
        movss   xmm2,DWORD PTR FgemmKernelFrame.Alpha[rsp]
        shufps  xmm2,xmm2,0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SgemmKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
INCLUDE FgemmKernelSse2Common.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SgemmKernelSse2`

```
;
;   SgemmKernelSse2.asm
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Shuffle`

```
;
;   Shuffle - Supplies the shuffle mask to extract the element from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateOutput1xN`

```
        LOCAL   OutputPartial1xNBlock
        LOCAL   SkipAccumulateOutput1xN

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateOutput2xN`

```
        LOCAL   OutputPartialLessThan4xNBlock
        LOCAL   SkipAccumulateOutput2xN
        LOCAL   OutputPartial1xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Stores`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `set`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `shift`

```
        EmitIfCountGE RowCount, 1, <movaps xmm8,xmm11>
                                            ; shift remaining elements down
        EmitIfCount...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `shuffle`

```
;
;   Shuffle - Supplies the shuffle mask to extract the element from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `shufps`

```
        movss   xmm2,DWORD PTR FgemmKernelFrame.Alpha[rsp]
        shufps  xmm2,xmm2,0
        EmitIfCountGE RowCount, 1, <mulps xmm8,xmm2>
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `small`

```
        AccumulateAndStoreBlock RowCount, 3
        and     ebp,3                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `stack`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `sub`

```
        mov     rdi,r9                      ; reload CountK
        sub     rdi,4
        jb      ProcessRemaining16xNBlocks
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `subtract`

```
ProcessRemaining16xNBlocks:
        add     rdi,4                       ; correct for over-subtract above
        jz      Output16xNBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `test`

```
        mov     rcx,rsi                     ; reload matrix A
        test    rbp,rbp
        jnz     ProcessNextColumnLoop16xN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `third`

```
        EmitIfCountGE RowCount, 1, <movhlps xmm8,xmm8>
                                            ; shift third element down
        EmitIfCountGE Ro...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `through`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## V

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `value`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## X

### `XMMWORD`

```

        movaps  xmm4,XMMWORD PTR [rdx+VectorOffset]
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm0`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm1`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm10`

```
        mulps   xmm5,xmm2
        addps   xmm10,xmm4
        addps   xmm11,xmm5
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm11`

```
        addps   xmm10,xmm4
        addps   xmm11,xmm5
IF RowCount EQ 2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm12`

```
        mulps   xmm7,xmm3
        addps   xmm12,xmm6
        addps   xmm13,xmm7
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm13`

```
        addps   xmm12,xmm6
        addps   xmm13,xmm7
ENDIF
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm14`

```
        mulps   xmm7,xmm3
        addps   xmm14,xmm6
        addps   xmm15,xmm7
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm15`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm2`

```
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
        pshufd  xmm2,xmm0,Shuffle
IF RowCount EQ 2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm3`

```
IF RowCount EQ 2
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm6,xmm4
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm4`

```

        movaps  xmm4,XMMWORD PTR [rdx+VectorOffset]
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm5`

```
        movaps  xmm4,XMMWORD PTR [rdx+VectorOffset]
        movaps  xmm5,XMMWORD PTR [rdx+VectorOffset+16]
        pshufd  xmm2,xmm0,Shuffle
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm6`

```
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm6,xmm4
        movaps  xmm7,xmm5
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm7`

```
        movaps  xmm6,xmm4
        movaps  xmm7,xmm5
ENDIF
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm8`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm9`

```
        addps   xmm8,xmm4
        addps   xmm9,xmm5
IF RowCount EQ 2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xorps`

```
ProcessNextColumnLoop16xN:
        EmitIfCountGE RowCount, 1, <xorps xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <xorps xmm9,xmm9>
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## Z

### `ZeroMode`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
