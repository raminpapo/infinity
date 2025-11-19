# Keywords Index: SpoolKernelLSX.S

**Source:** `third_party/mlas/lib/loongarch64/SpoolKernelLSX.S`
**Total Keywords:** 257

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ActualKernelSize`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `AverageExcludePad`

```
    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `AverageIncludePad`

```

.ifeqs "\PoolingType\()","AverageIncludePad"
	vreplgr2vr.w	$vr5, $a5
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `access`

```

    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `accessed`

```

    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `accounted`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `across`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `actual`

```
    vr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
        Poo...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `add`

```

        addi.d  $sp, $sp, -SP_SIZE
        st.d    $s0, $sp, 0*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `addi`

```

        addi.d  $sp, $sp, -SP_SIZE
        st.d    $s0, $sp, 0*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `address`

```

    a3 - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `advance`

```
	vst	$vr1, $a2, 16
        # advance output by 1 nchw8c block
	addi.d	$a2, $a2, 8*4
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `after`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `and`

```
    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `any`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `apply`

```

    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing an...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `appropriate`

```
    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `are`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `assume`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## B

### `base`

```
	ld.d	$s0, $sp, DilatedInputWidth_arg
        # advance input base to next row
	sub.d	$t3, $t3, $s0
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `based`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `below`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $r0, $t3		# keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `beqz`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        beqz	$t1, .L\PoolingType\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `bgeu`

```
	add.d	$t7, $a3, $t3
    bgeu	$t7, $t4, .L\PoolingType\().\OutputCount\().SkipOverPadding
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `biased`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `block`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `blocked`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `bnez`

```
	    addi.d	$t6, $t6, -1
        bnez	$t6, .L\PoolingType\().\OutputCount\().ProcessNextColumn
        add.d	$a3, $a3, $t8      # advance input to nex...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `bounds`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `broadcasted`

```

    vr2 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `buffer`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `but`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `bytes`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ComputeBlock`

```

    a1 - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `case`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `clear`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `cleared`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `code`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `columns`

```
        add.d	$a3, $a3, $a5       # advance input by dilation width
        # decrement columns remaining
	    addi.d	$t6, $t6, -1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `common`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `compute`

```

    vr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `computed`

```

    vr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `containing`

```

    vr2 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `convert`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
	# convert valid block counter
	vreplgr2vr.w	$vr4, $a1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `convolution`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `counter`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
	xor	$a1, $a1, $a1		# reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `counts`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `current`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `DilatedInputWidth`

```
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `DilatedInputWidth_arg`

```
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `DilationWidth`

```
	or	$a4, $a2, $r0
	# move DilationWidth to a5
	or	$a5, $a3, $r0
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `decrement`

```
        add.d	$a3, $a3, $a5       # advance input by dilation width
        # decrement columns remaining
	    addi.d	$t6, $t6, -1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `define`

```

#define SP_SIZE 32*8
#define InputBase_arg                   SP_SIZE+0*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `description`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `dilation`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
        add.d	$a3, $a3, $a5       # advance input by dilation width
        # decrement columns rem...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `dimension`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `dimensions`

```
    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `divide`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `does`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## E

### `ExitKernel`

```
	add.d	$t0, $t0, $s0
    beqz	$t0, .L\PoolingType\().ExitKernel

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `edge`

```
    OutputCountLeftPad (3*8)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `elements`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `else`

```
	vor.v	$vr1, $vr5, $vr5
.else
	vxor.v	$vr0, $vr0, $vr0
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `endif`

```
	vreplgr2vr.w	$vr5, $s0
.endif

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `epilogue`

```

    This macro generates the common epilogue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        .macro FUNCTION_ENTRY FunctionName

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `FloatKernel`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()
        SpoolKernelEntry \PoolingType\()
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `For`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `FunctionName`

```

        .macro FUNCTION_ENTRY FunctionName

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `f24`

```
        st.d    $ra, $sp, 5*8
        fst.d   $f24,$sp, 6*8

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `filter`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `fld`

```
        ld.d    $ra, $sp, 5*8
        fld.d   $f24,$sp, 6*8

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `float`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `following`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `from`

```
    OutputCountLeftPad (3*8)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `fst`

```
        st.d    $ra, $sp, 5*8
        fst.d   $f24,$sp, 6*8

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `function`

```
        .globl  \FunctionName\()
        .type   \FunctionName\(),@function
\FunctionName\():
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## G

### `Generate`

```
//
// Generate the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `generates`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `globl`

```
        .p2align 4
        .globl  \FunctionName\()
        .type   \FunctionName\(),@function
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## H

### `HandlePostProcessing`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        beqz	$t1, .L\PoolingType\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `handle`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `height`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `InitializeKernel`

```

        .macro InitializeKernel PoolingType

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Input`

```
#define SP_SIZE 32*8
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `InputBase`

```
#define SP_SIZE 32*8
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `InputBase_arg`

```
#define SP_SIZE 32*8
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `InputStride`

```
        InitializeKernel \PoolingType\()
	# move InputStride to s8
	or	$t8, $a4, $r0
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `InputWidth`

```
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `InputWidth_arg`

```
#define InputBase_arg                   SP_SIZE+0*8
#define InputWidth_arg                  SP_SIZE+1*8
#define DilatedInputWidth_arg           SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ifeqs`

```

.ifeqs "\PoolingType\()","Maximum"
	li.w	$s0, 0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `implementation`

```

    This implementation uses LSX instructions.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `include`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `including`

```
    DilatedInputWidth (2*8)- Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `increment`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        # increment valid block counter
	addi.d	$a1, $a1, 1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `initialize`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `inner`

```

    This macro generates code for the inner pooling kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `input`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `instruction`

```

    This implementation uses LSX instructions.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `instructions`

```

    This implementation uses LSX instructions.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `intermediates`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `KernelHeight`

```

    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing an...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `KernelWidth`

```

    KernelWidth (a7) - Supplies the width of the kernel to apply.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `keep`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $r0, $t3		# keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## L

### `LSX`

```

    SpoolKernelLSX.s

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `LSpoolKernelFrame`

```
.L\PoolingType\().ProcessNextOutputCount:
    ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 1
	add.d	$a0, $a0, $a4
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `lea`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `left`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `length`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `less`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Maximum`

```

.ifeqs "\PoolingType\()","Maximum"
	li.w	$s0, 0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `MlasPool`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()
        SpoolKernelEntry \PoolingType\()
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `macro`

```

        .macro FUNCTION_ENTRY FunctionName

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `matrix`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `may`

```

    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing an...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `minimum`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `more`

```
    OutputCountLeftPad (3*8)- Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `move`

```
        InitializeKernel \PoolingType\()
	# move InputStride to s8
	or	$t8, $a4, $r0
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `nchw8c`

```
	vst	$vr1, $a2, 16
        # advance output by 1 nchw8c block
	addi.d	$a2, $a2, 8*4
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `negative`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $r0, $t3		# keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `next`

```
        bnez	$t6, .L\PoolingType\().\OutputCount\().ProcessNextColumn
        add.d	$a3, $a3, $t8      # advance input to next row
.if \OutputCount\()...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `non`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `not`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `number`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## O

### `Otherwise`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Output`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `OutputCount`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `OutputCountLeftPad`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `OutputCountLeftPad_arg`

```
#define DilatedInputWidth_arg           SP_SIZE+2*8
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `OutputCountRightPad`

```
#define OutputCount_arg                 SP_SIZE+4*8
#define OutputCountRightPad_arg         SP_SIZE+5*8

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `OutputCountRightPad_arg`

```
#define OutputCount_arg                 SP_SIZE+4*8
#define OutputCountRightPad_arg         SP_SIZE+5*8

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `OutputCount_arg`

```
#define OutputCountLeftPad_arg          SP_SIZE+3*8
#define OutputCount_arg                 SP_SIZE+4*8
#define OutputCountRightPad_arg         SP_SIZ...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision pooling
    operation.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `order`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `original`

```

    ActualKernelSize (a5) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `other`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `outer`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## P

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `PostProcessBlock`

```

        .macro PostProcessBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ProcessNextColumn`

```

.L\PoolingType\().\OutputCount\().ProcessNextColumn:
.if \OutputCount\() == 1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ProcessNextOutputCount`

```

.L\PoolingType\().ProcessNextOutputCount:
    ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ProcessNextRow`

```

.L\PoolingType\().\OutputCount\().ProcessNextRow:
	or	$t6, $t2, $t2
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `ProcessOutputCountN`

```

        .macro ProcessOutputCountN KernelFrame, PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `p2align`

```

        .p2align 4
        .globl  \FunctionName\()
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `padding`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `parameter`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `pooling`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `process`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `prologue`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `region`

```
        current input buffer address in bounds and not in the left or right
        width padding region.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `registers`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `remaining`

```
        add.d	$a3, $a3, $a5       # advance input by dilation width
        # decrement columns remaining
	    addi.d	$t6, $t6, -1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `removing`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `reset`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
	xor	$a1, $a1, $a1		# reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `right`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `routine`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `row`

```
        bnez	$t6, .L\PoolingType\().\OutputCount\().ProcessNextColumn
        add.d	$a3, $a3, $t8      # advance input to next row
.if \OutputCount\()...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `rows`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## S

### `SP_SIZE`

```

#define SP_SIZE 32*8
#define InputBase_arg                   SP_SIZE+0*8
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `SkipOverPadding`

```
	add.d	$t7, $a3, $t3
    bgeu	$t7, $t4, .L\PoolingType\().\OutputCount\().SkipOverPadding
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `SpoolKernelEntry`

```

        .macro SpoolKernelEntry PoolingType

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `SpoolKernelExit`

```

        .macro SpoolKernelExit

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `SpoolKernelFunction`

```

        .macro SpoolKernelFunction PoolingType, Isa

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `SpoolKernelLSX`

```

    SpoolKernelLSX.s

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `StrideWidth`

```
	or	$t8, $a4, $r0
	# move StrideWidth to a4
	or	$a4, $a2, $r0
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `sample`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `see`

```

    a4 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `set`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `similar`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `size`

```

    vr5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `special`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `store`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `stride`

```

    StrideWidth (a2) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `sub`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $r0, $t3		# keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `sum`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `The`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `than`

```
    KernelHeight (a6) - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `that`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `these`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `type`

```
        .globl  \FunctionName\()
        .type   \FunctionName\(),@function
\FunctionName\():
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `update`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `usage`

```
	ld.d	$t4, $sp, InputWidth_arg
	sub.d	$t3, $r0, $t3		# keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `used`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `uses`

```

    This implementation uses LSX instructions.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `valid`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
	xor	$a1, $a1, $a1		# reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `validate`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `value`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vector`

```

    vr2 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vfadd`

```
	vld	$vr24, $a3, 0
	vfadd.s	$vr0, $vr0, $vr24
	vld	$vr24, $a3, 16
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vfdiv`

```
    vffint.s.w      $vr4, $vr4
	vfdiv.s	$vr0, $vr0, $vr4
	vfdiv.s	$vr1, $vr1, $vr4
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vffint`

```
	vreplgr2vr.w	$vr5, $a5
    vffint.s.w      $vr5, $vr5
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vfmax`

```
	vld	$vr24, $a3, 0
	vfmax.s	$vr0, $vr0, $vr24
	vld	$vr24, $a3, 16
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vld`

```
.ifeqs "\PoolingType\()","Maximum"
	vld	$vr24, $a3, 0
	vfmax.s	$vr0, $vr0, $vr24
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vor`

```
.ifeqs "\PoolingType\()","Maximum"
	vor.v	$vr0, $vr5, $vr5
	vor.v	$vr1, $vr5, $vr5
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vr0`

```

    vr0-vr1 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vr1`

```

    vr0-vr1 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vr2`

```

    vr2 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vr24`

```
.ifeqs "\PoolingType\()","Maximum"
	vld	$vr24, $a3, 0
	vfmax.s	$vr0, $vr0, $vr24
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vr4`

```
	# convert valid block counter
	vreplgr2vr.w	$vr4, $a1
    vffint.s.w      $vr4, $vr4
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vr5`

```
	li.w	$s0, 0xFF7FFFFF
	vreplgr2vr.w	$vr5, $s0
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vreplgr2vr`

```
	li.w	$s0, 0xFF7FFFFF
	vreplgr2vr.w	$vr5, $s0
.endif
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vst`

```

	vst	$vr0, $a2, 0
	vst	$vr1, $a2, 16
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `vxor`

```
.else
	vxor.v	$vr0, $vr0, $vr0
	vxor.v	$vr1, $vr1, $vr1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## W

### `width`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
        add.d	$a3, $a3, $a5       # advance input by dilation width
        # decrement columns rem...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)

### `with`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## X

### `xor`

```
.else
	vxor.v	$vr0, $vr0, $vr0
	vxor.v	$vr1, $vr1, $vr1
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


## Z

### `zero`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelLSX_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
