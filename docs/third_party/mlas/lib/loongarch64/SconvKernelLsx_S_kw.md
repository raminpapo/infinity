# Keywords Index: SconvKernelLsx.S

**Source:** `third_party/mlas/lib/loongarch64/SconvKernelLsx.S`
**Total Keywords:** 182

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `accumulated`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `accumulators`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `activation`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `add`

```

    a3 - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `add_immed`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vstx $vr7, $t7, $s0"
        add_immed  $a4, \OutputCount\()*8*4    # advance output b...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `addi`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vfmadd.s $vr1, $vr9, $vr12, $vr1"
        EmitIfCountGE \FilterCount\(), 2, "addi.d   ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `address`

```

    a3 - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `advance`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vstx $vr7, $t7, $s0"
        add_immed  $a4, \OutputCount\()*8*4    # advance output b...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `after`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `andi`

```
.endif
        andi    $s0, $a2, MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        andi    $s0, $s0, 0xff
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SconvKernelLsxCommon.h"
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## B

### `BiasFilter`

```
        SconvKernelFunction Nchw, 8, LSX
        SconvKernelFunction Nchwc, 8, LSX, BiasFilter
        SconvKernelDepthwiseFunction 8, LSX
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `beqz`

```
        andi    $s0, $s0, 0xff
        beqz    $s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
        EmitIfCount2GE \Fi...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `bias`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `block`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `bnez`

```
        addi.d  $t0, $t0, -1
        bnez    $t0, .L\KernelType\().\FilterCount\().ProcessNextOutputCount
        .endm
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `buffer`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ComputeBlock`

```
--*/
        .macro ComputeBlock KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `clear`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `code`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `convolution`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## D

### `Depthwise`

```

.ifeqs "\KernelType\()","Depthwise"
        vld     $vr8, $a2, 0
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `DilationWidth`

```

    s8 - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `defined`

```
        .globl  MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
        .hidden MlasConvPostProcessFloat...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `description`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## E

### `EmitIfCount2GE`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxor.v $vr0,$vr0,$vr0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1,...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `EmitIfCountGE`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "ld.w $s0, $a3, \BroadcastOffset\()"
        EmitIfCountGE \OutputCount\(), 1, "vreplgr2vr.w $vr12, $s...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `elements`

```
    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `else`

```
        vfmadd.s $vr1, $vr9, $vr11, $vr1
.else
        EmitIfCountGE \OutputCount\(), 1, "ld.w $s0, $a3, \BroadcastOffset\()"
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `endif`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vfmadd.s $vr7, $vr9, $vr12, $vr7"
.endif
        .endm
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `endr`

```
            PostProcessBlock \FilterCount\(), \OutputCount\()
        .endr
        .endr
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `executed`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## F

### `FilterCount`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `FilterStride`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `filter`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `function`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `fused`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## G

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `generates`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `globl`

```

        .globl  MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## H

### `has`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `hidden`

```
#if !defined(__APPLE__)
        .hidden MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#endif
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `InputStride`

```

    s3 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ifeqs`

```

.ifeqs "\KernelType\()","Depthwise"
        vld     $vr8, $a2, 0
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `implementation`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SconvKernelLsxCommon.h"
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `inner`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `input`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `instructions`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `irp`

```

        .irp    FilterCount, 1, 2, 3, 4
        .irp    OutputCount, 1
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## L

### `LPointwise`

```
        .macro ProcessPointwiseFilterCountN FilterCount
.LPointwise.\FilterCount\().ProcessNextOutputCount:
        ProcessPointwiseOutputCountN Sse, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `LPostProcessBlock`

```
        andi    $s0, $s0, 0xff
        beqz    $s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
        EmitIfCount2GE \Fi...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `LSX`

```

        SconvKernelFunction Nchw, 8, LSX
        SconvKernelFunction Nchwc, 8, LSX, BiasFilter
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Lsx`

```

    SconvKernelLsx.S

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```
.endif
        andi    $s0, $a2, MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        andi    $s0, $s0, 0xff
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

        andi    $s0, $a2, MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        andi    $s0, $s0, 0xff
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

        andi        $s0, $a2, MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        andi        $s0, $s0, 0xff
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `MlasConvPostProcessFloatSseFilter`

```

        .globl  MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SconvKernelLsxCommon.h"
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `mul`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Nchw`

```

        SconvKernelFunction Nchw, 8, LSX
        SconvKernelFunction Nchwc, 8, LSX, BiasFilter
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Nchwc`

```
        SconvKernelFunction Nchw, 8, LSX
        SconvKernelFunction Nchwc, 8, LSX, BiasFilter
        SconvKernelDepthwiseFunction 8, LSX
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `nchw8c`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vstx $vr7, $t7, $s0"
        add_immed  $a4, \OutputCount\()*8*4    # advance output b...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `number`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## O

### `Output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `OutputCount`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `OutputCountLeftPad`

```
        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount
        ld.d    $s0, $sp, OutputCountLeftPad_arg   //OutputCountLeftPad
      ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `OutputCountLeftPad_arg`

```
        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount
        ld.d    $s0, $sp, OutputCountLeftPad_arg   //OutputCountLeftPad
      ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `OutputCountRightPad`

```
        add.d   $s0, $s0, $s1
        ld.d    $s1, $sp, OutputCountRightPad_arg   //OutputCountRightPad
        add.d   $t0, $s0, $s1
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `OutputCountRightPad_arg`

```
        add.d   $s0, $s0, $s1
        ld.d    $s1, $sp, OutputCountRightPad_arg   //OutputCountRightPad
        add.d   $t0, $s0, $s1
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `OutputCount_arg`

```
        ld.d    $s0, $sp, OutputCountLeftPad_arg   //OutputCountLeftPad
        ld.d    $s1, $sp, OutputCount_arg   //OutputCount
        add.d   $s0,...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision convolution
    operation.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## P

### `PostProcessBlock`

```

        .macro PostProcessBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ProcessFilterCountN`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount
        ld.d    $s0, $sp, OutputCountLeftPad_arg   //OutputCountLeftPad
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ProcessNextOutputCount`

```
        add.d   $t0, $s0, $s1
.L\KernelType\().\FilterCount\().ProcessNextOutputCount:
        ProcessOutputCountN Sse, \KernelFrame\(), \KernelType\(...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ProcessOutputCountN`

```
.L\KernelType\().\FilterCount\().ProcessNextOutputCount:
        ProcessOutputCountN Sse, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 1
     ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ProcessPointwiseFilterCountN`

```

        .macro ProcessPointwiseFilterCountN FilterCount
.LPointwise.\FilterCount\().ProcessNextOutputCount:
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `ProcessPointwiseOutputCountN`

```
.LPointwise.\FilterCount\().ProcessNextOutputCount:
        ProcessPointwiseOutputCountN Sse, 8, \FilterCount\(), 1
        add.d   $a0, $a0, $a5
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `parameter`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `plus`

```

    t6 - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `pointwise`

```
    This macro generates code to compute the convolution for a specified number
    of filter rows for a pointwise convolution.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## R

### `ReLU`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## S

### `SconvKernelDepthwiseFunction`

```
        SconvKernelFunction Nchwc, 8, LSX, BiasFilter
        SconvKernelDepthwiseFunction 8, LSX
        SconvKernelPointwiseFunction LSX, BiasFilter
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SconvKernelFunction`

```

        SconvKernelFunction Nchw, 8, LSX
        SconvKernelFunction Nchwc, 8, LSX, BiasFilter
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SconvKernelLsx`

```

    SconvKernelLsx.S

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SconvKernelLsxCommon`

```
#include "asmmacro.h"
#include "SconvKernelLsxCommon.h"

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SconvKernelPointwiseFunction`

```
        SconvKernelDepthwiseFunction 8, LSX
        SconvKernelPointwiseFunction LSX, BiasFilter

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SkipAccumulateOutput`

```
        andi    $s0, $s0, 0xff
        beqz    $s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
        EmitIfCount2GE \Fi...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SkipBiasAddition`

```
        andi    $s0, $s0, 0xff
        beqz    $s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
        EmitIfCount2GE \Filter...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `SkipReluActivation`

```
        andi        $s0, $s0, 0xff
        beqz        $s0, .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
        vxor.v   $vr...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Sse`

```
.L\KernelType\().\FilterCount\().ProcessNextOutputCount:
        ProcessOutputCountN Sse, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 1
     ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `StrideWidth`

```

    a5 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Supplies`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `see`

```

    a1 - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `should`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `specified`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `stores`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `Test`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `then`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `uses`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vfadd`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vldx    $vr15, $t7, $s0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vfmadd`

```
        vld     $vr11, $a3, 16
        vfmadd.s $vr0, $vr8, $vr10, $vr0
        vfmadd.s $vr1, $vr9, $vr11, $vr1
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vfmax`

```
        vxor.v   $vr15,$vr15, $vr15
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vfmax.s $vr0, $vr0, $vr15"
        EmitIfCount2GE ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vld`

```
.ifeqs "\KernelType\()","Depthwise"
        vld     $vr8, $a2, 0
        vld     $vr9, $a2, 16
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vldx`

```
        EmitIfCountGE \FilterCount\(), 2, "addi.d   $s0, $a1, +\VectorOffset\()"
        EmitIfCountGE \FilterCount\(), 2, "vldx  $vr8, $a2, $s0"
    ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr0`

```

    vr0-vr7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr1`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxor.v $vr0,$vr0,$vr0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr10`

```
        vld     $vr9, $a2, 16
        vld     $vr10, $a3, 0
        vld     $vr11, $a3, 16
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr11`

```
        vld     $vr10, $a3, 0
        vld     $vr11, $a3, 16
        vfmadd.s $vr0, $vr8, $vr10, $vr0
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr12`

```
        EmitIfCountGE \OutputCount\(), 1, "ld.w $s0, $a3, \BroadcastOffset\()"
        EmitIfCountGE \OutputCount\(), 1, "vreplgr2vr.w $vr12, $s0"
   ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr13`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vld $vr12, $t7, 0"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vld...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr14`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vld $vr13, $t7, 16"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vl...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr15`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "addi.d  $s0, $t6, 16"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr2`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxor.v $vr1,$vr1,$vr1"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr3`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "vxor.v $vr2,$vr2,$vr2"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr4`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "vxor.v $vr3,$vr3,$vr3"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr5`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vxor.v $vr4,$vr4,$vr4"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr6`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vxor.v $vr5,$vr5,$vr5"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr7`

```

    vr0-vr7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr8`

```
.ifeqs "\KernelType\()","Depthwise"
        vld     $vr8, $a2, 0
        vld     $vr9, $a2, 16
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vr9`

```
        vld     $vr8, $a2, 0
        vld     $vr9, $a2, 16
        vld     $vr10, $a3, 0
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vreplgr2vr`

```
        EmitIfCountGE \OutputCount\(), 1, "ld.w $s0, $a3, \BroadcastOffset\()"
        EmitIfCountGE \OutputCount\(), 1, "vreplgr2vr.w $vr12, $s0"
   ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vst`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vst $vr0, $a4,0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vst ...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vstx`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vst $vr1, $a4, 16"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "vst...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `vxor`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxor.v $vr0,$vr0,$vr0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1,...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


## W

### `when`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)

### `with`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelLsx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
