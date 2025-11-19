# Keywords Index: LogisticKernelFma3.S

**Source:** `third_party/mlas/lib/x86_64/LogisticKernelFma3.S`
**Total Keywords:** 138

---


## A

### `AVX`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `above`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `add`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `advance`

```
        vmaxps  ymm0,ymm3,ymm0                  # clamp lower bound
        add     rdi,8*4                         # advance input by 8 elements
    ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `alpha_1`

```
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `alpha_3`

```
        vbroadcastss ymm8,.LLogisticConstants_alpha_5[rax]
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `alpha_5`

```
        vbroadcastss ymm7,.LLogisticConstants_alpha_7[rax]
        vbroadcastss ymm8,.LLogisticConstants_alpha_5[rax]
        vbroadcastss ymm9,.LLogi...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `alpha_7`

```
        vbroadcastss ymm6,.LLogisticConstants_alpha_9[rax]
        vbroadcastss ymm7,.LLogisticConstants_alpha_7[rax]
        vbroadcastss ymm8,.LLogi...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `alpha_9`

```
        vbroadcastss ymm5,.LLogisticConstants_UpperRange[rax]
        vbroadcastss ymm6,.LLogisticConstants_alpha_9[rax]
        vbroadcastss ymm7,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## B

### `beta_0`

```
        vbroadcastss ymm14,.LLogisticConstants_beta_2[rax]
        vbroadcastss ymm15,.LLogisticConstants_beta_0[rax]

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `beta_10`

```
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLogisticConstants_beta_10[rax]
        vbroadcastss ymm12,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `beta_2`

```
        vbroadcastss ymm13,.LLogisticConstants_beta_4[rax]
        vbroadcastss ymm14,.LLogisticConstants_beta_2[rax]
        vbroadcastss ymm15,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `beta_4`

```
        vbroadcastss ymm12,.LLogisticConstants_beta_6[rax]
        vbroadcastss ymm13,.LLogisticConstants_beta_4[rax]
        vbroadcastss ymm14,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `beta_6`

```
        vbroadcastss ymm11,.LLogisticConstants_beta_10[rax]
        vbroadcastss ymm12,.LLogisticConstants_beta_6[rax]
        vbroadcastss ymm13,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `beta_8`

```
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LLogisticConstants_beta_8[rax]
        vfmadd231ps ymm2,ymm1,ymm6     ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `bound`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `buffer`

```
    This module implements a kernel for computing the logistic function for a
    buffer of elements.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## C

### `C_UNDERSCORE`

```

        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `clamp`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `computing`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `correct`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## E

### `elements`

```
    This module implements a kernel for computing the logistic function for a
    buffer of elements.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasComputeLogisticF32KernelFma3

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `for`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `function`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `fused`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `implementation`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `implements`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `instructions`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## J

### `jae`

```
        sub     rdx,8
        jae     .LComputeLogisticBy8Loop

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## K

### `kernel`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## L

### `LComputeLogisticBy8Loop`

```

.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LExitKernel`

```
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
        neg     rdx
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_LowerRange`

```
        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
        vbroadcastss ymm5,....
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_UpperRange`

```
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
        vbroadcastss ymm5,.LLogisticConstants_UpperRange[rax]
        vbroadcastss ymm6,...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_alpha_1`

```
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_alpha_3`

```
        vbroadcastss ymm8,.LLogisticConstants_alpha_5[rax]
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_alpha_5`

```
        vbroadcastss ymm7,.LLogisticConstants_alpha_7[rax]
        vbroadcastss ymm8,.LLogisticConstants_alpha_5[rax]
        vbroadcastss ymm9,.LLogi...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_alpha_7`

```
        vbroadcastss ymm6,.LLogisticConstants_alpha_9[rax]
        vbroadcastss ymm7,.LLogisticConstants_alpha_7[rax]
        vbroadcastss ymm8,.LLogi...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_alpha_9`

```
        vbroadcastss ymm5,.LLogisticConstants_UpperRange[rax]
        vbroadcastss ymm6,.LLogisticConstants_alpha_9[rax]
        vbroadcastss ymm7,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_beta_0`

```
        vbroadcastss ymm14,.LLogisticConstants_beta_2[rax]
        vbroadcastss ymm15,.LLogisticConstants_beta_0[rax]

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_beta_10`

```
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLogisticConstants_beta_10[rax]
        vbroadcastss ymm12,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_beta_2`

```
        vbroadcastss ymm13,.LLogisticConstants_beta_4[rax]
        vbroadcastss ymm14,.LLogisticConstants_beta_2[rax]
        vbroadcastss ymm15,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_beta_4`

```
        vbroadcastss ymm12,.LLogisticConstants_beta_6[rax]
        vbroadcastss ymm13,.LLogisticConstants_beta_4[rax]
        vbroadcastss ymm14,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_beta_6`

```
        vbroadcastss ymm11,.LLogisticConstants_beta_10[rax]
        vbroadcastss ymm12,.LLogisticConstants_beta_6[rax]
        vbroadcastss ymm13,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_beta_8`

```
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LLogisticConstants_beta_8[rax]
        vfmadd231ps ymm2,ymm1,ymm6     ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LLogisticConstants_one_half`

```
        vmulps  ymm2,ymm0,ymm2                  # p = x * p
        vbroadcastss ymm0,.LLogisticConstants_one_half[rax]
        vdivps  ymm2,ymm2,ymm3
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LProcessRemainingCount`

```
        sub     rdx,8
        jb      .LProcessRemainingCount

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `LogisticKernelFma3`

```

    LogisticKernelFma3.s

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `lea`

```

        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `logistic`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `lower`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `MlasComputeLogisticF32KernelFma3`

```

        FUNCTION_ENTRY MlasComputeLogisticF32KernelFma3

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `MlasLogisticConstants`

```

        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `module`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `multiply`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `neg`

```
        jz      .LExitKernel
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `number`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## O

### `Output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `over`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## P

### `PTR`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `process`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `r10`

```
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `rax`

```

        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `rdx`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel for the logistic function.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `rsi`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## S

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `sub`

```

        sub     rdx,8
        jb      .LProcessRemainingCount
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `subtract`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## T

### `This`

```

    This module implements a kernel for computing the logistic function for a
    buffer of elements.
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `TransKernelCommon`

```
#include "asmmacro.h"
#include "TransKernelCommon.h"

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `upper`

```
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  # x2
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `uses`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vaddps`

```
        vxorps  ymm3,ymm3,ymm3
        vaddps  ymm0,ymm2,ymm0                  # logistic = p / q + 0.5
        vmaxps  ymm0,ymm3,ymm0                ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vbroadcastss`

```
        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
        vbroadcastss ymm5,....
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vdivps`

```
        vbroadcastss ymm0,.LLogisticConstants_one_half[rax]
        vdivps  ymm2,ymm2,ymm3
        vxorps  ymm3,ymm3,ymm3
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel for the logistic function.

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vfmadd213ps`

```
        vfmadd231ps ymm2,ymm1,ymm6              # p = x2 * alpha_9 + alpha_7
        vfmadd213ps ymm2,ymm1,ymm8              # p = x2 * p + alpha_5
  ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vfmadd231ps`

```
        vbroadcastss ymm3,.LLogisticConstants_beta_8[rax]
        vfmadd231ps ymm2,ymm1,ymm6              # p = x2 * alpha_9 + alpha_7
        vfmadd2...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vmaskmovps`

```
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rdi]
        vmaxps  ymm0,ymm4,ymm0                  # clamp lo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vmaxps`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vminps`

```
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  # x2
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vmovaps`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vmovups`

```
        add     rdi,8*4                         # advance input by 8 elements
        vmovups YMMWORD PTR [rsi],ymm0
        add     rsi,8*4          ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vmulps`

```
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vxorps`

```
        vdivps  ymm2,ymm2,ymm3
        vxorps  ymm3,ymm3,ymm3
        vaddps  ymm0,ymm2,ymm0                  # logistic = p / q + 0.5
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


## Y

### `YMMWORD`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm0`

```
.LComputeLogisticBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm1`

```
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm10`

```
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm11`

```
        vbroadcastss ymm10,.LLogisticConstants_alpha_1[rax]
        vbroadcastss ymm11,.LLogisticConstants_beta_10[rax]
        vbroadcastss ymm12,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm12`

```
        vbroadcastss ymm11,.LLogisticConstants_beta_10[rax]
        vbroadcastss ymm12,.LLogisticConstants_beta_6[rax]
        vbroadcastss ymm13,.LLo...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm13`

```
        vbroadcastss ymm12,.LLogisticConstants_beta_6[rax]
        vbroadcastss ymm13,.LLogisticConstants_beta_4[rax]
        vbroadcastss ymm14,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm14`

```
        vbroadcastss ymm13,.LLogisticConstants_beta_4[rax]
        vbroadcastss ymm14,.LLogisticConstants_beta_2[rax]
        vbroadcastss ymm15,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm15`

```
        vbroadcastss ymm14,.LLogisticConstants_beta_2[rax]
        vbroadcastss ymm15,.LLogisticConstants_beta_0[rax]

```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm2`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm3`

```
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LLogisticConstants_beta_8[rax]
        vfmadd231ps ymm2,ymm1,ymm6     ...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm4`

```
        lea     rax,C_UNDERSCORE(MlasLogisticConstants)[rip]
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
        vbroadcastss ymm5,....
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,.LLogisticConstants_LowerRange[rax]
        vbroadcastss ymm5,.LLogisticConstants_UpperRange[rax]
        vbroadcastss ymm6,...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm6`

```
        vbroadcastss ymm5,.LLogisticConstants_UpperRange[rax]
        vbroadcastss ymm6,.LLogisticConstants_alpha_9[rax]
        vbroadcastss ymm7,.LL...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm7`

```
        vbroadcastss ymm6,.LLogisticConstants_alpha_9[rax]
        vbroadcastss ymm7,.LLogisticConstants_alpha_7[rax]
        vbroadcastss ymm8,.LLogi...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm8`

```
        vbroadcastss ymm7,.LLogisticConstants_alpha_7[rax]
        vbroadcastss ymm8,.LLogisticConstants_alpha_5[rax]
        vbroadcastss ymm9,.LLogi...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)

### `ymm9`

```
        vbroadcastss ymm8,.LLogisticConstants_alpha_5[rax]
        vbroadcastss ymm9,.LLogisticConstants_alpha_3[rax]
        vbroadcastss ymm10,.LLog...
```

[↑ Back to docs](LogisticKernelFma3_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
