# Keywords Index: SgemmKernelSse2.asm

**Source:** `third_party/mlas/lib/i386/SgemmKernelSse2.asm`
**Total Keywords:** 236

---


## A

### `ASSUME`

```

        ASSUME  DS:FLAT,ES:FLAT,SS:NOTHING,FS:NOTHING,GS:NOTHING

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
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
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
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
ProcessRemainingBlocks:
        add     edi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `accumulated`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `accumulators`

```
;
;   xmm4-xmm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `add`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `addps`

```
        mulps   xmm0,xmm3
        addps   xmm4,xmm0
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `address`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `addss`

```
        movss   xmm0,DWORD PTR [esi]
        addss   xmm7,xmm0

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `advance`

```
        ComputeBlockSseBy&RowCount 16*4,055h
        sub     edx,-32*4                   ; advance matrix B by 32 columns
        ComputeBlockSseBy&Ro...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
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

### `BYTE`

```
        jb      OutputMasked16x1Block
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateOutput16x1
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `been`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `block`

```
;
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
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
;   ebx - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## C

### `CODE`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlock`

```

ComputeBlockSseBy4 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockBy1Loop`

```
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
        LOCAL   OutputBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockBy4Loop`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy`

```

ComputeBlockSseBy4 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy1`

```

ComputeBlockSseBy1 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy2`

```

ComputeBlockSseBy2 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy3`

```

ComputeBlockSseBy3 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy4`

```

ComputeBlockSseBy4 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseLoop`

```

ComputeBlockSseLoop MACRO RowCount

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
;
;   CountK - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `CountM`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `CountN`

```
;
;   CountN - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `clear`

```
        mov     ecx,ebx                     ; reload matrix A
        xorps   xmm4,xmm4                   ; clear block accumulators
        xorps   x...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `cmp`

```
        mov     ebx,SgemmKernelFrame.MatrixA[esp]
        cmp     ebp,12
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `code`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `column`

```
;
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `columns`

```
;
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `correct`

```
ProcessRemainingBlocks:
        add     edi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## D

### `DWORD`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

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
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `dec`

```
        add     ecx,4                       ; advance matrix A by 1 column
        dec     edi
        jne     ComputeBlockBy1Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `definition`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `dimension`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `down`

```
        jz      ExitKernel
        shufps  xmm7,xmm7,0AAh              ; shuffle third float down
        add     esi,2*4                     ; advanc...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## E

### `END`

```

        ENDM

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ENDS`

```

_TEXT   ENDS

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ExitKernel`

```

ExitKernel:
        mov     eax,1                       ; return 1 row handled
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `eax`

```

        mov     eax,SgemmKernelFrame.CountK[esp]
        mov     ebx,SgemmKernelFrame.MatrixA[esp]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ebp`

```
        mov     ebx,SgemmKernelFrame.MatrixA[esp]
        cmp     ebp,12
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ebx`

```
;
;   ebx - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ecx`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `edi`

```
;
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `edx`

```
;
;   edx - Supplies the address into the matrix B data.
;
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

### `else`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `esi`

```
        jnz     SkipAccumulateOutput16x1
        movups  xmm0,XMMWORD PTR [esi]
        movups  xmm1,XMMWORD PTR [esi+16]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `esp`

```

        mov     eax,SgemmKernelFrame.CountK[esp]
        mov     ebx,SgemmKernelFrame.MatrixA[esp]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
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

### `FLAT`

```

        ASSUME  DS:FLAT,ES:FLAT,SS:NOTHING,FS:NOTHING,GS:NOTHING

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `first`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `float`

```
        jz      ExitKernel
        shufps  xmm7,xmm7,0AAh              ; shuffle third float down
        add     esi,2*4                     ; advanc...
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
;   xmm2 - Supplies up to four elements loaded from matrix A.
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

### `generates`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `has`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## I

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

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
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
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `iterate`

```
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## J

### `jae`

```
        sub     edi,4
        jae     ComputeBlockBy4Loop

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jbe`

```
        cmp     ebp,12
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jmp`

```
        add     esi,8*4                     ; advance matrix C by 8 columns
        jmp     OutputTrailingBlock

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jne`

```
        dec     edi
        jne     ComputeBlockBy1Loop

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `jnz`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateOutput16x1
        movups  xmm0,XMMWORD PTR [esi]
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

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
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

### `lda`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ldc`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `length`

```
;
;   ebx - Supplies the length in bytes of a row from matrix A.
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
;   xmm2 - Supplies up to four elements loaded from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## M

### `MACRO`

```

ComputeBlockSseBy4 MACRO VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `MMWORD`

```
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `MatrixA`

```
        mov     eax,SgemmKernelFrame.CountK[esp]
        mov     ebx,SgemmKernelFrame.MatrixA[esp]
        cmp     ebp,12
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `MlasSgemmCopyPackB`

```
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `MlasSgemmTransposePackB`

```
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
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
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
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

### `matrices`

```
;
; Process 1 row of the matrices.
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

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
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
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movaps`

```
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movsd`

```
        jnz     SkipAccumulateTrailingBlock2Elements
        movsd   xmm0,MMWORD PTR [esi]
        addps   xmm7,xmm0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movss`

```
ComputeBlockBy1Loop:
        movss   xmm1,DWORD PTR [ecx]
        ComputeBlockSseBy&RowCount 0,000h
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `movups`

```
ComputeBlockBy4Loop:
        movups  xmm1,XMMWORD PTR [ecx]
        ComputeBlockSseBy&RowCount 0,000h
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `mulps`

```
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
        addps   xmm4,xmm0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiplication`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiplier`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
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

### `must`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## N

### `NOTHING`

```

        ASSUME  DS:FLAT,ES:FLAT,SS:NOTHING,FS:NOTHING,GS:NOTHING

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Nx1`

```
;
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `next`

```
;
;   ebx - Supplies the number of bytes to the next row of matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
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

### `OutputBlock`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   OutputBlock

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputMasked16x1Block`

```
        sub     ebp,16
        jb      OutputMasked16x1Block
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputTrailingBlock`

```
        add     esi,8*4                     ; advance matrix C by 8 columns
        jmp     OutputTrailingBlock

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputTrailingBlock1Element`

```
        test    ebp,2
        jz      OutputTrailingBlock1Element

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputTrailingBlock2Elements`

```

OutputTrailingBlock2Elements:
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `OutputTrailingBlock4Elements`

```
        test    ebp,3
        jz      OutputTrailingBlock4Elements
        test    ebp,2
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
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
;   This macro multiplies and accumulates for a Nx1 block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `over`

```
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## P

### `PTR`

```
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `PUBLIC`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Process`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessNextColumnLoop16x1`

```

ProcessNextColumnLoop16x1:
        mov     edi,eax                     ; reload CountK
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessRemainingBlocks`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessRemainingCountN`

```
        cmp     ebp,12
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessRemainingCountN12OrLess`

```

ProcessRemainingCountN12OrLess:
        ComputeBlockSseLoop 3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessRemainingCountN4OrLess`

```
        cmp     ebp,4
        jbe     ProcessRemainingCountN4OrLess
        cmp     ebp,8
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `ProcessRemainingCountN8OrLess`

```
        cmp     ebp,8
        jbe     ProcessRemainingCountN8OrLess

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `packed`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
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

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `pshufd`

```

        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `reload`

```
ProcessNextColumnLoop16x1:
        mov     edi,eax                     ; reload CountK
        mov     ecx,ebx                     ; reload matrix A
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `remaining`

```
;
; Process the remaining 1 to 12 columns of the matrices.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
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

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `row`

```
;
;   ebx - Supplies the length in bytes of a row from matrix A.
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


## S

### `SEGMENT`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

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
        .list
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SgemmKernelEntry`

```

        SgemmKernelEntry

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SgemmKernelExit`

```
        mov     eax,1                       ; return 1 row handled
        SgemmKernelExit
        stdRET  _MlasGemmFloatKernelSse
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SgemmKernelFrame`

```

        mov     eax,SgemmKernelFrame.CountK[esp]
        mov     ebx,SgemmKernelFrame.MatrixA[esp]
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

### `SkipAccumulateLeading16x1Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateLeading16x1Block
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateLeadingN12OrLess`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateLeadingN12OrLess
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateLeadingN8OrLess`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateLeadingN8OrLess
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateOutput16x1`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateOutput16x1
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateTrailingBlock1Element`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateTrailingBlock1Element
        movss   xmm0,DWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateTrailingBlock2Elements`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateTrailingBlock2Elements
        movsd   xmm0,MMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `SkipAccumulateTrailingBlock4Elements`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateTrailingBlock4Elements
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `Supplies`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `scalar`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `see`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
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

### `shuffle`

```
;
;   Shuffle - Supplies the shuffle mask to extract the element from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `shufps`

```
        movss   xmm2,DWORD PTR SgemmKernelFrame.Alpha[esp]
        shufps  xmm2,xmm2,0
        mulps   xmm4,xmm2                   ; multiply by alpha
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `sub`

```

        sub     edi,4
        jb      ProcessRemainingBlocks
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `subtract`

```
ProcessRemainingBlocks:
        add     edi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## T

### `The`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `test`

```
        ja      ProcessNextColumnLoop16x1
        test    ebp,ebp
        jnz     ProcessRemainingCountN
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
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
        jz      ExitKernel
        shufps  xmm7,xmm7,0AAh              ; shuffle third float down
        add     esi,2*4                     ; advanc...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `times`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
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

### `using`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## X

### `XMMWORD`

```
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm`

```
        .686
        .xmm

```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm0`

```
        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm1`

```

        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm2`

```
;
;   xmm2 - Supplies up to four elements loaded from matrix A.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm3`

```

        pshufd  xmm3,xmm1,Shuffle
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm4`

```
;
;   xmm4-xmm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm5`

```
        mulps   xmm0,xmm3
        addps   xmm5,xmm0
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset+32]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm6`

```
        mulps   xmm0,xmm3
        addps   xmm6,xmm0
        movaps  xmm0,XMMWORD PTR [edx+VectorOffset+48]
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xmm7`

```
;
;   xmm4-xmm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `xorps`

```
        mov     ecx,ebx                     ; reload matrix A
        xorps   xmm4,xmm4                   ; clear block accumulators
        xorps   x...
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


## Z

### `ZeroMode`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)

### `zero`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
