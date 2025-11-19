# Keywords Index: SgemmTransposePackB16x4Sse2.S

**Source:** `third_party/mlas/lib/x86_64/SgemmTransposePackB16x4Sse2.S`
**Total Keywords:** 96

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `add`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `address`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `are`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## B

### `blocks`

```
        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `buffer`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `buffers`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `bytes`

```

        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `columns`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `convert`

```

        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `dec`

```
        lea     rsi,[rax+rdx*2]
        dec     ecx
        jnz     .LTransposeBlockLoop
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `destination`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## E

### `ecx`

```
        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `elements`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4Sse

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `for`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `four`

```
        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `from`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## I

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `implements`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## J

### `jnz`

```
        dec     ecx
        jnz     .LTransposeBlockLoop
        ret
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## L

### `LTransposeBlockLoop`

```

.LTransposeBlockLoop:
        lea     rax,[rsi+rdx*2]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `ldb`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `lea`

```
.LTransposeBlockLoop:
        lea     rax,[rsi+rdx*2]
        movups  xmm0,XMMWORD PTR [rsi]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `MlasSgemmTransposePackB16x4Sse`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4Sse

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `matrix`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `module`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `mov`

```
        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `movaps`

```
        movups  xmm3,XMMWORD PTR [rax+rdx]
        movaps  xmm4,xmm0
        unpcklps xmm4,xmm1
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `movups`

```
        lea     rax,[rsi+rdx*2]
        movups  xmm0,XMMWORD PTR [rsi]
        movups  xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `multiply`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `number`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## O

### `operation`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## P

### `PTR`

```
        lea     rax,[rsi+rdx*2]
        movups  xmm0,XMMWORD PTR [rsi]
        movups  xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `packed`

```
    This routine transposes elements from the source matrix to the destination
    packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `packing`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `per`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `precision`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `rax`

```
.LTransposeBlockLoop:
        lea     rax,[rsi+rdx*2]
        movups  xmm0,XMMWORD PTR [rsi]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `rdi`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `rdx`

```

    ldb (rdx) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `ret`

```
        jnz     .LTransposeBlockLoop
        ret

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `routine`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `routines`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `row`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `rows`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `rsi`

```

    B (rsi) - Supplies the address of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## S

### `SGEMM`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `SgemmTransposePackB16x4Sse2`

```

    SgemmTransposePackB16x4Sse2.s

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `Supplies`

```

    D (rdi) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `shl`

```

        shl     rdx,2                       # convert ldb to bytes
        mov     ecx,4                       # transpose four 4x4 blocks
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `single`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `source`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## T

### `This`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `transpose`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `transposed`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `transposes`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `unpckhpd`

```
        unpcklpd xmm1,xmm5
        unpckhpd xmm4,xmm5
        movaps  xmm3,xmm0
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `unpckhps`

```
        unpcklps xmm4,xmm1
        unpckhps xmm0,xmm1
        movaps  xmm5,xmm2
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `unpcklpd`

```
        movaps  xmm1,xmm4
        unpcklpd xmm1,xmm5
        unpckhpd xmm4,xmm5
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `unpcklps`

```
        movaps  xmm4,xmm0
        unpcklps xmm4,xmm1
        unpckhps xmm0,xmm1
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


## X

### `XMMWORD`

```
        lea     rax,[rsi+rdx*2]
        movups  xmm0,XMMWORD PTR [rsi]
        movups  xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `xmm0`

```
        lea     rax,[rsi+rdx*2]
        movups  xmm0,XMMWORD PTR [rsi]
        movups  xmm1,XMMWORD PTR [rsi+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `xmm1`

```
        movups  xmm0,XMMWORD PTR [rsi]
        movups  xmm1,XMMWORD PTR [rsi+rdx]
        movups  xmm2,XMMWORD PTR [rax]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `xmm2`

```
        movups  xmm1,XMMWORD PTR [rsi+rdx]
        movups  xmm2,XMMWORD PTR [rax]
        movups  xmm3,XMMWORD PTR [rax+rdx]
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `xmm3`

```
        movups  xmm2,XMMWORD PTR [rax]
        movups  xmm3,XMMWORD PTR [rax+rdx]
        movaps  xmm4,xmm0
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `xmm4`

```
        movups  xmm3,XMMWORD PTR [rax+rdx]
        movaps  xmm4,xmm0
        unpcklps xmm4,xmm1
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)

### `xmm5`

```
        unpckhps xmm0,xmm1
        movaps  xmm5,xmm2
        unpcklps xmm5,xmm3
```

[↑ Back to docs](SgemmTransposePackB16x4Sse2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
