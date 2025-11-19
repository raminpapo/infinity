# Keywords Index: SpoolKernelLasx.S

**Source:** `third_party/mlas/lib/loongarch64/SpoolKernelLasx.S`
**Total Keywords:** 141

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `ActualKernelSize`

```

    a5 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `AverageExcludePad`

```
	xvxor.v	$xr5, $xr5, $xr5
.ifeqs "\PoolingType\()","AverageExcludePad"
	move	$t6, $a6
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `AverageIncludePad`

```
        PoolingType=AverageExcludePad, else the actual kernel size, if
        PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `accessed`

```

    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `across`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `actual`

```
    xr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
        Poo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `add_immed`

```
        EmitIfCountGE \OutputCount\(), 3, "xvst $xr2, $a2, 0x40"
        add_immed $a2,\OutputCount\()*8*4   # advance output by N nchw8c blocks

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `addi`

```
.if \OutputCount\() == 1
	addi.d	$a1, $a1, 1                  # increment valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `address`

```

    a3 - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `advance`

```
        EmitIfCountGE \OutputCount\(), 3, "xvst $xr2, $a2, 0x40"
        add_immed $a2,\OutputCount\()*8*4   # advance output by N nchw8c blocks

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `and`

```
    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `appropriate`

```
    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `are`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SpoolKernelLasxCommon.h"
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## B

### `block`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `broadcasted`

```

    xr5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `buffer`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `ComputeBlock`

```

    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `cases`

```
// blocks. OutputCount=1 generates code to count the number of blocks accessed by
// ComputeBlock. Other cases use the kernel size computed by Initial...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `clear`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `cleared`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `code`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `computed`

```

    xr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `containing`

```

    xr5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `count`

```
.if \OutputCount\() == 1
	xor	$a1, $a1, $a1                # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `counter`

```
.if \OutputCount\() == 1
	xor	$a1, $a1, $a1                # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `description`

```

    a5 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `divide`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## E

### `EmitIfCountGE`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "xvor.v $xr0, $xr5, $xr5"
        EmitIfCountGE \OutputCount\(), 2, "xvor...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `else`

```
	xvreplgr2vr.w	$xr5, $s0
.else
	xvxor.v	$xr5, $xr5, $xr5
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `end`

```
    xvreplgr2vr.w   $xr5, $a5
.endif
    xvffint.s.w  $xr5, $xr5
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `endif`

```
    xvreplgr2vr.w   $xr5, $a5
.endif
    xvffint.s.w  $xr5, $xr5
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## F

### `For`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `float`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `function`

```

    a5 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## G

### `Generate`

```
//
// Generate the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `generates`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `InitializeKernel`

```

        .macro InitializeKernel PoolingType

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `ifeqs`

```

.ifeqs "\PoolingType\()","Maximum"
	li.w	$s0, 0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `implementation`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SpoolKernelLasxCommon.h"
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `increment`

```
.if \OutputCount\() == 1
	addi.d	$a1, $a1, 1                  # increment valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `initialize`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `input`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `instructions`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `intermediates`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## L

### `Lasx`

```

    SpoolKernelLasx.s

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Maximum`

```

.ifeqs "\PoolingType\()","Maximum"
	li.w	$s0, 0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SpoolKernelLasxCommon.h"
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `minimum`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `move`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
	move	$t6, $a6
	mul.d	$t6, $t6, $a7
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `mul`

```
	move	$t6, $a6
	mul.d	$t6, $t6, $a7
    xvreplgr2vr.w   $xr5, $t6
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `nchw8c`

```
        EmitIfCountGE \OutputCount\(), 3, "xvst $xr2, $a2, 0x40"
        add_immed $a2,\OutputCount\()*8*4   # advance output by N nchw8c blocks

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `non`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `number`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## O

### `Other`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Otherwise`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `OutputCount`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision pooling
    operation.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## P

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `PostProcessBlock`

```

        .macro PostProcessBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `padding`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `parameter`

```

    a5 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `pooling`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `process`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## R

### `registers`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `reset`

```
.if \OutputCount\() == 1
	xor	$a1, $a1, $a1                # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## S

### `SpoolKernelFunction`

```

        SpoolKernelFunction Maximum, Lasx
        SpoolKernelFunction AverageExcludePad, Lasx
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `SpoolKernelLasx`

```

    SpoolKernelLasx.s

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `SpoolKernelLasxCommon`

```
#include "asmmacro.h"
#include "SpoolKernelLasxCommon.h"

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `StrideWidth`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `sample`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `see`

```

    a5 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `set`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `size`

```

    xr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `slli`

```
        EmitIfCountGE \OutputCount\(), 2, "xvfmax.s	$xr1, $xr1, $xr16"
        EmitIfCountGE \OutputCount\(), 3, "slli.d	$s0, $a4, 1"
        EmitIfCo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `store`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `sum`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `type`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `update`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `use`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `used`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `uses`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## V

### `valid`

```
.if \OutputCount\() == 1
	xor	$a1, $a1, $a1                # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `value`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `vector`

```

    xr5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## X

### `xor`

```
.else
	xvxor.v	$xr5, $xr5, $xr5
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xr0`

```

    xr0-xr2 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xr1`

```
        EmitIfCountGE \OutputCount\(), 1, "xvor.v $xr0, $xr5, $xr5"
        EmitIfCountGE \OutputCount\(), 2, "xvor.v $xr1, $xr5, $xr5"
        EmitIf...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xr16`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "xvld	$xr16, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfmax.s	...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xr2`

```

    xr0-xr2 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xr4`

```
.if \OutputCount\() == 1
	xvxor.v	$xr4, $xr4, $xr4
	xvreplgr2vr.w	$xr4, $a1
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xr5`

```
	li.w	$s0, 0xFF7FFFFF
	xvreplgr2vr.w	$xr5, $s0
.else
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvfadd`

```
        EmitIfCountGE \OutputCount\(), 1, "xvld	$xr16, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfadd.s	$xr0, $xr0, $xr16"
        EmitIfCo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvfdiv`

```
    xvffint.s.w  $xr4, $xr4
	xvfdiv.s	$xr0, $xr0, $xr4
.else
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvffint`

```
.endif
    xvffint.s.w  $xr5, $xr5
.endif
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvfmax`

```
        EmitIfCountGE \OutputCount\(), 1, "xvld	$xr16, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfmax.s	$xr0, $xr0, $xr16"
        EmitIfCo...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvld`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "xvld	$xr16, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfmax.s	...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvldx`

```
        EmitIfCountGE \OutputCount\(), 1, "xvfmax.s	$xr0, $xr0, $xr16"
        EmitIfCountGE \OutputCount\(), 2, "xvldx	$xr16, $a3, $a4"
        EmitI...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvor`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "xvor.v $xr0, $xr5, $xr5"
        EmitIfCountGE \OutputCount\(), 2, "xvor...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvreplgr2vr`

```
	li.w	$s0, 0xFF7FFFFF
	xvreplgr2vr.w	$xr5, $s0
.else
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvst`

```

        EmitIfCountGE \OutputCount\(), 1, "xvst $xr0, $a2, 0"
        EmitIfCountGE \OutputCount\(), 2, "xvst $xr1, $a2, 0x20"
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)

### `xvxor`

```
.else
	xvxor.v	$xr5, $xr5, $xr5
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


## Z

### `zero`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLasx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
