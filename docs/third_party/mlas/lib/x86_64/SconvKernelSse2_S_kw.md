# Keywords Index: SconvKernelSse2.S

**Source:** `third_party/mlas/lib/x86_64/SconvKernelSse2.S`
**Total Keywords:** 193

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `accumulated`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `accumulators`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `activation`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `add`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `add_immed`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "movups XMMWORD PTR [rbx+rax+16],xmm7"
        add_immed r8,\OutputCount\()*8*4    # ad...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `addps`

```
        mulps   xmm8,xmm10
        addps   xmm0,xmm8
        mulps   xmm9,xmm11
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `address`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `advance`

```
        ProcessOutputCountN Sse, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 1
        add     rdi,r9                      # advance input by...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `after`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SconvKernelCommon.h"
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## B

### `BiasFilter`

```
        SconvKernelFunction Nchw, 8, Sse
        SconvKernelFunction Nchwc, 8, Sse, BiasFilter
        SconvKernelDepthwiseFunction 8, Sse
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `bias`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `block`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `buffer`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlock KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `clear`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `code`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `contents`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `convolution`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## D

### `DWORD`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "movss xmm12,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 1, "shufps xm...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Depthwise`

```

.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `DilationWidth`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `dec`

```
        add     rdi,r9                      # advance input by 1 element
        dec     r10
        jnz     .L\KernelType\().\FilterCount\().ProcessN...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `defined`

```
        .globl  MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
        .hidden MlasConvPostProcessFloat...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `description`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## E

### `EmitIfCount2GE`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorps xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorp...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `EmitIfCountGE`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "movss xmm12,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 1, "shufps xm...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `element`

```
    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `elements`

```
    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `else`

```
        addps   xmm1,xmm9
.else
        EmitIfCountGE \OutputCount\(), 1, "movss xmm12,DWORD PTR [rcx+\BroadcastOffset\()]"
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `endif`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "addps xmm7,xmm9"
.endif

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `endr`

```
            PostProcessBlock \FilterCount\(), \OutputCount\()
        .endr
        .endr
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `executed`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `existing`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## F

### `FilterCount`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `FilterStride`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `filter`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `function`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `fused`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## G

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `generates`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `globl`

```

        .globl  MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## H

### `has`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `hidden`

```
#if !defined(__APPLE__)
        .hidden MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#endif
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `InputStride`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ifeqs`

```

.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SconvKernelCommon.h"
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `inner`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `input`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `irp`

```

        .irp    FilterCount, 1, 2, 3, 4
        .irp    OutputCount, 1
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## J

### `jnz`

```
        dec     r10
        jnz     .L\KernelType\().\FilterCount\().ProcessNextOutputCount

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## L

### `LPointwise`

```

.LPointwise.\FilterCount\().ProcessNextOutputCount:
        ProcessPointwiseOutputCountN Sse, 8, \FilterCount\(), 1
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `LPostProcessBlock`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
   ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `lea`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `MlasConvPostProcessFloatSseFilter`

```

        .globl  MlasConvPostProcessFloatSseFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SconvKernelCommon.h"
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `maxps`

```
        xorps   xmm15,xmm15
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "maxps xmm0,xmm15"
        EmitIfCount2GE \FilterCount\(), ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `mov`

```
.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `movss`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "movss xmm12,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 1, "shufps xm...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `movups`

```
.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `mulps`

```
        movups  xmm11,XMMWORD PTR [rcx+16]
        mulps   xmm8,xmm10
        addps   xmm0,xmm8
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Nchw`

```

        SconvKernelFunction Nchw, 8, Sse
        SconvKernelFunction Nchwc, 8, Sse, BiasFilter
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Nchwc`

```
        SconvKernelFunction Nchw, 8, Sse
        SconvKernelFunction Nchwc, 8, Sse, BiasFilter
        SconvKernelDepthwiseFunction 8, Sse
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `nchw8c`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "movups XMMWORD PTR [rbx+rax+16],xmm7"
        add_immed r8,\OutputCount\()*8*4    # ad...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `number`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## O

### `Output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `OutputCount`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision convolution
    operation.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## P

### `PTR`

```
.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `PostProcessBlock`

```

        .macro PostProcessBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ProcessFilterCountN`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ProcessNextOutputCount`

```

.L\KernelType\().\FilterCount\().ProcessNextOutputCount:
        ProcessOutputCountN Sse, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 1
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ProcessOutputCountN`

```
.L\KernelType\().\FilterCount\().ProcessNextOutputCount:
        ProcessOutputCountN Sse, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 1
     ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ProcessPointwiseFilterCountN`

```

        .macro ProcessPointwiseFilterCountN FilterCount

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ProcessPointwiseOutputCountN`

```
.LPointwise.\FilterCount\().ProcessNextOutputCount:
        ProcessPointwiseOutputCountN Sse, 8, \FilterCount\(), 1
        add     rdi,r9            ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `parameter`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `plus`

```

    rbx - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `pointwise`

```
    This macro generates code to compute the convolution for a specified number
    of filter rows for a pointwise convolution.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## R

### `ReLU`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `r10`

```

        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        add     r10,\KernelFrame\()_OutputCount[rsp]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `r12`

```

    r12 - Supplies the address of the filter buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `r15`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rax`

```
.if \FilterCount\() > 2
        lea     rbx,[r8+rax*2]              # compute output plus 2 rows
.endif
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rbp`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rbx`

```

    rbx - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rcx`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rdi`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the filter buffer.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `ret`

```
        add_immed r8,\OutputCount\()*8*4    # advance output by N nchw8c blocks
        ret

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rsi`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `rsp`

```

        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        add     r10,\KernelFrame\()_OutputCount[rsp]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## S

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SconvKernelCommon`

```
#include "asmmacro.h"
#include "SconvKernelCommon.h"

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SconvKernelDepthwiseFunction`

```
        SconvKernelFunction Nchwc, 8, Sse, BiasFilter
        SconvKernelDepthwiseFunction 8, Sse
        SconvKernelPointwiseFunction Sse, BiasFilter
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SconvKernelFunction`

```

        SconvKernelFunction Nchw, 8, Sse
        SconvKernelFunction Nchwc, 8, Sse, BiasFilter
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SconvKernelPointwiseFunction`

```
        SconvKernelDepthwiseFunction 8, Sse
        SconvKernelPointwiseFunction Sse, BiasFilter

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SconvKernelSse2`

```

    SconvKernelSse2.s

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SkipAccumulateOutput`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
   ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SkipBiasAddition`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
        Emi...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `SkipReluActivation`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
       ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Sse`

```

    SconvKernelSse2.s

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `StrideWidth`

```

    r9 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `Supplies`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `see`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `should`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `shufps`

```
        EmitIfCountGE \OutputCount\(), 1, "movss xmm12,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 1, "shufps xmm12,xm...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `specified`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `stores`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## T

### `Test`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `test`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `then`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## W

### `when`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `with`

```
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
//
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


## X

### `XMMWORD`

```
.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm0`

```

    xmm0-xmm7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm1`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorps xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorps...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm10`

```
        movups  xmm9,XMMWORD PTR [rdx+16]
        movups  xmm10,XMMWORD PTR [rcx]
        movups  xmm11,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm11`

```
        movups  xmm10,XMMWORD PTR [rcx]
        movups  xmm11,XMMWORD PTR [rcx+16]
        mulps   xmm8,xmm10
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm12`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "movss xmm12,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 1, "shufps xm...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm13`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "movups xmm12,XMMWORD PTR [rbx]"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCoun...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm14`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "movups xmm13,XMMWORD PTR [rbx+16]"
        EmitIfCount2GE \FilterCount\(), 4, \OutputC...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm15`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "movups xmm14,XMMWORD PTR [rbx+rax]"
        EmitIfCount2GE \FilterCount\(), 4, \Output...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm2`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorps xmm1,xmm1"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "xorps...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm3`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "xorps xmm2,xmm2"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "xorps...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm4`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "xorps xmm3,xmm3"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "xorps...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm5`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "xorps xmm4,xmm4"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "xorps...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm6`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "xorps xmm5,xmm5"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "xorps...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm7`

```

    xmm0-xmm7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm8`

```
.ifeqs "\KernelType\()","Depthwise"
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xmm9`

```
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
        movups  xmm10,XMMWORD PTR [rcx]
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)

### `xorps`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorps xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "xorp...
```

[↑ Back to docs](SconvKernelSse2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
