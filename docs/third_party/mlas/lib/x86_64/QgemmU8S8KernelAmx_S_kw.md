# Keywords Index: QgemmU8S8KernelAmx.S

**Source:** `third_party/mlas/lib/x86_64/QgemmU8S8KernelAmx.S`
**Total Keywords:** 322

---


## A

### `AMX`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `AVX2`

```
    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `AlignedCountK`

```
        lea     r13,[r10+r10*2]                 # compute ldb * 3
        lea     rax,[r12+r12*2]                 # compute AlignedCountK * 3
        ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `above`

```
.LCopyPackB.ProcessRemainingRowsN16:
        add     rbx,4                       # correct for over-subtract above
        jz      .LCopyPackB.StoreCo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `accumulate`

```
        vpmaddwd ymm18,ymm18,ymm0           # horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           # accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `accumulator`

```
.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `accumulators`

```
.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `add`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `address`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `adjust`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `advance`

```
        mov     rdx,rsi                     # rdx -> B start of 16 columns
        add     rsi,16                      # advance next matrix B by 16 c...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `align`

```
    and store it, then go down 4 row to grab the next 4x16 block. The only
    difference here is that we need K to be aligned to 64 to the fill
    a...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `aligned`

```
    and store it, then go down 4 row to grab the next 4x16 block. The only
    difference here is that we need K to be aligned to 64 to the fill
    a...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `almost`

```

    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `along`

```
    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `and`

```
    where it traverse B vertically, take a block of 4 row 16 col, transpose
    and store it, then go down 4 row to grab the next 4x16 block. The only...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `are`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## B

### `BIsSigned`

```
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 24
        .equ    .LGemmU8S8CopyPackBFrame_BIsSigned, 32

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `BYTE`

```
        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
       ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `bit`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `block`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `buffer`

```
    This routine copies elements from the source B matrix to the destination
    packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `byte`

```
        vmovdqu64 YMMWORD PTR [rdi+32],ymm16
        vpmaddubsw ymm18,ymm1,ymm18         # horizontal byte+byte=word per row
        vpmaddwd ymm18,ym...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `bytes`

```
        vpaddd  ymm31,ymm31,ymm16
        add     rdi,64                      # advance matrix D by 64 bytes
        sub     rbx,4                    ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## C

### `ColumnSumBuffer`

```

    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Compute`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `CopyPackA`

```
//
// Stack frame layout for the U8S8 CopyPackA routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `CopyPackB`

```
//
// Stack frame layout for the U8S8 CopyPackB routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `CountK`

```

    CountK (r8) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `CountM`

```

    CountM (rcx) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `CountN`

```

    CountN (rcx) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `clear`

```
.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `cmp`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `col`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `column`

```

    CountN (rcx) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `columns`

```

    CountN (rcx) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `compute`

```
        mov     r10,rdx
        lea     r11,[r10+r10*2]             # compute ldb * 3
        lea     r12,[r8+3]                  # compute extra padd...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `copies`

```

    This routine copies elements from the source B matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `copy`

```

    CountN (rcx) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `correct`

```
.LCopyPackB.ProcessRemainingRowsN16:
        add     rbx,4                       # correct for over-subtract above
        jz      .LCopyPackB.StoreCo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## D

### `DWORD`

```
        vphaddd        xmm0,xmm0,xmm0
        vmovd          DWORD PTR [r9],xmm0
        add     r9,4                            # advance row sum buf...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `data`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `dec`

```
        add     rdi,64
        dec     rax
        jnz     .LCopyPackB.N16K64Padding
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `decrement`

```
        add     r9,4                            # advance row sum buffer by 1 dword
        dec     r11                             # decrement rows r...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `destination`

```

    This routine copies elements from the source B matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `difference`

```
    and store it, then go down 4 row to grab the next 4x16 block. The only
    difference here is that we need K to be aligned to 64 to the fill
    a...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `down`

```
    where it traverse B vertically, take a block of 4 row 16 col, transpose
    and store it, then go down 4 row to grab the next 4x16 block. The only...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `dst`

```
        mov     rdx,rsi                         # src = A
        mov     rcx,rdi                         # dst = D
        lea     rsi,[rsi+r10*4]   ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `dword`

```
        vpmaddubsw ymm18,ymm1,ymm18         # horizontal byte+byte=word per row
        vpmaddwd ymm18,ymm18,ymm0           # horizontal word+word=dwo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `dwords`

```
.LCopyPackB.N16K64PaddingFinished:
        add     r9,16*4                     # advance column sum buffer by 16 dwords
        sub     rcx,16        ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## E

### `ExitRoutine`

```

.LCopyPackB.ExitRoutine:
        vzeroupper
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `each`

```
    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ebx`

```
        vmovaps xmm19,xmm2
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ecx`

```
        vpxord  xmm31,xmm31,xmm31
        neg     ecx
        and     ecx,63
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `elements`

```

    This routine copies elements from the source B matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `else`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `equ`

```

        .equ    .LGemmU8S8CopyPackBFrame_SavedR12, 0
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbx, 8
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `extra`

```
        lea     r11,[r10+r10*2]             # compute ldb * 3
        lea     r12,[r8+3]                  # compute extra padding for 64|K
        shr...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmU8S8CopyPackBAmx

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `false`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `fill`

```
    and store it, then go down 4 row to grab the next 4x16 block. The only
    difference here is that we need K to be aligned to 64 to the fill
    a...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `flip`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `fold`

```
        vpmaddwd       zmm3,zmm3,zmm30
        vextracti64x4  ymm16,zmm0,1              # fold zmm -> ymm
        vextracti64x4  ymm17,zmm1,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `for`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `four`

```
//
// Reduce the sums for the four rows of output.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `frame`

```
//
// Stack frame layout for the U8S8 CopyPackB routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `from`

```

    This routine copies elements from the source B matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `functions`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## G

### `generate`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `grab`

```
    where it traverse B vertically, take a block of 4 row 16 col, transpose
    and store it, then go down 4 row to grab the next 4x16 block. The only...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## H

### `has`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `here`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `horizontal`

```
        vmovdqu64 YMMWORD PTR [rdi+32],ymm16
        vpmaddubsw ymm18,ymm1,ymm18         # horizontal byte+byte=word per row
        vpmaddwd ymm18,ym...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## I

### `InterleaveRowDataN16`

```

.LCopyPackB.InterleaveRowDataN16:
        vpunpcklbw xmm3,xmm16,xmm17         # interleave row data
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `InterleaveRowDataUnaligned`

```

.LCopyPackB.InterleaveRowDataUnaligned:
        vpunpcklbw xmm3,xmm16,xmm17         # interleave row data
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `identical`

```

    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `implementation`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `implements`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `input`

```
//
// Compute the bit flip vector to adjust input from U8 to S8.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `instructions`

```
    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `integer`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `interleave`

```
.LCopyPackB.InterleaveRowDataN16:
        vpunpcklbw xmm3,xmm16,xmm17         # interleave row data
        vpunpckhbw xmm17,xmm16,xmm17
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `interleaved`

```
        vpxord  ymm16,ymm16,ymm2
        vmovdqu64 YMMWORD PTR [rdi],ymm18   # store interleaved rows
        vmovdqu64 YMMWORD PTR [rdi+32],ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## J

### `jae`

```
        sub     rbx,4                       # subtract rows remaining
        jae     .LCopyPackB.ProcessNextRowLoopN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `jmp`

```
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r10*2]
        jmp     .LCopyPackB.InterleaveRowDataN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `jne`

```
        dec     rax
        jne     .LCopyPackB.K64Padding
        jmp     .LCopyPackB.ExitRoutine
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `jnz`

```
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
        jnz     .LCopyPackB.SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7  ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## K

### `K64Padding`

```
        test    r12,r12
        jz      .LCopyPackB.N16K64PaddingFinished
        mov     rax, r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `kernel`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `kmovq`

```
        shr     rbx,cl                      # mask for left over N
        kmovq   k1,rbx                      # mask
        sub     r8,4
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## L

### `LCopyPackA`

```
        sub     r11,4                           # m -= 4
        jb      .LCopyPackA.ProcessRemainingRows

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LCopyPackB`

```
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
        jnz     .LCopyPackB.SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7  ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackAFrame_ReturnAddress`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbp, 24
        .equ    .LGemmU8S8CopyPackAFrame_ReturnAddress, 32

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedR12`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedR13, 0
        .equ    .LGemmU8S8CopyPackAFrame_SavedR12, 8
        .equ    .LGemmU8S8CopyPackAFrame_Sav...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedR13`

```
//
        .equ    .LGemmU8S8CopyPackAFrame_SavedR13, 0
        .equ    .LGemmU8S8CopyPackAFrame_SavedR12, 8
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedRbp`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbx, 16
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbp, 24
        .equ    .LGemmU8S8CopyPackAFrame_R...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackAFrame_SavedRbx`

```
        .equ    .LGemmU8S8CopyPackAFrame_SavedR12, 8
        .equ    .LGemmU8S8CopyPackAFrame_SavedRbx, 16
        .equ    .LGemmU8S8CopyPackAFrame_Sa...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackBFrame_BIsSigned`

```
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 24
        .equ    .LGemmU8S8CopyPackBFrame_BIsSigned, 32

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackBFrame_ReturnAddress`

```
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbp, 16
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 24
        .equ    .LGemmU8S8CopyPackBFr...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackBFrame_SavedR12`

```

        .equ    .LGemmU8S8CopyPackBFrame_SavedR12, 0
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbx, 8
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackBFrame_SavedRbp`

```
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbx, 8
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbp, 16
        .equ    .LGemmU8S8CopyPackBFrame_Re...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `LGemmU8S8CopyPackBFrame_SavedRbx`

```
        .equ    .LGemmU8S8CopyPackBFrame_SavedR12, 0
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbx, 8
        .equ    .LGemmU8S8CopyPackBFrame_Sav...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `layout`

```
//
// Stack frame layout for the U8S8 CopyPackB routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `lda`

```

    lda (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ldb`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `lea`

```
        mov     r10,rdx
        lea     r11,[r10+r10*2]             # compute ldb * 3
        lea     r12,[r8+3]                  # compute extra padd...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `left`

```
        mov     rbx,-1
        shr     rbx,cl                      # mask for left over N
        kmovq   k1,rbx                      # mask
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `less`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `load`

```
        add     rsi,16                      # advance next matrix B by 16 columns
        mov     rbx,r8                      # reload rows remaining
...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `loop`

```
//
// Process 16 columns of matrix B in a loop.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `MlasGemmU8S8CopyPackAAmx`

```

        FUNCTION_ENTRY MlasGemmU8S8CopyPackAAmx

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `MlasGemmU8S8CopyPackBAmx`

```

        FUNCTION_ENTRY MlasGemmU8S8CopyPackBAmx

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `MlasGemmU8S8CopyPackBAvx2`

```

    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `mask`

```
        mov     rbx,-1
        shr     rbx,cl                      # mask for left over N
        kmovq   k1,rbx                      # mask
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `matrix`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `module`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `more`

```
        vmovaps xmm19,xmm2
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `mov`

```

        mov     r10,rdx
        lea     r11,[r10+r10*2]             # compute ldb * 3
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `multiply`

```
    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## N

### `N16K64Padding`

```
        test    r12,r12
        jz      .LCopyPackB.N16K64PaddingFinished
        mov     rax, r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `N16K64PaddingFinished`

```
        test    r12,r12
        jz      .LCopyPackB.N16K64PaddingFinished
        mov     rax, r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `NOT`

```
        lea     r12,[r8+63]
        and     r12,NOT 63                      # align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        # ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `need`

```
    and store it, then go down 4 row to grab the next 4x16 block. The only
    difference here is that we need K to be aligned to 64 to the fill
    a...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `neg`

```
        shr     r12,2
        neg     r12
        and     r12,15
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `next`

```
    where it traverse B vertically, take a block of 4 row 16 col, transpose
    and store it, then go down 4 row to grab the next 4x16 block. The only...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `number`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## O

### `offset`

```
        of the elements along each of the rows.
        by the zero point offset.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `only`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `operation`

```
    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `optionally`

```
        vinserti64x2 ymm16,ymm16,xmm17,1
        vpxord  ymm18,ymm18,ymm2            # optionally adjust unsigned data
        vpxord  ymm16,ymm16,ymm...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `output`

```
//
// Reduce the sums for the four rows of output.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `over`

```
.LCopyPackB.ProcessRemainingRowsN16:
        add     rbx,4                       # correct for over-subtract above
        jz      .LCopyPackB.StoreCo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## P

### `PTR`

```
        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
       ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Process`

```
//
// Process 16 columns of matrix B in a loop.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessColumnNUnaligned`

```
        add     rcx,16                      # correct for over-subtract above
        jnz     .LCopyPackB.ProcessColumnNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextColumnLoopM1`

```

.LCopyPackA.ProcessNextColumnLoopM1:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextColumnLoopM4`

```

.LCopyPackA.ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextColumnN16`

```

.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextRowLoopN16`

```

.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextRowLoopNUnaligned`

```

.LCopyPackB.ProcessNextRowLoopNUnaligned:
        vmovdqu64 xmm16,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextRowM1`

```

.LCopyPackA.ProcessNextRowM1:
        vpxor   xmm0,xmm0,xmm0                  # clear row accumulator
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessNextRowM4`

```

.LCopyPackA.ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0                  # clear row accumulators
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessRemainingColumns`

```
        sub     rcx,16                      # CountN -= 16
        jb      .LCopyPackB.ProcessRemainingColumns

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessRemainingColumnsM1`

```
        sub     rbx,64                          # k -= 64
        jb      .LCopyPackA.ProcessRemainingColumnsM1

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessRemainingColumnsM4`

```
        sub     rbx,64
        jb      .LCopyPackA.ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessRemainingRows`

```
        sub     rbx,4
        jb      .LCopyPackB.ProcessRemainingRowsN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessRemainingRowsN16`

```
        sub     rbx,4
        jb      .LCopyPackB.ProcessRemainingRowsN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ProcessRemainingRowsNUnaligned`

```
        sub     r8,4
        jb      .LCopyPackB.ProcessRemainingRowsNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `packed`

```
    This routine copies elements from the source B matrix to the destination
    packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `packing`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `padding`

```
        lea     r11,[r10+r10*2]             # compute ldb * 3
        lea     r12,[r8+3]                  # compute extra padding for 64|K
        shr...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `per`

```
    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `point`

```
        of the elements along each of the rows.
        by the zero point offset.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `pop`

```

        pop     r12
        pop     rbx
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Qgemm`

```

    QgemmU8S8KernelAmx.s

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `QgemmU8S8KernelAmx`

```

    QgemmU8S8KernelAmx.s

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `quantized`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## R

### `Reduce`

```
        add     rbx,64                          # correct for over-subtract above
        jz      .LCopyPackA.ReduceRowSumBufferM4
        vmovdqu8   ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ReduceRowSumBufferM1`

```
        add     rbx,64                          # correct for over-subtract above
        jz      .LCopyPackA.ReduceRowSumBufferM1

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ReduceRowSumBufferM4`

```
        add     rbx,64                          # correct for over-subtract above
        jz      .LCopyPackA.ReduceRowSumBufferM4
        vmovdqu8   ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Return`

```
        .equ    .LGemmU8S8CopyPackBFrame_SavedRbp, 16
        .equ    .LGemmU8S8CopyPackBFrame_ReturnAddress, 24
        .equ    .LGemmU8S8CopyPackBFr...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `RowSumBuffer`

```

    RowSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the rows.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `r10`

```

        mov     r10,rdx
        lea     r11,[r10+r10*2]             # compute ldb * 3
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `r11`

```
        mov     r10,rdx
        lea     r11,[r10+r10*2]             # compute ldb * 3
        lea     r12,[r8+3]                  # compute extra padd...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `r12`

```
        push    rbx
        push    r12

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `r13`

```
        push    r12
        push    r13

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `r8b`

```
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK & 2) != 0?
        jz      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `r8d`

```
        lea     rax,[r12+r12*2]                 # compute AlignedCountK * 3
        mov     ecx,r8d                         # CountK
        neg     e...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rax`

```
        jz      .LCopyPackB.N16K64PaddingFinished
        mov     rax, r12
        vpxord  xmm30,xmm30,xmm30
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rbx`

```
        push    rbp
        push    rbx
        push    r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rcx`

```

    CountN (rcx) - Supplies the number of columns of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rdi`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rdx`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `receive`

```

    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `reduce`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `reduction`

```
        vextracti128   xmm1,ymm0,1              # fold ymm -> xmm
        vpaddd         xmm0,xmm0,xmm1           # reduction
        vphaddd        x...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `reload`

```
        add     rsi,16                      # advance next matrix B by 16 columns
        mov     rbx,r8                      # reload rows remaining
...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `remaining`

```
        add     rsi,16                      # advance next matrix B by 16 columns
        mov     rbx,r8                      # reload rows remaining
...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `routine`

```
//
// Stack frame layout for the U8S8 CopyPackB routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `row`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rows`

```

    CountK (r8) - Supplies the number of rows of the source matrix to copy.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rsi`

```

    B (rsi) - Supplies the address of the source matrix.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `rsp`

```
        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
       ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## S

### `SkipUnsignedBitFlipVector`

```
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
        jnz     .LCopyPackB.SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7  ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the U8S8 CopyPackB routine.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `StoreColumnSumBufferN16`

```
        add     rbx,4                       # correct for over-subtract above
        jz      .LCopyPackB.StoreColumnSumBufferN16
        vmovdqu64 xm...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `StoreColumnSumBufferNUnaligned`

```
        add     r8,4
        jz      .LCopyPackB.StoreColumnSumBufferNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Sum0`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Sum1`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Sum2`

```
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum1/Sum0
        vphaddd        ymm1,ymm2,ymm3           # reduce and interle...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Sum3`

```
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum1/Sum0
        vphaddd        ymm1,ymm2,ymm3           # reduce and interle...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `Supplies`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `shr`

```
        lea     r12,[r8+3]                  # compute extra padding for 64|K
        shr     r12,2
        neg     r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `signed`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `single`

```
//
// Process a single row of matrix A in a loop.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `source`

```

    This routine copies elements from the source B matrix to the destination
    packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `src`

```
        vpxor   xmm3,xmm3,xmm3
        mov     rdx,rsi                         # src = A
        mov     rcx,rdi                         # dst = D
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `start`

```
        vpxord  xmm31,xmm31,xmm31
        mov     rdx,rsi                     # rdx -> B start of 16 columns
        add     rsi,16                   ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `store`

```
    where it traverse B vertically, take a block of 4 row 16 col, transpose
    and store it, then go down 4 row to grab the next 4x16 block. The only...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `sub`

```

        sub     rcx,16                      # CountN -= 16
        jb      .LCopyPackB.ProcessRemainingColumns
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `subtract`

```
        add     rdi,64                      # advance matrix D by 64 bytes
        sub     rbx,4                       # subtract rows remaining
     ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `suited`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `sum`

```

    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `sums`

```

    ColumnSumBuffer (r9) - Supplies the address of the buffer to receive the sums
        of the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## T

### `The`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `These`

```

    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `This`

```

    This module implements the packing functions for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `take`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `test`

```
        xor     ebx,ebx                     # no more rows remaining
        test    r8b,2                       # (CountK & 2) != 0?
        jz      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `than`

```
//
// Process the less than 4 remaining rows where the row has 16 columns.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `that`

```
    and store it, then go down 4 row to grab the next 4x16 block. The only
    difference here is that we need K to be aligned to 64 to the fill
    a...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `then`

```
    where it traverse B vertically, take a block of 4 row 16 col, transpose
    and store it, then go down 4 row to grab the next 4x16 block. The only...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `tile`

```
    difference here is that we need K to be aligned to 64 to the fill
    an AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `transpose`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `traverse`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `true`

```

    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## U

### `U8S8`

```

    QgemmU8S8KernelAmx.s

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `unsigned`

```
    BIsSigned - Supplies true if the source matrix is signed data, else false if
        the source matrix is unsigned data.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `uses`

```
    These packing functions are suited for AMX Qgemm kernel. The implementation only
    uses AVX2 instructions.

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vector`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vertically`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vextracti128`

```
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128   xmm1,ymm0,1              # fold ymm...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vextracti64x4`

```
        vpmaddwd       zmm3,zmm3,zmm30
        vextracti64x4  ymm16,zmm0,1              # fold zmm -> ymm
        vextracti64x4  ymm17,zmm1,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vinserti64x2`

```
        vpunpckhwd xmm17,xmm17,xmm19
        vinserti64x2 ymm18,ymm18,xmm3,1
        vinserti64x2 ymm16,ymm16,xmm17,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vmovaps`

```
        vmovdqu64 xmm16,XMMWORD PTR [rdx]
        vmovaps xmm17,xmm2
        vmovaps xmm18,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vmovd`

```
.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vmovdqu`

```
.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vmovdqu64`

```
.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vmovdqu8`

```
        vmovdqu64 xmm16,xmm2
        vmovdqu8 xmm16 {k1},XMMWORD PTR [rsi]   # load 4 rows
        vmovdqu64 xmm17,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpaddd`

```
        vpmaddwd ymm18,ymm18,ymm0           # horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           # accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpaddw`

```
        vpmaddubsw zmm16,zmm16,zmm31             # horizontal byte+byte=word per row
        vpaddw     zmm0,zmm0,zmm16               # add words to r...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpcmpeqw`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vphaddd`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           # reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpmaddubsw`

```
        vmovdqu64 YMMWORD PTR [rdi+32],ymm16
        vpmaddubsw ymm18,ymm1,ymm18         # horizontal byte+byte=word per row
        vpmaddwd ymm18,ym...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm18,ymm1,ymm18         # horizontal byte+byte=word per row
        vpmaddwd ymm18,ymm18,ymm0           # horizontal word+word=dwo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpor`

```
        vpsllw  ymm1,ymm0,8                 # generate word vector [0x0100]
        vpor    ymm1,ymm0,ymm1              # generate word vector [0x0101...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpord`

```
        vpsllw  zmm31,zmm30,8                   # generate word vector [0x0100]
        vpord   zmm31,zmm30,zmm31               # generate word vector...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpsllw`

```
        vpsrlw  ymm0,ymm0,15                # generate word vector [0x0001]
        vpsllw  ymm1,ymm0,8                 # generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # generate word vector [0x0001...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpternlogd`

```
        and     r12,NOT 63                      # align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw xmm3,xmm16,xmm17         # interleave row data
        vpunpckhbw xmm17,xmm16,xmm17
        vpunpcklbw xmm16,xmm18,xmm19
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd xmm18,xmm3,xmm16
        vpunpckhwd xmm3,xmm3,xmm16
        vpunpcklwd xmm16,xmm17,xmm19
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpunpcklbw`

```
.LCopyPackB.InterleaveRowDataN16:
        vpunpcklbw xmm3,xmm16,xmm17         # interleave row data
        vpunpckhbw xmm17,xmm16,xmm17
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw xmm19,xmm18,xmm19
        vpunpcklwd xmm18,xmm3,xmm16
        vpunpckhwd xmm3,xmm3,xmm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpxor`

```

        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vpxord`

```
.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `vzeroupper`

```
.LCopyPackB.ExitRoutine:
        vzeroupper

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## W

### `where`

```
    This implementation is almost identical to MlasGemmU8S8CopyPackBAvx2
    where it traverse B vertically, take a block of 4 row 16 col, transpose
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `word`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `words`

```
.LCopyPackB.N16K64PaddingFinished:
        add     r9,16*4                     # advance column sum buffer by 16 dwords
        sub     rcx,16        ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## X

### `XMMWORD`

```
.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm`

```

        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm0`

```
.LCopyPackA.ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0                  # clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm1`

```
.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm16`

```
.LCopyPackB.ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm17`

```
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   # load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r10*2...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm18`

```
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r10]
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r10*2]
        vmovdqu64 xmm19,XMMWORD PTR [rdx+r11]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm19`

```
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r10*2]
        vmovdqu64 xmm19,XMMWORD PTR [rdx+r11]
        lea     rdx,[rdx+r10*4]             # advance ma...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm2`

```

        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm3`

```
.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm30`

```
.LCopyPackB.ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xmm31`

```
        vpxord  xmm30,xmm30,xmm30           # clear column accumulators
        vpxord  xmm31,xmm31,xmm31
        mov     rdx,rsi                     ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `xor`

```

        vpxor   xmm2,xmm2,xmm2              # generate word vector [0x0000]
        cmp     BYTE PTR .LGemmU8S8CopyPackBFrame_BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## Y

### `YMMWORD`

```
        vpxord  ymm16,ymm16,ymm2
        vmovdqu64 YMMWORD PTR [rdi],ymm18   # store interleaved rows
        vmovdqu64 YMMWORD PTR [rdi+32],ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm0`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             # generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                # gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm1`

```
        vpsrlw  ymm0,ymm0,15                # generate word vector [0x0001]
        vpsllw  ymm1,ymm0,8                 # generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm16`

```
        vinserti64x2 ymm18,ymm18,xmm3,1
        vinserti64x2 ymm16,ymm16,xmm17,1
        vpxord  ymm18,ymm18,ymm2            # optionally adjust unsig...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm17`

```
        vextracti64x4  ymm16,zmm0,1              # fold zmm -> ymm
        vextracti64x4  ymm17,zmm1,1
        vextracti64x4  ymm18,zmm2,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm18`

```
        vpunpckhwd xmm17,xmm17,xmm19
        vinserti64x2 ymm18,ymm18,xmm3,1
        vinserti64x2 ymm16,ymm16,xmm17,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm19`

```
        vextracti64x4  ymm18,zmm2,1
        vextracti64x4  ymm19,zmm3,1
        vpaddd         ymm0,ymm0,ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm2`

```
        jnz     .LCopyPackB.SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7                 # generate word vector [0x8080]

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm3`

```
        vpmaddwd ymm18,ymm18,ymm0           # horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           # accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm30`

```
        vpmaddwd ymm18,ymm18,ymm0           # horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           # accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `ymm31`

```
        vpmaddwd ymm16,ymm16,ymm0
        vpaddd  ymm31,ymm31,ymm16
        add     rdi,64                      # advance matrix D by 64 bytes
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


## Z

### `ZMMWORD`

```
.LCopyPackA.ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zero`

```
.LCopyPackB.ExitRoutine:
        vzeroupper

```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm`

```
        and     r12,NOT 63                      # align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm0`

```
        vpmaddubsw zmm16,zmm16,zmm31             # horizontal byte+byte=word per row
        vpaddw     zmm0,zmm0,zmm16               # add words to r...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm1`

```
.LCopyPackA.ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm16`

```
.LCopyPackA.ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r10]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm17`

```
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r10]
        vmovdqu64  zmm18,ZMMWORD PTR [rdx+r10*2]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm18`

```
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r10]
        vmovdqu64  zmm18,ZMMWORD PTR [rdx+r10*2]
        vmovdqu64  zmm19,ZMMWORD PTR [rdx+r13]
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm19`

```
        vmovdqu64  zmm18,ZMMWORD PTR [rdx+r10*2]
        vmovdqu64  zmm19,ZMMWORD PTR [rdx+r13]
        vmovdqu64  ZMMWORD PTR [rcx],zmm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm2`

```
        vpmaddubsw zmm18,zmm18,zmm31
        vpaddw     zmm2,zmm2,zmm18
        vpmaddubsw zmm19,zmm19,zmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm3`

```
        and     r12,NOT 63                      # align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm30`

```
        and     r12,NOT 63                      # align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        # generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)

### `zmm31`

```
        vpsrlw  zmm30,zmm30,15                  # generate word vector [0x0001]
        vpsllw  zmm31,zmm30,8                   # generate word vector...
```

[↑ Back to docs](QgemmU8S8KernelAmx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
