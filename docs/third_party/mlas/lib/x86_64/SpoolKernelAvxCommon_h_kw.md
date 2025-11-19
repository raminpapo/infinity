# Keywords Index: SpoolKernelAvxCommon.h

**Source:** `third_party/mlas/lib/x86_64/SpoolKernelAvxCommon.h`
**Total Keywords:** 184

---


## A

### `AVX`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `AVX512F`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ActualKernelSize`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `AverageIncludePad`

```
    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `above`

```
.L\PoolingType\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `accounted`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `add`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `address`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `advance`

```

    InputStride (r8) - Supplies the length in bytes to advance the input buffer to
        the next input row.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `after`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `any`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `apply`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `are`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## B

### `band`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `base`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `based`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `biased`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `blocked`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `blocks`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `bounds`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `buffer`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `but`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `bytes`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `call`

```
        jz      .L\PoolingType\().ProcessOutputCount
        call    MlasPool\PoolingType\()FloatSingle\Isa\()

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `code`

```

    This macro generates code for the inner pooling kernel.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `compute`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `correct`

```
.L\PoolingType\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `count`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `current`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `DilatedInputWidth`

```

    DilatedInputWidth - Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `DilationWidth`

```

    DilationWidth (rcx) - Supplies the length in bytes of the blocked dilation
        width.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `dec`

```
        add     rdi,r8                      # advance input by 1 element
        dec     r10                         # decrement output count remainin...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `decrement`

```
        add     rdi,r8                      # advance input by 1 element
        dec     r10                         # decrement output count remainin...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `dilation`

```

    DilationWidth (rcx) - Supplies the length in bytes of the blocked dilation
        width.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `dimension`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `dimensions`

```
    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `does`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## E

### `ExitKernel`

```
        add     r10,.LSpoolKernelFrame_OutputCountRightPad[rsp]
        jz      .L\PoolingType\().ExitKernel
        call    MlasPool\PoolingType\()Fl...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `edge`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `element`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `elements`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `FloatKernel`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `FloatSingle`

```
        jz      .L\PoolingType\().ProcessOutputCount
        call    MlasPool\PoolingType\()FloatSingle\Isa\()

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `filter`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `following`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `from`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `function`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## G

### `Generate`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `generates`

```

    This macro generates code for the inner pooling kernel.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## H

### `handling`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `height`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `helpers`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## I

### `Input`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `InputBase`

```

    InputBase - Supplies the address of the valid input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `InputStride`

```

    InputStride (r8) - Supplies the length in bytes to advance the input buffer to
        the next input row.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `InputWidth`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `include`

```

#include "SpoolKernelCommon.h"

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `including`

```
    DilatedInputWidth - Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `inner`

```

    This macro generates code for the inner pooling kernel.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `input`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `instruction`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `involving`

```
//
// Generate out-of-band helpers for handling output blocks involving padding.
//
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## J

### `jae`

```
        sub     r10,3
        jae     .L\PoolingType\().ProcessNextOutputCountBy3

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `jnz`

```
        dec     r10                         # decrement output count remaining
        jnz     MlasPool\PoolingType\()FloatSingle\Isa\()
        ret
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## K

### `KernelHeight`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `KernelWidth`

```

    KernelWidth - Supplies the width of the kernel to apply.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `kernels`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## L

### `LSpoolKernelFrame`

```
.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `LSpoolKernelFrame_OutputCount`

```
.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `LSpoolKernelFrame_OutputCountLeftPad`

```
.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `LSpoolKernelFrame_OutputCountRightPad`

```
.L\PoolingType\().ProcessOutputCountRightPad:
        add     r10,.LSpoolKernelFrame_OutputCountRightPad[rsp]
        jz      .L\PoolingType\().ExitKe...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `LSpoolKernelSingleFrame`

```
MlasPool\PoolingType\()FloatSingle\Isa\():
        ProcessOutputCountN .LSpoolKernelSingleFrame, \PoolingType\(), 1
        add     rdi,r8            ...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `lea`

```
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
        lea     rax,[r8*2+r8]
        add     rdi,rax                     # advance...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `left`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `length`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `less`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `MlasPool`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `may`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `more`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `mov`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `next`

```
    InputStride (r8) - Supplies the length in bytes to advance the input buffer to
        the next input row.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `not`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `number`

```

    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## O

### `Output`

```

    Output (rsi) - Supplies the address of the output buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `OutputCount`

```

    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `OutputCountLeftPad`

```

    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `OutputCountRightPad`

```

    OutputCountRightPad - Supplies the number of output elements that include
        one or more padding elements from the right edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `one`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `order`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `original`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `out`

```

Routine Description:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `outer`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `output`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `over`

```
.L\PoolingType\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## P

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ProcessNextOutputCountBy3`

```

.L\PoolingType\().ProcessNextOutputCountBy3:
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ProcessOutputCount`

```

.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ProcessOutputCountLeftPad`

```

.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ProcessOutputCountN`

```
.L\PoolingType\().ProcessNextOutputCountBy3:
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
        lea     rax,[r8*2+r8]
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ProcessOutputCountRightPad`

```

.L\PoolingType\().ProcessOutputCountRightPad:
        add     r10,.LSpoolKernelFrame_OutputCountRightPad[rsp]
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ProcessRemainingOutputCount`

```
        sub     r10,3
        jb      .L\PoolingType\().ProcessRemainingOutputCount

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `padding`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `parameter`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `pooling`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `r10`

```
.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rax`

```
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 3
        lea     rax,[r8*2+r8]
        add     rdi,rax                     # advance...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rcx`

```

    DilationWidth (rcx) - Supplies the length in bytes of the blocked dilation
        width.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rdx`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `region`

```
        current input buffer address in bounds and not in the left or right
        width padding region.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `remaining`

```
        add     rdi,r8                      # advance input by 1 element
        dec     r10                         # decrement output count remainin...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `removing`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `ret`

```
        jnz     MlasPool\PoolingType\()FloatSingle\Isa\()
        ret

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `routine`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `row`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rows`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rsi`

```

    Output (rsi) - Supplies the address of the output buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `rsp`

```
.L\PoolingType\().ProcessOutputCountLeftPad:
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## S

### `SpoolKernelAvxCommon`

```

    SpoolKernelAvxCommon.h

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `SpoolKernelCommon`

```

#include "SpoolKernelCommon.h"

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `SpoolKernelEntry`

```

        SpoolKernelEntry \PoolingType\()

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `SpoolKernelExit`

```
        vzeroupper
        SpoolKernelExit

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `SpoolKernelFunction`

```

        .macro SpoolKernelFunction PoolingType, Isa

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `StrideWidth`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `set`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `similar`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `size`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `stride`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `sub`

```
        mov     r10,.LSpoolKernelFrame_OutputCount[rsp]
        sub     r10,3
        jb      .L\PoolingType\().ProcessRemainingOutputCount
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `subtract`

```
.L\PoolingType\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## T

### `The`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `This`

```

    This module contains common kernel macros and structures for the single
    precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `test`

```
        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        test    r10,r10
        jz      .L\PoolingType\().ProcessOutputCount
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `than`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `that`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `these`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `type`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `used`

```
    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `valid`

```

    InputBase - Supplies the address of the valid input buffer.

```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `validate`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `vzeroupper`

```
.L\PoolingType\().ExitKernel:
        vzeroupper
        SpoolKernelExit
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


## W

### `width`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)

### `with`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
