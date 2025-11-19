# Keywords Index: TransKernelAvx512F.S

**Source:** `third_party/mlas/lib/x86_64/TransKernelAvx512F.S`
**Total Keywords:** 203

---


## A

### `AVX512F`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `above`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,16                          # correct for over-subtract above
        jz      .LComputeExp.Exi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `access`

```
        mov     eax,-1
        kmovw   k1,eax                          # update mask to access all elements

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `accumulate`

```
        vscalefps zmm17,zmm17,zmm18
        vaddps  zmm20,zmm20,zmm1                # accumulate exp() results
        vaddps  zmm20,zmm20,zmm4
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `accumulator`

```
        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `add`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `added`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential functi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `address`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential funct...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `advance`

```
        vscalefps zmm17,zmm17,zmm18             # scale p with exponent
        add     rdi,16*4                        # advance input by 16 elements...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `all`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `are`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## B

### `before`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential functi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `bias`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `bound`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `broadcast`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpCons...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `buffer`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## C

### `C_UNDERSCORE`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ComputeExpBy16Loop`

```

.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ComputeExpBy48Loop`

```

.LComputeSumExp.ComputeExpBy48Loop:
        vaddps  zmm0,zmm19,ZMMWORD PTR [rdi]    # bias by negative maximum value
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `clamp`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `clear`

```
        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `cmp`

```
.LComputeSumExp.ComputeExpBy16Loop:
        cmp     rdx,16
        jae     .LComputeSumExp.ProcessSingleVector
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `computing`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential functi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `correct`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,16                          # correct for over-subtract above
        jz      .LComputeExp.Exi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## D

### `DWORD`

```

        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accu...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## E

### `ExitKernel`

```
        add     rdx,16                          # correct for over-subtract above
        jz      .LComputeExp.ExitKernel
        lea     r10,C_UNDERS...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `each`

```
    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential functi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `eax`

```
        jz      .LComputeSumExp.ReduceAccumulator
        mov     eax,-1
        kmovw   k1,eax                          # update mask to access all e...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `element`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `elements`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `end`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `exp`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `exponent`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `exponential`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasComputeExpF32KernelAvx512F

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `for`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `function`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `functions`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `implementation`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `implements`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `instructions`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `intermediate`

```
    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## J

### `jae`

```
        sub     rdx,16
        jae     .LComputeExp.ComputeExpBy16Loop

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## K

### `kernel`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `kernels`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `kmovw`

```
        lea     r10,C_UNDERSCORE(MlasOpmask16BitTableAvx512)[rip]
        kmovw   k1,WORD PTR [r10+rdx*2]
        vmaxps  zmm16{k1}{z},zmm21,ZMMWORD P...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## L

### `LComputeExp`

```
        sub     rdx,16
        jb      .LComputeExp.ProcessRemainingCount

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LComputeSumExp`

```
        sub     rdx,48
        jb      .LComputeSumExp.ProcessRemainingCount

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_Log2High`

```
        vbroadcastss zmm23,.LExpConstants_Log2Reciprocal[rax]
        vbroadcastss zmm24,.LExpConstants_Log2High[rax]
        vbroadcastss zmm25,.LExp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_Log2Low`

```
        vbroadcastss zmm24,.LExpConstants_Log2High[rax]
        vbroadcastss zmm25,.LExpConstants_Log2Low[rax]
        vbroadcastss zmm26,.LExpConstan...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_Log2Reciprocal`

```
        vbroadcastss zmm22,.LExpConstants_RoundingBias[rax]
        vbroadcastss zmm23,.LExpConstants_Log2Reciprocal[rax]
        vbroadcastss zmm24,....
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_LowerRange`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpCons...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_RoundingBias`

```
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpConstants_RoundingBias[rax]
        vbroadcastss zmm23,.LExp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_poly_0`

```
        vbroadcastss zmm25,.LExpConstants_Log2Low[rax]
        vbroadcastss zmm26,.LExpConstants_poly_0[rax]
        vbroadcastss zmm27,.LExpConstants...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_poly_1`

```
        vbroadcastss zmm26,.LExpConstants_poly_0[rax]
        vbroadcastss zmm27,.LExpConstants_poly_1[rax]
        vbroadcastss zmm28,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_poly_2`

```
        vbroadcastss zmm27,.LExpConstants_poly_1[rax]
        vbroadcastss zmm28,.LExpConstants_poly_2[rax]
        vbroadcastss zmm29,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_poly_3`

```
        vbroadcastss zmm28,.LExpConstants_poly_2[rax]
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_poly_4`

```
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LExpConstants_poly_56`

```
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `LogSoftmax`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `lea`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ln2`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ln2_high`

```
        vsubps  zmm18,zmm18,zmm22               # m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           # range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ln2_low`

```
        vfmadd231ps zmm16,zmm18,zmm24           # range reduce: x -= (m * ln2_high)
        vfmadd231ps zmm16,zmm18,zmm25           # range reduce: x ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `lower`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `MlasComputeExpF32KernelAvx512F`

```

        FUNCTION_ENTRY MlasComputeExpF32KernelAvx512F

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `MlasComputeSumExpF32KernelAvx512F`

```

        FUNCTION_ENTRY MlasComputeSumExpF32KernelAvx512F

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `MlasExpConstants`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `MlasOpmask16BitTableAvx512`

```
        jz      .LComputeExp.ExitKernel
        lea     r10,C_UNDERSCORE(MlasOpmask16BitTableAvx512)[rip]
        kmovw   k1,WORD PTR [r10+rdx*2]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `mask`

```
        jz      .LComputeExp.ExitKernel
        lea     r10,C_UNDERSCORE(MlasOpmask16BitTableAvx512)[rip]
        kmovw   k1,WORD PTR [r10+rdx*2]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `maximum`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential funct...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `module`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `mov`

```
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (inp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `NegativeMaximum`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential funct...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `negative`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential funct...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `not`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `number`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## O

### `Optionally`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `over`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,16                          # correct for over-subtract above
        jz      .LComputeExp.Exi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## P

### `PTR`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ProcessRemainingCount`

```
        sub     rdx,16
        jb      .LComputeExp.ProcessRemainingCount

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ProcessSingleVector`

```
        cmp     rdx,16
        jae     .LComputeSumExp.ProcessSingleVector
        lea     r10,C_UNDERSCORE(MlasOpmask16BitTableAvx512)[rip]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `plus`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_0`

```
        vbroadcastss zmm25,.LExpConstants_Log2Low[rax]
        vbroadcastss zmm26,.LExpConstants_poly_0[rax]
        vbroadcastss zmm27,.LExpConstants...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_1`

```
        vbroadcastss zmm26,.LExpConstants_poly_0[rax]
        vbroadcastss zmm27,.LExpConstants_poly_1[rax]
        vbroadcastss zmm28,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_2`

```
        vbroadcastss zmm27,.LExpConstants_poly_1[rax]
        vbroadcastss zmm28,.LExpConstants_poly_2[rax]
        vbroadcastss zmm29,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_3`

```
        vbroadcastss zmm28,.LExpConstants_poly_2[rax]
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_4`

```
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_5`

```
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `poly_6`

```
        vfmadd213ps zmm17,zmm16,zmm31           # p = p * x + poly_5
        vfmadd213ps zmm17,zmm16,zmm31           # p = p * x + poly_6
        vsca...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `process`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## R

### `ReduceAccumulator`

```
        add     rdx,48                          # correct for over-subtract above
        jz      .LComputeSumExp.ReduceAccumulator
        mov     ea...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Returns`

```

    Returns the sum of the exponential functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `r10`

```
        jz      .LComputeExp.ExitKernel
        lea     r10,C_UNDERSCORE(MlasOpmask16BitTableAvx512)[rip]
        kmovw   k1,WORD PTR [r10+rdx*2]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `range`

```
        vsubps  zmm18,zmm18,zmm22               # m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           # range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rax`

```

        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rcx`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential funct...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rdx`

```

    N (rdx) - Supplies the number of elements to process.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `reduce`

```
        vsubps  zmm18,zmm18,zmm22               # m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           # range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `required`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `results`

```
    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `ret`

```
.LComputeExp.ExitKernel:
        ret

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `round`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rounding`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `rsi`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## S

### `SkipStoreResultsBy16`

```
        test    rsi,rsi
        jz      .LComputeSumExp.SkipStoreResultsBy16
        vmovups ZMMWORD PTR [rsi]{k1},zmm1
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `SkipStoreResultsBy48`

```
        test    rsi,rsi
        jz      .LComputeSumExp.SkipStoreResultsBy48
        vmovups ZMMWORD PTR [rsi],zmm1
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Softmax`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `scale`

```
        vfmadd213ps zmm17,zmm16,zmm31           # p = p * x + poly_6
        vscalefps zmm17,zmm17,zmm18             # scale p with exponent
        a...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `store`

```
    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() res...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `sub`

```

        sub     rdx,16
        jb      .LComputeExp.ProcessRemainingCount
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `subtract`

```
.LComputeExp.ProcessRemainingCount:
        add     rdx,16                          # correct for over-subtract above
        jz      .LComputeExp.Exi...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `sum`

```

    This routine implements a vectorized kernel for the sum of exponential
    functions.
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `supplies`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## T

### `This`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `TransKernelAvx512F`

```

    TransKernelAvx512F.s

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `TransKernelCommon`

```
#include "asmmacro.h"
#include "TransKernelCommon.h"

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `test`

```
        add     rdi,48*4                        # advance input by 48 elements
        test    rsi,rsi
        jz      .LComputeSumExp.SkipStoreResult...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `that`

```

    NegativeMaximum (rcx) - Supplies the address of the negative maximum that
        is added to each element before computing the exponential funct...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `transcendental`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `update`

```
        mov     eax,-1
        kmovw   k1,eax                          # update mask to access all elements

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `used`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `uses`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vaddps`

```
.LComputeSumExp.ComputeExpBy48Loop:
        vaddps  zmm0,zmm19,ZMMWORD PTR [rdi]    # bias by negative maximum value
        vaddps  zmm3,zmm19,ZMMWOR...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vaddss`

```
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `value`

```

        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accu...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `various`

```

    This module implements kernels for various transcendental functions.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vbroadcastss`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpCons...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel for the exponential function.

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vextractf128`

```
        vhaddps ymm0,ymm0,ymm0
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vextractf64x4`

```
.LComputeSumExp.ReduceAccumulator:
        vextractf64x4 ymm0,zmm20,1
        vaddps  zmm0,zmm0,zmm20
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vfmadd213ps`

```
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26            ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vfmadd231ps`

```
        vsubps  zmm18,zmm18,zmm22               # m = round(input / ln2)
        vfmadd231ps zmm16,zmm18,zmm24           # range reduce: x -= (m * ln2...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vhaddps`

```
        vaddps  zmm0,zmm0,zmm20
        vhaddps ymm0,ymm0,ymm0
        vhaddps ymm0,ymm0,ymm0
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vmaxps`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vmovaps`

```
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (inp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vmovups`

```
        add     rdi,16*4                        # advance input by 16 elements
        vmovups ZMMWORD PTR [rsi],zmm17
        add     rsi,16*4       ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vpxord`

```
        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vscalefps`

```
        vfmadd213ps zmm17,zmm16,zmm31           # p = p * x + poly_6
        vscalefps zmm17,zmm17,zmm18             # scale p with exponent
        a...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vsubps`

```
        vmovaps zmm17,zmm26                     # p = poly_0
        vsubps  zmm18,zmm18,zmm22               # m = round(input / ln2)
        vfmadd23...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `vzeroupper`

```

        vzeroupper
        ret
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## W

### `WORD`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `When`

```

    Output (rsi) - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() re...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `with`

```
        vfmadd213ps zmm17,zmm16,zmm31           # p = p * x + poly_6
        vscalefps zmm17,zmm17,zmm18             # scale p with exponent
        a...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## X

### `xmm0`

```
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `xmm1`

```
        vhaddps ymm0,ymm0,ymm0
        vextractf128 xmm1,ymm0,1
        vaddss  xmm0,xmm0,xmm1
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## Y

### `ymm0`

```
.LComputeSumExp.ReduceAccumulator:
        vextractf64x4 ymm0,zmm20,1
        vaddps  zmm0,zmm0,zmm20
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


## Z

### `ZMMWORD`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm0`

```
.LComputeSumExp.ComputeExpBy48Loop:
        vaddps  zmm0,zmm19,ZMMWORD PTR [rdi]    # bias by negative maximum value
        vaddps  zmm3,zmm19,ZMMWOR...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm1`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm16`

```
.LComputeExp.ComputeExpBy16Loop:
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm17`

```
        vfmadd213ps zmm18,zmm16,zmm22           # (input / ln2) plus rounding bias
        vmovaps zmm17,zmm26                     # p = poly_0
      ...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm18`

```
        vmaxps  zmm16,zmm21,ZMMWORD PTR [rdi]   # clamp lower bound
        vmovaps zmm18,zmm23
        vfmadd213ps zmm18,zmm16,zmm22           # (inp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm19`

```

        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accu...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm2`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpCons...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm20`

```
        vbroadcastss zmm19,DWORD PTR [rcx]      # broadcast negative maximum value
        vpxord  zmm20,zmm20,zmm20               # clear exp() accum...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm21`

```
        lea     rax,C_UNDERSCORE(MlasExpConstants)[rip]
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpCons...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm22`

```
        vbroadcastss zmm21,.LExpConstants_LowerRange[rax]
        vbroadcastss zmm22,.LExpConstants_RoundingBias[rax]
        vbroadcastss zmm23,.LExp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm23`

```
        vbroadcastss zmm22,.LExpConstants_RoundingBias[rax]
        vbroadcastss zmm23,.LExpConstants_Log2Reciprocal[rax]
        vbroadcastss zmm24,....
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm24`

```
        vbroadcastss zmm23,.LExpConstants_Log2Reciprocal[rax]
        vbroadcastss zmm24,.LExpConstants_Log2High[rax]
        vbroadcastss zmm25,.LExp...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm25`

```
        vbroadcastss zmm24,.LExpConstants_Log2High[rax]
        vbroadcastss zmm25,.LExpConstants_Log2Low[rax]
        vbroadcastss zmm26,.LExpConstan...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm26`

```
        vbroadcastss zmm25,.LExpConstants_Log2Low[rax]
        vbroadcastss zmm26,.LExpConstants_poly_0[rax]
        vbroadcastss zmm27,.LExpConstants...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm27`

```
        vbroadcastss zmm26,.LExpConstants_poly_0[rax]
        vbroadcastss zmm27,.LExpConstants_poly_1[rax]
        vbroadcastss zmm28,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm28`

```
        vbroadcastss zmm27,.LExpConstants_poly_1[rax]
        vbroadcastss zmm28,.LExpConstants_poly_2[rax]
        vbroadcastss zmm29,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm29`

```
        vbroadcastss zmm28,.LExpConstants_poly_2[rax]
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm3`

```
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm30`

```
        vbroadcastss zmm29,.LExpConstants_poly_3[rax]
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_...
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm31`

```
        vbroadcastss zmm30,.LExpConstants_poly_4[rax]
        vbroadcastss zmm31,.LExpConstants_poly_56[rax]

```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm4`

```
        vmovaps zmm1,zmm26                      # p = poly_0
        vmovaps zmm4,zmm26
        vmovaps zmm17,zmm26
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)

### `zmm5`

```
        vmaxps  zmm3,zmm21,zmm3
        vmovaps zmm5,zmm23
        vmaxps  zmm16,zmm21,zmm16
```

[↑ Back to docs](TransKernelAvx512F_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
