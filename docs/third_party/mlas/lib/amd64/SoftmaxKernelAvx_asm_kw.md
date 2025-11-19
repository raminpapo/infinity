# Keywords Index: SoftmaxKernelAvx.asm

**Source:** `third_party/mlas/lib/amd64/SoftmaxKernelAvx.asm`
**Total Keywords:** 135

---


## A

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `add`

```
        vmaxps  ymm3,ymm3,YMMWORD PTR [rcx+24*4]
        add     rcx,32*4                        ; advance input by 32 elements
        cmp     rdx,32
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `advance`

```
        vmaxps  ymm3,ymm3,YMMWORD PTR [rcx+24*4]
        add     rcx,32*4                        ; advance input by 32 elements
        cmp     rdx,32
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `and`

```
;
;   Parameters (r9) - Supplies an array containing the negative maximum and
;       logarithm values.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `array`

```
;
;   Parameters (r8) - Supplies an array containing the scale value.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `asm`

```
;
;   SoftmaxKernelAvx.asm
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## B

### `broadcast`

```

        vbroadcastss ymm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `buffer`

```
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `cmp`

```
        jz      ExitKernel
        cmp     rdx,8
        jb      ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `containing`

```
;
;   Parameters (r8) - Supplies an array containing the scale value.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## D

### `DWORD`

```

        vbroadcastss ymm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `dec`

```
        add     rcx,4                           ; advance input by 1 element
        dec     edx
        jnz     ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasReduceMaximumF32KernelAvx, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ExitKernel`

```
        test    rdx,rdx
        jz      ExitKernel
        cmp     rdx,8
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `edx`

```
        add     rcx,4                           ; advance input by 1 element
        dec     edx
        jnz     ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `element`

```
;
;   N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `elements`

```
;
;   N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## F

### `final`

```
;
;   This routine implements a vectorized kernel to produce the final output for
;   the softmax operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `find`

```
;
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `input`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## J

### `jae`

```
        cmp     rdx,32
        jae     ProcessRemainingCountBy32
        vmaxps  ymm0,ymm0,ymm1                  ; reduce to single vector
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `jmp`

```
        add     rcx,8*4                         ; advance input by 8 elements
        jmp     ProcessRemainingCountBy8

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `jnz`

```
        dec     edx
        jnz     ProcessRemainingCountBy1

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasReduceMaximumF32KernelAvx, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasReduceMaximumF32KernelAvx, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `log`

```
;   This routine implements a vectorized kernel to produce the final output for
;   the log softmax operation.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `logarithm`

```
;   Parameters (r9) - Supplies an array containing the negative maximum and
;       logarithm values.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelAvx`

```

        LEAF_ENTRY MlasComputeLogSoftmaxOutputF32KernelAvx, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `MlasComputeSoftmaxOutputF32KernelAvx`

```

        LEAF_ENTRY MlasComputeSoftmaxOutputF32KernelAvx, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `MlasMinimumF32Value`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `MlasReduceMaximumF32KernelAvx`

```

        LEAF_ENTRY MlasReduceMaximumF32KernelAvx, _TEXT

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `maximum`

```
;
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `minimum`

```

        vbroadcastss ymm4,DWORD PTR [r9]        ; broadcast negative minimum value
        vbroadcastss ymm5,DWORD PTR [r9+4]      ; broadcast log(Su...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `negative`

```
;
;   Parameters (r9) - Supplies an array containing the negative maximum and
;       logarithm values.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `number`

```
;
;   N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `numeric`

```
        add     rcx,32*4                        ; advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  ; do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## O

### `Output`

```
;
;   Output (rcx) - Supplies the output buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision softmax
;   operation.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `output`

```
;
;   This routine implements a vectorized kernel to produce the final output for
;   the softmax operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## P

### `PTR`

```

        vbroadcastss ymm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Parameters`

```
;
;   Parameters (r8) - Supplies an array containing the scale value.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ProcessRemainingCountBy1`

```
        cmp     rdx,8
        jb      ProcessRemainingCountBy1
        cmp     rdx,32
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ProcessRemainingCountBy32`

```

ProcessRemainingCountBy32:
        vmaxps  ymm0,ymm0,YMMWORD PTR [rcx]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ProcessRemainingCountBy8`

```
        cmp     rdx,32
        jb      ProcessRemainingCountBy8
        vmovaps ymm1,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ProcessRemainingCountLessThan8`

```
        cmp     rdx,8
        jb      ProcessRemainingCountLessThan8
        vmaxps  ymm0,ymm0,YMMWORD PTR [rcx]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `process`

```
;
;   N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `produce`

```
;
;   This routine implements a vectorized kernel to produce the final output for
;   the softmax operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## R

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Returns`

```
;
;   Returns the maximum value of the supplied buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `r8d`

```
        add     rdx,4                           ; advance output by 1 element
        dec     r8d
        jnz     ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `rdx`

```
;
;   N (rdx) - Supplies the number of elements to process.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `reduce`

```
        jae     ProcessRemainingCountBy32
        vmaxps  ymm0,ymm0,ymm1                  ; reduce to single vector
        vmaxps  ymm2,ymm2,ymm3
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `routine`

```
;
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## S

### `SoftmaxKernelAvx`

```
;
;   SoftmaxKernelAvx.asm
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `SumExp`

```
        vbroadcastss ymm4,DWORD PTR [r9]        ; broadcast negative minimum value
        vbroadcastss ymm5,DWORD PTR [r9+4]      ; broadcast log(Sum...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `Supplies`

```
;
;   Input (rcx) - Supplies the input buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `scalar`

```
ProcessRemainingCountLessThan8:
        vextractf128 xmm1,ymm0,1                ; reduce to single scalar
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `scale`

```
;
;   Parameters (r8) - Supplies an array containing the scale value.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `softmax`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `stability`

```
        add     rcx,32*4                        ; advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  ; do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `steps`

```
        add     rcx,32*4                        ; advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  ; do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `sub`

```
        vmaxps  ymm1,ymm1,YMMWORD PTR [rcx+8*4]
        sub     rdx,32
        vmaxps  ymm2,ymm2,YMMWORD PTR [rcx+16*4]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `supplied`

```
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the single precision softmax
;   operation.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `test`

```
        vbroadcastss ymm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
        jz      ExitKernel
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `two`

```
        add     rcx,32*4                        ; advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  ; do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## V

### `Value`

```

        EXTERN  MlasMinimumF32Value:NEAR

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vaddps`

```
ProcessRemainingCountBy32:
        vaddps  ymm0,ymm4,YMMWORD PTR [rcx]
        vaddps  ymm1,ymm4,YMMWORD PTR [rcx+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vaddss`

```
ProcessRemainingCountBy1:
        vaddss  xmm0,xmm4,DWORD PTR [rcx]
        add     rcx,4                           ; advance input by 1 element
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `value`

```
;
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `values`

```
;   Parameters (r9) - Supplies an array containing the negative maximum and
;       logarithm values.
;
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vbroadcastss`

```

        vbroadcastss ymm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vector`

```
;
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vectorized`

```
;
;   This routine implements a vectorized kernel to find the maximum value of
;   the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vextractf128`

```
ProcessRemainingCountLessThan8:
        vextractf128 xmm1,ymm0,1                ; reduce to single scalar
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmaxps`

```
ProcessRemainingCountBy32:
        vmaxps  ymm0,ymm0,YMMWORD PTR [rcx]
        vmaxps  ymm1,ymm1,YMMWORD PTR [rcx+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmaxss`

```
        vshufps xmm1,xmm0,xmm0,055h
        vmaxss  xmm0,xmm0,xmm1
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmovaps`

```
        jb      ProcessRemainingCountBy8
        vmovaps ymm1,ymm0
        vmovaps ymm2,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmovss`

```
        vmulss  xmm0,xmm4,DWORD PTR [rcx]
        vmovss  DWORD PTR [rcx],xmm0
        add     rcx,4                           ; advance output by 1 e...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmovups`

```
        vmulps  ymm3,ymm4,YMMWORD PTR [rcx+24*4]
        vmovups YMMWORD PTR [rcx],ymm0
        vmovups YMMWORD PTR [rcx+8*4],ymm1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmulps`

```
ProcessRemainingCountBy32:
        vmulps  ymm0,ymm4,YMMWORD PTR [rcx]
        vmulps  ymm1,ymm4,YMMWORD PTR [rcx+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vmulss`

```
ProcessRemainingCountBy1:
        vmulss  xmm0,xmm4,DWORD PTR [rcx]
        vmovss  DWORD PTR [rcx],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vshufps`

```
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0EEh
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vsubps`

```
        add     rcx,32*4                        ; advance input by 32 elements
        vsubps  ymm0,ymm0,ymm5                  ; do as two steps for n...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vsubss`

```
        add     rcx,4                           ; advance input by 1 element
        vsubss  xmm0,xmm0,xmm5
        vmovss  DWORD PTR [rdx],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        ret
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `xmm0`

```
        vextractf128 xmm1,ymm0,1                ; reduce to single scalar
        vmaxps  xmm0,xmm0,xmm1
        vshufps xmm1,xmm0,xmm0,0EEh
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `xmm1`

```
ProcessRemainingCountLessThan8:
        vextractf128 xmm1,ymm0,1                ; reduce to single scalar
        vmaxps  xmm0,xmm0,xmm1
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `xmm4`

```
ProcessRemainingCountBy1:
        vmulss  xmm0,xmm4,DWORD PTR [rcx]
        vmovss  DWORD PTR [rcx],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `xmm5`

```
        add     rcx,4                           ; advance input by 1 element
        vsubss  xmm0,xmm0,xmm5
        vmovss  DWORD PTR [rdx],xmm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


## Y

### `YMMWORD`

```
ProcessRemainingCountBy32:
        vmaxps  ymm0,ymm0,YMMWORD PTR [rcx]
        vmaxps  ymm1,ymm1,YMMWORD PTR [rcx+8*4]
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ymm0`

```

        vbroadcastss ymm0,DWORD PTR [MlasMinimumF32Value]
        test    rdx,rdx
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ymm1`

```
        jb      ProcessRemainingCountBy8
        vmovaps ymm1,ymm0
        vmovaps ymm2,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ymm2`

```
        vmovaps ymm1,ymm0
        vmovaps ymm2,ymm0
        vmovaps ymm3,ymm0
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ymm3`

```
        vmovaps ymm2,ymm0
        vmovaps ymm3,ymm0

```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ymm4`

```

        vbroadcastss ymm4,DWORD PTR [r8]        ; broadcast scale value
        cmp     rdx,32
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)

### `ymm5`

```
        vbroadcastss ymm4,DWORD PTR [r9]        ; broadcast negative minimum value
        vbroadcastss ymm5,DWORD PTR [r9+4]      ; broadcast log(Sum...
```

[↑ Back to docs](SoftmaxKernelAvx_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
