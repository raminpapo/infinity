# Keywords Index: ConvSymKernelAvx512Core.asm

**Source:** `third_party/mlas/lib/amd64/ConvSymKernelAvx512Core.asm`
**Total Keywords:** 452

---


## A

### `AVX512`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `AccumReg`

```
;
;   AccumReg - Supplies the register to accumulate into.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Apply`

```
;
; Apply the bias and convert the block accumulators to intermediate float values.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `AssembleAvx512Vnni`

```
INCLUDE ConvSymKernelCommon.inc
INCLUDE AssembleAvx512Vnni.inc
        .list
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Avx512Core`

```
;
;   ConvSymKernelAvx512Core.asm
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Avx512Vnni`

```
INCLUDE ConvSymKernelCommon.inc
INCLUDE AssembleAvx512Vnni.inc
        .list
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `above`

```
;
;   rbp - Supplies three times the above filter stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `accumulate`

```
;
;   This macro generates code to multiply and accumulate a single cell of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `accumulators`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `add`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `additional`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `advance`

```
        ComputeBlock Isa,ColumnCount,0*64,0
        add     r10,4                       ; advance input base address
        add     rdx,16*4         ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `alloc_stack`

```
        push_reg r15
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `also`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `always`

```
;
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `and`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `apply`

```
; Offset each value by the per-channel bias value, convert to floating point,
; and apply the output scale.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `are`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `asm`

```
;
;   ConvSymKernelAvx512Core.asm
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `BYTE`

```
        mov     eax,DWORD PTR ConvSymKernelFrame.OutputCount[rsp]
        test    BYTE PTR ConvSymKernelFrame.KernelFlags[rsp],MLAS_CONV_SYM_FLAG_INPU...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Bias`

```

        mov     r10,ConvSymPostProcessParams.Bias[rdx]
        mov     r11,ConvSymPostProcessParams.Scale[rdx]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from the input to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `BroadcastScaleValue`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      BroadcastScaleValue
        vmovups zmm0{k1}{z},ZMMWORD PTR [r11]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `base`

```

        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `batches`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `between`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `bias`

```
;
;   zmm4 - Supplies the integer bias vector.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `bit`

```
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `bitmask`

```
;
;   k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
;       for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `block`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `blocks`

```
ComputeBlockLoopDone:
        dec     r9                          ; decrement input blocks remaining
        jnz     ProcessNextInputBlock
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `bpl`

```
        mov     r11,ConvSymPostProcessParams.Scale[rdx]
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      BroadcastScaleValue
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `broadcasted`

```
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `buffer`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `bytes`

```
;
; Pack with saturation and store 1 to 64 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## C

### `ChannelCount`

```
;   k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
;       for KernelFrame.ChannelCount.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ChannelOffset`

```
;
;   ChannelOffset - Supplies the byte offset from the indirection buffer base
;       address for this iteration.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ChannelShiftCount`

```
        mov     eax,2
        shl     rax,cl                      ; compute 2 << ChannelShiftCount
        dec     rax                         ; conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Channels`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Clip`

```
;
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ColumnCount`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlock`

```

ComputeBlock MACRO Isa, ColumnCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockBy1Loop`

```

        LOCAL   ComputeBlockBy1Loop

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoop`

```

ComputeBlockLoop MACRO Isa, ColumnCount

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopBy16`

```
        cmp     ecx,16
        jbe     ComputeBlockLoopBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopBy32`

```
        cmp     ecx,32
        jbe     ComputeBlockLoopBy32
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopBy48`

```
        cmp     ecx,48
        jbe     ComputeBlockLoopBy48

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopBy64`

```

ComputeBlockLoopBy64:
        ComputeBlockLoop Isa,64
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopDone`

```
        ComputeBlockLoop Isa,64
        jmp     ComputeBlockLoopDone

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopStart`

```
        mov     r10,rbx
        jmp     ComputeBlockLoopStart

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeDepthwiseBlockBy16`

```
        cmp     ecx,16
        jbe     ComputeDepthwiseBlockBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeDepthwiseBlockBy32`

```
        cmp     ecx,32
        jbe     ComputeDepthwiseBlockBy32
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeDepthwiseBlockBy48`

```
        cmp     ecx,48
        jbe     ComputeDepthwiseBlockBy48

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ComputeDepthwiseBlockBy64`

```

ComputeDepthwiseBlockBy64:
        vpmovzxbd zmm2{k4}{z},XMMWORD PTR [rdx+3*16]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymDepthwiseKernelFrame`

```
        push_reg r15
        alloc_stack (ConvSymDepthwiseKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymDepthwiseKernelFrame.SavedXmm6
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymDepthwiseKernelFunction`

```

ConvSymDepthwiseKernelFunction MACRO Isa

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymKernelAvx512Core`

```
;
;   ConvSymKernelAvx512Core.asm
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
INCLUDE AssembleAvx512Vnni.inc
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymKernelFrame`

```
        push_reg r15
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymKernelFunction`

```

ConvSymKernelFunction MACRO Isa

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvSymPostProcessParams`

```

        mov     r10,ConvSymPostProcessParams.Bias[rdx]
        mov     r11,ConvSymPostProcessParams.Scale[rdx]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Convert`

```

ConvertAccumulatorToFloatRegList MACRO RegList, ScaleReg

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertAccumulatorToFloatRegList`

```

ConvertAccumulatorToFloatRegList MACRO RegList, ScaleReg

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertAccumulatorsToFloat`

```
        vmovups zmm3{k4}{z},ZMMWORD PTR [r11+48*4]
        jmp     ConvertAccumulatorsToFloat

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertAccumulatorsToFloatBy16`

```
        cmp     ecx,16
        jbe     ConvertAccumulatorsToFloatBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertAccumulatorsToFloatBy32`

```
        cmp     ecx,32
        jbe     ConvertAccumulatorsToFloatBy32
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertAccumulatorsToFloatBy48`

```
        cmp     ecx,48
        jbe     ConvertAccumulatorsToFloatBy48

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertAccumulatorsToFloatBy64`

```

ConvertAccumulatorsToFloatBy64:
        vmovdqu32 zmm4{k4}{z},ZMMWORD PTR [r10+48*4]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertFloatToIntegerRegList`

```

ConvertFloatToIntegerRegList MACRO RegList

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertFloatsToIntegerBy16`

```
        cmp     ecx,16
        jbe     ConvertFloatsToIntegerBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertFloatsToIntegerBy32`

```
        cmp     ecx,32
        jbe     ConvertFloatsToIntegerBy32
        cmp     ecx,48
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertFloatsToIntegerBy48`

```
        cmp     ecx,48
        jbe     ConvertFloatsToIntegerBy48

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ConvertFloatsToIntegerBy64`

```

ConvertFloatsToIntegerBy64:
        ConvertFloatToIntegerRegList <zmm11,zmm15,zmm19,zmm23,zmm27,zmm31>
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `call`

```
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        call    MlasConvSymPostProcessAvx512Core

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `cell`

```
;
;   This macro generates code to multiply and accumulate a single cell of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `channel`

```
;
;   k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
;       for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `channels`

```
;   rsi - Supplies the filter stride to access the packed data for the next 16
;       output channels.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `clear`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
;       indirection buffer. Every pointer in the indirection buffer...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `clip`

```
;
;   zmm0 - Supplies the broadcasted minimum clip float value.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `cmovb`

```
        cmp     eax,2
        cmovb   r11,r10                     ; use first row if output count is small
        cmovbe  r12,r10
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `cmovbe`

```
        cmovb   r11,r10                     ; use first row if output count is small
        cmovbe  r12,r10
        cmp     eax,4
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `cmp`

```
        lea     r15,[r14+r11]
        cmp     eax,2
        cmovb   r11,r10                     ; use first row if output count is small
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `code`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `columns`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `common`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `compute`

```
        mov     eax,2
        shl     rax,cl                      ; compute 2 << ChannelShiftCount
        dec     rax                         ; conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `computes`

```
;
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `controlling`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `conversion`

```
;   This routine post processes the block accumulators produced by the convolution
;   kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `convert`

```
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
        dec     ecx                         ; convert shift cou...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `converting`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `convolution`

```
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `core`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `count`

```
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
        dec     ecx                         ; convert shift cou...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `covered`

```
;
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## D

### `DWORD`

```
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `data`

```
;
;   rsi - Supplies the filter stride to access the packed data for the next 16
;       output channels.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `dec`

```
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
        dec     ecx                         ; convert shift cou...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `decrement`

```
        add     rdx,16*4                    ; advance filter address
        sub     rax,4                       ; decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `deltas`

```
        add     rbx,8                       ; advance indirection buffer address
        sub     r11,r10                     ; compute deltas from bas...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `depthwise`

```
;
;   This macro generates code for the inner kernel to compute a depthwise
;   convolution for the elements of an output row for a set of filter rows...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `directly`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `discarded`

```
; rows. If the output count is less than this fixed number, then the first row
; is duplicated into the unused slots and the results are discarded.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `duplicated`

```
; rows. If the output count is less than this fixed number, then the first row
; is duplicated into the unused slots and the results are discarded.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## E

### `END`

```
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ENDIF`

```
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `EmitForEachRegister`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `EmitIfCountGE`

```

        EmitIfCountGE ColumnCount,16,<vmovdqu32 zmm0,ZMMWORD PTR [rdx+VectorOffset]>
        EmitIfCountGE ColumnCount,32,<vmovdqu32 zmm1,ZMMWORD PTR...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Every`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
;       indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ExitKernel`

```

ExitKernel:
        vzeroupper
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `each`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `eax`

```
        dec     ecx                         ; convert shift count to 0..63
        mov     eax,2
        shl     rax,cl                      ; compute...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ebp`

```
        mov     rdx,ConvSymKernelFrame.PostProcessParams[rsp]
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        call    MlasCo...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ebx`

```

        mov     ebx,DWORD PTR ConvSymKernelFrame.OutputCount[rsp]
        mov     rsi,ConvSymKernelFrame.OutputChannels[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ecx`

```
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `effectively`

```
;
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `either`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `element`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `esi`

```
IFIDNI <Isa>, <Avx512Core>
        mov     esi,1
        vpbroadcastw zmm7,esi               ; generate 512-bit word vector [0x0001]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## F

### `Filter`

```
;
;   Filter (rdx) - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `filter`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `first`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `fixed`

```
;
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `flags`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `float`

```
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `floating`

```
;
; Offset each value by the per-channel bias value, convert to floating point,
; and apply the output scale.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `from`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## G

### `GEMM`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Generate`

```
;
; Generate the convolution kernels.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `generate`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `generates`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `grouped`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## I

### `IFIDNI`

```
;
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `INT_MAX`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `INT_MIN`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Im2Col`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `InputChannels`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `InputDirect`

```

InputDirect:
        xor     r10,r10
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `InputIndirection`

```
        test    BYTE PTR ConvSymKernelFrame.KernelFlags[rsp],MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      InputIndirection

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `imul`

```
        shl     rsi,4                       ; 16 output channels per filter block
        imul    rsi,r9                      ; compute filter stride
...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `including`

```
;   This routine post processes the block accumulators produced by the convolution
;   kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `indirection`

```
;
;   rdi - Supplies the input indirection buffer stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `inner`

```
;
;   This macro generates code for the inner kernel to compute a convolution
;   for the elements of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `input`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `instruction`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `integers`

```
;
;   This macro generates code to convert float values to 32-bit integers in the
;   range 0 to 255.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `intermediate`

```
;
;   zmm5 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `into`

```
;
;   AccumReg - Supplies the register to accumulate into.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `iteration`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## J

### `jbe`

```
        cmp     ecx,16
        jbe     ComputeBlockLoopBy16
        cmp     ecx,32
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `jmp`

```
        mov     r10,rbx
        jmp     ComputeBlockLoopStart

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `jnz`

```
        sub     rax,4                       ; decrement elements remaining
        jnz     ComputeBlockBy1Loop

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## K

### `KernelFlags`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `KernelFrame`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `KernelSize`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `keep`

```
;
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `keeps`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `kmovw`

```
        EmitForEachRegister <zmm16,zmm17,zmm18,zmm19>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k1,eax                      ; k1 = channel bitm...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConvSymPostProcessAvx512Core, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConvSymPostProcessAvx512Core, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `LOCAL`

```

        LOCAL   ComputeBlockBy1Loop

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `lea`

```
        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `length`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `less`

```
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the f...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `loaded`

```
;
;   k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
;       for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `loop`

```
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## M

### `MACRO`

```

SetupRegistersCommon MACRO Isa, KernelFrame

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
        mov     r11,ConvSymPostProcessParams.Scale[rdx]
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      BroadcastScaleValue
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MaximumValue`

```
        vbroadcastss zmm0,DWORD PTR ConvSymPostProcessParams.MinimumValue[rdx]
        vbroadcastss zmm1,DWORD PTR ConvSymPostProcessParams.MaximumVal...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MinimumValue`

```

        vbroadcastss zmm0,DWORD PTR ConvSymPostProcessParams.MinimumValue[rdx]
        vbroadcastss zmm1,DWORD PTR ConvSymPostProcessParams.MaximumVa...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MlasConvSymDepthwiseKernel`

```

        NESTED_ENTRY MlasConvSymDepthwiseKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MlasConvSymKernel`

```

        NESTED_ENTRY MlasConvSymKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MlasConvSymPostProcessAvx512Core`

```
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        call    MlasConvSymPostProcessAvx512Core

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Mult1Reg`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Mult2Reg`

```
;
;   Mult2Reg - Supplies the second multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCell`

```

MultiplyAccumulateCellAvx512Core MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCellAvx512Core`

```

MultiplyAccumulateCellAvx512Core MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCellAvx512Vnni`

```

MultiplyAccumulateCellAvx512Vnni MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `macro`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `matrix`

```
;
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `maximum`

```
;
;   zmm1 - Supplies the broadcasted maximum clip float value.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `minimum`

```
;
;   zmm0 - Supplies the broadcasted minimum clip float value.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `mov`

```

        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm6,ConvSymKernelFrame.SavedXmm6[rsp]
        movaps  xmm7,ConvSymKernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `multiplication`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `multiply`

```
;
;   This macro generates code to multiply and accumulate a single cell of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasConvSymKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasConvSymKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `next`

```
        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `number`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## O

### `Offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Output`

```
;
; Output:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `OutputChannels`

```
;
;   OutputChannels - Supplies the number of output channels.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `OutputCount`

```
;       padding values). These are grouped in batches of length KernelSize.
;       These batches are then repeated OutputCount times.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `OutputZeroPoint`

```
        vbroadcastss zmm1,DWORD PTR ConvSymPostProcessParams.MaximumValue[rdx]
        vpbroadcastd zmm2,DWORD PTR ConvSymPostProcessParams.OutputZero...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `offset`

```
        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `offsets`

```
;
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `operand`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `operate`

```
;
;   RegList - Supplies the list of vector registers to operate on.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `opmask`

```
;
;   k1-k4 - Supplies the opmask registers loaded with a 64-bit channel bitmask
;       for KernelFrame.ChannelCount.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `output`

```
        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to n...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `outside`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## P

### `PTR`

```
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Pack`

```
;
; Pack with saturation and store 1 to 64 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Post`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `PostProcessParams`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Process`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ProcessNextInputBlock`

```

ProcessNextInputBlock:
        mov     eax,DWORD PTR ConvSymKernelFrame.OutputCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `packed`

```
;
;   rsi - Supplies the filter stride to access the packed data for the next 16
;       output channels.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `padding`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `parameter`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `per`

```
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `point`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `pointer`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `points`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `pointwise`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `pop`

```

        pop     r15
        pop     r14
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `post`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `preserve`

```

        mov     rbx,rcx                     ; preserve base input address
        lea     rdi,[r9*8]                  ; indirection buffer offset to ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `process`

```
;
;   rax - Supplies the number of byte elements to process (multiple of 4).
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `processes`

```
;
;   This routine post processes the block accumulators produced by the convolution
;   kernels, including type conversion, requantization, and stori...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `produce`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `produced`

```
;
;   This routine post processes the block accumulators produced by the convolution
;   kernels, including type conversion, requantization, and stori...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `produces`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## Q

### `QWORD`

```
        cmovb   r15,rbx
        mov     r10,QWORD PTR [rbx]
        mov     r11,QWORD PTR [r11]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## R

### `RegItem`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `RegList`

```
;
;   RegList - Supplies the list of vector registers to operate on.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `r10`

```
;
;   r10 - Supplies the address of the base of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `r11`

```
;
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `r12`

```
        EmitIfCountGE ColumnCount,64,<MultiplyAccumulateCell&Isa& zmm15,zmm4,zmm3>
        vpbroadcastd zmm4,DWORD PTR [r10+r12+BroadcastOffset]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `r13`

```
        EmitIfCountGE ColumnCount,64,<MultiplyAccumulateCell&Isa& zmm19,zmm4,zmm3>
        vpbroadcastd zmm4,DWORD PTR [r10+r13+BroadcastOffset]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `r14`

```
        EmitIfCountGE ColumnCount,64,<MultiplyAccumulateCell&Isa& zmm23,zmm4,zmm3>
        vpbroadcastd zmm4,DWORD PTR [r10+r14+BroadcastOffset]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `r15`

```
;
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `range`

```
;
;       This implementation requires the count to be in the range 1 to 64.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rax`

```
        mov     eax,2
        shl     rax,cl                      ; compute 2 << ChannelShiftCount
        dec     rax                         ; conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies three times the above filter stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the input indirection buffer stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `register`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `registers`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `relative`

```
;
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `remaining`

```
        add     rdx,16*4                    ; advance filter address
        sub     rax,4                       ; decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `repeated`

```
;       padding values). These are grouped in batches of length KernelSize.
;       These batches are then repeated OutputCount times.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `requantization`

```
;   This routine post processes the block accumulators produced by the convolution
;   kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `requires`

```
;
;       This implementation requires the count to be a multiple of 4.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `results`

```
;
;   zmm5 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `routine`

```
;
;   This routine is the inner kernel to compute a convolution for the elements
;   of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `row`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rows`

```
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the filter stride to access the packed data for the next 16
;       output channels.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `rsp`

```
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
     ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## S

### `SavedR15`

```
        push_reg r15
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm10`

```
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelF...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm11`

```
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelFrame.SavedXmm11
        save_xmm128 xmm12,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm12`

```
        save_xmm128 xmm11,ConvSymKernelFrame.SavedXmm11
        save_xmm128 xmm12,ConvSymKernelFrame.SavedXmm12
        save_xmm128 xmm13,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm13`

```
        save_xmm128 xmm12,ConvSymKernelFrame.SavedXmm12
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm14`

```
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm15`

```
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKernelFrame.SavedXmm15

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm6`

```
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.Sa...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm7`

```
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm8`

```
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SavedXmm9`

```
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFra...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Scale`

```
;
;   ScaleReg - Supplies the output scale vector.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ScaleReg`

```
;
;   ScaleReg - Supplies the output scale vector.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `SetupRegistersCommon`

```

SetupRegistersCommon MACRO Isa, KernelFrame

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput`

```

StoreQuantizedOutput:
        lea     r9,[rsi*2+rsi]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput1`

```
        ja      StoreQuantizedOutput2
        jmp     StoreQuantizedOutput1

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput2`

```
        cmp     ebx,1
        ja      StoreQuantizedOutput2
        jmp     StoreQuantizedOutput1
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput3`

```
        ja      StoreQuantizedOutput4
        je      StoreQuantizedOutput3
        cmp     ebx,1
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput4`

```
        cmp     ebx,3
        ja      StoreQuantizedOutput4
        je      StoreQuantizedOutput3
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput5`

```
        ja      StoreQuantizedOutput6
        je      StoreQuantizedOutput5
        cmp     ebx,3
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `StoreQuantizedOutput6`

```
        cmp     ebx,5
        ja      StoreQuantizedOutput6
        je      StoreQuantizedOutput5
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Supplies`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `saturation`

```
;
; Pack with saturation and store 1 to 64 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.Sa...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `scale`

```
;
;   ScaleReg - Supplies the output scale vector.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `scratch`

```
;
;   zmm5 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `second`

```
;
;   Mult2Reg - Supplies the second multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `set`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `setup`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `shift`

```
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
        dec     ecx                         ; convert shift cou...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `shl`

```
        mov     eax,2
        shl     rax,cl                      ; compute 2 << ChannelShiftCount
        dec     rax                         ; conve...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `should`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then kernel size should be 1.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `shr`

```
        kmovw   k1,eax                      ; k1 = channel bitmask[0..15]
        shr     rax,16
        EmitForEachRegister <zmm20,zmm21,zmm22,zmm23>...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `single`

```
;
;   This macro generates code to multiply and accumulate a single cell of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `sixth`

```
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `size`

```
;
;   r9 - Supplies the size of the kernel.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `slots`

```
; rows. If the output count is less than this fixed number, then the first row
; is duplicated into the unused slots and the results are discarded.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `small`

```
;
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `static_cast`

```
;
;       This is set to static_cast<float>(0 - ZeroPointValue).
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `store`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `storing`

```
;   This routine post processes the block accumulators produced by the convolution
;   kernels, including type conversion, requantization, and storing...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `stride`

```
;
;   rdi - Supplies the input indirection buffer stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `sub`

```
        add     rdx,16*4                    ; advance filter address
        sub     rax,4                       ; decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `such`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `symmetric`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## T

### `The`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `These`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `tensor`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `test`

```
        mov     eax,DWORD PTR ConvSymKernelFrame.OutputCount[rsp]
        test    BYTE PTR ConvSymKernelFrame.KernelFlags[rsp],MLAS_CONV_SYM_FLAG_INPU...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `than`

```
; To keep code size small, this kernel always computes a fixed number of output
; rows. If the output count is less than this fixed number, then the f...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `that`

```
;
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `then`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `this`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `three`

```
;
;   rbp - Supplies three times the above filter stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `through`

```
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `times`

```
;
;   rbp - Supplies three times the above filter stride.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `transform`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `type`

```
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `types`

```
;   This macro generates code to setup registers that is common between
;   convolution kernel types.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `unused`

```
; rows. If the output count is less than this fixed number, then the first row
; is duplicated into the unused slots and the results are discarded.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `use`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## V

### `VNNI`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `VpdpbusdsZmmZmmZmm`

```

        VpdpbusdsZmmZmmZmm AccumReg,Mult1Reg,Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `value`

```
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `values`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vbroadcastss`

```
BroadcastScaleValue:
        vbroadcastss zmm0,DWORD PTR [r11]
        vmovups zmm1,zmm0
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vcvtdq2ps`

```
        EmitForEachRegister <RegList>,<vpaddd RegItem,RegItem,zmm4>
        EmitForEachRegister <RegList>,<vcvtdq2ps RegItem,RegItem>
        EmitForE...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vcvtps2dq`

```

        EmitForEachRegister <RegList>,<vcvtps2dq RegItem,RegItem>
        EmitForEachRegister <RegList>,<vpaddd RegItem,RegItem,zmm2>
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vector`

```
        mov     esi,1
        vpbroadcastw zmm7,esi               ; generate 512-bit word vector [0x0001]
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vmaxps`

```

        EmitForEachRegister <RegList>,<vmaxps RegItem,RegItem,zmm0>
        EmitForEachRegister <RegList>,<vminps RegItem,RegItem,zmm1>
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vminps`

```
        EmitForEachRegister <RegList>,<vmaxps RegItem,RegItem,zmm0>
        EmitForEachRegister <RegList>,<vminps RegItem,RegItem,zmm1>

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vmovdqu32`

```

        EmitIfCountGE ColumnCount,16,<vmovdqu32 zmm0,ZMMWORD PTR [rdx+VectorOffset]>
        EmitIfCountGE ColumnCount,32,<vmovdqu32 zmm1,ZMMWORD PTR...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vmovups`

```
        jz      BroadcastScaleValue
        vmovups zmm0{k1}{z},ZMMWORD PTR [r11]
        vmovups zmm1{k2}{z},ZMMWORD PTR [r11+16*4]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vmulps`

```
        EmitForEachRegister <RegList>,<vcvtdq2ps RegItem,RegItem>
        EmitForEachRegister <RegList>,<vmulps RegItem,RegItem,ScaleReg>

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpaddd`

```
        vpmaddwd zmm5,zmm5,zmm7
        vpaddd  AccumReg,AccumReg,zmm5

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpbroadcastd`

```
        EmitIfCountGE ColumnCount,64,<vmovdqu32 zmm3,ZMMWORD PTR [rdx+rbp+VectorOffset]>
        vpbroadcastd zmm4,DWORD PTR [r10+BroadcastOffset]
   ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpbroadcastw`

```
        mov     esi,1
        vpbroadcastw zmm7,esi               ; generate 512-bit word vector [0x0001]
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw zmm5,Mult1Reg,Mult2Reg
        vpmaddwd zmm5,zmm5,zmm7
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpmaddwd`

```
        vpmaddubsw zmm5,Mult1Reg,Mult2Reg
        vpmaddwd zmm5,zmm5,zmm7
        vpaddd  AccumReg,AccumReg,zmm5
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpmovusdb`

```
StoreQuantizedOutput6:
        vpmovusdb XMMWORD PTR [r9+rsi*2]{k1},zmm28
        vpmovusdb XMMWORD PTR [r9+rsi*2+16]{k2},zmm29
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpmovzxbd`

```
ComputeDepthwiseBlockBy64:
        vpmovzxbd zmm2{k4}{z},XMMWORD PTR [rdx+3*16]
        vpmovzxbd zmm0{k4}{z},XMMWORD PTR [r10+rax+3*16]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vpxord`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,ConvSymKernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## W

### `with`

```
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `word`

```
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## X

### `XMMWORD`

```
ComputeDepthwiseBlockBy64:
        vpmovzxbd zmm2{k4}{z},XMMWORD PTR [rdx+3*16]
        vpmovzxbd zmm0{k4}{z},XMMWORD PTR [r10+rax+3*16]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelF...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelFrame.SavedXmm11
        save_xmm128 xmm12,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm12`

```
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.Sa...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,ConvSymKernelFrame.SavedXmm12
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKernelFrame.SavedXmm15

```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm6`

```
        alloc_stack (ConvSymKernelFrame.SavedR15)
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.Sa...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFra...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `xor`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


## Z

### `ZMMWORD`

```

        EmitIfCountGE ColumnCount,16,<vmovdqu32 zmm0,ZMMWORD PTR [rdx+VectorOffset]>
        EmitIfCountGE ColumnCount,32,<vmovdqu32 zmm1,ZMMWORD PTR...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `ZeroPointValue`

```
;
;       This is set to static_cast<float>(0 - ZeroPointValue).
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zero`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zeroed`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm0`

```

        EmitIfCountGE ColumnCount,16,<vmovdqu32 zmm0,ZMMWORD PTR [rdx+VectorOffset]>
        EmitIfCountGE ColumnCount,32,<vmovdqu32 zmm1,ZMMWORD PTR...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm1`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm10`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm11`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm12`

```
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
   ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm13`

```
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
   ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm14`

```
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
   ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm15`

```
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
        EmitForEachRegister <zmm12,zmm13,zmm14,zmm15>,<vpxord RegItem,RegItem,RegItem>
   ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm16`

```
        dec     rax                         ; convert to 64-bit channel bitmask
        EmitForEachRegister <zmm16,zmm17,zmm18,zmm19>,<vpxord RegItem,...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm17`

```
        dec     rax                         ; convert to 64-bit channel bitmask
        EmitForEachRegister <zmm16,zmm17,zmm18,zmm19>,<vpxord RegItem,...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm18`

```
        dec     rax                         ; convert to 64-bit channel bitmask
        EmitForEachRegister <zmm16,zmm17,zmm18,zmm19>,<vpxord RegItem,...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm19`

```
        dec     rax                         ; convert to 64-bit channel bitmask
        EmitForEachRegister <zmm16,zmm17,zmm18,zmm19>,<vpxord RegItem,...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm2`

```
        shr     rax,16
        EmitForEachRegister <zmm20,zmm21,zmm22,zmm23>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k2,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm20`

```
        shr     rax,16
        EmitForEachRegister <zmm20,zmm21,zmm22,zmm23>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k2,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm21`

```
        shr     rax,16
        EmitForEachRegister <zmm20,zmm21,zmm22,zmm23>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k2,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm22`

```
        shr     rax,16
        EmitForEachRegister <zmm20,zmm21,zmm22,zmm23>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k2,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm23`

```
        shr     rax,16
        EmitForEachRegister <zmm20,zmm21,zmm22,zmm23>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k2,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm24`

```
        shr     rax,16
        EmitForEachRegister <zmm24,zmm25,zmm26,zmm27>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k3,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm25`

```
        shr     rax,16
        EmitForEachRegister <zmm24,zmm25,zmm26,zmm27>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k3,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm26`

```
        shr     rax,16
        EmitForEachRegister <zmm24,zmm25,zmm26,zmm27>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k3,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm27`

```
        shr     rax,16
        EmitForEachRegister <zmm24,zmm25,zmm26,zmm27>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k3,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm28`

```
        shr     eax,16
        EmitForEachRegister <zmm28,zmm29,zmm30,zmm31>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k4,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm29`

```
        shr     eax,16
        EmitForEachRegister <zmm28,zmm29,zmm30,zmm31>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k4,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm3`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm30`

```
        shr     eax,16
        EmitForEachRegister <zmm28,zmm29,zmm30,zmm31>,<vpxord RegItem,RegItem,RegItem>
        kmovw   k4,eax                  ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm31`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm4`

```
        EmitIfCountGE ColumnCount,64,<vmovdqu32 zmm3,ZMMWORD PTR [rdx+rbp+VectorOffset]>
        vpbroadcastd zmm4,DWORD PTR [r10+BroadcastOffset]
   ...
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm5`

```
;
;   zmm5 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm7`

```
IFIDNI <Isa>, <Avx512Core>
;   zmm7 - Supplies a 512-bit with the broadcasted word value 0x0001.
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm8`

```
;
;   zmm8-zmm31 - Supplies the zeroed block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)

### `zmm9`

```
ENDIF
        EmitForEachRegister <zmm8,zmm9,zmm10,zmm11>,<vpxord RegItem,RegItem,RegItem>
        mov     ecx,DWORD PTR KernelFrame.ChannelCount[rsp]
```

[↑ Back to docs](ConvSymKernelAvx512Core_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
