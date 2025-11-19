# Keywords Index: ErfKernelFma3.S

**Source:** `third_party/mlas/lib/x86_64/ErfKernelFma3.S`
**Total Keywords:** 208

---


## A

### `AVX`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `above`

```
.LErfProcessRemainingCount:
        add     rdx,32                          # correct for over-subtract above
        jz      .LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `abs`

```
        vandps  ymm7,ymm3,ymm15                 # vsign3
        vandnps ymm0,ymm15,ymm0                 # abs(vx0)  va0
        vandnps ymm1,ymm15,ym...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `add`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `advance`

```

        add     rdi,32*4                        # advance by 4*8 elements
        add     rsi,32*4
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## B

### `BiggerNumbers`

```

.BiggerNumbers:
        vbroadcastss ymm8,ErfBIG_P0[rax]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `BiggerNumbersRemaining`

```

.BiggerNumbersRemaining:
        vbroadcastss ymm15,ErfBIG_P1[rax]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `block`

```
//
// Structure layout for the erf constants block.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `buffer`

```
    This module implements a kernel for computing the error function for a
    buffer of elements.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## C

### `C_UNDERSCORE`

```

        .globl  C_UNDERSCORE(MlasErfKernelFma3)
C_UNDERSCORE(MlasErfKernelFma3):
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `computing`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `constants`

```
//
// Structure layout for the erf constants block.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `copy`

```

        # copy sign
        vorps   ymm0,ymm8,YMMWORD PTR ErfBuffer0[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `correct`

```
.LErfProcessRemainingCount:
        add     rdx,32                          # correct for over-subtract above
        jz      .LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## D

### `DWORD`

```
.LErfProcess1x8:
        mov     DWORD PTR ErfKernelFrame_CountN[rsp],edx
        vbroadcastss ymm3,DWORD PTR ErfKernelFrame_CountN[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## E

### `ErfBIG_P0`

```
        .equ    ErfReserve0, 32
        .equ    ErfBIG_P0, 36
        .equ    ErfBIG_P1, 40
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBIG_P1`

```
        .equ    ErfBIG_P0, 36
        .equ    ErfBIG_P1, 40
        .equ    ErfBIG_P2, 44
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBIG_P2`

```
        .equ    ErfBIG_P1, 40
        .equ    ErfBIG_P2, 44
        .equ    ErfBIG_P3, 48
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBIG_P3`

```
        .equ    ErfBIG_P2, 44
        .equ    ErfBIG_P3, 48
        .equ    ErfBIG_P4, 52
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBIG_P4`

```
        .equ    ErfBIG_P3, 48
        .equ    ErfBIG_P4, 52
        .equ    ErfBIG_P5, 56
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBIG_P5`

```
        .equ    ErfBIG_P4, 52
        .equ    ErfBIG_P5, 56
        .equ    ErfBIG_P6_Minus_One, 60
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBIG_P6_Minus_One`

```
        .equ    ErfBIG_P5, 56
        .equ    ErfBIG_P6_Minus_One, 60
        .equ    ErfNegZero, 64
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBuffer0`

```
//
        .equ    ErfBuffer0, 0
        .equ    ErfBuffer1, 128
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfBuffer1`

```
        .equ    ErfBuffer0, 0
        .equ    ErfBuffer1, 128
        .equ    ErfKernelFrame_CountN, 256
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfKernelFma3`

```

    ErfKernelFma3.s

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfKernelFrame_CountN`

```
        .equ    ErfBuffer1, 128
        .equ    ErfKernelFrame_CountN, 256
        .equ    ErfKernelFrame_ReturnAddress, 256+8
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfKernelFrame_ReturnAddress`

```
        .equ    ErfKernelFrame_CountN, 256
        .equ    ErfKernelFrame_ReturnAddress, 256+8

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfNegZero`

```
        .equ    ErfBIG_P6_Minus_One, 60
        .equ    ErfNegZero, 64
        .equ    ErfOne, 68
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfOne`

```
        .equ    ErfNegZero, 64
        .equ    ErfOne, 68

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfReserve0`

```
        .equ    ErfSMALL_P5_Minus_One, 28
        .equ    ErfReserve0, 32
        .equ    ErfBIG_P0, 36
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSMALL_P0`

```
        .equ    ErfSplitBoundary, 4
        .equ    ErfSMALL_P0, 8
        .equ    ErfSMALL_P1, 12
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSMALL_P1`

```
        .equ    ErfSMALL_P0, 8
        .equ    ErfSMALL_P1, 12
        .equ    ErfSMALL_P2, 16
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSMALL_P2`

```
        .equ    ErfSMALL_P1, 12
        .equ    ErfSMALL_P2, 16
        .equ    ErfSMALL_P3, 20
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSMALL_P3`

```
        .equ    ErfSMALL_P2, 16
        .equ    ErfSMALL_P3, 20
        .equ    ErfSMALL_P4, 24
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSMALL_P4`

```
        .equ    ErfSMALL_P3, 20
        .equ    ErfSMALL_P4, 24
        .equ    ErfSMALL_P5_Minus_One, 28
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSMALL_P5_Minus_One`

```
        .equ    ErfSMALL_P4, 24
        .equ    ErfSMALL_P5_Minus_One, 28
        .equ    ErfReserve0, 32
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfSplitBoundary`

```
        .equ    ErfUpperAbsRange, 0
        .equ    ErfSplitBoundary, 4
        .equ    ErfSMALL_P0, 8
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ErfUpperAbsRange`

```

        .equ    ErfUpperAbsRange, 0
        .equ    ErfSplitBoundary, 4
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ExpConstOffset`

```

        .equ    ExpConstOffset, 72
        .equ    Exp_UpperRange, 0 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_C`

```
        .equ    Exp_P6, 44 + ExpConstOffset
        .equ    Exp_C, 48 + ExpConstOffset
        .equ    Exp_X7F, 52 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_Log2Reciprocal`

```
        .equ    Exp_LowerRange, 4 + ExpConstOffset
        .equ    Exp_Log2Reciprocal, 8 + ExpConstOffset
        .equ    Exp_log2_hi, 12 + ExpConstOf...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_LowerRange`

```
        .equ    Exp_UpperRange, 0 + ExpConstOffset
        .equ    Exp_LowerRange, 4 + ExpConstOffset
        .equ    Exp_Log2Reciprocal, 8 + ExpConst...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P0`

```
        .equ    Exp_log2_lo, 16 + ExpConstOffset
        .equ    Exp_P0, 20 + ExpConstOffset
        .equ    Exp_P1, 24 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P1`

```
        .equ    Exp_P0, 20 + ExpConstOffset
        .equ    Exp_P1, 24 + ExpConstOffset
        .equ    Exp_P2, 28 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P2`

```
        .equ    Exp_P1, 24 + ExpConstOffset
        .equ    Exp_P2, 28 + ExpConstOffset
        .equ    Exp_P3, 32 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P3`

```
        .equ    Exp_P2, 28 + ExpConstOffset
        .equ    Exp_P3, 32 + ExpConstOffset
        .equ    Exp_P4, 36 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P4`

```
        .equ    Exp_P3, 32 + ExpConstOffset
        .equ    Exp_P4, 36 + ExpConstOffset
        .equ    Exp_P5, 40 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P5`

```
        .equ    Exp_P4, 36 + ExpConstOffset
        .equ    Exp_P5, 40 + ExpConstOffset
        .equ    Exp_P6, 44 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_P6`

```
        .equ    Exp_P5, 40 + ExpConstOffset
        .equ    Exp_P6, 44 + ExpConstOffset
        .equ    Exp_C, 48 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_UpperRange`

```
        .equ    ExpConstOffset, 72
        .equ    Exp_UpperRange, 0 + ExpConstOffset
        .equ    Exp_LowerRange, 4 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_X7F`

```
        .equ    Exp_C, 48 + ExpConstOffset
        .equ    Exp_X7F, 52 + ExpConstOffset

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_log2_hi`

```
        .equ    Exp_Log2Reciprocal, 8 + ExpConstOffset
        .equ    Exp_log2_hi, 12 + ExpConstOffset
        .equ    Exp_log2_lo, 16 + ExpConstOffs...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Exp_log2_lo`

```
        .equ    Exp_log2_hi, 12 + ExpConstOffset
        .equ    Exp_log2_lo, 16 + ExpConstOffset
        .equ    Exp_P0, 20 + ExpConstOffset
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `edx`

```
.LErfProcess1x8:
        mov     DWORD PTR ErfKernelFrame_CountN[rsp],edx
        vbroadcastss ymm3,DWORD PTR ErfKernelFrame_CountN[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `elements`

```
    This module implements a kernel for computing the error function for a
    buffer of elements.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `equ`

```

        .equ    ErfUpperAbsRange, 0
        .equ    ErfSplitBoundary, 4
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `erf`

```
//
// Structure layout for the erf constants block.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `error`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp`

```

        # expf(ymm8 -- ymm11)
        vmaxps  ymm8,ymm8,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp_p1`

```
        vbroadcastss ymm13,Exp_P2[rax]
        vfmadd213ps ymm8,ymm0,ymm14             # *+ exp_p1
        vfmadd213ps ymm9,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp_p2`

```
        vbroadcastss ymm12,Exp_P3[rax]
        vfmadd213ps ymm8,ymm0,ymm13             # *+ exp_p2
        vfmadd213ps ymm9,ymm1,ymm13
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp_p3`

```
        vbroadcastss ymm15,Exp_P4[rax]
        vfmadd213ps ymm8,ymm0,ymm12             # *+ exp_p3
        vfmadd213ps ymm9,ymm1,ymm12
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp_p4`

```
        vbroadcastss ymm14,Exp_P5[rax]
        vfmadd213ps ymm8,ymm0,ymm15             # *+ exp_p4
        vfmadd213ps ymm9,ymm1,ymm15
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp_p5`

```
        vbroadcastss ymm13,Exp_P6[rax]
        vfmadd213ps ymm8,ymm0,ymm14             # *+ exp_p5
        vfmadd213ps ymm9,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `exp_p6`

```
        vbroadcastss ymm12,Exp_X7F[rax]
        vfmadd213ps ymm8,ymm0,ymm13             # *+ exp_p6
        vfmadd213ps ymm9,ymm1,ymm13
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `expf`

```

        # expf(ymm8 -- ymm11)
        vmaxps  ymm8,ymm8,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## F

### `for`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `force`

```
        vbroadcastss ymm8,ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 # force abs value in range
        vminps  ymm1,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `frame`

```
//
// Stack frame layout for the erf kernel.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `function`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `fused`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## G

### `globl`

```

        .globl  C_UNDERSCORE(MlasErfKernelFma3)
C_UNDERSCORE(MlasErfKernelFma3):
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `implementation`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `implements`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `instructions`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## J

### `jae`

```
        sub     rdx,32
        jae     .LComputeErf4x8Loop

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## K

### `kernel`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## L

### `LComputeErf4x8Loop`

```

.LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfNegZero[rax]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `LErfBatchExp`

```
        add     rdx,32                          # correct for over-subtract above
        jz      .LErfBatchExp

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `LErfProcess1x8`

```

.LErfProcess1x8:
        mov     DWORD PTR ErfKernelFrame_CountN[rsp],edx
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `LErfProcessRemainingCount`

```
        sub     rdx,8*4
        jb      .LErfProcessRemainingCount

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `layout`

```
//
// Structure layout for the erf constants block.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `lea`

```
        sub     rsp,ErfKernelFrame_ReturnAddress
        lea     rax,C_UNDERSCORE(MlasErfConstants)[rip]

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `log2_hi`

```
        .equ    Exp_Log2Reciprocal, 8 + ExpConstOffset
        .equ    Exp_log2_hi, 12 + ExpConstOffset
        .equ    Exp_log2_lo, 16 + ExpConstOffs...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `log_2_lo`

```
        vbroadcastss ymm8,Exp_P0[rax]
        vfmadd231ps ymm0,ymm4,ymm15             # vf += vr * log_2_lo
        vfmadd231ps ymm1,ymm5,ymm15
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `MlasErfConstants`

```
        sub     rsp,ErfKernelFrame_ReturnAddress
        lea     rax,C_UNDERSCORE(MlasErfConstants)[rip]

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `MlasErfKernelFma3`

```

        .globl  C_UNDERSCORE(MlasErfKernelFma3)
C_UNDERSCORE(MlasErfKernelFma3):
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `MlasMaskMoveAvx`

```

        vpcmpgtd ymm3,ymm3,YMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        vbroadcastss ymm15,ErfNegZero[rax]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `merge`

```

        # merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `module`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `mov`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `multiply`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `number`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `numbers`

```

        # merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## O

### `Output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `original`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `over`

```
.LErfProcessRemainingCount:
        add     rdx,32                          # correct for over-subtract above
        jz      .LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## P

### `PTR`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `process`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## R

### `Return`

```
        .equ    ErfKernelFrame_CountN, 256
        .equ    ErfKernelFrame_ReturnAddress, 256+8

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `range`

```
        vbroadcastss ymm8,ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 # force abs value in range
        vminps  ymm1,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rax`

```
        sub     rsp,ErfKernelFrame_ReturnAddress
        lea     rax,C_UNDERSCORE(MlasErfConstants)[rip]

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rdx`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `result`

```

        # merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ret`

```
        add     rsp,ErfKernelFrame_ReturnAddress
        ret

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `round`

```

        vsubps  ymm4,ymm4,ymm13                 # vr = round()
        vsubps  ymm5,ymm5,ymm13
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel for the error function.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rsi`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `rsp`

```
C_UNDERSCORE(MlasErfKernelFma3):
        sub     rsp,ErfKernelFrame_ReturnAddress
        lea     rax,C_UNDERSCORE(MlasErfConstants)[rip]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## S

### `Stack`

```
//
// Stack frame layout for the erf kernel.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Structure`

```
//
// Structure layout for the erf constants block.
//
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `sign`

```

        vandps  ymm4,ymm0,ymm15                 # vsign0
        vandps  ymm5,ymm1,ymm15                 # vsign1
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `small`

```

        # merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `square`

```
        vbroadcastss ymm15,ErfSMALL_P1[rax]
        vmulps  ymm4,ymm0,ymm0                  # vs0 (square)
        vmulps  ymm5,ymm1,ymm1             ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `sub`

```
C_UNDERSCORE(MlasErfKernelFma3):
        sub     rsp,ErfKernelFrame_ReturnAddress
        lea     rax,C_UNDERSCORE(MlasErfConstants)[rip]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `subtract`

```
.LErfProcessRemainingCount:
        add     rdx,32                          # correct for over-subtract above
        jz      .LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## T

### `This`

```

    This module implements a kernel for computing the error function for a
    buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `uses`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `va0`

```
        vandps  ymm7,ymm3,ymm15                 # vsign3
        vandnps ymm0,ymm15,ymm0                 # abs(vx0)  va0
        vandnps ymm1,ymm15,ym...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `va1`

```
        vandnps ymm0,ymm15,ymm0                 # abs(vx0)  va0
        vandnps ymm1,ymm15,ymm1                 # abs(vx1)  va1
        vandnps ymm2,y...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `va2`

```
        vandnps ymm1,ymm15,ymm1                 # abs(vx1)  va1
        vandnps ymm2,ymm15,ymm2                 # abs(vx2)  va2
        vandnps ymm3,y...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `va3`

```
        vandnps ymm2,ymm15,ymm2                 # abs(vx2)  va2
        vandnps ymm3,ymm15,ymm3                 # abs(vx3)  va3

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `value`

```
        vbroadcastss ymm8,ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 # force abs value in range
        vminps  ymm1,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vandnps`

```
        vandps  ymm7,ymm3,ymm15                 # vsign3
        vandnps ymm0,ymm15,ymm0                 # abs(vx0)  va0
        vandnps ymm1,ymm15,ym...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vandps`

```

        vandps  ymm4,ymm0,ymm15                 # vsign0
        vandps  ymm5,ymm1,ymm15                 # vsign1
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vbroadcastss`

```
.LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vcmpgtps`

```

        vcmpgtps ymm4,ymm0,ymm12                # vmask0
        vcmpgtps ymm5,ymm1,ymm12                # vmask1
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vcvttps2dq`

```

        vcvttps2dq ymm4,ymm4
        vcvttps2dq ymm5,ymm5
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel for the error function.

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vfmadd213ps`

```
        vbroadcastss ymm14,ErfSMALL_P2[rax]
        vfmadd213ps ymm8,ymm4,ymm15
        vfmadd213ps ymm9,ymm5,ymm15
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vfmadd231ps`

```
        vbroadcastss ymm8,Exp_P0[rax]
        vfmadd231ps ymm0,ymm4,ymm15             # vf += vr * log_2_lo
        vfmadd231ps ymm1,ymm5,ymm15
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmask0`

```

        vcmpgtps ymm4,ymm0,ymm12                # vmask0
        vcmpgtps ymm5,ymm1,ymm12                # vmask1
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmask1`

```
        vcmpgtps ymm4,ymm0,ymm12                # vmask0
        vcmpgtps ymm5,ymm1,ymm12                # vmask1
        vcmpgtps ymm6,ymm2,ymm12    ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmask2`

```
        vcmpgtps ymm5,ymm1,ymm12                # vmask1
        vcmpgtps ymm6,ymm2,ymm12                # vmask2
        vcmpgtps ymm7,ymm3,ymm12    ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmask3`

```
        vcmpgtps ymm6,ymm2,ymm12                # vmask2
        vcmpgtps ymm7,ymm3,ymm12                # vmask3

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmaskmovps`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmaskmovps ymm0,ymm3,YMMWORD PTR [rdi]  # original input vx0

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmaxps`

```
        # expf(ymm8 -- ymm11)
        vmaxps  ymm8,ymm8,ymm14
        vmaxps  ymm9,ymm9,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vminps`

```
        vbroadcastss ymm8,ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 # force abs value in range
        vminps  ymm1,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmovaps`

```
        vminps  ymm3,ymm3,ymm14
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmovups`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vmulps`

```
        vbroadcastss ymm15,ErfSMALL_P1[rax]
        vmulps  ymm4,ymm0,ymm0                  # vs0 (square)
        vmulps  ymm5,ymm1,ymm1             ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vorps`

```
        # merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfBuffer1[rsp]
        vorps   ymm9,ymm9,YMMWORD PTR ErfBuffer1[rsp+32]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vpaddd`

```
        vbroadcastss ymm15,ErfOne[rax]
        vpaddd  ymm4,ymm4,ymm12                 # +127
        vpaddd  ymm5,ymm5,ymm12
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vpcmpgtd`

```

        vpcmpgtd ymm3,ymm3,YMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        vbroadcastss ymm15,ErfNegZero[rax]
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vpslld`

```

        vpslld  ymm4,ymm4,23
        vpslld  ymm5,ymm5,23
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vs0`

```
        vbroadcastss ymm15,ErfSMALL_P1[rax]
        vmulps  ymm4,ymm0,ymm0                  # vs0 (square)
        vmulps  ymm5,ymm1,ymm1             ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vs1`

```
        vmulps  ymm4,ymm0,ymm0                  # vs0 (square)
        vmulps  ymm5,ymm1,ymm1                  # vs1
        vmulps  ymm6,ymm2,ymm2   ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vs2`

```
        vmulps  ymm5,ymm1,ymm1                  # vs1
        vmulps  ymm6,ymm2,ymm2                  # vs2
        vmulps  ymm7,ymm3,ymm3            ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vs3`

```
        vmulps  ymm6,ymm2,ymm2                  # vs2
        vmulps  ymm7,ymm3,ymm3                  # vs3

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vsign0`

```

        vandps  ymm4,ymm0,ymm15                 # vsign0
        vandps  ymm5,ymm1,ymm15                 # vsign1
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vsign1`

```
        vandps  ymm4,ymm0,ymm15                 # vsign0
        vandps  ymm5,ymm1,ymm15                 # vsign1
        vandps  ymm6,ymm2,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vsign2`

```
        vandps  ymm5,ymm1,ymm15                 # vsign1
        vandps  ymm6,ymm2,ymm15                 # vsign2
        vandps  ymm7,ymm3,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vsign3`

```
        vandps  ymm6,ymm2,ymm15                 # vsign2
        vandps  ymm7,ymm3,ymm15                 # vsign3
        vandnps ymm0,ymm15,ymm0     ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vsubps`

```

        vsubps  ymm4,ymm4,ymm13                 # vr = round()
        vsubps  ymm5,ymm5,ymm13
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vx0`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vx1`

```
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+32]       # original input vx1
        vmov...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vx2`

```
        vmovups ymm1,YMMWORD PTR [rdi+32]       # original input vx1
        vmovups ymm2,YMMWORD PTR [rdi+64]       # original input vx2
        vmov...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vx3`

```
        vmovups ymm2,YMMWORD PTR [rdi+64]       # original input vx2
        vmovups ymm3,YMMWORD PTR [rdi+96]       # original input vx3

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vxorps`

```
        vbroadcastss ymm4,Exp_Log2Reciprocal[rax]
        vxorps  ymm8,ymm8,ymm15
        vxorps  ymm9,ymm9,ymm15
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `vzeroupper`

```
.LErfBatchExp:
        vzeroupper
        add     rsp,ErfKernelFrame_ReturnAddress
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


## Y

### `YMMWORD`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm0`

```
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
        vmovups ymm1,YMMWORD PTR [rdi+...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm1`

```
.LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm10`

```
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
        vmovaps ymm11,ymm8
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm11`

```
        vmovaps ymm10,ymm8
        vmovaps ymm11,ymm8

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm12`

```

        vbroadcastss ymm12,ErfSplitBoundary[rax]
        vfmadd213ps ymm8,ymm0,ymm0
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm13`

```

        vbroadcastss ymm13,ErfSMALL_P3[rax]
        vfmadd213ps ymm8,ymm4,ymm14
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm14`

```

        vbroadcastss ymm14,ErfUpperAbsRange[rax]
        vmovups YMMWORD PTR ErfBuffer0[rsp],ymm4
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm15`

```
.LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rdi]          # original input vx0
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm2`

```
        vmovups ymm1,YMMWORD PTR [rdi+32]       # original input vx1
        vmovups ymm2,YMMWORD PTR [rdi+64]       # original input vx2
        vmov...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm3`

```
        vmovups ymm2,YMMWORD PTR [rdi+64]       # original input vx2
        vmovups ymm3,YMMWORD PTR [rdi+96]       # original input vx3

```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm4`

```

        vandps  ymm4,ymm0,ymm15                 # vsign0
        vandps  ymm5,ymm1,ymm15                 # vsign1
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm5`

```
        vandps  ymm4,ymm0,ymm15                 # vsign0
        vandps  ymm5,ymm1,ymm15                 # vsign1
        vandps  ymm6,ymm2,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm6`

```
        vandps  ymm5,ymm1,ymm15                 # vsign1
        vandps  ymm6,ymm2,ymm15                 # vsign2
        vandps  ymm7,ymm3,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm7`

```
        vandps  ymm6,ymm2,ymm15                 # vsign2
        vandps  ymm7,ymm3,ymm15                 # vsign3
        vandnps ymm0,ymm15,ymm0     ...
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm8`

```

        vbroadcastss ymm8,ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 # force abs value in range
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)

### `ymm9`

```
        vminps  ymm3,ymm3,ymm14
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
```

[↑ Back to docs](ErfKernelFma3_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
