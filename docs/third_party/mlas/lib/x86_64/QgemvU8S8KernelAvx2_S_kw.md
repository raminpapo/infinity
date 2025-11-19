# Keywords Index: QgemvU8S8KernelAvx2.S

**Source:** `third_party/mlas/lib/x86_64/QgemvU8S8KernelAvx2.S`
**Total Keywords:** 238

---


## A

### `AVX2`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `above`

```
.LProcessRemainingRows:
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `add`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `address`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `advance`

```
        mov     rdx,rsi                     # reload matrix B
        lea     rsi,[rsi+r9*4]              # advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `and`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `any`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `are`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## B

### `BYTE`

```
        je      .LComputeOutput4BySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+2],2
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+r9+2],6
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Broadcast`

```
//
// Broadcast the remaining 1 to 3 values from vector A.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `block`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `broadcast`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # ad...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `byte`

```
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # advance matrix A by 4 bytes

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `bytes`

```
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # advance matrix A by 4 bytes

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## C

### `C_UNDERSCORE`

```

        .globl  C_UNDERSCORE(MlasGemvU8S8KernelAvx2)
C_UNDERSCORE(MlasGemvU8S8KernelAvx2):
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `CountK`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `CountN`

```

    CountN (r8) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `clear`

```
.LAdvanceRowLoop4:
        xor     r11,r11                     # clear ZeroMode
        sub     rcx,4                       # decrement CountK
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `cmp`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             # generate word vector [0...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `code`

```
//
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `column`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `columns`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix/vector multiplication.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `concatenate`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm1,ymm1,xmm2,1        # concatenate vector
        vpmaddubsw ymm1,ymm0,ymm1           # multi...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `correct`

```
.LProcessRemainingRows:
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `count`

```
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## D

### `DWORD`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # ad...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `data`

```
        vmovdqu ymm5,YMMWORD PTR [rax+r9]
        vpunpcklbw ymm1,ymm2,ymm3           # interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `dec`

```
        add     rbx,32*4                    # advance matrix C by 32 columns
        sub     rbp,32                      # decrement CountN
        jn...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `decrement`

```
        add     rbx,32*4                    # advance matrix C by 32 columns
        sub     rbp,32                      # decrement CountN
        jn...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `deferred`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `dimension`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## E

### `each`

```
//
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ebp`

```
.LProcessColumnLoop4By8:
        cmp     ebp,8
        jb      .LProcessColumn4By4
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ecx`

```
        vpxor   xmm5,xmm5,xmm5              # keep zero vector for vpinsrb/vpinsrw
        cmp     ecx,2
        jb      .LLoadVectorASingleRemainingB...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `equ`

```

        .equ    .LGemvU8S8KernelFrame_mask, -8
        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `expensive`

```
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## F

### `final`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `first`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `frame`

```
//
// Stack frame layout for the U8S8 kernel.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `from`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## G

### `generate`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             # generate word vector [0...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `globl`

```

        .globl  C_UNDERSCORE(MlasGemvU8S8KernelAvx2)
C_UNDERSCORE(MlasGemvU8S8KernelAvx2):
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## I

### `implementation`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `inc`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix/vector multiplication.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `instructions`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `interleave`

```
        vmovdqu ymm5,YMMWORD PTR [rax+r9]
        vpunpcklbw ymm1,ymm2,ymm3           # interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `iterate`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## J

### `jae`

```
        cmp     rcx,4                       # final 4x32 block?
        jae     .LStoreOutput4By32
        vperm2i128 ymm4,ymm5,ymm1,0x31      # inter...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `jmp`

```
        jnz     .LProcessColumnLoop4By8
        jmp     .LAdvanceRowLoop4

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `jnz`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By32
        vpaddd  ymm5,ymm5,YMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## K

### `keep`

```
.LProcessRemainingSmallK:
        vpxor   xmm5,xmm5,xmm5              # keep zero vector for vpinsrb/vpinsrw
        cmp     ecx,2
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## L

### `LAdvanceRowLoop4`

```

.LAdvanceRowLoop4:
        xor     r11,r11                     # clear ZeroMode
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LBroadcastVectorARemainingBytes`

```
        vpinsrw xmm0,xmm5,WORD PTR [rdi],0
        je      .LBroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LComputeOutput4BySmallN`

```
        vpinsrw xmm1,xmm1,WORD PTR [rax+r9],6
        je      .LComputeOutput4BySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+2],2
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LComputeOutputSmallKBy4`

```
        cmp     ecx,2
        jb      .LComputeOutputSmallKBy4
        vpinsrd xmm1,xmm1,DWORD PTR [rsi+r9],1
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LComputeOutputSmallKBySmallN`

```
        cmp     ecx,2
        jb      .LComputeOutputSmallKBySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rsi+r9],1
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LExitKernel`

```

.LExitKernel:
        vzeroupper
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LGemvU8S8KernelFrame_ReturnAddress`

```
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
        .equ    .LGemvU8S8KernelFrame_ReturnAddress, 16

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LGemvU8S8KernelFrame_SavedRbp`

```
        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
        .equ    .LGemvU8S8KernelFrame_ReturnAddres...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LGemvU8S8KernelFrame_SavedRbx`

```
        .equ    .LGemvU8S8KernelFrame_mask, -8
        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LGemvU8S8KernelFrame_mask`

```

        .equ    .LGemvU8S8KernelFrame_mask, -8
        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LLoadVectorASingleRemainingByte`

```
        cmp     ecx,2
        jb      .LLoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm5,WORD PTR [rdi],0
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumn4By1`

```
        cmp     ebp,2                       # (CountN & 2) != 0?
        jb      .LProcessColumn4By1
        vpinsrw xmm1,xmm1,WORD PTR [rdx],0
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumn4By4`

```
        cmp     ebp,8
        jb      .LProcessColumn4By4
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumn4BySmallN`

```
        test    ebp,4                       # (CountN & 4) != 0?
        jz      .LProcessColumn4BySmallN
        lea     rax,[rdx+r9*2]              ...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumnLoop4By32`

```

.LProcessColumnLoop4By32:
        cmp     rbp,32
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumnLoop4By8`

```
        cmp     rbp,32
        jb      .LProcessColumnLoop4By8
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumnLoopSmallKBy4`

```

.LProcessColumnLoopSmallKBy4:
        cmp     r8d,4
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessColumnLoopSmallKBySmallN`

```
        cmp     r8d,4
        jb      .LProcessColumnLoopSmallKBySmallN
        vmovd   xmm1,DWORD PTR [rsi]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessRemainingRows`

```
        sub     rcx,4
        jb      .LProcessRemainingRows

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessRemainingSmallK`

```
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LProcessRowLoop4`

```

.LProcessRowLoop4:
        mov     rdx,rsi                     # reload matrix B
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutput4By32`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By32
        vpaddd  ymm5,ymm5,YMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutput4By4`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By4
        vpaddd  xmm1,xmm1,XMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutput4By8`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By8
        vpaddd  ymm1,ymm1,YMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutputSmallKBy4`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutputSmallKBy4
        vpaddd  xmm1,xmm1,XMMWORD PTR [r10]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutputSmallKBySmallN`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutputSmallKBySmallN
        vmovd   xmm3,DWORD PTR [r10]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LStoreOutput4By32`

```
        cmp     rcx,4                       # final 4x32 block?
        jae     .LStoreOutput4By32
        vperm2i128 ymm4,ymm5,ymm1,0x31      # inter...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `LStoreOutput4BySmallN`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LStoreOutput4BySmallN
        vpmaskmovd xmm3,xmm2,XMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `layout`

```
//
// Stack frame layout for the U8S8 kernel.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ldb`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `lea`

```
        mov     rdx,rsi                     # reload matrix B
        lea     rsi,[rsi+r9*4]              # advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `loop`

```
//
// Process 4 rows of matrix B in a loop.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `MlasGemvU8S8KernelAvx2`

```

        .globl  C_UNDERSCORE(MlasGemvU8S8KernelAvx2)
C_UNDERSCORE(MlasGemvU8S8KernelAvx2):
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `MlasMaskMoveAvx`

```
        vbroadcastss xmm2,DWORD PTR .LGemvU8S8KernelFrame_mask[rsp]
        vpcmpgtd xmm2,xmm2,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        ...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `MlasTranspose4x4BytesAvx`

```
        vpinsrd xmm1,xmm1,DWORD PTR [rax+r9],3
        vpshufb xmm1,xmm1,XMMWORD PTR C_UNDERSCORE(MlasTranspose4x4BytesAvx)[rip]
        vpmaddubsw xm...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `mov`

```

        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `multiple`

```
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix/vector multiplication.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `non`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `number`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## O

### `operation`

```
    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `operations`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `over`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## P

### `PTR`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # ad...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Process`

```
//
// Process 4 rows of matrix B in a loop.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `path`

```
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `permute`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `permutes`

```
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `plus`

```
        jb      .LProcessColumnLoop4By8
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [r...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `pop`

```

        pop     rbx
        pop     rbp
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## Q

### `QGEMV`

```
    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `QWORD`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+r9...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `QgemvU8S8KernelAvx2`

```

    QgemvU8S8KernelAvx2.s

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Return`

```
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
        .equ    .LGemvU8S8KernelFrame_ReturnAddress, 16

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `r10`

```

        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `r11`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `r8d`

```
.LProcessColumnLoopSmallKBy4:
        cmp     r8d,4
        jb      .LProcessColumnLoopSmallKBySmallN
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rax`

```
        jb      .LProcessColumnLoop4By8
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [r...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rbx`

```
        push    rbp
        push    rbx

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rcx`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rdi`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rdx`

```

    C (rdx) - Supplies the address of matrix C.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `reduce`

```
        vpunpckhwd ymm2,ymm2,ymm4
        vpmaddubsw ymm5,ymm0,ymm5           # multiply and reduce
        vpmaddwd ymm5,ymm5,ymm6
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `reload`

```
.LProcessRowLoop4:
        mov     rdx,rsi                     # reload matrix B
        lea     rsi,[rsi+r9*4]              # advance matrix B by 4 r...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `remaining`

```
//
// Process the remaining 1 to 3 columns from the 4 rows.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `results`

```
        jae     .LStoreOutput4By32
        vperm2i128 ymm4,ymm5,ymm1,0x31      # interleave vector results
        vperm2i128 ymm5,ymm5,ymm1,0x20
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix/vector multiplication.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `row`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rows`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rsi`

```

    B (rsi) - Supplies the address of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `rsp`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## S

### `Single`

```
        cmp     ecx,2
        jb      .LLoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm5,WORD PTR [rdi],0
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Some`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the U8S8 kernel.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `Supplies`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `set`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `sets`

```
//
// Process sets of 32 columns from the 4 rows in a loop.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `size`

```
//
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `small`

```
//
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `step`

```
//
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `store`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `sub`

```

        sub     rcx,4
        jb      .LProcessRemainingRows
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `subtract`

```
.LProcessRemainingRows:
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `test`

```
        vpmaddwd ymm2,ymm2,ymm6
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By32
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `these`

```
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `through`

```
//
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `typically`

```
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## U

### `U8S8`

```

    QgemvU8S8KernelAvx2.s

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `uncommon`

```
// Single step through each of the columns to keep code size small for the
// uncommon path (typically the row count is a multiple of 4).
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `until`

```
//
// Some permute operations are deferred until the final store of the 4x32 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `uses`

```

    This implementation uses AVX2 instructions.

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `value`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `values`

```
//
// Broadcast the remaining 1 to 3 values from vector A.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vbroadcastss`

```
        mov     DWORD PTR .LGemvU8S8KernelFrame_mask[rsp],ebp
        vbroadcastss xmm2,DWORD PTR .LGemvU8S8KernelFrame_mask[rsp]
        vpcmpgtd xmm...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vector`

```

    This module implements the kernels for the quantized integer matrix/vector
    multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vinserti128`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm1,ymm1,xmm2,1        # concatenate vector
        vpmaddubsw ymm1,ymm0,ymm1           # multi...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vmovaps`

```
        vperm2i128 ymm2,ymm3,ymm2,0x31
        vmovaps ymm3,ymm4

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vmovd`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vmovdqu`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vmovq`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+r9...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpaddd`

```
        jnz     .LSkipAccumulateOutput4By32
        vpaddd  ymm5,ymm5,YMMWORD PTR [rbx]
        vpaddd  ymm1,ymm1,YMMWORD PTR [rbx+32]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpbroadcastd`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # ad...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpcmpeqw`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             # generate word vector [0...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpcmpgtd`

```
        vbroadcastss xmm2,DWORD PTR .LGemvU8S8KernelFrame_mask[rsp]
        vpcmpgtd xmm2,xmm2,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        ...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vperm2i128`

```
        jae     .LStoreOutput4By32
        vperm2i128 ymm4,ymm5,ymm1,0x31      # interleave vector results
        vperm2i128 ymm5,ymm5,ymm1,0x20
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpinsrb`

```
        je      .LComputeOutput4BySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+2],2
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+r9+2],6
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpinsrd`

```
        vmovd   xmm1,DWORD PTR [rdx]
        vpinsrd xmm1,xmm1,DWORD PTR [rdx+r9],1
        vpinsrd xmm1,xmm1,DWORD PTR [rax],2
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpinsrw`

```
        jb      .LProcessColumn4By1
        vpinsrw xmm1,xmm1,WORD PTR [rdx],0
        vpinsrw xmm1,xmm1,WORD PTR [rdx+r9],2
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpmaddubsw`

```
        vpunpckhwd ymm2,ymm2,ymm4
        vpmaddubsw ymm5,ymm0,ymm5           # multiply and reduce
        vpmaddwd ymm5,ymm5,ymm6
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm5,ymm0,ymm5           # multiply and reduce
        vpmaddwd ymm5,ymm5,ymm6
        vpmaddubsw ymm1,ymm0,ymm1
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpmaskmovd`

```
        jnz     .LStoreOutput4BySmallN
        vpmaskmovd xmm3,xmm2,XMMWORD PTR [rbx]
        vpaddd  xmm1,xmm1,xmm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpshufb`

```
        vpinsrd xmm1,xmm1,DWORD PTR [rax+r9],3
        vpshufb xmm1,xmm1,XMMWORD PTR C_UNDERSCORE(MlasTranspose4x4BytesAvx)[rip]
        vpmaddubsw xm...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpshufd`

```
.LBroadcastVectorARemainingBytes:
        vpshufd xmm0,xmm0,0                 # broadcast values

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm6,ymm6,ymm6             # generate word vector [0xFFFF]
        vpsrlw  ymm6,ymm6,15                # generate word vector [0x0001...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw ymm1,ymm2,ymm3           # interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
        vpunpcklbw ymm3,ymm4,ymm5
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd ymm5,ymm1,ymm3           # interleave row data words
        vpunpckhwd ymm1,ymm1,ymm3
        vpunpcklwd ymm3,ymm2,ymm4
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpunpcklbw`

```
        vmovdqu ymm5,YMMWORD PTR [rax+r9]
        vpunpcklbw ymm1,ymm2,ymm3           # interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw ymm4,ymm4,ymm5
        vpunpcklwd ymm5,ymm1,ymm3           # interleave row data words
        vpunpckhwd ymm1,ymm1,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vpxor`

```
        vpcmpgtd xmm2,xmm2,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        vpxor   xmm1,xmm1,xmm1
        lea     rax,[rdx+r9*2]              #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper

```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## W

### `WORD`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # ad...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `word`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             # generate word vector [0...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `words`

```
        vpunpckhbw ymm4,ymm4,ymm5
        vpunpcklwd ymm5,ymm1,ymm3           # interleave row data words
        vpunpckhwd ymm1,ymm1,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## X

### `XMMWORD`

```
        vpinsrd xmm1,xmm1,DWORD PTR [rax+r9],3
        vpshufb xmm1,xmm1,XMMWORD PTR C_UNDERSCORE(MlasTranspose4x4BytesAvx)[rip]
        vpmaddubsw xm...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm0`

```
        vpshufb xmm1,xmm1,XMMWORD PTR C_UNDERSCORE(MlasTranspose4x4BytesAvx)[rip]
        vpmaddubsw xmm1,xmm0,xmm1           # multiply and reduce
  ...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm1`

```
        vpunpcklbw xmm4,xmm4,xmm5
        vpunpcklwd xmm1,xmm2,xmm4           # interleave row data words
        vpunpckhwd xmm2,xmm2,xmm4
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm2`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+r9...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm3`

```
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+r9]
        vmovq   xmm4,QWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm4`

```
        vmovq   xmm3,QWORD PTR [rdx+r9]
        vmovq   xmm4,QWORD PTR [rax]
        vmovq   xmm5,QWORD PTR [rax+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm5`

```
        vmovq   xmm4,QWORD PTR [rax]
        vmovq   xmm5,QWORD PTR [rax+r9]
        vpunpcklbw xmm2,xmm2,xmm3           # interleave row data bytes
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xmm6`

```
        vpmaddubsw xmm1,xmm0,xmm1           # multiply and reduce
        vpmaddwd xmm1,xmm1,xmm6
        test    r11,r11                     # ZeroMo...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `xor`

```
.LAdvanceRowLoop4:
        xor     r11,r11                     # clear ZeroMode
        sub     rcx,4                       # decrement CountK
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## Y

### `YMMWORD`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm0`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd ymm0,DWORD PTR [rdi]
        add     rdi,4                       # ad...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm1`

```
        vmovdqu ymm5,YMMWORD PTR [rax+r9]
        vpunpcklbw ymm1,ymm2,ymm3           # interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm2`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm3`

```
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rdx+r9]
        vmovdqu ymm4,YMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm4`

```
        vmovdqu ymm3,YMMWORD PTR [rdx+r9]
        vmovdqu ymm4,YMMWORD PTR [rax]
        vmovdqu ymm5,YMMWORD PTR [rax+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm5`

```
        vmovdqu ymm4,YMMWORD PTR [rax]
        vmovdqu ymm5,YMMWORD PTR [rax+r9]
        vpunpcklbw ymm1,ymm2,ymm3           # interleave row data byt...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `ymm6`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             # generate word vector [0...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


## Z

### `ZeroMode`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)

### `zero`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
        vpcmpeqw ymm6,ymm6,ymm6             #...
```

[↑ Back to docs](QgemvU8S8KernelAvx2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
