# Keywords Index: QgemmU8S8KernelAvx2.asm

**Source:** `third_party/mlas/lib/amd64/QgemmU8S8KernelAvx2.asm`
**Total Keywords:** 324

---


## A

### `AVX2`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `above`

```
ProcessRemainingColumnsM4:
        add     rbx,32                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `accumulate`

```
        vpmaddwd ymm4,ymm4,ymm7             ; horizontal word+word=dword per row
        vpaddd  ymm0,ymm0,ymm4              ; accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `accumulator`

```
ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `accumulators`

```
ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `add`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `address`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `adjust`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `advance`

```
        mov     rcx,rdi
        lea     rsi,[rsi+r8*4]              ; advance next matrix A by 4 rows
        lea     rdi,[rdi+r11*4]             ; ad...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `align`

```
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to quad count
        mov     r12,GemmU8S8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `alloc_stack`

```
        push_reg r13
        alloc_stack (GemmU8S8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8S8CopyPackAFrame.SavedXmm6
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `along`

```
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `and`

```
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to quad count
        mov     r12,GemmU8S8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `asm`

```
;
;   QgemmU8S8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `BIsSigned`

```
        ColumnSumBuffer QWORD ?
        BIsSigned QWORD ?

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `BYTE`

```
        jz      ProcessPaddedMatrixADataM4
        movzx   eax,BYTE PTR [rdx]
        mov     BYTE PTR [rbp],al
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `bit`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `buffer`

```
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `buffers`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `byte`

```
        vmovdqu YMMWORD PTR [rcx+rax],ymm7
        vpmaddubsw ymm4,ymm4,ymm9           ; horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `bytes`

```
        vpaddw  ymm3,ymm3,ymm7
        add     rdx,32                      ; advance matrix A by 32 bytes
        add     rcx,32                      ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## C

### `ColumnSumBuffer`

```
        CountK QWORD ?
        ColumnSumBuffer QWORD ?
        BIsSigned QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Compute`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Copy`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyPackA`

```
;
; Stack frame layout for the U8S8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyPackB`

```
;
; Stack frame layout for the U8S8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan16M1`

```
        test    bl,16                       ; (CountK & 16) != 0?
        jz      CopyRemainingCountKLessThan16M1
        vmovdqu xmm4,XMMWORD PTR [rd...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan16M4`

```
        test    bl,16                       ; (CountK & 16) != 0?
        jz      CopyRemainingCountKLessThan16M4
        vmovdqu xmm4,XMMWORD PTR [rd...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan2M1`

```
        test    bl,2                        ; (CountK & 2) != 0?
        jz      CopyRemainingCountKLessThan2M1
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan2M4`

```
        test    bl,2                        ; (CountK & 2) != 0?
        jz      CopyRemainingCountKLessThan2M4
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan4M1`

```
        test    bl,4                        ; (CountK & 4) != 0?
        jz      CopyRemainingCountKLessThan4M1
        mov     eax,DWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan4M4`

```
        test    bl,4                        ; (CountK & 4) != 0?
        jz      CopyRemainingCountKLessThan4M4
        mov     eax,DWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan8M1`

```
        test    bl,8                        ; (CountK & 8) != 0?
        jz      CopyRemainingCountKLessThan8M1
        mov     rax,QWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountKLessThan8M4`

```
        test    bl,8                        ; (CountK & 8) != 0?
        jz      CopyRemainingCountKLessThan8M4
        mov     rax,QWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan2K4`

```
        test    r9b,2                       ; (CountN & 2) != 0?
        jz      CopyRemainingCountNLessThan2K4
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan2KSmall`

```
        test    r9b,2                       ; (CountN & 2) != 0?
        jz      CopyRemainingCountNLessThan2KSmall
        movzx   eax,WORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan4K4`

```
        test    r9b,4                       ; (CountN & 4) != 0?
        jz      CopyRemainingCountNLessThan4K4
        mov     eax,DWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan4KSmall`

```
        test    r9b,4                       ; (CountN & 4) != 0?
        jz      CopyRemainingCountNLessThan4KSmall
        mov     eax,DWORD PTR [rdx...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan8K4`

```
        test    r9b,8                       ; (CountN & 8) != 0?
        jz      CopyRemainingCountNLessThan8K4
        mov     rax,QWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyRemainingCountNLessThan8KSmall`

```
        test    r9b,8                       ; (CountN & 8) != 0?
        jz      CopyRemainingCountNLessThan8KSmall
        mov     rax,QWORD PTR [rdx...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CopyUnalignedRowLoop`

```

CopyUnalignedRowLoop:
        lea     rdi,[rbp+16]                ; advance next padded buffer by 16 bytes
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CountK`

```
        PreviousP4Home QWORD ?
        CountK QWORD ?
        RowSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CountM`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `CountN`

```
;
;   CountN (r9) - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `clear`

```
ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `cmp`

```
        mov     r12,GemmU8S8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `column`

```
;
;   CountK - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `columns`

```
;
;   CountK - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `compute`

```
        vpxor   xmm3,xmm3,xmm3
        lea     r13,[r8+r8*2]               ; compute lda * 3
        lea     rax,[r11+r11*2]             ; compute out...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `conditional`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `copies`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `copy`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `correct`

```
ProcessRemainingColumnsM4:
        add     rbx,32                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `count`

```
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to quad count
        mov     r12,GemmU8S8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## D

### `DUP`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `DWORD`

```
        jz      CopyRemainingCountKLessThan4M4
        mov     eax,DWORD PTR [rdx]
        mov     DWORD PTR [rbp],eax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `DoneCopyRemainingCountNKSmall`

```
        test    r9b,1                       ; (CountN & 1) != 0?
        jz      DoneCopyRemainingCountNKSmall
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `data`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `dec`

```
        add     r12,4                       ; advance row sum buffer by 1 dword
        dec     r9                          ; decrement rows remaining...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `decrement`

```
        add     r12,4                       ; advance row sum buffer by 1 dword
        dec     r9                          ; decrement rows remaining...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `destination`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `dword`

```
ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             ; horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `dwords`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## E

### `END`

```

GemmU8S8CopyPackAFrame ENDS

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ENDS`

```

GemmU8S8CopyPackAFrame ENDS

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ExitRoutine`

```
        add     r9,4                        ; correct for over-subtract above
        jz      ExitRoutine

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `each`

```
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `eax`

```

        mov     eax,r10d
        and     eax,15                      ; isolate unaligned count
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ebx`

```
        vmovaps xmm5,xmm9
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK &...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `elements`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `else`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `errnz`

```
CopyRemainingCountKLessThan16M4:
.errnz  GemmU8S8CopyPackAFrame.PaddedMatrixAData
        mov     rbp,rsp                     ; GemmU8S8CopyPackAFrame...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `extract`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## F

### `false`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `flip`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `four`

```
;
; Reduce the sums for the four rows of output.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the U8S8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `from`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## G

### `GemmU8S8CopyPackAFrame`

```

GemmU8S8CopyPackAFrame STRUCT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `GemmU8S8CopyPackBFrame`

```

GemmU8S8CopyPackBFrame STRUCT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `generate`

```
        mov     r12,GemmU8S8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## H

### `has`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `high`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `horizontal`

```
        vmovdqu YMMWORD PTR [rcx+rax],ymm7
        vpmaddubsw ymm4,ymm4,ymm9           ; horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `InterleaveRowDataN16`

```

InterleaveRowDataN16:
        vpunpcklbw xmm6,xmm2,xmm3           ; interleave row data
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `initialize`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `input`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `interleave`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `interleaved`

```
        vpxor   ymm2,ymm2,ymm9
        vmovdqu YMMWORD PTR [rcx],ymm4      ; store interleaved rows
        vmovdqu YMMWORD PTR [rcx+32],ymm2
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `isolate`

```
        mov     eax,r10d
        and     eax,15                      ; isolate unaligned count
        add     eax,3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## J

### `jae`

```
        sub     rbx,32                      ; subtract columns remaining
        jae     ProcessNextColumnLoopM4

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `jmp`

```
        vmovdqu xmm4,XMMWORD PTR [rdx+r8*2]
        jmp     InterleaveRowDataN16

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `jnz`

```
        dec     r9                          ; decrement rows remaining
        jnz     ProcessNextRowM1

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## K

### `kernels`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the U8S8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `lda`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ldb`

```
;
;   ldb (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `lea`

```
        mov     r10,GemmU8S8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to qu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `less`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `load`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `loop`

```
;
; Process 4 rows of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `low`

```
        vextracti128 xmm1,ymm0,1            ; extract high dwords
        vpaddd  xmm0,xmm0,xmm1              ; reduce low/high dwords
        vmovdqu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `MlasGemmU8S8CopyPackAAvx2`

```

        NESTED_ENTRY MlasGemmU8S8CopyPackAAvx2, _TEXT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `MlasGemmU8S8CopyPackBAvx2`

```

        NESTED_ENTRY MlasGemmU8S8CopyPackBAvx2, _TEXT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `mask`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `more`

```
        vmovaps xmm5,xmm9
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK &...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `mov`

```

        mov     rdi,rcx
        mov     rsi,rdx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm6,GemmU8S8CopyPackAFrame.SavedXmm6[rsp]
        movaps  xmm7,GemmU8S8CopyPackAFrame.SavedXmm7[rsp]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `movzx`

```
        jz      CopyRemainingCountKLessThan2M4
        movzx   eax,WORD PTR [rdx]
        mov     WORD PTR [rbp],ax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasGemmU8S8CopyPackAAvx2, _TEXT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemmU8S8CopyPackAAvx2, _TEXT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `NOT`

```
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to quad count
        mov     r12,GemmU8S8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `neg`

```
        shr     eax,2                       ; align unaligned count to quad count
        neg     rax
        lea     rbx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `next`

```
        mov     rcx,rdi
        lea     rsi,[rsi+r8*4]              ; advance next matrix A by 4 rows
        lea     rdi,[rdi+r11*4]             ; ad...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `number`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## O

### `OWORD`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `optionally`

```
        vinserti128 ymm2,ymm2,xmm3,1
        vpxor   ymm4,ymm4,ymm9              ; optionally adjust unsigned data
        vpxor   ymm2,ymm2,ymm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `output`

```
        lea     r13,[r8+r8*2]               ; compute lda * 3
        lea     rax,[r11+r11*2]             ; compute output stride * 3
        mov     ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `over`

```
ProcessRemainingColumnsM4:
        add     rbx,32                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## P

### `PTR`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `PaddedMatrixAData`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `PaddedMatrixBData`

```

        PaddedMatrixBData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Padding`

```
        SavedXmm10 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountK QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Process`

```
;
; Process 4 rows of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessColumnNUnaligned`

```
        add     r9,16                       ; correct for over-subtract above
        jnz     ProcessColumnNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextColumnLoopM1`

```

ProcessNextColumnLoopM1:
        vmovdqu ymm4,YMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextColumnLoopM4`

```

ProcessNextColumnLoopM4:
        vmovdqu ymm4,YMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextColumnN16`

```

ProcessNextColumnN16:
        vpxor   xmm0,xmm0,xmm0              ; clear column accumulators
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextRowLoopN16`

```

ProcessNextRowLoopN16:
        vmovdqu xmm2,XMMWORD PTR [rdx]      ; load 4 rows
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextRowLoopNUnaligned`

```

ProcessNextRowLoopNUnaligned:
        mov     rdx,rsi
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextRowM1`

```

ProcessNextRowM1:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulator
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessNextRowM4`

```

ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              ; clear row accumulators
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixADataM1`

```
        test    bl,1                        ; (CountK & 1) != 0?
        jz      ProcessPaddedMatrixADataM1
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixADataM4`

```
        test    bl,1                        ; (CountK & 1) != 0?
        jz      ProcessPaddedMatrixADataM4
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessPaddedMatrixBData`

```
        test    r9b,1                       ; (CountN & 1) != 0?
        jz      ProcessPaddedMatrixBData
        movzx   eax,BYTE PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessRemainingColumns`

```
        sub     rbx,32
        jb      ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessRemainingColumnsM1`

```
        sub     rbx,32
        jb      ProcessRemainingColumnsM1

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessRemainingColumnsM4`

```
        sub     rbx,32
        jb      ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessRemainingRows`

```
        sub     r9,4
        jb      ProcessRemainingRows

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessRemainingRowsN16`

```
        sub     rbx,4
        jb      ProcessRemainingRowsN16

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ProcessRemainingRowsNUnaligned`

```
        sub     r10,4
        jb      ProcessRemainingRowsNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `packed`

```
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `padded`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `per`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `plus`

```
        vmovdqu xmm7,XMMWORD PTR GemmU8S8CopyPackAFrame.PaddedMatrixAData[rsp+48]
        lea     rax,[rcx+r11*2]             ; compute matrix D plus ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `pop`

```

        pop     r13
        pop     r12
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## Q

### `QGEMM`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `QWORD`

```
        SavedXmm10 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `QgemmU8S8KernelAvx2`

```
;
;   QgemmU8S8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `quad`

```
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to quad count
        mov     r12,GemmU8S8CopyPackAFrame.Row...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## R

### `Reduce`

```
        add     rbx,32                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
        test    bl,16              ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ReduceRowSumBufferM1`

```
        add     rbx,32                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM1
        test    bl,16              ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ReduceRowSumBufferM4`

```
        add     rbx,32                      ; correct for over-subtract above
        jz      ReduceRowSumBufferM4
        test    bl,16              ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `RowSumBuffer`

```
        CountK QWORD ?
        RowSumBuffer QWORD ?

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r10`

```
        mov     rsi,rdx
        mov     r10,GemmU8S8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+3]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r10b`

```
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK & 2) != 0?
        jz      ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r10d`

```

        mov     eax,r10d
        and     eax,15                      ; isolate unaligned count
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r11`

```
        mov     r10,GemmU8S8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+3]
        and     r11,NOT 3                   ; align CountK up to qu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r12`

```
        push_reg rdi
        push_reg r12
        push_reg r13
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r13`

```
        push_reg r12
        push_reg r13
        alloc_stack (GemmU8S8CopyPackAFrame.SavedR13)
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `r9b`

```
        mov     rbp,rsp                     ; GemmU8S8CopyPackBFrame.PaddedMatrixBData
        test    r9b,8                       ; (CountN & 8) != 0...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rax`

```
        shr     eax,2                       ; align unaligned count to quad count
        neg     rax
        lea     rbx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rcx`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi
        push_reg r12
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rdx`

```
;
;   A (rdx) - Supplies the address of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `receive`

```
;
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `reduce`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `reduction`

```
        vextracti128 xmm1,ymm0,1            ; extract high dwords
        vpaddd  xmm0,xmm0,xmm1              ; reduction
        vphaddd xmm0,xmm0,xm...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `reload`

```
        lea     rdi,[rdi+r11*4]             ; advance next matrix D by 4 rows
        mov     rbx,r10                     ; reload columns remaining
 ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `remaining`

```
        lea     rdi,[rdi+r11*4]             ; advance next matrix D by 4 rows
        mov     rbx,r10                     ; reload columns remaining
 ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `routine`

```
;
; Stack frame layout for the U8S8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `row`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rows`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `rsp`

```
        mov     rsi,rdx
        mov     r10,GemmU8S8CopyPackAFrame.CountK[rsp]
        lea     r11,[r10+3]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## S

### `STRUCT`

```

GemmU8S8CopyPackAFrame STRUCT

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedR12`

```
        SavedR13 QWORD ?
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedR13`

```
        Padding QWORD ?
        SavedR13 QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedRdi`

```
        SavedR12 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedXmm6`

```
        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `SkipUnsignedBitFlipVector`

```
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
        jnz     SkipUnsignedBitFlipVector
        vpsllw  ymm9,ymm8,7                ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the U8S8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `StoreColumnSumBufferN16`

```
        add     rbx,4                       ; correct for over-subtract above
        jz      StoreColumnSumBufferN16
        vmovdqu xmm2,XMMWORD PTR...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `StoreColumnSumBufferNUnaligned`

```
        add     r10,4
        jz      StoreColumnSumBufferNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Sum0`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Sum1`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Sum2`

```
        vpmaddwd ymm3,ymm3,ymm8
        vphaddd ymm1,ymm2,ymm3              ; reduce and interleave Sum3/Sum2
        vphaddd ymm0,ymm0,ymm1          ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Sum3`

```
        vpmaddwd ymm3,ymm3,ymm8
        vphaddd ymm1,ymm2,ymm3              ; reduce and interleave Sum3/Sum2
        vphaddd ymm0,ymm0,ymm1          ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `Supplies`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (GemmU8S8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8S8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8S8CopyP...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `shr`

```
        add     eax,3
        shr     eax,2                       ; align unaligned count to quad count
        neg     rax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `signed`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `single`

```
;
; Process a single row of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `source`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `stack`

```
        push_reg r13
        alloc_stack (GemmU8S8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8S8CopyPackAFrame.SavedXmm6
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `store`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `stride`

```
        lea     r13,[r8+r8*2]               ; compute lda * 3
        lea     rax,[r11+r11*2]             ; compute output stride * 3
        mov     ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `sub`

```

        sub     r9,4
        jb      ProcessRemainingRows
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `subtract`

```
        add     rcx,32                      ; advance matrix D by 32 bytes
        sub     rbx,32                      ; subtract columns remaining
  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `sum`

```
;
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `sums`

```
;
;   RowSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `test`

```
        jz      ReduceRowSumBufferM4
        test    bl,16                       ; (CountK & 16) != 0?
        jz      CopyRemainingCountKLessThan16M4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `than`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `true`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## U

### `U8S8`

```
;
;   QgemmU8S8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `unaligned`

```
;
; Compute the conditional load/store mask for an unaligned CountK.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `unsigned`

```
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `using`

```
;
; Process the remaining CountK columns using the zero padded stack buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vector`

```
        mov     r12,GemmU8S8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vextracti128`

```
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            ; extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vinserti128`

```
        vpunpckhwd xmm3,xmm3,xmm5
        vinserti128 ymm4,ymm4,xmm6,1
        vinserti128 ymm2,ymm2,xmm3,1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vmovaps`

```
        vmovdqu xmm2,XMMWORD PTR [rdx]
        vmovaps xmm3,xmm9
        vmovaps xmm4,xmm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vmovd`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vmovdqu`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpaddd`

```
        vextracti128 xmm1,ymm0,1            ; extract high dwords
        vpaddd  xmm0,xmm0,xmm1              ; reduce low/high dwords
        vmovdqu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpaddw`

```
        vpmaddubsw ymm4,ymm4,ymm9           ; horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,ymm4              ; add words to row accumul...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpcmpeqw`

```
        mov     r12,GemmU8S8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vphaddd`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              ; reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpmaddubsw`

```
        vmovdqu YMMWORD PTR [rcx+rax],ymm7
        vpmaddubsw ymm4,ymm4,ymm9           ; horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpmaddwd`

```
ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             ; horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpmaskmovd`

```
        lea     rax,[rcx+r11*2]             ; compute matrix D plus 2 rows
        vpmaskmovd XMMWORD PTR [rcx],xmm10,xmm4
        vpmaskmovd XMMWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpor`

```
        vpsllw  ymm9,ymm8,8                 ; generate word vector [0x0100]
        vpor    ymm9,ymm8,ymm9              ; generate word vector [0x0101...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpsllw`

```
        vpsrlw  ymm8,ymm8,15                ; generate word vector [0x0001]
        vpsllw  ymm9,ymm8,8                 ; generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrlw  ymm8,ymm8,15                ; generate word vector [0x0001...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw xmm6,xmm2,xmm3           ; interleave row data
        vpunpckhbw xmm3,xmm2,xmm3
        vpunpcklbw xmm2,xmm4,xmm5
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd xmm4,xmm6,xmm2
        vpunpckhwd xmm6,xmm6,xmm2
        vpunpcklwd xmm2,xmm3,xmm5
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpunpcklbw`

```
InterleaveRowDataN16:
        vpunpcklbw xmm6,xmm2,xmm3           ; interleave row data
        vpunpckhbw xmm3,xmm2,xmm3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw xmm5,xmm4,xmm5
        vpunpcklwd xmm4,xmm6,xmm2
        vpunpckhwd xmm6,xmm6,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vpxor`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8S8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `vzeroupper`

```
ExitRoutine:
        vzeroupper
        movaps  xmm6,GemmU8S8CopyPackAFrame.SavedXmm6[rsp]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## W

### `WORD`

```

        PaddedMatrixAData OWORD 4 DUP (?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `where`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `word`

```
        mov     r12,GemmU8S8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `words`

```
        vpmaddubsw ymm4,ymm4,ymm9           ; horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,ymm4              ; add words to row accumul...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## X

### `XMMWORD`

```
        lea     rbx,MlasMaskMoveTableAvx+8*4
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm0`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8S8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm1`

```
        alloc_stack (GemmU8S8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8S8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8S8CopyP...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,GemmU8S8CopyPackAFrame.SavedXmm9
        save_xmm128 xmm10,GemmU8S8CopyPackAFrame.SavedXmm10

```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm2`

```
        vpxor   xmm1,xmm1,xmm1
        vpxor   xmm2,xmm2,xmm2
        vpxor   xmm3,xmm3,xmm3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm3`

```
        vpxor   xmm2,xmm2,xmm2
        vpxor   xmm3,xmm3,xmm3
        lea     r13,[r8+r8*2]               ; compute lda * 3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm4`

```
        jz      CopyRemainingCountKLessThan16M4
        vmovdqu xmm4,XMMWORD PTR [rdx]
        vmovdqu xmm5,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm5`

```
        vmovdqu xmm4,XMMWORD PTR [rdx]
        vmovdqu xmm5,XMMWORD PTR [rdx+r8]
        vmovdqu xmm6,XMMWORD PTR [rdx+r8*2]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm6`

```
        alloc_stack (GemmU8S8CopyPackAFrame.SavedR13)
        save_xmm128 xmm6,GemmU8S8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8S8CopyP...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,GemmU8S8CopyPackAFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8S8CopyPackAFrame.SavedXmm7
        save_xmm128 xmm8,GemmU8S8C...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,GemmU8S8CopyPackAFrame.SavedXmm7
        save_xmm128 xmm8,GemmU8S8CopyPackAFrame.SavedXmm8
        save_xmm128 xmm9,GemmU8S8C...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,GemmU8S8CopyPackAFrame.SavedXmm8
        save_xmm128 xmm9,GemmU8S8CopyPackAFrame.SavedXmm9
        save_xmm128 xmm10,GemmU8S8...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `xor`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8S8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## Y

### `YMMWORD`

```
        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8S8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
        vmovdqu YMMWORD PTR GemmU8S8Copy...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm0`

```
        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR GemmU8S8CopyPackAFrame.PaddedMatrixAData[rsp],ymm0
        vmovdqu YMMWORD PTR GemmU8S8Copy...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm1`

```
        vpmaddubsw ymm5,ymm5,ymm9
        vpaddw  ymm1,ymm1,ymm5
        vpmaddubsw ymm6,ymm6,ymm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm2`

```
        vpmaddubsw ymm6,ymm6,ymm9
        vpaddw  ymm2,ymm2,ymm6
        vpmaddubsw ymm7,ymm7,ymm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm3`

```
        vpmaddubsw ymm7,ymm7,ymm9
        vpaddw  ymm3,ymm3,ymm7
        add     rdx,32                      ; advance matrix A by 32 bytes
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm4`

```
ProcessNextColumnLoopM4:
        vmovdqu ymm4,YMMWORD PTR [rdx]
        vmovdqu ymm5,YMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm5`

```
        vmovdqu ymm4,YMMWORD PTR [rdx]
        vmovdqu ymm5,YMMWORD PTR [rdx+r8]
        vmovdqu ymm6,YMMWORD PTR [rdx+r8*2]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm6`

```
        vmovdqu ymm5,YMMWORD PTR [rdx+r8]
        vmovdqu ymm6,YMMWORD PTR [rdx+r8*2]
        vmovdqu ymm7,YMMWORD PTR [rdx+r13]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm7`

```
        vmovdqu ymm6,YMMWORD PTR [rdx+r8*2]
        vmovdqu ymm7,YMMWORD PTR [rdx+r13]
        vmovdqu YMMWORD PTR [rcx],ymm4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm8`

```
        mov     r12,GemmU8S8CopyPackAFrame.RowSumBuffer[rsp]
        vpcmpeqw ymm8,ymm8,ymm8             ; generate word vector [0xFFFF]
        vpsrl...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `ymm9`

```
        vpsrlw  ymm8,ymm8,15                ; generate word vector [0x0001]
        vpsllw  ymm9,ymm8,8                 ; generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


## Z

### `Zero`

```
;
; Zero initialize the padded stack buffers.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)

### `zero`

```
;
; Copy the unaligned CountK columns to a zero padded stack buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAvx2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
