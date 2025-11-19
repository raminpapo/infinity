# Keywords Index: SconvKernelAvx.S

**Source:** `third_party/mlas/lib/x86_64/SconvKernelAvx.S`
**Total Keywords:** 210

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Avx`

```

    SconvKernelAvx.S

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `above`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,2                       # correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `accumulated`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `accumulators`

```

    ymm0-ymm7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `activation`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `add`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `add_immed`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 3, "vmovups YMMWORD PTR [rbx+rax+64],ymm11"
        add_immed r8,\OutputCount\()*8*4    # ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `address`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `advance`

```
        ProcessOutputCountN Avx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
        lea     rdi,[rdi+r9*2]              # advance input by...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `after`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `any`

```
//
// Process the output blocks that do not include any padding.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## B

### `BiasFilter`

```
        SconvKernelFunction Nchw, 8, Avx
        SconvKernelFunction Nchwc, 8, Avx, BiasFilter
        SconvKernelDepthwiseFunction 8, Avx
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `bias`

```
//
// Test if the bias buffer should be accumulated with the output block.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `buffer`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## C

### `ComputeBlock`

```

        .macro ComputeBlock KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `call`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleAvxFilter\FilterCount\()

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `code`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `contents`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `convolution`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `correct`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,2                       # correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## D

### `DWORD`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vb...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Depthwise`

```

.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `DilationWidth`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `defined`

```
        .globl  MlasConvPostProcessFloatAvxFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
        .hidden MlasConvPostProcessFloat...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `description`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## E

### `EmitIfCount2GE`

```
        EmitIfCountGE \FilterCount\(), 1, "vmovups ymm12,YMMWORD PTR [rdx+\VectorOffset\()]"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `EmitIfCountGE`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputC...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ExitKernel`

```
        add     r10,\KernelFrame\()_OutputCountRightPad[rsp]
        jz      .L\KernelType\().ExitKernel
        call    MlasConv\KernelType\()FloatSi...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `elements`

```
    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `else`

```
        EmitIfCountGE \OutputCount\(), 2, "vaddps ymm4,ymm4,ymm9"
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `end`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 2, "vaddps ymm7,ymm7,ymm11"
.endif
.endif
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `endif`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 2, "vaddps ymm7,ymm7,ymm11"
.endif
.endif
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `endr`

```
            PostProcessBlock \FilterCount\(), \OutputCount\()
        .endr
        .endr
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `executed`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `existing`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## F

### `FilterCount`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `FilterStride`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `FloatSingleAvxFilter`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleAvxFilter\FilterCount\()

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `filter`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `function`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `fused`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## G

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `generates`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `globl`

```

        .globl  MlasConvPostProcessFloatAvxFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## H

### `has`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `hidden`

```
#if !defined(__APPLE__)
        .hidden MlasConvPostProcessFloatAvxFilter\FilterCount\()Output\OutputCount\()
#endif
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `InputStride`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ifeqs`

```

.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `inner`

```

    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `input`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `irp`

```

        .irp    FilterCount, 1, 2, 3, 4
        .irp    OutputCount, 1, 2, 3
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## J

### `jae`

```
        sub     r10,2
        jae     .L\KernelType\().\FilterCount\().ProcessNextOutputCountBy2

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## L

### `LPointwise`

```
        sub     r10,2
        jb      .LPointwise.\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `LPostProcessBlock`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
   ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `lea`

```
        ProcessOutputCountN Avx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
        lea     rdi,[rdi+r9*2]              # advance input by...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `left`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `MlasConv`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleAvxFilter\FilterCount\()

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `MlasConvPostProcessFloatAvxFilter`

```

        .globl  MlasConvPostProcessFloatAvxFilter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `MlasConvPostProcessFloatFma3Filter`

```

        .globl  MlasConvPostProcessFloatFma3Filter\FilterCount\()Output\OutputCount\()
#if !defined(__APPLE__)
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `mov`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Nchw`

```

        SconvKernelFunction Nchw, 8, Avx
        SconvKernelFunction Nchwc, 8, Avx, BiasFilter
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Nchwc`

```
        SconvKernelFunction Nchw, 8, Avx
        SconvKernelFunction Nchwc, 8, Avx, BiasFilter
        SconvKernelDepthwiseFunction 8, Avx
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `nchw8c`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 3, "vmovups YMMWORD PTR [rbx+rax+64],ymm11"
        add_immed r8,\OutputCount\()*8*4    # ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `not`

```
//
// Process the output blocks that do not include any padding.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `number`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## O

### `Output`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `OutputCount`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision convolution
    operation.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `output`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `over`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,2                       # correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## P

### `PTR`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `PostProcessBlock`

```

        .macro PostProcessBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Process`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessFilterCountN`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessNextOutputCountBy2`

```

.L\KernelType\().\FilterCount\().ProcessNextOutputCountBy2:
        ProcessOutputCountN Avx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessOutputCount`

```
        test    r10,r10
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleAvxFilter...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessOutputCountN`

```
.L\KernelType\().\FilterCount\().ProcessNextOutputCountBy2:
        ProcessOutputCountN Avx, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 2
  ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessOutputCountRightPadAndRemaining`

```

.L\KernelType\().\FilterCount\().ProcessOutputCountRightPadAndRemaining:
        add     r10,\KernelFrame\()_OutputCountRightPad[rsp]
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessPointwiseFilterCountN`

```

        .macro ProcessPointwiseFilterCountN FilterCount

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessPointwiseOutputCountN`

```
.LPointwise.\FilterCount\().ProcessNextOutputCountBy2:
        ProcessPointwiseOutputCountN Avx, 8, \FilterCount\(), 2
        lea     rdi,[rdi+r9*2] ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ProcessRemainingOutputCount`

```
        sub     r10,2
        jb      .L\KernelType\().\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `padding`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `parameter`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `plus`

```

    rbx - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `pointwise`

```
    This macro generates code to compute the convolution for a specified number
    of filter rows for a pointwise convolution.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## R

### `ReLU`

```
//
// Test for fused ReLU activation.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `r10`

```

        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `r12`

```

    r12 - Supplies the address of the filter buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `r15`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rax`

```
.if \FilterCount\() > 2
        lea     rbx,[r8+rax*2]              # compute output plus 2 rows
.endif
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rbp`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rbx`

```

    rbx - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rcx`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rdi`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the filter buffer.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `remaining`

```
//
// Process the output blocks that include right padding plus any remaining output
// blocks from above.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ret`

```
        add_immed r8,\OutputCount\()*8*4    # advance output by N nchw8c blocks
        ret

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rsi`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `rsp`

```

        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## S

### `SconvKernelAvx`

```

    SconvKernelAvx.S

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SconvKernelAvxCommon`

```
#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SconvKernelDepthwiseFunction`

```
        SconvKernelFunction Nchwc, 8, Avx, BiasFilter
        SconvKernelDepthwiseFunction 8, Avx
        SconvKernelPointwiseFunction Avx, BiasFilter
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SconvKernelFunction`

```

        SconvKernelFunction Nchw, 8, Avx
        SconvKernelFunction Nchwc, 8, Avx, BiasFilter
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SconvKernelPointwiseFunction`

```
        SconvKernelDepthwiseFunction 8, Avx
        SconvKernelPointwiseFunction Avx, BiasFilter

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SkipAccumulateOutput`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipAccumulateOutput
   ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SkipBiasAddition`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipBiasAddition
.if \Output...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `SkipReluActivation`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
       ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `StrideWidth`

```

    r9 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `Supplies`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `see`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `should`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `specified`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `stores`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `sub`

```
        mov     r10,\KernelFrame\()_OutputCount[rsp]
        sub     r10,2
        jb      .L\KernelType\().\FilterCount\().ProcessRemainingOutputCoun...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `subtract`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,2                       # correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## T

### `Test`

```
//
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `test`

```
        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        test    r10,r10
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCoun...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `that`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `then`

```
    This macro generates code to process an output block after the inner
    convolution kernel has executed and then stores the output block to the
 ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `vaddps`

```
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputCount\(), 1, "vaddps ymm0,ymm0,ymm8"
    ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `vbroadcastss`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vb...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `vmaxps`

```
        vxorps  xmm15,xmm15,xmm15
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vmaxps ymm0,ymm15,ymm0"
        EmitIfCount2GE \Filt...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `vmovups`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `vmulps`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputC...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `vxorps`

```
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
        vxorps  xmm15,xmm15,xmm15
        EmitIfCount2GE \Filter...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## W

### `when`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `with`

```
// Test if the existing contents of the output buffer should be accumulated
// with the output block.
//
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## X

### `xmm15`

```
        jz      .LPostProcessBlock.\FilterCount\().\OutputCount\().SkipReluActivation
        vxorps  xmm15,xmm15,xmm15
        EmitIfCount2GE \Filter...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


## Y

### `YMMWORD`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm0`

```

    ymm0-ymm7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm1`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm10`

```
        EmitIfCountGE \FilterCount\(), 2, "vaddps ymm1,ymm1,ymm9"
        EmitIfCountGE \FilterCount\(), 3, "vmulps ymm10,ymm13,YMMWORD PTR [rbx+\Vect...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm11`

```
        EmitIfCountGE \FilterCount\(), 3, "vaddps ymm2,ymm2,ymm10"
        EmitIfCountGE \FilterCount\(), 4, "vmulps ymm11,ymm13,YMMWORD PTR [rbx+rsi+...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm12`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm13`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vb...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm14`

```
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vbroadca...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm15`

```
        EmitIfCountGE \FilterCount\(), 3, "vmovups ymm14,YMMWORD PTR [rcx+64]"
        EmitIfCountGE \FilterCount\(), 4, "vmovups ymm15,YMMWORD PTR [r...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm2`

```
        EmitIfCountGE \FilterCount\(), 3, "vmulps ymm10,ymm13,YMMWORD PTR [rbx+\VectorOffset\()]"
        EmitIfCountGE \FilterCount\(), 3, "vaddps ym...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm3`

```
        EmitIfCountGE \FilterCount\(), 4, "vmulps ymm11,ymm13,YMMWORD PTR [rbx+rsi+\VectorOffset\()]"
        EmitIfCountGE \FilterCount\(), 4, "vaddp...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm4`

```
        EmitIfCountGE \OutputCount\(), 2, "vmulps ymm9,ymm12,YMMWORD PTR [rcx+r9]"
        EmitIfCountGE \OutputCount\(), 2, "vaddps ymm4,ymm4,ymm9"
....
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm5`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 2, "vmulps ymm11,ymm14,ymm12"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm6`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 2, "vmulps ymm9,ymm14,ymm12"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 2...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm7`

```

    ymm0-ymm7 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm8`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vmulps ymm8,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputC...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)

### `ymm9`

```
        EmitIfCountGE \OutputCount\(), 1, "vaddps ymm0,ymm0,ymm8"
        EmitIfCountGE \OutputCount\(), 2, "vmulps ymm9,ymm12,YMMWORD PTR [rcx+r9]"
 ...
```

[↑ Back to docs](SconvKernelAvx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
