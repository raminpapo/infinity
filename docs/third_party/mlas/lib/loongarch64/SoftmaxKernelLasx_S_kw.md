# Keywords Index: SoftmaxKernelLasx.S

**Source:** `third_party/mlas/lib/loongarch64/SoftmaxKernelLasx.S`
**Total Keywords:** 136

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `addi`

```
        FUNCTION_ENTRY MlasReduceMaximumF32KernelLasx
	addi.d	$sp, $sp, -32

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `advance`

```
	xvfmax.s	$xr3, $xr3, $xr16
	addi.d	$a0, $a0, 32*4                # advance input by 32 elements
	ori	$t1, $zero, 32
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `and`

```

    Parameters (a3) - Supplies an array containing the negative maximum and
        logarithm values.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `array`

```

    Parameters (a2) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## B

### `beqz`

```
	xvreplgr2vr.w	$xr0, $t0
	beqz	$a1, .LReduceMaximum.ExitKernel
	ori	$t0, $zero, 8
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `bgeu`

```
	ori	$t1, $zero, 32
	bgeu	$a1, $t1, .LReduceMaximum.ProcessRemainingCountBy32
	xvfmax.s	$xr0, $xr0, $xr1
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `bltu`

```
	ori	$t0, $zero, 8
	bltu	$a1, $t0, .LReduceMaximum.ProcessRemainingCountBy1
	ori	$t1, $zero, 32
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `bnez`

```
	addi.d	$a1, $a1, -1
        bnez	$a1, .LReduceMaximum.ProcessRemainingCountBy1

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `broadcast`

```
	ori	$t2, $zero, 0x20
	xvreplgr2vr.w	$xr4, $t0       # broadcast negative minimum value
	xvreplgr2vr.w	$xr5, $t1     # broadcast log(SumExp)
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `buffer`

```
    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## C

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `containing`

```

    Parameters (a2) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## E

### `ExitKernel`

```
	xvreplgr2vr.w	$xr0, $t0
	beqz	$a1, .LReduceMaximum.ExitKernel
	ori	$t0, $zero, 8
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `element`

```

    N (a1) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `elements`

```

    N (a1) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasReduceMaximumF32KernelLasx
	addi.d	$sp, $sp, -32
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `f16`

```
.LComputeSoftmaxOutput.ProcessRemainingCountBy1:
    fld.s   $f16, $a0, 0
    fmul.s  $f0, $f4, $f16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `fadd`

```
	xvld	$xr16, $a0, 0
	xvfadd.s	$xr0, $xr4, $xr16
	xvld	$xr16, $a0, 0x20
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `final`

```

    This routine implements a vectorized kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `find`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `fld`

```
.LComputeSoftmaxOutput.ProcessRemainingCountBy1:
    fld.s   $f16, $a0, 0
    fmul.s  $f0, $f4, $f16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `fmul`

```
	xvld	$xr16, $a0, 0
	xvfmul.s	$xr0, $xr4, $xr16
	xvld	$xr16, $a0, 8*4
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `fst`

```
    fmul.s  $f0, $f4, $f16
    fst.s   $f0, $a0, 0
	addi.d	$a0, $a0, 4                      # advance output by 1 element
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `fsub`

```
	addi.d	$a0, $a0, 0x80                   # advance input by 32 elements
	xvfsub.s	$xr0, $xr0, $xr5         # do as two steps for numeric stability
	xv...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## G

### `global`

```

	la.global	$t0, MlasMinimumF32Value
	ld.w	$t0, $t0, 0
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## I

### `Input`

```

    Input (a0) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `implementation`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `input`

```

    Input (a0) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `instructions`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## L

### `LComputeLogSoftmaxOutput`

```
	xvreplgr2vr.w	$xr5, $t1     # broadcast log(SumExp)
        bltu	$a2, $t2, .LComputeLogSoftmaxOutput.ProcessRemainingCountBy8

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `LComputeSoftmaxOutput`

```
	ori	$t1, $zero, 0x20
	bltu	$a1, $t1, .LComputeSoftmaxOutput.ProcessRemainingCountBy8

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `LReduceMaximum`

```
	xvreplgr2vr.w	$xr0, $t0
	beqz	$a1, .LReduceMaximum.ExitKernel
	ori	$t0, $zero, 8
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Lasx`

```

    SoftmaxKernelLasx.s

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `log`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `logarithm`

```
    Parameters (a3) - Supplies an array containing the negative maximum and
        logarithm values.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelLasx`

```

        FUNCTION_ENTRY MlasComputeLogSoftmaxOutputF32KernelLasx

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `MlasComputeSoftmaxOutputF32KernelLasx`

```

        FUNCTION_ENTRY MlasComputeSoftmaxOutputF32KernelLasx

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `MlasMinimumF32Value`

```

	la.global	$t0, MlasMinimumF32Value
	ld.w	$t0, $t0, 0
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `MlasReduceMaximumF32KernelLasx`

```

        FUNCTION_ENTRY MlasReduceMaximumF32KernelLasx
	addi.d	$sp, $sp, -32
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `maximum`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `minimum`

```
	ori	$t2, $zero, 0x20
	xvreplgr2vr.w	$xr4, $t0       # broadcast negative minimum value
	xvreplgr2vr.w	$xr5, $t1     # broadcast log(SumExp)
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `negative`

```

    Parameters (a3) - Supplies an array containing the negative maximum and
        logarithm values.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `number`

```

    N (a1) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `numeric`

```
	addi.d	$a0, $a0, 0x80                   # advance input by 32 elements
	xvfsub.s	$xr0, $xr0, $xr5         # do as two steps for numeric stability
	xv...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## O

### `Output`

```

    Output (a0) - Supplies the output buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision softmax
    operation.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `ori`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `output`

```

    This routine implements a vectorized kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## P

### `Parameters`

```

    Parameters (a2) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `ProcessRemainingCountBy1`

```
	ori	$t0, $zero, 8
	bltu	$a1, $t0, .LReduceMaximum.ProcessRemainingCountBy1
	ori	$t1, $zero, 32
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `ProcessRemainingCountBy32`

```

.LReduceMaximum.ProcessRemainingCountBy32:
	xvld	$xr16, $a0, 0
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `ProcessRemainingCountBy8`

```
	ori	$t1, $zero, 32
	bltu	$a1, $t1, .LReduceMaximum.ProcessRemainingCountBy8
	xvreplgr2vr.w	$xr16, $zero
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `ProcessRemainingCountLessThan8`

```
	ori	$t1, $zero, 8
	bltu	$a1, $t1, .LReduceMaximum.ProcessRemainingCountLessThan8
	xvld	$xr16, $a0, 0
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `process`

```

    N (a1) - Supplies the number of elements to process.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `produce`

```

    This routine implements a vectorized kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Returns`

```

    Returns the maximum value of the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `routine`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## S

### `SoftmaxKernelLasx`

```

    SoftmaxKernelLasx.s

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `SumExp`

```
	xvreplgr2vr.w	$xr4, $t0       # broadcast negative minimum value
	xvreplgr2vr.w	$xr5, $t1     # broadcast log(SumExp)
        bltu	$a2, $t2, .LComput...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `Supplies`

```

    Input (a0) - Supplies the input buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `scale`

```

    Parameters (a2) - Supplies an array containing the scale value.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `softmax`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `stability`

```
	addi.d	$a0, $a0, 0x80                   # advance input by 32 elements
	xvfsub.s	$xr0, $xr0, $xr5         # do as two steps for numeric stability
	xv...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `steps`

```
	addi.d	$a0, $a0, 0x80                   # advance input by 32 elements
	xvfsub.s	$xr0, $xr0, $xr5         # do as two steps for numeric stability
	xv...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `supplied`

```
    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision softmax
    operation.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `two`

```
	addi.d	$a0, $a0, 0x80                   # advance input by 32 elements
	xvfsub.s	$xr0, $xr0, $xr5         # do as two steps for numeric stability
	xv...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `uses`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `value`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `values`

```
    Parameters (a3) - Supplies an array containing the negative maximum and
        logarithm values.

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vectorized`

```

    This routine implements a vectorized kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vfmax`

```
	xvld	$xr16, $a0, 0
	xvfmax.s	$xr0, $xr0, $xr16
	xvld	$xr16, $a0, 8*4
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vld`

```
.LReduceMaximum.ProcessRemainingCountBy32:
	xvld	$xr16, $a0, 0
	xvfmax.s	$xr0, $xr0, $xr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vr0`

```
	vld	$vr1, $sp, 0x10
	vld	$vr0, $sp, 0
	vfmax.s	$vr0, $vr0, $vr1
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vr1`

```
	xvst	$xr0, $sp, 0
	vld	$vr1, $sp, 0x10
	vld	$vr0, $sp, 0
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vr16`

```
.LReduceMaximum.ProcessRemainingCountBy1:
	vld	$vr16, $a0, 0
	vfmax.s	$vr0, $vr0, $vr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `vshuf4i`

```
	vfmax.s	$vr0, $vr0, $vr1
	vshuf4i.w	$vr1, $vr0, 0xee
	vfmax.s	$vr0, $vr0, $vr1
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## X

### `xr0`

```
	ld.w	$t0, $t0, 0
	xvreplgr2vr.w	$xr0, $t0
	beqz	$a1, .LReduceMaximum.ExitKernel
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr1`

```
	bltu	$a1, $t1, .LReduceMaximum.ProcessRemainingCountBy8
	xvreplgr2vr.w	$xr16, $zero
	xvor.v	$xr1, $xr0, $xr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr10`

```
	xvinsgr2vr.d	$xr9, $zero, 3
	xvinsgr2vr.d	$xr10, $zero, 2
	xvinsgr2vr.d	$xr10, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr11`

```
	xvinsgr2vr.d	$xr10, $zero, 3
	xvinsgr2vr.d	$xr11, $zero, 2
	xvinsgr2vr.d	$xr11, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr12`

```
	xvinsgr2vr.d	$xr11, $zero, 3
	xvinsgr2vr.d	$xr12, $zero, 2
	xvinsgr2vr.d	$xr12, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr13`

```
	xvinsgr2vr.d	$xr12, $zero, 3
	xvinsgr2vr.d	$xr13, $zero, 2
	xvinsgr2vr.d	$xr13, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr14`

```
	xvinsgr2vr.d	$xr13, $zero, 3
	xvinsgr2vr.d	$xr14, $zero, 2
	xvinsgr2vr.d	$xr14, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr15`

```
	xvinsgr2vr.d	$xr14, $zero, 3
	xvinsgr2vr.d	$xr15, $zero, 2
	xvinsgr2vr.d	$xr15, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr16`

```
	bltu	$a1, $t1, .LReduceMaximum.ProcessRemainingCountBy8
	xvreplgr2vr.w	$xr16, $zero
	xvor.v	$xr1, $xr0, $xr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr2`

```
	xvor.v	$xr1, $xr0, $xr16
	xvor.v	$xr2, $xr0, $xr16
	xvor.v	$xr3, $xr0, $xr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr3`

```
	xvor.v	$xr2, $xr0, $xr16
	xvor.v	$xr3, $xr0, $xr16

```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr4`

```
	xvinsgr2vr.d	$xr3, $zero, 3
	xvinsgr2vr.d	$xr4, $zero, 2
	xvinsgr2vr.d	$xr4, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr5`

```
	xvinsgr2vr.d	$xr4, $zero, 3
	xvinsgr2vr.d	$xr5, $zero, 2
	xvinsgr2vr.d	$xr5, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr6`

```
	xvinsgr2vr.d	$xr5, $zero, 3
	xvinsgr2vr.d	$xr6, $zero, 2
	xvinsgr2vr.d	$xr6, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr7`

```
	xvinsgr2vr.d	$xr6, $zero, 3
	xvinsgr2vr.d	$xr7, $zero, 2
	xvinsgr2vr.d	$xr7, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr8`

```
	xvinsgr2vr.d	$xr7, $zero, 3
	xvinsgr2vr.d	$xr8, $zero, 2
	xvinsgr2vr.d	$xr8, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xr9`

```
	xvinsgr2vr.d	$xr8, $zero, 3
	xvinsgr2vr.d	$xr9, $zero, 2
	xvinsgr2vr.d	$xr9, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvfadd`

```
	xvld	$xr16, $a0, 0
	xvfadd.s	$xr0, $xr4, $xr16
	xvld	$xr16, $a0, 0x20
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvfmax`

```
	xvld	$xr16, $a0, 0
	xvfmax.s	$xr0, $xr0, $xr16
	xvld	$xr16, $a0, 8*4
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvfmul`

```
	xvld	$xr16, $a0, 0
	xvfmul.s	$xr0, $xr4, $xr16
	xvld	$xr16, $a0, 8*4
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvfsub`

```
	addi.d	$a0, $a0, 0x80                   # advance input by 32 elements
	xvfsub.s	$xr0, $xr0, $xr5         # do as two steps for numeric stability
	xv...
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvinsgr2vr`

```
.LReduceMaximum.ExitKernel:
	xvinsgr2vr.d	$xr0, $zero, 2
	xvinsgr2vr.d	$xr0, $zero, 3
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvld`

```
.LReduceMaximum.ProcessRemainingCountBy32:
	xvld	$xr16, $a0, 0
	xvfmax.s	$xr0, $xr0, $xr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvor`

```
	xvreplgr2vr.w	$xr16, $zero
	xvor.v	$xr1, $xr0, $xr16
	xvor.v	$xr2, $xr0, $xr16
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvreplgr2vr`

```
	ld.w	$t0, $t0, 0
	xvreplgr2vr.w	$xr0, $t0
	beqz	$a1, .LReduceMaximum.ExitKernel
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)

### `xvst`

```
.LReduceMaximum.ProcessRemainingCountLessThan8:
	xvst	$xr0, $sp, 0
	vld	$vr1, $sp, 0x10
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


## Z

### `zero`

```
	beqz	$a1, .LReduceMaximum.ExitKernel
	ori	$t0, $zero, 8
	bltu	$a1, $t0, .LReduceMaximum.ProcessRemainingCountBy1
```

[↑ Back to docs](SoftmaxKernelLasx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
