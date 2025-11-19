# Keywords Index: TransKernelFma3.asm

**Source:** `third_party/mlas/lib/amd64/TransKernelFma3.asm`
**Total Keywords:** 240

---


## A

### `AVX`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `above`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `accumulate`

```
        vmulps  ymm4,ymm4,ymm5
        vaddps  ymm10,ymm10,ymm1                ; accumulate exp() results
        vmulps  ymm7,ymm7,ymm8
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `accumulator`

```
        vbroadcastss ymm9,DWORD PTR [r9]        ; broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               ; clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `add`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `added`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `address`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `advance`

```
        vmulps  ymm1,ymm1,ymm3                  ; scale p with normal exponent
        add     rcx,8*4                         ; advance input by 8 el...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `alloc_stack`

```

        alloc_stack (TransKernelFrame.ReturnAddress)

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `are`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `asm`

```
;
;   TransKernelFma3.asm
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `before`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `bias`

```
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `bound`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `broadcast`

```
        lea     rax,MlasExpConstants
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `buffer`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## C

### `ComputeExpBy24Loop`

```

ComputeExpBy24Loop:
        vbroadcastss ymm11,ExpConstants.LowerRangeSumExp[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ComputeExpBy8Loop`

```

ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `carry`

```
        lea     r10,MlasMaskMoveTableAvx+8*4
        neg     r8                              ; carry flag unchanged
        vmovups ymm3,YMMWORD PTR [...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `clamp`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `clear`

```
        vbroadcastss ymm9,DWORD PTR [r9]        ; broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               ; clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `cmp`

```
ComputeExpBy8Loop:
        cmp     r8,8                            ; remaining count < 8?
        jb      LoadPartialVector
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `compute`

```
        vfmadd213ps ymm1,ymm0,ymm14             ; p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  ; compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `computing`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `correct`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `count`

```
ComputeExpBy8Loop:
        cmp     r8,8                            ; remaining count < 8?
        jb      LoadPartialVector
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## D

### `DWORD`

```
        lea     rax,MlasExpConstants
        vbroadcastss ymm9,DWORD PTR [r9]        ; broadcast negative maximum value
        vxorps  xmm10,xmm10,xm...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## E

### `END`

```

        END_PROLOGUE

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasExpConstants:NEAR
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ExitKernel`

```
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
        neg     r8
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ExpConstants`

```
        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasExpConstants:NEAR

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `each`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `element`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `elements`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `exp`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `exponent`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `exponential`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## F

### `field`

```
        vfmadd213ps ymm1,ymm0,ymm11             ; p = p * x + poly_1
        vpslld  ymm2,ymm2,23                    ; shift m to exponent field
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `flag`

```
        lea     r10,MlasMaskMoveTableAvx+8*4
        neg     r8                              ; carry flag unchanged
        vmovups ymm3,YMMWORD PTR [...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `for`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `function`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `functions`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `fused`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `implements`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `intermediate`

```
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## J

### `jae`

```
        sub     r8,8
        jae     ComputeExpBy8Loop

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `jmp`

```
        vmovups ymm0,YMMWORD PTR [rcx]
        jmp     ProcessSingleVector

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `jnz`

```
        sub     r8,8
        jnz     ComputeExpBy8Loop
        jmp     ReduceAccumulator
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `kernels`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `LoadPartialVector`

```
        cmp     r8,8                            ; remaining count < 8?
        jb      LoadPartialVector
        vmovups ymm0,YMMWORD PTR [rcx]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Log2High`

```
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Log2Low`

```
        vbroadcastss ymm8,ExpConstants.RoundingBias[rax]
        vbroadcastss ymm9,ExpConstants.Log2Low[rax]
        vbroadcastss ymm10,ExpConstants.p...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Log2Reciprocal`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
        vminps  ymm0,ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `LogSoftmax`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `LowerRange`

```
        lea     rax,MlasExpConstants
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `LowerRangeSumExp`

```
ComputeExpBy24Loop:
        vbroadcastss ymm11,ExpConstants.LowerRangeSumExp[rax]
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `lea`

```

        lea     rax,MlasExpConstants
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ln2`

```
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ln2_high`

```
        vsubps  ymm1,ymm2,ymm8                  ; m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              ; range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ln2_low`

```
        vfmadd231ps ymm0,ymm1,ymm3              ; range reduce: x -= (m * ln2_high)
        vfmadd231ps ymm0,ymm1,ymm9              ; range reduce: x ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `lower`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `MaximumExponent`

```
        vbroadcastss ymm6,ExpConstants.MinimumExponent[rax]
        vbroadcastss ymm7,ExpConstants.MaximumExponent[rax]
        vbroadcastss ymm8,ExpC...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `MinimumExponent`

```
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
        vbroadcastss ymm6,ExpConstants.MinimumExponent[rax]
        vbroadcastss ymm7,ExpConsta...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `MlasComputeExpF32KernelFma3`

```

        NESTED_ENTRY MlasComputeExpF32KernelFma3, _TEXT

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `MlasComputeSumExpF32KernelFma3`

```

        NESTED_ENTRY MlasComputeSumExpF32KernelFma3, _TEXT

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `MlasExpConstants`

```
        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasExpConstants:NEAR

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasExpConstants:NEAR
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `mask`

```
        vmovups ymm2,YMMWORD PTR [r10+r8*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rcx]
        vmaxps  ymm0,ymm4,ymm0                  ; clamp low...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `maximum`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `module`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `movaps`

```
        vfmadd231ps ymm0,ymm1,ymm9              ; range reduce: x -= (m * ln2_low)
        vmovaps ymm1,ymm10                      ; p = poly_0
      ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `multiply`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR
        EXTERN  MlasExpConstants:NEAR
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasComputeExpF32KernelFma3, _TEXT

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasComputeExpF32KernelFma3, _TEXT

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `NegativeMaximum`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `neg`

```
        jz      ExitKernel
        neg     r8
        lea     r10,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `negative`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `normal`

```
        vfmadd213ps ymm1,ymm0,ymm12             ; p = p * x + poly_2
        vpminsd  ymm3,ymm2,ymm7                 ; clamp upper normal exponent to ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `not`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `number`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## O

### `Optionally`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `over`

```
        vfmadd213ps ymm1,ymm0,ymm14             ; p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  ; compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `overflow`

```
        vfmadd213ps ymm1,ymm0,ymm14             ; p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  ; compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## P

### `PTR`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ProcessRemainingCount`

```
        sub     r8,8
        jb      ProcessRemainingCount

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ProcessSingleVector`

```
        vmovups ymm0,YMMWORD PTR [rcx]
        jmp     ProcessSingleVector

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `plus`

```
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_0`

```
        vbroadcastss ymm9,ExpConstants.Log2Low[rax]
        vbroadcastss ymm10,ExpConstants.poly_0[rax]
        vbroadcastss ymm11,ExpConstants.poly_1...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_1`

```
        vbroadcastss ymm10,ExpConstants.poly_0[rax]
        vbroadcastss ymm11,ExpConstants.poly_1[rax]
        vbroadcastss ymm12,ExpConstants.poly_2...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_2`

```
        vbroadcastss ymm11,ExpConstants.poly_1[rax]
        vbroadcastss ymm12,ExpConstants.poly_2[rax]
        vbroadcastss ymm13,ExpConstants.poly_3...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_3`

```
        vbroadcastss ymm12,ExpConstants.poly_2[rax]
        vbroadcastss ymm13,ExpConstants.poly_3[rax]
        vbroadcastss ymm14,ExpConstants.poly_4...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_4`

```
        vbroadcastss ymm13,ExpConstants.poly_3[rax]
        vbroadcastss ymm14,ExpConstants.poly_4[rax]
        vbroadcastss ymm15,ExpConstants.poly_5...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_5`

```
        vbroadcastss ymm14,ExpConstants.poly_4[rax]
        vbroadcastss ymm15,ExpConstants.poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_56`

```
        vbroadcastss ymm14,ExpConstants.poly_4[rax]
        vbroadcastss ymm15,ExpConstants.poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `poly_6`

```
        vfmadd213ps ymm7,ymm6,ymm15
        vfmadd213ps ymm1,ymm0,ymm15             ; p = p * x + poly_6
        vfmadd213ps ymm4,ymm3,ymm15
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `process`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## R

### `ReduceAccumulator`

```
        add     r8,24                           ; correct for over-subtract above
        jz      ReduceAccumulator
        vbroadcastss ymm11,ExpCons...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ReturnAddress`

```

        alloc_stack (TransKernelFrame.ReturnAddress)

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Returns`

```
;
;   Returns the sum of the exponential functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `RoundingBias`

```
        vbroadcastss ymm7,ExpConstants.MaximumExponent[rax]
        vbroadcastss ymm8,ExpConstants.RoundingBias[rax]
        vbroadcastss ymm9,ExpCons...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `r10`

```
        neg     r8
        lea     r10,MlasMaskMoveTableAvx+8*4
        vmovups ymm2,YMMWORD PTR [r10+r8*4]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `range`

```
        vsubps  ymm1,ymm2,ymm8                  ; m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              ; range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `rax`

```

        lea     rax,MlasExpConstants
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `rdx`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `reduce`

```
        vsubps  ymm1,ymm2,ymm8                  ; m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              ; range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `remaining`

```
ComputeExpBy8Loop:
        cmp     r8,8                            ; remaining count < 8?
        jb      LoadPartialVector
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `required`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `results`

```
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ret`

```

        ret

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `round`

```
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `rounding`

```
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `routine`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `rsp`

```
        vzeroupper
        movaps  xmm6,TransKernelFrame.SavedXmm6[rsp]
        movaps  xmm7,TransKernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## S

### `SavedXmm10`

```
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.S...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm11`

```
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.SavedXmm11
        save_xmm128 xmm12,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm12`

```
        save_xmm128 xmm11,TransKernelFrame.SavedXmm11
        save_xmm128 xmm12,TransKernelFrame.SavedXmm12
        save_xmm128 xmm13,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm13`

```
        save_xmm128 xmm12,TransKernelFrame.SavedXmm12
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm14`

```
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm15`

```
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame.SavedXmm15

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm6`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm7`

```
        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.Save...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm8`

```
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.Save...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SavedXmm9`

```
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.Sav...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SkipStoreResultsBy24`

```
        test    rdx,rdx
        jz      SkipStoreResultsBy24
        vmovups YMMWORD PTR [rdx],ymm1
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `SkipStoreResultsBy8`

```
        test    rdx,rdx                         ; store exp() results?
        jz      SkipStoreResultsBy8
        vmovups YMMWORD PTR [rdx],ymm1
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Softmax`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `StorePartialVector`

```
        vmulps  ymm1,ymm1,ymm2
        jb      StorePartialVector              ; remaining count < 8?
        vaddps  ymm10,ymm10,ymm1                ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `Supplies`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `save_xmm128`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `scale`

```
        vpsubd  ymm2,ymm2,ymm3                  ; compute overflow exponent
        vpaddd  ymm3,ymm3,ymm7                  ; add exponent bias to nor...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `shift`

```
        vfmadd213ps ymm1,ymm0,ymm11             ; p = p * x + poly_1
        vpslld  ymm2,ymm2,23                    ; shift m to exponent field
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `store`

```
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `sub`

```

        sub     r8,8
        jb      ProcessRemainingCount
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `subtract`

```
ProcessRemainingCount:
        add     r8,8                            ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `sum`

```
;
;   This routine implements a vectorized kernel for the sum of exponential
;   functions.
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `supplies`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## T

### `This`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `TransKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
        .list
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `TransKernelFma3`

```
;
;   TransKernelFma3.asm
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `TransKernelFrame`

```

        alloc_stack (TransKernelFrame.ReturnAddress)

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `test`

```
        vaddps  ymm10,ymm10,ymm7
        test    rdx,rdx
        jz      SkipStoreResultsBy24
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `that`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `transcendental`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## U

### `UpperRange`

```
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
        vbroadcastss ymm6,ExpConstants.M...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `unchanged`

```
        lea     r10,MlasMaskMoveTableAvx+8*4
        neg     r8                              ; carry flag unchanged
        vmovups ymm3,YMMWORD PTR [...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `unused`

```
        vmaskmovps ymm0,ymm3,YMMWORD PTR [rcx]
        vandps  ymm9,ymm9,ymm3                  ; mask unused maximum value to 0.0

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `upper`

```
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vbroadcastss ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `used`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vaddps`

```
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
        vaddps  ymm0,ymm9,YMMWORD PTR [rcx]     ; bias by negative maximum value
        va...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vaddss`

```
        vextractf128 xmm0,ymm10,1
        vaddss  xmm0,xmm0,xmm10

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `value`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vandps`

```
        vmaskmovps ymm0,ymm3,YMMWORD PTR [rcx]
        vandps  ymm9,ymm9,ymm3                  ; mask unused maximum value to 0.0

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `various`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vbroadcastss`

```
        lea     rax,MlasExpConstants
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vectorized`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vextractf128`

```
        vhaddps ymm10,ymm10,ymm10
        vextractf128 xmm0,ymm10,1
        vaddss  xmm0,xmm0,xmm10
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vfmadd213ps`

```
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vfmadd231ps`

```
        vsubps  ymm1,ymm2,ymm8                  ; m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              ; range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vhaddps`

```
ReduceAccumulator:
        vhaddps ymm10,ymm10,ymm10
        vhaddps ymm10,ymm10,ymm10
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vmaskmovps`

```
        vmovups ymm2,YMMWORD PTR [r10+r8*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rcx]
        vmaxps  ymm0,ymm4,ymm0                  ; clamp low...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vmaxps`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vminps`

```
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vbroadcastss ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vmovaps`

```
        vfmadd231ps ymm0,ymm1,ymm9              ; range reduce: x -= (m * ln2_low)
        vmovaps ymm1,ymm10                      ; p = poly_0
      ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vmovups`

```
        add     rcx,8*4                         ; advance input by 8 elements
        vmovups YMMWORD PTR [rdx],ymm1
        add     rdx,8*4          ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vmulps`

```
        vfmadd213ps ymm1,ymm0,ymm15             ; p = p * x + poly_56
        vmulps  ymm0,ymm0,ymm2                  ; scale x with overflow exponent...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vpaddd`

```
        vpsubd  ymm2,ymm2,ymm3                  ; compute overflow exponent
        vpaddd  ymm3,ymm3,ymm7                  ; add exponent bias to nor...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vpmaxsd`

```
        vfmadd213ps ymm1,ymm0,ymm13             ; p = p * x + poly_3
        vpmaxsd  ymm3,ymm3,ymm6                 ; clamp lower normal exponent to ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vpminsd`

```
        vfmadd213ps ymm1,ymm0,ymm12             ; p = p * x + poly_2
        vpminsd  ymm3,ymm2,ymm7                 ; clamp upper normal exponent to ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vpslld`

```
        vfmadd213ps ymm1,ymm0,ymm11             ; p = p * x + poly_1
        vpslld  ymm2,ymm2,23                    ; shift m to exponent field
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vpsubd`

```
        vfmadd213ps ymm1,ymm0,ymm14             ; p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  ; compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vsubps`

```
        vfmadd213ps ymm2,ymm0,ymm8              ; (x / ln2) plus rounding bias
        vsubps  ymm1,ymm2,ymm8                  ; m = round(x / ln2)
  ...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vxorps`

```
        vbroadcastss ymm9,DWORD PTR [r9]        ; broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               ; clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,TransKernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## W

### `When`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `with`

```
        vfmadd213ps ymm1,ymm0,ymm15             ; p = p * x + poly_56
        vmulps  ymm0,ymm0,ymm2                  ; scale x with overflow exponent...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm0`

```
        vhaddps ymm10,ymm10,ymm10
        vextractf128 xmm0,ymm10,1
        vaddss  xmm0,xmm0,xmm10
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.S...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,TransKernelFrame.SavedXmm10
        save_xmm128 xmm11,TransKernelFrame.SavedXmm11
        save_xmm128 xmm12,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm12`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,TransKernelFrame.SavedXmm12
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,TransKernelFrame.SavedXmm13
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,TransKernelFrame.SavedXmm14
        save_xmm128 xmm15,TransKernelFrame.SavedXmm15

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm6`

```

        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,TransKernelFrame.SavedXmm6
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.Save...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,TransKernelFrame.SavedXmm7
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.Save...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,TransKernelFrame.SavedXmm8
        save_xmm128 xmm9,TransKernelFrame.SavedXmm9
        save_xmm128 xmm10,TransKernelFrame.Sav...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


## Y

### `YMMWORD`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm0`

```
ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm1`

```
        vbroadcastss ymm9,ExpConstants.Log2Low[rax]
        vbroadcastss ymm10,ExpConstants.poly_0[rax]
        vbroadcastss ymm11,ExpConstants.poly_1...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm10`

```
        vbroadcastss ymm9,ExpConstants.Log2Low[rax]
        vbroadcastss ymm10,ExpConstants.poly_0[rax]
        vbroadcastss ymm11,ExpConstants.poly_1...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm11`

```
        vbroadcastss ymm10,ExpConstants.poly_0[rax]
        vbroadcastss ymm11,ExpConstants.poly_1[rax]
        vbroadcastss ymm12,ExpConstants.poly_2...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm12`

```
        vbroadcastss ymm11,ExpConstants.poly_1[rax]
        vbroadcastss ymm12,ExpConstants.poly_2[rax]
        vbroadcastss ymm13,ExpConstants.poly_3...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm13`

```
        vbroadcastss ymm12,ExpConstants.poly_2[rax]
        vbroadcastss ymm13,ExpConstants.poly_3[rax]
        vbroadcastss ymm14,ExpConstants.poly_4...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm14`

```
        vbroadcastss ymm13,ExpConstants.poly_3[rax]
        vbroadcastss ymm14,ExpConstants.poly_4[rax]
        vbroadcastss ymm15,ExpConstants.poly_5...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm15`

```
        vbroadcastss ymm14,ExpConstants.poly_4[rax]
        vbroadcastss ymm15,ExpConstants.poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm2`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rcx]     ; clamp lower bound
        vbroadcastss ymm2,ExpConstants.Log2Reciprocal[rax]
        vminps  ymm0,ym...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm3`

```
        vminps  ymm0,ymm5,ymm0                  ; clamp upper bound
        vbroadcastss ymm3,ExpConstants.Log2High[rax]
        vfmadd213ps ymm2,ymm0...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm4`

```
        lea     rax,MlasExpConstants
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,ExpConstants.LowerRange[rax]
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
        vbroadcastss ymm6,ExpConstants.M...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm6`

```
        vbroadcastss ymm5,ExpConstants.UpperRange[rax]
        vbroadcastss ymm6,ExpConstants.MinimumExponent[rax]
        vbroadcastss ymm7,ExpConsta...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm7`

```
        vbroadcastss ymm6,ExpConstants.MinimumExponent[rax]
        vbroadcastss ymm7,ExpConstants.MaximumExponent[rax]
        vbroadcastss ymm8,ExpC...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm8`

```
        vbroadcastss ymm7,ExpConstants.MaximumExponent[rax]
        vbroadcastss ymm8,ExpConstants.RoundingBias[rax]
        vbroadcastss ymm9,ExpCons...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)

### `ymm9`

```
        vbroadcastss ymm8,ExpConstants.RoundingBias[rax]
        vbroadcastss ymm9,ExpConstants.Log2Low[rax]
        vbroadcastss ymm10,ExpConstants.p...
```

[↑ Back to docs](TransKernelFma3_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
