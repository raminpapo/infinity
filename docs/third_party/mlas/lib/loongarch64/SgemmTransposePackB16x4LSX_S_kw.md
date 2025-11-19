# Keywords Index: SgemmTransposePackB16x4LSX.S

**Source:** `third_party/mlas/lib/loongarch64/SgemmTransposePackB16x4LSX.S`
**Total Keywords:** 90

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `add`

```

    D (a0) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `addi`

```
        FUNCTION_ENTRY MlasSgemmTransposePackB16x4LSX
    addi.d  $sp, $sp, -64
    st.d    $s0, $sp, 0*8
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `address`

```

    D (a0) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `are`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## B

### `blocks`

```
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
	vxor.v	$vr7, $vr7, $vr7
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `bnez`

```
	addi.d	$a3, $a3, -1
	bnez	$a3, .LTransposeBlockLoop
    ld.d    $s0, $sp, 0*8
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `buffer`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `buffers`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `bytes`

```
    st.d    $s1, $sp, 1*8
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## C

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `columns`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `convert`

```
    st.d    $s1, $sp, 1*8
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `destination`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## E

### `elements`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4LSX
    addi.d  $sp, $sp, -64
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `for`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `four`

```
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
	vxor.v	$vr7, $vr7, $vr7
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `from`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## I

### `implementation`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `implements`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `instructions`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## L

### `LTransposeBlockLoop`

```
	vxor.v	$vr7, $vr7, $vr7
.LTransposeBlockLoop:
	slli.d	$s0, $a2, 1
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Lsx`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `ldb`

```

    ldb (a2) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `MlasSgemmTransposePackB16x4LSX`

```

        FUNCTION_ENTRY MlasSgemmTransposePackB16x4LSX
    addi.d  $sp, $sp, -64
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `matrix`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `module`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `multiply`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `number`

```

    ldb (a2) - Supplies the number of elements per row of the source matrix.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## O

### `operation`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `ori`

```
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
	vxor.v	$vr7, $vr7, $vr7
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## P

### `packed`

```
    This routine transposes elements from the source matrix to the destination
    packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `packing`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `per`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `precision`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `routine`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `routines`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `row`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `rows`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## S

### `SGEMM`

```
    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `SgemmTransposePackB16x4LSX`

```

    SgemmTransposePackB16x4LSX.s

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `Supplies`

```

    D (a0) - Supplies the address of the destination packed buffer.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `single`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `slli`

```
    st.d    $s1, $sp, 1*8
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `source`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `This`

```

    This module implements routines for packing buffers for the single precision
    matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `transpose`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `transposed`

```

    4 columns of 16 rows from the source matrix are transposed to 16 columns of 4
    rows in the destination packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `transposes`

```

    This routine transposes elements from the source matrix to the destination
    packed buffer.
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `uses`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vilvh`

```
	vilvl.w	$vr4, $vr1, $vr4
	vilvh.w	$vr0, $vr1, $vr0
	vor.v	$vr5, $vr2, $vr7
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vilvl`

```
	vor.v	$vr4, $vr0, $vr7
	vilvl.w	$vr4, $vr1, $vr4
	vilvh.w	$vr0, $vr1, $vr0
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vld`

```
	add.d	$s1, $a1, $s0
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vldx`

```
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
	vld	$vr2, $s1, 0
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vor`

```

	vor.v	$vr4, $vr0, $vr7
	vilvl.w	$vr4, $vr1, $vr4
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr0`

```
	add.d	$s1, $a1, $s0
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr1`

```
	vld	$vr0, $a1, 0
	vldx	$vr1, $a1, $a2
	vld	$vr2, $s1, 0
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr2`

```
	vldx	$vr1, $a1, $a2
	vld	$vr2, $s1, 0
	vldx	$vr3, $s1, $a2
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr3`

```
	vld	$vr2, $s1, 0
	vldx	$vr3, $s1, $a2

```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr4`

```

	vor.v	$vr4, $vr0, $vr7
	vilvl.w	$vr4, $vr1, $vr4
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr5`

```
	vilvh.w	$vr0, $vr1, $vr0
	vor.v	$vr5, $vr2, $vr7
	vilvl.w	$vr5, $vr3, $vr5
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vr7`

```
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
	vxor.v	$vr7, $vr7, $vr7
.LTransposeBlockLoop:
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vst`

```
	vilvh.d	$vr0, $vr2, $vr0
	vst	$vr1, $a0, 0
	vst	$vr4, $a0, 0x40
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)

### `vxor`

```
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
	vxor.v	$vr7, $vr7, $vr7
.LTransposeBlockLoop:
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


## Z

### `zero`

```
	slli.d	$a2, $a2, 2		# convert ldb to bytes
	ori	$a3, $zero, 4		# transpose four 4x4 blocks
	vxor.v	$vr7, $vr7, $vr7
```

[↑ Back to docs](SgemmTransposePackB16x4LSX_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
