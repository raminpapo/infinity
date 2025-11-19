# Keywords Index: TanhKernelFma3.S

**Source:** `third_party/mlas/lib/x86_64/TanhKernelFma3.S`
**Total Keywords:** 137

---


## A

### `AVX`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `above`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `add`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `advance`

```
        vdivps  ymm0,ymm2,ymm3                  # tanh = p / q
        add     rdi,8*4                         # advance input by 8 elements
        v...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_1`

```
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhCons...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_11`

```
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhConstants_alpha_11[rax]
        vbroadcastss ymm8,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_13`

```
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhCons...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_3`

```
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConstants_alpha_3[rax]
        vbroadcastss ymm12,.LTanhConst...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_5`

```
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_7`

```
        vbroadcastss ymm8,.LTanhConstants_alpha_9[rax]
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `alpha_9`

```
        vbroadcastss ymm7,.LTanhConstants_alpha_11[rax]
        vbroadcastss ymm8,.LTanhConstants_alpha_9[rax]
        vbroadcastss ymm9,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## B

### `beta_0`

```
        vbroadcastss ymm14,.LTanhConstants_beta_2[rax]
        vbroadcastss ymm15,.LTanhConstants_beta_0[rax]

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `beta_2`

```
        vbroadcastss ymm13,.LTanhConstants_beta_6[rax]
        vbroadcastss ymm14,.LTanhConstants_beta_2[rax]
        vbroadcastss ymm15,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `beta_4`

```
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LTanhConstants_beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6         ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `beta_6`

```
        vbroadcastss ymm12,.LTanhConstants_alpha_1[rax]
        vbroadcastss ymm13,.LTanhConstants_beta_6[rax]
        vbroadcastss ymm14,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `bound`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `buffer`

```
    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## C

### `C_UNDERSCORE`

```

        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `clamp`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `computing`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `correct`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## E

### `elements`

```
    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasComputeTanhF32KernelFma3

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `for`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `function`

```
    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `fused`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## H

### `hyperbolic`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `implementation`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `implements`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "TransKernelCommon.h"
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `instructions`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## J

### `jae`

```
        sub     rdx,8
        jae     .LComputeTanhBy8Loop

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## K

### `kernel`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## L

### `LComputeTanhBy8Loop`

```

.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LExitKernel`

```
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
        neg     rdx
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LProcessRemainingCount`

```
        sub     rdx,8
        jb      .LProcessRemainingCount

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_LowerRange`

```
        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
        vbroadcastss ymm5,.LTanhCon...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_UpperRange`

```
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhCo...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_1`

```
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhCons...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_11`

```
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhConstants_alpha_11[rax]
        vbroadcastss ymm8,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_13`

```
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhCons...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_3`

```
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConstants_alpha_3[rax]
        vbroadcastss ymm12,.LTanhConst...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_5`

```
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_7`

```
        vbroadcastss ymm8,.LTanhConstants_alpha_9[rax]
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_alpha_9`

```
        vbroadcastss ymm7,.LTanhConstants_alpha_11[rax]
        vbroadcastss ymm8,.LTanhConstants_alpha_9[rax]
        vbroadcastss ymm9,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_beta_0`

```
        vbroadcastss ymm14,.LTanhConstants_beta_2[rax]
        vbroadcastss ymm15,.LTanhConstants_beta_0[rax]

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_beta_2`

```
        vbroadcastss ymm13,.LTanhConstants_beta_6[rax]
        vbroadcastss ymm14,.LTanhConstants_beta_2[rax]
        vbroadcastss ymm15,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_beta_4`

```
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LTanhConstants_beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6         ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `LTanhConstants_beta_6`

```
        vbroadcastss ymm12,.LTanhConstants_alpha_1[rax]
        vbroadcastss ymm13,.LTanhConstants_beta_6[rax]
        vbroadcastss ymm14,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `lea`

```

        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `lower`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `MlasComputeTanhF32KernelFma3`

```

        FUNCTION_ENTRY MlasComputeTanhF32KernelFma3

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `MlasTanhConstants`

```

        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `module`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `multiply`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `neg`

```
        jz      .LExitKernel
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `number`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## O

### `Output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `output`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `over`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## P

### `PTR`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `process`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `r10`

```
        neg     rdx
        lea     r10,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `rax`

```

        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `rdx`

```

    N (rdx)  - Supplies the number of elements to process.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel for the hyperbolic tangent
    function.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `rsi`

```

    Output (rsi) - Supplies the output buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## S

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `sub`

```

        sub     rdx,8
        jb      .LProcessRemainingCount
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `subtract`

```
.LProcessRemainingCount:
        add     rdx,8                           # correct for over-subtract above
        jz      .LExitKernel
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## T

### `TanhKernelFma3`

```

    TanhKernelFma3.s

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `This`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `TransKernelCommon`

```
#include "asmmacro.h"
#include "TransKernelCommon.h"

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `tangent`

```

    This module implements a kernel for computing the hyperbolic tangent
    function for a buffer of elements.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `tanh`

```
        vmulps  ymm2,ymm0,ymm2                  # p = x * p
        vdivps  ymm0,ymm2,ymm3                  # tanh = p / q
        add     rdi,8*4    ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `upper`

```
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  # x2
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `uses`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vbroadcastss`

```
        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
        vbroadcastss ymm5,.LTanhCon...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vdivps`

```
        vmulps  ymm2,ymm0,ymm2                  # p = x * p
        vdivps  ymm0,ymm2,ymm3                  # tanh = p / q
        add     rdi,8*4    ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel for the hyperbolic tangent
    function.
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vfmadd213ps`

```
        vfmadd231ps ymm2,ymm1,ymm6              # p = x2 * alpha_13 + alpha_11
        vfmadd213ps ymm2,ymm1,ymm8              # p = x2 * p + alpha_9
...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vfmadd231ps`

```
        vbroadcastss ymm3,.LTanhConstants_beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6              # p = x2 * alpha_13 + alpha_11
        vfmadd213...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vmaskmovps`

```
        vmovups ymm2,YMMWORD PTR [r10+rdx*4]
        vmaskmovps ymm0,ymm2,YMMWORD PTR [rdi]
        vmaxps  ymm0,ymm4,ymm0                  # clamp lo...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vmaxps`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vminps`

```
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  # x2
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vmovaps`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vmovups`

```
        add     rdi,8*4                         # advance input by 8 elements
        vmovups YMMWORD PTR [rsi],ymm0
        add     rsi,8*4          ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vmulps`

```
        vminps  ymm0,ymm5,ymm0                  # clamp upper bound
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LT...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


## Y

### `YMMWORD`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm0`

```
.LComputeTanhBy8Loop:
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm1`

```
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm10`

```
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm11`

```
        vbroadcastss ymm10,.LTanhConstants_alpha_5[rax]
        vbroadcastss ymm11,.LTanhConstants_alpha_3[rax]
        vbroadcastss ymm12,.LTanhConst...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm12`

```
        vbroadcastss ymm11,.LTanhConstants_alpha_3[rax]
        vbroadcastss ymm12,.LTanhConstants_alpha_1[rax]
        vbroadcastss ymm13,.LTanhConst...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm13`

```
        vbroadcastss ymm12,.LTanhConstants_alpha_1[rax]
        vbroadcastss ymm13,.LTanhConstants_beta_6[rax]
        vbroadcastss ymm14,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm14`

```
        vbroadcastss ymm13,.LTanhConstants_beta_6[rax]
        vbroadcastss ymm14,.LTanhConstants_beta_2[rax]
        vbroadcastss ymm15,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm15`

```
        vbroadcastss ymm14,.LTanhConstants_beta_2[rax]
        vbroadcastss ymm15,.LTanhConstants_beta_0[rax]

```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm2`

```
        vmaxps  ymm0,ymm4,YMMWORD PTR [rdi]     # clamp lower bound
        vmovaps ymm2,ymm7
        vminps  ymm0,ymm5,ymm0                  # clamp ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm3`

```
        vmulps  ymm1,ymm0,ymm0                  # x2
        vbroadcastss ymm3,.LTanhConstants_beta_4[rax]
        vfmadd231ps ymm2,ymm1,ymm6         ...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm4`

```
        lea     rax,C_UNDERSCORE(MlasTanhConstants)[rip]
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
        vbroadcastss ymm5,.LTanhCon...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,.LTanhConstants_LowerRange[rax]
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhCo...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm6`

```
        vbroadcastss ymm5,.LTanhConstants_UpperRange[rax]
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhCons...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm7`

```
        vbroadcastss ymm6,.LTanhConstants_alpha_13[rax]
        vbroadcastss ymm7,.LTanhConstants_alpha_11[rax]
        vbroadcastss ymm8,.LTanhConsta...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm8`

```
        vbroadcastss ymm7,.LTanhConstants_alpha_11[rax]
        vbroadcastss ymm8,.LTanhConstants_alpha_9[rax]
        vbroadcastss ymm9,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)

### `ymm9`

```
        vbroadcastss ymm8,.LTanhConstants_alpha_9[rax]
        vbroadcastss ymm9,.LTanhConstants_alpha_7[rax]
        vbroadcastss ymm10,.LTanhConstan...
```

[↑ Back to docs](TanhKernelFma3_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
