# Keywords Index: SpoolKernelSse2.S

**Source:** `third_party/mlas/lib/x86_64/SpoolKernelSse2.S`
**Total Keywords:** 227

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `ActualKernelSize`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `AverageExcludePad`

```
    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `AverageIncludePad`

```

.ifeqs "\PoolingType\()","AverageIncludePad"
        cvtsi2ss xmm5,r9
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `accessed`

```

    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `accounted`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `across`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `actual`

```
    xmm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
        Po...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `add`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `addps`

```
.else
        addps   xmm0,XMMWORD PTR [rcx]
        addps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `address`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `advance`

```
        movups  XMMWORD PTR [rdx+16],xmm1
        add     rdx,8*4                     # advance output by 1 nchw8c block

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `after`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `and`

```
    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `any`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `apply`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `appropriate`

```
    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `are`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SpoolKernelCommon.h"
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## B

### `base`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `based`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `biased`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `block`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `blocked`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `bounds`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `broadcasted`

```

    xmm5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `buffer`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `but`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `bytes`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `ComputeBlock`

```

    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `clear`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `cleared`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `code`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `compute`

```

    xmm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `computed`

```

    xmm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `containing`

```

    xmm5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `convert`

```
        xorps   xmm4,xmm4
        cvtsi2ss xmm4,rsi                   # convert valid block counter
        shufps xmm4,xmm4,0
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `counter`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `current`

```
        with the following InputWidth parameter in order to validate that the
        current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `cvtsi2ss`

```
.ifeqs "\PoolingType\()","AverageIncludePad"
        cvtsi2ss xmm5,r9
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `DilatedInputWidth`

```

    DilatedInputWidth - Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `DilationWidth`

```

    DilationWidth (rcx) - Supplies the length in bytes of the blocked dilation
        width.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `dec`

```
        add     rdi,r8                      # advance input by 1 element
        dec     r10
        jnz     .L\PoolingType\().ProcessNextOutputCount
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `description`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `dilation`

```

    DilationWidth (rcx) - Supplies the length in bytes of the blocked dilation
        width.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `dimension`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `dimensions`

```
    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `divide`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `divps`

```
        shufps xmm4,xmm4,0
        divps  xmm0,xmm4
        divps  xmm1,xmm4
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `does`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## E

### `ExitKernel`

```
        add     r10,.LSpoolKernelFrame_OutputCountRightPad[rsp]
        jz      .L\PoolingType\().ExitKernel

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `eax`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     eax,0xFF7FFFFF
        movd    xmm5,eax
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `edge`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `element`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `elements`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `else`

```
        movaps  xmm1,xmm5
.else
        xorps   xmm0,xmm0
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `end`

```
        shufps  xmm5,xmm5,0
.endif

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `endif`

```
        shufps  xmm5,xmm5,0
.endif

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `FloatKernel`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `For`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `filter`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `float`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `following`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `from`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `function`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## G

### `Generate`

```
//
// Generate the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `generates`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## H

### `height`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `InitializeKernel`

```

        .macro InitializeKernel PoolingType

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Input`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `InputBase`

```

    InputBase - Supplies the address of the valid input buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `InputStride`

```

    InputStride (r8) - Supplies the length in bytes to advance the input buffer to
        the next input row.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `InputWidth`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `ifeqs`

```

.ifeqs "\PoolingType\()","Maximum"
        mov     eax,0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `inc`

```

#include "asmmacro.h"
#include "SpoolKernelCommon.h"
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SpoolKernelCommon.h"
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `including`

```
    DilatedInputWidth - Supplies the length in bytes to advance the input base
        buffer to the next input row including dilation.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `increment`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        inc     rsi                         # increment valid block counter
.endif
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `initialize`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `inner`

```

    This macro generates code for the inner pooling kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `input`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `instruction`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `intermediates`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## J

### `jnz`

```
        dec     r10
        jnz     .L\PoolingType\().ProcessNextOutputCount

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## K

### `KernelHeight`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `KernelWidth`

```

    KernelWidth - Supplies the width of the kernel to apply.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## L

### `LSpoolKernelFrame`

```

        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        add     r10,.LSpoolKernelFrame_OutputCount[rsp]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `LSpoolKernelFrame_OutputCount`

```

        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        add     r10,.LSpoolKernelFrame_OutputCount[rsp]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `LSpoolKernelFrame_OutputCountLeftPad`

```

        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        add     r10,.LSpoolKernelFrame_OutputCount[rsp]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `LSpoolKernelFrame_OutputCountRightPad`

```
        add     r10,.LSpoolKernelFrame_OutputCount[rsp]
        add     r10,.LSpoolKernelFrame_OutputCountRightPad[rsp]
        jz      .L\PoolingType...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `left`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `length`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `less`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Maximum`

```

.ifeqs "\PoolingType\()","Maximum"
        mov     eax,0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `MlasPool`

```

        FUNCTION_ENTRY MlasPool\PoolingType\()FloatKernel\Isa\()

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SpoolKernelCommon.h"
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `maxps`

```
.ifeqs "\PoolingType\()","Maximum"
        maxps   xmm0,XMMWORD PTR [rcx]
        maxps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `may`

```

    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any pad...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `minimum`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `more`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `mov`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     eax,0xFF7FFFFF
        movd    xmm5,eax
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `movaps`

```
.ifeqs "\PoolingType\()","Maximum"
        movaps  xmm0,xmm5
        movaps  xmm1,xmm5
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `movd`

```
        mov     eax,0xFF7FFFFF
        movd    xmm5,eax
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `movups`

```

        movups  XMMWORD PTR [rdx],xmm0
        movups  XMMWORD PTR [rdx+16],xmm1
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `nchw8c`

```
        movups  XMMWORD PTR [rdx+16],xmm1
        add     rdx,8*4                     # advance output by 1 nchw8c block

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `next`

```
    InputStride (r8) - Supplies the length in bytes to advance the input buffer to
        the next input row.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `non`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `not`

```
        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `number`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## O

### `Otherwise`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `OutputCount`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `OutputCountLeftPad`

```

    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `OutputCountRightPad`

```

    OutputCountRightPad - Supplies the number of output elements that include
        one or more padding elements from the right edge.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `one`

```
    OutputCountLeftPad - Supplies the number of output elements that include
        one or more padding elements from the left edge.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision pooling
    operation.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `order`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `original`

```

    ActualKernelSize (r9) - Supplies the size of the kernel based on the original
        kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `outer`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## P

### `PTR`

```
.ifeqs "\PoolingType\()","Maximum"
        maxps   xmm0,XMMWORD PTR [rcx]
        maxps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `PostProcessBlock`

```

        .macro PostProcessBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `ProcessNextOutputCount`

```

.L\PoolingType\().ProcessNextOutputCount:
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 1
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `ProcessOutputCountN`

```
.L\PoolingType\().ProcessNextOutputCount:
        ProcessOutputCountN .LSpoolKernelFrame, \PoolingType\(), 1
        add     rdi,r8                   ...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `padding`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `parameter`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `pooling`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `process`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `r10`

```

        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        add     r10,.LSpoolKernelFrame_OutputCount[rsp]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rcx`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the output buffer.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `region`

```
        current input buffer address in bounds and not in the left or right
        width padding region.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `registers`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `removing`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `reset`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `routine`

```

    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `row`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rows`

```
    This routine is the inner kernel to compute pooling for the elements of an
    output row for a set of filter rows.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rsi`

```

    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `rsp`

```

        mov     r10,.LSpoolKernelFrame_OutputCountLeftPad[rsp]
        add     r10,.LSpoolKernelFrame_OutputCount[rsp]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## S

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `SpoolKernelCommon`

```
#include "asmmacro.h"
#include "SpoolKernelCommon.h"

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `SpoolKernelEntry`

```

        SpoolKernelEntry \PoolingType\()

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `SpoolKernelExit`

```
.L\PoolingType\().ExitKernel:
        SpoolKernelExit

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `SpoolKernelFunction`

```

        .macro SpoolKernelFunction PoolingType, Isa

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `SpoolKernelSse2`

```

    SpoolKernelSse2.s

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Sse`

```

    SpoolKernelSse2.s

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `StrideWidth`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `sample`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `see`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `set`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `shufps`

```
        movd    xmm5,eax
        shufps  xmm5,xmm5,0
.endif
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `similar`

```

        This parameter is similar to the Input parameter, but does not include
        the padding blocks for the left width dimension. This paramete...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `size`

```

    xmm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `store`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `stride`

```

    StrideWidth (rdx) - Supplies the length in bytes of the blocked stride width.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `sum`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## T

### `The`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `than`

```
    KernelHeight - Supplies the height of the kernel to apply. This height may
        be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `that`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `these`

```
        dimension. The address is not biased to include padding rows for the
        left height dimension  these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `type`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `update`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `used`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `valid`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `validate`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `value`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `vector`

```

    xmm5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## W

### `width`

```

        The address is biased to include padding blocks for the left width
        dimension. The address is not biased to include padding rows for t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `with`

```
        the padding blocks for the left width dimension. This parameter is used
        with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## X

### `XMMWORD`

```
.ifeqs "\PoolingType\()","Maximum"
        maxps   xmm0,XMMWORD PTR [rcx]
        maxps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `xmm0`

```

    xmm0-xmm1 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `xmm1`

```

    xmm0-xmm1 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `xmm4`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        xorps   xmm4,xmm4
        cvtsi2ss xmm4,rsi                   # convert valid block counter
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `xmm5`

```
        mov     eax,0xFF7FFFFF
        movd    xmm5,eax
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `xor`

```
.else
        xorps   xmm0,xmm0
        xorps   xmm1,xmm1
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)

### `xorps`

```
.else
        xorps   xmm0,xmm0
        xorps   xmm1,xmm1
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


## Z

### `zero`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
