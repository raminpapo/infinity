# Keywords Index: TransKernelFma3.S

**Source:** `third_party/mlas/lib/x86_64/TransKernelFma3.S`
**Total Keywords:** 220

---


## A

### `AVX`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `above`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,8                            # correct for over-subtract above
        jz      .LComputeExp.Ex...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `accumulate`

```
        vmulps  ymm4,ymm4,ymm5
        vaddps  ymm10,ymm10,ymm1                # accumulate exp() results
        vmulps  ymm7,ymm7,ymm8
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `accumulator`

```
        vbroadcastss ymm9,DWORD PTR [rcx]       # broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               # clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `add`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `added`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `address`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `advance`

```
        vmulps  ymm1,ymm1,ymm3                  # scale p with normal exponent
        add     rdi,8*4                         # advance input by 8 el...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `are`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## B

### `before`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `bias`

```
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `bound`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `broadcast`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
        vbroadcastss ymm5,.LExpConsta...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `buffer`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## C

### `C_UNDERSCORE`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ComputeExpBy24Loop`

```

.LComputeSumExp.ComputeExpBy24Loop:
        vbroadcastss ymm11,.LExpConstants_LowerRangeSumExp[rax]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ComputeExpBy8Loop`

```

.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `carry`

```
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        neg     rdx                             # carry flag unchanged
        vmovups...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `clamp`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `clear`

```
        vbroadcastss ymm9,DWORD PTR [rcx]       # broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               # clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `cmp`

```
.LComputeSumExp.ComputeExpBy8Loop:
        cmp     rdx,8                           # remaining count < 8?
        jb      .LComputeSumExp.LoadPartialV...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `compute`

```
        vfmadd213ps ymm1,ymm0,ymm14             # p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  # compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `computing`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `correct`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,8                            # correct for over-subtract above
        jz      .LComputeExp.Ex...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `count`

```
.LComputeSumExp.ComputeExpBy8Loop:
        cmp     rdx,8                           # remaining count < 8?
        jb      .LComputeSumExp.LoadPartialV...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## D

### `DWORD`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm9,DWORD PTR [rcx]       # broadcast negative maximum value
        vxo...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## E

### `ExitKernel`

```
        add     rdx,8                            # correct for over-subtract above
        jz      .LComputeExp.ExitKernel
        neg     rdx
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `each`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `element`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `elements`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `end`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `exp`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `exponent`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `exponential`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasComputeExpF32KernelFma3

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `field`

```
        vfmadd213ps ymm1,ymm0,ymm11             # p = p * x + poly_1
        vpslld  ymm2,ymm2,23                    # shift m to exponent field
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `flag`

```
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        neg     rdx                             # carry flag unchanged
        vmovups...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `for`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `function`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `functions`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `fused`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `implementation`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `implements`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `instructions`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `intermediate`

```
    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## J

### `jae`

```
        sub     rdx,8
        jae     .LComputeExp.ComputeExpBy8Loop

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `jmp`

```
        vmovups ymm0,YMMWORD PTR [rdi]
        jmp     .LComputeSumExp.ProcessSingleVector

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `jnz`

```
        sub     rdx,8
        jnz     .LComputeSumExp.ComputeExpBy8Loop
        jmp     .LComputeSumExp.ReduceAccumulator
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## K

### `kernel`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `kernels`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## L

### `LComputeExp`

```
        sub     rdx,8
        jb      .LComputeExp.ProcessRemainingCount

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LComputeSumExp`

```
        sub     rdx,24
        jb      .LComputeSumExp.ProcessRemainingCount

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_Log2High`

```
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ym...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_Log2Low`

```
        vbroadcastss ymm8,.LExpConstants_RoundingBias[rax]
        vbroadcastss ymm9,.LExpConstants_Log2Low[rax]
        vbroadcastss ymm10,.LExpConst...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_Log2Reciprocal`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Reciprocal[rax]
        vminps  ymm0,...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_LowerRange`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
        vbroadcastss ymm5,.LExpConsta...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_LowerRangeSumExp`

```
.LComputeSumExp.ComputeExpBy24Loop:
        vbroadcastss ymm11,.LExpConstants_LowerRangeSumExp[rax]
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_MaximumExponent`

```
        vbroadcastss ymm6,.LExpConstants_MinimumExponent[rax]
        vbroadcastss ymm7,.LExpConstants_MaximumExponent[rax]
        vbroadcastss ymm8,...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_MinimumExponent`

```
        vbroadcastss ymm5,.LExpConstants_UpperRange[rax]
        vbroadcastss ymm6,.LExpConstants_MinimumExponent[rax]
        vbroadcastss ymm7,.LExp...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_RoundingBias`

```
        vbroadcastss ymm7,.LExpConstants_MaximumExponent[rax]
        vbroadcastss ymm8,.LExpConstants_RoundingBias[rax]
        vbroadcastss ymm9,.LE...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_UpperRange`

```
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
        vbroadcastss ymm5,.LExpConstants_UpperRange[rax]
        vbroadcastss ymm6,.LExpConst...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_poly_0`

```
        vbroadcastss ymm9,.LExpConstants_Log2Low[rax]
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_poly_1`

```
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_poly_1[rax]
        vbroadcastss ymm12,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_poly_2`

```
        vbroadcastss ymm11,.LExpConstants_poly_1[rax]
        vbroadcastss ymm12,.LExpConstants_poly_2[rax]
        vbroadcastss ymm13,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_poly_3`

```
        vbroadcastss ymm12,.LExpConstants_poly_2[rax]
        vbroadcastss ymm13,.LExpConstants_poly_3[rax]
        vbroadcastss ymm14,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_poly_4`

```
        vbroadcastss ymm13,.LExpConstants_poly_3[rax]
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LExpConstants_poly_56`

```
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LoadPartialVector`

```
        cmp     rdx,8                           # remaining count < 8?
        jb      .LComputeSumExp.LoadPartialVector
        vmovups ymm0,YMMWORD ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `LogSoftmax`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `lea`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ln2`

```
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ln2_high`

```
        vsubps  ymm1,ymm2,ymm8                  # m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              # range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ln2_low`

```
        vfmadd231ps ymm0,ymm1,ymm3              # range reduce: x -= (m * ln2_high)
        vfmadd231ps ymm0,ymm1,ymm9              # range reduce: x ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `lower`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `MlasComputeExpF32KernelFma3`

```

        FUNCTION_ENTRY MlasComputeExpF32KernelFma3

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `MlasComputeSumExpF32KernelFma3`

```

        FUNCTION_ENTRY MlasComputeSumExpF32KernelFma3

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `MlasExpConstants`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `mask`

```
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rdi]
        vmaxps  ymm0,ymm4,ymm0                  # clamp lo...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `maximum`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `module`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `multiply`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `NegativeMaximum`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `neg`

```
        jz      .LComputeExp.ExitKernel
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `negative`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `normal`

```
        vfmadd213ps ymm1,ymm0,ymm12             # p = p * x + poly_2
        vpminsd  ymm3,ymm2,ymm7                 # clamp upper normal exponent to ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `not`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `number`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## O

### `Optionally`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `over`

```
        vfmadd213ps ymm1,ymm0,ymm14             # p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  # compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `overflow`

```
        vfmadd213ps ymm1,ymm0,ymm14             # p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  # compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## P

### `PTR`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ProcessRemainingCount`

```
        sub     rdx,8
        jb      .LComputeExp.ProcessRemainingCount

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ProcessSingleVector`

```
        vmovups ymm0,YMMWORD PTR [rdi]
        jmp     .LComputeSumExp.ProcessSingleVector

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `plus`

```
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_0`

```
        vbroadcastss ymm9,.LExpConstants_Log2Low[rax]
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_1`

```
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_poly_1[rax]
        vbroadcastss ymm12,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_2`

```
        vbroadcastss ymm11,.LExpConstants_poly_1[rax]
        vbroadcastss ymm12,.LExpConstants_poly_2[rax]
        vbroadcastss ymm13,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_3`

```
        vbroadcastss ymm12,.LExpConstants_poly_2[rax]
        vbroadcastss ymm13,.LExpConstants_poly_3[rax]
        vbroadcastss ymm14,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_4`

```
        vbroadcastss ymm13,.LExpConstants_poly_3[rax]
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_5`

```
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_56`

```
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `poly_6`

```
        vfmadd213ps ymm7,ymm6,ymm15
        vfmadd213ps ymm1,ymm0,ymm15             # p = p * x + poly_6
        vfmadd213ps ymm4,ymm3,ymm15
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `process`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## R

### `ReduceAccumulator`

```
        add     rdx,24                          # correct for over-subtract above
        jz      .LComputeSumExp.ReduceAccumulator
        vbroadcast...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Returns`

```

    Returns the sum of the exponential functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `r10`

```
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `range`

```
        vsubps  ymm1,ymm2,ymm8                  # m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              # range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rax`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rcx`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rdx`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `reduce`

```
        vsubps  ymm1,ymm2,ymm8                  # m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              # range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `remaining`

```
.LComputeSumExp.ComputeExpBy8Loop:
        cmp     rdx,8                           # remaining count < 8?
        jb      .LComputeSumExp.LoadPartialV...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `required`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `results`

```
    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `round`

```
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rounding`

```
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `rsi`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## S

### `SkipStoreResultsBy24`

```
        test    rsi,rsi
        jz      .LComputeSumExp.SkipStoreResultsBy24
        vmovups YMMWORD PTR [rsi],ymm1
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `SkipStoreResultsBy8`

```
        test    rsi,rsi                         # store exp() results?
        jz      .LComputeSumExp.SkipStoreResultsBy8
        vmovups YMMWORD PTR...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Softmax`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `StorePartialVector`

```
        vmulps  ymm1,ymm1,ymm2
        jb      .LComputeSumExp.StorePartialVector
                                                # remaining count < ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `scale`

```
        vpsubd  ymm2,ymm2,ymm3                  # compute overflow exponent
        vpaddd  ymm3,ymm3,ymm7                  # add exponent bias to nor...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `shift`

```
        vfmadd213ps ymm1,ymm0,ymm11             # p = p * x + poly_1
        vpslld  ymm2,ymm2,23                    # shift m to exponent field
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `store`

```
    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `sub`

```

        sub     rdx,8
        jb      .LComputeExp.ProcessRemainingCount
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `subtract`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,8                            # correct for over-subtract above
        jz      .LComputeExp.Ex...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `sum`

```

    This routine implements a vectorized kernel for the sum of exponential
    functions.
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `supplies`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## T

### `This`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `TransKernelCommon`

```
#include "asmmacro.h"
#include "TransKernelCommon.h"

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `TransKernelFma3`

```

    TransKernelFma3.s

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `test`

```
        vaddps  ymm10,ymm10,ymm7
        test    rsi,rsi
        jz      .LComputeSumExp.SkipStoreResultsBy24
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `that`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `transcendental`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## U

### `unchanged`

```
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        neg     rdx                             # carry flag unchanged
        vmovups...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `unused`

```
        vmaskmovps ymm0,ymm3,YMMWORD PTR [rdi]
        vandps  ymm9,ymm9,ymm3                  # mask unused maximum value to 0.0

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `upper`

```
        vbroadcastss ymm2,.LExpConstants_Log2Reciprocal[rax]
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vbroadcastss ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `used`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `uses`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vaddps`

```
        vbroadcastss ymm2,.LExpConstants_Log2Reciprocal[rax]
        vaddps  ymm0,ymm9,YMMWORD PTR [rdi]     # bias by negative maximum value
        ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vaddss`

```
        vextractf128 xmm0,ymm10,1
        vaddss  xmm0,xmm0,xmm10

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `value`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum value
        that is added to each element before computing the exponential...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vandps`

```
        vmaskmovps ymm0,ymm3,YMMWORD PTR [rdi]
        vandps  ymm9,ymm9,ymm3                  # mask unused maximum value to 0.0

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `various`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vbroadcastss`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
        vbroadcastss ymm5,.LExpConsta...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vextractf128`

```
        vhaddps ymm10,ymm10,ymm10
        vextractf128 xmm0,ymm10,1
        vaddss  xmm0,xmm0,xmm10
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vfmadd213ps`

```
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vfmadd231ps`

```
        vsubps  ymm1,ymm2,ymm8                  # m = round(x / ln2)
        vfmadd231ps ymm0,ymm1,ymm3              # range reduce: x -= (m * ln2_hig...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vhaddps`

```
.LComputeSumExp.ReduceAccumulator:
        vhaddps ymm10,ymm10,ymm10
        vhaddps ymm10,ymm10,ymm10
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vmaskmovps`

```
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rdi]
        vmaxps  ymm0,ymm4,ymm0                  # clamp lo...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vmaxps`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vminps`

```
        vbroadcastss ymm2,.LExpConstants_Log2Reciprocal[rax]
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vbroadcastss ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vmovaps`

```
        vfmadd231ps ymm0,ymm1,ymm9              # range reduce: x -= (m * ln2_low)
        vmovaps ymm1,ymm10                      # p = poly_0
      ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vmovups`

```
        add     rdi,8*4                         # advance input by 8 elements
        vmovups YMMWORD PTR [rsi],ymm1
        add     rsi,8*4          ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vmulps`

```
        vfmadd213ps ymm1,ymm0,ymm15             # p = p * x + poly_56
        vmulps  ymm0,ymm0,ymm2                  # scale x with overflow exponent...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vpaddd`

```
        vpsubd  ymm2,ymm2,ymm3                  # compute overflow exponent
        vpaddd  ymm3,ymm3,ymm7                  # add exponent bias to nor...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vpmaxsd`

```
        vfmadd213ps ymm1,ymm0,ymm13             # p = p * x + poly_3
        vpmaxsd  ymm3,ymm3,ymm6                 # clamp lower normal exponent to ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vpminsd`

```
        vfmadd213ps ymm1,ymm0,ymm12             # p = p * x + poly_2
        vpminsd  ymm3,ymm2,ymm7                 # clamp upper normal exponent to ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vpslld`

```
        vfmadd213ps ymm1,ymm0,ymm11             # p = p * x + poly_1
        vpslld  ymm2,ymm2,23                    # shift m to exponent field
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vpsubd`

```
        vfmadd213ps ymm1,ymm0,ymm14             # p = p * x + poly_4
        vpsubd  ymm2,ymm2,ymm3                  # compute overflow exponent
     ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vsubps`

```
        vfmadd213ps ymm2,ymm0,ymm8              # (x / ln2) plus rounding bias
        vsubps  ymm1,ymm2,ymm8                  # m = round(x / ln2)
  ...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vxorps`

```
        vbroadcastss ymm9,DWORD PTR [rcx]       # broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               # clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `vzeroupper`

```
.LComputeExp.ExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## W

### `When`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `with`

```
        vfmadd213ps ymm1,ymm0,ymm15             # p = p * x + poly_56
        vmulps  ymm0,ymm0,ymm2                  # scale x with overflow exponent...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## X

### `xmm0`

```
        vhaddps ymm10,ymm10,ymm10
        vextractf128 xmm0,ymm10,1
        vaddss  xmm0,xmm0,xmm10
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `xmm10`

```
        vbroadcastss ymm9,DWORD PTR [rcx]       # broadcast negative maximum value
        vxorps  xmm10,xmm10,xmm10               # clear exp() accum...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


## Y

### `YMMWORD`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm0`

```
.LComputeExp.ComputeExpBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Recip...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm1`

```
        vbroadcastss ymm9,.LExpConstants_Log2Low[rax]
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm10`

```
        vbroadcastss ymm9,.LExpConstants_Log2Low[rax]
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm11`

```
        vbroadcastss ymm10,.LExpConstants_poly_0[rax]
        vbroadcastss ymm11,.LExpConstants_poly_1[rax]
        vbroadcastss ymm12,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm12`

```
        vbroadcastss ymm11,.LExpConstants_poly_1[rax]
        vbroadcastss ymm12,.LExpConstants_poly_2[rax]
        vbroadcastss ymm13,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm13`

```
        vbroadcastss ymm12,.LExpConstants_poly_2[rax]
        vbroadcastss ymm13,.LExpConstants_poly_3[rax]
        vbroadcastss ymm14,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm14`

```
        vbroadcastss ymm13,.LExpConstants_poly_3[rax]
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm15`

```
        vbroadcastss ymm14,.LExpConstants_poly_4[rax]
        vbroadcastss ymm15,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm2`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vbroadcastss ymm2,.LExpConstants_Log2Reciprocal[rax]
        vminps  ymm0,...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm3`

```
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vbroadcastss ymm3,.LExpConstants_Log2High[rax]
        vfmadd213ps ymm2,ym...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm4`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
        vbroadcastss ymm5,.LExpConsta...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,.LExpConstants_LowerRange[rax]
        vbroadcastss ymm5,.LExpConstants_UpperRange[rax]
        vbroadcastss ymm6,.LExpConst...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm6`

```
        vbroadcastss ymm5,.LExpConstants_UpperRange[rax]
        vbroadcastss ymm6,.LExpConstants_MinimumExponent[rax]
        vbroadcastss ymm7,.LExp...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm7`

```
        vbroadcastss ymm6,.LExpConstants_MinimumExponent[rax]
        vbroadcastss ymm7,.LExpConstants_MaximumExponent[rax]
        vbroadcastss ymm8,...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm8`

```
        vbroadcastss ymm7,.LExpConstants_MaximumExponent[rax]
        vbroadcastss ymm8,.LExpConstants_RoundingBias[rax]
        vbroadcastss ymm9,.LE...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)

### `ymm9`

```
        vbroadcastss ymm8,.LExpConstants_RoundingBias[rax]
        vbroadcastss ymm9,.LExpConstants_Log2Low[rax]
        vbroadcastss ymm10,.LExpConst...
```

[↑ Back to docs](TransKernelFma3_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
