# Keywords Index: SoftmaxKernelAvx512F.asm

**Source:** `third_party/mlas/lib/amd64/SoftmaxKernelAvx512F.asm`
**Total Keywords:** 102

---


## A

### `AVX512F`

```
;
;    This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Abstract`

```
;
;Abstract:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `All`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Arguments`

```
;
;Arguments:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `add`

```
        vmaxps  zmm3,zmm3,ZMMWORD PTR [rcx+48*4]
        add     rcx,64*4                        ; advance input by 64 elements
        cmp     rdx,64
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `advance`

```
        vmaxps  zmm3,zmm3,ZMMWORD PTR [rcx+48*4]
        add     rcx,64*4                        ; advance input by 64 elements
        cmp     rdx,64
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `asm`

```
;
;    SoftmaxKernelAvx512F.asm
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## B

### `buffer`

```
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## C

### `Copyright`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Corporation`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `cmp`

```
        jz      ExitKernel
        cmp     rdx,16
        jb      ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## D

### `DWORD`

```

        vbroadcastss zmm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Description`

```
;
;Routine Description:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `dec`

```
        add     rcx,4                           ; advance input by 1 element
        dec     edx
        jnz     ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasReduceMaximumF32KernelAvx512F, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ExitKernel`

```
        test    rdx,rdx
        jz      ExitKernel
        cmp     rdx,16
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `edx`

```
        add     rcx,4                           ; advance input by 1 element
        dec     edx
        jnz     ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `element`

```
;
;    N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `elements`

```
;
;    N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## F

### `find`

```
;
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `for`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Input`

```
;
;    Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `implementation`

```
;
;    This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `implements`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `input`

```
;
;    Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `instructions`

```
;
;    This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## J

### `jae`

```
        cmp     rdx,64
        jae     ProcessRemainingCountBy64
        vmaxps  zmm0,zmm0,zmm1                  ; reduce to single vector
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `jmp`

```
        add     rcx,16*4                         ; advance input by 16 elements
        jmp     ProcessRemainingCountBy16

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `jnz`

```
        dec     edx
        jnz     ProcessRemainingCountBy1

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## K

### `kernel`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `kernels`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasReduceMaximumF32KernelAvx512F, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasReduceMaximumF32KernelAvx512F, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `License`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Licensed`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## M

### `MIT`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Microsoft`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `MlasMinimumF32Value`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `MlasReduceMaximumF32KernelAvx512F`

```

        LEAF_ENTRY MlasReduceMaximumF32KernelAvx512F, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Module`

```
;
;Module Name:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `maximum`

```
;
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `module`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Name`

```
;
;Module Name:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `number`

```
;
;    N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## O

### `operation`

```
;    This module implements the kernels for the single precision softmax
;    operation.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## P

### `PTR`

```

        vbroadcastss zmm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ProcessRemainingCountBy1`

```
        cmp     rdx,16
        jb      ProcessRemainingCountBy1
        cmp     rdx,64
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ProcessRemainingCountBy16`

```
        cmp     rdx,64
        jb      ProcessRemainingCountBy16
        vmovaps zmm1,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ProcessRemainingCountBy64`

```

ProcessRemainingCountBy64:
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rcx]
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ProcessRemainingCountLessThan16`

```
        cmp     rdx,16
        jb      ProcessRemainingCountLessThan16
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rcx]
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `precision`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `process`

```
;
;    N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## R

### `Return`

```
;
;Return Value:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Returns`

```
;
;    Returns the maximum value of the supplied buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Routine`

```
;
;Routine Description:
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `rcx`

```
;
;    Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `rdx`

```
;
;    N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `reduce`

```
        jae     ProcessRemainingCountBy64
        vmaxps  zmm0,zmm0,zmm1                  ; reduce to single vector
        vmaxps  zmm2,zmm2,zmm3
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `reserved`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `rights`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `routine`

```
;
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## S

### `SoftmaxKernelAvx512F`

```
;
;    SoftmaxKernelAvx512F.asm
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `Supplies`

```
;
;    Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `scalar`

```
ProcessRemainingCountLessThan16:
        vextractf32x8     ymm1,zmm0,1           ; reduce to single scalar
        vmaxps  ymm0,ymm0,ymm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `single`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `softmax`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `sub`

```
        vmaxps  zmm1,zmm1,ZMMWORD PTR [rcx+16*4]
        sub     rdx,64
        vmaxps  zmm2,zmm2,ZMMWORD PTR [rcx+32*4]
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `supplied`

```
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## T

### `This`

```
;
;    This module implements the kernels for the single precision softmax
;    operation.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `test`

```
        vbroadcastss zmm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
        jz      ExitKernel
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `the`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## U

### `under`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `uses`

```
;
;    This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## V

### `Value`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `value`

```
;
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vbroadcastss`

```

        vbroadcastss zmm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vector`

```
;
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vectorized`

```
;
;    This routine implements a vectorized kernel to find the maximum value of
;    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vextractf128`

```
        vmaxps  ymm0,ymm0,ymm1
        vextractf128 xmm1,ymm0,1
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vextractf32x8`

```
ProcessRemainingCountLessThan16:
        vextractf32x8     ymm1,zmm0,1           ; reduce to single scalar
        vmaxps  ymm0,ymm0,ymm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vmaxps`

```
ProcessRemainingCountBy64:
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rcx]
        vmaxps  zmm1,zmm1,ZMMWORD PTR [rcx+16*4]
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vmaxss`

```
        vshufps xmm1,xmm0,xmm0,055h
        vmaxss  xmm0,xmm0,xmm1
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vmovaps`

```
        jb      ProcessRemainingCountBy16
        vmovaps zmm1,zmm0
        vmovaps zmm2,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vshufps`

```
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0EEh
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `xmm0`

```
        vextractf128 xmm1,ymm0,1
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0EEh
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `xmm1`

```
        vmaxps  ymm0,ymm0,ymm1
        vextractf128 xmm1,ymm0,1
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## Y

### `ymm0`

```
        vextractf32x8     ymm1,zmm0,1           ; reduce to single scalar
        vmaxps  ymm0,ymm0,ymm1
        vextractf128 xmm1,ymm0,1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `ymm1`

```
ProcessRemainingCountLessThan16:
        vextractf32x8     ymm1,zmm0,1           ; reduce to single scalar
        vmaxps  ymm0,ymm0,ymm1
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


## Z

### `ZMMWORD`

```
ProcessRemainingCountBy64:
        vmaxps  zmm0,zmm0,ZMMWORD PTR [rcx]
        vmaxps  zmm1,zmm1,ZMMWORD PTR [rcx+16*4]
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `zmm0`

```

        vbroadcastss zmm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `zmm1`

```
        jb      ProcessRemainingCountBy16
        vmovaps zmm1,zmm0
        vmovaps zmm2,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `zmm2`

```
        vmovaps zmm1,zmm0
        vmovaps zmm2,zmm0
        vmovaps zmm3,zmm0
```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)

### `zmm3`

```
        vmovaps zmm2,zmm0
        vmovaps zmm3,zmm0

```

[↑ Back to docs](SoftmaxKernelAvx512F_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
