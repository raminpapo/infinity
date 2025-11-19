# Keywords Index: QgemmU8S8KernelAvx2.S

**Source:** `third_party/mlas/lib/x86_64/QgemmU8S8KernelAvx2.S`
**Total Keywords:** 306

---


## A

### `AVX2`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `above`

```
.LCopyPackA.ProcessRemainingColumnsM4:
        add     rbx,32                      # correct for over-subtract above
        jz      .LCopyPackA.Reduc...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `accumulate`

```
        vpmaddubsw ymm4,ymm4,ymm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,ymm4              # accumulate per row along...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `accumulator`

```
.LCopyPackA.ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              # clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `accumulators`

```
.LCopyPackA.ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              # clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `add`

```

        .equ    .LGemmU8S8CopyPackAFrame_PaddedMatrixAData, -72
        .equ    .LGemmU8S8CopyPackAFrame_Padding, -8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `address`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `adjust`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `advance`

```
        mov     rcx,rdi
        lea     rsi,[rsi+r10*4]             # advance next matrix A by 4 rows
        lea     rdi,[rdi+r12*4]             # ad...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `align`

```
        lea     r12,[r8+3]
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # g...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `along`

```
    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
        by the zero poi...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `and`

```
        lea     r12,[r8+3]
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # g...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## B

### `BIsSigned`

```
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 16
        .equ    .LGemmU8S8CopyPackBFrame_BIsSigned, 24

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `BYTE`

```
        jz      .LCopyPackA.ProcessPaddedMatrixADataM4
        movzx   eax,BYTE PTR [rdx]
        mov     BYTE PTR [rbp],al
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `bit`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `buffer`

```
    This routine copies elements from the source matrix to the destination
    packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `buffers`

```
//
// Zero initialize the padded stack buffers.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `byte`

```
        vmovdqu YMMWORD PTR [rcx+rax],ymm7
        vpmaddubsw ymm4,ymm4,ymm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `bytes`

```
        vpaddw  ymm3,ymm3,ymm7
        add     rdx,32                      # advance matrix A by 32 bytes
        add     rcx,32                      ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## C

### `C_UNDERSCORE`

```
        neg     rax
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ColumnSumBuffer`

```

    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Compute`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyPackA`

```
//
// Stack frame layout for the U8S8 CopyPackA routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyPackB`

```
//
// Stack frame layout for the U8S8 CopyPackB routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan16M1`

```
        test    bl,16                       # (CountK & 16) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan16M1
        vmovdqu xmm4,XMM...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan16M4`

```
        test    bl,16                       # (CountK & 16) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan16M4
        vmovdqu xmm4,XMM...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan2M1`

```
        test    bl,2                        # (CountK & 2) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan2M1
        movzx   eax,WORD P...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan2M4`

```
        test    bl,2                        # (CountK & 2) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan2M4
        movzx   eax,WORD P...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan4M1`

```
        test    bl,4                        # (CountK & 4) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan4M1
        mov     eax,DWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan4M4`

```
        test    bl,4                        # (CountK & 4) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan4M4
        mov     eax,DWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan8M1`

```
        test    bl,8                        # (CountK & 8) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan8M1
        mov     rax,QWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountKLessThan8M4`

```
        test    bl,8                        # (CountK & 8) != 0?
        jz      .LCopyPackA.CopyRemainingCountKLessThan8M4
        mov     rax,QWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountNLessThan2K4`

```
        test    cl,2                        # (CountN & 2) != 0?
        jz      .LCopyPackB.CopyRemainingCountNLessThan2K4
        movzx   eax,WORD P...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountNLessThan2KSmall`

```
        test    cl,2                      # (CountN & 2) != 0?
        jz      .LCopyPackB.CopyRemainingCountNLessThan2KSmall
        movzx   eax,WORD...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountNLessThan4K4`

```
        test    cl,4                        # (CountN & 4) != 0?
        jz      .LCopyPackB.CopyRemainingCountNLessThan4K4
        mov     eax,DWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountNLessThan4KSmall`

```
        test    cl,4                        # (CountN & 4) != 0?
        jz      .LCopyPackB.CopyRemainingCountNLessThan4KSmall
        mov     eax,DW...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountNLessThan8K4`

```
        test    cl,8                        # (CountN & 8) != 0?
        jz      .LCopyPackB.CopyRemainingCountNLessThan8K4
        mov     rax,QWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyRemainingCountNLessThan8KSmall`

```
        test    cl,8                        # (CountN & 8) != 0?
        jz      .LCopyPackB.CopyRemainingCountNLessThan8KSmall
        mov     rax,QW...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CopyUnalignedRowLoop`

```

.LCopyPackB.CopyUnalignedRowLoop:
        lea     r11,[rbp+16]                # advance next padded buffer by 16 bytes
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CountK`

```

    CountK (r8) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CountM`

```

    CountM (rcx) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `CountN`

```

    CountN (rcx) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `clear`

```
.LCopyPackA.ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              # clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `cmp`

```
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `column`

```

    CountK (r8) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `columns`

```

    CountK (r8) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `compute`

```
        vpxor   xmm3,xmm3,xmm3
        lea     r13,[r10+r10*2]             # compute ldb * 3
        lea     rax,[r12+r12*2]             # compute out...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `conditional`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `copies`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `copy`

```

    CountM (rcx) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `correct`

```
.LCopyPackA.ProcessRemainingColumnsM4:
        add     rbx,32                      # correct for over-subtract above
        jz      .LCopyPackA.Reduc...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `count`

```
        lea     r12,[r8+3]
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # g...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## D

### `DWORD`

```
        jz      .LCopyPackA.CopyRemainingCountKLessThan4M4
        mov     eax,DWORD PTR [rdx]
        mov     DWORD PTR [rbp],eax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `DoneCopyRemainingCountNKSmall`

```
        test    cl,1                        # (CountN & 1) != 0?
        jz      .LCopyPackB.DoneCopyRemainingCountNKSmall
        movzx   eax,BYTE PT...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `data`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `dec`

```
        add     r9,4                        # advance row sum buffer by 1 dword
        dec     r11                         # decrement rows remaining...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `decrement`

```
        add     r9,4                        # advance row sum buffer by 1 dword
        dec     r11                         # decrement rows remaining...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `destination`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `dword`

```
.LCopyPackA.ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             # horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `dwords`

```
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            # extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## E

### `ExitRoutine`

```
        add     r11,4                       # correct for over-subtract above
        jz      .LCopyPackA.ExitRoutine

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `each`

```
    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
        by the zero poi...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `eax`

```

        mov     eax,r8d
        and     eax,15                      # isolate unaligned count
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ebx`

```
        vmovaps xmm5,xmm9
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK &...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `elements`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `else`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `equ`

```

        .equ    .LGemmU8S8CopyPackAFrame_PaddedMatrixAData, -72
        .equ    .LGemmU8S8CopyPackAFrame_Padding, -8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `extract`

```
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            # extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmU8S8CopyPackAAvx2

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `false`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `flip`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `four`

```
//
// Reduce the sums for the four rows of output.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `frame`

```
//
// Stack frame layout for the U8S8 CopyPackA routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `from`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## G

### `generate`

```
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## H

### `has`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `high`

```
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            # extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `horizontal`

```
        vmovdqu YMMWORD PTR [rcx+rax],ymm7
        vpmaddubsw ymm4,ymm4,ymm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## I

### `InterleaveRowDataN16`

```

.LCopyPackB.InterleaveRowDataN16:
        vpunpcklbw xmm6,xmm2,xmm3           # interleave row data
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `implementation`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `initialize`

```
//
// Zero initialize the padded stack buffers.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `input`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `instructions`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `interleave`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `interleaved`

```
        vpxor   ymm2,ymm2,ymm9
        vmovdqu YMMWORD PTR [rdi],ymm4      # store interleaved rows
        vmovdqu YMMWORD PTR [rdi+32],ymm2
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `isolate`

```
        mov     eax,r8d
        and     eax,15                      # isolate unaligned count
        add     eax,3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## J

### `jae`

```
        sub     rbx,32                      # subtract columns remaining
        jae     .LCopyPackA.ProcessNextColumnLoopM4

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `jmp`

```
        vmovdqu xmm4,XMMWORD PTR [rdx+r10*2]
        jmp     .LCopyPackB.InterleaveRowDataN16

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `jnz`

```
        dec     r11                         # decrement rows remaining
        jnz     .LCopyPackA.ProcessNextRowM1

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## K

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## L

### `LCopyPackA`

```
        sub     r11,4
        jb      .LCopyPackA.ProcessRemainingRows

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LCopyPackB`

```
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
        jnz     .LCopyPackB.SkipUnsignedBitFlipVector
        vpsllw  ymm9,ymm8,7  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_PaddedMatrixAData`

```

        .equ    .LGemmU8S8CopyPackAFrame_PaddedMatrixAData, -72
        .equ    .LGemmU8S8CopyPackAFrame_Padding, -8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_Padding`

```
        .equ    .LGemmU8S8CopyPackAFrame_PaddedMatrixAData, -72
        .equ    .LGemmU8S8CopyPackAFrame_Padding, -8
        .equ    .LGemmU8S8CopyPac...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_ReturnAddress`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbp, 24
        .equ    .LGemmU8S8CopyPackAFrame_ReturnAddress, 32

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedR12`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedR13, 0
        .equ    .LGemmU8S8CopyPackAFrame_SavedR12, 8
        .equ    .LGemmU8S8CopyPackAFrame_Sav...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedR13`

```
        .equ    .LGemmU8S8CopyPackAFrame_Padding, -8
        .equ    .LGemmU8S8CopyPackAFrame_SavedR13, 0
        .equ    .LGemmU8S8CopyPackAFrame_Sav...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedRbp`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbx, 16
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbp, 24
        .equ    .LGemmU8S8CopyPackAFrame_R...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedRbx`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedR12, 8
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbx, 16
        .equ    .LGemmU8S8CopyPackAFrame_Sa...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackBFrame_BIsSigned`

```
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 16
        .equ    .LGemmU8S8CopyPackBFrame_BIsSigned, 24

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackBFrame_PaddedMatrixBData`

```

        .equ    .LGemmU8S8CopyPackBFrame_PaddedMatrixBData, -72
        .equ    .LGemmU8S8CopyPackBFrame_Padding, -8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackBFrame_Padding`

```
        .equ    .LGemmU8S8CopyPackBFrame_PaddedMatrixBData, -72
        .equ    .LGemmU8S8CopyPackBFrame_Padding, -8
        .equ    .LGemmU8S8CopyPac...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackBFrame_ReturnAddress`

```
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbp, 8
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 16
        .equ    .LGemmU8S8CopyPackBFra...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackBFrame_SavedRbp`

```
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbx, 0
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbp, 8
        .equ    .LGemmU8S8CopyPackBFrame_Ret...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `LGemmU8S8CopyPackBFrame_SavedRbx`

```
        .equ    .LGemmU8S8CopyPackBFrame_Padding, -8
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbx, 0
        .equ    .LGemmU8S8CopyPackBFrame_Sav...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `layout`

```
//
// Stack frame layout for the U8S8 CopyPackA routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `lda`

```

    lda (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ldb`

```
        vpxor   xmm3,xmm3,xmm3
        lea     r13,[r10+r10*2]             # compute ldb * 3
        lea     rax,[r12+r12*2]             # compute out...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `lea`

```
        mov     r11,rcx
        lea     r12,[r8+3]
        and     r12,NOT 3                   # align CountK up to quad count
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `less`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `load`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `loop`

```
//
// Process 4 rows of matrix A in a loop.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `low`

```
        vextracti128 xmm1,ymm0,1            # extract high dwords
        vpaddd  xmm0,xmm0,xmm1              # reduce low/high dwords
        vmovdqu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `MlasGemmU8S8CopyPackAAvx2`

```

        FUNCTION_ENTRY MlasGemmU8S8CopyPackAAvx2

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `MlasGemmU8S8CopyPackBAvx2`

```

        FUNCTION_ENTRY MlasGemmU8S8CopyPackBAvx2

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     rax
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `mask`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `more`

```
        vmovaps xmm5,xmm9
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK &...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `mov`

```

        mov     r10,rdx
        mov     r11,rcx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `movzx`

```
        jz      .LCopyPackA.CopyRemainingCountKLessThan2M4
        movzx   eax,WORD PTR [rdx]
        mov     WORD PTR [rbp],ax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## N

### `NOT`

```
        lea     r12,[r8+3]
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # g...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `neg`

```
        shr     eax,2                       # align unaligned count to quad count
        neg     rax
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTab...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `next`

```
        mov     rcx,rdi
        lea     rsi,[rsi+r10*4]             # advance next matrix A by 4 rows
        lea     rdi,[rdi+r12*4]             # ad...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `number`

```

    lda (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## O

### `offset`

```
        of the elements along each of the rows.
        by the zero point offset.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `optionally`

```
        vinserti128 ymm2,ymm2,xmm3,1
        vpxor   ymm4,ymm4,ymm9              # optionally adjust unsigned data
        vpxor   ymm2,ymm2,ymm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `output`

```
        lea     r13,[r10+r10*2]             # compute ldb * 3
        lea     rax,[r12+r12*2]             # compute output stride * 3
        mov     ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `over`

```
.LCopyPackA.ProcessRemainingColumnsM4:
        add     rbx,32                      # correct for over-subtract above
        jz      .LCopyPackA.Reduc...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## P

### `PTR`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Process`

```
//
// Process 4 rows of matrix A in a loop.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessColumnNUnaligned`

```
        add     rcx,16                      # correct for over-subtract above
        jnz     .LCopyPackB.ProcessColumnNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextColumnLoopM1`

```

.LCopyPackA.ProcessNextColumnLoopM1:
        vmovdqu ymm4,YMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextColumnLoopM4`

```

.LCopyPackA.ProcessNextColumnLoopM4:
        vmovdqu ymm4,YMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextColumnN16`

```

.LCopyPackB.ProcessNextColumnN16:
        vpxor   xmm0,xmm0,xmm0              # clear column accumulators
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextRowLoopN16`

```

.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu xmm2,XMMWORD PTR [rdx]      # load 4 rows
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextRowLoopNUnaligned`

```

.LCopyPackB.ProcessNextRowLoopNUnaligned:
        mov     rdx,rsi
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextRowM1`

```

.LCopyPackA.ProcessNextRowM1:
        vpxor   xmm0,xmm0,xmm0              # clear row accumulator
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessNextRowM4`

```

.LCopyPackA.ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0              # clear row accumulators
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessPaddedMatrixADataM1`

```
        test    bl,1                        # (CountK & 1) != 0?
        jz      .LCopyPackA.ProcessPaddedMatrixADataM1
        movzx   eax,BYTE PTR [...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessPaddedMatrixADataM4`

```
        test    bl,1                        # (CountK & 1) != 0?
        jz      .LCopyPackA.ProcessPaddedMatrixADataM4
        movzx   eax,BYTE PTR [...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessPaddedMatrixBData`

```
        test    cl,1                        # (CountN & 1) != 0?
        jz      .LCopyPackB.ProcessPaddedMatrixBData
        movzx   eax,BYTE PTR [rd...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessRemainingColumns`

```
        sub     rbx,32
        jb      .LCopyPackA.ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessRemainingColumnsM1`

```
        sub     rbx,32
        jb      .LCopyPackA.ProcessRemainingColumnsM1

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessRemainingColumnsM4`

```
        sub     rbx,32
        jb      .LCopyPackA.ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessRemainingRows`

```
        sub     r11,4
        jb      .LCopyPackA.ProcessRemainingRows

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessRemainingRowsN16`

```
        sub     rbx,4
        jb      .LCopyPackB.ProcessRemainingRowsN16

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ProcessRemainingRowsNUnaligned`

```
        sub     r8,4
        jb      .LCopyPackB.ProcessRemainingRowsNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `packed`

```
    This routine copies elements from the source matrix to the destination
    packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `padded`

```
//
// Zero initialize the padded stack buffers.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `per`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `plus`

```
        vmovdqu xmm7,XMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp+48]
        lea     rax,[rcx+r12*2]             # compute matrix D plu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `point`

```
        of the elements along each of the rows.
        by the zero point offset.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `pop`

```

        pop     r13
        pop     r12
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `QWORD`

```
        jz      .LCopyPackA.CopyRemainingCountKLessThan8M4
        mov     rax,QWORD PTR [rdx]
        mov     QWORD PTR [rbp],rax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `QgemmU8S8KernelAvx2`

```

    QgemmU8S8KernelAvx2.s

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `quad`

```
        lea     r12,[r8+3]
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # g...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## R

### `Reduce`

```
        add     rbx,32                      # correct for over-subtract above
        jz      .LCopyPackA.ReduceRowSumBufferM4
        test    bl,16  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ReduceRowSumBufferM1`

```
        add     rbx,32                      # correct for over-subtract above
        jz      .LCopyPackA.ReduceRowSumBufferM1
        test    bl,16  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ReduceRowSumBufferM4`

```
        add     rbx,32                      # correct for over-subtract above
        jz      .LCopyPackA.ReduceRowSumBufferM4
        test    bl,16  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Return`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbp, 24
        .equ    .LGemmU8S8CopyPackAFrame_ReturnAddress, 32

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `RowSumBuffer`

```

    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `r10`

```

        mov     r10,rdx
        mov     r11,rcx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `r11`

```
        mov     r10,rdx
        mov     r11,rcx
        lea     r12,[r8+3]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `r12`

```
        push    rbx
        push    r12
        push    r13
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `r13`

```
        push    r12
        push    r13

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `r8b`

```
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK & 2) != 0?
        jz      ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `r8d`

```

        mov     eax,r8d
        and     eax,15                      # isolate unaligned count
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rax`

```
        shr     eax,2                       # align unaligned count to quad count
        neg     rax
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTab...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rbx`

```
        push    rbp
        push    rbx
        push    r12
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rcx`

```

    CountM (rcx) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rdi`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rdx`

```

    lda (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `receive`

```

    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `reduce`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `reduction`

```
        vextracti128 xmm1,ymm0,1            # extract high dwords
        vpaddd  xmm0,xmm0,xmm1              # reduction
        vphaddd xmm0,xmm0,xm...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `reload`

```
        lea     rdi,[rdi+r12*4]             # advance next matrix D by 4 rows
        mov     rbx,r8                      # reload columns remaining
 ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `remaining`

```
        lea     rdi,[rdi+r12*4]             # advance next matrix D by 4 rows
        mov     rbx,r8                      # reload columns remaining
 ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `routine`

```
//
// Stack frame layout for the U8S8 CopyPackA routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `row`

```

    lda (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rows`

```

    CountM (rcx) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rsi`

```

    A (rsi) - Supplies the address of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `rsp`

```
        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp],ymm0
        vmovdqu YMMWORD PTR .LGemmU8S8...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## S

### `SkipUnsignedBitFlipVector`

```
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
        jnz     .LCopyPackB.SkipUnsignedBitFlipVector
        vpsllw  ymm9,ymm8,7  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the U8S8 CopyPackA routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `StoreColumnSumBufferN16`

```
        add     rbx,4                       # correct for over-subtract above
        jz      .LCopyPackB.StoreColumnSumBufferN16
        vmovdqu xmm2...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `StoreColumnSumBufferNUnaligned`

```
        add     r8,4
        jz      .LCopyPackB.StoreColumnSumBufferNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Sum0`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Sum1`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Sum2`

```
        vpmaddwd ymm3,ymm3,ymm8
        vphaddd ymm1,ymm2,ymm3              # reduce and interleave Sum3/Sum2
        vphaddd ymm0,ymm0,ymm1          ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Sum3`

```
        vpmaddwd ymm3,ymm3,ymm8
        vphaddd ymm1,ymm2,ymm3              # reduce and interleave Sum3/Sum2
        vphaddd ymm0,ymm0,ymm1          ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `Supplies`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `shr`

```
        add     eax,3
        shr     eax,2                       # align unaligned count to quad count
        neg     rax
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `signed`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `single`

```
//
// Process a single row of matrix A in a loop.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `source`

```

    This routine copies elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `stack`

```
//
// Zero initialize the padded stack buffers.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `store`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `stride`

```
        lea     r13,[r10+r10*2]             # compute ldb * 3
        lea     rax,[r12+r12*2]             # compute output stride * 3
        mov     ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `sub`

```

        sub     r11,4
        jb      .LCopyPackA.ProcessRemainingRows
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `subtract`

```
        add     rcx,32                      # advance matrix D by 32 bytes
        sub     rbx,32                      # subtract columns remaining
  ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `sum`

```

    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `sums`

```

    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `test`

```
        jz      .LCopyPackA.ReduceRowSumBufferM4
        test    bl,16                       # (CountK & 16) != 0?
        jz      .LCopyPackA.CopyRem...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `than`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `true`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## U

### `U8S8`

```

    QgemmU8S8KernelAvx2.s

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `unaligned`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `unsigned`

```
    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `uses`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `using`

```
//
// Process the remaining CountK columns using the zero padded stack buffer.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vector`

```
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vextracti128`

```
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128 xmm1,ymm0,1            # extract high dwo...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vinserti128`

```
        vpunpckhwd xmm3,xmm3,xmm5
        vinserti128 ymm4,ymm4,xmm6,1
        vinserti128 ymm2,ymm2,xmm3,1
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vmovaps`

```
        vmovdqu xmm2,XMMWORD PTR [rdx]
        vmovaps xmm3,xmm9
        vmovaps xmm4,xmm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vmovd`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vmovdqu`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpaddd`

```
        vextracti128 xmm1,ymm0,1            # extract high dwords
        vpaddd  xmm0,xmm0,xmm1              # reduce low/high dwords
        vmovdqu...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpaddw`

```
        vpmaddubsw ymm4,ymm4,ymm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,ymm4              # add words to row accumul...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpcmpeqw`

```
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vphaddd`

```
        vpmaddwd ymm1,ymm1,ymm8
        vphaddd ymm0,ymm0,ymm1              # reduce and interleave Sum1/Sum0
        vpmaddwd ymm2,ymm2,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpmaddubsw`

```
        vmovdqu YMMWORD PTR [rcx+rax],ymm7
        vpmaddubsw ymm4,ymm4,ymm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpmaddwd`

```
.LCopyPackA.ReduceRowSumBufferM4:
        vpmaddwd ymm0,ymm0,ymm8             # horizontal word+word=dword per row
        vpmaddwd ymm1,ymm1,ymm8
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpmaskmovd`

```
        lea     rax,[rcx+r12*2]             # compute matrix D plus 2 rows
        vpmaskmovd XMMWORD PTR [rcx],xmm10,xmm4
        vpmaskmovd XMMWORD ...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpor`

```
        vpsllw  ymm9,ymm8,8                 # generate word vector [0x0100]
        vpor    ymm9,ymm8,ymm9              # generate word vector [0x0101...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpsllw`

```
        vpsrlw  ymm8,ymm8,15                # generate word vector [0x0001]
        vpsllw  ymm9,ymm8,8                 # generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF]
        vpsrlw  ymm8,ymm8,15                # generate word vector [0x0001...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw xmm6,xmm2,xmm3           # interleave row data
        vpunpckhbw xmm3,xmm2,xmm3
        vpunpcklbw xmm2,xmm4,xmm5
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd xmm4,xmm6,xmm2
        vpunpckhwd xmm6,xmm6,xmm2
        vpunpcklwd xmm2,xmm3,xmm5
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpunpcklbw`

```
.LCopyPackB.InterleaveRowDataN16:
        vpunpcklbw xmm6,xmm2,xmm3           # interleave row data
        vpunpckhbw xmm3,xmm2,xmm3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw xmm5,xmm4,xmm5
        vpunpcklwd xmm4,xmm6,xmm2
        vpunpckhwd xmm6,xmm6,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vpxor`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `vzeroupper`

```
.LCopyPackA.ExitRoutine:
        vzeroupper

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## W

### `WORD`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `where`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `word`

```
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `words`

```
        vpmaddubsw ymm4,ymm4,ymm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,ymm4              # add words to row accumul...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## X

### `XMMWORD`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm0`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm1`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm10`

```
        lea     rbx,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu xmm10,XMMWORD PTR [rbx+rax*4]

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm2`

```
        vpxor   xmm1,xmm1,xmm1
        vpxor   xmm2,xmm2,xmm2
        vpxor   xmm3,xmm3,xmm3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm3`

```
        vpxor   xmm2,xmm2,xmm2
        vpxor   xmm3,xmm3,xmm3
        lea     r13,[r10+r10*2]             # compute ldb * 3
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm4`

```
        jz      .LCopyPackA.CopyRemainingCountKLessThan16M4
        vmovdqu xmm4,XMMWORD PTR [rdx]
        vmovdqu xmm5,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm5`

```
        vmovdqu xmm4,XMMWORD PTR [rdx]
        vmovdqu xmm5,XMMWORD PTR [rdx+r10]
        vmovdqu xmm6,XMMWORD PTR [rdx+r10*2]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm6`

```
        vmovdqu xmm5,XMMWORD PTR [rdx+r10]
        vmovdqu xmm6,XMMWORD PTR [rdx+r10*2]
        vmovdqu xmm7,XMMWORD PTR [rdx+r13]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm7`

```
        vmovdqu xmm6,XMMWORD PTR [rdx+r10*2]
        vmovdqu xmm7,XMMWORD PTR [rdx+r13]
        vmovdqu XMMWORD PTR [rcx],xmm4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xmm9`

```
        vmovdqu XMMWORD PTR [rcx+rax],xmm7
        vpmaddubsw xmm4,xmm4,xmm9           # horizontal byte+byte=word per row
        vpaddw  ymm0,ymm0,y...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `xor`

```

        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp],ymm0
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## Y

### `YMMWORD`

```
        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp],ymm0
        vmovdqu YMMWORD PTR .LGemmU8S8...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm0`

```
        vpxor   xmm0,xmm0,xmm0
        vmovdqu YMMWORD PTR .LGemmU8S8CopyPackAFrame_PaddedMatrixAData[rsp],ymm0
        vmovdqu YMMWORD PTR .LGemmU8S8...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm1`

```
        vpmaddubsw ymm5,ymm5,ymm9
        vpaddw  ymm1,ymm1,ymm5
        vpmaddubsw ymm6,ymm6,ymm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm2`

```
        vpmaddubsw ymm6,ymm6,ymm9
        vpaddw  ymm2,ymm2,ymm6
        vpmaddubsw ymm7,ymm7,ymm9
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm3`

```
        vpmaddubsw ymm7,ymm7,ymm9
        vpaddw  ymm3,ymm3,ymm7
        add     rdx,32                      # advance matrix A by 32 bytes
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm4`

```
.LCopyPackA.ProcessNextColumnLoopM4:
        vmovdqu ymm4,YMMWORD PTR [rdx]
        vmovdqu ymm5,YMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm5`

```
        vmovdqu ymm4,YMMWORD PTR [rdx]
        vmovdqu ymm5,YMMWORD PTR [rdx+r10]
        vmovdqu ymm6,YMMWORD PTR [rdx+r10*2]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm6`

```
        vmovdqu ymm5,YMMWORD PTR [rdx+r10]
        vmovdqu ymm6,YMMWORD PTR [rdx+r10*2]
        vmovdqu ymm7,YMMWORD PTR [rdx+r13]
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm7`

```
        vmovdqu ymm6,YMMWORD PTR [rdx+r10*2]
        vmovdqu ymm7,YMMWORD PTR [rdx+r13]
        vmovdqu YMMWORD PTR [rcx],ymm4
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm8`

```
        and     r12,NOT 3                   # align CountK up to quad count
        vpcmpeqw ymm8,ymm8,ymm8             # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `ymm9`

```
        vpsrlw  ymm8,ymm8,15                # generate word vector [0x0001]
        vpsllw  ymm9,ymm8,8                 # generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


## Z

### `Zero`

```
//
// Zero initialize the padded stack buffers.
//
```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)

### `zero`

```
        of the elements along each of the rows.
        by the zero point offset.

```

[↑ Back to docs](QgemmU8S8KernelAvx2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
