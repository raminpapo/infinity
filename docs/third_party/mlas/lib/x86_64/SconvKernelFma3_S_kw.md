# Keywords Index: SconvKernelFma3.S

**Source:** `third_party/mlas/lib/x86_64/SconvKernelFma3.S`
**Total Keywords:** 175

---


## A

### `AVX`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `above`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above
        jz...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `accumulators`

```

    ymm0-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `add`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `address`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `advance`

```
        lea     rax,[r9*2+r9]
        add     rdi,rax                     # advance input by 3 elements
        sub     r10,3
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `any`

```
//
// Process the output blocks that do not include any padding.
//
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## B

### `BiasFilter`

```
        SconvKernelFunction Nchw, 8, Fma3
        SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
        SconvKernelDepthwiseFunction 8, Fma3
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `buffer`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## C

### `ComputeBlock`

```

        .macro ComputeBlock KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `call`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleFma3Filter\FilterCount\()

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `cmp`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCountRightPadAndRemaining
        cmp     r10,2
        jb      .L\KernelType\().\Filter...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `code`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `compute`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `convolution`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `correct`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above
        jz...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## D

### `DWORD`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vb...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Depthwise`

```

.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `DilationWidth`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `description`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## E

### `EmitIfCount2GE`

```
        EmitIfCountGE \FilterCount\(), 1, "vmovups ymm12,YMMWORD PTR [rdx+\VectorOffset\()]"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `EmitIfCountGE`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \Ou...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ExitKernel`

```
        add     r10,\KernelFrame\()_OutputCountRightPad[rsp]
        jz      .L\KernelType\().ExitKernel
        call    MlasConv\KernelType\()FloatSi...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `elements`

```
    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `else`

```
        EmitIfCountGE \OutputCount\(), 3, "vfmadd231ps ymm8,ymm12,YMMWORD PTR [rcx+r9*2]"
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcasts...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `end`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 3, "vfmadd231ps ymm11,ymm15,ymm12"
.endif
.endif
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `endif`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 3, "vfmadd231ps ymm11,ymm15,ymm12"
.endif
.endif
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## F

### `FilterCount`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `FilterStride`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `FloatSingleFma3Filter`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleFma3Filter\FilterCount\()

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Fma3`

```

    SconvKernelFma3.s

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `filter`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `function`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `fused`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## G

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `generated`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `generates`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `InputStride`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ifeqs`

```

.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `implementation`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `input`

```

    BroadcastOffset - Supplies the byte offset from the input buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `instructions`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## J

### `jae`

```
        sub     r10,3
        jae     .L\KernelType\().\FilterCount\().ProcessNextOutputCountBy3

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `jmp`

```
        ProcessPointwiseOutputCountN Fma3, 8, \FilterCount\(), 2
        jmp     .LPointwise.ExitKernel

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## K

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `KernelType`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `kernel`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## L

### `LPointwise`

```
        sub     r10,3
        jb      .LPointwise.\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `lea`

```
        ProcessOutputCountN Fma3, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 3
        lea     rax,[r9*2+r9]
        add     rdi,rax        ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `left`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `MlasConv`

```
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleFma3Filter\FilterCount\()

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `mov`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `multiply`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Nchw`

```

        SconvKernelFunction Nchw, 8, Fma3
        SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Nchwc`

```
        SconvKernelFunction Nchw, 8, Fma3
        SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
        SconvKernelDepthwiseFunction 8, Fma3
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `not`

```
//
// Process the output blocks that do not include any padding.
//
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `number`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## O

### `OutputCount`

```

    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision convolution
    operation.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `output`

```
    This macro multiplies and accumulates for FilterCount by OutputCount block
    of the output buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `over`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above
        jz...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## P

### `PTR`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Process`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessFilterCountN`

```

        .macro ProcessFilterCountN KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessNextOutputCountBy3`

```

.L\KernelType\().\FilterCount\().ProcessNextOutputCountBy3:
        ProcessOutputCountN Fma3, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 3
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessOutputCount`

```
        test    r10,r10
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCount
        call    MlasConv\KernelType\()FloatSingleFma3Filte...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessOutputCountN`

```
.L\KernelType\().\FilterCount\().ProcessNextOutputCountBy3:
        ProcessOutputCountN Fma3, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 3
 ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessOutputCountRightPadAndRemaining`

```
        add     r10,3                       # correct for over-subtract above
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCountRight...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessPointwiseFilterCountN`

```

        .macro ProcessPointwiseFilterCountN FilterCount

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessPointwiseOutputCountN`

```
.LPointwise.\FilterCount\().ProcessNextOutputCountBy3:
        ProcessPointwiseOutputCountN Fma3, 8, \FilterCount\(), 3
        lea     rax,[r9*2+r9]
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessRemainingOutputCount`

```
        sub     r10,3
        jb      .L\KernelType\().\FilterCount\().ProcessRemainingOutputCount

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ProcessRemainingOutputCount1`

```
        cmp     r10,2
        jb      .LPointwise.\FilterCount\().ProcessRemainingOutputCount1
        ProcessPointwiseOutputCountN Fma3, 8, \FilterCo...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `padding`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `parameter`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `plus`

```

    rbx - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `pointwise`

```
    This macro generates code to compute the convolution for a specified number
    of filter rows for a pointwise convolution.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## R

### `r10`

```

        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `r12`

```

    r12 - Supplies the address of the filter buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `r15`

```

    r15 - Supplies the InputStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rax`

```
        ProcessOutputCountN Fma3, \KernelFrame\(), \KernelType\(), 8, \FilterCount\(), 3
        lea     rax,[r9*2+r9]
        add     rdi,rax        ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rbp`

```

    rbp - Supplies the DilationWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rbx`

```

    rbx - Supplies the address of the filter buffer plus 2 * FilterStride.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rcx`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rdi`

```

    rdi - Supplies the address of the input buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the filter buffer.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `remaining`

```
//
// Process the output blocks that include right padding plus any remaining output
// blocks from above.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rsi`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `rsp`

```

        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## S

### `SconvKernelAvxCommon`

```
#include "asmmacro.h"
#include "SconvKernelAvxCommon.h"

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `SconvKernelDepthwiseFunction`

```
        SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
        SconvKernelDepthwiseFunction 8, Fma3
        SconvKernelPointwiseFunction Fma3, BiasFil...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `SconvKernelFma3`

```

    SconvKernelFma3.s

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `SconvKernelFunction`

```

        SconvKernelFunction Nchw, 8, Fma3
        SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `SconvKernelPointwiseFunction`

```
        SconvKernelDepthwiseFunction 8, Fma3
        SconvKernelPointwiseFunction Fma3, BiasFilter

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `StrideWidth`

```

    r9 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `Supplies`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `see`

```

    rsi - Supplies the FilterStride parameter (see function description).

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `specified`

```

    This macro generates code to compute the convolution for a specified number
    of filter rows.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `sub`

```
        mov     r10,\KernelFrame\()_OutputCount[rsp]
        sub     r10,3
        jb      .L\KernelType\().\FilterCount\().ProcessRemainingOutputCoun...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `subtract`

```
.L\KernelType\().\FilterCount\().ProcessRemainingOutputCount:
        add     r10,3                       # correct for over-subtract above
        jz...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision convolution
    operation.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `test`

```
        mov     r10,\KernelFrame\()_OutputCountLeftPad[rsp]
        test    r10,r10
        jz      .L\KernelType\().\FilterCount\().ProcessOutputCoun...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `that`

```
//
// Process the output blocks that include left padding.
//
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `type`

```

    KernelType - Supplies the type of kernel to be generated.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `uses`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter buffer to fetch
        elements.
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `vbroadcastss`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vb...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `vfmadd231ps`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \Ou...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `vmovups`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## W

### `when`

```

    rsi - Supplies the FilterStride parameter (see function description) when
        KernelType!=Depthwise. Supplies the address of the filter buffe...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


## Y

### `YMMWORD`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm0`

```

    ymm0-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm1`

```

    ymm0-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm10`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 2, "vfmadd231ps ymm6,ymm14,ymm12"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm11`

```

    ymm0-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm12`

```
.ifeqs "\KernelType\()","Depthwise"
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD ...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm13`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vb...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm14`

```
        EmitIfCountGE \OutputCount\(), 1, "vbroadcastss ymm13,DWORD PTR [rcx+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 2, "vbroadca...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm15`

```
        EmitIfCountGE \OutputCount\(), 2, "vbroadcastss ymm14,DWORD PTR [rcx+r9+\BroadcastOffset\()]"
        EmitIfCountGE \OutputCount\(), 3, "vbroa...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm2`

```
        EmitIfCountGE \FilterCount\(), 2, "vfmadd231ps ymm1,ymm13,YMMWORD PTR [rdx+rsi+\VectorOffset\()]"
        EmitIfCountGE \FilterCount\(), 3, "v...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm3`

```
        EmitIfCountGE \FilterCount\(), 3, "vfmadd231ps ymm2,ymm13,YMMWORD PTR [rbx+\VectorOffset\()]"
        EmitIfCountGE \FilterCount\(), 4, "vfmad...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm4`

```
        EmitIfCountGE \OutputCount\(), 1, "vfmadd231ps ymm0,ymm12,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputCount\(), 2, "vfmadd231ps ymm4,ymm12...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm5`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "vfmadd231ps ymm1,ymm13,ymm12"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm6`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vfmadd231ps ymm2,ymm13,ymm12"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm7`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vfmadd231ps ymm3,ymm13,ymm12"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm8`

```
        EmitIfCountGE \OutputCount\(), 2, "vfmadd231ps ymm4,ymm12,YMMWORD PTR [rcx+r9]"
        EmitIfCountGE \OutputCount\(), 3, "vfmadd231ps ymm8,ym...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)

### `ymm9`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 2, "vfmadd231ps ymm5,ymm14,ymm12"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\...
```

[↑ Back to docs](SconvKernelFma3_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
