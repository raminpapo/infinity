# Keywords Index: SpoolKernelAvx.S

**Source:** `third_party/mlas/lib/x86_64/SpoolKernelAvx.S`
**Total Keywords:** 160

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ActualKernelSize`

```

    r9 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `AverageExcludePad`

```
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
        mov     rax,.LSpo...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `AverageIncludePad`

```
        PoolingType=AverageExcludePad, else the actual kernel size, if
        PoolingType=AverageIncludePad.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Avx`

```

    SpoolKernelAvx.s

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `accessed`

```

    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `across`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `actual`

```
    ymm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
        Po...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `add_immed`

```
        EmitIfCountGE \OutputCount\(), 3, "vmovups YMMWORD PTR [rdx+16*4],ymm2"
        add_immed rdx,\OutputCount\()*8*4   # advance output by N nchw...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `address`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `advance`

```
        EmitIfCountGE \OutputCount\(), 3, "vmovups YMMWORD PTR [rdx+16*4],ymm2"
        add_immed rdx,\OutputCount\()*8*4   # advance output by N nchw...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `and`

```
    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `appropriate`

```
    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `are`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SpoolKernelAvxCommon.h"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## B

### `block`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `broadcasted`

```

    ymm5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `buffer`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ComputeBlock`

```

    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `cases`

```
// blocks. OutputCount=1 generates code to count the number of blocks accessed by
// ComputeBlock. Other cases use the kernel size computed by Initial...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `clear`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `cleared`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `code`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `computed`

```

    ymm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `containing`

```

    ymm5 - Supplies a vector containing the minimum float value broadcasted,
        if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `convert`

```
        vxorps  xmm4,xmm4,xmm4
        vcvtsi2ss xmm4,xmm4,rsi             # convert valid block counter
        vshufps xmm4,xmm4,xmm4,0
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `count`

```
.if \OutputCount\() == 1
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `counter`

```
.if \OutputCount\() == 1
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## D

### `DWORD`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LS...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `default`

```
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `description`

```

    r9 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `divide`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `divisor`

```
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## E

### `EmitIfCountGE`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "vmovaps ymm0,ymm5"
        EmitIfCountGE \OutputCount\(), 2, "vmovaps ym...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `else`

```
        vbroadcastss ymm5,DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp]
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divi...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `end`

```
        vcvtsi2ss xmm5,xmm5,r9
.endif
        vshufps xmm5,xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `endif`

```
        vcvtsi2ss xmm5,xmm5,r9
.endif
        vshufps xmm5,xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## F

### `For`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `float`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `function`

```

    r9 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## G

### `Generate`

```
//
// Generate the pooling kernels.
//
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `generates`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `InitializeKernel`

```

        .macro InitializeKernel PoolingType

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ifeqs`

```

.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `imul`

```
        mov     rax,.LSpoolKernelFrame_KernelHeight[rsp]
        imul    rax,.LSpoolKernelFrame_KernelWidth[rsp]
        vcvtsi2ss xmm5,xmm5,rax
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `inc`

```

#include "asmmacro.h"
#include "SpoolKernelAvxCommon.h"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SpoolKernelAvxCommon.h"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `increment`

```
.if \OutputCount\() == 1
        inc     rsi                         # increment valid block counter
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `initialize`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `input`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `intermediates`

```

    This macro generates code to clear the pooling intermediates.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## L

### `LSpoolKernelFrame_BroadcastValue`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LS...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `LSpoolKernelFrame_KernelHeight`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        mov     rax,.LSpoolKernelFrame_KernelHeight[rsp]
        imul    rax,.LSpoolKernelFrame_KernelWid...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `LSpoolKernelFrame_KernelWidth`

```
        mov     rax,.LSpoolKernelFrame_KernelHeight[rsp]
        imul    rax,.LSpoolKernelFrame_KernelWidth[rsp]
        vcvtsi2ss xmm5,xmm5,rax
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `lacks`

```
        vshufps xmm5,xmm5,xmm5,0
        vinsertf128 ymm5,ymm5,xmm5,1        # AVX lacks "vbroadcastss ymm5,xmm5"
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Maximum`

```

.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SpoolKernelAvxCommon.h"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `minimum`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `mov`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LS...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `nchw8c`

```
        EmitIfCountGE \OutputCount\(), 3, "vmovups YMMWORD PTR [rdx+16*4],ymm2"
        add_immed rdx,\OutputCount\()*8*4   # advance output by N nchw...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `non`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `number`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## O

### `Other`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Otherwise`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `OutputCount`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision pooling
    operation.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## P

### `PTR`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LS...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `PoolingType`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `PostProcessBlock`

```

        .macro PostProcessBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `padding`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `parameter`

```

    r9 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `pooling`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `process`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## R

### `rax`

```
.ifeqs "\PoolingType\()","AverageExcludePad"
        mov     rax,.LSpoolKernelFrame_KernelHeight[rsp]
        imul    rax,.LSpoolKernelFrame_KernelWid...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `rcx`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the output buffer.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `registers`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `reset`

```
.if \OutputCount\() == 1
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `rsi`

```

    rsi - Supplies the number of blocks accessed by ComputeBlock, if
        PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `rsp`

```
.ifeqs "\PoolingType\()","Maximum"
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LS...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## S

### `SpoolKernelAvx`

```

    SpoolKernelAvx.s

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `SpoolKernelAvxCommon`

```
#include "asmmacro.h"
#include "SpoolKernelAvxCommon.h"

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `SpoolKernelFunction`

```

        SpoolKernelFunction Maximum, Avx
        SpoolKernelFunction AverageExcludePad, Avx
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Store`

```
//
// Store the output block in the output buffer.
//
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `StrideWidth`

```

    r8 - Supplies the StrideWidth parameter (see function description).

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `Supplies`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `sample`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `see`

```

    r9 - Supplies the ActualKernelSize parameter (see function description).

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `set`

```

    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to z...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `size`

```

    ymm5 - Supplies the kernel size computed by InitializeKernel, if
        PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `store`

```

    This macro generates code to process and store the pooling intermediates.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `string`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `sum`

```
//
// If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
// blocks. OutputCount=1 generates code to count the number of blo...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision pooling
    operation.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `type`

```

    PoolingType - Supplies the pooling type string.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `update`

```

    This macro generates code to sample the input buffer and update the pooling
    intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `use`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `used`

```

    This macro generates code to initialize registers used across the kernel.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## V

### `vaddps`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vaddps ymm0,ymm0,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputCount\(), 2, "vaddps ymm1,ymm1,YMMWO...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `valid`

```
.if \OutputCount\() == 1
        xor     rsi,rsi                     # reset valid block counter
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `value`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vbroadcastss`

```
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp]...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vcvtsi2ss`

```
        imul    rax,.LSpoolKernelFrame_KernelWidth[rsp]
        vcvtsi2ss xmm5,xmm5,rax
.else
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vdivps`

```
        vinsertf128 ymm4,ymm4,xmm4,1        # AVX lacks "vbroadcastss ymm4,xmm4"
        vdivps  ymm0,ymm0,ymm4
.else
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vector`

```
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vinsertf128`

```
        vshufps xmm5,xmm5,xmm5,0
        vinsertf128 ymm5,ymm5,xmm5,1        # AVX lacks "vbroadcastss ymm5,xmm5"
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vmaxps`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "vmaxps ymm0,ymm0,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputCount\(...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vmovaps`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "vmovaps ymm0,ymm5"
        EmitIfCountGE \OutputCount\(), 2, "vmovaps ym...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vmovups`

```

        EmitIfCountGE \OutputCount\(), 1, "vmovups YMMWORD PTR [rdx],ymm0"
        EmitIfCountGE \OutputCount\(), 2, "vmovups YMMWORD PTR [rdx+8*4],y...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vshufps`

```
.endif
        vshufps xmm5,xmm5,xmm5,0
        vinsertf128 ymm5,ymm5,xmm5,1        # AVX lacks "vbroadcastss ymm5,xmm5"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `vxorps`

```
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## X

### `xmm0`

```
.else
        EmitIfCountGE \OutputCount\(), 1, "vxorps xmm0,xmm0,xmm0"
        EmitIfCountGE \OutputCount\(), 2, "vxorps xmm1,xmm1,xmm1"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `xmm1`

```
        EmitIfCountGE \OutputCount\(), 1, "vxorps xmm0,xmm0,xmm0"
        EmitIfCountGE \OutputCount\(), 2, "vxorps xmm1,xmm1,xmm1"
        EmitIfCoun...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `xmm2`

```
        EmitIfCountGE \OutputCount\(), 2, "vxorps xmm1,xmm1,xmm1"
        EmitIfCountGE \OutputCount\(), 3, "vxorps xmm2,xmm2,xmm2"
.endif
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `xmm4`

```
.if \OutputCount\() == 1
        vxorps  xmm4,xmm4,xmm4
        vcvtsi2ss xmm4,xmm4,rsi             # convert valid block counter
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `xmm5`

```
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `xor`

```
.else
        vxorps  xmm5,xmm5,xmm5              # initialize default divisor vector
.ifeqs "\PoolingType\()","AverageExcludePad"
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## Y

### `YMMWORD`

```
.ifeqs "\PoolingType\()","Maximum"
        EmitIfCountGE \OutputCount\(), 1, "vmaxps ymm0,ymm0,YMMWORD PTR [rcx]"
        EmitIfCountGE \OutputCount\(...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ymm0`

```

    ymm0-ymm2 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ymm1`

```
        EmitIfCountGE \OutputCount\(), 1, "vmovaps ymm0,ymm5"
        EmitIfCountGE \OutputCount\(), 2, "vmovaps ymm1,ymm5"
        EmitIfCountGE \Out...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ymm2`

```

    ymm0-ymm2 - Supplies the pooling intermediates.

```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ymm4`

```
        vshufps xmm4,xmm4,xmm4,0
        vinsertf128 ymm4,ymm4,xmm4,1        # AVX lacks "vbroadcastss ymm4,xmm4"
        vdivps  ymm0,ymm0,ymm4
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)

### `ymm5`

```
        mov     DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp],0xFF7FFFFF
        vbroadcastss ymm5,DWORD PTR .LSpoolKernelFrame_BroadcastValue[rsp]...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


## Z

### `zero`

```
    For PoolingType==Maximum, the pooling intermediates are set to the minimum
    float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
