# Keywords Index: ConvSymKernelAvx512Core.S

**Source:** `third_party/mlas/lib/x86_64/ConvSymKernelAvx512Core.S`
**Total Keywords:** 437

---


## A

### `ABI`

```
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx                      # shuffle registers to Windows ABI
        mov...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `AVX512`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `AccumReg`

```

    AccumReg - Supplies the register to accumulate into.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Apply`

```
//
// Apply the bias and convert the block accumulators to intermediate float values.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `AssembleAvx512Vnni`

```
#include "ConvSymKernelCommon.h"
#include "AssembleAvx512Vnni.h"

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Avx512Core`

```

    ConvSymKernelAvx512Core.asm

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Avx512Vnni`

```
#include "ConvSymKernelCommon.h"
#include "AssembleAvx512Vnni.h"

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `above`

```

    rbp - Supplies three times the above filter stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `access`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `accumulate`

```

    This macro generates code to multiply and accumulate a single cell of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `accumulators`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `add`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `additional`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `address`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `advance`

```
        ComputeBlock \Isa\(),\ColumnCount\(),0*64,0
        add     r10,4                       # advance input base address
        add     rdx,16*4 ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `also`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `always`

```
//
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `and`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `apply`

```
// Offset each value by the per-channel bias value, convert to floating point,
// and apply the output scale.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `are`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `asm`

```

    ConvSymKernelAvx512Core.asm

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## B

### `BYTE`

```
        mov     eax,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        test    BYTE PTR .LConvSymKernelFrame_KernelFlags[rsp],MLAS_CONV_SYM_FLAG_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from the input to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `BroadcastScaleValue`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LPostProcess.BroadcastScaleValue
        vmovups zmm0{k1}{z},ZMMWORD PTR [r1...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `base`

```

        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `batches`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `between`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `bias`

```

    zmm4 - Supplies the integer bias vector.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `bit`

```
.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `bitmask`

```

    k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
        for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `block`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `blocks`

```
.LComputeBlockLoopDone\@:
        dec     r9                          # decrement input blocks remaining
        jnz     .LProcessNextInputBlock\@
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `bpl`

```
        mov     r11,.LConvSymPostProcessParams_Scale[rdx]
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LPostProcess.Broad...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `broadcasted`

```
.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `buffer`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `bytes`

```
//
// Pack with saturation and store 1 to 64 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## C

### `ChannelCount`

```
    k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
        for KernelFrame.ChannelCount.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ChannelOffset`

```

    ChannelOffset (r9) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ChannelShiftCount`

```
        mov     eax,2
        shl     rax,cl                      # compute 2 << ChannelShiftCount
        dec     rax                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Channels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Clip`

```
//
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ColumnCount`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlock Isa, ColumnCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ComputeBlockLoop`

```

        .macro ComputeBlockLoop Isa, ColumnCount

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvSymDepthwiseKernelFunction`

```

        .macro ConvSymDepthwiseKernelFunction Isa

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvSymKernelAvx512Core`

```

    ConvSymKernelAvx512Core.asm

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvSymKernelCommon`

```
#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
#include "AssembleAvx512Vnni.h"
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvSymKernelFunction`

```

        .macro ConvSymKernelFunction Isa

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Convert`

```

        .macro ConvertAccumulatorToFloatRegList RegList, ScaleReg

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertAccumulatorToFloatRegList`

```

        .macro ConvertAccumulatorToFloatRegList RegList, ScaleReg

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertAccumulatorsToFloat`

```
        vmovups zmm3{k4}{z},ZMMWORD PTR [r11+48*4]
        jmp     .LPostProcess.ConvertAccumulatorsToFloat

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertAccumulatorsToFloatBy16`

```
        cmp     ecx,16
        jbe     .LPostProcess.ConvertAccumulatorsToFloatBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertAccumulatorsToFloatBy32`

```
        cmp     ecx,32
        jbe     .LPostProcess.ConvertAccumulatorsToFloatBy32
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertAccumulatorsToFloatBy48`

```
        cmp     ecx,48
        jbe     .LPostProcess.ConvertAccumulatorsToFloatBy48

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertAccumulatorsToFloatBy64`

```

.LPostProcess.ConvertAccumulatorsToFloatBy64:
        vmovdqu32 zmm4{k4}{z},ZMMWORD PTR [r10+48*4]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertFloatToIntegerRegList`

```

        .macro ConvertFloatToIntegerRegList RegList

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertFloatsToIntegerBy16`

```
        cmp     ecx,16
        jbe     .LPostProcess.ConvertFloatsToIntegerBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertFloatsToIntegerBy32`

```
        cmp     ecx,32
        jbe     .LPostProcess.ConvertFloatsToIntegerBy32
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertFloatsToIntegerBy48`

```
        cmp     ecx,48
        jbe     .LPostProcess.ConvertFloatsToIntegerBy48

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ConvertFloatsToIntegerBy64`

```

.LPostProcess.ConvertFloatsToIntegerBy64:
        ConvertFloatToIntegerRegList "zmm11,zmm15,zmm19,zmm23,zmm27,zmm31"
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `call`

```
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        call    MlasConvSymPostProcessAvx512Core

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `cell`

```

    This macro generates code to multiply and accumulate a single cell of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `channel`

```

    k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
        for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `channels`

```
    rsi - Supplies the filter stride to access the packed data for the next 16
        output channels.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `clear`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `clip`

```

    zmm0 - Supplies the broadcasted minimum clip float value.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `cmovb`

```
        cmp     eax,2
        cmovb   r11,r10                     # use first row if output count is small
        cmovbe  r12,r10
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `cmovbe`

```
        cmovb   r11,r10                     # use first row if output count is small
        cmovbe  r12,r10
        cmp     eax,4
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `cmp`

```
        lea     r15,[r14+r11]
        cmp     eax,2
        cmovb   r11,r10                     # use first row if output count is small
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `code`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `columns`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `common`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `compute`

```
        mov     eax,2
        shl     rax,cl                      # compute 2 << ChannelShiftCount
        dec     rax                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `computes`

```
//
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `controlling`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `conversion`

```
    This routine post processes the block accumulators produced by the convolution
    kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `convert`

```
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        dec     ecx                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `converting`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `convolution`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `core`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `count`

```
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        dec     ecx                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `covered`

```
//
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## D

### `DWORD`

```
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_Channel...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `data`

```

    rsi - Supplies the filter stride to access the packed data for the next 16
        output channels.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `dec`

```
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        dec     ecx                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `decrement`

```
        add     rdx,16*4                    # advance filter address
        sub     rax,4                       # decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `deltas`

```
        add     rbx,8                       # advance indirection buffer address
        sub     r11,r10                     # compute deltas from bas...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `depthwise`

```

    This macro generates code for the inner kernel to compute a depthwise
    convolution for the elements of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `directly`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `discarded`

```
// rows. If the output count is less than this fixed number, then the first row
// is duplicated into the unused slots and the results are discarded.
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `duplicated`

```
// rows. If the output count is less than this fixed number, then the first row
// is duplicated into the unused slots and the results are discarded.
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## E

### `EmitForEachRegister`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `EmitIfCountGE`

```

        EmitIfCountGE \ColumnCount\(),16,"vmovdqu32 zmm0,ZMMWORD PTR [rdx+\VectorOffset\()]"
        EmitIfCountGE \ColumnCount\(),32,"vmovdqu32 zmm1...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Every`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `each`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `eax`

```
        dec     ecx                         # convert shift count to 0..63
        mov     eax,2
        shl     rax,cl                      # compute...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ebp`

```
        mov     rdx,.LConvSymKernelFrame_PostProcessParams[rsp]
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        call    Ml...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ebx`

```

        mov     ebx,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        mov     rsi,.LConvSymKernelFrame_OutputChannels[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ecx`

```
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_Channel...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `effectively`

```
//
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col tra...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `either`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `element`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `end`

```
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `endif`

```
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `esi`

```
.ifeqs "\Isa\()","Avx512Core"
        mov     esi,1
        vpbroadcastw zmm7,esi               # generate 512-bit word vector [0x0001]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasConvSymKernel\Isa\()

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Filter`

```

    Filter (rsi) - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `filter`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `first`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `fixed`

```
//
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `flags`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `float`

```
    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `floating`

```
//
// Offset each value by the per-channel bias value, convert to floating point,
// and apply the output scale.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `for`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## G

### `GEMM`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Generate`

```
//
// Generate the convolution kernels.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `generate`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `generates`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `grouped`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## I

### `INT_MAX`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `INT_MIN`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Im2Col`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Input`

```

    Input (rdi) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `InputChannels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ifeqs`

```

.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `implementation`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `implements`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `imul`

```
        shl     rsi,4                       # 16 output channels per filter block
        imul    rsi,r9                      # compute filter stride
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `including`

```
    This routine post processes the block accumulators produced by the convolution
    kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `indirection`

```

    rdi - Supplies the input indirection buffer stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `inner`

```

    This macro generates code for the inner kernel to compute a convolution
    for the elements of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `input`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `instruction`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `instructions`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `integer`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `integers`

```

    This macro generates code to convert float values to 32-bit integers in the
    range 0 to 255.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `intermediate`

```

    zmm5 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `into`

```

    AccumReg - Supplies the register to accumulate into.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `iteration`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## J

### `jbe`

```
        cmp     ecx,16
        jbe     .LComputeBlockLoopBy16\@
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `jmp`

```
        mov     r10,rbx
        jmp     .LComputeBlockLoopStart\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `jnz`

```
        sub     rax,4                       # decrement elements remaining
        jnz     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## K

### `KernelFlags`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `KernelFrame`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `KernelSize`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `keep`

```
//
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `keeps`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `kernel`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `kernels`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `kmovw`

```
        EmitForEachRegister "zmm16,zmm17,zmm18,zmm19","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k1,eax                      # k1 = ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## L

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        ComputeBlock \Isa\(),\ColumnCount\(),0*64,0
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeBlockLoopBy16`

```
        cmp     ecx,16
        jbe     .LComputeBlockLoopBy16\@
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeBlockLoopBy32`

```
        cmp     ecx,32
        jbe     .LComputeBlockLoopBy32\@
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeBlockLoopBy48`

```
        cmp     ecx,48
        jbe     .LComputeBlockLoopBy48\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeBlockLoopBy64`

```

.LComputeBlockLoopBy64\@:
        ComputeBlockLoop \Isa\(),64
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeBlockLoopDone`

```
        ComputeBlockLoop \Isa\(),64
        jmp     .LComputeBlockLoopDone\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeBlockLoopStart`

```
        mov     r10,rbx
        jmp     .LComputeBlockLoopStart\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeDepthwiseBlockBy16`

```
        cmp     ecx,16
        jbe     .LComputeDepthwiseBlockBy16\@
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeDepthwiseBlockBy32`

```
        cmp     ecx,32
        jbe     .LComputeDepthwiseBlockBy32\@
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeDepthwiseBlockBy48`

```
        cmp     ecx,48
        jbe     .LComputeDepthwiseBlockBy48\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LComputeDepthwiseBlockBy64`

```

.LComputeDepthwiseBlockBy64\@:
        vpmovzxbd zmm2{k4}{z},XMMWORD PTR [rdx+3*16]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame`

```
        push    r15
        sub     rsp,.LConvSymDepthwiseKernelFrame_SavedR15

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_ChannelCount`

```
        mov     rax,.LConvSymDepthwiseKernelFrame_ChannelOffset[rsp]
        mov     ecx,DWORD PTR .LConvSymDepthwiseKernelFrame_ChannelCount[rsp]

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_ChannelOffset`

```
        mov     .LConvSymDepthwiseKernelFrame_Channels[rsp],r8
        mov     .LConvSymDepthwiseKernelFrame_ChannelOffset[rsp],r9
        mov     r8,...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_Channels`

```

        mov     .LConvSymDepthwiseKernelFrame_Channels[rsp],r8
        mov     .LConvSymDepthwiseKernelFrame_ChannelOffset[rsp],r9
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_KernelFlags`

```
        mov     rdx,.LConvSymDepthwiseKernelFrame_PostProcessParams[rsp]
        mov     ebp,DWORD PTR .LConvSymDepthwiseKernelFrame_KernelFlags[rsp]
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_OutputCount`

```
        mov     rsi,.LConvSymDepthwiseKernelFrame_Channels[rsp]
        mov     ebp,DWORD PTR .LConvSymDepthwiseKernelFrame_OutputCount[rsp]
        m...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_PostProcessParams`

```
        mov     ebx,ebp
        mov     rdx,.LConvSymDepthwiseKernelFrame_PostProcessParams[rsp]
        mov     ebp,DWORD PTR .LConvSymDepthwiseKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedR15`

```
        push    r15
        sub     rsp,.LConvSymDepthwiseKernelFrame_SavedR15

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame`

```
        push    r15
        sub     rsp,.LConvSymKernelFrame_SavedR15

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_ChannelCount`

```
        mov     rsi,.LConvSymKernelFrame_InputChannels[rsp]
        mov     ecx,DWORD PTR .LConvSymKernelFrame_ChannelCount[rsp]
        shl     rsi,4...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_InputChannels`

```

        mov     .LConvSymKernelFrame_InputChannels[rsp],r8
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_KernelFlags`

```
        mov     eax,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        test    BYTE PTR .LConvSymKernelFrame_KernelFlags[rsp],MLAS_CONV_SYM_FLAG_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_OutputChannels`

```
        mov     .LConvSymKernelFrame_InputChannels[rsp],r8
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx         ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_OutputCount`

```
.LProcessNextInputBlock\@:
        mov     eax,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        test    BYTE PTR .LConvSymKernelFrame_KernelFla...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_PostProcessParams`

```
        mov     rsi,.LConvSymKernelFrame_OutputChannels[rsp]
        mov     rdx,.LConvSymKernelFrame_PostProcessParams[rsp]
        mov     ebp,DWORD...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymKernelFrame_SavedR15`

```
        push    r15
        sub     rsp,.LConvSymKernelFrame_SavedR15

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymPostProcessParams_Bias`

```

        mov     r10,.LConvSymPostProcessParams_Bias[rdx]
        mov     r11,.LConvSymPostProcessParams_Scale[rdx]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymPostProcessParams_MaximumValue`

```
        vbroadcastss zmm0,DWORD PTR .LConvSymPostProcessParams_MinimumValue[rdx]
        vbroadcastss zmm1,DWORD PTR .LConvSymPostProcessParams_Maximu...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymPostProcessParams_MinimumValue`

```

        vbroadcastss zmm0,DWORD PTR .LConvSymPostProcessParams_MinimumValue[rdx]
        vbroadcastss zmm1,DWORD PTR .LConvSymPostProcessParams_Maxim...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymPostProcessParams_OutputZeroPoint`

```
        vbroadcastss zmm1,DWORD PTR .LConvSymPostProcessParams_MaximumValue[rdx]
        vpbroadcastd zmm2,DWORD PTR .LConvSymPostProcessParams_Output...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LConvSymPostProcessParams_Scale`

```
        mov     r10,.LConvSymPostProcessParams_Bias[rdx]
        mov     r11,.LConvSymPostProcessParams_Scale[rdx]
        test    bpl,MLAS_CONV_SYM_F...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LExitKernel`

```

.LExitKernel\@:
        vzeroupper
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LInputDirect`

```

.LInputDirect\@:
        xor     r10,r10
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LInputIndirection`

```
        test    BYTE PTR .LConvSymKernelFrame_KernelFlags[rsp],MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      .LInputIndirection\@

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LPostProcess`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LPostProcess.BroadcastScaleValue
        vmovups zmm0{k1}{z},ZMMWORD PTR [r1...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `LProcessNextInputBlock`

```

.LProcessNextInputBlock\@:
        mov     eax,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `lea`

```
        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `length`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `less`

```
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `list`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `loaded`

```

    k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
        for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `loop`

```
    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
        mov     r11,.LConvSymPostProcessParams_Scale[rdx]
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      .LPostProcess.Broad...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MlasConvSymDepthwiseKernel`

```

        FUNCTION_ENTRY MlasConvSymDepthwiseKernel\Isa\()

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MlasConvSymKernel`

```

        FUNCTION_ENTRY MlasConvSymKernel\Isa\()

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MlasConvSymPostProcessAvx512Core`

```
        mov     ebp,DWORD PTR .LConvSymKernelFrame_KernelFlags[rsp]
        call    MlasConvSymPostProcessAvx512Core

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Mult1Reg`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Mult2Reg`

```

    Mult2Reg - Supplies the second multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCell`

```

        .macro MultiplyAccumulateCellAvx512Core AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCellAvx512Core`

```

        .macro MultiplyAccumulateCellAvx512Core AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCellAvx512Vnni`

```

        .macro MultiplyAccumulateCellAvx512Vnni AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "ConvSymKernelCommon.h"
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `matrix`

```

    This macro generates code to convert the block accumulators from the matrix
    multiply loop to float values.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `maximum`

```

    zmm1 - Supplies the broadcasted maximum clip float value.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `minimum`

```

    zmm0 - Supplies the broadcasted minimum clip float value.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `module`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `mov`

```

        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `multiplication`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `multiply`

```

    This macro generates code to multiply and accumulate a single cell of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `name`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `next`

```
        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `number`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## O

### `Offset`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Output`

```

Output:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `OutputChannels`

```

    OutputChannels (r9) - Supplies the number of output channels.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `OutputCount`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `offset`

```
        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `offsets`

```

    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `operand`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `operate`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `operation`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `opmask`

```

    k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
        for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `output`

```
        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `outside`

```
// Clip the float values to the integer range covered by the output zero point.
// This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## P

### `PTR`

```
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_Channel...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Pack`

```
//
// Pack with saturation and store 1 to 64 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Post`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `PostProcessParams`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Process`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `packed`

```

    rsi - Supplies the filter stride to access the packed data for the next 16
        output channels.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `padding`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `parameter`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `per`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `point`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `pointer`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the input and filter data pointers.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `points`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `pointwise`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `pop`

```
        add     rsp,.LConvSymKernelFrame_SavedR15
        pop     r15
        pop     r14
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `post`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `preserve`

```

        mov     rbx,rcx                     # preserve base input address
        lea     rdi,[r9*8]                  # indirection buffer offset to ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `process`

```

    rax - Supplies the number of byte elements to process (multiple of 4).

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `processes`

```

    This routine post processes the block accumulators produced by the convolution
    kernels, including type conversion, requantization, and storin...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `produce`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `produced`

```

    This routine post processes the block accumulators produced by the convolution
    kernels, including type conversion, requantization, and storin...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `produces`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## Q

### `QWORD`

```
        cmovb   r15,rbx
        mov     r10,QWORD PTR [rbx]
        mov     r11,QWORD PTR [r11]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `quantized`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## R

### `RegItem`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `RegList`

```

    RegList - Supplies the list of vector registers to operate on.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `r10`

```

    r10 - Supplies the address of the base of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `r11`

```

    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `r12`

```
        EmitIfCountGE \ColumnCount\(),64,"MultiplyAccumulateCell\Isa\() zmm15,zmm4,zmm3"
        vpbroadcastd zmm4,DWORD PTR [r10+r12+\BroadcastOffset...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `r13`

```
        EmitIfCountGE \ColumnCount\(),64,"MultiplyAccumulateCell\Isa\() zmm19,zmm4,zmm3"
        vpbroadcastd zmm4,DWORD PTR [r10+r13+\BroadcastOffset...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `r14`

```
        EmitIfCountGE \ColumnCount\(),64,"MultiplyAccumulateCell\Isa\() zmm23,zmm4,zmm3"
        vpbroadcastd zmm4,DWORD PTR [r10+r14+\BroadcastOffset...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `r15`

```

    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `range`

```

        This implementation requires the count to be in the range 1 to 64.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rax`

```
        mov     eax,2
        shl     rax,cl                      # compute 2 << ChannelShiftCount
        dec     rax                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rbp`

```

    rbp - Supplies three times the above filter stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rbx`

```

    rbx - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rcx`

```

    rcx - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rdi`

```

    rdi - Supplies the input indirection buffer stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `register`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `registers`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `relative`

```

    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `remaining`

```
        add     rdx,16*4                    # advance filter address
        sub     rax,4                       # decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `repeated`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `requantization`

```
    This routine post processes the block accumulators produced by the convolution
    kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `requires`

```

        This implementation requires the count to be a multiple of 4.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `results`

```

    zmm5 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `row`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rows`

```
    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rsi`

```

    rsi - Supplies the filter stride to access the packed data for the next 16
        output channels.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `rsp`

```
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_Channel...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## S

### `ScaleReg`

```

    ScaleReg - Supplies the output scale vector.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `SetupRegistersCommon`

```

        .macro SetupRegistersCommon Isa, KernelFrame

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput`

```

.LPostProcess.StoreQuantizedOutput:
        lea     r9,[rsi*2+rsi]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput1`

```
        ja      .LPostProcess.StoreQuantizedOutput2
        jmp     .LPostProcess.StoreQuantizedOutput1

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput2`

```
        cmp     ebx,1
        ja      .LPostProcess.StoreQuantizedOutput2
        jmp     .LPostProcess.StoreQuantizedOutput1
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput3`

```
        ja      .LPostProcess.StoreQuantizedOutput4
        je      .LPostProcess.StoreQuantizedOutput3
        cmp     ebx,1
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput4`

```
        cmp     ebx,3
        ja      .LPostProcess.StoreQuantizedOutput4
        je      .LPostProcess.StoreQuantizedOutput3
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput5`

```
        ja      .LPostProcess.StoreQuantizedOutput6
        je      .LPostProcess.StoreQuantizedOutput5
        cmp     ebx,3
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `StoreQuantizedOutput6`

```
        cmp     ebx,5
        ja      .LPostProcess.StoreQuantizedOutput6
        je      .LPostProcess.StoreQuantizedOutput5
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Supplies`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `saturation`

```
//
// Pack with saturation and store 1 to 64 bytes to the output buffer.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `scale`

```

    ScaleReg - Supplies the output scale vector.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `scratch`

```

    zmm5 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `second`

```

    Mult2Reg - Supplies the second multiplication operand register.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `set`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `setup`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `shift`

```
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        dec     ecx                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `shl`

```
        mov     eax,2
        shl     rax,cl                      # compute 2 << ChannelShiftCount
        dec     rax                         # conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `should`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then kernel size should be 1.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `shr`

```
        kmovw   k1,eax                      # k1 = channel bitmask[0..15]
        shr     rax,16
        EmitForEachRegister "zmm20,zmm21,zmm22,zmm23"...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `shuffle`

```
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx                      # shuffle registers to Windows ABI
        mov...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `single`

```

    This macro generates code to multiply and accumulate a single cell of the
    output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `sixth`

```
    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `size`

```

    r9 - Supplies the size of the kernel.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `slots`

```
// rows. If the output count is less than this fixed number, then the first row
// is duplicated into the unused slots and the results are discarded.
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `small`

```
//
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `stack`

```
    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `static_cast`

```

        This is set to static_cast<float>(0 - ZeroPointValue).

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `store`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `storing`

```
    This routine post processes the block accumulators produced by the convolution
    kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `stride`

```

    rdi - Supplies the input indirection buffer stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `sub`

```
        add     rdx,16*4                    # advance filter address
        sub     rax,4                       # decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `such`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `symbol`

```

    KernelFrame - Supplies the symbol name to access the convolution kernel
        stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `symmetric`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## T

### `The`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `These`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `This`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `tensor`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `test`

```
        mov     eax,DWORD PTR .LConvSymKernelFrame_OutputCount[rsp]
        test    BYTE PTR .LConvSymKernelFrame_KernelFlags[rsp],MLAS_CONV_SYM_FLAG_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `than`

```
// To keep code size small, this kernel always computes a fixed number of output
// rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `that`

```

    This macro generates code to setup registers that is common between
    convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `then`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `this`

```

    ChannelCount - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `three`

```

    rbp - Supplies three times the above filter stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `through`

```
    r11-r15 - Supplies the relative byte offsets from the base of the input
        buffer to access the second through sixth rows.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `times`

```

    rbp - Supplies three times the above filter stride.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `transform`

```
// The input buffer points directly at the input data and this is effectively a
// GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `type`

```
    This macro generates code to setup registers that is common between
    convolution kernel types.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `types`

```
    This macro generates code to setup registers that is common between
    convolution kernel types.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `unused`

```
// rows. If the output count is less than this fixed number, then the first row
// is duplicated into the unused slots and the results are discarded.
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `use`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `uses`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## V

### `VNNI`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `Value`

```

Return Value:

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from the filter to fetch elements.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `VpdpbusdsZmmZmmZmm`

```

        VpdpbusdsZmmZmmZmm \AccumReg\(),\Mult1Reg\(),\Mult2Reg\()

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `value`

```
.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `values`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vbroadcastss`

```
.LPostProcess.BroadcastScaleValue:
        vbroadcastss zmm0,DWORD PTR [r11]
        vmovups zmm1,zmm0
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vcvtdq2ps`

```
        EmitForEachRegister "\RegList\()","vpaddd \RegItem\(),\RegItem\(),zmm4"
        EmitForEachRegister "\RegList\()","vcvtdq2ps \RegItem\(),\RegI...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vcvtps2dq`

```

        EmitForEachRegister "\RegList\()","vcvtps2dq \RegItem\(),\RegItem\()"
        EmitForEachRegister "\RegList\()","vpaddd \RegItem\(),\RegItem\...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vector`

```
        mov     esi,1
        vpbroadcastw zmm7,esi               # generate 512-bit word vector [0x0001]
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vmaxps`

```

        EmitForEachRegister "\RegList\()","vmaxps \RegItem\(),\RegItem\(),zmm0"
        EmitForEachRegister "\RegList\()","vminps \RegItem\(),\RegIte...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vminps`

```
        EmitForEachRegister "\RegList\()","vmaxps \RegItem\(),\RegItem\(),zmm0"
        EmitForEachRegister "\RegList\()","vminps \RegItem\(),\RegItem...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vmovdqu32`

```

        EmitIfCountGE \ColumnCount\(),16,"vmovdqu32 zmm0,ZMMWORD PTR [rdx+\VectorOffset\()]"
        EmitIfCountGE \ColumnCount\(),32,"vmovdqu32 zmm1...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vmovups`

```
        jz      .LPostProcess.BroadcastScaleValue
        vmovups zmm0{k1}{z},ZMMWORD PTR [r11]
        vmovups zmm1{k2}{z},ZMMWORD PTR [r11+16*4]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vmulps`

```
        EmitForEachRegister "\RegList\()","vcvtdq2ps \RegItem\(),\RegItem\()"
        EmitForEachRegister "\RegList\()","vmulps \RegItem\(),\RegItem\(...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpaddd`

```
        vpmaddwd zmm5,zmm5,zmm7
        vpaddd  \AccumReg\(),\AccumReg\(),zmm5

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpbroadcastd`

```
        EmitIfCountGE \ColumnCount\(),64,"vmovdqu32 zmm3,ZMMWORD PTR [rdx+rbp+\VectorOffset\()]"
        vpbroadcastd zmm4,DWORD PTR [r10+\BroadcastOf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpbroadcastw`

```
        mov     esi,1
        vpbroadcastw zmm7,esi               # generate 512-bit word vector [0x0001]
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw zmm5,\Mult1Reg\(),\Mult2Reg\()
        vpmaddwd zmm5,zmm5,zmm7
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpmaddwd`

```
        vpmaddubsw zmm5,\Mult1Reg\(),\Mult2Reg\()
        vpmaddwd zmm5,zmm5,zmm7
        vpaddd  \AccumReg\(),\AccumReg\(),zmm5
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpmovusdb`

```
.LPostProcess.StoreQuantizedOutput6:
        vpmovusdb XMMWORD PTR [r9+rsi*2]{k1},zmm28
        vpmovusdb XMMWORD PTR [r9+rsi*2+16]{k2},zmm29
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpmovzxbd`

```
.LComputeDepthwiseBlockBy64\@:
        vpmovzxbd zmm2{k4}{z},XMMWORD PTR [rdx+3*16]
        vpmovzxbd zmm0{k4}{z},XMMWORD PTR [r10+rax+3*16]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vpxord`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `vzeroupper`

```
.LExitKernel\@:
        vzeroupper
        add     rsp,.LConvSymKernelFrame_SavedR15
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## W

### `Windows`

```
        mov     .LConvSymKernelFrame_OutputChannels[rsp],r9
        mov     r8,rdx                      # shuffle registers to Windows ABI
        mov...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `with`

```
.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `word`

```
.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## X

### `XMMWORD`

```
.LComputeDepthwiseBlockBy64\@:
        vpmovzxbd zmm2{k4}{z},XMMWORD PTR [rdx+3*16]
        vpmovzxbd zmm0{k4}{z},XMMWORD PTR [r10+rax+3*16]
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `xor`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


## Z

### `ZMMWORD`

```

        EmitIfCountGE \ColumnCount\(),16,"vmovdqu32 zmm0,ZMMWORD PTR [rdx+\VectorOffset\()]"
        EmitIfCountGE \ColumnCount\(),32,"vmovdqu32 zmm1...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `ZeroPointValue`

```

        This is set to static_cast<float>(0 - ZeroPointValue).

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zero`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zeroed`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm0`

```

        EmitIfCountGE \ColumnCount\(),16,"vmovdqu32 zmm0,ZMMWORD PTR [rdx+\VectorOffset\()]"
        EmitIfCountGE \ColumnCount\(),32,"vmovdqu32 zmm1...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm1`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm10`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm11`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm12`

```
        mov     ecx,DWORD PTR \KernelFrame\()_ChannelCount[rsp]
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm13`

```
        mov     ecx,DWORD PTR \KernelFrame\()_ChannelCount[rsp]
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm14`

```
        mov     ecx,DWORD PTR \KernelFrame\()_ChannelCount[rsp]
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm15`

```
        mov     ecx,DWORD PTR \KernelFrame\()_ChannelCount[rsp]
        EmitForEachRegister "zmm12,zmm13,zmm14,zmm15","vpxord \RegItem\(),\RegItem\(),...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm16`

```
        dec     rax                         # convert to 64-bit channel bitmask
        EmitForEachRegister "zmm16,zmm17,zmm18,zmm19","vpxord \RegItem...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm17`

```
        dec     rax                         # convert to 64-bit channel bitmask
        EmitForEachRegister "zmm16,zmm17,zmm18,zmm19","vpxord \RegItem...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm18`

```
        dec     rax                         # convert to 64-bit channel bitmask
        EmitForEachRegister "zmm16,zmm17,zmm18,zmm19","vpxord \RegItem...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm19`

```
        dec     rax                         # convert to 64-bit channel bitmask
        EmitForEachRegister "zmm16,zmm17,zmm18,zmm19","vpxord \RegItem...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm2`

```
        shr     rax,16
        EmitForEachRegister "zmm20,zmm21,zmm22,zmm23","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k2,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm20`

```
        shr     rax,16
        EmitForEachRegister "zmm20,zmm21,zmm22,zmm23","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k2,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm21`

```
        shr     rax,16
        EmitForEachRegister "zmm20,zmm21,zmm22,zmm23","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k2,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm22`

```
        shr     rax,16
        EmitForEachRegister "zmm20,zmm21,zmm22,zmm23","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k2,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm23`

```
        shr     rax,16
        EmitForEachRegister "zmm20,zmm21,zmm22,zmm23","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k2,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm24`

```
        shr     rax,16
        EmitForEachRegister "zmm24,zmm25,zmm26,zmm27","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k3,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm25`

```
        shr     rax,16
        EmitForEachRegister "zmm24,zmm25,zmm26,zmm27","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k3,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm26`

```
        shr     rax,16
        EmitForEachRegister "zmm24,zmm25,zmm26,zmm27","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k3,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm27`

```
        shr     rax,16
        EmitForEachRegister "zmm24,zmm25,zmm26,zmm27","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k3,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm28`

```
        shr     eax,16
        EmitForEachRegister "zmm28,zmm29,zmm30,zmm31","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k4,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm29`

```
        shr     eax,16
        EmitForEachRegister "zmm28,zmm29,zmm30,zmm31","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k4,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm3`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm30`

```
        shr     eax,16
        EmitForEachRegister "zmm28,zmm29,zmm30,zmm31","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        kmovw   k4,eax      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm31`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm4`

```
        EmitIfCountGE \ColumnCount\(),64,"vmovdqu32 zmm3,ZMMWORD PTR [rdx+rbp+\VectorOffset\()]"
        vpbroadcastd zmm4,DWORD PTR [r10+\BroadcastOf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm5`

```

    zmm5 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm7`

```
.ifeqs <Isa>, <Avx512Core>
    zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
.endif
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm8`

```

    zmm8-zmm31 - Supplies the zeroed block accumulators.

```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)

### `zmm9`

```
.endif
        EmitForEachRegister "zmm8,zmm9,zmm10,zmm11","vpxord \RegItem\(),\RegItem\(),\RegItem\()"
        mov     ecx,DWORD PTR \KernelFrame\()_...
```

[↑ Back to docs](ConvSymKernelAvx512Core_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
