# Keywords Index: SconvKernelLasx.S

**Source:** `third_party/mlas/lib/loongarch64/SconvKernelLasx.S`
**Total Keywords:** 196

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `above`

```
// Process the output blocks that include right padding plus any remaining output
// blocks from above.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `accumulated`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `accumulators`

```

    xr0-xr7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `activation`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `add`

```

    a3 - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `add_immed`

```

        add_immed $a4,\OutputCount\()*8*4    # advance output by N nchw8c blocks
	jr	$ra
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `addi`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `address`

```

    a3 - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `advance`

```
        ProcessOutputCountN Lasx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
	slli.d	$s0, $a5, 1              # advance input by 2 element...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `after`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `andi`

```

	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `any`

```
//
// Process the output blocks that do not include any padding.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SconvKernelLasxCommon.h"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## B

### `BiasFilter`

```
        SconvKernelFunction Nchw, 8, Lasx
        SconvKernelFunction Nchwc, 8, Lasx, BiasFilter
        SconvKernelDepthwiseFunction 8, Lasx
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `beqz`

```
	ld.d	$t0, $sp, OutputCountLeftPad_arg
	beqz	$t0, .L\KernelType\().\FilterCount\().ProcessOutputCount
    bl    MlasConv\KernelType\()FloatSingleLasxF...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `bgeu`

```
    li.d    $s0, 2
	bgeu	$t0, $s0, .L\KernelType\().\FilterCount\().ProcessNextOutputCountBy2

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `bias`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `bltu`

```
    li.d    $s0, 2
    bltu	$t0, $s0, .L\KernelType\().\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `buffer`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## C

### `ComputeBlock`

```

        .macro ComputeBlock KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `code`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `contents`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `convolution`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## D

### `Depthwise`

```

.ifeqs "\KernelType\()","Depthwise"
	xvld	$xr12, $a2, 0
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `DilationWidth`

```

    t7 - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `description`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## E

### `EmitIfCount2GE`

```
        EmitIfCountGE \FilterCount\(), 1, "xvld $xr12, $a2, \VectorOffset\()"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xvfmadd....
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `EmitIfCountGE`

```
	xvld	$xr12, $a2, 0
        EmitIfCountGE \OutputCount\(), 1, "xvld $xr8, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfmadd.s $xr0, $xr8, $xr...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ExitKernel`

```
	add.d	$t0, $t0, $s0
	beqz	$t0, .L\KernelType\().ExitKernel
        bl	MlasConv\KernelType\()FloatSingleLasxFilter\FilterCount\()
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `elements`

```
    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `else`

```

.else
        EmitIfCountGE \OutputCount\(), 1, "xvldrepl.w $xr13, $a3, \BroadcastOffset\()"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `end`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 2, "xvfmadd.s $xr7, $xr14, $xr12, $xr7"
.endif
.endif
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `endif`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 2, "xvfmadd.s $xr7, $xr14, $xr12, $xr7"
.endif
.endif
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `endr`

```
            PostProcessBlock \FilterCount\(), \OutputCount\()
        .endr
        .endr
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `executed`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `existing`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## F

### `FilterCount`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `FilterStride`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `FloatSingleLasxFilter`

```
	beqz	$t0, .L\KernelType\().\FilterCount\().ProcessOutputCount
    bl    MlasConv\KernelType\()FloatSingleLasxFilter\FilterCount\()

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `filter`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `function`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `fused`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## G

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `generates`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `globl`

```

        .globl  MlasConvPostProcessFloatLasxFilter\FilterCount\()Output\OutputCount\()
        .hidden MlasConvPostProcessFloatLasxFilter\FilterCount...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## H

### `has`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `hidden`

```
        .globl  MlasConvPostProcessFloatLasxFilter\FilterCount\()Output\OutputCount\()
        .hidden MlasConvPostProcessFloatLasxFilter\FilterCount\...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `InputStride`

```

    t5 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ifeqs`

```

.ifeqs "\KernelType\()","Depthwise"
	xvld	$xr12, $a2, 0
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `implementation`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SconvKernelLasxCommon.h"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `inner`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `input`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `instructions`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `irp`

```

        .irp    FilterCount, 1, 2, 3, 4
        .irp    OutputCount, 1, 2, 3
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## L

### `LPointwise`

```
        li.d    $s0, 2
        bltu	$t0, $s0, .LPointwise.\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `LPostProcessBlock`

```
	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
    ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Lasx`

```

    SconvKernelLasx.S

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `left`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `MlasConv`

```
	beqz	$t0, .L\KernelType\().\FilterCount\().ProcessOutputCount
    bl    MlasConv\KernelType\()FloatSingleLasxFilter\FilterCount\()

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `MlasConvPostProcessFloatFma3Filter`

```

        .globl  MlasConvPostProcessFloatFma3Filter\FilterCount\()Output\OutputCount\()
        .hidden MlasConvPostProcessFloatFma3Filter\FilterCount...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `MlasConvPostProcessFloatLasxFilter`

```

        .globl  MlasConvPostProcessFloatLasxFilter\FilterCount\()Output\OutputCount\()
        .hidden MlasConvPostProcessFloatLasxFilter\FilterCount...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SconvKernelLasxCommon.h"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Nchw`

```

        SconvKernelFunction Nchw, 8, Lasx
        SconvKernelFunction Nchwc, 8, Lasx, BiasFilter
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Nchwc`

```
        SconvKernelFunction Nchw, 8, Lasx
        SconvKernelFunction Nchwc, 8, Lasx, BiasFilter
        SconvKernelDepthwiseFunction 8, Lasx
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `nchw8c`

```

        add_immed $a4,\OutputCount\()*8*4    # advance output by N nchw8c blocks
	jr	$ra
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `not`

```
//
// Process the output blocks that do not include any padding.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `number`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## O

### `Output`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `OutputCount`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `OutputCountLeftPad_arg`

```

	ld.d	$t0, $sp, OutputCountLeftPad_arg
	beqz	$t0, .L\KernelType\().\FilterCount\().ProcessOutputCount
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `OutputCountRightPad_arg`

```
.L\KernelType\().\FilterCount\().ProcessOutputCountRightPadAndRemaining:
	ld.d	$s0, $sp, OutputCountRightPad_arg
	add.d	$t0, $t0, $s0
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `OutputCount_arg`

```
.L\KernelType\().\FilterCount\().ProcessOutputCount:
	ld.d	$t0, $sp, OutputCount_arg
    li.d    $s0, 2
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision convolution
    operation.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `output`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## P

### `PostProcessBlock`

```

        .macro PostProcessBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Process`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessFilterCountN`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessNextOutputCountBy2`

```

.L\KernelType\().\FilterCount\().ProcessNextOutputCountBy2:
        ProcessOutputCountN Lasx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessOutputCount`

```
	ld.d	$t0, $sp, OutputCountLeftPad_arg
	beqz	$t0, .L\KernelType\().\FilterCount\().ProcessOutputCount
    bl    MlasConv\KernelType\()FloatSingleLasxF...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessOutputCountN`

```
.L\KernelType\().\FilterCount\().ProcessNextOutputCountBy2:
        ProcessOutputCountN Lasx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
	...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessOutputCountRightPadAndRemaining`

```

.L\KernelType\().\FilterCount\().ProcessOutputCountRightPadAndRemaining:
	ld.d	$s0, $sp, OutputCountRightPad_arg
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessPointwiseFilterCountN`

```

        .macro ProcessPointwiseFilterCountN FilterCount
        li.d    $s0, 2
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessPointwiseOutputCountN`

```
.LPointwise.\FilterCount\().ProcessNextOutputCountBy2:
        ProcessPointwiseOutputCountN Lasx, 8, \FilterCount\(), 2
	slli.d	$s0, $a5, 1           ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `ProcessRemainingOutputCount`

```
    li.d    $s0, 2
    bltu	$t0, $s0, .L\KernelType\().\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `padding`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `parameter`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `plus`

```

    t7 - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `pointwise`

```
    This macro generates code to compute the convolution for a specified number
    of filter rows for a pointwise convolution.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## R

### `ReLU`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `remaining`

```
//
// Process the output blocks that include right padding plus any remaining output
// blocks from above.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `right`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## S

### `SconvKernelDepthwiseFunction`

```
        SconvKernelFunction Nchwc, 8, Lasx, BiasFilter
        SconvKernelDepthwiseFunction 8, Lasx
        SconvKernelPointwiseFunction Lasx, BiasFil...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SconvKernelFunction`

```

        SconvKernelFunction Nchw, 8, Lasx
        SconvKernelFunction Nchwc, 8, Lasx, BiasFilter
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SconvKernelLasx`

```

    SconvKernelLasx.S

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SconvKernelLasxCommon`

```
#include "asmmacro.h"
#include "SconvKernelLasxCommon.h"

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SconvKernelPointwiseFunction`

```
        SconvKernelDepthwiseFunction 8, Lasx
        SconvKernelPointwiseFunction Lasx, BiasFilter

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SkipAccumulateOutput`

```
	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
    ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SkipBiasAddition`

```
	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
.if \OutputC...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `SkipReluActivation`

```
	andi	$s0, $a2, MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
	xvxor.v...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `StrideWidth`

```

    a5 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Supplies`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `see`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `should`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `slli`

```
        ProcessOutputCountN Lasx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
	slli.d	$s0, $a5, 1              # advance input by 2 element...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `specified`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `stores`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `Test`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `that`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `then`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `uses`

```

    This implementation uses Lasx instructions.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## W

### `when`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `with`

```
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
//
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


## X

### `xr0`

```

    xr0-xr7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr1`

```
.ifeqs "\KernelType\()","Depthwise"
	xvld	$xr12, $a2, 0
        EmitIfCountGE \OutputCount\(), 1, "xvld $xr8, $a3, 0"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr10`

```
        EmitIfCountGE \FilterCount\(), 2, "xvfmadd.s $xr1, $xr9, $xr13, $xr1"
        EmitIfCountGE \FilterCount\(), 3, "xvld $xr10, $t7, \VectorOffse...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr11`

```
        EmitIfCountGE \FilterCount\(), 4, "add.d $s0, $t7, $a1"
        EmitIfCountGE \FilterCount\(), 4, "xvld $xr11, $s0, \VectorOffset\()"
        ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr12`

```
.ifeqs "\KernelType\()","Depthwise"
	xvld	$xr12, $a2, 0
        EmitIfCountGE \OutputCount\(), 1, "xvld $xr8, $a3, 0"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr13`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "xvldrepl.w $xr13, $a3, \BroadcastOffset\()"
        EmitIfCountGE \OutputCount\(), 2, "add.d $s0, $a3...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr14`

```
        EmitIfCountGE \OutputCount\(), 2, "add.d $s0, $a3, $a5"
        EmitIfCountGE \OutputCount\(), 2, "xvldrepl.w $xr14, $s0, \BroadcastOffset\()"...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr15`

```
        EmitIfCountGE \FilterCount\(), 3, "xvld $xr14, $a3, 0x40"
        EmitIfCountGE \FilterCount\(), 4, "xvld $xr15, $a3, 0x60"
        EmitIfCoun...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr16`

```
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr2`

```
        EmitIfCountGE \FilterCount\(), 3, "xvld $xr10, $t7, \VectorOffset\()"
        EmitIfCountGE \FilterCount\(), 3, "xvfmadd.s $xr2, $xr10, $xr13,...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr3`

```
        EmitIfCountGE \FilterCount\(), 4, "xvld $xr11, $s0, \VectorOffset\()"
        EmitIfCountGE \FilterCount\(), 4, "xvfmadd.s $xr3, $xr11, $xr13,...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr4`

```
        EmitIfCountGE \OutputCount\(), 2, "xvldx $xr9, $a3, $a5"
        EmitIfCountGE \OutputCount\(), 2, "xvfmadd.s $xr4, $xr9, $xr12, $xr4"

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr5`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "xvfmadd.s $xr1, $xr13, $xr12, $xr1"
        EmitIfCount2GE \FilterCount\(), 2, \Output...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr6`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "xvfmadd.s $xr2, $xr13, $xr12, $xr2"
        EmitIfCount2GE \FilterCount\(), 3, \Output...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr7`

```

    xr0-xr7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr8`

```
	xvld	$xr12, $a2, 0
        EmitIfCountGE \OutputCount\(), 1, "xvld $xr8, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfmadd.s $xr0, $xr8, $xr...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xr9`

```
        EmitIfCountGE \OutputCount\(), 1, "xvfmadd.s $xr0, $xr8, $xr12, $xr0"
        EmitIfCountGE \OutputCount\(), 2, "xvldx $xr9, $a3, $a5"
       ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvfadd`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xvld $xr16, $a4, 0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xv...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvfmadd`

```
        EmitIfCountGE \OutputCount\(), 1, "xvld $xr8, $a3, 0"
        EmitIfCountGE \OutputCount\(), 1, "xvfmadd.s $xr0, $xr8, $xr12, $xr0"
        Em...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvfmax`

```
	xvxor.v	$xr15, $xr15, $xr15
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xvfmax.s $xr0, $xr15, $xr0"
        EmitIfCount2GE \Filte...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvld`

```
.ifeqs "\KernelType\()","Depthwise"
	xvld	$xr12, $a2, 0
        EmitIfCountGE \OutputCount\(), 1, "xvld $xr8, $a3, 0"
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvldrepl`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "xvldrepl.w $xr13, $a3, \BroadcastOffset\()"
        EmitIfCountGE \OutputCount\(), 2, "add.d $s0, $a3...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvldx`

```
        EmitIfCountGE \OutputCount\(), 1, "xvfmadd.s $xr0, $xr8, $xr12, $xr0"
        EmitIfCountGE \OutputCount\(), 2, "xvldx $xr9, $a3, $a5"
       ...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvst`

```
//
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xvst $xr0, $a4, 0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 2, "...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvstx`

```

        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "xvstx $xr1, $a4, $t6"

```

[↑ Back to docs](SconvKernelLasx_S_docs.md)

### `xvxor`

```
        beqz	$s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
	xvxor.v	$xr15, $xr15, $xr15
        EmitIfCount2GE \FilterCou...
```

[↑ Back to docs](SconvKernelLasx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
