# Keywords Index: ConvSymKernelAvx2.S

**Source:** `third_party/mlas/lib/x86_64/ConvSymKernelAvx2.S`
**Total Keywords:** 418

---


## A

### `ABI`

```
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx                      # shuffle registers to Windows ABI
        mov...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `AVX`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `AVX2`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `AccumReg`

```

    AccumReg - Supplies the register to accumulate into.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Apply`

```
//
// Apply the bias and convert the block accumulators to intermediate float values.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `AssembleAvxVnni`

```
#include "ConvSymKernelCommon.h"
#include "AssembleAvxVnni.h"

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Avx2`

```

    ConvSymKernelAvx2.asm

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `AvxVnni`

```
#include "ConvSymKernelCommon.h"
#include "AssembleAvxVnni.h"

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `above`

```
.LProcessRemainingBlocks\@:
        add     rax,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `access`

```
    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `accumulate`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `accumulator`

```

    Vec1Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `accumulators`

```

    ymm4-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `add`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `additional`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `address`

```

    rdx - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `advance`

```
        ComputeBlock \Isa\(),\RowCount\(),3*64,12
        add     r10,4*4                     # advance input base address
        add     rdx,4*16*4 ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `also`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `and`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `apply`

```
// Offset each value by the per-channel bias value, convert to floating point,
// and apply the output scale.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `are`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `asm`

```

    ConvSymKernelAvx2.asm

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## B

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `base`

```

    r10 - Supplies the address of the base of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `batches`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `bias`

```

    ymm0 - Supplies the integer bias vector.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `bit`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `blank`

```

    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `block`

```
    This macro generates code to multiply and accumulate a single row of the
    output block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `blocks`

```
.LComputeBlockLoopDone\@:
        dec     r9                          # decrement input blocks remaining
        jnz     .LProcessNextInputBlock\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `bpl`

```
.LProcessNextInputBlock\@:
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      .LInputIndirection\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `broadcast`

```

    ymm2 - Supplies the broadcast value loaded from the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `broadcasted`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `buffer`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `bytes`

```
//
// Pack with saturation and store 16 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## C

### `ChannelCount`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ChannelOffset`

```

    ChannelOffset (r9) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Channels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Clip`

```
//
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlock Isa, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ComputeBlockLoop`

```

        .macro ComputeBlockLoop Isa, RowCount, UnrollLoop

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ConvSymDepthwiseKernelFunction`

```

        .macro ConvSymDepthwiseKernelFunction Isa

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ConvSymKernelAvx2`

```

    ConvSymKernelAvx2.asm

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ConvSymKernelCommon`

```
#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
#include "AssembleAvxVnni.h"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ConvSymKernelFunction`

```

        .macro ConvSymKernelFunction Isa

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Convert`

```

        .macro ConvertAccumulatorToFloatRegList RegList

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ConvertAccumulatorToFloatRegList`

```

        .macro ConvertAccumulatorToFloatRegList RegList

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ConvertFloatToIntegerRegList`

```

        .macro ConvertFloatToIntegerRegList RegList

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `cell`

```

    This macro generates code to multiply and accumulate a single cell of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `channel`

```

    rax - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `channels`

```

    rax - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `clear`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `clip`

```

    ymm0 - Supplies the broadcasted minimum clip float value.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `cmovb`

```
        cmp     ebx,2
        cmovb   r11,r10                     # use first row if output count is small
        cmovbe  r12,r10
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `cmovbe`

```
        cmovb   r11,r10                     # use first row if output count is small
        cmovbe  r12,r10
        cmp     ebx,4
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `cmp`

```
.else
        vpcmpeqw ymm12,ymm12,ymm12          # generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              # generate 256-b...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `code`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `controlling`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `convert`

```

    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `converting`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `convolution`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `correct`

```
.LProcessRemainingBlocks\@:
        add     rax,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `count`

```

        This implementation requires the count to be a multiple of 4.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `counts`

```
//
// Process the tail output counts out of line with a reduced block size.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `covered`

```
//
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## D

### `DWORD`

```
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
        EmitIfCountGE \RowCount\(),1,"vpbroadcastd ymm2,DWORD PTR [r10+\BroadcastOffset\()]...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `DepthwiseMultiplyAccumulateCell`

```

        .macro DepthwiseMultiplyAccumulateCellAvx2 AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `DepthwiseMultiplyAccumulateCellAvx2`

```

        .macro DepthwiseMultiplyAccumulateCellAvx2 AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `DepthwiseMultiplyAccumulateCellAvxVnni`

```

        .macro DepthwiseMultiplyAccumulateCellAvxVnni AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `data`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `dec`

```
        add     rdx,4*16*4                  # advance filter address
        sub     rax,4*4                     # decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `decrement`

```
        add     rdx,4*16*4                  # advance filter address
        sub     rax,4*4                     # decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `deltas`

```
        add     rcx,8                       # advance indirection buffer address
        sub     r11,r10                     # compute deltas from bas...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `depthwise`

```

    This macro generates code for the inner kernel to compute a depthwise
    convolution for the elements of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `directly`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## E

### `EmitForEachRegister`

```

        EmitForEachRegister "\RegList\()","vpaddd \RegItem\(),\RegItem\(),ymm0"
        EmitForEachRegister "\RegList\()","vcvtdq2ps \RegItem\(),\Reg...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `EmitIfCountGE`

```
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
        EmitIfCountGE \RowCount\(),1,"vpbroadcastd ymm2,DWORD PTR [r10+\BroadcastOffset\()]...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Every`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `each`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ebp`

```
        mov     rsi,.LConvSymKernelFrame_InputChannels[rsp]
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        vpxor   xmm4,x...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ebx`

```
        lea     rdi,[r9*8]
        mov     ebx,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        mov     rsi,.LConvSymKernelFrame_InputChannels[...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `effectively`

```
//
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col tra...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `either`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `element`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `else`

```
        This implementation requires the count to be in the range 1 to 6.
.else
        This implementation requires the count to be in the range 1 to...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `endif`

```
        jz      .LComputeBlockLoopExit\@
.endif

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasConvSymKernel\Isa\()

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Filter`

```

    Filter (rsi) - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `filter`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `first`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `flags`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `float`

```
    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `floating`

```
//
// Offset each value by the per-channel bias value, convert to floating point,
// and apply the output scale.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `for`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `fourth`

```
    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `from`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## G

### `GEMM`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `generate`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `generates`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `grouped`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## H

### `high`

```

    Vec2Reg - Supplies the high block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## I

### `INT_MAX`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `INT_MIN`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Im2Col`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Input`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `InputChannels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ifeqs`

```

.ifeqs "\UnrollLoop\()","UnrollLoop"
        sub     rax,4*4
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `implementation`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `implements`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `improve`

```
    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `indirection`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `inner`

```

    This macro generates code for the inner kernel to compute a convolution
    for the elements of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `input`

```

    ymm2 - Supplies the broadcast value loaded from the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `instruction`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `instructions`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `integer`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `integers`

```

    This macro generates code to convert float values to 32-bit integers in the
    range 0 to 255.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `intermediate`

```

    ymm3 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `into`

```

    AccumReg - Supplies the register to accumulate into.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `iteration`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## J

### `jae`

```
        sub     rax,4*4                     # decrement elements remaining
        jae     .LComputeBlockBy4Loop\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `jbe`

```
        cmp     ebx,2                       # output count <= 2?
        jbe     .LComputeBlockLoopBy2\@
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `jmp`

```
        mov     r10,rcx
        jmp     .LComputeBlockLoopStart\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `jnz`

```
        sub     rax,4                       # decrement elements remaining
        jnz     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## K

### `KernelFlags`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `KernelSize`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `keeps`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `kernel`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## L

### `LBroadcastScaleValue`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LBroadcastScaleValue\@
        vmovups ymm1,YMMWORD PTR [r9]       # load lo...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        ComputeBlock \Isa\(),\RowCount\(),0*64,0
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        ComputeBlock \Isa\(),\RowCount\(),0*64,0
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockLoopBy2`

```
        cmp     ebx,2                       # output count <= 2?
        jbe     .LComputeBlockLoopBy2\@
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockLoopBy4`

```
        cmp     ebx,4                       # output count <= 4?
        jbe     .LComputeBlockLoopBy4\@
        ComputeBlockLoop \Isa\(),6,UnrollLoop
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockLoopDone`

```

.LComputeBlockLoopDone\@:
        dec     r9                          # decrement input blocks remaining
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockLoopExit`

```
        add     rax,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
.endif
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LComputeBlockLoopStart`

```
        mov     r10,rcx
        jmp     .LComputeBlockLoopStart\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymDepthwiseKernelFrame_ChannelOffset`

```
        mov     .LConvSymDepthwiseKernelFrame_Channels[rsp],r8
        mov     .LConvSymDepthwiseKernelFrame_ChannelOffset[rsp],r9
        mov     r8,...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymDepthwiseKernelFrame_Channels`

```

        mov     .LConvSymDepthwiseKernelFrame_Channels[rsp],r8
        mov     .LConvSymDepthwiseKernelFrame_ChannelOffset[rsp],r9
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymDepthwiseKernelFrame_KernelFlags`

```
        mov     rax,.LConvSymDepthwiseKernelFrame_ChannelOffset[rsp]
        mov     ebp,DWORD PTR .LConvSymDepthwiseKernelFrame_KernelFlags[rsp]
    ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymDepthwiseKernelFrame_OutputCount`

```
        lea     rdi,[r9*8]
        mov     ebx,DWORD PTR .LConvSymDepthwiseKernelFrame_OutputCount[rsp]
        mov     rsi,.LConvSymDepthwiseKernelFr...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymDepthwiseKernelFrame_PostProcessParams`

```

        mov     rdx,.LConvSymDepthwiseKernelFrame_PostProcessParams[rsp]
        mov     rcx,.LConvSymPostProcessParams_Bias[rdx]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedR13`

```
        push    r13
        sub     rsp,.LConvSymDepthwiseKernelFrame_SavedR13

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_ChannelCount`

```
        mov     rsi,.LConvSymKernelFrame_OutputChannels[rsp]
        mov     r11d,DWORD PTR .LConvSymKernelFrame_ChannelCount[rsp]
        mov     rcx...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_InputChannels`

```

        mov     .LConvSymKernelFrame_InputChannels[rsp],r8
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_KernelFlags`

```
        mov     rsi,.LConvSymKernelFrame_InputChannels[rsp]
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        vpxor   xmm4,x...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_OutputChannels`

```
        mov     .LConvSymKernelFrame_InputChannels[rsp],r8
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx         ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_OutputCount`

```
        lea     rdi,[r9*8]
        mov     ebx,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        mov     rsi,.LConvSymKernelFrame_InputChannels[...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_PostProcessParams`

```

        mov     rdx,.LConvSymKernelFrame_PostProcessParams[rsp]
        mov     rsi,.LConvSymKernelFrame_OutputChannels[rsp]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_SavedR13`

```
        push    r13
        sub     rsp,.LConvSymKernelFrame_SavedR13
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_SavedR14`

```
.ifeqs "\Isa\()","AvxVnni"
        mov     .LConvSymKernelFrame_SavedR14[rsp],r14
        mov     .LConvSymKernelFrame_SavedR15[rsp],r15
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymKernelFrame_SavedR15`

```
        mov     .LConvSymKernelFrame_SavedR14[rsp],r14
        mov     .LConvSymKernelFrame_SavedR15[rsp],r15
.endif
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymPostProcessParams_Bias`

```
        mov     r11d,DWORD PTR .LConvSymKernelFrame_ChannelCount[rsp]
        mov     rcx,.LConvSymPostProcessParams_Bias[rdx]
        mov     r9,.LCo...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymPostProcessParams_MaximumValue`

```
        vbroadcastss ymm0,DWORD PTR .LConvSymPostProcessParams_MinimumValue[rdx]
        vbroadcastss ymm1,DWORD PTR .LConvSymPostProcessParams_Maximu...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymPostProcessParams_MinimumValue`

```
.LConvertFloatsToIntegers\@:
        vbroadcastss ymm0,DWORD PTR .LConvSymPostProcessParams_MinimumValue[rdx]
        vbroadcastss ymm1,DWORD PTR .LCo...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymPostProcessParams_OutputZeroPoint`

```
        vbroadcastss ymm1,DWORD PTR .LConvSymPostProcessParams_MaximumValue[rdx]
        vpbroadcastd ymm2,DWORD PTR .LConvSymPostProcessParams_Output...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvSymPostProcessParams_Scale`

```
        mov     rcx,.LConvSymPostProcessParams_Bias[rdx]
        mov     r9,.LConvSymPostProcessParams_Scale[rdx]
        lea     r10,[rsi*2+rsi]     ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvertFloatsToIntegers`

```
        cmp     r11d,8                      # output single vector?
        jbe     .LConvertFloatsToIntegers\@
        vmovdqu ymm0,YMMWORD PTR [rcx+...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvertHighAccumulatorsToFloat`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LConvertHighAccumulatorsToFloat\@
        vmovups ymm1,YMMWORD PTR [r9+8*4] ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LConvertLowAccumulatorsToFloat`

```
        vmovups ymm1,YMMWORD PTR [r9]       # load low scale vector
        jmp     .LConvertLowAccumulatorsToFloat\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LExitKernel`

```

.LExitKernel\@:
        vzeroupper
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LInputDirect`

```

.LInputDirect\@:
        xor     r10,r10
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LInputIndirection`

```
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      .LInputIndirection\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LProcessNextInputBlock`

```

.LProcessNextInputBlock\@:
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LProcessRemainingBlocks`

```
        sub     rax,4*4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput1By16`

```
        ja      .LStoreQuantizedOutput2By16\@
        jmp     .LStoreQuantizedOutput1By16\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput1By8`

```
        ja      .LStoreQuantizedOutput2By8\@
        jmp     .LStoreQuantizedOutput1By8\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput2By16`

```
        cmp     ebx,1
        ja      .LStoreQuantizedOutput2By16\@
        jmp     .LStoreQuantizedOutput1By16\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput2By8`

```
        cmp     ebx,1
        ja      .LStoreQuantizedOutput2By8\@
        jmp     .LStoreQuantizedOutput1By8\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput3By16`

```
        ja      .LStoreQuantizedOutput4By16\@
        je      .LStoreQuantizedOutput3By16\@
        cmp     ebx,1
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput3By8`

```
        ja      .LStoreQuantizedOutput4By8\@
        je      .LStoreQuantizedOutput3By8\@
        cmp     ebx,1
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput4By16`

```
        cmp     ebx,3
        ja      .LStoreQuantizedOutput4By16\@
        je      .LStoreQuantizedOutput3By16\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput4By8`

```
        cmp     ebx,3
        ja      .LStoreQuantizedOutput4By8\@
        je      .LStoreQuantizedOutput3By8\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput5By16`

```
        ja      .LStoreQuantizedOutput6By16\@
        je      .LStoreQuantizedOutput5By16\@
.endif
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput5By8`

```
        ja      .LStoreQuantizedOutput6By8\@
        je      .LStoreQuantizedOutput5By8\@
.endif
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput6By16`

```
        cmp     ebx,5
        ja      .LStoreQuantizedOutput6By16\@
        je      .LStoreQuantizedOutput5By16\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutput6By8`

```
        cmp     ebx,5
        ja      .LStoreQuantizedOutput6By8\@
        je      .LStoreQuantizedOutput5By8\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutputBy16`

```

.LStoreQuantizedOutputBy16\@:
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `LStoreQuantizedOutputBy8`

```
        cmp     r11d,8                      # output single vector?
        jbe     .LStoreQuantizedOutputBy8\@
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `lea`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `length`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `line`

```
//
// Process the tail output counts out of line with a reduced block size.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `list`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `load`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `loaded`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `loop`

```

    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `low`

```

    Vec1Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
        vmovdqu ymm0,YMMWORD PTR [rcx]      # load low bias vector
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LBroadcas...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MlasConvSymDepthwiseKernel`

```

        FUNCTION_ENTRY MlasConvSymDepthwiseKernel\Isa\()

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MlasConvSymKernel`

```

        FUNCTION_ENTRY MlasConvSymKernel\Isa\()

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Mult1Reg`

```

    Mult1Reg - Supplies the first multiplication operand register. This register
        may be trashed on return.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Mult2Reg`

```

    Mult2Reg - Supplies the second multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MultiplyAccumulateRow`

```

        .macro MultiplyAccumulateRowAvx2 Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MultiplyAccumulateRowAvx2`

```

        .macro MultiplyAccumulateRowAvx2 Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `MultiplyAccumulateRowAvxVnni`

```

        .macro MultiplyAccumulateRowAvxVnni Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `matrix`

```

    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `maximum`

```

    ymm1 - Supplies the broadcasted maximum clip float value.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `may`

```
    Mult1Reg - Supplies the first multiplication operand register. This register
        may be trashed on return.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `minimum`

```

    ymm0 - Supplies the broadcasted minimum clip float value.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `module`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `mov`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+\VectorOffset\()]
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `multiplication`

```

    Mult1Reg - Supplies the first multiplication operand register. This register
        may be trashed on return.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `multiply`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `next`

```
        DepthwiseMultiplyAccumulateCell\Isa\() ymm10,ymm2,ymm0
        add     rdx,rsi                     # advance filter to next kernel
        Dep...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `non`

```

    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## O

### `Offset`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Output`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `OutputChannels`

```

    OutputChannels (r9) - Supplies the number of output channels.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `OutputCount`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `offsets`

```

    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `operand`

```

    Mult1Reg - Supplies the first multiplication operand register. This register
        may be trashed on return.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `operate`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `operation`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `out`

```
    This macro generates code to multiply and accumulate a single row of the
    output block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `output`

```
    This macro generates code to multiply and accumulate a single row of the
    output block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `outside`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `over`

```
.LProcessRemainingBlocks\@:
        add     rax,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## P

### `PTR`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+\VectorOffset\()]
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Pack`

```
//
// Pack with saturation and store 16 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `PostProcessParams`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Process`

```
        sub     rax,4*4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `padding`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `parameter`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `per`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `performance`

```
    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `point`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `pointer`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `points`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `pointwise`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `pop`

```
        add     rsp,.LConvSymKernelFrame_SavedR13
        pop     r13
        pop     r12
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `post`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `process`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `produce`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `produces`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## Q

### `QWORD`

```
.endif
        mov     r10,QWORD PTR [rcx]
        mov     r11,QWORD PTR [r11]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `quantized`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## R

### `RegItem`

```

        EmitForEachRegister "\RegList\()","vpaddd \RegItem\(),\RegItem\(),ymm0"
        EmitForEachRegister "\RegList\()","vcvtdq2ps \RegItem\(),\Reg...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `RegList`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r10`

```

    r10 - Supplies the address of the base of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r11`

```

    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r11d`

```
        mov     rsi,.LConvSymKernelFrame_OutputChannels[rsp]
        mov     r11d,DWORD PTR .LConvSymKernelFrame_ChannelCount[rsp]
        mov     rcx...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r12`

```
        EmitIfCountGE \RowCount\(),2,"MultiplyAccumulateRow\Isa\() ymm6,ymm7"
        EmitIfCountGE \RowCount\(),3,"vpbroadcastd ymm2,DWORD PTR [r10+r...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r13`

```

    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r14`

```
        EmitIfCountGE \RowCount\(),4,"MultiplyAccumulateRow\Isa\() ymm10,ymm11"
        EmitIfCountGE \RowCount\(),5,"vpbroadcastd ymm2,DWORD PTR [r10...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `r15`

```

    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `range`

```
    This macro generates code to convert float values to 32-bit integers in the
    range 0 to 255.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rax`

```

    rax - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rbx`

```
        push    rbp
        push    rbx
        push    r12
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rcx`

```

    KernelSize (rcx) - Supplies the size of the kernel.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rdi`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `reduced`

```
//
// Process the tail output counts out of line with a reduced block size.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `register`

```

    Vec1Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `registers`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `relative`

```

    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `reload`

```
.LComputeBlockLoopStart\@:
        mov     rax,rsi                     # reload input channels
        cmp     ebx,2                       # output co...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `remaining`

```
        add     rdx,4*16*4                  # advance filter address
        sub     rax,4*4                     # decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `repeated`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `requires`

```

        This implementation requires the count to be a multiple of 4.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `results`

```

    ymm3 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `row`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rsi`

```

    Filter (rsi) - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `rsp`

```
        push    r13
        sub     rsp,.LConvSymKernelFrame_SavedR13
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## S

### `Supplies`

```

    Vec1Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `saturation`

```
//
// Pack with saturation and store 16 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `scale`

```

    ymm1 - Supplies the output scale vector.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `scratch`

```

    ymm3 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `second`

```

    ymm1 - Supplies the second vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `set`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `should`

```

    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `shuffle`

```
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx                      # shuffle registers to Windows ABI
        mov...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `single`

```

    This macro generates code to multiply and accumulate a single row of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `sixth`

```
    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `size`

```

    KernelSize (rcx) - Supplies the size of the kernel.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `small`

```
        cmp     ebx,2
        cmovb   r11,r10                     # use first row if output count is small
        cmovbe  r12,r10
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `static_cast`

```

        This is set to static_cast<float>(0 - ZeroPointValue).

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `store`

```
//
// Pack with saturation and store 16 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `sub`

```
.ifeqs "\UnrollLoop\()","UnrollLoop"
        sub     rax,4*4
        jb      .LProcessRemainingBlocks\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `subtract`

```
.LProcessRemainingBlocks\@:
        add     rax,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `such`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `symmetric`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## T

### `The`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `These`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `This`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `tail`

```
//
// Process the tail output counts out of line with a reduced block size.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `tensor`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `test`

```
.LProcessNextInputBlock\@:
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      .LInputIndirection\@
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `then`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `this`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `through`

```
    r11-r13 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through fourth rows.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `times`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `transform`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `trashed`

```
    Mult1Reg - Supplies the first multiplication operand register. This register
        may be trashed on return.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## U

### `UnrollLoop`

```

    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `unrolled`

```

    UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
        improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `use`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `uses`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## V

### `VNNI`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Value`

```

        This is set to static_cast<float>(0 - ZeroPointValue).

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Vec1Reg`

```

    Vec1Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `Vec2Reg`

```

    Vec2Reg - Supplies the high block accumulator register.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `VpdpbusdsYmmYmmYmm`

```

        VpdpbusdsYmmYmmYmm \Vec1Reg\(),ymm2,ymm0
        VpdpbusdsYmmYmmYmm \Vec2Reg\(),ymm2,ymm1
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `value`

```

    ymm2 - Supplies the broadcast value loaded from the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `values`

```
    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vbroadcastss`

```
.LBroadcastScaleValue\@:
        vbroadcastss ymm1,DWORD PTR [r9]

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vcvtdq2ps`

```
        EmitForEachRegister "\RegList\()","vpaddd \RegItem\(),\RegItem\(),ymm0"
        EmitForEachRegister "\RegList\()","vcvtdq2ps \RegItem\(),\RegI...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vcvtps2dq`

```

        EmitForEachRegister "\RegList\()","vcvtps2dq \RegItem\(),\RegItem\()"
        EmitForEachRegister "\RegList\()","vpaddd \RegItem\(),\RegItem\...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vector`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vextracti128`

```
.LStoreQuantizedOutput6By16\@:
        vextracti128 xmm0,ymm14,1
        vpackusdw xmm14,xmm14,xmm0
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vmaxps`

```

        EmitForEachRegister "\RegList\()","vmaxps \RegItem\(),\RegItem\(),ymm0"
        EmitForEachRegister "\RegList\()","vminps \RegItem\(),\RegIte...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vminps`

```
        EmitForEachRegister "\RegList\()","vmaxps \RegItem\(),\RegItem\(),ymm0"
        EmitForEachRegister "\RegList\()","vminps \RegItem\(),\RegItem...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vmovdqu`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+\VectorOffset\()]
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vmovq`

```
        vpackuswb xmm14,xmm14,xmm14
        vmovq   QWORD PTR [r10+rsi*2],xmm14

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vmovups`

```
        jz      .LBroadcastScaleValue\@
        vmovups ymm1,YMMWORD PTR [r9]       # load low scale vector
        jmp     .LConvertLowAccumulatorsTo...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vmulps`

```
        EmitForEachRegister "\RegList\()","vcvtdq2ps \RegItem\(),\RegItem\()"
        EmitForEachRegister "\RegList\()","vmulps \RegItem\(),\RegItem\(...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpackusdw`

```
        vextracti128 xmm0,ymm14,1
        vpackusdw xmm14,xmm14,xmm0
        vextracti128 xmm1,ymm15,1
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpackuswb`

```
        vpackusdw xmm15,xmm15,xmm1
        vpackuswb xmm14,xmm14,xmm15
        vmovdqu XMMWORD PTR [r10+rsi*2],xmm14
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpaddd`

```
        vpmaddwd ymm3,ymm3,ymm12
        vpaddd \Vec1Reg\(),\Vec1Reg\(),ymm3
        vpmaddubsw ymm2,ymm2,ymm1
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpbroadcastd`

```
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
        EmitIfCountGE \RowCount\(),1,"vpbroadcastd ymm2,DWORD PTR [r10+\BroadcastOffset\()]...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpcmpeqw`

```
.else
        vpcmpeqw ymm12,ymm12,ymm12          # generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              # generate 256-b...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
        vpaddd \Vec1Reg\(),\Vec1Reg\(),ymm3
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpmovsxbd`

```
.LProcessNextInputBlock\@:
        vpmovsxbd ymm0,QWORD PTR [rdx]
        vpmovsxbd ymm1,QWORD PTR [rdx+8]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpmovzxbd`

```
        add     rcx,8                       # advance indirection buffer address
        vpmovzxbd ymm2,QWORD PTR [r10+rax]
        vpmovzxbd ymm3,QWO...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm12,ymm12,ymm12          # generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              # generate 256-bit wor...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vpxor`

```
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `vzeroupper`

```
.LExitKernel\@:
        vzeroupper
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## W

### `Windows`

```
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx                      # shuffle registers to Windows ABI
        mov...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `with`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `word`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## X

### `XMMWORD`

```
        vpackuswb xmm14,xmm14,xmm15
        vmovdqu XMMWORD PTR [r10+rsi*2],xmm14

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm0`

```
.LStoreQuantizedOutput6By16\@:
        vextracti128 xmm0,ymm14,1
        vpackusdw xmm14,xmm14,xmm0
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm1`

```
        vpxor   xmm9,xmm9,xmm9
        vpxor   xmm10,xmm10,xmm10
        vpxor   xmm11,xmm11,xmm11
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm10`

```
        vpxor   xmm9,xmm9,xmm9
        vpxor   xmm10,xmm10,xmm10
        vpxor   xmm11,xmm11,xmm11
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm11`

```
        vpxor   xmm10,xmm10,xmm10
        vpxor   xmm11,xmm11,xmm11
.ifeqs "\Isa\()","AvxVnni"
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm12`

```
.ifeqs "\Isa\()","AvxVnni"
        vpxor   xmm12,xmm12,xmm12
        vpxor   xmm13,xmm13,xmm13
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm13`

```
        vpxor   xmm12,xmm12,xmm12
        vpxor   xmm13,xmm13,xmm13
        vpxor   xmm14,xmm14,xmm14
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm14`

```
        vpxor   xmm13,xmm13,xmm13
        vpxor   xmm14,xmm14,xmm14
        vpxor   xmm15,xmm15,xmm15
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm15`

```
        vpxor   xmm14,xmm14,xmm14
        vpxor   xmm15,xmm15,xmm15
.else
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm4`

```
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm5`

```
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
        vpxor   xmm6,xmm6,xmm6
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm6`

```
        vpxor   xmm5,xmm5,xmm5
        vpxor   xmm6,xmm6,xmm6
        vpxor   xmm7,xmm7,xmm7
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm7`

```
        vpxor   xmm6,xmm6,xmm6
        vpxor   xmm7,xmm7,xmm7
        vpxor   xmm8,xmm8,xmm8
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm8`

```
        vpxor   xmm7,xmm7,xmm7
        vpxor   xmm8,xmm8,xmm8
        vpxor   xmm9,xmm9,xmm9
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xmm9`

```
        vpxor   xmm8,xmm8,xmm8
        vpxor   xmm9,xmm9,xmm9
        vpxor   xmm10,xmm10,xmm10
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `xor`

```
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## Y

### `YMMWORD`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+\VectorOffset\()]
        vmovdqu ymm1,YMMWORD PTR [rdx+\VectorOffset\()+32]
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm0`

```

    ymm0 - Supplies the first vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm1`

```

    ymm1 - Supplies the second vector loaded from the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm10`

```
        EmitIfCountGE \RowCount\(),4,"vpbroadcastd ymm2,DWORD PTR [r10+r13+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),4,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm11`

```

    ymm4-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm12`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm13`

```
        EmitIfCountGE \RowCount\(),5,"vpbroadcastd ymm2,DWORD PTR [r10+r14+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),5,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm14`

```
        EmitIfCountGE \RowCount\(),6,"vpbroadcastd ymm2,DWORD PTR [r10+r15+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),6,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm15`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm2`

```

    ymm2 - Supplies the broadcast value loaded from the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm3`

```

    ymm3 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm4`

```

    ymm4-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm5`

```
        EmitIfCountGE \RowCount\(),1,"vpbroadcastd ymm2,DWORD PTR [r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),1,"MultiplyAccumulateR...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm6`

```
        EmitIfCountGE \RowCount\(),2,"vpbroadcastd ymm2,DWORD PTR [r10+r11+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),2,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm7`

```
        EmitIfCountGE \RowCount\(),2,"vpbroadcastd ymm2,DWORD PTR [r10+r11+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),2,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm8`

```
        EmitIfCountGE \RowCount\(),3,"vpbroadcastd ymm2,DWORD PTR [r10+r12+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),3,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `ymm9`

```
        EmitIfCountGE \RowCount\(),3,"vpbroadcastd ymm2,DWORD PTR [r10+r12+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(),3,"MultiplyAccumul...
```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


## Z

### `ZeroPointValue`

```

        This is set to static_cast<float>(0 - ZeroPointValue).

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)

### `zero`

```

    ymm2 - Supplies the broadcasted zero point integer value.

```

[↑ Back to docs](ConvSymKernelAvx2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
