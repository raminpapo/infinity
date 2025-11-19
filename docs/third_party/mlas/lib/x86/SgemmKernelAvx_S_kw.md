# Keywords Index: SgemmKernelAvx.S

**Source:** `third_party/mlas/lib/x86/SgemmKernelAvx.S`
**Total Keywords:** 241

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Alpha`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `above`

```
.LProcessRemainingBlocks\@:
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `accumulators`

```

    ymm4-ymm7 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `add`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `address`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `advance`

```
        \ComputeBlock\() \RowCount\(), 16*4, 4
        sub     edx,-32*4                   # advance matrix B by 32 columns
        \ComputeBlock\() \...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `alpha`

```
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## B

### `BYTE`

```
        jb      .LProcessCountMLessThan2
        mov     BYTE PTR .LSgemmKernelFrame_CountM[esp],2
        mov     eax,.LSgemmKernelFrame_ldc[esp]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `bytes`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## C

### `C_UNDERSCORE`

```
        LoadGlobalOffsetTable bx
        mov     ebx,DWORD PTR C_UNDERSCORE(MlasMaskMoveTableAvx)@GOT[ebx]
        vmovdqu ymm0,YMMWORD PTR [ebx+ebp*4...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlockAvxBy16 RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ComputeBlockAvxBy16`

```

        .macro ComputeBlockAvxBy16 RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ComputeBlockAvxBy8`

```

        .macro ComputeBlockAvxBy8 RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ComputeBlockAvxLoop`

```

        .macro ComputeBlockAvxLoop ComputeBlock, RowCount

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `CountK`

```
        .equ    .LSgemmKernelFrame_MatrixC, 28
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `CountM`

```
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `CountN`

```
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `clear`

```
        mov     ecx,.LSgemmKernelFrame_MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              # clear block accumulators
        vxorps  xmm5,xmm5,x...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `cmp`

```

        cmp     DWORD PTR .LSgemmKernelFrame_CountM[esp],2
        jb      .LProcessCountMLessThan2
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `column`

```

    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `columns`

```

    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `convert`

```
        mov     ebx,.LSgemmKernelFrame_lda[esp]
        shl     eax,2                       # convert ldc to bytes
        shl     ebx,2              ...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `correct`

```
.LProcessRemainingBlocks\@:
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## D

### `DWORD`

```
.if \RowCount\() == 1
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `data`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `dec`

```
        add     ecx,4                       # advance matrix A by 1 column
        dec     edi
        jne     .LComputeBlockBy1Loop\@
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `definition`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## E

### `eax`

```
        mov     BYTE PTR .LSgemmKernelFrame_CountM[esp],2
        mov     eax,.LSgemmKernelFrame_ldc[esp]
        mov     ebx,.LSgemmKernelFrame_lda[e...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ebp`

```

        push    ebp
        push    ebx
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ebx`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ecx`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `edi`

```

    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `edx`

```

    edx - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `else`

```
        vaddps  ymm5,ymm3,ymm5
.else
        vmovaps ymm0,YMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `end`

```
        vaddps  ymm7,ymm2,ymm7
.endif

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `endif`

```
        vaddps  ymm7,ymm2,ymm7
.endif

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `equ`

```

        .equ    .LSgemmKernelFrame_SavedEdi, 0
        .equ    .LSgemmKernelFrame_SavedEsi, 4
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `esi`

```
        push    ebx
        push    esi
        push    edi
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `esp`

```
        push    edi
        mov     edx,.LSgemmKernelFrame_MatrixB[esp]
        mov     esi,.LSgemmKernelFrame_MatrixC[esp]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmFloatKernelAvx

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `frame`

```
//
// Stack frame layout for the SGEMM kernel.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## G

### `GOT`

```
        LoadGlobalOffsetTable bx
        mov     ebx,DWORD PTR C_UNDERSCORE(MlasMaskMoveTableAvx)@GOT[ebx]
        vmovdqu ymm0,YMMWORD PTR [ebx+ebp*4...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## H

### `handled`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `into`

```

    ecx - Supplies the address into the matrix A data.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `iterate`

```
    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## J

### `jae`

```
        sub     edi,4
        jae     .LComputeBlockBy4Loop\@

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `jbe`

```
        cmp     ebp,8
        jbe     .LProcessRemainingCountN2

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `jmp`

```
        vmaskmovps YMMWORD PTR [esi+eax],ymm0,ymm7
        jmp     .LExitKernel

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `jne`

```
        dec     edi
        jne     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `jnz`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateOutput16x2
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## L

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        \ComputeBlock\() \RowCount\(), 0, 0
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        \ComputeBlock\() \RowCount\(), 0, 0
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LExitKernel`

```
        test    ebp,ebp
        jz      .LExitKernel

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LOutputBlock`

```
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LOutputMasked16x1Block`

```
        sub     ebp,16
        jb      .LOutputMasked16x1Block
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LOutputMasked16x2Block`

```
        sub     ebp,16
        jb      .LOutputMasked16x2Block
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LOutputMasked8x1Block`

```
        cmp     ebp,8
        jb      .LOutputMasked8x1Block
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LOutputMasked8x2Block`

```
        cmp     ebp,8
        jb      .LOutputMasked8x2Block
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LProcessCountMLessThan2`

```
        cmp     DWORD PTR .LSgemmKernelFrame_CountM[esp],2
        jb      .LProcessCountMLessThan2
        mov     BYTE PTR .LSgemmKernelFrame_CountM...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LProcessNextColumnLoop16x1`

```

.LProcessNextColumnLoop16x1:
        mov     edi,.LSgemmKernelFrame_CountK[esp]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LProcessNextColumnLoop16x2`

```

.LProcessNextColumnLoop16x2:
        mov     edi,.LSgemmKernelFrame_CountK[esp]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LProcessRemainingBlocks`

```
        sub     edi,4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LProcessRemainingCountN1`

```
        cmp     ebp,8
        jbe     .LProcessRemainingCountN1

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LProcessRemainingCountN2`

```
        cmp     ebp,8
        jbe     .LProcessRemainingCountN2

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_CountK`

```
        .equ    .LSgemmKernelFrame_MatrixC, 28
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_CountM`

```
        .equ    .LSgemmKernelFrame_CountK, 32
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_CountN`

```
        .equ    .LSgemmKernelFrame_CountM, 36
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_MatrixA`

```
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
        .equ    .LSgemmKernelFrame_MatrixA, 20
        .equ    .LSgemmKernelFrame_MatrixB, 24
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_MatrixB`

```
        .equ    .LSgemmKernelFrame_MatrixA, 20
        .equ    .LSgemmKernelFrame_MatrixB, 24
        .equ    .LSgemmKernelFrame_MatrixC, 28
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_MatrixC`

```
        .equ    .LSgemmKernelFrame_MatrixB, 24
        .equ    .LSgemmKernelFrame_MatrixC, 28
        .equ    .LSgemmKernelFrame_CountK, 32
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_ReturnAddress`

```
        .equ    .LSgemmKernelFrame_SavedEbp, 12
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
        .equ    .LSgemmKernelFrame_MatrixA, 20
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_SavedEbp`

```
        .equ    .LSgemmKernelFrame_SavedEbx, 8
        .equ    .LSgemmKernelFrame_SavedEbp, 12
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_SavedEbx`

```
        .equ    .LSgemmKernelFrame_SavedEsi, 4
        .equ    .LSgemmKernelFrame_SavedEbx, 8
        .equ    .LSgemmKernelFrame_SavedEbp, 12
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_SavedEdi`

```

        .equ    .LSgemmKernelFrame_SavedEdi, 0
        .equ    .LSgemmKernelFrame_SavedEsi, 4
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_SavedEsi`

```
        .equ    .LSgemmKernelFrame_SavedEdi, 0
        .equ    .LSgemmKernelFrame_SavedEsi, 4
        .equ    .LSgemmKernelFrame_SavedEbx, 8
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_ZeroMode`

```
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_alpha`

```
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_lda`

```
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSgemmKernelFrame_ldc`

```
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulate16x1Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulate16x1Block
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulate8x1Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulate8x1Block
        vaddps  ymm5,ymm5,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulateMasked16x1Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateMasked16x1Block
        vaddps  ymm4,ymm4,YMMWORD PTR [esi...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulateMasked16x2Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateMasked16x2Block
        vaddps  ymm4,ymm4,YMMWORD PTR [esi...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulateMasked8x1Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateMasked8x1Block
        vmaskmovps ymm4,ymm0,YMMWORD PTR [e...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulateMasked8x2Block`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateMasked8x2Block
        vmaskmovps ymm4,ymm0,YMMWORD PTR [e...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulateOutput16x2`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateOutput16x2
        vaddps  ymm4,ymm4,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LSkipAccumulateOutput8x2`

```
        cmp     BYTE PTR .LSgemmKernelFrame_ZeroMode[esp],0
        jnz     .LSkipAccumulateOutput8x2
        vaddps  ymm5,ymm5,YMMWORD PTR [esi]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `LoadGlobalOffsetTable`

```
        neg     ebp
        LoadGlobalOffsetTable bx
        mov     ebx,DWORD PTR C_UNDERSCORE(MlasMaskMoveTableAvx)@GOT[ebx]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `layout`

```
//
// Stack frame layout for the SGEMM kernel.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `lda`

```
        .equ    .LSgemmKernelFrame_CountN, 40
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ldc`

```
        .equ    .LSgemmKernelFrame_lda, 44
        .equ    .LSgemmKernelFrame_ldc, 48
        .equ    .LSgemmKernelFrame_alpha, 52
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `length`

```

    ebx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `MlasGemmFloatKernelAvx`

```

        FUNCTION_ENTRY MlasGemmFloatKernelAvx

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `MlasMaskMoveTableAvx`

```
        LoadGlobalOffsetTable bx
        mov     ebx,DWORD PTR C_UNDERSCORE(MlasMaskMoveTableAvx)@GOT[ebx]
        vmovdqu ymm0,YMMWORD PTR [ebx+ebp*4...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `MlasSgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `MlasSgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `matrices`

```
//
// Process 2 rows of the matrices.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `mov`

```
.else
        vmovaps ymm0,YMMWORD PTR [edx+\VectorOffset\()]
        vmovaps ymm1,YMMWORD PTR [edx+\VectorOffset\()+32]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `movzx`

```
.LExitKernel:
        movzx   eax,BYTE PTR .LSgemmKernelFrame_CountM[esp]
        vzeroupper
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `multiplier`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `neg`

```
.LOutputMasked8x2Block:
        neg     ebp
        LoadGlobalOffsetTable bx
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `next`

```

    ebx - Supplies the number of bytes to the next row of matrix A.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## O

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `output`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `over`

```
    edi - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## P

### `PTR`

```
.if \RowCount\() == 1
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Process`

```
        sub     edi,4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `pop`

```
        vzeroupper
        pop     edi
        pop     esi
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `push`

```

        push    ebp
        push    ebx
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Return`

```
        .equ    .LSgemmKernelFrame_SavedEbp, 12
        .equ    .LSgemmKernelFrame_ReturnAddress, 16
        .equ    .LSgemmKernelFrame_MatrixA, 20
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `reload`

```
        mov     edi,.LSgemmKernelFrame_CountK[esp]
        mov     ecx,ebx                     # reload matrix A
        vxorps  xmm4,xmm4,xmm4       ...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `SgemmKernelAvx`

```

    SgemmKernelAvx.s

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the SGEMM kernel.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `scalar`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `see`

```

    Alpha - Supplies the scalar multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `shl`

```
        mov     ebx,.LSgemmKernelFrame_lda[esp]
        shl     eax,2                       # convert ldc to bytes
        shl     ebx,2              ...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `sub`

```

        sub     edi,4
        jb      .LProcessRemainingBlocks\@
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `subtract`

```
.LProcessRemainingBlocks\@:
        add     edi,4                       # correct for over-subtract above
        jz      .LOutputBlock\@
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `test`

```
        ja      .LProcessNextColumnLoop16x2
        test    ebp,ebp
        jz      .LExitKernel
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vaddps`

```
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
        vaddps  ymm4,ymm1,ymm4
        vmulps  ymm3,ymm3,YMMWORD PTR [edx+\VectorOffset\(...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vbroadcastss`

```
.if \RowCount\() == 1
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vmaskmovps`

```
        jnz     .LSkipAccumulateMasked8x2Block
        vmaskmovps ymm4,ymm0,YMMWORD PTR [esi]
        vmaskmovps ymm6,ymm0,YMMWORD PTR [esi+eax]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vmovaps`

```
.else
        vmovaps ymm0,YMMWORD PTR [edx+\VectorOffset\()]
        vmovaps ymm1,YMMWORD PTR [edx+\VectorOffset\()+32]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vmovdqu`

```
        mov     ebx,DWORD PTR C_UNDERSCORE(MlasMaskMoveTableAvx)@GOT[ebx]
        vmovdqu ymm0,YMMWORD PTR [ebx+ebp*4+8*4]
        cmp     BYTE PTR .L...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vmovups`

```
.LSkipAccumulateOutput16x2:
        vmovups YMMWORD PTR [esi],ymm4
        vmovups YMMWORD PTR [esi+32],ymm5
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vmulps`

```
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
        vaddps  ymm4,ymm1,y...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vxorps`

```
        mov     ecx,.LSgemmKernelFrame_MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              # clear block accumulators
        vxorps  xmm5,xmm5,x...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `vzeroupper`

```
        movzx   eax,BYTE PTR .LSgemmKernelFrame_CountM[esp]
        vzeroupper
        pop     edi
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## X

### `xmm4`

```
        mov     ecx,.LSgemmKernelFrame_MatrixA[esp]
        vxorps  xmm4,xmm4,xmm4              # clear block accumulators
        vxorps  xmm5,xmm5,x...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `xmm5`

```
        vxorps  xmm4,xmm4,xmm4              # clear block accumulators
        vxorps  xmm5,xmm5,xmm5
        vxorps  xmm6,xmm6,xmm6
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `xmm6`

```
        vxorps  xmm5,xmm5,xmm5
        vxorps  xmm6,xmm6,xmm6
        vxorps  xmm7,xmm7,xmm7
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `xmm7`

```
        vxorps  xmm6,xmm6,xmm6
        vxorps  xmm7,xmm7,xmm7
        ComputeBlockAvxLoop ComputeBlockAvxBy16, 2
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## Y

### `YMMWORD`

```
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
        vaddps  ymm4,ymm1,y...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm0`

```
.else
        vmovaps ymm0,YMMWORD PTR [edx+\VectorOffset\()]
        vmovaps ymm1,YMMWORD PTR [edx+\VectorOffset\()+32]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm1`

```
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
        vaddps  ymm4,ymm1,y...
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm2`

```
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm2,ymm3,ymm0
        vaddps  ymm4,ymm2,ymm4
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm3`

```
.if \RowCount\() == 1
        vbroadcastss ymm3,DWORD PTR [ecx+\BroadcastOffset\()]
        vmulps  ymm1,ymm3,YMMWORD PTR [edx+\VectorOffset\()]
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm4`

```

    ymm4-ymm7 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm5`

```
        vmulps  ymm3,ymm3,YMMWORD PTR [edx+\VectorOffset\()+32]
        vaddps  ymm5,ymm3,ymm5
.else
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm6`

```
        vmulps  ymm2,ymm3,ymm0
        vaddps  ymm6,ymm2,ymm6
        vmulps  ymm2,ymm3,ymm1
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `ymm7`

```

    ymm4-ymm7 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


## Z

### `ZeroMode`

```
        .equ    .LSgemmKernelFrame_alpha, 52
        .equ    .LSgemmKernelFrame_ZeroMode, 56

```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemmKernelAvx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
