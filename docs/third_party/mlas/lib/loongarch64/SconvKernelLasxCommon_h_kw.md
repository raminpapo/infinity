# Keywords Index: SconvKernelLasxCommon.h

**Source:** `third_party/mlas/lib/loongarch64/SconvKernelLasxCommon.h`
**Total Keywords:** 322

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `accounted`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `accumulators`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `add`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `addi`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `additional`

```

    Flags (sp + 0x50)- Supplies additional flags controlling the convolution operation,
        especially post calculation options.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `address`

```

    a0 - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `advance`

```
.L\KernelType\().\FilterCount\().\OutputCount\().SkipOverPadding:
        # advance input by dilation width
	add.d	$a3, $a3, $t8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `after`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `allowed`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `any`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `apply`

```

    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `are`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `associated`

```
    OutputStride (sp + 0)- Supplies the length in bytes to advance the output buffer
        to the next output address associated with the next set o...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `assume`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## B

### `Bias`

```
#define OutputCountRightPad_arg         14*8
#define Bias_arg                        15*8
#define Flags_arg                       16*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `BiasFilter`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Bias_arg`

```
#define OutputCountRightPad_arg         14*8
#define Bias_arg                        15*8
#define Flags_arg                       16*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `BlockSize`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `band`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `base`

```
	ld.d	$s0, $sp, DilatedInputWidth_arg
        # advance input base to next row
	sub.d	$t3, $t3, $s0
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `beq`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        beqz	$t1, .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `beqz`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        beqz	$t1, .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `bgeu`

```
        # (Input - InputBase) >= InputWidth?
        bgeu	$t7, $t4, .L\KernelType\().\FilterCount\().\OutputCount\().SkipOverPadding
.endif
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `bias`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `biased`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `blank`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `block`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `blocked`

```

    StrideWidth (a3) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `blocks`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `bltu`

```
	beq	$t1, $s0, .L\KernelType\().ProcessFilterCount3
	bltu	$t1, $s0, .L\KernelType\().ProcessFilterCountLessThan3
        ProcessFilterCountN LSconvKer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `bnez`

```
	addi.d	$t6, $t6, -1
        bnez	$t6, .L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextColumn
	add.d	$a3, $a3, $t5                # advanc...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `bounds`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `buffer`

```

    a0 - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `but`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `byte`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `bytes`

```

    StrideWidth (a3) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## C

### `ClearBlock`

```
.endif
        ClearBlock \FilterCount\(), \OutputCount\()
        beqz	$t1, .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ComputeBlock`

```
        .irp Index, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
            ComputeBlock \KernelType\(), \FilterCount\(), \OutputCount\(), \I...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `calculation`

```
    Flags (sp + 0x50)- Supplies additional flags controlling the convolution operation,
        especially post calculation options.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `case`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `channel`

```
    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `channels`

```
    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `clear`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `code`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `controlling`

```

    Flags (sp + 0x50)- Supplies additional flags controlling the convolution operation,
        especially post calculation options.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `convolution`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `convolutions`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `count`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `counts`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `current`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## D

### `Depthwise`

```
    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `DilatedInputWidth`

```
#define InputWidth_arg                  10*8
#define DilatedInputWidth_arg           11*8
#define OutputCountLeftPad_arg          12*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `DilatedInputWidth_arg`

```
#define InputWidth_arg                  10*8
#define DilatedInputWidth_arg           11*8
#define OutputCountLeftPad_arg          12*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `DilationWidth`

```

    s8 - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `decrement`

```
.endif
	addi.d	$t1, $t1, -1                 # decrement rows remaining
        bnez	$t1, .L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextR...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `define`

```

#define SP_SIZE 32*8

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `depthwise`

```
    This macro generates code for the inner convolution kernel for the special
    case of a depthwise separable convolution.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `description`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `dilation`

```
.L\KernelType\().\FilterCount\().\OutputCount\().SkipOverPadding:
        # advance input by dilation width
	add.d	$a3, $a3, $t8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `dimension`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `dimensions`

```
    This macro generates code for the inner convolution kernel for the special
    case where the kernel dimensions are 1.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `does`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## E

### `EmitIfCount2GE`

```
        .macro ClearBlock FilterCount, OutputCount
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xvxor.v $xr0, $xr0, $xr0"
        E...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ExitKernel`

```
        ProcessFilterCountN LSconvKernelFrame, \KernelType\(), 4
        b     .L\KernelType\().ExitKernel

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `edge`

```
    OutputCountLeftPad (sp + 0x30)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `element`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `elements`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `else`

```
	move	$a2, $a1
.else
	ld.d	$a2, $sp, Filter_save_offset
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `endif`

```
	ld.d	$a2, $sp, Filter_save_offset
.endif
	ld.d	$t1, $sp, KernelHeight_arg
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `endr`

```
            ComputeBlock \KernelType\(), \FilterCount\(), \OutputCount\(), \Index\()*16*4, \Index\()*4
        .endr
.else
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `especially`

```
    Flags (sp + 0x50)- Supplies additional flags controlling the convolution operation,
        especially post calculation options.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasConv\KernelType\()FloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Filter`

```
#define InputChannels_arg               17*8
#define Filter_save_offset 18*8

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Filter1`

```

MlasConvDepthwiseFloatSingle\Isa\()Filter1:
    st.d	$ra, $sp, 20*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Filter1_loop`

```
    st.d	$ra, $sp, 20*8
MlasConvDepthwiseFloatSingle\Isa\()Filter1_loop:
        ProcessOutputCountN \Isa\(), LSconvKernelDepthwiseSingleFrame, Depthw...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `FilterCount`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `FilterStride`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Filter_save_offset`

```
#define InputChannels_arg               17*8
#define Filter_save_offset 18*8

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Flags`

```
#define Bias_arg                        15*8
#define Flags_arg                       16*8
#define InputChannels_arg               17*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Flags_arg`

```
#define Bias_arg                        15*8
#define Flags_arg                       16*8
#define InputChannels_arg               17*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `FloatKernel`

```

        FUNCTION_ENTRY MlasConv\KernelType\()FloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `FloatSingle`

```

MlasConv\KernelType\()FloatSingle\Isa\()Filter\FilterCount\():
    st.d	$ra, $sp, 19*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `filter`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `filters`

```

    FilterCount (a5) - Supplies the number of filters to process in this
        iteration.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `flags`

```

    Flags (sp + 0x50)- Supplies additional flags controlling the convolution operation,
        especially post calculation options.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `following`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `form`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `function`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## G

### `Generate`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `generates`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `group`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `grouped`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## H

### `Handle`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        beqz	$t1, .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `HandlePostProcessing`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        beqz	$t1, .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `handle`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `handling`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `have`

```

    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage i...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `height`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `helpers`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Index`

```
.if \BlockSize\() == 16
        .irp Index, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
            ComputeBlock \KernelType\(), \FilterCount...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Input`

```
#define KernelWidth_arg                 8*8
#define InputBase_arg                   9*8
#define InputWidth_arg                  10*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputBase`

```
#define KernelWidth_arg                 8*8
#define InputBase_arg                   9*8
#define InputWidth_arg                  10*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputBase_arg`

```
#define KernelWidth_arg                 8*8
#define InputBase_arg                   9*8
#define InputWidth_arg                  10*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputChannels`

```
#define Flags_arg                       16*8
#define InputChannels_arg               17*8
#define Filter_save_offset 18*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputChannels_arg`

```
#define Flags_arg                       16*8
#define InputChannels_arg               17*8
#define Filter_save_offset 18*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputStride`

```

    t5 - Supplies the InputStride parameter (see function description).
--*/
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputWidth`

```
#define InputBase_arg                   9*8
#define InputWidth_arg                  10*8
#define DilatedInputWidth_arg           11*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `InputWidth_arg`

```
#define InputBase_arg                   9*8
#define InputWidth_arg                  10*8
#define DilatedInputWidth_arg           11*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ifeqs`

```
	move	$a3, $a0
.ifeqs "\KernelType\()","Depthwise"
	move	$a2, $a1
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ifnes`

```
.L\KernelType\().ExitKernel:
.ifnes "\Isa\()","LSX"
	xvinsgr2vr.d	$xr0, $zero, 2
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `implementation`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `include`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `including`

```
    DilatedInputWidth (sp + 0x28)- Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `inner`

```

    This macro generates code for the inner convolution kernel.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `input`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `instruction`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `involving`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `irp`

```
.if \BlockSize\() == 16
        .irp Index, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
            ComputeBlock \KernelType\(), \FilterCount...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `iteration`

```
    FilterCount (a5) - Supplies the number of filters to process in this
        iteration.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## J

### `jirl`

```
	addi.d	$sp, $sp, SP_SIZE
	jirl	$zero, $ra, 0

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `KernelHeight`

```
#define OutputStride_arg                6*8
#define KernelHeight_arg                7*8
#define KernelWidth_arg                 8*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `KernelHeight_arg`

```
#define OutputStride_arg                6*8
#define KernelHeight_arg                7*8
#define KernelWidth_arg                 8*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `KernelWidth`

```
#define KernelHeight_arg                7*8
#define KernelWidth_arg                 8*8
#define InputBase_arg                   9*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `KernelWidth_arg`

```
#define KernelHeight_arg                7*8
#define KernelWidth_arg                 8*8
#define InputBase_arg                   9*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `kernels`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## L

### `LDepthwise`

```

.LDepthwise.ExitKernel:
.ifnes "\Isa\()","LSX"
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `LPointwise`

```

.LPointwise.\FilterCount\().\OutputCount\().ProcessNextInputBlock:
.if \OutputCount\() > 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `LSX`

```
.L\KernelType\().ExitKernel:
.ifnes "\Isa\()","LSX"
	xvinsgr2vr.d	$xr0, $zero, 2
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame`

```

        ProcessFilterCountN LSconvKernelDepthwiseFrame, Depthwise, 1

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame`

```
MlasConvDepthwiseFloatSingle\Isa\()Filter1_loop:
        ProcessOutputCountN \Isa\(), LSconvKernelDepthwiseSingleFrame, Depthwise, \BlockSize\(), 1, 1...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `LSconvKernelFrame`

```
	bltu	$t1, $s0, .L\KernelType\().ProcessFilterCountLessThan3
        ProcessFilterCountN LSconvKernelFrame, \KernelType\(), 4
        b     .L\KernelT...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `LSconvKernelSingleFrame`

```
loopMlasConv\KernelType\()FloatSingle\Isa\()Filter\FilterCount\():
        ProcessOutputCountN \Isa\(), LSconvKernelSingleFrame, \KernelType\(), \Bloc...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Lasx`

```

    SconvKernelLasxCommon.h

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `left`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `length`

```

    StrideWidth (a3) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `less`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```
#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
#define MLAS_CONV_KERNEL...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION`

```
#define MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       0x00000004
#define MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION      0x00000008

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
#define MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       0x00000004
#define MLAS_CONV_KERNEL...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MlasConv`

```
	ld.d	$a3, $sp, Bias_arg
        bl    MlasConvPostProcessFloat\Isa\()Filter\FilterCount\()Output\OutputCount\()

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MlasConvDepthwiseFloatKernel`

```

        FUNCTION_ENTRY MlasConvDepthwiseFloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MlasConvDepthwiseFloatSingle`

```

MlasConvDepthwiseFloatSingle\Isa\()Filter1:
    st.d	$ra, $sp, 20*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MlasConvPointwiseFloatKernel`

```

        FUNCTION_ENTRY MlasConvPointwiseFloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `MlasConvPostProcessFloat`

```
	ld.d	$a3, $sp, Bias_arg
        bl    MlasConvPostProcessFloat\Isa\()Filter\FilterCount\()Output\OutputCount\()

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `matches`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `matrix`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `may`

```

    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `middle`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `models`

```
    implementation, no input padding is allowed, which matches typical usage in
    models.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `more`

```
    OutputCountLeftPad (sp + 0x30)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `move`

```

	move	$a3, $a0
.ifeqs "\KernelType\()","Depthwise"
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Nchwc`

```
.endif
.ifeqs "\KernelType\()","Nchwc"
.if \BlockSize\() == 16
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `next`

```
        bnez	$t6, .L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextColumn
	add.d	$a3, $a3, $t5                # advance input to next row
....
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `non`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `not`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `number`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## O

### `OIhw8i8o`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Output`

```

#define OutputStride_arg                6*8
#define KernelHeight_arg                7*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputCount`

```
#define DilatedInputWidth_arg           11*8
#define OutputCountLeftPad_arg          12*8
#define OutputCount_arg                 13*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputCountLeftPad`

```
#define DilatedInputWidth_arg           11*8
#define OutputCountLeftPad_arg          12*8
#define OutputCount_arg                 13*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputCountLeftPad_arg`

```
#define DilatedInputWidth_arg           11*8
#define OutputCountLeftPad_arg          12*8
#define OutputCount_arg                 13*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputCountRightPad`

```
#define OutputCount_arg                 13*8
#define OutputCountRightPad_arg         14*8
#define Bias_arg                        15*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputCountRightPad_arg`

```
#define OutputCount_arg                 13*8
#define OutputCountRightPad_arg         14*8
#define Bias_arg                        15*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputCount_arg`

```
#define OutputCountLeftPad_arg          12*8
#define OutputCount_arg                 13*8
#define OutputCountRightPad_arg         14*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputStride`

```

#define OutputStride_arg                6*8
#define KernelHeight_arg                7*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `OutputStride_arg`

```

#define OutputStride_arg                6*8
#define KernelHeight_arg                7*8
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `offsets`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `one`

```
    OutputCountLeftPad (sp + 0x30)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `options`

```
    Flags (sp + 0x50)- Supplies additional flags controlling the convolution operation,
        especially post calculation options.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `order`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ori`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `original`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `other`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `out`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `outer`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `output`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## P

### `Pointwise`

```

        .macro ProcessPointwiseOutputCountN Isa, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Process`

```
--*/
        .macro ProcessOutputCountN Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessFilterCount1`

```
	ori	$s0, $zero, 2
	bltu	$t1, $s0, .L\KernelType\().ProcessFilterCount1
        ProcessFilterCountN LSconvKernelFrame, \KernelType\(), 2
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessFilterCount3`

```
	ori	$s0, $zero, 3
	beq	$t1, $s0, .L\KernelType\().ProcessFilterCount3
	bltu	$t1, $s0, .L\KernelType\().ProcessFilterCountLessThan3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessFilterCountLessThan3`

```
	beq	$t1, $s0, .L\KernelType\().ProcessFilterCount3
	bltu	$t1, $s0, .L\KernelType\().ProcessFilterCountLessThan3
        ProcessFilterCountN LSconvKer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessFilterCountN`

```
	bltu	$t1, $s0, .L\KernelType\().ProcessFilterCountLessThan3
        ProcessFilterCountN LSconvKernelFrame, \KernelType\(), 4
        b     .L\KernelT...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessNextColumn`

```

.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextColumn:
.if \OutputCount\() == 1
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessNextInputBlock`

```

.LPointwise.\FilterCount\().\OutputCount\().ProcessNextInputBlock:
.if \OutputCount\() > 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessNextRow`

```

.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
	move	$t6, $t2                    # reload kernel width remaining
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessOutputCountN`

```
--*/
        .macro ProcessOutputCountN Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessPointwiseFilterCountN`

```
	bltu	$t1, $s0, .LPointwise.ProcessFilterCountLessThan3
        ProcessPointwiseFilterCountN 4
        b     .LPointwise.ExitKernel
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `ProcessPointwiseOutputCountN`

```

        .macro ProcessPointwiseOutputCountN Isa, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `padding`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `parameter`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `per`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `plus`

```
	add.d	$s0, $s0, $a5
	add.d	$t4, $a3, $s0                # compute input plus 3 blocks
.endif
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `point`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `pointwise`

```
    blocks and a vector of filter blocks to produce a matrix of output blocks
    for a pointwise convolution.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `post`

```
//
// Handle post processing of the output block.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `processing`

```
//
// Handle post processing of the output block.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `produce`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `reduce`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `region`

```
        current input buffer address in bounds and not in the left or right
        width padding region.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `relative`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `reload`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
	move	$t6, $t2                    # reload kernel width remaining

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `remaining`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
	move	$t6, $t2                    # reload kernel width remaining

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `removing`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `right`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `row`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## S

### `SP_SIZE`

```

#define SP_SIZE 32*8

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `SconvKernelDepthwiseFunction`

```

        .macro SconvKernelDepthwiseFunction BlockSize, Isa

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `SconvKernelFunction`

```

        .macro SconvKernelFunction KernelType, BlockSize, Isa, BiasFilter

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `SconvKernelLasxCommon`

```

    SconvKernelLasxCommon.h

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `SconvKernelPointwiseFunction`

```

        .macro SconvKernelPointwiseFunction Isa, BiasFilter

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `SkipOverPadding`

```
        # (Input - InputBase) >= InputWidth?
        bgeu	$t7, $t4, .L\KernelType\().\FilterCount\().\OutputCount\().SkipOverPadding
.endif
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `StrideWidth`

```

    a5 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `Supplies`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `same`

```
    InputStride (a6) - Supplies the length in bytes to advance the input buffer to
        the next input channel of the same input row.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `see`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `separable`

```
    This macro generates code for the inner convolution kernel for the special
    case of a depthwise separable convolution.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `set`

```
#define InputChannels_arg               17*8
#define Filter_save_offset 18*8

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `should`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `similar`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `simplify`

```

    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage i...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `size`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `slli`

```
.if \OutputCount\() > 3
	slli.d	$s0, $a5, 1
	add.d	$s0, $s0, $a5
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `special`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `specified`

```
//
// Process the specified number of filter rows.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `stride`

```

    StrideWidth (a3) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `sub`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $zero, $t3
.endif
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `The`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `This`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the Lasx kernels.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `than`

```
    KernelHeight (sp + 8)- Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing ...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `that`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `these`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `this`

```

    FilterCount (a5) - Supplies the number of filters to process in this
        iteration.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `typical`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `usage`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `used`

```
        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This parameter...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `valid`

```

    InputBase (sp + 0x18)- Supplies the address of the valid input buffer.

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `validate`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `value`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `vector`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## W

### `when`

```

    a1 - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffer...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `where`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `which`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `width`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
	move	$t6, $t2                    # reload kernel width remaining

```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `with`

```
    OutputStride (sp + 0)- Supplies the length in bytes to advance the output buffer
        to the next output address associated with the next set o...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## X

### `xr0`

```
.ifnes "\Isa\()","LSX"
	xvinsgr2vr.d	$xr0, $zero, 2
	xvinsgr2vr.d	$xr0, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr1`

```
	xvinsgr2vr.d	$xr0, $zero, 3
	xvinsgr2vr.d	$xr1, $zero, 2
	xvinsgr2vr.d	$xr1, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr10`

```
	xvinsgr2vr.d	$xr9, $zero, 3
	xvinsgr2vr.d	$xr10, $zero, 2
	xvinsgr2vr.d	$xr10, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr11`

```
	xvinsgr2vr.d	$xr10, $zero, 3
	xvinsgr2vr.d	$xr11, $zero, 2
	xvinsgr2vr.d	$xr11, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr12`

```
	xvinsgr2vr.d	$xr11, $zero, 3
	xvinsgr2vr.d	$xr12, $zero, 2
	xvinsgr2vr.d	$xr12, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr13`

```
	xvinsgr2vr.d	$xr12, $zero, 3
	xvinsgr2vr.d	$xr13, $zero, 2
	xvinsgr2vr.d	$xr13, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr14`

```
	xvinsgr2vr.d	$xr13, $zero, 3
	xvinsgr2vr.d	$xr14, $zero, 2
	xvinsgr2vr.d	$xr14, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr15`

```
	xvinsgr2vr.d	$xr14, $zero, 3
	xvinsgr2vr.d	$xr15, $zero, 2
	xvinsgr2vr.d	$xr15, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr2`

```
	xvinsgr2vr.d	$xr1, $zero, 3
	xvinsgr2vr.d	$xr2, $zero, 2
	xvinsgr2vr.d	$xr2, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr3`

```
	xvinsgr2vr.d	$xr2, $zero, 3
	xvinsgr2vr.d	$xr3, $zero, 2
	xvinsgr2vr.d	$xr3, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr4`

```
	xvinsgr2vr.d	$xr3, $zero, 3
	xvinsgr2vr.d	$xr4, $zero, 2
	xvinsgr2vr.d	$xr4, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr5`

```
	xvinsgr2vr.d	$xr4, $zero, 3
	xvinsgr2vr.d	$xr5, $zero, 2
	xvinsgr2vr.d	$xr5, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr6`

```
	xvinsgr2vr.d	$xr5, $zero, 3
	xvinsgr2vr.d	$xr6, $zero, 2
	xvinsgr2vr.d	$xr6, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr7`

```
	xvinsgr2vr.d	$xr6, $zero, 3
	xvinsgr2vr.d	$xr7, $zero, 2
	xvinsgr2vr.d	$xr7, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr8`

```
	xvinsgr2vr.d	$xr7, $zero, 3
	xvinsgr2vr.d	$xr8, $zero, 2
	xvinsgr2vr.d	$xr8, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xr9`

```
	xvinsgr2vr.d	$xr8, $zero, 3
	xvinsgr2vr.d	$xr9, $zero, 2
	xvinsgr2vr.d	$xr9, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xvinsgr2vr`

```
.ifnes "\Isa\()","LSX"
	xvinsgr2vr.d	$xr0, $zero, 2
	xvinsgr2vr.d	$xr0, $zero, 3
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)

### `xvxor`

```
        .macro ClearBlock FilterCount, OutputCount
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xvxor.v $xr0, $xr0, $xr0"
        E...
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


## Z

### `zero`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $zero, $t3
.endif
```

[↑ Back to docs](SconvKernelLasxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
