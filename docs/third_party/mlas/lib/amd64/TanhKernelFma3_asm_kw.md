# Keywords Index: TanhKernelFma3.asm

**Source:** `third_party/mlas/lib/amd64/TanhKernelFma3.asm`
**Total Keywords:** 156

---


## A

### `AVX`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `above`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `add`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `advance`

```
        vdivps  ymm0,ymm2,ymm3                  ; tanh = p / q
        add     rcx,8*4                         ; advance input by 8 elements
        v...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alloc_stack`

```

        alloc_stack (TransKernelFrame.ReturnAddress)

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_1`

```
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
        vbroadcastss ymm6,TanhConstants.alpha_13[rax]
        vbroadcastss ymm7,TanhConstants....
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_11`

```
        vbroadcastss ymm6,TanhConstants.alpha_13[rax]
        vbroadcastss ymm7,TanhConstants.alpha_11[rax]
        vbroadcastss ymm8,TanhConstants.al...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_13`

```
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
        vbroadcastss ymm6,TanhConstants.alpha_13[rax]
        vbroadcastss ymm7,TanhConstants....
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_3`

```
        vbroadcastss ymm10,TanhConstants.alpha_5[rax]
        vbroadcastss ymm11,TanhConstants.alpha_3[rax]
        vbroadcastss ymm12,TanhConstants.a...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_5`

```
        vbroadcastss ymm9,TanhConstants.alpha_7[rax]
        vbroadcastss ymm10,TanhConstants.alpha_5[rax]
        vbroadcastss ymm11,TanhConstants.al...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_7`

```
        vbroadcastss ymm8,TanhConstants.alpha_9[rax]
        vbroadcastss ymm9,TanhConstants.alpha_7[rax]
        vbroadcastss ymm10,TanhConstants.alp...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `alpha_9`

```
        vbroadcastss ymm7,TanhConstants.alpha_11[rax]
        vbroadcastss ymm8,TanhConstants.alpha_9[rax]
        vbroadcastss ymm9,TanhConstants.alp...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `asm`

```
;
;   TanhKernelFma3.asm
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `beta_0`

```
        vbroadcastss ymm14,TanhConstants.beta_2[rax]
        vbroadcastss ymm15,TanhConstants.beta_0[rax]

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `beta_2`

```
        vbroadcastss ymm13,TanhConstants.beta_6[rax]
        vbroadcastss ymm14,TanhConstants.beta_2[rax]
        vbroadcastss ymm15,TanhConstants.bet...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `beta_4`

```
        vmulps  ymm1,ymm0,ymm0                  ; x2
        vbroadcastss ymm3,TanhConstants.beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6           ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `beta_6`

```
        vbroadcastss ymm12,TanhConstants.alpha_1[rax]
        vbroadcastss ymm13,TanhConstants.beta_6[rax]
        vbroadcastss ymm14,TanhConstants.be...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `bound`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `buffer`

```
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## C

### `ComputeTanhBy8Loop`

```

ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `clamp`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `computing`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `correct`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## D

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## E

### `END`

```

        END_PROLOGUE

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasTanhConstants:NEAR
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ExitKernel`

```
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
        neg     r8
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `elements`

```
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## F

### `for`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `function`

```
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `fused`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## H

### `hyperbolic`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `implements`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## J

### `jae`

```
        sub     r8,8
        jae     ComputeTanhBy8Loop

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `LowerRange`

```
        lea     rax,MlasTanhConstants
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `lea`

```

        lea     rax,MlasTanhConstants
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `lower`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `MlasComputeTanhF32KernelFma3`

```

        NESTED_ENTRY MlasComputeTanhF32KernelFma3, _TEXT

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasTanhConstants:NEAR
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `MlasTanhConstants`

```
        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasTanhConstants:NEAR

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `module`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `movaps`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  ; clamp ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `multiply`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasTanhConstants:NEAR
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasComputeTanhF32KernelFma3, _TEXT

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasComputeTanhF32KernelFma3, _TEXT

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `neg`

```
        jz      ExitKernel
        neg     r8
        lea     r10,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `number`

```
;
;   N (r8)  - Supplies the number of elements to process.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## O

### `Output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `over`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## P

### `PTR`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ProcessRemainingCount`

```
        sub     r8,8
        jb      ProcessRemainingCount

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `process`

```
;
;   N (r8)  - Supplies the number of elements to process.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## R

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ReturnAddress`

```

        alloc_stack (TransKernelFrame.ReturnAddress)

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `r10`

```
        neg     r8
        lea     r10,MlasMaskMoveTableAvx+8*4
        vmovups ymm2,YMMWORD PTR [r10+r8*4]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `rax`

```

        lea     rax,MlasTanhConstants
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `rdx`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ret`

```

        ret

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `routine`

```
;
;   This routine implements a vectorized kernel for the hyperbolic tangent
;   function.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `rsp`

```
        vzeroupper
        movaps  xmm6,TransKernelFrame.SavedXmm6[rsp]
        movaps  xmm7,TransKernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## S

### `SavedXmm10`

```
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.S...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm11`

```
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.SavedXmm11
        save_xmm128 xmm12,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm12`

```
        save_xmm128 xmm11,TransKernelFrame.SavedXmm11
        save_xmm128 xmm12,TransKernelFrame.SavedXmm12
        save_xmm128 xmm13,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm13`

```
        save_xmm128 xmm12,TransKernelFrame.SavedXmm12
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm14`

```
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm15`

```
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame.SavedXmm15

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm6`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm7`

```
        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.Save...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm8`

```
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.Save...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `SavedXmm9`

```
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.Sav...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `Supplies`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `save_xmm128`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `sub`

```

        sub     r8,8
        jb      ProcessRemainingCount
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `subtract`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## T

### `TanhConstants`

```
        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasTanhConstants:NEAR

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `TanhKernelFma3`

```
;
;   TanhKernelFma3.asm
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `This`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `TransKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
        .list
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `TransKernelFrame`

```

        alloc_stack (TransKernelFrame.ReturnAddress)

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `tangent`

```
;
;   This module implements a kernel for computing the hyperbolic tangent
;   function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `tanh`

```
        vmulps  ymm2,ymm0,ymm2                  ; p = x * p
        vdivps  ymm0,ymm2,ymm3                  ; tanh = p / q
        add     rcx,8*4    ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## U

### `UpperRange`

```
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
        vbroadcastss ymm6,TanhConstant...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `upper`

```
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  ; x2
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vbroadcastss`

```
        lea     rax,MlasTanhConstants
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vdivps`

```
        vmulps  ymm2,ymm0,ymm2                  ; p = x * p
        vdivps  ymm0,ymm2,ymm3                  ; tanh = p / q
        add     rcx,8*4    ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vectorized`

```
;
;   This routine implements a vectorized kernel for the hyperbolic tangent
;   function.
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vfmadd213ps`

```
        vfmadd231ps ymm2,ymm1,ymm6              ; p = x2 * alpha_13 + alpha_11
        vfmadd213ps ymm2,ymm1,ymm8              ; p = x2 * p + alpha_9
...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vfmadd231ps`

```
        vbroadcastss ymm3,TanhConstants.beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6              ; p = x2 * alpha_13 + alpha_11
        vfmadd213ps...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vmaskmovps`

```
        vmovups ymm2,YMMWORD PTR [r10+r8*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rcx]
        vmaxps  ymm0,ymm4,ymm0                  ; clamp low...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vmaxps`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vminps`

```
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  ; x2
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vmovaps`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  ; clamp ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vmovups`

```
        add     rcx,8*4                         ; advance input by 8 elements
        vmovups YMMWORD PTR [rdx],ymm0
        add     rdx,8*4          ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vmulps`

```
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  ; x2
        vbroadcastss ymm3,Tan...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,TransKernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.S...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.SavedXmm11
        save_xmm128 xmm12,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm12`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,TransKernelFrame.SavedXmm12
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame.SavedXmm15

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm6`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.Save...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.Save...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.Sav...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


## Y

### `YMMWORD`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm0`

```
ComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm1`

```
        vbroadcastss ymm9,TanhConstants.alpha_7[rax]
        vbroadcastss ymm10,TanhConstants.alpha_5[rax]
        vbroadcastss ymm11,TanhConstants.al...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm10`

```
        vbroadcastss ymm9,TanhConstants.alpha_7[rax]
        vbroadcastss ymm10,TanhConstants.alpha_5[rax]
        vbroadcastss ymm11,TanhConstants.al...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm11`

```
        vbroadcastss ymm10,TanhConstants.alpha_5[rax]
        vbroadcastss ymm11,TanhConstants.alpha_3[rax]
        vbroadcastss ymm12,TanhConstants.a...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm12`

```
        vbroadcastss ymm11,TanhConstants.alpha_3[rax]
        vbroadcastss ymm12,TanhConstants.alpha_1[rax]
        vbroadcastss ymm13,TanhConstants.b...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm13`

```
        vbroadcastss ymm12,TanhConstants.alpha_1[rax]
        vbroadcastss ymm13,TanhConstants.beta_6[rax]
        vbroadcastss ymm14,TanhConstants.be...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm14`

```
        vbroadcastss ymm13,TanhConstants.beta_6[rax]
        vbroadcastss ymm14,TanhConstants.beta_2[rax]
        vbroadcastss ymm15,TanhConstants.bet...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm15`

```
        vbroadcastss ymm14,TanhConstants.beta_2[rax]
        vbroadcastss ymm15,TanhConstants.beta_0[rax]

```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm2`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  ; clamp ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm3`

```
        vmulps  ymm1,ymm0,ymm0                  ; x2
        vbroadcastss ymm3,TanhConstants.beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6           ...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm4`

```
        lea     rax,MlasTanhConstants
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,TanhConstants.LowerRange[rax]
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
        vbroadcastss ymm6,TanhConstant...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm6`

```
        vbroadcastss ymm5,TanhConstants.UpperRange[rax]
        vbroadcastss ymm6,TanhConstants.alpha_13[rax]
        vbroadcastss ymm7,TanhConstants....
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm7`

```
        vbroadcastss ymm6,TanhConstants.alpha_13[rax]
        vbroadcastss ymm7,TanhConstants.alpha_11[rax]
        vbroadcastss ymm8,TanhConstants.al...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm8`

```
        vbroadcastss ymm7,TanhConstants.alpha_11[rax]
        vbroadcastss ymm8,TanhConstants.alpha_9[rax]
        vbroadcastss ymm9,TanhConstants.alp...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)

### `ymm9`

```
        vbroadcastss ymm8,TanhConstants.alpha_9[rax]
        vbroadcastss ymm9,TanhConstants.alpha_7[rax]
        vbroadcastss ymm10,TanhConstants.alp...
```

[↑ Back to docs](TanhKernelFma3_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
