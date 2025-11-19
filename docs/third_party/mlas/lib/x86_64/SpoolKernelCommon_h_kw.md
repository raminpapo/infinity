# Keywords Index: SpoolKernelCommon.h

**Source:** `third_party/mlas/lib/x86_64/SpoolKernelCommon.h`
**Total Keywords:** 167

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `add`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `address`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `advance`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
        add     rcx,r9                      # advance input by dilation width
        dec     rax  ...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `assume`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## B

### `base`

```
        sub     r13,\KernelFrame\()_DilatedInputWidth[rsp]
                                            # advance input base to next row
.endif
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `below`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `blocks`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `buffer`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## C

### `ClearBlock`

```
.endif
        ClearBlock \PoolingType\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `ComputeBlock`

```
.endif
        ComputeBlock \PoolingType\(), \OutputCount\()

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `case`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `cmp`

```
        lea     rbx,[rcx+r13]               # compute (Input - InputBase)
        cmp     rbx,r14                     # (Input - InputBase) >= InputWi...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `code`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `columns`

```
        add     rcx,r9                      # advance input by dilation width
        dec     rax                         # decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `compute`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `convolution`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `counts`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `DilationWidth`

```

    r9 - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `dec`

```
        add     rcx,r9                      # advance input by dilation width
        dec     rax                         # decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `decrement`

```
        add     rcx,r9                      # advance input by dilation width
        dec     rax                         # decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `description`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `dilation`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
        add     rcx,r9                      # advance input by dilation width
        dec     rax  ...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## E

### `endif`

```
        neg     r13                         # keep negative for lea usage below
.endif
        ClearBlock \PoolingType\(), \OutputCount\()
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `epilogue`

```

    This macro generates the common epilogue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `equ`

```

        .equ    .LSpoolKernelFrame_BroadcastValue, -8
        .equ    .LSpoolKernelFrame_SavedR12, 0
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## F

### `for`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `frame`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `function`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## G

### `generates`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## H

### `HandlePostProcessing`

```
        test    r11,r11                     # zero sized kernel?
        jz      .L\PoolingType\().\OutputCount\().HandlePostProcessing

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `handle`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `InitializeKernel`

```

        InitializeKernel \PoolingType\()
        mov     rbp,r8                      # shuffle to Win64 register usage
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Input`

```
        .equ    .LSpoolKernelFrame_KernelWidth, 56
        .equ    .LSpoolKernelFrame_InputBase, 64
        .equ    .LSpoolKernelFrame_InputWidth, 72
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `InputBase`

```
        .equ    .LSpoolKernelFrame_KernelWidth, 56
        .equ    .LSpoolKernelFrame_InputBase, 64
        .equ    .LSpoolKernelFrame_InputWidth, 72
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `InputStride`

```

    rbp - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `InputWidth`

```
        .equ    .LSpoolKernelFrame_InputBase, 64
        .equ    .LSpoolKernelFrame_InputWidth, 72
        .equ    .LSpoolKernelFrame_DilatedInputWidt...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `input`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## J

### `jae`

```
        cmp     rbx,r14                     # (Input - InputBase) >= InputWidth?
        jae     .L\PoolingType\().\OutputCount\().SkipOverPadding
.en...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `jnz`

```
        dec     rax                         # decrement columns remaining
        jnz     .L\PoolingType\().\OutputCount\().ProcessNextColumn
        ...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## K

### `KernelFrame`

```

        .equ    .LSpoolKernelFrame_BroadcastValue, -8
        .equ    .LSpoolKernelFrame_SavedR12, 0
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `keep`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `kernels`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## L

### `LSpoolKernelFrame_BroadcastValue`

```

        .equ    .LSpoolKernelFrame_BroadcastValue, -8
        .equ    .LSpoolKernelFrame_SavedR12, 0
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_DilatedInputWidth`

```
        .equ    .LSpoolKernelFrame_InputWidth, 72
        .equ    .LSpoolKernelFrame_DilatedInputWidth, 80
        .equ    .LSpoolKernelFrame_OutputCo...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_InputBase`

```
        .equ    .LSpoolKernelFrame_KernelWidth, 56
        .equ    .LSpoolKernelFrame_InputBase, 64
        .equ    .LSpoolKernelFrame_InputWidth, 72
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_InputWidth`

```
        .equ    .LSpoolKernelFrame_InputBase, 64
        .equ    .LSpoolKernelFrame_InputWidth, 72
        .equ    .LSpoolKernelFrame_DilatedInputWidt...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_KernelHeight`

```
        .equ    .LSpoolKernelFrame_ReturnAddress, 40
        .equ    .LSpoolKernelFrame_KernelHeight, 48
        .equ    .LSpoolKernelFrame_KernelWidt...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_KernelWidth`

```
        .equ    .LSpoolKernelFrame_KernelHeight, 48
        .equ    .LSpoolKernelFrame_KernelWidth, 56
        .equ    .LSpoolKernelFrame_InputBase, 6...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_OutputCount`

```
        .equ    .LSpoolKernelFrame_DilatedInputWidth, 80
        .equ    .LSpoolKernelFrame_OutputCountLeftPad, 88
        .equ    .LSpoolKernelFrame_...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_OutputCountLeftPad`

```
        .equ    .LSpoolKernelFrame_DilatedInputWidth, 80
        .equ    .LSpoolKernelFrame_OutputCountLeftPad, 88
        .equ    .LSpoolKernelFrame_...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_OutputCountRightPad`

```
        .equ    .LSpoolKernelFrame_OutputCount, 96
        .equ    .LSpoolKernelFrame_OutputCountRightPad, 104

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_ReturnAddress`

```
        .equ    .LSpoolKernelFrame_SavedRbp, 32
        .equ    .LSpoolKernelFrame_ReturnAddress, 40
        .equ    .LSpoolKernelFrame_KernelHeight, ...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_SavedR12`

```
        .equ    .LSpoolKernelFrame_BroadcastValue, -8
        .equ    .LSpoolKernelFrame_SavedR12, 0
        .equ    .LSpoolKernelFrame_SavedR13, 8
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_SavedR13`

```
        .equ    .LSpoolKernelFrame_SavedR12, 0
        .equ    .LSpoolKernelFrame_SavedR13, 8
        .equ    .LSpoolKernelFrame_SavedR14, 16
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_SavedR14`

```
        .equ    .LSpoolKernelFrame_SavedR13, 8
        .equ    .LSpoolKernelFrame_SavedR14, 16
        .equ    .LSpoolKernelFrame_SavedRbx, 24
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_SavedRbp`

```
        .equ    .LSpoolKernelFrame_SavedRbx, 24
        .equ    .LSpoolKernelFrame_SavedRbp, 32
        .equ    .LSpoolKernelFrame_ReturnAddress, 40
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelFrame_SavedRbx`

```
        .equ    .LSpoolKernelFrame_SavedR14, 16
        .equ    .LSpoolKernelFrame_SavedRbx, 24
        .equ    .LSpoolKernelFrame_SavedRbp, 32
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_DilatedInputWidth`

```
        .equ    .LSpoolKernelSingleFrame_InputWidth, 80
        .equ    .LSpoolKernelSingleFrame_DilatedInputWidth, 88
        .equ    .LSpoolKernelSi...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_InputBase`

```
        .equ    .LSpoolKernelSingleFrame_KernelWidth, 64
        .equ    .LSpoolKernelSingleFrame_InputBase, 72
        .equ    .LSpoolKernelSingleFra...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_InputWidth`

```
        .equ    .LSpoolKernelSingleFrame_InputBase, 72
        .equ    .LSpoolKernelSingleFrame_InputWidth, 80
        .equ    .LSpoolKernelSingleFram...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_KernelHeight`

```
        .equ    .LSpoolKernelSingleFrame_ParentReturnAddress, 48
        .equ    .LSpoolKernelSingleFrame_KernelHeight, 56
        .equ    .LSpoolKern...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_KernelWidth`

```
        .equ    .LSpoolKernelSingleFrame_KernelHeight, 56
        .equ    .LSpoolKernelSingleFrame_KernelWidth, 64
        .equ    .LSpoolKernelSingle...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_OutputCount`

```
        .equ    .LSpoolKernelSingleFrame_DilatedInputWidth, 88
        .equ    .LSpoolKernelSingleFrame_OutputCountLeftPad, 96
        .equ    .LSpool...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_OutputCountLeftPad`

```
        .equ    .LSpoolKernelSingleFrame_DilatedInputWidth, 88
        .equ    .LSpoolKernelSingleFrame_OutputCountLeftPad, 96
        .equ    .LSpool...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_OutputCountRightPad`

```
        .equ    .LSpoolKernelSingleFrame_OutputCount, 104
        .equ    .LSpoolKernelSingleFrame_OutputCountRightPad, 112

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_ParentReturnAddress`

```
        .equ    .LSpoolKernelSingleFrame_SavedRbp, 40
        .equ    .LSpoolKernelSingleFrame_ParentReturnAddress, 48
        .equ    .LSpoolKernelSi...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_ReturnAddress`

```

        .equ    .LSpoolKernelSingleFrame_ReturnAddress, 0
        .equ    .LSpoolKernelSingleFrame_SavedR12, 8
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_SavedR12`

```
        .equ    .LSpoolKernelSingleFrame_ReturnAddress, 0
        .equ    .LSpoolKernelSingleFrame_SavedR12, 8
        .equ    .LSpoolKernelSingleFram...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_SavedR13`

```
        .equ    .LSpoolKernelSingleFrame_SavedR12, 8
        .equ    .LSpoolKernelSingleFrame_SavedR13, 16
        .equ    .LSpoolKernelSingleFrame_Sa...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_SavedR14`

```
        .equ    .LSpoolKernelSingleFrame_SavedR13, 16
        .equ    .LSpoolKernelSingleFrame_SavedR14, 24
        .equ    .LSpoolKernelSingleFrame_S...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_SavedRbp`

```
        .equ    .LSpoolKernelSingleFrame_SavedRbx, 32
        .equ    .LSpoolKernelSingleFrame_SavedRbp, 40
        .equ    .LSpoolKernelSingleFrame_P...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `LSpoolKernelSingleFrame_SavedRbx`

```
        .equ    .LSpoolKernelSingleFrame_SavedR14, 24
        .equ    .LSpoolKernelSingleFrame_SavedRbx, 32
        .equ    .LSpoolKernelSingleFrame_S...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `layout`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `lea`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `matrix`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `mov`

```
        InitializeKernel \PoolingType\()
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     r8,rdx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `neg`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `negative`

```
        mov     r14,\KernelFrame\()_InputWidth[rsp]
        neg     r13                         # keep negative for lea usage below
.endif
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `next`

```
        jnz     .L\PoolingType\().\OutputCount\().ProcessNextColumn
        add     rcx,rbp                     # advance input to next row
.if \Outpu...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `number`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## O

### `OutputCount`

```
        .equ    .LSpoolKernelFrame_DilatedInputWidth, 80
        .equ    .LSpoolKernelFrame_OutputCountLeftPad, 88
        .equ    .LSpoolKernelFrame_...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `other`

```
    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `output`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## P

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `PostProcessBlock`

```
.L\PoolingType\().\OutputCount\().HandlePostProcessing:
        PostProcessBlock \PoolingType\(), \OutputCount\()

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `ProcessNextColumn`

```

.L\PoolingType\().\OutputCount\().ProcessNextColumn:
.if \OutputCount\() == 1
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `ProcessNextRow`

```

.L\PoolingType\().\OutputCount\().ProcessNextRow:
        mov     rax,r12
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `ProcessOutputCountN`

```

        .macro ProcessOutputCountN KernelFrame, PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `padding`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `parameter`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `pooling`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `pop`

```

        pop     r12
        pop     r13
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `produce`

```
    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `prologue`

```

    This macro generates the common prologue code for the pooling kernels.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## R

### `r11`

```
        mov     rcx,rdi
        mov     r11,\KernelFrame\()_KernelHeight[rsp]
        mov     r12,\KernelFrame\()_KernelWidth[rsp]
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `r12`

```
        push    r13
        push    r12

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `r13`

```
        push    r14
        push    r13
        push    r12
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `r14`

```
        push    rbx
        push    r14
        push    r13
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rax`

```
.L\PoolingType\().\OutputCount\().ProcessNextRow:
        mov     rax,r12

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rbx`

```
        push    rbp
        push    rbx
        push    r14
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rcx`

```
        mov     r8,rdx
        mov     r9,rcx
        mov     rdx,rsi
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rdi`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rdx`

```
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     r8,rdx
        mov     r9,rcx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `register`

```
        InitializeKernel \PoolingType\()
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     r8,rdx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `remaining`

```
        add     rcx,r9                      # advance input by dilation width
        dec     rax                         # decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `ret`

```
        pop     rbp
        ret

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `row`

```
        jnz     .L\PoolingType\().\OutputCount\().ProcessNextColumn
        add     rcx,rbp                     # advance input to next row
.if \Outpu...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rsi`

```
        mov     r9,rcx
        mov     rdx,rsi

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `rsp`

```
        mov     rcx,rdi
        mov     r11,\KernelFrame\()_KernelHeight[rsp]
        mov     r12,\KernelFrame\()_KernelWidth[rsp]
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## S

### `SkipOverPadding`

```
        cmp     rbx,r14                     # (Input - InputBase) >= InputWidth?
        jae     .L\PoolingType\().\OutputCount\().SkipOverPadding
.en...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `SpoolKernelCommon`

```

    SpoolKernelCommon.h

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `SpoolKernelEntry`

```

        .macro SpoolKernelEntry PoolingType

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `SpoolKernelExit`

```

        .macro SpoolKernelExit

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Stack`

```
//
// Stack frame layout for the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `StrideWidth`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `see`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `shuffle`

```
        InitializeKernel \PoolingType\()
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     r8,rdx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `sized`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\PoolingType\()...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `special`

```

    OutputCount=1 generates special case code to handle padding blocks. All
    other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `sub`

```
.if \OutputCount\() == 1
        sub     r13,\KernelFrame\()_DilatedInputWidth[rsp]
                                            # advance input base t...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `test`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\PoolingType\()...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `type`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `usage`

```
        InitializeKernel \PoolingType\()
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     r8,rdx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## V

### `vector`

```

    This macro generates code to compute pooling for a vector of input blocks
    to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## W

### `Win64`

```
        InitializeKernel \PoolingType\()
        mov     rbp,r8                      # shuffle to Win64 register usage
        mov     r8,rdx
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)

### `width`

```
.L\PoolingType\().\OutputCount\().SkipOverPadding:
        add     rcx,r9                      # advance input by dilation width
        dec     rax  ...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


## Z

### `zero`

```
        ClearBlock \PoolingType\(), \OutputCount\()
        test    r11,r11                     # zero sized kernel?
        jz      .L\PoolingType\()...
```

[↑ Back to docs](SpoolKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
