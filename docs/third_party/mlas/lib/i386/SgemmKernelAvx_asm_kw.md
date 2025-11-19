# Keywords Index: SgemmKernelAvx.asm

**Source:** `third_party/mlas/lib/i386/SgemmKernelAvx.asm`
**Total Keywords:** 232

---


## A

### `ASSUME`

```

        ASSUME  DS:FLAT,ES:FLAT,SS:NOTHING,FS:NOTHING,GS:NOTHING

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `above`

```
ProcessRemainingBlocks:
        add     edi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `accumulated`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `accumulators`

```
;
;   ymm4-ymm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `add`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `address`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `advance`

```
        ComputeBlock RowCount, 16*4, 4
        sub     edx,-32*4                   ; advance matrix B by 32 columns
        ComputeBlock RowCount, 0, ...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `asm`

```
;
;   SgemmKernelAvx.asm
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## B

### `BYTE`

```
        jb      ProcessCountMLessThan2
        mov     BYTE PTR SgemmKernelFrame.CountM[esp],2
        mov     eax,SgemmKernelFrame.ldc[esp]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `been`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `block`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `bytes`

```
;
;   ebx - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## C

### `CODE`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ComputeBlock`

```

ComputeBlockAvxBy16 MACRO RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ComputeBlockAvxBy16`

```

ComputeBlockAvxBy16 MACRO RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ComputeBlockAvxBy8`

```

ComputeBlockAvxBy8 MACRO RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ComputeBlockAvxLoop`

```

ComputeBlockAvxLoop MACRO ComputeBlock, RowCount

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ComputeBlockBy1Loop`

```
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
        LOCAL   OutputBlock
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ComputeBlockBy4Loop`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `CountK`

```
;
;   CountK - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `CountM`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `CountN`

```
;
;   CountN - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `clear`

```
        mov     ecx,SgemmKernelFrame.MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              ; clear block accumulators
        vxorps  xmm5,xmm5,xmm...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `cmp`

```

        cmp     SgemmKernelFrame.CountM[esp],2
        jb      ProcessCountMLessThan2
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `code`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `column`

```
;
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `columns`

```
;
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `convert`

```
        mov     ebx,SgemmKernelFrame.lda[esp]
        shl     eax,2                       ; convert ldc to bytes
        shl     ebx,2                ...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `correct`

```
ProcessRemainingBlocks:
        add     edi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## D

### `DWORD`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `data`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `dec`

```
        add     ecx,4                       ; advance matrix A by 1 column
        dec     edi
        jne     ComputeBlockBy1Loop
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `definition`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `dimension`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## E

### `ELSE`

```
        vaddps  ymm5,ymm3,ymm5
ELSE
        vmovaps ymm0,YMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `END`

```
        vaddps  ymm7,ymm2,ymm7
ENDIF

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ENDIF`

```
        vaddps  ymm7,ymm2,ymm7
ENDIF

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ENDS`

```

_TEXT   ENDS

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `EXTERN`

```

        EXTERN  _MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ExitKernel`

```
        test    ebp,ebp
        jz      ExitKernel

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `eax`

```
        mov     BYTE PTR SgemmKernelFrame.CountM[esp],2
        mov     eax,SgemmKernelFrame.ldc[esp]
        mov     ebx,SgemmKernelFrame.lda[esp]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ebp`

```
        shl     ebx,2                       ; convert lda to bytes
        cmp     ebp,8
        jbe     ProcessRemainingCountN2
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ebx`

```
;
;   ebx - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ecx`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `edi`

```
;
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `edx`

```
;
;   edx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `else`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `esi`

```
        jnz     SkipAccumulateOutput16x2
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
        vaddps  ymm5,ymm5,YMMWORD PTR [esi+32]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `esp`

```

        cmp     SgemmKernelFrame.CountM[esp],2
        jb      ProcessCountMLessThan2
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## F

### `FLAT`

```

        ASSUME  DS:FLAT,ES:FLAT,SS:NOTHING,FS:NOTHING,GS:NOTHING

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `first`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `from`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## G

### `generates`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `has`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `into`

```
;
;   ecx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `iterate`

```
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## J

### `jae`

```
        sub     edi,4
        jae     ComputeBlockBy4Loop

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `jbe`

```
        cmp     ebp,8
        jbe     ProcessRemainingCountN2

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `jmp`

```
        vmaskmovps YMMWORD PTR [esi+eax],ymm0,ymm7
        jmp     ExitKernel

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `jne`

```
        dec     edi
        jne     ComputeBlockBy1Loop

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `jnz`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateOutput16x2
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## L

### `LOCAL`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `lda`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ldc`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `length`

```
;
;   ebx - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## M

### `MACRO`

```

ComputeBlockAvxBy16 MACRO RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `MatrixA`

```
        mov     edi,SgemmKernelFrame.CountK[esp]
        mov     ecx,SgemmKernelFrame.MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              ; clear...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `MlasSgemmCopyPackB`

```
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `MlasSgemmTransposePackB`

```
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `matrices`

```
;
; Process 2 rows of the matrices.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `mov`

```
ELSE
        vmovaps ymm0,YMMWORD PTR [edx+VectorOffset]
        vmovaps ymm1,YMMWORD PTR [edx+VectorOffset+32]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `movzx`

```
ExitKernel:
        movzx   eax,BYTE PTR SgemmKernelFrame.CountM[esp]
        vzeroupper
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `multiplication`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `multiplier`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `must`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  _MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `NOTHING`

```

        ASSUME  DS:FLAT,ES:FLAT,SS:NOTHING,FS:NOTHING,GS:NOTHING

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `neg`

```
OutputMasked8x2Block:
        neg     ebp
        vmovdqu ymm0,YMMWORD PTR [_MlasMaskMoveTableAvx+ebp*4+8*4]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `next`

```
;
;   ebx - Supplies the number of bytes to the next row of matrix A.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## O

### `OutputBlock`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   OutputBlock

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `OutputMasked16x1Block`

```
        sub     ebp,16
        jb      OutputMasked16x1Block
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `OutputMasked16x2Block`

```
        sub     ebp,16
        jb      OutputMasked16x2Block
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `OutputMasked8x1Block`

```
        cmp     ebp,8
        jb      OutputMasked8x1Block
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `OutputMasked8x2Block`

```
        cmp     ebp,8
        jb      OutputMasked8x2Block
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `output`

```
;
;   This macro multiplies and accumulates for a 16xN block of the output matrix.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `over`

```
;   edi - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## P

### `PTR`

```
IF RowCount EQ 1
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `PUBLIC`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Process`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ProcessCountMLessThan2`

```
        cmp     SgemmKernelFrame.CountM[esp],2
        jb      ProcessCountMLessThan2
        mov     BYTE PTR SgemmKernelFrame.CountM[esp],2
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ProcessNextColumnLoop16x1`

```

ProcessNextColumnLoop16x1:
        mov     edi,SgemmKernelFrame.CountK[esp]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ProcessNextColumnLoop16x2`

```

ProcessNextColumnLoop16x2:
        mov     edi,SgemmKernelFrame.CountK[esp]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ProcessRemainingBlocks`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ProcessRemainingCountN1`

```
        cmp     ebp,8
        jbe     ProcessRemainingCountN1

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ProcessRemainingCountN2`

```
        cmp     ebp,8
        jbe     ProcessRemainingCountN2

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `packed`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `reload`

```
        mov     edi,SgemmKernelFrame.CountK[esp]
        mov     ecx,ebx                     ; reload matrix A
        vxorps  xmm4,xmm4,xmm4         ...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `row`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## S

### `SEGMENT`

```

_TEXT   SEGMENT DWORD PUBLIC 'CODE'

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SGEMM`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SgemmKernelAvx`

```
;
;   SgemmKernelAvx.asm
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SgemmKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE SgemmKernelCommon.inc
        .list
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SgemmKernelEntry`

```

        SgemmKernelEntry

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SgemmKernelExit`

```
        vzeroupper
        SgemmKernelExit
        stdRET  _MlasGemmFloatKernelAvx
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SgemmKernelFrame`

```

        cmp     SgemmKernelFrame.CountM[esp],2
        jb      ProcessCountMLessThan2
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulate16x1Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulate16x1Block
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulate8x1Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulate8x1Block
        vaddps  ymm5,ymm5,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulateMasked16x1Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateMasked16x1Block
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulateMasked16x2Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateMasked16x2Block
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulateMasked8x1Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateMasked8x1Block
        vmaskmovps ymm4,ymm0,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulateMasked8x2Block`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateMasked8x2Block
        vmaskmovps ymm4,ymm0,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulateOutput16x2`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateOutput16x2
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `SkipAccumulateOutput8x2`

```
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
        jnz     SkipAccumulateOutput8x2
        vaddps  ymm5,ymm5,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `scalar`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `see`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `set`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `shl`

```
        mov     ebx,SgemmKernelFrame.lda[esp]
        shl     eax,2                       ; convert ldc to bytes
        shl     ebx,2                ...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `sub`

```

        sub     edi,4
        jb      ProcessRemainingBlocks
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `subtract`

```
ProcessRemainingBlocks:
        add     edi,4                       ; correct for over-subtract above
        jz      OutputBlock
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## T

### `The`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `test`

```
        ja      ProcessNextColumnLoop16x2
        test    ebp,ebp
        jz      ExitKernel
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `times`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `using`

```
;
;   B - Supplies the address of matrix B. The matrix data has been packed using
;       MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vaddps`

```
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
        vaddps  ymm4,ymm1,ymm4
        vmulps  ymm3,ymm3,YMMWORD PTR [edx+VectorOffset+32]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vbroadcastss`

```
IF RowCount EQ 1
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vmaskmovps`

```
        jnz     SkipAccumulateMasked8x2Block
        vmaskmovps ymm4,ymm0,YMMWORD PTR [esi]
        vmaskmovps ymm6,ymm0,YMMWORD PTR [esi+eax]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vmovaps`

```
ELSE
        vmovaps ymm0,YMMWORD PTR [edx+VectorOffset]
        vmovaps ymm1,YMMWORD PTR [edx+VectorOffset+32]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vmovdqu`

```
        neg     ebp
        vmovdqu ymm0,YMMWORD PTR [_MlasMaskMoveTableAvx+ebp*4+8*4]
        cmp     BYTE PTR SgemmKernelFrame.ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vmovups`

```
SkipAccumulateOutput16x2:
        vmovups YMMWORD PTR [esi],ymm4
        vmovups YMMWORD PTR [esi+32],ymm5
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vmulps`

```
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
        vaddps  ymm4,ymm1,ymm4
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vxorps`

```
        mov     ecx,SgemmKernelFrame.MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              ; clear block accumulators
        vxorps  xmm5,xmm5,xmm...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `vzeroupper`

```
        movzx   eax,BYTE PTR SgemmKernelFrame.CountM[esp]
        vzeroupper
        SgemmKernelExit
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `xmm`

```
        .686
        .xmm

```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `xmm4`

```
        mov     ecx,SgemmKernelFrame.MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              ; clear block accumulators
        vxorps  xmm5,xmm5,xmm...
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `xmm5`

```
        vxorps  xmm4,xmm4,xmm4              ; clear block accumulators
        vxorps  xmm5,xmm5,xmm5
        vxorps  xmm6,xmm6,xmm6
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `xmm6`

```
        vxorps  xmm5,xmm5,xmm5
        vxorps  xmm6,xmm6,xmm6
        vxorps  xmm7,xmm7,xmm7
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `xmm7`

```
        vxorps  xmm6,xmm6,xmm6
        vxorps  xmm7,xmm7,xmm7
        ComputeBlockAvxLoop ComputeBlockAvxBy16,2
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## Y

### `YMMWORD`

```
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
        vaddps  ymm4,ymm1,ymm4
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm0`

```
ELSE
        vmovaps ymm0,YMMWORD PTR [edx+VectorOffset]
        vmovaps ymm1,YMMWORD PTR [edx+VectorOffset+32]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm1`

```
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
        vaddps  ymm4,ymm1,ymm4
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm2`

```
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm2,ymm3,ymm0
        vaddps  ymm4,ymm2,ymm4
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm3`

```
IF RowCount EQ 1
        vbroadcastss ymm3,DWORD PTR [ecx+BroadcastOffset]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+VectorOffset]
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm4`

```
;
;   ymm4-ymm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm5`

```
        vmulps  ymm3,ymm3,YMMWORD PTR [edx+VectorOffset+32]
        vaddps  ymm5,ymm3,ymm5
ELSE
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm6`

```
        vmulps  ymm2,ymm3,ymm0
        vaddps  ymm6,ymm2,ymm6
        vmulps  ymm2,ymm3,ymm1
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `ymm7`

```
;
;   ymm4-ymm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


## Z

### `ZeroMode`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)

### `zero`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
