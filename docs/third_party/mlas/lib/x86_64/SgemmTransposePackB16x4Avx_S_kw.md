# Keywords Index: SgemmTransposePackB16x4Avx.S

**Source:** `third_party/mlas/lib/x86_64/SgemmTransposePackB16x4Avx.S`
**Total Keywords:** 116

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `address`

```

    rdi - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `and`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `are`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## B

### `buffer`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `buffers`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `byte`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `bytes`

```

        shl     rdx,2                       # convert ldb to bytes
        TransposePackB8x4BlockAvx 0*4
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `columns`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `convert`

```

        shl     rdx,2                       # convert ldb to bytes
        TransposePackB8x4BlockAvx 0*4
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `destination`

```
    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## E

### `elements`

```

    rdx - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4Avx

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `for`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `from`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## H

### `halves`

```
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `implements`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `into`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Load`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ldb`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `lea`

```

        lea     rax,[rsi+rdx*2]
        vmovups xmm0,XMMWORD PTR [rsi]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `lower`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `MlasSgemmTransposePackB16x4Avx`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4Avx

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `matrices`

```
// Transpose the lower and upper halves of the 4 YMM registers as two 4x4
// matrices and store the output to the destination packed buffer.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `matrix`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `module`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `multiply`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `number`

```

    rdx - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## O

### `offset`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `operation`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `output`

```
// Transpose the lower and upper halves of the 4 YMM registers as two 4x4
// matrices and store the output to the destination packed buffer.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## P

### `PTR`

```
        lea     rax,[rsi+rdx*2]
        vmovups xmm0,XMMWORD PTR [rsi]
        vmovups xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `packed`

```
    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `packing`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `per`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `precision`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `rax`

```

        lea     rax,[rsi+rdx*2]
        vmovups xmm0,XMMWORD PTR [rsi]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `rdi`

```

    rdi - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `rdx`

```

    rdx - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `registers`

```
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `relative`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ret`

```
        vzeroupper
        ret

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `routine`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `routines`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `row`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `rows`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `rsi`

```

    rsi - Supplies the address of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## S

### `SGEMM`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `SgemmTransposePackB16x4Avx`

```

    SgemmTransposePackB16x4Avx.s

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `StoreOffset`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Supplies`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `shl`

```

        shl     rdx,2                       # convert ldb to bytes
        TransposePackB8x4BlockAvx 0*4
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `single`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `source`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `store`

```
// Transpose the lower and upper halves of the 4 YMM registers as two 4x4
// matrices and store the output to the destination packed buffer.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## T

### `This`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `Transpose`

```

    SgemmTransposePackB16x4Avx.s

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `TransposePackB8x4BlockAvx`

```

        .macro TransposePackB8x4BlockAvx StoreOffset

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `transposed`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `transposes`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `two`

```
//
// Transpose the lower and upper halves of the 4 YMM registers as two 4x4
// matrices and store the output to the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `upper`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vinsertf128`

```
        lea     rax,[rsi+rdx*2]
        vinsertf128 ymm0,ymm0,XMMWORD PTR [rsi],1
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rsi+rdx],1
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vmovaps`

```
        vunpckhpd ymm3,ymm4,ymm0
        vmovaps YMMWORD PTR [rdi+16*4*0+\StoreOffset\()],ymm2
        vmovaps YMMWORD PTR [rdi+16*4*1+\StoreOffset\()...
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vmovups`

```
        lea     rax,[rsi+rdx*2]
        vmovups xmm0,XMMWORD PTR [rsi]
        vmovups xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vunpckhpd`

```
        vunpcklpd ymm2,ymm4,ymm0
        vunpckhpd ymm3,ymm4,ymm0
        vmovaps YMMWORD PTR [rdi+16*4*0+\StoreOffset\()],ymm2
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vunpckhps`

```
        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
        vunpcklps ymm0,ymm2,ymm3
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vunpcklpd`

```
        vunpckhps ymm1,ymm2,ymm3
        vunpcklpd ymm2,ymm4,ymm0
        vunpckhpd ymm3,ymm4,ymm0
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vunpcklps`

```

        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `vzeroupper`

```
        TransposePackB8x4BlockAvx 8*4
        vzeroupper
        ret
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## X

### `XMMWORD`

```
        lea     rax,[rsi+rdx*2]
        vmovups xmm0,XMMWORD PTR [rsi]
        vmovups xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `xmm0`

```
        lea     rax,[rsi+rdx*2]
        vmovups xmm0,XMMWORD PTR [rsi]
        vmovups xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `xmm1`

```
        vmovups xmm0,XMMWORD PTR [rsi]
        vmovups xmm1,XMMWORD PTR [rsi+rdx]
        lea     rsi,[rax+rdx*2]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `xmm2`

```
        lea     rsi,[rax+rdx*2]
        vmovups xmm2,XMMWORD PTR [rax]
        vmovups xmm3,XMMWORD PTR [rax+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `xmm3`

```
        vmovups xmm2,XMMWORD PTR [rax]
        vmovups xmm3,XMMWORD PTR [rax+rdx]
        lea     rax,[rsi+rdx*2]
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


## Y

### `YMM`

```
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 YMM registers.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `YMMWORD`

```
        vunpckhpd ymm3,ymm4,ymm0
        vmovaps YMMWORD PTR [rdi+16*4*0+\StoreOffset\()],ymm2
        vmovaps YMMWORD PTR [rdi+16*4*1+\StoreOffset\()...
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ymm0`

```
        lea     rax,[rsi+rdx*2]
        vinsertf128 ymm0,ymm0,XMMWORD PTR [rsi],1
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rsi+rdx],1
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ymm1`

```
        vinsertf128 ymm0,ymm0,XMMWORD PTR [rsi],1
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rsi+rdx],1
        vinsertf128 ymm2,ymm2,XMMWORD PTR [rax...
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ymm2`

```
        vinsertf128 ymm1,ymm1,XMMWORD PTR [rsi+rdx],1
        vinsertf128 ymm2,ymm2,XMMWORD PTR [rax],1
        vinsertf128 ymm3,ymm3,XMMWORD PTR [rax...
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ymm3`

```
        vinsertf128 ymm2,ymm2,XMMWORD PTR [rax],1
        vinsertf128 ymm3,ymm3,XMMWORD PTR [rax+rdx],1

```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ymm4`

```

        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)

### `ymm5`

```
        vunpcklps ymm4,ymm0,ymm1
        vunpckhps ymm5,ymm0,ymm1
        vunpcklps ymm0,ymm2,ymm3
```

[↑ Back to docs](SgemmTransposePackB16x4Avx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
