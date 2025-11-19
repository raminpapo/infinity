# Keywords Index: SgemmTransposePackB16x4Lasx.S

**Source:** `third_party/mlas/lib/loongarch64/SgemmTransposePackB16x4Lasx.S`
**Total Keywords:** 107

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `add`

```

    a0 - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `address`

```

    a0 - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `and`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 XR registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `are`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## B

### `buffer`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `buffers`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `byte`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `bytes`

```

	slli.d	$a2, $a2, 2                 # convert ldb to bytes
        TransposePackB8x4BlockLasx 0*4
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## C

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `columns`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `convert`

```

	slli.d	$a2, $a2, 2                 # convert ldb to bytes
        TransposePackB8x4BlockLasx 0*4
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `destination`

```
    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## E

### `elements`

```

    a2 - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4Lasx

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `for`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `from`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## H

### `halves`

```
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 XR registers.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `implementation`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `implements`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `instructions`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `into`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## L

### `Lasx`

```

    SgemmTransposePackB16x4Lasx.s

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Load`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 XR registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `ldb`

```

    ldb (a2) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `lower`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 XR registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `MlasSgemmTransposePackB16x4Lasx`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4Lasx

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `macro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `matrices`

```
// Transpose the lower and upper halves of the 4 XR registers as two 4x4
// matrices and store the output to the destination packed buffer.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `matrix`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `module`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `multiply`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `number`

```

    a2 - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## O

### `offset`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `operation`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `output`

```
// Transpose the lower and upper halves of the 4 XR registers as two 4x4
// matrices and store the output to the destination packed buffer.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## P

### `packed`

```
    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `packing`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `per`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `precision`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `registers`

```
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 XR registers.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `relative`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `routine`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `routines`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `row`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `rows`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## S

### `SGEMM`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `SgemmTransposePackB16x4Lasx`

```

    SgemmTransposePackB16x4Lasx.s

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `StoreOffset`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Supplies`

```

    StoreOffset - Supplies the relative byte offset into the destination packed
        buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `single`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `slli`

```

	slli.d	$a2, $a2, 2                 # convert ldb to bytes
        TransposePackB8x4BlockLasx 0*4
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `source`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `store`

```
// Transpose the lower and upper halves of the 4 XR registers as two 4x4
// matrices and store the output to the destination packed buffer.
//
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `This`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `Transpose`

```

    SgemmTransposePackB16x4Lasx.s

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `TransposePackB8x4BlockLasx`

```

        .macro TransposePackB8x4BlockLasx StoreOffset

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `transposed`

```

    4 columns of 8 rows from the source matrix are transposed to 8 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `transposes`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `two`

```
//
// Transpose the lower and upper halves of the 4 XR registers as two 4x4
// matrices and store the output to the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `upper`

```
//
// Load 4 columns from 8 rows of the source matrix into the lower and upper
// halves of 4 XR registers.
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `uses`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vld`

```
	add.d	$t6, $a1, $t0
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vldx`

```
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
	add.d	$t0, $a2, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vr0`

```
	add.d	$t6, $a1, $t0
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vr1`

```
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
	add.d	$t0, $a2, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vr2`

```
	add.d	$a1, $t6, $t0
	vld	$vr2, $t6, 0
	vldx	$vr3, $t6, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vr3`

```
	vld	$vr2, $t6, 0
	vldx	$vr3, $t6, $a2
	add.d	$t0, $a2, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vr4`

```

	vld	$vr4, $a1, 0
	xvpermi.q	$xr0, $xr4, 0x2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `vr5`

```
	xvpermi.q	$xr0, $xr4, 0x2
	vldx	$vr5, $a1, $a2
	xvpermi.q	$xr1, $xr5, 0x2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


## X

### `xr0`

```
	vld	$vr4, $a1, 0
	xvpermi.q	$xr0, $xr4, 0x2
	vldx	$vr5, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xr1`

```
	vldx	$vr5, $a1, $a2
	xvpermi.q	$xr1, $xr5, 0x2
	vld	$vr4, $t6, 0
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xr2`

```
	vld	$vr4, $t6, 0
	xvpermi.q	$xr2, $xr4, 0x2
	vldx	$vr5, $t6, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xr3`

```
	vldx	$vr5, $t6, $a2
	xvpermi.q	$xr3, $xr5, 0x2

```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xr4`

```
	vld	$vr4, $a1, 0
	xvpermi.q	$xr0, $xr4, 0x2
	vldx	$vr5, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xr5`

```
	vldx	$vr5, $a1, $a2
	xvpermi.q	$xr1, $xr5, 0x2
	vld	$vr4, $t6, 0
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xvilvh`

```
	xvilvl.w	$xr4, $xr1, $xr0
	xvilvh.w	$xr5, $xr1, $xr0
	xvilvl.w	$xr0, $xr3, $xr2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xvilvl`

```

	xvilvl.w	$xr4, $xr1, $xr0
	xvilvh.w	$xr5, $xr1, $xr0
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xvpermi`

```
	vld	$vr4, $a1, 0
	xvpermi.q	$xr0, $xr4, 0x2
	vldx	$vr5, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)

### `xvst`

```
	xvilvh.d	$xr3, $xr0, $xr4
	xvst	$xr2, $a0, \StoreOffset\()
	xvst	$xr3, $a0, 0x40+\StoreOffset\()
```

[↑ Back to docs](SgemmTransposePackB16x4Lasx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
