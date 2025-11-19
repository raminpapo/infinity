# Keywords Index: sgemma.asm

**Source:** `third_party/mlas/lib/amd64/sgemma.asm`
**Total Keywords:** 135

---


## A

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `add`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `address`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `and`

```
;
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `are`

```
;
;   4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
;   rows in the destination packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `asm`

```
;
;   sgemma.asm
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## B

### `blocks`

```
        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks

```

[↑ Back to docs](sgemma_asm_docs.md)

### `buffer`

```
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `byte`

```

        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks
```

[↑ Back to docs](sgemma_asm_docs.md)

### `bytes`

```

        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks
```

[↑ Back to docs](sgemma_asm_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `columns`

```
;
;   4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
;   rows in the destination packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `convert`

```

        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks
```

[↑ Back to docs](sgemma_asm_docs.md)


## D

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `dec`

```
        lea     rdx,[rax+r8*2]
        dec     r9d
        jnz     TransposeBlockLoop
```

[↑ Back to docs](sgemma_asm_docs.md)

### `destination`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasSgemmTransposePackB16x4Sse, _TEXT

```

[↑ Back to docs](sgemma_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](sgemma_asm_docs.md)

### `elements`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)


## F

### `for`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)

### `four`

```
        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks

```

[↑ Back to docs](sgemma_asm_docs.md)

### `from`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)


## H

### `halves`

```
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](sgemma_asm_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `into`

```
;
;   StoreOffset - Supplies the relative byte offset into the destination packed
;       buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)


## J

### `jnz`

```
        dec     r9d
        jnz     TransposeBlockLoop
        ret
```

[↑ Back to docs](sgemma_asm_docs.md)


## K

### `kernels`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasSgemmTransposePackB16x4Sse, _TEXT

```

[↑ Back to docs](sgemma_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasSgemmTransposePackB16x4Sse, _TEXT

```

[↑ Back to docs](sgemma_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Load`

```
;
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ldb`

```
;
;   ldb (r8d) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `lea`

```
TransposeBlockLoop:
        lea     rax,[rdx+r8*2]
        movups  xmm0,XMMWORD PTR [rdx]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](sgemma_asm_docs.md)

### `lower`

```
;
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
```

[↑ Back to docs](sgemma_asm_docs.md)


## M

### `MACRO`

```

TransposePackB8x4BlockAvx MACRO StoreOffset

```

[↑ Back to docs](sgemma_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `MlasSgemmTransposePackB16x4Avx`

```

        LEAF_ENTRY MlasSgemmTransposePackB16x4Avx, _TEXT

```

[↑ Back to docs](sgemma_asm_docs.md)

### `MlasSgemmTransposePackB16x4Sse`

```

        LEAF_ENTRY MlasSgemmTransposePackB16x4Sse, _TEXT

```

[↑ Back to docs](sgemma_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `matrices`

```
; Transpose the lower and upper halves of the 4 YMM registers as two 4x4
; matrices and store the output to the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](sgemma_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)

### `mov`

```
        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks

```

[↑ Back to docs](sgemma_asm_docs.md)

### `movaps`

```
        movups  xmm3,XMMWORD PTR [rax+r8]
        movaps  xmm4,xmm0
        unpcklps xmm4,xmm1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `movups`

```
        lea     rax,[rdx+r8*2]
        movups  xmm0,XMMWORD PTR [rdx]
        movups  xmm1,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `number`

```
;
;   ldb (r8d) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## O

### `offset`

```
;
;   StoreOffset - Supplies the relative byte offset into the destination packed
;       buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `output`

```
; Transpose the lower and upper halves of the 4 YMM registers as two 4x4
; matrices and store the output to the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## P

### `PTR`

```
        lea     rax,[rdx+r8*2]
        movups  xmm0,XMMWORD PTR [rdx]
        movups  xmm1,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `packed`

```
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `per`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)


## R

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `r8d`

```
;
;   ldb (r8d) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `r9d`

```
        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks

```

[↑ Back to docs](sgemma_asm_docs.md)

### `rax`

```
TransposeBlockLoop:
        lea     rax,[rdx+r8*2]
        movups  xmm0,XMMWORD PTR [rdx]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `rcx`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `rdx`

```
;
;   B (rdx) - Supplies the address of the source matrix.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `registers`

```
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `relative`

```
;
;   StoreOffset - Supplies the relative byte offset into the destination packed
;       buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ret`

```
        jnz     TransposeBlockLoop
        ret

```

[↑ Back to docs](sgemma_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `routine`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `row`

```
;
;   4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
;   rows in the destination packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `rows`

```
;
;   4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
;   rows in the destination packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `StoreOffset`

```
;
;   StoreOffset - Supplies the relative byte offset into the destination packed
;       buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Supplies`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `sgemma`

```
;
;   sgemma.asm
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `shl`

```

        shl     r8,2                        ; convert ldb to bytes
        mov     r9d,4                       ; transpose four 4x4 blocks
```

[↑ Back to docs](sgemma_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)

### `source`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `store`

```
; Transpose the lower and upper halves of the 4 YMM registers as two 4x4
; matrices and store the output to the destination packed buffer.
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](sgemma_asm_docs.md)

### `Transpose`

```

        LEAF_ENTRY MlasSgemmTransposePackB16x4Sse, _TEXT

```

[↑ Back to docs](sgemma_asm_docs.md)

### `Transpose8x4BlockAvx`

```
;
; Transpose8x4BlockAvx
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `TransposeBlockLoop`

```

TransposeBlockLoop:
        lea     rax,[rdx+r8*2]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `TransposePackB8x4BlockAvx`

```

TransposePackB8x4BlockAvx MACRO StoreOffset

```

[↑ Back to docs](sgemma_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `transpose`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `transposed`

```
;
;   4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
;   rows in the destination packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `transposes`

```
;
;   This routine transposes elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `two`

```
;
; Transpose the lower and upper halves of the 4 YMM registers as two 4x4
; matrices and store the output to the destination packed buffer.
```

[↑ Back to docs](sgemma_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `unpckhpd`

```
        unpcklpd xmm1,xmm5
        unpckhpd xmm4,xmm5
        movaps  xmm3,xmm0
```

[↑ Back to docs](sgemma_asm_docs.md)

### `unpckhps`

```
        unpcklps xmm4,xmm1
        unpckhps xmm0,xmm1
        movaps  xmm5,xmm2
```

[↑ Back to docs](sgemma_asm_docs.md)

### `unpcklpd`

```
        movaps  xmm1,xmm4
        unpcklpd xmm1,xmm5
        unpckhpd xmm4,xmm5
```

[↑ Back to docs](sgemma_asm_docs.md)

### `unpcklps`

```
        movaps  xmm4,xmm0
        unpcklps xmm4,xmm1
        unpckhps xmm0,xmm1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `upper`

```
;
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
```

[↑ Back to docs](sgemma_asm_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](sgemma_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vinsertf128`

```
        lea     rax,[rdx+r8*2]
        vinsertf128 ymm0,ymm0,XMMWORD PTR [rdx],1
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rdx+r8],1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vmovaps`

```
        vunpckhpd ymm3,ymm4,ymm0
        vmovaps YMMWORD PTR [rcx+16*4*0+StoreOffset],ymm2
        vmovaps YMMWORD PTR [rcx+16*4*1+StoreOffset],ymm3
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vmovups`

```
        lea     rax,[rdx+r8*2]
        vmovups xmm0,XMMWORD PTR [rdx]
        vmovups xmm1,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vunpckhpd`

```
        vunpcklpd ymm2,ymm4,ymm0
        vunpckhpd ymm3,ymm4,ymm0
        vmovaps YMMWORD PTR [rcx+16*4*0+StoreOffset],ymm2
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vunpckhps`

```
        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
        vunpcklps ymm0,ymm2,ymm3
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vunpcklpd`

```
        vunpckhps ymm1,ymm2,ymm3
        vunpcklpd ymm2,ymm4,ymm0
        vunpckhpd ymm3,ymm4,ymm0
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vunpcklps`

```

        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `vzeroupper`

```
        TransposePackB8x4BlockAvx 8*4
        vzeroupper
        ret
```

[↑ Back to docs](sgemma_asm_docs.md)


## X

### `XMMWORD`

```
        lea     rax,[rdx+r8*2]
        movups  xmm0,XMMWORD PTR [rdx]
        movups  xmm1,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xmm0`

```
        lea     rax,[rdx+r8*2]
        movups  xmm0,XMMWORD PTR [rdx]
        movups  xmm1,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xmm1`

```
        movups  xmm0,XMMWORD PTR [rdx]
        movups  xmm1,XMMWORD PTR [rdx+r8]
        movups  xmm2,XMMWORD PTR [rax]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xmm2`

```
        movups  xmm1,XMMWORD PTR [rdx+r8]
        movups  xmm2,XMMWORD PTR [rax]
        movups  xmm3,XMMWORD PTR [rax+r8]
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xmm3`

```
        movups  xmm2,XMMWORD PTR [rax]
        movups  xmm3,XMMWORD PTR [rax+r8]
        movaps  xmm4,xmm0
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xmm4`

```
        movups  xmm3,XMMWORD PTR [rax+r8]
        movaps  xmm4,xmm0
        unpcklps xmm4,xmm1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `xmm5`

```
        unpckhps xmm0,xmm1
        movaps  xmm5,xmm2
        unpcklps xmm5,xmm3
```

[↑ Back to docs](sgemma_asm_docs.md)


## Y

### `YMM`

```
; Load 4 columns from 8 rows of the source matrix into the lower and upper
; halves of 4 YMM registers.
;
```

[↑ Back to docs](sgemma_asm_docs.md)

### `YMMWORD`

```
        vunpckhpd ymm3,ymm4,ymm0
        vmovaps YMMWORD PTR [rcx+16*4*0+StoreOffset],ymm2
        vmovaps YMMWORD PTR [rcx+16*4*1+StoreOffset],ymm3
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ymm0`

```
        lea     rax,[rdx+r8*2]
        vinsertf128 ymm0,ymm0,XMMWORD PTR [rdx],1
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rdx+r8],1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ymm1`

```
        vinsertf128 ymm0,ymm0,XMMWORD PTR [rdx],1
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rdx+r8],1
        vinsertf128 ymm2,ymm2,XMMWORD PTR [rax]...
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ymm2`

```
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rdx+r8],1
        vinsertf128 ymm2,ymm2,XMMWORD PTR [rax],1
        vinsertf128 ymm3,ymm3,XMMWORD PTR [rax+...
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ymm3`

```
        vinsertf128 ymm2,ymm2,XMMWORD PTR [rax],1
        vinsertf128 ymm3,ymm3,XMMWORD PTR [rax+r8],1

```

[↑ Back to docs](sgemma_asm_docs.md)

### `ymm4`

```

        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
```

[↑ Back to docs](sgemma_asm_docs.md)

### `ymm5`

```
        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
        vunpcklps ymm0,ymm2,ymm3
```

[↑ Back to docs](sgemma_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
