# Keywords Index: QgemmU8U8KernelAvx2.asm

**Source:** `third_party/mlas/lib/amd64/QgemmU8U8KernelAvx2.asm`
**Total Keywords:** 332

---


## A

### `AVX2`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `above`

```
ProcessRemainingColumnsM4:
        add     rbx,16                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `accumulate`

```
;
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `accumulated`

```
;
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `accumulator`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `accumulators`

```
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; signed 16-bit accumulators.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `add`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `address`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `advance`

```
        mov     rcx,rdi
        lea     rsi,[rsi+r8*4]              ; advance next matrix A by 4 rows
        lea     rdi,[rdi+r11*8]             ; ad...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `align`

```
        lea     r11,[r10+1]
        and     r11,NOT 1                   ; align CountK up to pair count
        mov     r12,GemmU8U8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `aligned`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `alignment`

```
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All pa...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `alloc_stack`

```
        push_reg r13
        alloc_stack (GemmU8U8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8U8CopyPackAFrame.SavedXmm6
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `along`

```
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `also`

```
;
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `and`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `are`

```
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All padding
; bytes are zero filled.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `asm`

```
;
;   QgemmU8U8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `avoid`

```
;   The kernel can then efficiently broadcast 32-bits from the packed buffer
;   and avoid expensive shuffling inside the kernel.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `BYTE`

```
        lea     r13,[rdx+r8*2]              ; compute matrix A plus 2 rows
        movzx   eax,BYTE PTR [rdx]
        mov     BYTE PTR [rbp],al
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `been`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `bit`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `bits`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `broadcast`

```
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit values).
;   The kernel can then efficiently broadcast 32-bits from the packed bu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `buffer`

```
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `buffers`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `but`

```
;
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `bytes`

```
;
; Zero extend the source bytes to 16-bits and write to the packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## C

### `ColumnSumBuffer`

```
        CountK QWORD ?
        ColumnSumBuffer QWORD ?

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Compute`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Copy`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyPackA`

```
;
; Stack frame layout for the U8U8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyPackB`

```
;
; Stack frame layout for the U8U8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan2M1`

```
        test    bl,2                        ; (CountK & 2) != 0?
        jz      CopyRemainingCountKLessThan2M1
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan2M4`

```
        test    bl,2                        ; (CountK & 2) != 0?
        jz      CopyRemainingCountKLessThan2M4
        lea     r13,[rdx+r8*2]        ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan4M1`

```
        test    bl,4                        ; (CountK & 4) != 0?
        jz      CopyRemainingCountKLessThan4M1
        mov     eax,DWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan4M4`

```
        test    bl,4                        ; (CountK & 4) != 0?
        jz      CopyRemainingCountKLessThan4M4
        lea     r13,[rdx+r8*2]        ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan8M1`

```
        test    bl,8                        ; (CountK & 8) != 0?
        jz      CopyRemainingCountKLessThan8M1
        mov     rax,QWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan8M4`

```
        test    bl,8                        ; (CountK & 8) != 0?
        jz      CopyRemainingCountKLessThan8M4
        lea     r13,[rdx+r8*2]        ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan2K1`

```
        test    r9b,2                       ; (CountN & 2) != 0?
        jz      CopyRemainingCountNLessThan2K1
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan2K2`

```
        test    r9b,2                       ; (CountN & 2) != 0?
        jz      CopyRemainingCountNLessThan2K2
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan4K1`

```
        test    r9b,4                       ; (CountN & 4) != 0?
        jz      CopyRemainingCountNLessThan4K1
        mov     eax,DWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan4K2`

```
        test    r9b,4                       ; (CountN & 4) != 0?
        jz      CopyRemainingCountNLessThan4K2
        mov     eax,DWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan8K1`

```
        test    r9b,8                       ; (CountN & 8) != 0?
        jz      CopyRemainingCountNLessThan8K1
        mov     rax,QWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan8K2`

```
        test    r9b,8                       ; (CountN & 8) != 0?
        jz      CopyRemainingCountNLessThan8K2
        mov     rax,QWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CountK`

```
        PreviousP4Home QWORD ?
        CountK QWORD ?
        RowSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CountM`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `CountN`

```
;
;   CountN (r9) - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `can`

```
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit values).
;   The kernel can then efficiently broadcast 32-bits from the packed bu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `cannot`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `clear`

```
ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `column`

```
;
;   CountK - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `columns`

```
;
;   CountK - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `compute`

```
ProcessNextColumnLoopM4:
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `conditional`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `copies`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `copy`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `correct`

```
ProcessRemainingColumnsM4:
        add     rbx,16                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `count`

```
        lea     r11,[r10+1]
        and     r11,NOT 1                   ; align CountK up to pair count
        mov     r12,GemmU8U8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## D

### `DUP`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `DWORD`

```
        lea     r13,[rdx+r8*2]              ; compute matrix A plus 2 rows
        mov     eax,DWORD PTR [rdx]
        mov     DWORD PTR [rbp],eax
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `data`

```
;
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `dec`

```
        add     r12,4                       ; advance row sum buffer by 1 dword
        dec     r9                          ; decrement rows remaining...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `decrement`

```
        add     r12,4                       ; advance row sum buffer by 1 dword
        dec     r9                          ; decrement rows remaining...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `destination`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `dword`

```
ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             ; horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `dwords`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## E

### `END`

```

GemmU8U8CopyPackAFrame ENDS

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ENDS`

```

GemmU8U8CopyPackAFrame ENDS

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ExitRoutine`

```
        add     r9,4                        ; correct for over-subtract above
        jz      ExitRoutine

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `each`

```
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `eax`

```

        mov     eax,r10d
        and     eax,15                      ; isolate unaligned count
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `efficiently`

```
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit values).
;   The kernel can then efficiently broadcast 32-bits from the packed bu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `elements`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `errnz`

```

.errnz  GemmU8U8CopyPackAFrame.PaddedMatrixAData
        mov     rbp,rsp                     ; GemmU8U8CopyPackAFrame.PaddedMatrixAData
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `expects`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `expensive`

```
;   The kernel can then efficiently broadcast 32-bits from the packed buffer
;   and avoid expensive shuffling inside the kernel.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `extend`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `extended`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `extract`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## F

### `filled`

```
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All padding
; bytes are zero filled.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `four`

```
;
; Reduce the sums for the four rows of output.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the U8U8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `from`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## G

### `GemmU8U8CopyPackAFrame`

```

GemmU8U8CopyPackAFrame STRUCT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `GemmU8U8CopyPackBFrame`

```

GemmU8U8CopyPackBFrame STRUCT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `generate`

```
        mov     r12,GemmU8U8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `greater`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## H

### `has`

```
;
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `have`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `high`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `horizontal`

```
ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             ; horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `initialize`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `inside`

```
;   The kernel can then efficiently broadcast 32-bits from the packed buffer
;   and avoid expensive shuffling inside the kernel.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `interleave`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `interleaved`

```
        vpunpckhbw xmm3,xmm2,xmm3
        vmovdqu XMMWORD PTR [rcx],xmm4      ; store interleaved rows
        vmovdqu XMMWORD PTR [rcx+16],xmm3
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `intermediate`

```
;
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `into`

```
;
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `isolate`

```
        mov     eax,r10d
        and     eax,15                      ; isolate unaligned count
        inc     eax
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## J

### `jae`

```
        sub     rbx,16                      ; subtract columns remaining
        jae     ProcessNextColumnLoopM4

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `jmp`

```
        vmovdqu YMMWORD PTR [r11+32],ymm1
        jmp     ExitRoutine

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `jnz`

```
        dec     r9                          ; decrement rows remaining
        jnz     ProcessNextRowM1

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the U8U8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `lda`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ldb`

```
;
;   ldb (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `lea`

```
        mov     r10,GemmU8U8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+1]
        and     r11,NOT 1                   ; align CountK up to pa...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `load`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `loop`

```
;
; Process 4 rows of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `low`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `MlasGemmU8U8CopyPackAAvx2`

```

        NESTED_ENTRY MlasGemmU8U8CopyPackAAvx2, _TEXT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `MlasGemmU8U8CopyPackBAvx2`

```

        NESTED_ENTRY MlasGemmU8U8CopyPackBAvx2, _TEXT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `maintain`

```
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All pa...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `mask`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `mov`

```

        mov     rdi,rcx
        mov     rsi,rdx
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm6,GemmU8U8CopyPackAFrame.SavedXmm6[rsp]
        movaps  xmm7,GemmU8U8CopyPackAFrame.SavedXmm7[rsp]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `movzx`

```
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
        vpmovzxbw ymm5,XMMWORD PTR...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `multiple`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasGemmU8U8CopyPackAAvx2, _TEXT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemmU8U8CopyPackAAvx2, _TEXT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `NOT`

```
        lea     r11,[r10+1]
        and     r11,NOT 1                   ; align CountK up to pair count
        mov     r12,GemmU8U8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `neg`

```
        shr     eax,1                       ; align unaligned count to pair count
        neg     rax
        lea     rbx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `next`

```
        mov     rcx,rdi
        lea     rsi,[rsi+r8*4]              ; advance next matrix A by 4 rows
        lea     rdi,[rdi+r11*8]             ; ad...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `number`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## O

### `OWORD`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ordering`

```
;
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `output`

```
;
; Reduce the sums for the four rows of output.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `over`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `overflowing`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## P

### `PTR`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm9,YMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `PaddedMatrixAData`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `PaddedMatrixBData`

```

        PaddedMatrixBData OWORD 2 DUP (?)
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Padding`

```
        SavedXmm9 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountK QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Process`

```
;
; Process 4 rows of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessColumnNUnaligned`

```
        add     r9,16                       ; correct for over-subtract above
        jnz     ProcessColumnNUnaligned

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextColumnLoopM1`

```

ProcessNextColumnLoopM1:
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextColumnLoopM4`

```

ProcessNextColumnLoopM4:
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextColumnN16`

```

ProcessNextColumnN16:
        vpxor   xmm0,xmm0,xmm0              ; clear column accumulators
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextRowLoopN16`

```

ProcessNextRowLoopN16:
        vmovdqu xmm2,XMMWORD PTR [rdx]      ; load 2 rows
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextRowLoopNUnaligned`

```

ProcessNextRowLoopNUnaligned:
        mov     rdx,rsi
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextRowM1`

```

ProcessNextRowM1:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulator
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessNextRowM4`

```

ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulators
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixADataM1`

```
        test    bl,1                        ; (CountK & 1) != 0?
        jz      ProcessPaddedMatrixADataM1
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixADataM4`

```
        test    bl,1                        ; (CountK & 1) != 0?
        jz      ProcessPaddedMatrixADataM4
        lea     r13,[rdx+r8*2]            ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixBDataK1`

```
        test    r9b,1                       ; (CountN & 1) != 0?
        jz      ProcessPaddedMatrixBDataK1
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixBDataK2`

```
        test    r9b,1                       ; (CountN & 1) != 0?
        jz      ProcessPaddedMatrixBDataK2
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessRemainingColumns`

```
        sub     rbx,16
        jb      ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessRemainingColumnsM1`

```
        sub     rbx,16
        jb      ProcessRemainingColumnsM1

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessRemainingColumnsM4`

```
        sub     rbx,16
        jb      ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessRemainingRows`

```
        sub     r9,4
        jb      ProcessRemainingRows

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessRemainingRowsN16`

```
        sub     rbx,2
        jb      ProcessRemainingRowsN16

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ProcessRemainingRowsNUnaligned`

```
        sub     r10,2
        jb      ProcessRemainingRowsNUnaligned

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `packed`

```
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `padded`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `padding`

```
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All pa...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `pair`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `pairs`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `per`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `plus`

```
ProcessNextColumnLoopM4:
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `pop`

```

        pop     r13
        pop     r12
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## Q

### `QGEMM`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `QWORD`

```
        SavedXmm9 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `QgemmU8U8KernelAvx2`

```
;
;   QgemmU8U8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## R

### `Reduce`

```
        add     rbx,16                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ReduceRowSumBufferM1`

```
        add     rbx,16                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM1

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ReduceRowSumBufferM4`

```
        add     rbx,16                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `RowSumBuffer`

```
        CountK QWORD ?
        RowSumBuffer QWORD ?

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `r10`

```
        mov     rsi,rdx
        mov     r10,GemmU8U8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+1]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `r10d`

```

        mov     eax,r10d
        and     eax,15                      ; isolate unaligned count
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `r11`

```
        mov     r10,GemmU8U8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+1]
        and     r11,NOT 1                   ; align CountK up to pa...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `r12`

```
        push_reg rdi
        push_reg r12
        push_reg r13
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `r13`

```
        push_reg r12
        push_reg r13
        alloc_stack (GemmU8U8CopyPackAFrame.SavedR13)
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `r9b`

```
        mov     rbp,rsp                     ; GemmU8U8CopyPackBFrame.PaddedMatrixBData
        test    r9b,8                       ; (CountN & 8) != 0...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rax`

```
        shr     eax,1                       ; align unaligned count to pair count
        neg     rax
        lea     rbx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rcx`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi
        push_reg r12
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rdx`

```
;
;   A (rdx) - Supplies the address of the source matrix.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `receive`

```
;
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `reduce`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `reduction`

```
        vextracti128 xmm1,ymm0,1            ; extract high dwords
        vpaddd  xmm0,xmm0,xmm1              ; reduction
        vphaddd xmm0,xmm0,xm...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `reload`

```
        lea     rdi,[rdi+r11*8]             ; advance next matrix D by 4 rows
        mov     rbx,r10                     ; reload columns remaining
 ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `remaining`

```
        lea     rdi,[rdi+r11*8]             ; advance next matrix D by 4 rows
        mov     rbx,r10                     ; reload columns remaining
 ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `routine`

```
;
; Stack frame layout for the U8U8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `row`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rows`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `rsp`

```
        mov     rsi,rdx
        mov     r10,GemmU8U8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+1]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## S

### `STRUCT`

```

GemmU8U8CopyPackAFrame STRUCT

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedR12`

```
        SavedR13 QWORD ?
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedR13`

```
        Padding QWORD ?
        SavedR13 QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedRdi`

```
        SavedR12 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedXmm6`

```
        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the U8U8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `StoreColumnSumBufferN16`

```
        add     rbx,2                       ; correct for over-subtract above
        jz      StoreColumnSumBufferN16
        vpmovzxbw ymm4,XMMWORD P...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `StoreColumnSumBufferNUnaligned`

```
        add     r10,2
        jz      StoreColumnSumBufferNUnaligned
        mov     rdx,rsi
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Sum0`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Sum1`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Sum2`

```
        vpmaddwd ymm3,ymm3,ymm8
        vphaddd ymm1,ymm2,ymm3              ; reduce and interleave Sum3/Sum2
        vphaddd ymm0,ymm0,ymm1          ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Sum3`

```
        vpmaddwd ymm3,ymm3,ymm8
        vphaddd ymm1,ymm2,ymm3              ; reduce and interleave Sum3/Sum2
        vphaddd ymm0,ymm0,ymm1          ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `Supplies`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `same`

```
;
; The packed buffer has the same data ordering as the source bytes, but CountK
; is aligned up to a multiple of 2 to maintain 32-bit alignment. All ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (GemmU8U8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8U8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8U8CopyP...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `shr`

```
        inc     eax
        shr     eax,1                       ; align unaligned count to pair count
        neg     rax
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `shuffling`

```
;   The kernel can then efficiently broadcast 32-bits from the packed buffer
;   and avoid expensive shuffling inside the kernel.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `signed`

```
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; signed 16-bit accumulators.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `single`

```
;
; Process a single row of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `source`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `stack`

```
        push_reg r13
        alloc_stack (GemmU8U8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8U8CopyPackAFrame.SavedXmm6
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `store`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `sub`

```

        sub     r9,4
        jb      ProcessRemainingRows
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `subtract`

```
        add     rcx,16*2                    ; advance matrix D by 16 words
        sub     rbx,16                      ; subtract columns remaining
  ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `sum`

```
;
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `sums`

```
;
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## T

### `The`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `These`

```
;
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `test`

```
        mov     rbp,rsp                     ; GemmU8U8CopyPackAFrame.PaddedMatrixAData
        test    bl,8                        ; (CountK & 8) != 0...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `than`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `that`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `then`

```
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit values).
;   The kernel can then efficiently broadcast 32-bits from the packed bu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `these`

```
; These 16-bit values are also accumulated into an intermediate per-row
; accumulator. CountK cannot be greater than 128 to avoid overflowing these
; ...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `two`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## U

### `U8U8`

```
;
;   QgemmU8U8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `unaligned`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `using`

```
;
; Process the remaining CountK columns using the zero padded stack buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `values`

```
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit val...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vector`

```
        mov     r12,GemmU8U8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vextracti128`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vmovd`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm9,YMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vmovdqu`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm9,YMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpaddd`

```
        vextracti128 xmm1,ymm0,1            ; extract high dwords
        vpaddd  xmm0,xmm0,xmm1              ; reduce low/high dwords
        vmovdqu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpaddw`

```
        vmovdqu YMMWORD PTR [rax+r11*2],ymm7
        vpaddw  ymm0,ymm0,ymm4              ; accumulate per row along columns
        vpaddw  ymm1,ymm1,...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpcmpeqw`

```
        mov     r12,GemmU8U8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vphaddd`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpmaddwd`

```
ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             ; horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpmaskmovd`

```
        lea     rax,[rcx+r11*4]             ; compute matrix D plus 2 rows
        vpmaskmovd YMMWORD PTR [rcx],ymm9,ymm4
        vpmaskmovd YMMWORD P...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpmovzxbw`

```
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
        vpmovzxbw ymm5,XMMWORD PTR...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrlw  ymm8,ymm8,15                ; generate word vector [0x0001...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw xmm4,xmm2,xmm3           ; interleave row data
        vpunpckhbw xmm3,xmm2,xmm3
        vmovdqu XMMWORD PTR [rcx],xmm4      ; stor...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpunpcklbw`

```
        lea     rdx,[rdx+r8*2]              ; advance matrix B by 2 rows
        vpunpcklbw xmm4,xmm2,xmm3           ; interleave row data
        vpu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vpxor`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8U8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `vzeroupper`

```
ExitRoutine:
        vzeroupper
        movaps  xmm6,GemmU8U8CopyPackAFrame.SavedXmm6[rsp]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## W

### `WORD`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `word`

```
        mov     r12,GemmU8U8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `words`

```
        add     rdx,16                      ; advance matrix A by 16 bytes
        add     rcx,16*2                    ; advance matrix D by 16 words
...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `write`

```
;
; Zero extend the source bytes to 16-bits and write to the packed buffer.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## X

### `XMMWORD`

```
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
        vpmovzxbw ymm5,XMMWORD PTR...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm0`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8U8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm1`

```
        alloc_stack (GemmU8U8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8U8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8U8CopyP...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm2`

```
        vpxor   xmm1,xmm1,xmm1
        vpxor   xmm2,xmm2,xmm2
        vpxor   xmm3,xmm3,xmm3
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm3`

```
        vpxor   xmm2,xmm2,xmm2
        vpxor   xmm3,xmm3,xmm3
        mov     rdx,rsi
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm4`

```
        lea     rdx,[rdx+r8*2]              ; advance matrix B by 2 rows
        vpunpcklbw xmm4,xmm2,xmm3           ; interleave row data
        vpu...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm6`

```
        alloc_stack (GemmU8U8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8U8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8U8CopyP...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,GemmU8U8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8U8CopyPackAFrame.SavedXmm7
        save_xmm128 xmm8,GemmU8U8C...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,GemmU8U8CopyPackAFrame.SavedXmm7
        save_xmm128 xmm8,GemmU8U8CopyPackAFrame.SavedXmm8
        save_xmm128 xmm9,GemmU8U8C...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,GemmU8U8CopyPackAFrame.SavedXmm8
        save_xmm128 xmm9,GemmU8U8CopyPackAFrame.SavedXmm9

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## Y

### `YMMWORD`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm9,YMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm0`

```
        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8U8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
        vmovdqu YMMWORD PTR GemmU8U8Copy...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm1`

```
        vpaddw  ymm0,ymm0,ymm4              ; accumulate per row along columns
        vpaddw  ymm1,ymm1,ymm5
        vpaddw  ymm2,ymm2,ymm6
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm2`

```
        vpaddw  ymm1,ymm1,ymm5
        vpaddw  ymm2,ymm2,ymm6
        vpaddw  ymm3,ymm3,ymm7
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm3`

```
        vpaddw  ymm2,ymm2,ymm6
        vpaddw  ymm3,ymm3,ymm7
        add     rdx,16                      ; advance matrix A by 16 bytes
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm4`

```
        lea     rax,[rdx+r8*2]              ; compute matrix A plus 2 rows
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
        vpmovzxbw ymm5,XMMWORD PTR...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm5`

```
        vpmovzxbw ymm4,XMMWORD PTR [rdx]
        vpmovzxbw ymm5,XMMWORD PTR [rdx+r8]
        vpmovzxbw ymm6,XMMWORD PTR [rax]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm6`

```
        vpmovzxbw ymm5,XMMWORD PTR [rdx+r8]
        vpmovzxbw ymm6,XMMWORD PTR [rax]
        vpmovzxbw ymm7,XMMWORD PTR [rax+r8]
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm7`

```
        vpmovzxbw ymm6,XMMWORD PTR [rax]
        vpmovzxbw ymm7,XMMWORD PTR [rax+r8]
        lea     rax,[rcx+r11*4]             ; compute matrix D pl...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm8`

```
        mov     r12,GemmU8U8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `ymm9`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm9,YMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


## Z

### `Zero`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)

### `zero`

```
;
;   The kernel expects that elements from matrix A have been zero extended to
;   16-bits and padded to a multiple of 32-bits (two pairs of 16-bit v...
```

[↑ Back to docs](QgemmU8U8KernelAvx2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
