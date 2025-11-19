# Keywords Index: SoftmaxKernelAvx.S

**Source:** `third_party/mlas/lib/x86_64/SoftmaxKernelAvx.S`
**Total Keywords:** 138

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `add`

```
        vmaxps  ymm3,ymm3,YMMWORD PTR [rdi+24*4]
        add     rdi,32*4                        # advance input by 32 elements
        cmp     rsi,32
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `advance`

```
        vmaxps  ymm3,ymm3,YMMWORD PTR [rdi+24*4]
        add     rdi,32*4                        # advance input by 32 elements
        cmp     rsi,32
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `and`

```

    Parameters (rcx) - Supplies an array containing the negative maximum and
        logarithm values.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `array`

```

    Parameters (rdx) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## B

### `broadcast`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `buffer`

```
    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## C

### `C_UNDERSCORE`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `cmp`

```
        jz      .LReduceMaximum.ExitKernel
        cmp     rsi,8
        jb      .LReduceMaximum.ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `containing`

```

    Parameters (rdx) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## D

### `DWORD`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `dec`

```
        add     rdi,4                           # advance input by 1 element
        dec     esi
        jnz     .LReduceMaximum.ProcessRemainingCount...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## E

### `ExitKernel`

```
        test    rsi,rsi
        jz      .LReduceMaximum.ExitKernel
        cmp     rsi,8
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `edx`

```
        add     rsi,4                           # advance output by 1 element
        dec     edx
        jnz     .LComputeLogSoftmaxOutput.ProcessRem...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `element`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `elements`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `esi`

```
        add     rdi,4                           # advance input by 1 element
        dec     esi
        jnz     .LReduceMaximum.ProcessRemainingCount...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasReduceMaximumF32KernelAvx

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `final`

```

    This routine implements a vectorized kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `find`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## J

### `jae`

```
        cmp     rsi,32
        jae     .LReduceMaximum.ProcessRemainingCountBy32
        vmaxps  ymm0,ymm0,ymm1                  # reduce to single ve...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `jmp`

```
        add     rdi,8*4                         # advance input by 8 elements
        jmp     .LReduceMaximum.ProcessRemainingCountBy8

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `jnz`

```
        dec     esi
        jnz     .LReduceMaximum.ProcessRemainingCountBy1

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## L

### `LComputeLogSoftmaxOutput`

```
        cmp     rdx,32
        jb      .LComputeLogSoftmaxOutput.ProcessRemainingCountBy8

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `LComputeSoftmaxOutput`

```
        cmp     rsi,32
        jb      .LComputeSoftmaxOutput.ProcessRemainingCountBy8

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `LReduceMaximum`

```
        test    rsi,rsi
        jz      .LReduceMaximum.ExitKernel
        cmp     rsi,8
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `log`

```
    This routine implements a vectorized kernel to produce the final output for
    the log softmax operation.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `logarithm`

```
    Parameters (rcx) - Supplies an array containing the negative maximum and
        logarithm values.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelAvx`

```

        FUNCTION_ENTRY MlasComputeLogSoftmaxOutputF32KernelAvx

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `MlasComputeSoftmaxOutputF32KernelAvx`

```

        FUNCTION_ENTRY MlasComputeSoftmaxOutputF32KernelAvx

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `MlasMinimumF32Value`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `MlasReduceMaximumF32KernelAvx`

```

        FUNCTION_ENTRY MlasReduceMaximumF32KernelAvx

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `maximum`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `minimum`

```

        vbroadcastss ymm4,DWORD PTR [rcx]       # broadcast negative minimum value
        vbroadcastss ymm5,DWORD PTR [rcx+4]     # broadcast log(Su...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `negative`

```

    Parameters (rcx) - Supplies an array containing the negative maximum and
        logarithm values.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `number`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `numeric`

```
        add     rdi,32*4                        # advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  # do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## O

### `Output`

```

    Output (rdi) - Supplies the output buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision softmax
    operation.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `output`

```

    This routine implements a vectorized kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## P

### `PTR`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Parameters`

```

    Parameters (rdx) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ProcessRemainingCountBy1`

```
        cmp     rsi,8
        jb      .LReduceMaximum.ProcessRemainingCountBy1
        cmp     rsi,32
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ProcessRemainingCountBy32`

```

.LReduceMaximum.ProcessRemainingCountBy32:
        vmaxps  ymm0,ymm0,YMMWORD PTR [rdi]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ProcessRemainingCountBy8`

```
        cmp     rsi,32
        jb      .LReduceMaximum.ProcessRemainingCountBy8
        vmovaps ymm1,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ProcessRemainingCountLessThan8`

```
        cmp     rsi,8
        jb      .LReduceMaximum.ProcessRemainingCountLessThan8
        vmaxps  ymm0,ymm0,YMMWORD PTR [rdi]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `process`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `produce`

```

    This routine implements a vectorized kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Returns`

```

    Returns the maximum value of the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `rcx`

```

    Parameters (rcx) - Supplies an array containing the negative maximum and
        logarithm values.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `rdx`

```

    Parameters (rdx) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `reduce`

```
        jae     .LReduceMaximum.ProcessRemainingCountBy32
        vmaxps  ymm0,ymm0,ymm1                  # reduce to single vector
        vmaxps  ym...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `rsi`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## S

### `SoftmaxKernelAvx`

```

    SoftmaxKernelAvx.s

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `SumExp`

```
        vbroadcastss ymm4,DWORD PTR [rcx]       # broadcast negative minimum value
        vbroadcastss ymm5,DWORD PTR [rcx+4]     # broadcast log(Sum...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `scalar`

```
.LReduceMaximum.ProcessRemainingCountLessThan8:
        vextractf128 xmm1,ymm0,1                # reduce to single scalar
        vmaxps  xmm0,xmm0,xm...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `scale`

```

    Parameters (rdx) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `softmax`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `stability`

```
        add     rdi,32*4                        # advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  # do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `steps`

```
        add     rdi,32*4                        # advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  # do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `sub`

```
        vmaxps  ymm1,ymm1,YMMWORD PTR [rdi+8*4]
        sub     rsi,32
        vmaxps  ymm2,ymm2,YMMWORD PTR [rdi+16*4]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `supplied`

```
    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `test`

```
        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
        jz      .LReduceMaximum.ExitKernel
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `two`

```
        add     rdi,32*4                        # advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  # do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vaddps`

```
.LComputeLogSoftmaxOutput.ProcessRemainingCountBy32:
        vaddps  ymm0,ymm4,YMMWORD PTR [rdi]
        vaddps  ymm1,ymm4,YMMWORD PTR [rdi+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vaddss`

```
.LComputeLogSoftmaxOutput.ProcessRemainingCountBy1:
        vaddss  xmm0,xmm4,DWORD PTR [rdi]
        add     rdi,4                           # advanc...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `value`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `values`

```
    Parameters (rcx) - Supplies an array containing the negative maximum and
        logarithm values.

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vbroadcastss`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vector`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vextractf128`

```
.LReduceMaximum.ProcessRemainingCountLessThan8:
        vextractf128 xmm1,ymm0,1                # reduce to single scalar
        vmaxps  xmm0,xmm0,xm...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmaxps`

```
.LReduceMaximum.ProcessRemainingCountBy32:
        vmaxps  ymm0,ymm0,YMMWORD PTR [rdi]
        vmaxps  ymm1,ymm1,YMMWORD PTR [rdi+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmaxss`

```
        vshufps xmm1,xmm0,xmm0,0x55
        vmaxss  xmm0,xmm0,xmm1
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmovaps`

```
        jb      .LReduceMaximum.ProcessRemainingCountBy8
        vmovaps ymm1,ymm0
        vmovaps ymm2,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmovss`

```
        vmulss  xmm0,xmm4,DWORD PTR [rdi]
        vmovss  DWORD PTR [rdi],xmm0
        add     rdi,4                           # advance output by 1 e...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmovups`

```
        vmulps  ymm3,ymm4,YMMWORD PTR [rdi+24*4]
        vmovups YMMWORD PTR [rdi],ymm0
        vmovups YMMWORD PTR [rdi+8*4],ymm1
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmulps`

```
.LComputeSoftmaxOutput.ProcessRemainingCountBy32:
        vmulps  ymm0,ymm4,YMMWORD PTR [rdi]
        vmulps  ymm1,ymm4,YMMWORD PTR [rdi+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vmulss`

```
.LComputeSoftmaxOutput.ProcessRemainingCountBy1:
        vmulss  xmm0,xmm4,DWORD PTR [rdi]
        vmovss  DWORD PTR [rdi],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vshufps`

```
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0xEE
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vsubps`

```
        add     rdi,32*4                        # advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  # do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vsubss`

```
        add     rdi,4                           # advance input by 1 element
        vsubss  xmm0,xmm0,xmm5
        vmovss  DWORD PTR [rsi],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `vzeroupper`

```
.LReduceMaximum.ExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## X

### `xmm0`

```
        vextractf128 xmm1,ymm0,1                # reduce to single scalar
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0xEE
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `xmm1`

```
.LReduceMaximum.ProcessRemainingCountLessThan8:
        vextractf128 xmm1,ymm0,1                # reduce to single scalar
        vmaxps  xmm0,xmm0,xm...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `xmm4`

```
.LComputeSoftmaxOutput.ProcessRemainingCountBy1:
        vmulss  xmm0,xmm4,DWORD PTR [rdi]
        vmovss  DWORD PTR [rdi],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `xmm5`

```
        add     rdi,4                           # advance input by 1 element
        vsubss  xmm0,xmm0,xmm5
        vmovss  DWORD PTR [rsi],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


## Y

### `YMMWORD`

```
.LReduceMaximum.ProcessRemainingCountBy32:
        vmaxps  ymm0,ymm0,YMMWORD PTR [rdi]
        vmaxps  ymm1,ymm1,YMMWORD PTR [rdi+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ymm0`

```

        vbroadcastss ymm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ymm1`

```
        jb      .LReduceMaximum.ProcessRemainingCountBy8
        vmovaps ymm1,ymm0
        vmovaps ymm2,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ymm2`

```
        vmovaps ymm1,ymm0
        vmovaps ymm2,ymm0
        vmovaps ymm3,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ymm3`

```
        vmovaps ymm2,ymm0
        vmovaps ymm3,ymm0

```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ymm4`

```

        vbroadcastss ymm4,DWORD PTR [rdx]       # broadcast scale value
        cmp     rsi,32
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,DWORD PTR [rcx]       # broadcast negative minimum value
        vbroadcastss ymm5,DWORD PTR [rcx+4]     # broadcast log(Sum...
```

[↑ Back to docs](SoftmaxKernelAvx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
