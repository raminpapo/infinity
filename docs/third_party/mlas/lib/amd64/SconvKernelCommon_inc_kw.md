# Keywords Index: SconvKernelCommon.inc

**Source:** `third_party/mlas/lib/amd64/SconvKernelCommon.inc`
**Total Keywords:** 368

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `accounted`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `add`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `add_immed`

```
IFNB <BiasFilter>
        add_immed rdx,4*8*4
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `additional`

```
;
;   Flags - Supplies additional flags controlling the convolution operation,
;       especially post calculation options.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `address`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `advance`

```
SkipOverPadding:
        add     rcx,rbp                     ; advance input by dilation width
IFIDNI <KernelType>, <Nchwc>
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `after`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `alloc_stack`

```
        push_reg r12
        alloc_stack (SconvKernelFrame.SavedR12)

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `allowed`

```
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `any`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `apply`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `are`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `associated`

```
;   OutputStride - Supplies the length in bytes to advance the output buffer
;       to the next output address associated with the next set of filter...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `assume`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Bias`

```
        OutputCountRightPad QWORD ?
        Bias QWORD ?
        Flags QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `BiasFilter`

```
;
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `BlockSize`

```
;
;   BlockSize - Supplies the number of elements per block.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `band`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `base`

```
        sub     r13,KernelFrame.DilatedInputWidth[rsp]
                                            ; advance input base to next row
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `below`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `bias`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `biased`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `blank`

```
;
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `block`

```
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `blocked`

```
;
;   StrideWidth (r9) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `blocks`

```
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `bounds`

```
;       with the following InputWidth parameter in order to validate that the
;       current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `buffer`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `but`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `byte`

```
;       should be biased to point to the middle of a OIhw8i8o block in order to
;       reduce the code size from relative byte offsets.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `bytes`

```
;
;   StrideWidth (r9) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## C

### `ClearBlock`

```
ENDIF
        ClearBlock FilterCount, OutputCount
        test    r11,r11                     ; zero sized kernel?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ComputeBlock`

```
        IRP     Index, <0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15>
            ComputeBlock KernelType, FilterCount, OutputCount, Index*16*...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `calculation`

```
;   Flags - Supplies additional flags controlling the convolution operation,
;       especially post calculation options.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `call`

```
        mov     rcx,KernelFrame.Bias[rsp]
        call    MlasConvPostProcessFloat&Isa&Filter&FilterCount&Output&OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `case`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `channel`

```
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `channels`

```
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `cmp`

```
        lea     rbx,[rcx+r13]               ; compute (Input - InputBase)
        cmp     rbx,r14                     ; (Input - InputBase) >= InputWi...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `code`

```
;
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of outpu...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `columns`

```
ENDIF
        dec     rax                         ; decrement columns remaining
        jnz     ProcessNextColumn
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `compute`

```
;
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of outpu...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `controlling`

```
;
;   Flags - Supplies additional flags controlling the convolution operation,
;       especially post calculation options.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `convolution`

```
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `convolutions`

```
;
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `count`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `counts`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `current`

```
;       with the following InputWidth parameter in order to validate that the
;       current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## D

### `DWORD`

```
HandlePostProcessing:
        mov     edx,DWORD PTR KernelFrame.Flags[rsp]
IF FilterCount GT 1
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Define`

```
;
; Define the convolution kernel flags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Depthwise`

```

SconvKernelDepthwiseFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `DilatedInputWidth`

```
        InputWidth QWORD ?
        DilatedInputWidth QWORD ?
        OutputCountLeftPad QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `DilationWidth`

```
        PreviousP4Home QWORD ?              ; StrideWidth
        DilationWidth QWORD ?
        FilterCount QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `dec`

```
ENDIF
        dec     rax                         ; decrement columns remaining
        jnz     ProcessNextColumn
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `decrement`

```
ENDIF
        dec     rax                         ; decrement columns remaining
        jnz     ProcessNextColumn
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `depthwise`

```
;   This macro generates code for the inner convolution kernel for the special
;   case of a depthwise separable convolution.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `description`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `dilation`

```
SkipOverPadding:
        add     rcx,rbp                     ; advance input by dilation width
IFIDNI <KernelType>, <Nchwc>
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `dimension`

```
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `dimensions`

```
;   This macro generates code for the inner convolution kernel for the special
;   case where the kernel dimensions are 1.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `does`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## E

### `ELSE`

```
        mov     rdx,rsi
ELSE
        mov     rdx,KernelFrame.PreviousP2Home[rsp]
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ENDIF`

```
        mov     rdx,KernelFrame.PreviousP2Home[rsp]
ENDIF
        mov     r11,KernelFrame.KernelHeight[rsp]
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ENDM`

```
            ComputeBlock KernelType, FilterCount, OutputCount, Index*16*4, Index*4
        ENDM
ELSE
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ENDS`

```

SconvKernelFrame ENDS

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `EQU`

```

MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     EQU     00000001h
MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         EQU     00000002h
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ExitKernel`

```
        ProcessFilterCountN SconvKernelFrame, KernelType, 4
        jmp     ExitKernel

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `edge`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `edx`

```
HandlePostProcessing:
        mov     edx,DWORD PTR KernelFrame.Flags[rsp]
IF FilterCount GT 1
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `element`

```
;
;   BlockSize - Supplies the number of elements per block.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `elements`

```
;
;   BlockSize - Supplies the number of elements per block.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `especially`

```
;   Flags - Supplies additional flags controlling the convolution operation,
;       especially post calculation options.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## F

### `Filter`

```
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Filter
        PreviousP3Home QWORD ?              ;...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Filter1`

```

        LEAF_ENTRY MlasConvDepthwiseFloatSingle&Isa&Filter1, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `FilterCount`

```
        DilationWidth QWORD ?
        FilterCount QWORD ?
        InputStride QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `FilterStride`

```
        InputStride QWORD ?
        FilterStride QWORD ?
        OutputStride QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Flags`

```
        Bias QWORD ?
        Flags QWORD ?

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `FloatKernel`

```

        NESTED_ENTRY MlasConv&KernelType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `FloatSingle`

```

        LEAF_ENTRY MlasConv&KernelType&FloatSingle&Isa&Filter&FilterCount, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `filter`

```
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `filters`

```
;
;   FilterCount - Supplies the number of filters to process in this iteration.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `flags`

```
;
; Define the convolution kernel flags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `following`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `form`

```
;
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `frame`

```
;
; Stack frame layout for the convolution kernels.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `from`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `function`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## G

### `Generate`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `generated`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `generates`

```
;
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of outpu...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `group`

```
;
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `grouped`

```
;
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## H

### `Handle`

```
        LOCAL   ProcessNextColumn
        LOCAL   HandlePostProcessing
        LOCAL   SkipOverPadding
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `HandlePostProcessing`

```
        LOCAL   ProcessNextColumn
        LOCAL   HandlePostProcessing
        LOCAL   SkipOverPadding
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `handle`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `handling`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `have`

```
;
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `height`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `helpers`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## I

### `IFDIFI`

```
ExitKernel:
IFDIFI <Isa>, <Sse>
        vzeroupper
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `IFIDNI`

```
        mov     rcx,rdi
IFIDNI <KernelType>, <Depthwise>
        mov     rdx,rsi
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `IFNB`

```
        mov     rdi,rcx
IFNB <BiasFilter>
        add_immed rdx,4*8*4
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `IRP`

```
IF BlockSize EQ 16
        IRP     Index, <0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15>
            ComputeBlock KernelType, FilterCount, Out...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Index`

```
IF BlockSize EQ 16
        IRP     Index, <0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15>
            ComputeBlock KernelType, FilterCount, Out...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Input`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Filter
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `InputBase`

```
        KernelWidth QWORD ?
        InputBase QWORD ?
        InputWidth QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `InputChannels`

```
        PreviousP4Home QWORD ?              ; StrideWidth
        InputChannels QWORD ?
        FilterCount QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `InputStride`

```
        FilterCount QWORD ?
        InputStride QWORD ?
        FilterStride QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `InputWidth`

```
        InputBase QWORD ?
        InputWidth QWORD ?
        DilatedInputWidth QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `implementation`

```
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `inc`

```
;
;   SconvKernelCommon.inc
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `include`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `including`

```
;   DilatedInputWidth - Supplies the length in bytes to advance the input base
;       buffer to the next input row including dilation.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `inner`

```
;
;   This macro generates code for the inner convolution kernel.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `input`

```
;
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of outpu...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `instruction`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `involving`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `iteration`

```
;
;   FilterCount - Supplies the number of filters to process in this iteration.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## J

### `jae`

```
        cmp     rbx,r14                     ; (Input - InputBase) >= InputWidth?
        jae     SkipOverPadding
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `jmp`

```
        ProcessFilterCountN SconvKernelFrame, KernelType, 4
        jmp     ExitKernel

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `jnz`

```
        dec     rax                         ; decrement columns remaining
        jnz     ProcessNextColumn
        add     rcx,r15                   ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## K

### `KernelFrame`

```

SconvKernelFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `KernelHeight`

```
        OutputStride QWORD ?
        KernelHeight QWORD ?
        KernelWidth QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `KernelType`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `KernelWidth`

```
        KernelHeight QWORD ?
        KernelWidth QWORD ?
        InputBase QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `keep`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `kernel`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `kernels`

```
;
; Stack frame layout for the convolution kernels.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConv&KernelType&FloatSingle&Isa&Filter&FilterCount, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConv&KernelType&FloatSingle&Isa&Filter&FilterCount, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `LOCAL`

```

        LOCAL   ProcessNextRow
        LOCAL   ProcessNextColumn
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `layout`

```
;
; Stack frame layout for the convolution kernels.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `lea`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `left`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `length`

```
;
;   StrideWidth (r9) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `less`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## M

### `MACRO`

```

ProcessOutputCountN MACRO Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     EQU     00000001h
MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         EQU     00000002h
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```
MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     EQU     00000001h
MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         EQU     00000002h
MLAS_CONV_KERNEL_FLAG_RELU...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION`

```
MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       EQU     00000004h
MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION      EQU     00000008h

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```
MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         EQU     00000002h
MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       EQU     00000004h
MLAS_CONV_KERNEL_FLAG_OTHE...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MlasConv`

```
        mov     rcx,KernelFrame.Bias[rsp]
        call    MlasConvPostProcessFloat&Isa&Filter&FilterCount&Output&OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MlasConvDepthwiseFloatKernel`

```

        NESTED_ENTRY MlasConvDepthwiseFloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MlasConvDepthwiseFloatSingle`

```

        LEAF_ENTRY MlasConvDepthwiseFloatSingle&Isa&Filter1, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MlasConvPointwiseFloatKernel`

```

        NESTED_ENTRY MlasConvPointwiseFloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `MlasConvPostProcessFloat`

```
        mov     rcx,KernelFrame.Bias[rsp]
        call    MlasConvPostProcessFloat&Isa&Filter&FilterCount&Output&OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `matches`

```
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `matrix`

```
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `may`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `middle`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `models`

```
;   implementation, no input padding is allowed, which matches typical usage in
;   models.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `more`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `mov`

```

        mov     rcx,rdi
IFIDNI <KernelType>, <Depthwise>
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `movaps`

```
ENDIF
        movaps  xmm6,SconvKernelFrame.SavedXmm6[rsp]
        movaps  xmm7,SconvKernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasConv&KernelType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasConv&KernelType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Nchwc`

```
ENDIF
IFIDNI <KernelType>, <Nchwc>
IF BlockSize EQ 16
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `neg`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `negative`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `next`

```
        jnz     ProcessNextColumn
        add     rcx,r15                     ; advance input to next row
IF OutputCount EQ 1
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `non`

```
;
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `not`

```
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `number`

```
;
;   BlockSize - Supplies the number of elements per block.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## O

### `OIhw8i8o`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `OWORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Output`

```
        PreviousP2Home QWORD ?              ; Filter
        PreviousP3Home QWORD ?              ; Output
        PreviousP4Home QWORD ?              ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `OutputCount`

```
        DilatedInputWidth QWORD ?
        OutputCountLeftPad QWORD ?
        OutputCount QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `OutputCountLeftPad`

```
        DilatedInputWidth QWORD ?
        OutputCountLeftPad QWORD ?
        OutputCount QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `OutputCountRightPad`

```
        OutputCount QWORD ?
        OutputCountRightPad QWORD ?
        Bias QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `OutputStride`

```
        FilterStride QWORD ?
        OutputStride QWORD ?
        KernelHeight QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `offsets`

```
;       should be biased to point to the middle of a OIhw8i8o block in order to
;       reduce the code size from relative byte offsets.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `one`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `operation`

```
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `options`

```
;   Flags - Supplies additional flags controlling the convolution operation,
;       especially post calculation options.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `order`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `original`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `other`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `out`

```
;
; Stack frame layout for the convolution kernels.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `outer`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `output`

```
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## P

### `PTR`

```
HandlePostProcessing:
        mov     edx,DWORD PTR KernelFrame.Flags[rsp]
IF FilterCount GT 1
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Padding`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Pointwise`

```

SconvKernelPointwiseFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Filter
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Filter
        PreviousP3Home QWORD ?              ;...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?              ; Filter
        PreviousP3Home QWORD ?              ; Output
        PreviousP4Home QWORD ?              ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?              ; Output
        PreviousP4Home QWORD ?              ; StrideWidth
        DilationWidth QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Process`

```

ProcessOutputCountN MACRO Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessFilterCount1`

```
        cmp     r11,2
        jb      ProcessFilterCount1
        ProcessFilterCountN SconvKernelFrame, KernelType, 2
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessFilterCount3`

```
        cmp     r11,3
        je      ProcessFilterCount3
        jb      ProcessFilterCountLessThan3
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessFilterCountLessThan3`

```
        je      ProcessFilterCount3
        jb      ProcessFilterCountLessThan3
        ProcessFilterCountN SconvKernelFrame, KernelType, 4
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessFilterCountN`

```
        jb      ProcessFilterCountLessThan3
        ProcessFilterCountN SconvKernelFrame, KernelType, 4
        jmp     ExitKernel
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessNextColumn`

```
        LOCAL   ProcessNextRow
        LOCAL   ProcessNextColumn
        LOCAL   HandlePostProcessing
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessNextInputBlock`

```

        LOCAL   ProcessNextInputBlock
        LOCAL   SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessNextOutputCount`

```

ProcessNextOutputCount:
        ProcessOutputCountN Isa, SconvKernelSingleFrame.KernelFrame, KernelType, BlockSize, FilterCount, 1
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessNextRow`

```

        LOCAL   ProcessNextRow
        LOCAL   ProcessNextColumn
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessOutputCountN`

```

ProcessOutputCountN MACRO Isa, KernelFrame, KernelType, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessPointwiseFilterCountN`

```
        jb      ProcessFilterCountLessThan3
        ProcessPointwiseFilterCountN 4
        jmp     ExitKernel
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ProcessPointwiseOutputCountN`

```

ProcessPointwiseOutputCountN MACRO Isa, BlockSize, FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `padding`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `parameter`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `per`

```
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `plus`

```
        lea     r14,[r9+r9*2]
        add     r14,rcx                     ; compute input plus 3 blocks
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `point`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `pointwise`

```
;   blocks and a vector of filter blocks to produce a matrix of output blocks
;   for a pointwise convolution.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `pop`

```

        pop     r12
        pop     r13
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `post`

```
;
; Handle post processing of the output block.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `precision`

```
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `process`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `processing`

```
;
; Handle post processing of the output block.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `produce`

```
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of output ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## Q

### `QWORD`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `r10`

```
        add     rdi,r9                      ; advance input by 1 element
        dec     r10                         ; decrement output count remainin...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `r11`

```
ENDIF
        mov     r11,KernelFrame.KernelHeight[rsp]
        mov     r12,KernelFrame.KernelWidth[rsp]
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `r12`

```
        mov     r11,KernelFrame.KernelHeight[rsp]
        mov     r12,KernelFrame.KernelWidth[rsp]
IF OutputCount EQ 1
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `r13`

```
IF OutputCount EQ 1
        mov     r13,KernelFrame.InputBase[rsp]
        mov     r14,KernelFrame.InputWidth[rsp]
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `r14`

```
        mov     r13,KernelFrame.InputBase[rsp]
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep nega...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `r15`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rax`

```
ProcessNextRow:
        mov     rax,r12                     ; reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rbp`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rbx`

```
IF OutputCount EQ 1
        lea     rbx,[rcx+r13]               ; compute (Input - InputBase)
        cmp     rbx,r14                     ; (Input - I...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rcx`

```

        mov     rcx,rdi
IFIDNI <KernelType>, <Depthwise>
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rdx`

```
IFIDNI <KernelType>, <Depthwise>
        mov     rdx,rsi
ELSE
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `reduce`

```
;       should be biased to point to the middle of a OIhw8i8o block in order to
;       reduce the code size from relative byte offsets.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `region`

```
;       current input buffer address in bounds and not in the left or right
;       width padding region.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `relative`

```
;       should be biased to point to the middle of a OIhw8i8o block in order to
;       reduce the code size from relative byte offsets.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `reload`

```
ProcessNextRow:
        mov     rax,r12                     ; reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `remaining`

```
ProcessNextRow:
        mov     rax,r12                     ; reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `removing`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `right`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `routine`

```
;
;   This routine is the inner kernel to compute a convolution for the elements
;   of an output row for a set of filter rows.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `row`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rows`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rsi`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `rsp`

```
ELSE
        mov     rdx,KernelFrame.PreviousP2Home[rsp]
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## S

### `STRUCT`

```

SconvKernelFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedR12`

```
        Padding QWORD ?
        SavedR12 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedR13`

```
        SavedR12 QWORD ?
        SavedR13 QWORD ?
        SavedR14 QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedR14`

```
        SavedR13 QWORD ?
        SavedR14 QWORD ?
        SavedR15 QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedR15`

```
        SavedR14 QWORD ?
        SavedR15 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedRdi`

```
        SavedR15 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm11`

```
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm12`

```
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm13`

```
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm14`

```
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm15`

```
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm6`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelCommon`

```
;
;   SconvKernelCommon.inc
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelDepthwiseFrame`

```

SconvKernelDepthwiseFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelDepthwiseFunction`

```

SconvKernelDepthwiseFunction MACRO BlockSize, Isa

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelDepthwiseSingleFrame`

```

SconvKernelDepthwiseSingleFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelFrame`

```

SconvKernelFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelFunction`

```

SconvKernelFunction MACRO KernelType, BlockSize, Isa, BiasFilter

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelPointwiseFrame`

```

SconvKernelPointwiseFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelPointwiseFunction`

```

SconvKernelPointwiseFunction MACRO Isa, BiasFilter

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SconvKernelSingleFrame`

```

SconvKernelSingleFrame STRUCT

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SkipAccumulateOutput`

```
        LOCAL   ProcessNextInputBlock
        LOCAL   SkipAccumulateOutput
        LOCAL   SkipBiasAddition
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SkipBiasAddition`

```
        LOCAL   SkipAccumulateOutput
        LOCAL   SkipBiasAddition
        LOCAL   SkipReluActivation
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SkipOverPadding`

```
        LOCAL   HandlePostProcessing
        LOCAL   SkipOverPadding

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `SkipReluActivation`

```
        LOCAL   SkipBiasAddition
        LOCAL   SkipReluActivation

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Sse`

```
ExitKernel:
IFDIFI <Isa>, <Sse>
        vzeroupper
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Stack`

```
;
; Stack frame layout for the convolution kernels.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `StrideWidth`

```
        PreviousP3Home QWORD ?              ; Output
        PreviousP4Home QWORD ?              ; StrideWidth
        DilationWidth QWORD ?
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `Supplies`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `same`

```
;   InputStride - Supplies the length in bytes to advance the input buffer to
;       the next input channel of the same input row.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `save_xmm128`

```

        save_xmm128 xmm6,SconvKernelFrame.SavedXmm6
        save_xmm128 xmm7,SconvKernelFrame.SavedXmm7
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `see`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `separable`

```
;   This macro generates code for the inner convolution kernel for the special
;   case of a depthwise separable convolution.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `seperable`

```
;
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `set`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `should`

```
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `similar`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `simplify`

```
;
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `single`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `size`

```
        ClearBlock FilterCount, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `sized`

```
        ClearBlock FilterCount, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `special`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `specified`

```
;
; Process the specified number of filter rows.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `stride`

```
;
;   StrideWidth (r9) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `sub`

```
IF OutputCount EQ 1
        sub     r13,KernelFrame.DilatedInputWidth[rsp]
                                            ; advance input base to next ro...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## T

### `The`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `This`

```
;
;   This module contains common kernel macros and structures for the single
;   precision convolution operation.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `tags`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `test`

```
        ClearBlock FilterCount, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `than`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `that`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `these`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `this`

```
;
;   FilterCount - Supplies the number of filters to process in this iteration.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `type`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `typical`

```
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `usage`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `used`

```
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This parameter...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `valid`

```
;
;   InputBase - Supplies the address of the valid input buffer.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `validate`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `value`

```
;
;   BiasFilter - Supplies a non-blank value if the address of the filter buffer
;       should be biased to point to the middle of a OIhw8i8o block ...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `vector`

```
;
;   This macro generates code to compute the convolution for a vector of input
;   blocks and a vector of filter blocks to produce a matrix of outpu...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `vzeroupper`

```
IFDIFI <Isa>, <Sse>
        vzeroupper
ENDIF
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## W

### `when`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `where`

```
;
;   Depthwise seperable convolutions are a form of grouped convolution where
;   the number of input and output channels per group are one.
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `which`

```
;   Pointwise convolutions have a kernel size of one. To simplify this
;   implementation, no input padding is allowed, which matches typical usage in...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `width`

```
ProcessNextRow:
        mov     rax,r12                     ; reload kernel width remaining

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `with`

```
;   OutputStride - Supplies the length in bytes to advance the output buffer
;       to the next output address associated with the next set of filter...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## X

### `xmm10`

```
        save_xmm128 xmm9,SconvKernelFrame.SavedXmm9
        save_xmm128 xmm10,SconvKernelFrame.SavedXmm10
        save_xmm128 xmm11,SconvKernelFrame.S...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,SconvKernelFrame.SavedXmm10
        save_xmm128 xmm11,SconvKernelFrame.SavedXmm11
        save_xmm128 xmm12,SconvKernelFrame...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm12`

```

        save_xmm128 xmm6,SconvKernelFrame.SavedXmm6
        save_xmm128 xmm7,SconvKernelFrame.SavedXmm7
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,SconvKernelFrame.SavedXmm12
        save_xmm128 xmm13,SconvKernelFrame.SavedXmm13
        save_xmm128 xmm14,SconvKernelFrame...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,SconvKernelFrame.SavedXmm13
        save_xmm128 xmm14,SconvKernelFrame.SavedXmm14
        save_xmm128 xmm15,SconvKernelFrame...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,SconvKernelFrame.SavedXmm14
        save_xmm128 xmm15,SconvKernelFrame.SavedXmm15

```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm6`

```

        save_xmm128 xmm6,SconvKernelFrame.SavedXmm6
        save_xmm128 xmm7,SconvKernelFrame.SavedXmm7
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,SconvKernelFrame.SavedXmm6
        save_xmm128 xmm7,SconvKernelFrame.SavedXmm7
        save_xmm128 xmm8,SconvKernelFrame.Save...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,SconvKernelFrame.SavedXmm7
        save_xmm128 xmm8,SconvKernelFrame.SavedXmm8
        save_xmm128 xmm9,SconvKernelFrame.Save...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,SconvKernelFrame.SavedXmm8
        save_xmm128 xmm9,SconvKernelFrame.SavedXmm9
        save_xmm128 xmm10,SconvKernelFrame.Sav...
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


## Z

### `zero`

```
        ClearBlock FilterCount, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SconvKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
