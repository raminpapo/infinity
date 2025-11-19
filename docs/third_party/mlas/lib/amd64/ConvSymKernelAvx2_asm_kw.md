# Keywords Index: ConvSymKernelAvx2.asm

**Source:** `third_party/mlas/lib/amd64/ConvSymKernelAvx2.asm`
**Total Keywords:** 427

---


## A

### `AVX`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `AVX2`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `AccumReg`

```
;
;   AccumReg - Supplies the register to accumulate into.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Apply`

```
;
; Apply the bias and convert the block accumulators to intermediate float values.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `AssembleAvxVnni`

```
INCLUDE ConvSymKernelCommon.inc
INCLUDE AssembleAvxVnni.inc
        .list
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Avx2`

```
;
;   ConvSymKernelAvx2.asm
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `AvxVnni`

```
INCLUDE ConvSymKernelCommon.inc
INCLUDE AssembleAvxVnni.inc
        .list
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `above`

```
ProcessRemainingBlocks:
        add     rax,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `access`

```
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `accumulate`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `accumulator`

```
;
;   Vec1Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `accumulators`

```
;
;   ymm4-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `add`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `additional`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `address`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `advance`

```
        ComputeBlock Isa,RowCount,3*64,12
        add     r10,4*4                     ; advance input base address
        add     rdx,4*16*4         ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `alloc_stack`

```
        push_reg r13
        alloc_stack (ConvSymKernelFrame.SavedR13)
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `also`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `and`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `apply`

```
; Offset each value by the per-channel bias value, convert to floating point,
; and apply the output scale.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `are`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `asm`

```
;
;   ConvSymKernelAvx2.asm
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Bias`

```
        mov     r11d,DWORD PTR ConvSymKernelFrame.ChannelCount[rsp]
        mov     rcx,ConvSymPostProcessParams.Bias[rdx]
        mov     r9,ConvSymP...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from the input to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `BroadcastScaleValue`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      BroadcastScaleValue
        vmovups ymm1,YMMWORD PTR [r9]       ; load low sc...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `base`

```
;
;   r10 - Supplies the address of the base of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `batches`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `bias`

```
;
;   ymm0 - Supplies the integer bias vector.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `bit`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `blank`

```
;
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `block`

```
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `blocks`

```
ComputeBlockLoopDone:
        dec     r9                          ; decrement input blocks remaining
        jnz     ProcessNextInputBlock
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `bpl`

```
ProcessNextInputBlock:
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      InputIndirection
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `broadcast`

```
;
;   ymm2 - Supplies the broadcast value loaded from the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `broadcasted`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `buffer`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `bytes`

```
;
; Pack with saturation and store 16 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## C

### `ChannelCount`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ChannelOffset`

```
;
;   ChannelOffset - Supplies the byte offset from the indirection buffer base
;       address for this iteration.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Channels`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Clip`

```
;
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlock`

```

ComputeBlock MACRO Isa, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockBy1Loop`

```
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ComputeBlockLoopExit
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockBy4Loop`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockLoop`

```

ComputeBlockLoop MACRO Isa, RowCount, UnrollLoop

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockLoopBy2`

```
        cmp     ebx,2                       ; output count <= 2?
        jbe     ComputeBlockLoopBy2
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockLoopBy4`

```
        cmp     ebx,4                       ; output count <= 4?
        jbe     ComputeBlockLoopBy4
        ComputeBlockLoop Isa,6,UnrollLoop
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockLoopDone`

```

ComputeBlockLoopDone:
        dec     r9                          ; decrement input blocks remaining
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockLoopExit`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ComputeBlockLoopExit

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ComputeBlockLoopStart`

```
        mov     r10,rcx
        jmp     ComputeBlockLoopStart

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymDepthwiseKernelFrame`

```
        push_reg r13
        alloc_stack (ConvSymDepthwiseKernelFrame.SavedR13)
        save_xmm128 xmm6,ConvSymDepthwiseKernelFrame.SavedXmm6
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymDepthwiseKernelFunction`

```

ConvSymDepthwiseKernelFunction MACRO Isa

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymKernelAvx2`

```
;
;   ConvSymKernelAvx2.asm
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymKernelFrame`

```
        push_reg r13
        alloc_stack (ConvSymKernelFrame.SavedR13)
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymKernelFunction`

```

ConvSymKernelFunction MACRO Isa

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvSymPostProcessParams`

```
        mov     r11d,DWORD PTR ConvSymKernelFrame.ChannelCount[rsp]
        mov     rcx,ConvSymPostProcessParams.Bias[rdx]
        mov     r9,ConvSymP...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Convert`

```

ConvertAccumulatorToFloatRegList MACRO RegList

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvertAccumulatorToFloatRegList`

```

ConvertAccumulatorToFloatRegList MACRO RegList

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvertFloatToIntegerRegList`

```

ConvertFloatToIntegerRegList MACRO RegList

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvertFloatsToIntegers`

```
        cmp     r11d,8                      ; output single vector?
        jbe     ConvertFloatsToIntegers
        vmovdqu ymm0,YMMWORD PTR [rcx+8*4]...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvertHighAccumulatorsToFloat`

```
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      ConvertHighAccumulatorsToFloat
        vmovups ymm1,YMMWORD PTR [r9+8*4]   ; ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ConvertLowAccumulatorsToFloat`

```
        vmovups ymm1,YMMWORD PTR [r9]       ; load low scale vector
        jmp     ConvertLowAccumulatorsToFloat

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `cell`

```
;
;   This macro generates code to multiply and accumulate a single cell of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `channel`

```
;
;   rax - Supplies the number of input channels.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `channels`

```
;
;   rax - Supplies the number of input channels.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `clear`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
;       indirection buffer. Every pointer in the indirection buffer...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `clip`

```
;
;   ymm0 - Supplies the broadcasted minimum clip float value.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `cmovb`

```
        cmp     ebx,2
        cmovb   r11,r10                     ; use first row if output count is small
        cmovbe  r12,r10
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `cmovbe`

```
        cmovb   r11,r10                     ; use first row if output count is small
        cmovbe  r12,r10
        cmp     ebx,4
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `cmp`

```
ELSE
        vpcmpeqw ymm12,ymm12,ymm12          ; generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              ; generate 256-bi...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `code`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `controlling`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `convert`

```
;
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `converting`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `convolution`

```
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `correct`

```
ProcessRemainingBlocks:
        add     rax,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `count`

```
;
;       This implementation requires the count to be a multiple of 4.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `counts`

```
;
; Process the tail output counts out of line with a reduced block size.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `covered`

```
;
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from co...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## D

### `DWORD`

```
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
        EmitIfCountGE RowCount,1,<vpbroadcastd ymm2,DWORD PTR [r10+BroadcastOffset]>
        Em...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `DepthwiseMultiplyAccumulateCell`

```

DepthwiseMultiplyAccumulateCellAvx2 MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `DepthwiseMultiplyAccumulateCellAvx2`

```

DepthwiseMultiplyAccumulateCellAvx2 MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `DepthwiseMultiplyAccumulateCellAvxVnni`

```

DepthwiseMultiplyAccumulateCellAvxVnni MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `data`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `dec`

```
        add     rdx,4*16*4                  ; advance filter address
        sub     rax,4*4                     ; decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `decrement`

```
        add     rdx,4*16*4                  ; advance filter address
        sub     rax,4*4                     ; decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `deltas`

```
        add     rcx,8                       ; advance indirection buffer address
        sub     r11,r10                     ; compute deltas from bas...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `depthwise`

```
;
;   This macro generates code for the inner kernel to compute a depthwise
;   convolution for the elements of an output row for a set of filter rows...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `directly`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## E

### `ELSE`

```
;       This implementation requires the count to be in the range 1 to 6.
ELSE
;       This implementation requires the count to be in the range 1 to ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `END`

```

        ENDM

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ENDIF`

```
        jz      ComputeBlockLoopExit
ENDIF

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `EmitForEachRegister`

```

        EmitForEachRegister <RegList>,<vpaddd RegItem,RegItem,ymm0>
        EmitForEachRegister <RegList>,<vcvtdq2ps RegItem,RegItem>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `EmitIfCountGE`

```
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
        EmitIfCountGE RowCount,1,<vpbroadcastd ymm2,DWORD PTR [r10+BroadcastOffset]>
        Em...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Every`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
;       indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ExitKernel`

```

ExitKernel:
        vzeroupper
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `each`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ebp`

```
        mov     rsi,ConvSymKernelFrame.InputChannels[rsp]
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        vpxor   xmm4,xmm4,...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ebx`

```
        lea     rdi,[r9*8]
        mov     ebx,DWORD PTR ConvSymKernelFrame.OutputCount[rsp]
        mov     rsi,ConvSymKernelFrame.InputChannels[rsp]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `effectively`

```
;
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transf...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `either`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `element`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## F

### `Filter`

```
;
;   Filter (rdx) - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `filter`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `first`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `flags`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `float`

```
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `floating`

```
;
; Offset each value by the per-channel bias value, convert to floating point,
; and apply the output scale.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `fourth`

```
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `from`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## G

### `GEMM`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Generate`

```
;
; Generate the convolution kernels.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `generate`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `generates`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `grouped`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## H

### `high`

```
;
;   Vec2Reg - Supplies the high block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## I

### `IFIDNI`

```
;
IFIDNI <Isa>, <AvxVnni>
;       This implementation requires the count to be in the range 1 to 6.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `IFNB`

```

IFNB <UnrollLoop>
        sub     rax,4*4
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `INT_MAX`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `INT_MIN`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Im2Col`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `InputChannels`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `InputDirect`

```

InputDirect:
        xor     r10,r10
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `InputIndirection`

```
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      InputIndirection

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `improve`

```
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `indirection`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
;       indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `inner`

```
;
;   This macro generates code for the inner kernel to compute a convolution
;   for the elements of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `input`

```
;
;   ymm2 - Supplies the broadcast value loaded from the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `instruction`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `integers`

```
;
;   This macro generates code to convert float values to 32-bit integers in the
;   range 0 to 255.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `intermediate`

```
;
;   ymm3 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `into`

```
;
;   AccumReg - Supplies the register to accumulate into.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `iteration`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## J

### `jae`

```
        sub     rax,4*4                     ; decrement elements remaining
        jae     ComputeBlockBy4Loop

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `jbe`

```
        cmp     ebx,2                       ; output count <= 2?
        jbe     ComputeBlockLoopBy2
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `jmp`

```
        mov     r10,rcx
        jmp     ComputeBlockLoopStart

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `jnz`

```
        sub     rax,4                       ; decrement elements remaining
        jnz     ComputeBlockBy1Loop

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## K

### `KernelFlags`

```
;
;   KernelFlags - Supplies additional flags controlling the operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `KernelSize`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `keeps`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## L

### `LOCAL`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `lea`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
;       indirection buffer. Every pointer in the indirection buffer...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `length`

```
;       indirection buffer. Every pointer in the indirection buffer points at a
;       InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `line`

```
;
; Process the tail output counts out of line with a reduced block size.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `load`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `loaded`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `loop`

```
;
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `low`

```
;
;   Vec1Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## M

### `MACRO`

```

MultiplyAccumulateRowAvx2 MACRO Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
        vmovdqu ymm0,YMMWORD PTR [rcx]      ; load low bias vector
        test    bpl,MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        jz      BroadcastS...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MaximumValue`

```
        vbroadcastss ymm0,DWORD PTR ConvSymPostProcessParams.MinimumValue[rdx]
        vbroadcastss ymm1,DWORD PTR ConvSymPostProcessParams.MaximumVal...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MinimumValue`

```
ConvertFloatsToIntegers:
        vbroadcastss ymm0,DWORD PTR ConvSymPostProcessParams.MinimumValue[rdx]
        vbroadcastss ymm1,DWORD PTR ConvSymPos...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MlasConvSymDepthwiseKernel`

```

        NESTED_ENTRY MlasConvSymDepthwiseKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MlasConvSymKernel`

```

        NESTED_ENTRY MlasConvSymKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Mult1Reg`

```
;
;   Mult1Reg - Supplies the first multiplication operand register. This register
;       may be trashed on return.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Mult2Reg`

```
;
;   Mult2Reg - Supplies the second multiplication operand register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MultiplyAccumulateRow`

```

MultiplyAccumulateRowAvx2 MACRO Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MultiplyAccumulateRowAvx2`

```

MultiplyAccumulateRowAvx2 MACRO Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `MultiplyAccumulateRowAvxVnni`

```

MultiplyAccumulateRowAvxVnni MACRO Vec1Reg, Vec2Reg

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `macro`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `matrix`

```
;
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `maximum`

```
;
;   ymm1 - Supplies the broadcasted maximum clip float value.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `may`

```
;   Mult1Reg - Supplies the first multiplication operand register. This register
;       may be trashed on return.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `minimum`

```
;
;   ymm0 - Supplies the broadcasted minimum clip float value.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE ConvSymKernelCommon.inc
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `mov`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm6,ConvSymKernelFrame.SavedXmm6[rsp]
        movaps  xmm7,ConvSymKernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `multiplication`

```
;
;   Mult1Reg - Supplies the first multiplication operand register. This register
;       may be trashed on return.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `multiply`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasConvSymKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasConvSymKernel&Isa&, _TEXT

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `next`

```
        DepthwiseMultiplyAccumulateCell&Isa& ymm10,ymm2,ymm0
        add     rdx,rsi                     ; advance filter to next kernel
        Depth...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `non`

```
;
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## O

### `Offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Output`

```
;       padding values). These are grouped in batches of length KernelSize.
;       These batches are then repeated OutputCount times.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `OutputChannels`

```
;
;   OutputChannels - Supplies the number of output channels.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `OutputCount`

```
;       padding values). These are grouped in batches of length KernelSize.
;       These batches are then repeated OutputCount times.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `OutputZeroPoint`

```
        vbroadcastss ymm1,DWORD PTR ConvSymPostProcessParams.MaximumValue[rdx]
        vpbroadcastd ymm2,DWORD PTR ConvSymPostProcessParams.OutputZero...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `offsets`

```
;
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `operand`

```
;
;   Mult1Reg - Supplies the first multiplication operand register. This register
;       may be trashed on return.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `operate`

```
;
;   RegList - Supplies the list of vector registers to operate on.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `out`

```
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `output`

```
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `outside`

```
; Clip the float values to the integer range covered by the output zero point.
; This also keeps values outside the range INT_MIN to INT_MAX from conv...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `over`

```
ProcessRemainingBlocks:
        add     rax,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## P

### `PTR`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Pack`

```
;
; Pack with saturation and store 16 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `PostProcessParams`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Process`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ProcessNextInputBlock`

```

ProcessNextInputBlock:
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ProcessRemainingBlocks`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `padding`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `parameter`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `per`

```
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `performance`

```
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `point`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `pointer`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `points`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `pointwise`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `pop`

```

        pop     r13
        pop     r12
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `post`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `process`

```
;
;   PostProcessParams - Supplies the address of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `produce`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `produces`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## Q

### `QWORD`

```
ENDIF
        mov     r10,QWORD PTR [rcx]
        mov     r11,QWORD PTR [r11]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## R

### `RegItem`

```

        EmitForEachRegister <RegList>,<vpaddd RegItem,RegItem,ymm0>
        EmitForEachRegister <RegList>,<vcvtdq2ps RegItem,RegItem>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `RegList`

```
;
;   RegList - Supplies the list of vector registers to operate on.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r10`

```
;
;   r10 - Supplies the address of the base of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r11`

```
;
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r11d`

```
        mov     rsi,ConvSymKernelFrame.OutputChannels[rsp]
        mov     r11d,DWORD PTR ConvSymKernelFrame.ChannelCount[rsp]
        mov     rcx,Con...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r12`

```
        EmitIfCountGE RowCount,2,<MultiplyAccumulateRow&Isa& ymm6,ymm7>
        EmitIfCountGE RowCount,3,<vpbroadcastd ymm2,DWORD PTR [r10+r12+Broadca...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r13`

```
;
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r14`

```
        EmitIfCountGE RowCount,4,<MultiplyAccumulateRow&Isa& ymm10,ymm11>
        EmitIfCountGE RowCount,5,<vpbroadcastd ymm2,DWORD PTR [r10+r14+Broad...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `r15`

```
;
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `range`

```
;   This macro generates code to convert float values to 32-bit integers in the
;   range 0 to 255.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rax`

```
;
;   rax - Supplies the number of input channels.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi
        push_reg r12
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `reduced`

```
;
; Process the tail output counts out of line with a reduced block size.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `register`

```
;
;   Vec1Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `registers`

```
;
;   RegList - Supplies the list of vector registers to operate on.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `relative`

```
;
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `reload`

```
ComputeBlockLoopStart:
        mov     rax,rsi                     ; reload input channels
        cmp     ebx,2                       ; output count ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `remaining`

```
        add     rdx,4*16*4                  ; advance filter address
        sub     rax,4*4                     ; decrement elements remaining
      ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `repeated`

```
;       padding values). These are grouped in batches of length KernelSize.
;       These batches are then repeated OutputCount times.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `requires`

```
;
;       This implementation requires the count to be a multiple of 4.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `results`

```
;
;   ymm3 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `routine`

```
;
;   This routine is the inner kernel to compute a convolution for the elements
;   of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `row`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `rsp`

```
        lea     rdi,[r9*8]
        mov     ebx,DWORD PTR ConvSymKernelFrame.OutputCount[rsp]
        mov     rsi,ConvSymKernelFrame.InputChannels[rsp]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## S

### `SavedR13`

```
        push_reg r13
        alloc_stack (ConvSymKernelFrame.SavedR13)
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedR14`

```
IFIDNI <Isa>, <AvxVnni>
        save_reg r14,ConvSymKernelFrame.SavedR14
        save_reg r15,ConvSymKernelFrame.SavedR15
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedR15`

```
        save_reg r14,ConvSymKernelFrame.SavedR14
        save_reg r15,ConvSymKernelFrame.SavedR15
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm10`

```
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelF...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm11`

```
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelFrame.SavedXmm11
        save_xmm128 xmm12,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm12`

```
        save_xmm128 xmm11,ConvSymKernelFrame.SavedXmm11
        save_xmm128 xmm12,ConvSymKernelFrame.SavedXmm12
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm13`

```
IFIDNI <Isa>, <AvxVnni>
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm14`

```
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm15`

```
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKernelFrame.SavedXmm15
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm6`

```
ENDIF
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm7`

```
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm8`

```
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `SavedXmm9`

```
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFra...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Scale`

```
        mov     rcx,ConvSymPostProcessParams.Bias[rdx]
        mov     r9,ConvSymPostProcessParams.Scale[rdx]
        lea     r10,[rsi*2+rsi]         ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput1By16`

```
        ja      StoreQuantizedOutput2By16
        jmp     StoreQuantizedOutput1By16

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput1By8`

```
        ja      StoreQuantizedOutput2By8
        jmp     StoreQuantizedOutput1By8

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput2By16`

```
        cmp     ebx,1
        ja      StoreQuantizedOutput2By16
        jmp     StoreQuantizedOutput1By16
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput2By8`

```
        cmp     ebx,1
        ja      StoreQuantizedOutput2By8
        jmp     StoreQuantizedOutput1By8
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput3By16`

```
        ja      StoreQuantizedOutput4By16
        je      StoreQuantizedOutput3By16
        cmp     ebx,1
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput3By8`

```
        ja      StoreQuantizedOutput4By8
        je      StoreQuantizedOutput3By8
        cmp     ebx,1
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput4By16`

```
        cmp     ebx,3
        ja      StoreQuantizedOutput4By16
        je      StoreQuantizedOutput3By16
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput4By8`

```
        cmp     ebx,3
        ja      StoreQuantizedOutput4By8
        je      StoreQuantizedOutput3By8
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput5By16`

```
        ja      StoreQuantizedOutput6By16
        je      StoreQuantizedOutput5By16
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput5By8`

```
        ja      StoreQuantizedOutput6By8
        je      StoreQuantizedOutput5By8
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput6By16`

```
        cmp     ebx,5
        ja      StoreQuantizedOutput6By16
        je      StoreQuantizedOutput5By16
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutput6By8`

```
        cmp     ebx,5
        ja      StoreQuantizedOutput6By8
        je      StoreQuantizedOutput5By8
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutputBy16`

```

StoreQuantizedOutputBy16:
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `StoreQuantizedOutputBy8`

```
        cmp     r11d,8                      ; output single vector?
        jbe     StoreQuantizedOutputBy8
IFIDNI <Isa>, <AvxVnni>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Supplies`

```
;
;   Vec1Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `saturation`

```
;
; Pack with saturation and store 16 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `save_reg`

```
IFIDNI <Isa>, <AvxVnni>
        save_reg r14,ConvSymKernelFrame.SavedR14
        save_reg r15,ConvSymKernelFrame.SavedR15
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `save_xmm128`

```
ENDIF
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `scale`

```
;
;   ymm1 - Supplies the output scale vector.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `scratch`

```
;
;   ymm3 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `second`

```
;
;   ymm1 - Supplies the second vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `set`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `should`

```
;
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `single`

```
;
;   This macro generates code to multiply and accumulate a single row of the
;   output block.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `sixth`

```
;   r11-r15 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through sixth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `size`

```
;
;   KernelSize (r9) - Supplies the size of the kernel.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `small`

```
        cmp     ebx,2
        cmovb   r11,r10                     ; use first row if output count is small
        cmovbe  r12,r10
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `static_cast`

```
;
;       This is set to static_cast<float>(0 - ZeroPointValue).
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `store`

```
;
; Pack with saturation and store 16 bytes to the output buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `sub`

```
IFNB <UnrollLoop>
        sub     rax,4*4
        jb      ProcessRemainingBlocks
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `subtract`

```
ProcessRemainingBlocks:
        add     rax,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `such`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `symmetric`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## T

### `The`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `These`

```
;       InputChannels length vector (either from the input tensor or a vector of
;       padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the symmetric quantized integer
;   convolution operation.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `tail`

```
;
; Process the tail output counts out of line with a reduced block size.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `tensor`

```
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `test`

```
ProcessNextInputBlock:
        test    bpl,MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        jz      InputIndirection
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `then`

```
;
;       If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
;       directly at the input tensor.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `this`

```
;
;   ChannelCount - Supplies the number of channels this iteration produces.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `through`

```
;   r11-r13 - Supplies the relative byte offsets from the base of the input
;       buffer to access the second through fourth rows.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `times`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the input and filter data pointers.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `transform`

```
; The input buffer points directly at the input data and this is effectively a
; GEMM operation (such as a pointwise convolution or an Im2Col transfor...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `trashed`

```
;   Mult1Reg - Supplies the first multiplication operand register. This register
;       may be trashed on return.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## U

### `UnrollLoop`

```
;
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `unrolled`

```
;
;   UnrollLoop - Supplies a non-blank value if the loop should be unrolled to
;       improve performance.
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `use`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## V

### `VNNI`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Value`

```
;
;       This is set to static_cast<float>(0 - ZeroPointValue).
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Vec1Reg`

```
;
;   Vec1Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `Vec2Reg`

```
;
;   Vec2Reg - Supplies the high block accumulator register.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from the filter to fetch elements.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `VpdpbusdsYmmYmmYmm`

```

        VpdpbusdsYmmYmmYmm Vec1Reg,ymm2,ymm0
        VpdpbusdsYmmYmmYmm Vec2Reg,ymm2,ymm1
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `value`

```
;
;   ymm2 - Supplies the broadcast value loaded from the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `values`

```
;   This macro generates code to convert the block accumulators from the matrix
;   multiply loop to float values.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vbroadcastss`

```
BroadcastScaleValue:
        vbroadcastss ymm1,DWORD PTR [r9]

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vcvtdq2ps`

```
        EmitForEachRegister <RegList>,<vpaddd RegItem,RegItem,ymm0>
        EmitForEachRegister <RegList>,<vcvtdq2ps RegItem,RegItem>
        EmitForE...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vcvtps2dq`

```

        EmitForEachRegister <RegList>,<vcvtps2dq RegItem,RegItem>
        EmitForEachRegister <RegList>,<vpaddd RegItem,RegItem,ymm2>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vector`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vextracti128`

```
StoreQuantizedOutput6By16:
        vextracti128 xmm0,ymm14,1
        vpackusdw xmm14,xmm14,xmm0
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vmaxps`

```

        EmitForEachRegister <RegList>,<vmaxps RegItem,RegItem,ymm0>
        EmitForEachRegister <RegList>,<vminps RegItem,RegItem,ymm1>
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vminps`

```
        EmitForEachRegister <RegList>,<vmaxps RegItem,RegItem,ymm0>
        EmitForEachRegister <RegList>,<vminps RegItem,RegItem,ymm1>

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vmovdqu`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vmovq`

```
        vpackuswb xmm14,xmm14,xmm14
        vmovq   QWORD PTR [r10+rsi*2],xmm14

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vmovups`

```
        jz      BroadcastScaleValue
        vmovups ymm1,YMMWORD PTR [r9]       ; load low scale vector
        jmp     ConvertLowAccumulatorsToFloat
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vmulps`

```
        EmitForEachRegister <RegList>,<vcvtdq2ps RegItem,RegItem>
        EmitForEachRegister <RegList>,<vmulps RegItem,RegItem,ymm1>

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpackusdw`

```
        vextracti128 xmm0,ymm14,1
        vpackusdw xmm14,xmm14,xmm0
        vextracti128 xmm1,ymm15,1
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpackuswb`

```
        vpackusdw xmm15,xmm15,xmm1
        vpackuswb xmm14,xmm14,xmm15
        vmovdqu XMMWORD PTR [r10+rsi*2],xmm14
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpaddd`

```
        vpmaddwd ymm3,ymm3,ymm12
        vpaddd Vec1Reg,Vec1Reg,ymm3
        vpmaddubsw ymm2,ymm2,ymm1
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpbroadcastd`

```
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
        EmitIfCountGE RowCount,1,<vpbroadcastd ymm2,DWORD PTR [r10+BroadcastOffset]>
        Em...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpcmpeqw`

```
ELSE
        vpcmpeqw ymm12,ymm12,ymm12          ; generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              ; generate 256-bi...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
        vpaddd Vec1Reg,Vec1Reg,ymm3
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpmovsxbd`

```
ProcessNextInputBlock:
        vpmovsxbd ymm0,QWORD PTR [rdx]
        vpmovsxbd ymm1,QWORD PTR [rdx+8]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpmovzxbd`

```
        add     rcx,8                       ; advance indirection buffer address
        vpmovzxbd ymm2,QWORD PTR [r10+rax]
        vpmovzxbd ymm3,QWO...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm12,ymm12,ymm12          ; generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              ; generate 256-bit wor...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vpxor`

```
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,ConvSymKernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## W

### `with`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `word`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## X

### `XMMWORD`

```
        vpackuswb xmm14,xmm14,xmm15
        vmovdqu XMMWORD PTR [r10+rsi*2],xmm14

```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm0`

```
StoreQuantizedOutput6By16:
        vextracti128 xmm0,ymm14,1
        vpackusdw xmm14,xmm14,xmm0
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm1`

```
ENDIF
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelF...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,ConvSymKernelFrame.SavedXmm10
        save_xmm128 xmm11,ConvSymKernelFrame.SavedXmm11
        save_xmm128 xmm12,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm12`

```
ENDIF
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm13`

```
IFIDNI <Isa>, <AvxVnni>
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,ConvSymKernelFrame.SavedXmm13
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKerne...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,ConvSymKernelFrame.SavedXmm14
        save_xmm128 xmm15,ConvSymKernelFrame.SavedXmm15
ENDIF
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm4`

```
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm5`

```
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
        vpxor   xmm6,xmm6,xmm6
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm6`

```
ENDIF
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,ConvSymKernelFrame.SavedXmm6
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,ConvSymKernelFrame.SavedXmm7
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFram...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,ConvSymKernelFrame.SavedXmm8
        save_xmm128 xmm9,ConvSymKernelFrame.SavedXmm9
        save_xmm128 xmm10,ConvSymKernelFra...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `xor`

```
        mov     ebp,DWORD PTR ConvSymKernelFrame.KernelFlags[rsp]
        vpxor   xmm4,xmm4,xmm4
        vpxor   xmm5,xmm5,xmm5
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## Y

### `YMMWORD`

```

        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm0`

```
;
;   ymm0 - Supplies the first vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm1`

```
;
;   ymm1 - Supplies the second vector loaded from the filter buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm10`

```
        EmitIfCountGE RowCount,4,<vpbroadcastd ymm2,DWORD PTR [r10+r13+BroadcastOffset]>
        EmitIfCountGE RowCount,4,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm11`

```
;
;   ymm4-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm12`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm13`

```
        EmitIfCountGE RowCount,5,<vpbroadcastd ymm2,DWORD PTR [r10+r14+BroadcastOffset]>
        EmitIfCountGE RowCount,5,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm14`

```
        EmitIfCountGE RowCount,6,<vpbroadcastd ymm2,DWORD PTR [r10+r15+BroadcastOffset]>
        EmitIfCountGE RowCount,6,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm15`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm2`

```
;
;   ymm2 - Supplies the broadcast value loaded from the input buffer.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm3`

```
;
;   ymm3 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm4`

```
;
;   ymm4-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm5`

```
        EmitIfCountGE RowCount,1,<vpbroadcastd ymm2,DWORD PTR [r10+BroadcastOffset]>
        EmitIfCountGE RowCount,1,<MultiplyAccumulateRow&Isa& ymm4...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm6`

```
        EmitIfCountGE RowCount,2,<vpbroadcastd ymm2,DWORD PTR [r10+r11+BroadcastOffset]>
        EmitIfCountGE RowCount,2,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm7`

```
        EmitIfCountGE RowCount,2,<vpbroadcastd ymm2,DWORD PTR [r10+r11+BroadcastOffset]>
        EmitIfCountGE RowCount,2,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm8`

```
        EmitIfCountGE RowCount,3,<vpbroadcastd ymm2,DWORD PTR [r10+r12+BroadcastOffset]>
        EmitIfCountGE RowCount,3,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `ymm9`

```
        EmitIfCountGE RowCount,3,<vpbroadcastd ymm2,DWORD PTR [r10+r12+BroadcastOffset]>
        EmitIfCountGE RowCount,3,<MultiplyAccumulateRow&Isa& ...
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


## Z

### `ZeroPointValue`

```
;
;       This is set to static_cast<float>(0 - ZeroPointValue).
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)

### `zero`

```
;
;   ymm2 - Supplies the broadcasted zero point integer value.
;
```

[↑ Back to docs](ConvSymKernelAvx2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
