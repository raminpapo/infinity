# Keywords Index: SconvKernelCommon.h

**Source:** `third_party/mlas/lib/x86_64/SconvKernelCommon.h`
**Total Keywords:** 410

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `accounted`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `add`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `add_immed`

```
.ifeqs "\BiasFilter\()","BiasFilter"
        add_immed rsi,4*8*4
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `additional`

```

    Flags - Supplies additional flags controlling the convolution operation,
        especially post calculation options.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `address`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `advance`

```
.L\KernelType\().\FilterCount\().\OutputCount\().SkipOverPadding:
        add     rcx,rbp                     # advance input by dilation width
.ifeqs...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `after`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `allowed`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `any`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `apply`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `are`

```
        .equ    .LSconvKernelSingleFrame_SavedRbp, 56
        .equ    .LSconvKernelSingleFrame_ParentReturnAddress, 64
        .equ    .LSconvKernelSi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `associated`

```
    OutputStride - Supplies the length in bytes to advance the output buffer
        to the next output address associated with the next set of filter...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `assume`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## B

### `Bias`

```
        .equ    .LSconvKernelFrame_OutputCountRightPad, 144
        .equ    .LSconvKernelFrame_Bias, 152
        .equ    .LSconvKernelFrame_Flags, 160
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `BiasFilter`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `BlockSize`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `band`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `base`

```
        sub     r13,\KernelFrame\()_DilatedInputWidth[rsp]
                                            # advance input base to next row
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `below`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `bias`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `biased`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `blank`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `block`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `blocked`

```

    StrideWidth (rcx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `blocks`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `bounds`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `buffer`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `but`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `byte`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `bytes`

```

    StrideWidth (rcx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## C

### `ClearBlock`

```
.endif
        ClearBlock \FilterCount\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ComputeBlock`

```
        .irp Index, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
            ComputeBlock \KernelType\(), \FilterCount\(), \OutputCount\(), \I...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `calculation`

```
    Flags - Supplies additional flags controlling the convolution operation,
        especially post calculation options.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `call`

```
        mov     rcx,\KernelFrame\()_Bias[rsp]
        call    MlasConvPostProcessFloat\Isa\()Filter\FilterCount\()Output\OutputCount\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `case`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `channel`

```
    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `channels`

```
    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `clear`

```
.endif
        pop     rsi                         # clear Filter local
        pop     r12
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `cmp`

```
        lea     rbx,[rcx+r13]               # compute (Input - InputBase)
        cmp     rbx,r14                     # (Input - InputBase) >= InputWi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `code`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `columns`

```
.endif
        dec     rax                         # decrement columns remaining
        jnz     .L\KernelType\().\FilterCount\().\OutputCount\().Proc...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `controlling`

```

    Flags - Supplies additional flags controlling the convolution operation,
        especially post calculation options.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `convolution`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `convolutions`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `count`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `counts`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `current`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## D

### `DWORD`

```
.L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing:
        mov     edx,DWORD PTR \KernelFrame\()_Flags[rsp]
.if \FilterCount\() > ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Define`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Depthwise`

```

        .equ    .LSconvKernelDepthwiseFrame_SavedR12, 0
        .equ    .LSconvKernelDepthwiseFrame_SavedR13, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `DilatedInputWidth`

```
        .equ    .LSconvKernelFrame_InputWidth, 112
        .equ    .LSconvKernelFrame_DilatedInputWidth, 120
        .equ    .LSconvKernelFrame_Output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `DilationWidth`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `dec`

```
.endif
        dec     rax                         # decrement columns remaining
        jnz     .L\KernelType\().\FilterCount\().\OutputCount\().Proc...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `decrement`

```
.endif
        dec     rax                         # decrement columns remaining
        jnz     .L\KernelType\().\FilterCount\().\OutputCount\().Proc...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `define`

```

#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `depthwise`

```
    This macro generates code for the inner convolution kernel for the special
    case of a depthwise separable convolution.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `description`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `dilation`

```
.L\KernelType\().\FilterCount\().\OutputCount\().SkipOverPadding:
        add     rcx,rbp                     # advance input by dilation width
.ifeqs...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `dimension`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `dimensions`

```
    This macro generates code for the inner convolution kernel for the special
    case where the kernel dimensions are 1.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `does`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## E

### `ExitKernel`

```
        ProcessFilterCountN .LSconvKernelFrame, \KernelType\(), 4
        jmp     .L\KernelType\().ExitKernel

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `edge`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `edx`

```
.L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing:
        mov     edx,DWORD PTR \KernelFrame\()_Flags[rsp]
.if \FilterCount\() > ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `element`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `elements`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `else`

```
        mov     rdx,rsi
.else
        mov     rdx,\KernelFrame\()_Filter[rsp]
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `endif`

```
        mov     rdx,\KernelFrame\()_Filter[rsp]
.endif
        mov     r11,\KernelFrame\()_KernelHeight[rsp]
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `endr`

```
            ComputeBlock \KernelType\(), \FilterCount\(), \OutputCount\(), \Index\()*16*4, \Index\()*4
        .endr
.else
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `equ`

```

        .equ    .LSconvKernelFrame_Filter, 0
        .equ    .LSconvKernelFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `especially`

```
    Flags - Supplies additional flags controlling the convolution operation,
        especially post calculation options.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasConv\KernelType\()FloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Filter`

```

        .equ    .LSconvKernelFrame_Filter, 0
        .equ    .LSconvKernelFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Filter1`

```

MlasConvDepthwiseFloatSingle\Isa\()Filter1:
        ProcessOutputCountN \Isa\(), .LSconvKernelDepthwiseSingleFrame, Depthwise, \BlockSize\(), 1, 1
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `FilterCount`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `FilterStride`

```
        .equ    .LSconvKernelFrame_InputStride, 64
        .equ    .LSconvKernelFrame_FilterStride, 72
        .equ    .LSconvKernelFrame_OutputStride...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Flags`

```
        .equ    .LSconvKernelFrame_Bias, 152
        .equ    .LSconvKernelFrame_Flags, 160

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `FloatKernel`

```

        FUNCTION_ENTRY MlasConv\KernelType\()FloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `FloatSingle`

```

MlasConv\KernelType\()FloatSingle\Isa\()Filter\FilterCount\():
        ProcessOutputCountN \Isa\(), .LSconvKernelSingleFrame, \KernelType\(), \BlockS...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `filter`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `filters`

```

    FilterCount (r9) - Supplies the number of filters to process in this
        iteration.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `flags`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `following`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `form`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `frame`

```
//
// Stack frame layout for the convolution kernels.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `function`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## G

### `Generate`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `generates`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `group`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `grouped`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## H

### `Handle`

```
        test    r11,r11                     # zero sized kernel?
        jz      .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `HandlePostProcessing`

```
        test    r11,r11                     # zero sized kernel?
        jz      .L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `handle`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `handling`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `have`

```

    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage i...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `height`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `helpers`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Index`

```
.if \BlockSize\() == 16
        .irp Index, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
            ComputeBlock \KernelType\(), \FilterCount...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Input`

```
        .equ    .LSconvKernelFrame_ReturnAddress, 56
        .equ    .LSconvKernelFrame_InputStride, 64
        .equ    .LSconvKernelFrame_FilterStrid...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `InputBase`

```
        .equ    .LSconvKernelFrame_KernelWidth, 96
        .equ    .LSconvKernelFrame_InputBase, 104
        .equ    .LSconvKernelFrame_InputWidth, 11...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `InputChannels`

```

        .equ    .LSconvKernelPointwiseFrame_InputChannels, 0
        .equ    .LSconvKernelPointwiseFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `InputStride`

```
        .equ    .LSconvKernelFrame_ReturnAddress, 56
        .equ    .LSconvKernelFrame_InputStride, 64
        .equ    .LSconvKernelFrame_FilterStrid...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `InputWidth`

```
        .equ    .LSconvKernelFrame_InputBase, 104
        .equ    .LSconvKernelFrame_InputWidth, 112
        .equ    .LSconvKernelFrame_DilatedInputWi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ifeqs`

```
        mov     rcx,rdi
.ifeqs "\KernelType\()","Depthwise"
        mov     rdx,rsi
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ifnes`

```
.L\KernelType\().ExitKernel:
.ifnes "\Isa\()","Sse"
        vzeroupper
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `implementation`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `include`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `including`

```
    DilatedInputWidth - Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `inner`

```

    This macro generates code for the inner convolution kernel.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `input`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `instruction`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `involving`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `irp`

```
.if \BlockSize\() == 16
        .irp Index, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
            ComputeBlock \KernelType\(), \FilterCount...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `iteration`

```
    FilterCount (r9) - Supplies the number of filters to process in this
        iteration.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## J

### `jae`

```
        cmp     rbx,r14                     # (Input - InputBase) >= InputWidth?
        jae     .L\KernelType\().\FilterCount\().\OutputCount\().Skip...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `jmp`

```
        ProcessFilterCountN .LSconvKernelFrame, \KernelType\(), 4
        jmp     .L\KernelType\().ExitKernel

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `jnz`

```
        dec     rax                         # decrement columns remaining
        jnz     .L\KernelType\().\FilterCount\().\OutputCount\().ProcessNext...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## K

### `KernelFrame`

```

        .equ    .LSconvKernelFrame_Filter, 0
        .equ    .LSconvKernelFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `KernelHeight`

```
        .equ    .LSconvKernelFrame_OutputStride, 80
        .equ    .LSconvKernelFrame_KernelHeight, 88
        .equ    .LSconvKernelFrame_KernelWidth...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `KernelWidth`

```
        .equ    .LSconvKernelFrame_KernelHeight, 88
        .equ    .LSconvKernelFrame_KernelWidth, 96
        .equ    .LSconvKernelFrame_InputBase, 1...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `keep`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `kernels`

```
//
// Stack frame layout for the convolution kernels.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## L

### `LDepthwise`

```

.LDepthwise.ExitKernel:
.ifnes "\Isa\()","Sse"
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LPointwise`

```

.LPointwise.\FilterCount\().\OutputCount\().ProcessNextInputBlock:
.if \OutputCount\() > 3
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame`

```

        .equ    .LSconvKernelDepthwiseFrame_SavedR12, 0
        .equ    .LSconvKernelDepthwiseFrame_SavedR13, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_Bias`

```
        .equ    .LSconvKernelDepthwiseFrame_OutputCountRightPad, 112
        .equ    .LSconvKernelDepthwiseFrame_Bias, 120
        .equ    .LSconvKern...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_DilatedInputWidth`

```
        .equ    .LSconvKernelDepthwiseFrame_InputWidth, 80
        .equ    .LSconvKernelDepthwiseFrame_DilatedInputWidth, 88
        .equ    .LSconvKe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_Flags`

```
        .equ    .LSconvKernelDepthwiseFrame_Bias, 120
        .equ    .LSconvKernelDepthwiseFrame_Flags, 128

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_InputBase`

```
        .equ    .LSconvKernelDepthwiseFrame_KernelWidth, 64
        .equ    .LSconvKernelDepthwiseFrame_InputBase, 72
        .equ    .LSconvKernelDep...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_InputWidth`

```
        .equ    .LSconvKernelDepthwiseFrame_InputBase, 72
        .equ    .LSconvKernelDepthwiseFrame_InputWidth, 80
        .equ    .LSconvKernelDept...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_KernelHeight`

```
        .equ    .LSconvKernelDepthwiseFrame_ReturnAddress, 48
        .equ    .LSconvKernelDepthwiseFrame_KernelHeight, 56
        .equ    .LSconvKern...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_KernelWidth`

```
        .equ    .LSconvKernelDepthwiseFrame_KernelHeight, 56
        .equ    .LSconvKernelDepthwiseFrame_KernelWidth, 64
        .equ    .LSconvKernel...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_OutputCount`

```
        .equ    .LSconvKernelDepthwiseFrame_DilatedInputWidth, 88
        .equ    .LSconvKernelDepthwiseFrame_OutputCountLeftPad, 96
        .equ    ....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_OutputCountLeftPad`

```
        .equ    .LSconvKernelDepthwiseFrame_DilatedInputWidth, 88
        .equ    .LSconvKernelDepthwiseFrame_OutputCountLeftPad, 96
        .equ    ....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_OutputCountRightPad`

```
        .equ    .LSconvKernelDepthwiseFrame_OutputCount, 104
        .equ    .LSconvKernelDepthwiseFrame_OutputCountRightPad, 112
        .equ    .LSc...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_ReturnAddress`

```
        .equ    .LSconvKernelDepthwiseFrame_SavedRbp, 40
        .equ    .LSconvKernelDepthwiseFrame_ReturnAddress, 48
        .equ    .LSconvKernelDe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_SavedR12`

```

        .equ    .LSconvKernelDepthwiseFrame_SavedR12, 0
        .equ    .LSconvKernelDepthwiseFrame_SavedR13, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_SavedR13`

```
        .equ    .LSconvKernelDepthwiseFrame_SavedR12, 0
        .equ    .LSconvKernelDepthwiseFrame_SavedR13, 8
        .equ    .LSconvKernelDepthwise...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_SavedR14`

```
        .equ    .LSconvKernelDepthwiseFrame_SavedR13, 8
        .equ    .LSconvKernelDepthwiseFrame_SavedR14, 16
        .equ    .LSconvKernelDepthwis...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_SavedR15`

```
        .equ    .LSconvKernelDepthwiseFrame_SavedR14, 16
        .equ    .LSconvKernelDepthwiseFrame_SavedR15, 24
        .equ    .LSconvKernelDepthwi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_SavedRbp`

```
        .equ    .LSconvKernelDepthwiseFrame_SavedRbx, 32
        .equ    .LSconvKernelDepthwiseFrame_SavedRbp, 40
        .equ    .LSconvKernelDepthwi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseFrame_SavedRbx`

```
        .equ    .LSconvKernelDepthwiseFrame_SavedR15, 24
        .equ    .LSconvKernelDepthwiseFrame_SavedRbx, 32
        .equ    .LSconvKernelDepthwi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame`

```

        .equ    .LSconvKernelDepthwiseSingleFrame_ReturnAddress, 0
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_Bias`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_OutputCountRightPad, 120
        .equ    .LSconvKernelDepthwiseSingleFrame_Bias, 128
        .equ   ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_DilatedInputWidth`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_InputWidth, 88
        .equ    .LSconvKernelDepthwiseSingleFrame_DilatedInputWidth, 96
        .equ ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_Flags`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_Bias, 128
        .equ    .LSconvKernelDepthwiseSingleFrame_Flags, 136

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_InputBase`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_KernelWidth, 72
        .equ    .LSconvKernelDepthwiseSingleFrame_InputBase, 80
        .equ    .LSc...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_InputWidth`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_InputBase, 80
        .equ    .LSconvKernelDepthwiseSingleFrame_InputWidth, 88
        .equ    .LSco...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_KernelHeight`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_ParentReturnAddress, 56
        .equ    .LSconvKernelDepthwiseSingleFrame_KernelHeight, 64
        ....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_KernelWidth`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_KernelHeight, 64
        .equ    .LSconvKernelDepthwiseSingleFrame_KernelWidth, 72
        .equ    ....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_OutputCount`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_DilatedInputWidth, 96
        .equ    .LSconvKernelDepthwiseSingleFrame_OutputCountLeftPad, 104
    ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_OutputCountLeftPad`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_DilatedInputWidth, 96
        .equ    .LSconvKernelDepthwiseSingleFrame_OutputCountLeftPad, 104
    ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_OutputCountRightPad`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_OutputCount, 112
        .equ    .LSconvKernelDepthwiseSingleFrame_OutputCountRightPad, 120
        ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_ParentReturnAddress`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedRbp, 48
        .equ    .LSconvKernelDepthwiseSingleFrame_ParentReturnAddress, 56
        .equ ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_ReturnAddress`

```

        .equ    .LSconvKernelDepthwiseSingleFrame_ReturnAddress, 0
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_SavedR12`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_ReturnAddress, 0
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR12, 8
        .equ    .LSco...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_SavedR13`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR12, 8
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR13, 16
        .equ    .LSconvKe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_SavedR14`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR13, 16
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR14, 24
        .equ    .LSconvK...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_SavedR15`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR14, 24
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR15, 32
        .equ    .LSconvK...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_SavedRbp`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedRbx, 40
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedRbp, 48
        .equ    .LSconvK...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelDepthwiseSingleFrame_SavedRbx`

```
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedR15, 32
        .equ    .LSconvKernelDepthwiseSingleFrame_SavedRbx, 40
        .equ    .LSconvK...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame`

```

        .equ    .LSconvKernelFrame_Filter, 0
        .equ    .LSconvKernelFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_Bias`

```
        .equ    .LSconvKernelFrame_OutputCountRightPad, 144
        .equ    .LSconvKernelFrame_Bias, 152
        .equ    .LSconvKernelFrame_Flags, 160
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_DilatedInputWidth`

```
        .equ    .LSconvKernelFrame_InputWidth, 112
        .equ    .LSconvKernelFrame_DilatedInputWidth, 120
        .equ    .LSconvKernelFrame_Output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_Filter`

```

        .equ    .LSconvKernelFrame_Filter, 0
        .equ    .LSconvKernelFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_FilterStride`

```
        .equ    .LSconvKernelFrame_InputStride, 64
        .equ    .LSconvKernelFrame_FilterStride, 72
        .equ    .LSconvKernelFrame_OutputStride...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_Flags`

```
        .equ    .LSconvKernelFrame_Bias, 152
        .equ    .LSconvKernelFrame_Flags, 160

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_InputBase`

```
        .equ    .LSconvKernelFrame_KernelWidth, 96
        .equ    .LSconvKernelFrame_InputBase, 104
        .equ    .LSconvKernelFrame_InputWidth, 11...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_InputStride`

```
        .equ    .LSconvKernelFrame_ReturnAddress, 56
        .equ    .LSconvKernelFrame_InputStride, 64
        .equ    .LSconvKernelFrame_FilterStrid...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_InputWidth`

```
        .equ    .LSconvKernelFrame_InputBase, 104
        .equ    .LSconvKernelFrame_InputWidth, 112
        .equ    .LSconvKernelFrame_DilatedInputWi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_KernelHeight`

```
        .equ    .LSconvKernelFrame_OutputStride, 80
        .equ    .LSconvKernelFrame_KernelHeight, 88
        .equ    .LSconvKernelFrame_KernelWidth...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_KernelWidth`

```
        .equ    .LSconvKernelFrame_KernelHeight, 88
        .equ    .LSconvKernelFrame_KernelWidth, 96
        .equ    .LSconvKernelFrame_InputBase, 1...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_OutputCount`

```
        .equ    .LSconvKernelFrame_DilatedInputWidth, 120
        .equ    .LSconvKernelFrame_OutputCountLeftPad, 128
        .equ    .LSconvKernelFram...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_OutputCountLeftPad`

```
        .equ    .LSconvKernelFrame_DilatedInputWidth, 120
        .equ    .LSconvKernelFrame_OutputCountLeftPad, 128
        .equ    .LSconvKernelFram...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_OutputCountRightPad`

```
        .equ    .LSconvKernelFrame_OutputCount, 136
        .equ    .LSconvKernelFrame_OutputCountRightPad, 144
        .equ    .LSconvKernelFrame_Bia...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_OutputStride`

```
        .equ    .LSconvKernelFrame_FilterStride, 72
        .equ    .LSconvKernelFrame_OutputStride, 80
        .equ    .LSconvKernelFrame_KernelHeigh...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_ReturnAddress`

```
        .equ    .LSconvKernelFrame_SavedRbp, 48
        .equ    .LSconvKernelFrame_ReturnAddress, 56
        .equ    .LSconvKernelFrame_InputStride, 6...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_SavedR12`

```
        .equ    .LSconvKernelFrame_Filter, 0
        .equ    .LSconvKernelFrame_SavedR12, 8
        .equ    .LSconvKernelFrame_SavedR13, 16
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_SavedR13`

```
        .equ    .LSconvKernelFrame_SavedR12, 8
        .equ    .LSconvKernelFrame_SavedR13, 16
        .equ    .LSconvKernelFrame_SavedR14, 24
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_SavedR14`

```
        .equ    .LSconvKernelFrame_SavedR13, 16
        .equ    .LSconvKernelFrame_SavedR14, 24
        .equ    .LSconvKernelFrame_SavedR15, 32
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_SavedR15`

```
        .equ    .LSconvKernelFrame_SavedR14, 24
        .equ    .LSconvKernelFrame_SavedR15, 32
        .equ    .LSconvKernelFrame_SavedRbx, 40
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_SavedRbp`

```
        .equ    .LSconvKernelFrame_SavedRbx, 40
        .equ    .LSconvKernelFrame_SavedRbp, 48
        .equ    .LSconvKernelFrame_ReturnAddress, 56
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelFrame_SavedRbx`

```
        .equ    .LSconvKernelFrame_SavedR15, 32
        .equ    .LSconvKernelFrame_SavedRbx, 40
        .equ    .LSconvKernelFrame_SavedRbp, 48
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_Bias`

```
        .equ    .LSconvKernelPointwiseFrame_OutputCount, 72
        .equ    .LSconvKernelPointwiseFrame_Bias, 80
        .equ    .LSconvKernelPointwis...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_FilterStride`

```
        .equ    .LSconvKernelPointwiseFrame_InputStride, 48
        .equ    .LSconvKernelPointwiseFrame_FilterStride, 56
        .equ    .LSconvKernel...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_Flags`

```
        .equ    .LSconvKernelPointwiseFrame_Bias, 80
        .equ    .LSconvKernelPointwiseFrame_Flags, 88

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_InputChannels`

```

        .equ    .LSconvKernelPointwiseFrame_InputChannels, 0
        .equ    .LSconvKernelPointwiseFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_InputStride`

```
        .equ    .LSconvKernelPointwiseFrame_ReturnAddress, 40
        .equ    .LSconvKernelPointwiseFrame_InputStride, 48
        .equ    .LSconvKerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_OutputCount`

```
        .equ    .LSconvKernelPointwiseFrame_OutputStride, 64
        .equ    .LSconvKernelPointwiseFrame_OutputCount, 72
        .equ    .LSconvKernel...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_OutputStride`

```
        .equ    .LSconvKernelPointwiseFrame_FilterStride, 56
        .equ    .LSconvKernelPointwiseFrame_OutputStride, 64
        .equ    .LSconvKerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_ReturnAddress`

```
        .equ    .LSconvKernelPointwiseFrame_SavedRbp, 32
        .equ    .LSconvKernelPointwiseFrame_ReturnAddress, 40
        .equ    .LSconvKernelPo...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_SavedR12`

```
        .equ    .LSconvKernelPointwiseFrame_InputChannels, 0
        .equ    .LSconvKernelPointwiseFrame_SavedR12, 8
        .equ    .LSconvKernelPoin...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_SavedR14`

```
        .equ    .LSconvKernelPointwiseFrame_SavedR12, 8
        .equ    .LSconvKernelPointwiseFrame_SavedR14, 16
        .equ    .LSconvKernelPointwis...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_SavedRbp`

```
        .equ    .LSconvKernelPointwiseFrame_SavedRbx, 24
        .equ    .LSconvKernelPointwiseFrame_SavedRbp, 32
        .equ    .LSconvKernelPointwi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelPointwiseFrame_SavedRbx`

```
        .equ    .LSconvKernelPointwiseFrame_SavedR14, 16
        .equ    .LSconvKernelPointwiseFrame_SavedRbx, 24
        .equ    .LSconvKernelPointwi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame`

```

        .equ    .LSconvKernelSingleFrame_ReturnAddress, 0
        .equ    .LSconvKernelSingleFrame_Filter, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_Bias`

```
        .equ    .LSconvKernelSingleFrame_OutputCountRightPad, 152
        .equ    .LSconvKernelSingleFrame_Bias, 160
        .equ    .LSconvKernelSing...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_DilatedInputWidth`

```
        .equ    .LSconvKernelSingleFrame_InputWidth, 120
        .equ    .LSconvKernelSingleFrame_DilatedInputWidth, 128
        .equ    .LSconvKernel...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_Filter`

```
        .equ    .LSconvKernelSingleFrame_ReturnAddress, 0
        .equ    .LSconvKernelSingleFrame_Filter, 8
        .equ    .LSconvKernelSingleFrame_...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_FilterStride`

```
        .equ    .LSconvKernelSingleFrame_InputStride, 72
        .equ    .LSconvKernelSingleFrame_FilterStride, 80
        .equ    .LSconvKernelSingle...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_Flags`

```
        .equ    .LSconvKernelSingleFrame_Bias, 160
        .equ    .LSconvKernelSingleFrame_Flags, 168

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_InputBase`

```
        .equ    .LSconvKernelSingleFrame_KernelWidth, 104
        .equ    .LSconvKernelSingleFrame_InputBase, 112
        .equ    .LSconvKernelSingleF...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_InputStride`

```
        .equ    .LSconvKernelSingleFrame_ParentReturnAddress, 64
        .equ    .LSconvKernelSingleFrame_InputStride, 72
        .equ    .LSconvKerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_InputWidth`

```
        .equ    .LSconvKernelSingleFrame_InputBase, 112
        .equ    .LSconvKernelSingleFrame_InputWidth, 120
        .equ    .LSconvKernelSingleFr...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_KernelHeight`

```
        .equ    .LSconvKernelSingleFrame_OutputStride, 88
        .equ    .LSconvKernelSingleFrame_KernelHeight, 96
        .equ    .LSconvKernelSingl...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_KernelWidth`

```
        .equ    .LSconvKernelSingleFrame_KernelHeight, 96
        .equ    .LSconvKernelSingleFrame_KernelWidth, 104
        .equ    .LSconvKernelSingl...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_OutputCount`

```
        .equ    .LSconvKernelSingleFrame_DilatedInputWidth, 128
        .equ    .LSconvKernelSingleFrame_OutputCountLeftPad, 136
        .equ    .LSco...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_OutputCountLeftPad`

```
        .equ    .LSconvKernelSingleFrame_DilatedInputWidth, 128
        .equ    .LSconvKernelSingleFrame_OutputCountLeftPad, 136
        .equ    .LSco...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_OutputCountRightPad`

```
        .equ    .LSconvKernelSingleFrame_OutputCount, 144
        .equ    .LSconvKernelSingleFrame_OutputCountRightPad, 152
        .equ    .LSconvKer...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_OutputStride`

```
        .equ    .LSconvKernelSingleFrame_FilterStride, 80
        .equ    .LSconvKernelSingleFrame_OutputStride, 88
        .equ    .LSconvKernelSingl...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_ParentReturnAddress`

```
        .equ    .LSconvKernelSingleFrame_SavedRbp, 56
        .equ    .LSconvKernelSingleFrame_ParentReturnAddress, 64
        .equ    .LSconvKernelSi...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_ReturnAddress`

```

        .equ    .LSconvKernelSingleFrame_ReturnAddress, 0
        .equ    .LSconvKernelSingleFrame_Filter, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_SavedR12`

```
        .equ    .LSconvKernelSingleFrame_Filter, 8
        .equ    .LSconvKernelSingleFrame_SavedR12, 16
        .equ    .LSconvKernelSingleFrame_Save...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_SavedR13`

```
        .equ    .LSconvKernelSingleFrame_SavedR12, 16
        .equ    .LSconvKernelSingleFrame_SavedR13, 24
        .equ    .LSconvKernelSingleFrame_S...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_SavedR14`

```
        .equ    .LSconvKernelSingleFrame_SavedR13, 24
        .equ    .LSconvKernelSingleFrame_SavedR14, 32
        .equ    .LSconvKernelSingleFrame_S...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_SavedR15`

```
        .equ    .LSconvKernelSingleFrame_SavedR14, 32
        .equ    .LSconvKernelSingleFrame_SavedR15, 40
        .equ    .LSconvKernelSingleFrame_S...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_SavedRbp`

```
        .equ    .LSconvKernelSingleFrame_SavedRbx, 48
        .equ    .LSconvKernelSingleFrame_SavedRbp, 56
        .equ    .LSconvKernelSingleFrame_P...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `LSconvKernelSingleFrame_SavedRbx`

```
        .equ    .LSconvKernelSingleFrame_SavedR15, 40
        .equ    .LSconvKernelSingleFrame_SavedRbx, 48
        .equ    .LSconvKernelSingleFrame_S...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `layout`

```
//
// Stack frame layout for the convolution kernels.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `lea`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `left`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `length`

```

    StrideWidth (rcx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `less`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `local`

```
.endif
        pop     rsi                         # clear Filter local
        pop     r12
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```
#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
#define MLAS_CONV_KERNEL...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION`

```
#define MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       0x00000004
#define MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION      0x00000008

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
#define MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       0x00000004
#define MLAS_CONV_KERNEL...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MlasConv`

```
        mov     rcx,\KernelFrame\()_Bias[rsp]
        call    MlasConvPostProcessFloat\Isa\()Filter\FilterCount\()Output\OutputCount\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MlasConvDepthwiseFloatKernel`

```

        FUNCTION_ENTRY MlasConvDepthwiseFloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MlasConvDepthwiseFloatSingle`

```

MlasConvDepthwiseFloatSingle\Isa\()Filter1:
        ProcessOutputCountN \Isa\(), .LSconvKernelDepthwiseSingleFrame, Depthwise, \BlockSize\(), 1, 1
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MlasConvPointwiseFloatKernel`

```

        FUNCTION_ENTRY MlasConvPointwiseFloatKernel\Isa\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `MlasConvPostProcessFloat`

```
        mov     rcx,\KernelFrame\()_Bias[rsp]
        call    MlasConvPostProcessFloat\Isa\()Filter\FilterCount\()Output\OutputCount\()

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `matches`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `matrix`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `may`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `middle`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `models`

```
    implementation, no input padding is allowed, which matches typical usage in
    models.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `more`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `mov`

```

        mov     rcx,rdi
.ifeqs "\KernelType\()","Depthwise"
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Nchwc`

```
.endif
.ifeqs "\KernelType\()","Nchwc"
.if \BlockSize\() == 16
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `neg`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `negative`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `next`

```
        jnz     .L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextColumn
        add     rcx,r15                     # advance input to next...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `non`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `not`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `number`

```

    BlockSize - Supplies the number of elements per block.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## O

### `OIhw8i8o`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Output`

```
        .equ    .LSconvKernelFrame_FilterStride, 72
        .equ    .LSconvKernelFrame_OutputStride, 80
        .equ    .LSconvKernelFrame_KernelHeigh...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `OutputCount`

```
        .equ    .LSconvKernelFrame_DilatedInputWidth, 120
        .equ    .LSconvKernelFrame_OutputCountLeftPad, 128
        .equ    .LSconvKernelFram...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `OutputCountLeftPad`

```
        .equ    .LSconvKernelFrame_DilatedInputWidth, 120
        .equ    .LSconvKernelFrame_OutputCountLeftPad, 128
        .equ    .LSconvKernelFram...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `OutputCountRightPad`

```
        .equ    .LSconvKernelFrame_OutputCount, 136
        .equ    .LSconvKernelFrame_OutputCountRightPad, 144
        .equ    .LSconvKernelFrame_Bia...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `OutputStride`

```
        .equ    .LSconvKernelFrame_FilterStride, 72
        .equ    .LSconvKernelFrame_OutputStride, 80
        .equ    .LSconvKernelFrame_KernelHeigh...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `offsets`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `one`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `options`

```
    Flags - Supplies additional flags controlling the convolution operation,
        especially post calculation options.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `order`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `original`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `other`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `out`

```
//
// Stack frame layout for the convolution kernels.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `outer`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `output`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## P

### `PTR`

```
.L\KernelType\().\FilterCount\().\OutputCount\().HandlePostProcessing:
        mov     edx,DWORD PTR \KernelFrame\()_Flags[rsp]
.if \FilterCount\() > ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Pointwise`

```

        .equ    .LSconvKernelPointwiseFrame_InputChannels, 0
        .equ    .LSconvKernelPointwiseFrame_SavedR12, 8
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Process`

```

        .macro ProcessOutputCountN Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessFilterCount1`

```
        cmp     r11,2
        jb      .L\KernelType\().ProcessFilterCount1
        ProcessFilterCountN .LSconvKernelFrame, \KernelType\(), 2
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessFilterCount3`

```
        cmp     r11,3
        je      .L\KernelType\().ProcessFilterCount3
        jb      .L\KernelType\().ProcessFilterCountLessThan3
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessFilterCountLessThan3`

```
        je      .L\KernelType\().ProcessFilterCount3
        jb      .L\KernelType\().ProcessFilterCountLessThan3
        ProcessFilterCountN .LSconvK...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessFilterCountN`

```
        jb      .L\KernelType\().ProcessFilterCountLessThan3
        ProcessFilterCountN .LSconvKernelFrame, \KernelType\(), 4
        jmp     .L\Kern...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessNextColumn`

```

.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextColumn:
.if \OutputCount\() == 1
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessNextInputBlock`

```

.LPointwise.\FilterCount\().\OutputCount\().ProcessNextInputBlock:
.if \OutputCount\() > 3
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessNextRow`

```

.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
        mov     rax,r12                     # reload kernel width remaining
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessOutputCountN`

```

        .macro ProcessOutputCountN Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessPointwiseFilterCountN`

```
        jb      .LPointwise.ProcessFilterCountLessThan3
        ProcessPointwiseFilterCountN 4
        jmp     .LPointwise.ExitKernel
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ProcessPointwiseOutputCountN`

```

        .macro ProcessPointwiseOutputCountN Isa, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `padding`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `parameter`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `per`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `plus`

```
        lea     r14,[r9+r9*2]
        add     r14,rcx                     # compute input plus 3 blocks
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `point`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `pointwise`

```
    blocks and a vector of filter blocks to produce a matrix of output blocks
    for a pointwise convolution.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `pop`

```
.endif
        pop     rsi                         # clear Filter local
        pop     r12
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `post`

```
//
// Handle post processing of the output block.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `processing`

```
//
// Handle post processing of the output block.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `produce`

```
    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Return`

```
        .equ    .LSconvKernelFrame_SavedRbp, 48
        .equ    .LSconvKernelFrame_ReturnAddress, 56
        .equ    .LSconvKernelFrame_InputStride, 6...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `r10`

```
        add     rdi,r9                      # advance input by 1 element
        dec     r10                         # decrement output count remainin...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `r11`

```
.endif
        mov     r11,\KernelFrame\()_KernelHeight[rsp]
        mov     r12,\KernelFrame\()_KernelWidth[rsp]
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `r12`

```
        mov     r11,\KernelFrame\()_KernelHeight[rsp]
        mov     r12,\KernelFrame\()_KernelWidth[rsp]
.if \OutputCount\() == 1
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `r13`

```
.if \OutputCount\() == 1
        mov     r13,\KernelFrame\()_InputBase[rsp]
        mov     r14,\KernelFrame\()_InputWidth[rsp]
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `r14`

```
        mov     r13,\KernelFrame\()_InputBase[rsp]
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # k...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `r15`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rax`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
        mov     rax,r12                     # reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rbp`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rbx`

```
.if \OutputCount\() == 1
        lea     rbx,[rcx+r13]               # compute (Input - InputBase)
        cmp     rbx,r14                     # (Inpu...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rcx`

```

        mov     rcx,rdi
.ifeqs "\KernelType\()","Depthwise"
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rdi`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rdx`

```
.ifeqs "\KernelType\()","Depthwise"
        mov     rdx,rsi
.else
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `reduce`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `region`

```
        current input buffer address in bounds and not in the left or right
        width padding region.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `register`

```
        mov     r15,.LSconvKernelFrame_InputStride[rsp]
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `relative`

```
        should be biased to point to the middle of a OIhw8i8o block in order to
        reduce the code size from relative byte offsets.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `reload`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
        mov     rax,r12                     # reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `remaining`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
        mov     rax,r12                     # reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `removing`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `row`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rsi`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `rsp`

```
.else
        mov     rdx,\KernelFrame\()_Filter[rsp]
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## S

### `SconvKernelCommon`

```

    SconvKernelCommon.h

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `SconvKernelDepthwiseFunction`

```

        .macro SconvKernelDepthwiseFunction BlockSize, Isa

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `SconvKernelFunction`

```

        .macro SconvKernelFunction KernelType, BlockSize, Isa, BiasFilter

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `SconvKernelPointwiseFunction`

```

        .macro SconvKernelPointwiseFunction Isa, BiasFilter

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `SkipOverPadding`

```
        cmp     rbx,r14                     # (Input - InputBase) >= InputWidth?
        jae     .L\KernelType\().\FilterCount\().\OutputCount\().Skip...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Sse`

```
.L\KernelType\().ExitKernel:
.ifnes "\Isa\()","Sse"
        vzeroupper
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Stack`

```
//
// Stack frame layout for the convolution kernels.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `StrideWidth`

```

    r9 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `Supplies`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `same`

```
    InputStride - Supplies the length in bytes to advance the input buffer to
        the next input channel of the same input row.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `see`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `separable`

```
    This macro generates code for the inner convolution kernel for the special
    case of a depthwise separable convolution.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `set`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `should`

```
    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `shuffle`

```
        mov     r15,.LSconvKernelFrame_InputStride[rsp]
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `similar`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `simplify`

```

    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage i...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `size`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\KernelType\()....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `sized`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\KernelType\()....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `special`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `specified`

```
//
// Process the specified number of filter rows.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `stride`

```

    StrideWidth (rcx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `sub`

```
.if \OutputCount\() == 1
        sub     r13,\KernelFrame\()_DilatedInputWidth[rsp]
                                            # advance input base t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## T

### `The`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `This`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `test`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\KernelType\()....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `than`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `that`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `these`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `this`

```

    FilterCount (r9) - Supplies the number of filters to process in this
        iteration.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `typical`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `usage`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `used`

```
        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This parameter...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `valid`

```

    InputBase - Supplies the address of the valid input buffer.

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `validate`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `value`

```

    BiasFilter - Supplies a non-blank value if the address of the filter buffer
        should be biased to point to the middle of a OIhw8i8o block i...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `vector`

```

    This macro generates code to compute the convolution for a vector of input
    blocks and a vector of filter blocks to produce a matrix of output...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `vzeroupper`

```
.ifnes "\Isa\()","Sse"
        vzeroupper
.endif
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## W

### `Win64`

```
        mov     r15,.LSconvKernelFrame_InputStride[rsp]
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     ...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `when`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `where`

```

    Depthwise separable convolutions are a form of grouped convolution where
    the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `which`

```
    Pointwise convolutions have a kernel size of one. To simplify this
    implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `width`

```
.L\KernelType\().\FilterCount\().\OutputCount\().ProcessNextRow:
        mov     rax,r12                     # reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_h_docs.md)

### `with`

```
    OutputStride - Supplies the length in bytes to advance the output buffer
        to the next output address associated with the next set of filter...
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


## Z

### `zero`

```
        ClearBlock \FilterCount\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\KernelType\()....
```

[↑ Back to docs](SconvKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
