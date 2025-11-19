# Keywords Index: SgemmKernelSse2.S

**Source:** `third_party/mlas/lib/x86/SgemmKernelSse2.S`
**Total Keywords:** 244

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Alpha`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `above`

```
.LProcessRemainingBlocks\@:
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for a Nx1 block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `accumulators`

```

    xmm4-xmm7 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `add`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `addps`

```
        mulps   xmm0,xmm3
        addps   xmm4,xmm0
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()+16]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `address`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `addss`

```
        movss   xmm0,DWORD PTR [esi]
        addss   xmm7,xmm0

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `advance`

```
        ComputeBlockSseBy\RowCount\() 16*4, 0x55
        sub     edx,-32*4                   # advance matrix B by 32 columns
        ComputeBlockSseB...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `alpha`

```
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for a Nx1 block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## B

### `BYTE`

```
        jb      .LOutputMasked16x1Block
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateOutput16x1
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for a Nx1 block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `bytes`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## C

### `ComputeBlock`

```

        .macro ComputeBlockSseBy4 VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ComputeBlockSseBy`

```

        .macro ComputeBlockSseBy4 VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ComputeBlockSseBy1`

```

        .macro ComputeBlockSseBy1 VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ComputeBlockSseBy2`

```

        .macro ComputeBlockSseBy2 VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ComputeBlockSseBy3`

```

        .macro ComputeBlockSseBy3 VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ComputeBlockSseBy4`

```

        .macro ComputeBlockSseBy4 VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ComputeBlockSseLoop`

```

        .macro ComputeBlockSseLoop RowCount

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `CountK`

```
        .equ    .LSgemmKernelFrame_MatrixC, 28
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `CountM`

```
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `CountN`

```
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `clear`

```
        mov     ecx,ebx                     # reload matrix A
        xorps   xmm4,xmm4                   # clear block accumulators
        xorps   x...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `cmp`

```
        mov     ebx,.LSgemmKernelFrame_MatrixA[esp]
        cmp     ebp,12
        jbe     .LProcessRemainingCountN
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `column`

```

    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `columns`

```

    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `correct`

```
.LProcessRemainingBlocks\@:
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## D

### `DWORD`

```
.LComputeBlockBy1Loop\@:
        movss   xmm1,DWORD PTR [ecx]
        ComputeBlockSseBy\RowCount\() 0, 0x00
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `data`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `dec`

```
        add     ecx,4                       # advance matrix A by 1 column
        dec     edi
        jne     .LComputeBlockBy1Loop\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `definition`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `down`

```
        jz      .LExitKernel
        shufps  xmm7,xmm7,0xAA              # shuffle third float down
        add     esi,2*4                     # adva...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## E

### `eax`

```

        mov     eax,.LSgemmKernelFrame_CountK[esp]
        mov     ebx,.LSgemmKernelFrame_MatrixA[esp]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ebp`

```

        push    ebp
        push    ebx
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ebx`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ecx`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `edi`

```

    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `edx`

```

    edx - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `element`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `else`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `equ`

```

        .equ    .LSgemmKernelFrame_SavedEdi, 0
        .equ    .LSgemmKernelFrame_SavedEsi, 4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `esi`

```
        push    ebx
        push    esi
        push    edi
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `esp`

```
        push    edi
        mov     edx,.LSgemmKernelFrame_MatrixB[esp]
        mov     esi,.LSgemmKernelFrame_MatrixC[esp]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `extract`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmFloatKernelSse

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `float`

```
        jz      .LExitKernel
        shufps  xmm7,xmm7,0xAA              # shuffle third float down
        add     esi,2*4                     # adva...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `four`

```

    xmm2 - Supplies up to four elements loaded from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `frame`

```
//
// Stack frame layout for the SGEMM kernel.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## G

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## H

### `handled`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `into`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `iterate`

```
    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## J

### `jae`

```
        sub     edi,4
        jae     .LComputeBlockBy4Loop\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jbe`

```
        cmp     ebp,12
        jbe     .LProcessRemainingCountN

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jmp`

```
        add     esi,8*4                     # advance matrix C by 8 columns
        jmp     .LOutputTrailingBlock

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jne`

```
        dec     edi
        jne     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jnz`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateOutput16x1
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## L

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        movss   xmm1,DWORD PTR [ecx]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        movups  xmm1,XMMWORD PTR [ecx]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LExitKernel`

```

.LExitKernel:
        mov     eax,1                       # return 1 row handled
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputBlock`

```
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputMasked16x1Block`

```
        sub     ebp,16
        jb      .LOutputMasked16x1Block
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputTrailingBlock`

```
        add     esi,8*4                     # advance matrix C by 8 columns
        jmp     .LOutputTrailingBlock

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputTrailingBlock1Element`

```
        test    ebp,2
        jz      .LOutputTrailingBlock1Element

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputTrailingBlock2Elements`

```

.LOutputTrailingBlock2Elements:
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputTrailingBlock4Elements`

```
        test    ebp,3
        jz      .LOutputTrailingBlock4Elements
        test    ebp,2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessNextColumnLoop16x1`

```

.LProcessNextColumnLoop16x1:
        mov     edi,eax                     # reload CountK
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessRemainingBlocks`

```
        sub     edi,4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessRemainingCountN`

```
        cmp     ebp,12
        jbe     .LProcessRemainingCountN

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessRemainingCountN12OrLess`

```

.LProcessRemainingCountN12OrLess:
        ComputeBlockSseLoop 3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessRemainingCountN4OrLess`

```
        cmp     ebp,4
        jbe     .LProcessRemainingCountN4OrLess
        cmp     ebp,8
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessRemainingCountN8OrLess`

```
        cmp     ebp,8
        jbe     .LProcessRemainingCountN8OrLess

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_CountK`

```
        .equ    .LSgemmKernelFrame_MatrixC, 28
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_CountM`

```
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_CountN`

```
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_MatrixA`

```
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
        .equ    .LSgemmKernelFrame_MatrixA, 20
        .equ    .LSgemmKernelFrame_MatrixB, 24
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_MatrixB`

```
        .equ    .LSgemmKernelFrame_MatrixA, 20
        .equ    .LSgemmKernelFrame_MatrixB, 24
        .equ    .LSgemmKernelFrame_MatrixC, 28
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_MatrixC`

```
        .equ    .LSgemmKernelFrame_MatrixB, 24
        .equ    .LSgemmKernelFrame_MatrixC, 28
        .equ    .LSgemmKernelFrame_CountK, 32
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_ReturnAddress`

```
        .equ    .LSgemmKernelFrame_SavedEbp, 12
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
        .equ    .LSgemmKernelFrame_MatrixA, 20
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_SavedEbp`

```
        .equ    .LSgemmKernelFrame_SavedEbx, 8
        .equ    .LSgemmKernelFrame_SavedEbp, 12
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_SavedEbx`

```
        .equ    .LSgemmKernelFrame_SavedEsi, 4
        .equ    .LSgemmKernelFrame_SavedEbx, 8
        .equ    .LSgemmKernelFrame_SavedEbp, 12
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_SavedEdi`

```

        .equ    .LSgemmKernelFrame_SavedEdi, 0
        .equ    .LSgemmKernelFrame_SavedEsi, 4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_SavedEsi`

```
        .equ    .LSgemmKernelFrame_SavedEdi, 0
        .equ    .LSgemmKernelFrame_SavedEsi, 4
        .equ    .LSgemmKernelFrame_SavedEbx, 8
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_ZeroMode`

```
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_alpha`

```
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_lda`

```
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSgemmKernelFrame_ldc`

```
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateLeading16x1Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateLeading16x1Block
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateLeadingN12OrLess`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateLeadingN12OrLess
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateLeadingN8OrLess`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateLeadingN8OrLess
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateOutput16x1`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateOutput16x1
        movups  xmm0,XMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateTrailingBlock1Element`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateTrailingBlock1Element
        movss   xmm0,DWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateTrailingBlock2Elements`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateTrailingBlock2Elements
        movsd   xmm0,QWORD PTR [esi...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateTrailingBlock4Elements`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateTrailingBlock4Elements
        movups  xmm0,XMMWORD PTR [e...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `layout`

```
//
// Stack frame layout for the SGEMM kernel.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `lda`

```
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ldc`

```
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `length`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `loaded`

```

    xmm2 - Supplies up to four elements loaded from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `MlasGemmFloatKernelSse`

```

        FUNCTION_ENTRY MlasGemmFloatKernelSse

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `MlasSgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `MlasSgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `mask`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `matrices`

```
//
// Process 1 row of the matrices.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `mov`

```
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movaps`

```
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movsd`

```
        jnz     .LSkipAccumulateTrailingBlock2Elements
        movsd   xmm0,QWORD PTR [esi]
        addps   xmm7,xmm0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movss`

```
.LComputeBlockBy1Loop\@:
        movss   xmm1,DWORD PTR [ecx]
        ComputeBlockSseBy\RowCount\() 0, 0x00
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movups`

```
.LComputeBlockBy4Loop\@:
        movups  xmm1,XMMWORD PTR [ecx]
        ComputeBlockSseBy\RowCount\() 0, 0x00
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `mulps`

```
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
        mulps   xmm0,xmm3
        addps   xmm4,xmm0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiplier`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for a Nx1 block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Nx1`

```

    This macro multiplies and accumulates for a Nx1 block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `next`

```

    ebx - Supplies the number of bytes to the next row of matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## O

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `output`

```

    This macro multiplies and accumulates for a Nx1 block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `over`

```
    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## P

### `PTR`

```
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Process`

```
        sub     edi,4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `pop`

```
        mov     eax,1                       # return 1 row handled
        pop     edi
        pop     esi
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `pshufd`

```

        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `push`

```

        push    ebp
        push    ebx
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## Q

### `QWORD`

```
        jnz     .LSkipAccumulateTrailingBlock2Elements
        movsd   xmm0,QWORD PTR [esi]
        addps   xmm7,xmm0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Return`

```
        .equ    .LSgemmKernelFrame_SavedEbp, 12
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
        .equ    .LSgemmKernelFrame_MatrixA, 20
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `reload`

```
.LProcessNextColumnLoop16x1:
        mov     edi,eax                     # reload CountK
        mov     ecx,ebx                     # reload matrix A
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `remaining`

```
//
// Process the remaining 1 to 12 columns of the matrices.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `row`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `SgemmKernelSse2`

```

    SgemmKernelSse2.s

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Shuffle`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the SGEMM kernel.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Supplies`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `scalar`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `see`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `shuffle`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `shufps`

```
        movss   xmm2,DWORD PTR .LSgemmKernelFrame_alpha[esp]
        shufps  xmm2,xmm2,0
        mulps   xmm4,xmm2                   # multiply by alp...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `sub`

```

        sub     edi,4
        jb      .LProcessRemainingBlocks\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `subtract`

```
.LProcessRemainingBlocks\@:
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `test`

```
        ja      .LProcessNextColumnLoop16x1
        test    ebp,ebp
        jnz     .LProcessRemainingCountN
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `third`

```
        jz      .LExitKernel
        shufps  xmm7,xmm7,0xAA              # shuffle third float down
        add     esi,2*4                     # adva...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## X

### `XMMWORD`

```
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm0`

```
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
        mulps   xmm0,xmm3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm1`

```

        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm2`

```

    xmm2 - Supplies up to four elements loaded from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm3`

```

        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm4`

```

    xmm4-xmm7 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm5`

```
        mulps   xmm0,xmm3
        addps   xmm5,xmm0
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()+32]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm6`

```
        mulps   xmm0,xmm3
        addps   xmm6,xmm0
        movaps  xmm0,XMMWORD PTR [edx+\VectorOffset\()+48]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm7`

```

    xmm4-xmm7 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xorps`

```
        mov     ecx,ebx                     # reload matrix A
        xorps   xmm4,xmm4                   # clear block accumulators
        xorps   x...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## Z

### `ZeroMode`

```
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
