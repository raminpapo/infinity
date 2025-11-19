# Keywords Index: SpoolKernelLasxCommon.h

**Source:** `third_party/mlas/lib/loongarch64/SpoolKernelLasxCommon.h`
**Total Keywords:** 230

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ActualKernelSize`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `AverageIncludePad`

```
    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `accounted`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `add`

```

	addi.d	$sp, $sp, -SP_SIZE
	st.d	$s0, $sp, 0
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `addi`

```

	addi.d	$sp, $sp, -SP_SIZE
	st.d	$s0, $sp, 0
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `address`

```

    a0 - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `advance`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
	add.d	$a3, $a3, $a5                # advance input by dilation width
	addi.d	$t6, $t6, -1         ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `after`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `any`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `apply`

```

    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing an...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `are`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `assume`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## B

### `band`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `base`

```
	sub.d	$t3, $t3, $s0
                                            # advance input base to next row
.endif
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `based`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `beqz`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        beqz	$t1, .L\PoolingType\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `bgeu`

```
        # (Input - InputBase) >= InputWidth?
        bgeu	$t7, $t4, .L\PoolingType\().\OutputCount\().SkipOverPadding
.endif
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `biased`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `blocked`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `blocks`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `bltu`

```
    li.d    $s0, 3
    bltu	$t0, $s0, .L\PoolingType\().ProcessRemainingOutputCount

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `bnez`

```
	addi.d	$t6, $t6, -1                 # decrement columns remaining
        bnez	$t6, .L\PoolingType\().\OutputCount\().ProcessNextColumn
	add.d	$a3, $...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `bounds`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `buffer`

```

    a0 - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `but`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `bytes`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## C

### `ClearBlock`

```
.endif
        ClearBlock \PoolingType\(), \OutputCount\()
        beqz	$t1, .L\PoolingType\().\OutputCount\().HandlePostProcessing
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ComputeBlock`

```
.endif
        ComputeBlock \PoolingType\(), \OutputCount\()

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `case`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `code`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `columns`

```
	add.d	$a3, $a3, $a5                # advance input by dilation width
	addi.d	$t6, $t6, -1                 # decrement columns remaining
        bnez	...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `compute`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `convolution`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `count`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `counts`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `current`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `DilatedInputWidth`

```
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `DilatedInputWidth_arg`

```
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `DilationWidth`

```

    a5 - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `decrement`

```
	add.d	$a3, $a3, $a5                # advance input by dilation width
	addi.d	$t6, $t6, -1                 # decrement columns remaining
        bnez	...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `define`

```

#define SP_SIZE 8*8
#define InputBase_arg                   SP_SIZE+0*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `description`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `dilation`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
	add.d	$a3, $a3, $a5                # advance input by dilation width
	addi.d	$t6, $t6, -1         ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `dimension`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `dimensions`

```
    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `does`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## E

### `ExitKernel`

```
	add.d	$t0, $t0, $s0
        beqz	$t0, .L\PoolingType\().ExitKernel
        bl    MlasPool\PoolingType\()FloatSingle\Isa\()
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `edge`

```
    OutputCountLeftPad (sp + 0x18)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `element`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `elements`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `endif`

```
	sub.d	$t3, $zero, $t3
.endif
        ClearBlock \PoolingType\(), \OutputCount\()
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `epilogue`

```

    This macro generates the common epilogue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `FloatKernel`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `FloatSingle`

```
        beqz	$t0, .L\PoolingType\().ProcessOutputCount
        bl    MlasPool\PoolingType\()FloatSingle\Isa\()

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `f16`

```
	st.d	$s1, $sp, 1*8
    fst.d   $f16, $sp, 2*8
	st.d	$ra, $sp, 5*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `filter`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `fld`

```
	ld.d	$s1, $sp,  1*8
    fld.d   $f16, $sp, 2*8
	ld.d	$ra, $sp, 5*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `following`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `frame`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `from`

```
    OutputCountLeftPad (sp + 0x18)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `fst`

```
	st.d	$s1, $sp, 1*8
    fst.d   $f16, $sp, 2*8
	st.d	$ra, $sp, 5*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `function`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## G

### `Generate`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `generates`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## H

### `HandlePostProcessing`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        beqz	$t1, .L\PoolingType\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `handle`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `handling`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `height`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `helpers`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `InitializeKernel`

```

        InitializeKernel \PoolingType\()
	move	$t8, $a4
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Input`

```
#define SP_SIZE 8*8
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `InputBase`

```
#define SP_SIZE 8*8
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `InputBase_arg`

```
#define SP_SIZE 8*8
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `InputStride`

```

    t8 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `InputWidth`

```
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `InputWidth_arg`

```
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `include`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `including`

```
    DilatedInputWidth (sp + 0x10)- Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `inner`

```

    This macro generates code for the inner pooling kernel.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `input`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `instruction`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `involving`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `KernelHeight`

```

    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing an...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `KernelWidth`

```

    KernelWidth (a7)- Supplies the width of the kernel to apply.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `kernels`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## L

### `LSpoolKernelFrame`

```
.L\PoolingType\().ProcessNextOutputCountBy3:
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
	slli.d	$s0, $a4, 1
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `LSpoolKernelSingleFrame`

```
loopMlasPool\PoolingType\()FloatSingle\Isa\():
        ProcessOutputCountN .LSpoolKernelSingleFrame, \PoolingType\(), 1
	add.d	$a0, $a0, $a4          ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Lasx`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `layout`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `left`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `length`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `less`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `MlasPool`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `matrix`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `may`

```

    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing an...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `more`

```
    OutputCountLeftPad (sp + 0x18)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `move`

```
        InitializeKernel \PoolingType\()
	move	$t8, $a4
	move	$a4, $a2
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `next`

```
        bnez	$t6, .L\PoolingType\().\OutputCount\().ProcessNextColumn
	add.d	$a3, $a3, $t8                # advance input to next row
.if \OutputCount...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `not`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `number`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## O

### `Output`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `OutputCount`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `OutputCountLeftPad`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `OutputCountLeftPad_arg`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `OutputCountRightPad`

```
#define OutputCount_arg                 SP_SIZE+4*8
#define OutputCountRightPad_arg         SP_SIZE+5*8
/*++
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `OutputCountRightPad_arg`

```
#define OutputCount_arg                 SP_SIZE+4*8
#define OutputCountRightPad_arg         SP_SIZE+5*8
/*++
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `OutputCount_arg`

```
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZE+4*8
#define OutputCountRightPad_arg         SP_SIZ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `order`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `original`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `other`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `out`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `outer`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `output`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## P

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `PostProcessBlock`

```
.L\PoolingType\().\OutputCount\().HandlePostProcessing:
        PostProcessBlock \PoolingType\(), \OutputCount\()

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessNextColumn`

```

.L\PoolingType\().\OutputCount\().ProcessNextColumn:
.if \OutputCount\() == 1
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessNextOutputCountBy3`

```

.L\PoolingType\().ProcessNextOutputCountBy3:
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessNextRow`

```

.L\PoolingType\().\OutputCount\().ProcessNextRow:
	move	$t6, $t2
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessOutputCount`

```

        .macro ProcessOutputCountN KernelFrame, PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessOutputCountLeftPad`

```

.L\PoolingType\().ProcessOutputCountLeftPad:
	ld.d	$t0, $sp, OutputCountLeftPad_arg
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessOutputCountN`

```

        .macro ProcessOutputCountN KernelFrame, PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessOutputCountRightPad`

```

.L\PoolingType\().ProcessOutputCountRightPad:
	ld.d	$s0, $sp, OutputCountRightPad_arg
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `ProcessRemainingOutputCount`

```
    li.d    $s0, 3
    bltu	$t0, $s0, .L\PoolingType\().ProcessRemainingOutputCount

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `padding`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `parameter`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `pooling`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `produce`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `prologue`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `region`

```
        current input buffer address in bounds and not in the left or right
        width padding region.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `remaining`

```
	add.d	$a3, $a3, $a5                # advance input by dilation width
	addi.d	$t6, $t6, -1                 # decrement columns remaining
        bnez	...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `removing`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `right`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `routine`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `row`

```
        bnez	$t6, .L\PoolingType\().\OutputCount\().ProcessNextColumn
	add.d	$a3, $a3, $t8                # advance input to next row
.if \OutputCount...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `rows`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## S

### `SP_SIZE`

```

#define SP_SIZE 8*8
#define InputBase_arg                   SP_SIZE+0*8
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `SkipOverPadding`

```
        # (Input - InputBase) >= InputWidth?
        bgeu	$t7, $t4, .L\PoolingType\().\OutputCount\().SkipOverPadding
.endif
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `SpoolKernelEntry`

```

        .macro SpoolKernelEntry PoolingType

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `SpoolKernelExit`

```

        .macro SpoolKernelExit

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `SpoolKernelFunction`

```

        .macro SpoolKernelFunction PoolingType, Isa

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `SpoolKernelasxCommon`

```

    SpoolKernelasxCommon.h

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Stack`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `StrideWidth`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `see`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `set`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `similar`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `size`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `slli`

```
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
	slli.d	$s0, $a4, 1
	add.d	$t6, $s0, $a4
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `special`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `stride`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `sub`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $zero, $t3
.endif
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `The`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `This`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the Lasx kernels.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `than`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `that`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `these`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `type`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `used`

```
    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `valid`

```

    InputBase (sp + 0)- Supplies the address of the valid input buffer.

```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `validate`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `vector`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## W

### `width`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
	add.d	$a3, $a3, $a5                # advance input by dilation width
	addi.d	$t6, $t6, -1         ...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `with`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## X

### `xr0`

```
.L\PoolingType\().ExitKernel:
	xvinsgr2vr.d	$xr0, $zero, 2
	xvinsgr2vr.d	$xr0, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr1`

```
	xvinsgr2vr.d	$xr0, $zero, 3
	xvinsgr2vr.d	$xr1, $zero, 2
	xvinsgr2vr.d	$xr1, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr10`

```
	xvinsgr2vr.d	$xr9, $zero, 3
	xvinsgr2vr.d	$xr10, $zero, 2
	xvinsgr2vr.d	$xr10, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr11`

```
	xvinsgr2vr.d	$xr10, $zero, 3
	xvinsgr2vr.d	$xr11, $zero, 2
	xvinsgr2vr.d	$xr11, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr12`

```
	xvinsgr2vr.d	$xr11, $zero, 3
	xvinsgr2vr.d	$xr12, $zero, 2
	xvinsgr2vr.d	$xr12, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr13`

```
	xvinsgr2vr.d	$xr12, $zero, 3
	xvinsgr2vr.d	$xr13, $zero, 2
	xvinsgr2vr.d	$xr13, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr14`

```
	xvinsgr2vr.d	$xr13, $zero, 3
	xvinsgr2vr.d	$xr14, $zero, 2
	xvinsgr2vr.d	$xr14, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr15`

```
	xvinsgr2vr.d	$xr14, $zero, 3
	xvinsgr2vr.d	$xr15, $zero, 2
	xvinsgr2vr.d	$xr15, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr2`

```
	xvinsgr2vr.d	$xr1, $zero, 3
	xvinsgr2vr.d	$xr2, $zero, 2
	xvinsgr2vr.d	$xr2, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr3`

```
	xvinsgr2vr.d	$xr2, $zero, 3
	xvinsgr2vr.d	$xr3, $zero, 2
	xvinsgr2vr.d	$xr3, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr4`

```
	xvinsgr2vr.d	$xr3, $zero, 3
	xvinsgr2vr.d	$xr4, $zero, 2
	xvinsgr2vr.d	$xr4, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr5`

```
	xvinsgr2vr.d	$xr4, $zero, 3
	xvinsgr2vr.d	$xr5, $zero, 2
	xvinsgr2vr.d	$xr5, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr6`

```
	xvinsgr2vr.d	$xr5, $zero, 3
	xvinsgr2vr.d	$xr6, $zero, 2
	xvinsgr2vr.d	$xr6, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr7`

```
	xvinsgr2vr.d	$xr6, $zero, 3
	xvinsgr2vr.d	$xr7, $zero, 2
	xvinsgr2vr.d	$xr7, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr8`

```
	xvinsgr2vr.d	$xr7, $zero, 3
	xvinsgr2vr.d	$xr8, $zero, 2
	xvinsgr2vr.d	$xr8, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xr9`

```
	xvinsgr2vr.d	$xr8, $zero, 3
	xvinsgr2vr.d	$xr9, $zero, 2
	xvinsgr2vr.d	$xr9, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)

### `xvinsgr2vr`

```
.L\PoolingType\().ExitKernel:
	xvinsgr2vr.d	$xr0, $zero, 2
	xvinsgr2vr.d	$xr0, $zero, 3
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


## Z

### `zero`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $zero, $t3
.endif
```

[↑ Back to docs](SpoolKernelLasxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
