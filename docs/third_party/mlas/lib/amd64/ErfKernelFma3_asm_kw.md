# Keywords Index: ErfKernelFma3.asm

**Source:** `third_party/mlas/lib/amd64/ErfKernelFma3.asm`
**Total Keywords:** 245

---


## A

### `AVX`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `above`

```
LErfProcessRemainingCount:
        add     r8,32                           ; correct for over-subtract above
        jz      LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `abs`

```
        vandps  ymm7,ymm3,ymm15                 ; vsign3
        vandnps ymm0,ymm15,ymm0                 ; abs(vx0)  va0
        vandnps ymm1,ymm15,ym...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `add`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `advance`

```

        add     rcx,32*4                        ; advance by 4*8 elements
        add     rdx,32*4
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `alloc_stack`

```

        alloc_stack (ErfKernelFrame.ReturnAddress)

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `asm`

```
;
;   ErfKernelFma3.asm
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `block`

```
;
; Structure layout for the erf constants block.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `buffer`

```
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `CountN`

```
        Padding1 QWORD ?
        CountN QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `computing`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `constants`

```
;
; Structure layout for the erf constants block.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `copy`

```

        ; copy sign
        vorps   ymm0,ymm8,YMMWORD PTR ErfKernelFrame.ErfBuffer0[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `correct`

```
LErfProcessRemainingCount:
        add     r8,32                           ; correct for over-subtract above
        jz      LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## D

### `DUP`

```

        ErfBuffer0 OWORD 8 DUP(?)
        ErfBuffer1 OWORD 8 DUP(?)
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `DWORD`

```

        ErfUpperAbsRange DWORD ?
        ErfSplitBoundary DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## E

### `END`

```

ErfConstants ENDS

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ENDS`

```

ErfConstants ENDS

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasErfConstants:NEAR
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P0`

```
        ErfReserve0 DWORD ?
        ErfBIG_P0 DWORD ?
        ErfBIG_P1 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P1`

```
        ErfBIG_P0 DWORD ?
        ErfBIG_P1 DWORD ?
        ErfBIG_P2 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P2`

```
        ErfBIG_P1 DWORD ?
        ErfBIG_P2 DWORD ?
        ErfBIG_P3 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P3`

```
        ErfBIG_P2 DWORD ?
        ErfBIG_P3 DWORD ?
        ErfBIG_P4 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P4`

```
        ErfBIG_P3 DWORD ?
        ErfBIG_P4 DWORD ?
        ErfBIG_P5 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P5`

```
        ErfBIG_P4 DWORD ?
        ErfBIG_P5 DWORD ?
        ErfBIG_P6_Minus_One DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBIG_P6_Minus_One`

```
        ErfBIG_P5 DWORD ?
        ErfBIG_P6_Minus_One DWORD ?
        ErfNegZero DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBuffer0`

```

        ErfBuffer0 OWORD 8 DUP(?)
        ErfBuffer1 OWORD 8 DUP(?)
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfBuffer1`

```
        ErfBuffer0 OWORD 8 DUP(?)
        ErfBuffer1 OWORD 8 DUP(?)
        SavedXmm6 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfConstants`

```
        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasErfConstants:NEAR

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfKernelFma3`

```
;
;   ErfKernelFma3.asm
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfKernelFrame`

```

ErfKernelFrame STRUCT

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfNegZero`

```
        ErfBIG_P6_Minus_One DWORD ?
        ErfNegZero DWORD ?
        ErfOne DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfOne`

```
        ErfNegZero DWORD ?
        ErfOne DWORD ?

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfReserve0`

```
        ErfSMALL_P5_Minus_One DWORD ?
        ErfReserve0 DWORD ?
        ErfBIG_P0 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSMALL_P0`

```
        ErfSplitBoundary DWORD ?
        ErfSMALL_P0 DWORD ?
        ErfSMALL_P1 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSMALL_P1`

```
        ErfSMALL_P0 DWORD ?
        ErfSMALL_P1 DWORD ?
        ErfSMALL_P2 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSMALL_P2`

```
        ErfSMALL_P1 DWORD ?
        ErfSMALL_P2 DWORD ?
        ErfSMALL_P3 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSMALL_P3`

```
        ErfSMALL_P2 DWORD ?
        ErfSMALL_P3 DWORD ?
        ErfSMALL_P4 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSMALL_P4`

```
        ErfSMALL_P3 DWORD ?
        ErfSMALL_P4 DWORD ?
        ErfSMALL_P5_Minus_One DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSMALL_P5_Minus_One`

```
        ErfSMALL_P4 DWORD ?
        ErfSMALL_P5_Minus_One DWORD ?
        ErfReserve0 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfSplitBoundary`

```
        ErfUpperAbsRange DWORD ?
        ErfSplitBoundary DWORD ?
        ErfSMALL_P0 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ErfUpperAbsRange`

```

        ErfUpperAbsRange DWORD ?
        ErfSplitBoundary DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_C`

```
        Exp_P6 DWORD ?
        Exp_C DWORD ?
        Exp_X7F DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_Log2Reciprocal`

```
        Exp_LowerRange DWORD ?
        Exp_Log2Reciprocal DWORD ?
        Exp_log2_hi DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_LowerRange`

```
        Exp_UpperRange DWORD ?
        Exp_LowerRange DWORD ?
        Exp_Log2Reciprocal DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P0`

```
        Exp_log2_lo DWORD ?
        Exp_P0 DWORD ?
        Exp_P1 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P1`

```
        Exp_P0 DWORD ?
        Exp_P1 DWORD ?
        Exp_P2 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P2`

```
        Exp_P1 DWORD ?
        Exp_P2 DWORD ?
        Exp_P3 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P3`

```
        Exp_P2 DWORD ?
        Exp_P3 DWORD ?
        Exp_P4 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P4`

```
        Exp_P3 DWORD ?
        Exp_P4 DWORD ?
        Exp_P5 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P5`

```
        Exp_P4 DWORD ?
        Exp_P5 DWORD ?
        Exp_P6 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_P6`

```
        Exp_P5 DWORD ?
        Exp_P6 DWORD ?
        Exp_C DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_UpperRange`

```

        Exp_UpperRange DWORD ?
        Exp_LowerRange DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_X7F`

```
        Exp_C DWORD ?
        Exp_X7F DWORD ?

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_log2_hi`

```
        Exp_Log2Reciprocal DWORD ?
        Exp_log2_hi DWORD ?
        Exp_log2_lo DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Exp_log2_lo`

```
        Exp_log2_hi DWORD ?
        Exp_log2_lo DWORD ?
        Exp_P0 DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `elements`

```
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `erf`

```
;
; Structure layout for the erf constants block.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `error`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp`

```

        ; expf(ymm8 -- ymm11)
        vmaxps  ymm8,ymm8,ymm14
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp_p1`

```
        vbroadcastss ymm13,ErfConstants.Exp_P2[rax]
        vfmadd213ps ymm8,ymm0,ymm14             ; *+ exp_p1
        vfmadd213ps ymm9,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp_p2`

```
        vbroadcastss ymm12,ErfConstants.Exp_P3[rax]
        vfmadd213ps ymm8,ymm0,ymm13             ; *+ exp_p2
        vfmadd213ps ymm9,ymm1,ymm13
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp_p3`

```
        vbroadcastss ymm15,ErfConstants.Exp_P4[rax]
        vfmadd213ps ymm8,ymm0,ymm12             ; *+ exp_p3
        vfmadd213ps ymm9,ymm1,ymm12
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp_p4`

```
        vbroadcastss ymm14,ErfConstants.Exp_P5[rax]
        vfmadd213ps ymm8,ymm0,ymm15             ; *+ exp_p4
        vfmadd213ps ymm9,ymm1,ymm15
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp_p5`

```
        vbroadcastss ymm13,ErfConstants.Exp_P6[rax]
        vfmadd213ps ymm8,ymm0,ymm14             ; *+ exp_p5
        vfmadd213ps ymm9,ymm1,ymm14
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `exp_p6`

```
        vbroadcastss ymm12,ErfConstants.Exp_X7F[rax]
        vfmadd213ps ymm8,ymm0,ymm13             ; *+ exp_p6
        vfmadd213ps ymm9,ymm1,ymm13
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `expf`

```

        ; expf(ymm8 -- ymm11)
        vmaxps  ymm8,ymm8,ymm14
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## F

### `for`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `force`

```
        vbroadcastss ymm8,ErfConstants.ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 ; force abs value in range
        vminps  ymm...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the erf kernel.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `function`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `fused`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `implements`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## J

### `jae`

```
        sub     r8,32
        jae     LComputeErf4x8Loop

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## L

### `LBiggerNumbers`

```

LBiggerNumbers:
        vbroadcastss ymm8,ErfConstants.ErfBIG_P0[rax]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `LBiggerNumbersRemaining`

```

LBiggerNumbersRemaining:
        vbroadcastss ymm15,ErfConstants.ErfBIG_P1[rax]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `LComputeErf4x8Loop`

```

LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `LErfBatchExp`

```
        add     r8,32                           ; correct for over-subtract above
        jz      LErfBatchExp

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `LErfProcess1x8`

```

LErfProcess1x8:
        mov     DWORD PTR ErfKernelFrame.CountN[rsp],r8d
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `LErfProcessRemainingCount`

```
        sub     r8,8*4
        jb      LErfProcessRemainingCount

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `layout`

```
;
; Structure layout for the erf constants block.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `lea`

```

        lea     rax,MlasErfConstants
        sub     r8,8*4
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `log2_hi`

```
        Exp_Log2Reciprocal DWORD ?
        Exp_log2_hi DWORD ?
        Exp_log2_lo DWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `log_2_lo`

```
        vbroadcastss ymm8,ErfConstants.Exp_P0[rax]
        vfmadd231ps ymm0,ymm4,ymm15             ; vf += vr * log_2_lo
        vfmadd231ps ymm1,ymm5...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `MlasErfConstants`

```
        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasErfConstants:NEAR

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `MlasErfKernelFma3`

```

        NESTED_ENTRY MlasErfKernelFma3, _TEXT

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `MlasMaskMoveAvx`

```

        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasErfConstants:NEAR
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `merge`

```

        ; merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfKernelFrame.ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `module`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `mov`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `movaps`

```
        vminps  ymm3,ymm3,ymm14
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `multiply`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasErfConstants:NEAR
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasErfKernelFma3, _TEXT

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasErfKernelFma3, _TEXT

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `number`

```
;
;   N (r8)  - Supplies the number of elements to process.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `numbers`

```

        ; merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfKernelFrame.ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## O

### `OWORD`

```

        ErfBuffer0 OWORD 8 DUP(?)
        ErfBuffer1 OWORD 8 DUP(?)
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `original`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `over`

```
LErfProcessRemainingCount:
        add     r8,32                           ; correct for over-subtract above
        jz      LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## P

### `PTR`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Padding0`

```
        SavedXmm15 OWORD ?
        Padding0 QWORD ?
        Padding1 QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Padding1`

```
        Padding0 QWORD ?
        Padding1 QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `process`

```
;
;   N (r8)  - Supplies the number of elements to process.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## Q

### `QWORD`

```
        SavedXmm15 OWORD ?
        Padding0 QWORD ?
        Padding1 QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## R

### `Return`

```
        CountN QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ReturnAddress`

```
        CountN QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `r8d`

```
LErfProcess1x8:
        mov     DWORD PTR ErfKernelFrame.CountN[rsp],r8d
        vbroadcastss ymm3,DWORD PTR ErfKernelFrame.CountN[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `range`

```
        vbroadcastss ymm8,ErfConstants.ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 ; force abs value in range
        vminps  ymm...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `rax`

```

        lea     rax,MlasErfConstants
        sub     r8,8*4
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `rdx`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `result`

```

        ; merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfKernelFrame.ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ret`

```

        ret

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `round`

```

        vsubps  ymm4,ymm4,ymm13                 ; vr = round()
        vsubps  ymm5,ymm5,ymm13
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `routine`

```
;
;   This routine implements a vectorized kernel for the error function.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `rsp`

```
        vbroadcastss ymm14,ErfConstants.ErfUpperAbsRange[rax]
        vmovups YMMWORD PTR ErfKernelFrame.ErfBuffer0[rsp],ymm4
        vmovups YMMWORD ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## S

### `STRUCT`

```

ErfConstants STRUCT

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm11`

```
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm12`

```
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm13`

```
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm14`

```
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm15`

```
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
        Padding0 QWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm6`

```
        ErfBuffer1 OWORD 8 DUP(?)
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the erf kernel.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Structure`

```
;
; Structure layout for the erf constants block.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `Supplies`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `save_xmm128`

```

        save_xmm128 xmm6,ErfKernelFrame.SavedXmm6
        save_xmm128 xmm7,ErfKernelFrame.SavedXmm7
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `sign`

```

        vandps  ymm4,ymm0,ymm15                 ; vsign0
        vandps  ymm5,ymm1,ymm15                 ; vsign1
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `small`

```

        ; merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfKernelFrame.ErfBuffer1[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `square`

```
        vbroadcastss ymm15,ErfConstants.ErfSMALL_P1[rax]
        vmulps  ymm4,ymm0,ymm0                  ; vs0 (square)
        vmulps  ymm5,ymm1,ymm1...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `sub`

```
        lea     rax,MlasErfConstants
        sub     r8,8*4
        jb      LErfProcessRemainingCount
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `subtract`

```
LErfProcessRemainingCount:
        add     r8,32                           ; correct for over-subtract above
        jz      LErfBatchExp
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## T

### `This`

```
;
;   This module implements a kernel for computing the error function for a
;   buffer of elements.
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `va0`

```
        vandps  ymm7,ymm3,ymm15                 ; vsign3
        vandnps ymm0,ymm15,ymm0                 ; abs(vx0)  va0
        vandnps ymm1,ymm15,ym...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `va1`

```
        vandnps ymm0,ymm15,ymm0                 ; abs(vx0)  va0
        vandnps ymm1,ymm15,ymm1                 ; abs(vx1)  va1
        vandnps ymm2,y...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `va2`

```
        vandnps ymm1,ymm15,ymm1                 ; abs(vx1)  va1
        vandnps ymm2,ymm15,ymm2                 ; abs(vx2)  va2
        vandnps ymm3,y...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `va3`

```
        vandnps ymm2,ymm15,ymm2                 ; abs(vx2)  va2
        vandnps ymm3,ymm15,ymm3                 ; abs(vx3)  va3

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `value`

```
        vbroadcastss ymm8,ErfConstants.ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 ; force abs value in range
        vminps  ymm...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vandnps`

```
        vandps  ymm7,ymm3,ymm15                 ; vsign3
        vandnps ymm0,ymm15,ymm0                 ; abs(vx0)  va0
        vandnps ymm1,ymm15,ym...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vandps`

```

        vandps  ymm4,ymm0,ymm15                 ; vsign0
        vandps  ymm5,ymm1,ymm15                 ; vsign1
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vbroadcastss`

```
LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vcmpgtps`

```

        vcmpgtps ymm4,ymm0,ymm12                ; vmask0
        vcmpgtps ymm5,ymm1,ymm12                ; vmask1
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vcvttps2dq`

```

        vcvttps2dq  ymm4,ymm4
        vcvttps2dq  ymm5,ymm5
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vectorized`

```
;
;   This routine implements a vectorized kernel for the error function.
;
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vfmadd213ps`

```
        vbroadcastss ymm14,ErfConstants.ErfSMALL_P2[rax]
        vfmadd213ps ymm8,ymm4,ymm15
        vfmadd213ps ymm9,ymm5,ymm15
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vfmadd231ps`

```
        vbroadcastss ymm8,ErfConstants.Exp_P0[rax]
        vfmadd231ps ymm0,ymm4,ymm15             ; vf += vr * log_2_lo
        vfmadd231ps ymm1,ymm5...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmask0`

```

        vcmpgtps ymm4,ymm0,ymm12                ; vmask0
        vcmpgtps ymm5,ymm1,ymm12                ; vmask1
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmask1`

```
        vcmpgtps ymm4,ymm0,ymm12                ; vmask0
        vcmpgtps ymm5,ymm1,ymm12                ; vmask1
        vcmpgtps ymm6,ymm2,ymm12    ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmask2`

```
        vcmpgtps ymm5,ymm1,ymm12                ; vmask1
        vcmpgtps ymm6,ymm2,ymm12                ; vmask2
        vcmpgtps ymm7,ymm3,ymm12    ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmask3`

```
        vcmpgtps ymm6,ymm2,ymm12                ; vmask2
        vcmpgtps ymm7,ymm3,ymm12                ; vmask3

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmaskmovps`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmaskmovps ymm0,ymm3,YMMWORD PTR [rcx]  ; original input vx0

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmaxps`

```
        ; expf(ymm8 -- ymm11)
        vmaxps  ymm8,ymm8,ymm14
        vmaxps  ymm9,ymm9,ymm14
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vminps`

```
        vbroadcastss ymm8,ErfConstants.ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 ; force abs value in range
        vminps  ymm...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmovaps`

```
        vminps  ymm3,ymm3,ymm14
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmovups`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vmulps`

```
        vbroadcastss ymm15,ErfConstants.ErfSMALL_P1[rax]
        vmulps  ymm4,ymm0,ymm0                  ; vs0 (square)
        vmulps  ymm5,ymm1,ymm1...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vorps`

```
        ; merge small numbers' result
        vorps   ymm8,ymm8,YMMWORD PTR ErfKernelFrame.ErfBuffer1[rsp]
        vorps   ymm9,ymm9,YMMWORD PTR ErfKe...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vpaddd`

```
        vbroadcastss ymm15,ErfConstants.ErfOne[rax]
        vpaddd  ymm4,ymm4,ymm12                 ; +127
        vpaddd  ymm5,ymm5,ymm12
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vpcmpgtd`

```

        vpcmpgtd ymm3,ymm3,YMMWORD PTR [MlasMaskMoveAvx]
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vpslld`

```

        vpslld  ymm4,ymm4,23
        vpslld  ymm5,ymm5,23
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vs0`

```
        vbroadcastss ymm15,ErfConstants.ErfSMALL_P1[rax]
        vmulps  ymm4,ymm0,ymm0                  ; vs0 (square)
        vmulps  ymm5,ymm1,ymm1...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vs1`

```
        vmulps  ymm4,ymm0,ymm0                  ; vs0 (square)
        vmulps  ymm5,ymm1,ymm1                  ; vs1
        vmulps  ymm6,ymm2,ymm2   ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vs2`

```
        vmulps  ymm5,ymm1,ymm1                  ; vs1
        vmulps  ymm6,ymm2,ymm2                  ; vs2
        vmulps  ymm7,ymm3,ymm3            ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vs3`

```
        vmulps  ymm6,ymm2,ymm2                  ; vs2
        vmulps  ymm7,ymm3,ymm3                  ; vs3

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vsign0`

```

        vandps  ymm4,ymm0,ymm15                 ; vsign0
        vandps  ymm5,ymm1,ymm15                 ; vsign1
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vsign1`

```
        vandps  ymm4,ymm0,ymm15                 ; vsign0
        vandps  ymm5,ymm1,ymm15                 ; vsign1
        vandps  ymm6,ymm2,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vsign2`

```
        vandps  ymm5,ymm1,ymm15                 ; vsign1
        vandps  ymm6,ymm2,ymm15                 ; vsign2
        vandps  ymm7,ymm3,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vsign3`

```
        vandps  ymm6,ymm2,ymm15                 ; vsign2
        vandps  ymm7,ymm3,ymm15                 ; vsign3
        vandnps ymm0,ymm15,ymm0     ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vsubps`

```

        vsubps  ymm4,ymm4,ymm13                 ; vr = round()
        vsubps  ymm5,ymm5,ymm13
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vx0`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vx1`

```
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMWORD PTR [rcx+32]       ; original input vx1
        vmov...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vx2`

```
        vmovups ymm1,YMMWORD PTR [rcx+32]       ; original input vx1
        vmovups ymm2,YMMWORD PTR [rcx+64]       ; original input vx2
        vmov...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vx3`

```
        vmovups ymm2,YMMWORD PTR [rcx+64]       ; original input vx2
        vmovups ymm3,YMMWORD PTR [rcx+96]       ; original input vx3

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vxorps`

```
        vbroadcastss ymm4,ErfConstants.Exp_Log2Reciprocal[rax]
        vxorps  ymm8,ymm8,ymm15
        vxorps  ymm9,ymm9,ymm15
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `vzeroupper`

```
LErfBatchExp:
        vzeroupper
        movaps  xmm6,ErfKernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,ErfKernelFrame.SavedXmm9
        save_xmm128 xmm10,ErfKernelFrame.SavedXmm10
        save_xmm128 xmm11,ErfKernelFrame.SavedXm...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,ErfKernelFrame.SavedXmm10
        save_xmm128 xmm11,ErfKernelFrame.SavedXmm11
        save_xmm128 xmm12,ErfKernelFrame.Saved...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm12`

```

        save_xmm128 xmm6,ErfKernelFrame.SavedXmm6
        save_xmm128 xmm7,ErfKernelFrame.SavedXmm7
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,ErfKernelFrame.SavedXmm12
        save_xmm128 xmm13,ErfKernelFrame.SavedXmm13
        save_xmm128 xmm14,ErfKernelFrame.Saved...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,ErfKernelFrame.SavedXmm13
        save_xmm128 xmm14,ErfKernelFrame.SavedXmm14
        save_xmm128 xmm15,ErfKernelFrame.Saved...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,ErfKernelFrame.SavedXmm14
        save_xmm128 xmm15,ErfKernelFrame.SavedXmm15

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm6`

```

        save_xmm128 xmm6,ErfKernelFrame.SavedXmm6
        save_xmm128 xmm7,ErfKernelFrame.SavedXmm7
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,ErfKernelFrame.SavedXmm6
        save_xmm128 xmm7,ErfKernelFrame.SavedXmm7
        save_xmm128 xmm8,ErfKernelFrame.SavedXmm8
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,ErfKernelFrame.SavedXmm7
        save_xmm128 xmm8,ErfKernelFrame.SavedXmm8
        save_xmm128 xmm9,ErfKernelFrame.SavedXmm9
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,ErfKernelFrame.SavedXmm8
        save_xmm128 xmm9,ErfKernelFrame.SavedXmm9
        save_xmm128 xmm10,ErfKernelFrame.SavedXmm1...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


## Y

### `YMMWORD`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm0`

```
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
        vmovups ymm1,YMMW...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm1`

```
LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm10`

```
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
        vmovaps ymm11,ymm8
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm11`

```
        vmovaps ymm10,ymm8
        vmovaps ymm11,ymm8

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm12`

```

        vbroadcastss ymm12,ErfConstants.ErfSplitBoundary[rax]
        vfmadd213ps ymm8,ymm0,ymm0
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm13`

```

        vbroadcastss ymm13,ErfConstants.ErfSMALL_P3[rax]
        vfmadd213ps ymm8,ymm4,ymm14
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm14`

```

        vbroadcastss ymm14,ErfConstants.ErfUpperAbsRange[rax]
        vmovups YMMWORD PTR ErfKernelFrame.ErfBuffer0[rsp],ymm4
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm15`

```
LComputeErf4x8Loop:
        vbroadcastss ymm15,ErfConstants.ErfNegZero[rax]
        vmovups ymm0,YMMWORD PTR [rcx]          ; original input vx0
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm2`

```
        vmovups ymm1,YMMWORD PTR [rcx+32]       ; original input vx1
        vmovups ymm2,YMMWORD PTR [rcx+64]       ; original input vx2
        vmov...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm3`

```
        vmovups ymm2,YMMWORD PTR [rcx+64]       ; original input vx2
        vmovups ymm3,YMMWORD PTR [rcx+96]       ; original input vx3

```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm4`

```

        vandps  ymm4,ymm0,ymm15                 ; vsign0
        vandps  ymm5,ymm1,ymm15                 ; vsign1
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm5`

```
        vandps  ymm4,ymm0,ymm15                 ; vsign0
        vandps  ymm5,ymm1,ymm15                 ; vsign1
        vandps  ymm6,ymm2,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm6`

```
        vandps  ymm5,ymm1,ymm15                 ; vsign1
        vandps  ymm6,ymm2,ymm15                 ; vsign2
        vandps  ymm7,ymm3,ymm15     ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm7`

```
        vandps  ymm6,ymm2,ymm15                 ; vsign2
        vandps  ymm7,ymm3,ymm15                 ; vsign3
        vandnps ymm0,ymm15,ymm0     ...
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm8`

```

        vbroadcastss ymm8,ErfConstants.ErfSMALL_P0[rax]
        vminps  ymm0,ymm0,ymm14                 ; force abs value in range
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)

### `ymm9`

```
        vminps  ymm3,ymm3,ymm14
        vmovaps ymm9,ymm8
        vmovaps ymm10,ymm8
```

[↑ Back to docs](ErfKernelFma3_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
