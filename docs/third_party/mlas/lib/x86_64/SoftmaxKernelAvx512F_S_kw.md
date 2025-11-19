# Keywords Index: SoftmaxKernelAvx512F.S

**Source:** `third_party/mlas/lib/x86_64/SoftmaxKernelAvx512F.S`
**Total Keywords:** 101

---


## A

### `AVX512F`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `add`

```
        vmaxps  zmm3,zmm3,ZMMWORD PTR [rdi+48*4]
        add     rdi,64*4                        # advance input by 64 elements
        cmp     rsi,64
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `advance`

```
        vmaxps  zmm3,zmm3,ZMMWORD PTR [rdi+48*4]
        add     rdi,64*4                        # advance input by 64 elements
        cmp     rsi,64
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## B

### `buffer`

```
    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## C

### `C_UNDERSCORE`

```

        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `cmp`

```
        jz      .LReduceMaximum.ExitKernel
        cmp     rsi,16
        jb      .LReduceMaximum.ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## D

### `DWORD`

```

        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `dec`

```
        add     rdi,4                           # advance input by 1 element
        dec     esi
        jnz     .LReduceMaximum.ProcessRemainingCount...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## E

### `ExitKernel`

```
        test    rsi,rsi
        jz      .LReduceMaximum.ExitKernel
        cmp     rsi,16
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `element`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `elements`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `esi`

```
        add     rdi,4                           # advance input by 1 element
        dec     esi
        jnz     .LReduceMaximum.ProcessRemainingCount...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasReduceMaximumF32KernelAvx512F

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `find`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `implementation`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `input`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `instructions`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## J

### `jae`

```
        cmp     rsi,64
        jae     .LReduceMaximum.ProcessRemainingCountBy64
        vmaxps  zmm0,zmm0,zmm1                  # reduce to single ve...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `jmp`

```
        add     rdi,16*4                         # advance input by 16 elements
        jmp     .LReduceMaximum.ProcessRemainingCountBy16

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `jnz`

```
        dec     esi
        jnz     .LReduceMaximum.ProcessRemainingCountBy1

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## L

### `LReduceMaximum`

```
        test    rsi,rsi
        jz      .LReduceMaximum.ExitKernel
        cmp     rsi,16
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `MlasMinimumF32Value`

```

        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `MlasReduceMaximumF32KernelAvx512F`

```

        FUNCTION_ENTRY MlasReduceMaximumF32KernelAvx512F

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `maximum`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `number`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision softmax
    operation.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## P

### `PTR`

```

        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `ProcessRemainingCountBy1`

```
        cmp     rsi,16
        jb      .LReduceMaximum.ProcessRemainingCountBy1
        cmp     rsi,64
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `ProcessRemainingCountBy16`

```
        cmp     rsi,64
        jb      .LReduceMaximum.ProcessRemainingCountBy16
        vmovaps zmm1,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `ProcessRemainingCountBy64`

```

.LReduceMaximum.ProcessRemainingCountBy64:
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rdi]
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `ProcessRemainingCountLessThan16`

```
        cmp     rsi,16
        jb      .LReduceMaximum.ProcessRemainingCountLessThan16
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rdi]
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `process`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Returns`

```

    Returns the maximum value of the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `reduce`

```
        jae     .LReduceMaximum.ProcessRemainingCountBy64
        vmaxps  zmm0,zmm0,zmm1                  # reduce to single vector
        vmaxps  zm...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `rsi`

```

    N (rsi) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## S

### `SoftmaxKernelAvx512F`

```

    SoftmaxKernelAvx512F.s

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `Supplies`

```

    Input (rdi) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `scalar`

```
.LReduceMaximum.ProcessRemainingCountLessThan16:
        vextractf32x8     ymm1,zmm0,1           # reduce to single scalar
        vmaxps  ymm0,ymm0,y...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `softmax`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `sub`

```
        vmaxps  zmm1,zmm1,ZMMWORD PTR [rdi+16*4]
        sub     rsi,64
        vmaxps  zmm2,zmm2,ZMMWORD PTR [rdi+32*4]
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `supplied`

```
    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `test`

```
        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
        jz      .LReduceMaximum.ExitKernel
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `uses`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `value`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vbroadcastss`

```

        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vector`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vextractf128`

```
        vmaxps  ymm0,ymm0,ymm1
        vextractf128 xmm1,ymm0,1
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vextractf32x8`

```
.LReduceMaximum.ProcessRemainingCountLessThan16:
        vextractf32x8     ymm1,zmm0,1           # reduce to single scalar
        vmaxps  ymm0,ymm0,y...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vmaxps`

```
.LReduceMaximum.ProcessRemainingCountBy64:
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rdi]
        vmaxps  zmm1,zmm1,ZMMWORD PTR [rdi+16*4]
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vmaxss`

```
        vshufps xmm1,xmm0,xmm0,0x55
        vmaxss  xmm0,xmm0,xmm1
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vmovaps`

```
        jb      .LReduceMaximum.ProcessRemainingCountBy16
        vmovaps zmm1,zmm0
        vmovaps zmm2,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vshufps`

```
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0xEE
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `vzeroupper`

```
.LReduceMaximum.ExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## X

### `xmm0`

```
        vextractf128 xmm1,ymm0,1
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0xEE
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `xmm1`

```
        vmaxps  ymm0,ymm0,ymm1
        vextractf128 xmm1,ymm0,1
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## Y

### `ymm0`

```
        vextractf32x8     ymm1,zmm0,1           # reduce to single scalar
        vmaxps  ymm0,ymm0,ymm1
        vextractf128 xmm1,ymm0,1
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `ymm1`

```
.LReduceMaximum.ProcessRemainingCountLessThan16:
        vextractf32x8     ymm1,zmm0,1           # reduce to single scalar
        vmaxps  ymm0,ymm0,y...
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


## Z

### `ZMMWORD`

```
.LReduceMaximum.ProcessRemainingCountBy64:
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rdi]
        vmaxps  zmm1,zmm1,ZMMWORD PTR [rdi+16*4]
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `zmm0`

```

        vbroadcastss zmm0,DWORD PTR C_UNDERSCORE(MlasMinimumF32Value)[rip]
        test    rsi,rsi
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `zmm1`

```
        jb      .LReduceMaximum.ProcessRemainingCountBy16
        vmovaps zmm1,zmm0
        vmovaps zmm2,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `zmm2`

```
        vmovaps zmm1,zmm0
        vmovaps zmm2,zmm0
        vmovaps zmm3,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)

### `zmm3`

```
        vmovaps zmm2,zmm0
        vmovaps zmm3,zmm0

```

[↑ Back to docs](SoftmaxKernelAvx512F_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
