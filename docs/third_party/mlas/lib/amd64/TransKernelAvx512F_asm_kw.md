# Keywords Index: TransKernelAvx512F.asm

**Source:** `third_party/mlas/lib/amd64/TransKernelAvx512F.asm`
**Total Keywords:** 197

---


## A

### `AVX512F`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `above`

```
ProcessRemainingCount:
        add     r8,16                           ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `access`

```
        mov     eax,-1
        kmovw   k1,eax                          ; update mask to access all elements

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `accumulate`

```
        vscalefps zmm17,zmm17,zmm18
        vaddps  zmm20,zmm20,zmm1                ; accumulate exp() results
        vaddps  zmm20,zmm20,zmm4
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `accumulator`

```
        vbroadcastss zmm19,DWORD PTR [r9]       ; broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               ; clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `add`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `added`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `address`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `advance`

```
        vscalefps zmm17,zmm17,zmm18             ; scale p with exponent
        add     rcx,16*4                        ; advance input by 16 elements...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `all`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `are`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `asm`

```
;
;   TransKernelAvx512F.asm
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## B

### `before`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `bias`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `bound`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `broadcast`

```
        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `buffer`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## C

### `ComputeExpBy16Loop`

```

ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ComputeExpBy48Loop`

```

ComputeExpBy48Loop:
        vaddps  zmm0,zmm19,ZMMWORD PTR [rcx]    ; bias by negative maximum value
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `clamp`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `clear`

```
        vbroadcastss zmm19,DWORD PTR [r9]       ; broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               ; clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `cmp`

```
ComputeExpBy16Loop:
        cmp     r8,16
        jae     ProcessSingleVector
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `computing`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `correct`

```
ProcessRemainingCount:
        add     r8,16                           ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## D

### `DWORD`

```

        vbroadcastss zmm19,DWORD PTR [r9]       ; broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               ; clear exp() accu...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasComputeExpF32KernelAvx512F, _TEXT

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasExpConstants:NEAR
        EXTERN  MlasOpmask16BitTableAvx512:NEAR
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ExitKernel`

```
        add     r8,16                           ; correct for over-subtract above
        jz      ExitKernel
        lea     r10,MlasOpmask16BitTableA...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ExpConstants`

```

        EXTERN  MlasExpConstants:NEAR
        EXTERN  MlasOpmask16BitTableAvx512:NEAR
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `each`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `eax`

```
        jz      ReduceAccumulator
        mov     eax,-1
        kmovw   k1,eax                          ; update mask to access all elements
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `element`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `elements`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `exp`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `exponent`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `exponential`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## F

### `for`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `function`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `functions`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `implements`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `intermediate`

```
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## J

### `jae`

```
        sub     r8,16
        jae     ComputeExpBy16Loop

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `kernels`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `kmovw`

```
        lea     r10,MlasOpmask16BitTableAvx512
        kmovw   k1,WORD PTR [r10+r8*2]
        vmaxps  zmm16{k1}{z},zmm21,ZMMWORD PTR [rcx]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasComputeExpF32KernelAvx512F, _TEXT

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasComputeExpF32KernelAvx512F, _TEXT

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Log2High`

```
        vbroadcastss zmm23,ExpConstants.Log2Reciprocal[rax]
        vbroadcastss zmm24,ExpConstants.Log2High[rax]
        vbroadcastss zmm25,ExpConsta...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Log2Low`

```
        vbroadcastss zmm24,ExpConstants.Log2High[rax]
        vbroadcastss zmm25,ExpConstants.Log2Low[rax]
        vbroadcastss zmm26,ExpConstants.pol...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Log2Reciprocal`

```
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
        vbroadcastss zmm23,ExpConstants.Log2Reciprocal[rax]
        vbroadcastss zmm24,ExpCo...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `LogSoftmax`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `LowerRange`

```
        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `lea`

```

        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ln2`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ln2_high`

```
        vsubps  zmm18,zmm18,zmm22               ; m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           ; range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ln2_low`

```
        vfmadd231ps zmm16,zmm18,zmm24           ; range reduce: x -= (m * ln2_high)
        vfmadd231ps zmm16,zmm18,zmm25           ; range reduce: x ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `lower`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `MlasComputeExpF32KernelAvx512F`

```

        LEAF_ENTRY MlasComputeExpF32KernelAvx512F, _TEXT

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `MlasComputeSumExpF32KernelAvx512F`

```

        LEAF_ENTRY MlasComputeSumExpF32KernelAvx512F, _TEXT

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `MlasExpConstants`

```

        EXTERN  MlasExpConstants:NEAR
        EXTERN  MlasOpmask16BitTableAvx512:NEAR
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `MlasOpmask16BitTableAvx512`

```
        EXTERN  MlasExpConstants:NEAR
        EXTERN  MlasOpmask16BitTableAvx512:NEAR

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `mask`

```
        EXTERN  MlasExpConstants:NEAR
        EXTERN  MlasOpmask16BitTableAvx512:NEAR

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `maximum`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `module`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `mov`

```
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (inp...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasExpConstants:NEAR
        EXTERN  MlasOpmask16BitTableAvx512:NEAR
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `NegativeMaximum`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `negative`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `not`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `number`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## O

### `Optionally`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `output`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `over`

```
ProcessRemainingCount:
        add     r8,16                           ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## P

### `PTR`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ProcessRemainingCount`

```
        sub     r8,16
        jb      ProcessRemainingCount

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ProcessSingleVector`

```
        cmp     r8,16
        jae     ProcessSingleVector
        lea     r10,MlasOpmask16BitTableAvx512
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `plus`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_0`

```
        vbroadcastss zmm25,ExpConstants.Log2Low[rax]
        vbroadcastss zmm26,ExpConstants.poly_0[rax]
        vbroadcastss zmm27,ExpConstants.poly_...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_1`

```
        vbroadcastss zmm26,ExpConstants.poly_0[rax]
        vbroadcastss zmm27,ExpConstants.poly_1[rax]
        vbroadcastss zmm28,ExpConstants.poly_2...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_2`

```
        vbroadcastss zmm27,ExpConstants.poly_1[rax]
        vbroadcastss zmm28,ExpConstants.poly_2[rax]
        vbroadcastss zmm29,ExpConstants.poly_3...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_3`

```
        vbroadcastss zmm28,ExpConstants.poly_2[rax]
        vbroadcastss zmm29,ExpConstants.poly_3[rax]
        vbroadcastss zmm30,ExpConstants.poly_4...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_4`

```
        vbroadcastss zmm29,ExpConstants.poly_3[rax]
        vbroadcastss zmm30,ExpConstants.poly_4[rax]
        vbroadcastss zmm31,ExpConstants.poly_5...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_5`

```
        vbroadcastss zmm30,ExpConstants.poly_4[rax]
        vbroadcastss zmm31,ExpConstants.poly_56[rax]

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_56`

```
        vbroadcastss zmm30,ExpConstants.poly_4[rax]
        vbroadcastss zmm31,ExpConstants.poly_56[rax]

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `poly_6`

```
        vfmadd213ps zmm17,zmm16,zmm31           ; p = p * x + poly_5
        vfmadd213ps zmm17,zmm16,zmm31           ; p = p * x + poly_6
        vsca...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `process`

```
;
;   N (r8) - Supplies the number of elements to process.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## R

### `ReduceAccumulator`

```
        add     r8,48                           ; correct for over-subtract above
        jz      ReduceAccumulator
        mov     eax,-1
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Returns`

```
;
;   Returns the sum of the exponential functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `RoundingBias`

```
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
        vbroadcastss zmm23,ExpConsta...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `r10`

```
        jz      ExitKernel
        lea     r10,MlasOpmask16BitTableAvx512
        kmovw   k1,WORD PTR [r10+r8*2]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `range`

```
        vsubps  zmm18,zmm18,zmm22               ; m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           ; range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `rax`

```

        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `rdx`

```
;
;   Output (rdx) - Supplies the output buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `reduce`

```
        vsubps  zmm18,zmm18,zmm22               ; m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           ; range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `required`

```
;       the output buffer is used to store the intermediate exp() results. When
;       used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `results`

```
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `ret`

```
ExitKernel:
        ret

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `round`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `rounding`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `routine`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## S

### `SkipStoreResultsBy16`

```
        test    rdx,rdx
        jz      SkipStoreResultsBy16
        vmovups ZMMWORD PTR [rdx]{k1},zmm1
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `SkipStoreResultsBy48`

```
        test    rdx,rdx
        jz      SkipStoreResultsBy48
        vmovups ZMMWORD PTR [rdx],zmm1
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Softmax`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `Supplies`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `scale`

```
        vfmadd213ps zmm17,zmm16,zmm31           ; p = p * x + poly_6
        vscalefps zmm17,zmm17,zmm18             ; scale p with exponent
        a...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `store`

```
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `sub`

```

        sub     r8,16
        jb      ProcessRemainingCount
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `subtract`

```
ProcessRemainingCount:
        add     r8,16                           ; correct for over-subtract above
        jz      ExitKernel
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `sum`

```
;
;   This routine implements a vectorized kernel for the sum of exponential
;   functions.
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `supplies`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## T

### `This`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `TransKernelAvx512F`

```
;
;   TransKernelAvx512F.asm
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `TransKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE TransKernelCommon.inc
        .list
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `test`

```
        add     rcx,48*4                        ; advance input by 48 elements
        test    rdx,rdx
        jz      SkipStoreResultsBy48
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `that`

```
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential f...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `transcendental`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `update`

```
        mov     eax,-1
        kmovw   k1,eax                          ; update mask to access all elements

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `used`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vaddps`

```
ComputeExpBy48Loop:
        vaddps  zmm0,zmm19,ZMMWORD PTR [rcx]    ; bias by negative maximum value
        vaddps  zmm3,zmm19,ZMMWORD PTR [rcx+64]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vaddss`

```
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `value`

```
;
;   NegativeMaximum (r9) - Supplies the address of the negative maximum value
;       that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `various`

```
;
;   This module implements kernels for various transcendental functions.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vbroadcastss`

```
        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vectorized`

```
;
;   This routine implements a vectorized kernel for the exponential function.
;
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vextractf128`

```
        vhaddps ymm0,ymm0,ymm0
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vextractf64x4`

```
ReduceAccumulator:
        vextractf64x4 ymm0,zmm20,1
        vaddps  zmm0,zmm0,zmm20
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vfmadd213ps`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vfmadd231ps`

```
        vsubps  zmm18,zmm18,zmm22               ; m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           ; range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vhaddps`

```
        vaddps  zmm0,zmm0,zmm20
        vhaddps ymm0,ymm0,ymm0
        vhaddps ymm0,ymm0,ymm0
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vmaxps`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vmovaps`

```
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (inp...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vmovups`

```
        add     rcx,16*4                        ; advance input by 16 elements
        vmovups ZMMWORD PTR [rdx],zmm17
        add     rdx,16*4       ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vpxord`

```
        vbroadcastss zmm19,DWORD PTR [r9]       ; broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               ; clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vscalefps`

```
        vfmadd213ps zmm17,zmm16,zmm31           ; p = p * x + poly_6
        vscalefps zmm17,zmm17,zmm18             ; scale p with exponent
        a...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vsubps`

```
        vmovaps zmm17,zmm26                     ; p = poly_0
        vsubps  zmm18,zmm18,zmm22               ; m = round(input / ln2)
        vfmadd23...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `vzeroupper`

```

        vzeroupper
        ret
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## W

### `WORD`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `When`

```
;
;   Output (rdx) - Optionally supplies the output buffer. When used for Softmax,
;       the output buffer is used to store the intermediate exp() r...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `with`

```
        vfmadd213ps zmm17,zmm16,zmm31           ; p = p * x + poly_6
        vscalefps zmm17,zmm17,zmm18             ; scale p with exponent
        a...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `xmm0`

```
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `xmm1`

```
        vhaddps ymm0,ymm0,ymm0
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## Y

### `ymm0`

```
ReduceAccumulator:
        vextractf64x4 ymm0,zmm20,1
        vaddps  zmm0,zmm0,zmm20
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


## Z

### `ZMMWORD`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm0`

```
ComputeExpBy48Loop:
        vaddps  zmm0,zmm19,ZMMWORD PTR [rcx]    ; bias by negative maximum value
        vaddps  zmm3,zmm19,ZMMWORD PTR [rcx+64]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm1`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm16`

```
ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm17`

```
        vfmadd213ps zmm18,zmm16,zmm22           ; (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26                     ; p = poly_0
      ...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm18`

```
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rcx]   ; clamp lower bound
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           ; (inp...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm19`

```

        vbroadcastss zmm19,DWORD PTR [r9]       ; broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               ; clear exp() accu...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm2`

```
        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm20`

```
        vbroadcastss zmm19,DWORD PTR [r9]       ; broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               ; clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm21`

```
        lea     rax,MlasExpConstants
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm22`

```
        vbroadcastss zmm21,ExpConstants.LowerRange[rax]
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
        vbroadcastss zmm23,ExpConsta...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm23`

```
        vbroadcastss zmm22,ExpConstants.RoundingBias[rax]
        vbroadcastss zmm23,ExpConstants.Log2Reciprocal[rax]
        vbroadcastss zmm24,ExpCo...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm24`

```
        vbroadcastss zmm23,ExpConstants.Log2Reciprocal[rax]
        vbroadcastss zmm24,ExpConstants.Log2High[rax]
        vbroadcastss zmm25,ExpConsta...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm25`

```
        vbroadcastss zmm24,ExpConstants.Log2High[rax]
        vbroadcastss zmm25,ExpConstants.Log2Low[rax]
        vbroadcastss zmm26,ExpConstants.pol...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm26`

```
        vbroadcastss zmm25,ExpConstants.Log2Low[rax]
        vbroadcastss zmm26,ExpConstants.poly_0[rax]
        vbroadcastss zmm27,ExpConstants.poly_...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm27`

```
        vbroadcastss zmm26,ExpConstants.poly_0[rax]
        vbroadcastss zmm27,ExpConstants.poly_1[rax]
        vbroadcastss zmm28,ExpConstants.poly_2...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm28`

```
        vbroadcastss zmm27,ExpConstants.poly_1[rax]
        vbroadcastss zmm28,ExpConstants.poly_2[rax]
        vbroadcastss zmm29,ExpConstants.poly_3...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm29`

```
        vbroadcastss zmm28,ExpConstants.poly_2[rax]
        vbroadcastss zmm29,ExpConstants.poly_3[rax]
        vbroadcastss zmm30,ExpConstants.poly_4...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm3`

```
        vbroadcastss zmm29,ExpConstants.poly_3[rax]
        vbroadcastss zmm30,ExpConstants.poly_4[rax]
        vbroadcastss zmm31,ExpConstants.poly_5...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm30`

```
        vbroadcastss zmm29,ExpConstants.poly_3[rax]
        vbroadcastss zmm30,ExpConstants.poly_4[rax]
        vbroadcastss zmm31,ExpConstants.poly_5...
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm31`

```
        vbroadcastss zmm30,ExpConstants.poly_4[rax]
        vbroadcastss zmm31,ExpConstants.poly_56[rax]

```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm4`

```
        vmovaps zmm1,zmm26                      ; p = poly_0
        vmovaps zmm4,zmm26
        vmovaps zmm17,zmm26
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)

### `zmm5`

```
        vmaxps  zmm3,zmm21,zmm3
        vmovaps zmm5,zmm23
        vmaxps  zmm16,zmm21,zmm16
```

[↑ Back to docs](TransKernelAvx512F_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
