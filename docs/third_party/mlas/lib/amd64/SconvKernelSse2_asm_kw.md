# Keywords Index: SconvKernelSse2.asm

**Source:** `third_party/mlas/lib/amd64/SconvKernelSse2.asm`
**Total Keywords:** 192

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `accumulated`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `accumulators`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `activation`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `add`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `add_immed`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <movups XMMWORD PTR [rbx+rax+16],xmm7>
        add_immed r8,OutputCount*8*4        ; advance ou...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `addps`

```
        mulps   xmm8,xmm10
        addps   xmm0,xmm8
        mulps   xmm9,xmm11
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `advance`

```
        ProcessOutputCountN Sse, KernelFrame, KernelType, 8, FilterCount, 1
        add     rdi,r9                      ; advance input by 1 element
 ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `after`

```
;
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `asm`

```
;
;   SconvKernelSse2.asm
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## B

### `BiasFilter`

```
SconvKernelFunction Nchw, 8, Sse
SconvKernelFunction Nchwc, 8, Sse, BiasFilter
SconvKernelDepthwiseFunction 8, Sse
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `bias`

```
;
; Test if the bias buffer should be accumulated with the output block.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `block`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `blocks`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `buffer`

```
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## C

### `ClearBlock`

```

ClearBlock MACRO FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ComputeBlock`

```

ComputeBlock MACRO KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `clear`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `code`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `compute`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `contents`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `convolution`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## D

### `DWORD`

```
ELSE
        EmitIfCountGE OutputCount, 1, <movss xmm12,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 1, <shufps xmm12,xmm12,0>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Depthwise`

```

IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `DilationWidth`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `dec`

```
        add     rdi,r9                      ; advance input by 1 element
        dec     r10
        jnz     ProcessNextOutputCount
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `description`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## E

### `ELSE`

```
        addps   xmm1,xmm9
ELSE
        EmitIfCountGE OutputCount, 1, <movss xmm12,DWORD PTR [rcx+BroadcastOffset]>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `END`

```

        ENDM

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ENDIF`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <addps xmm7,xmm9>
ENDIF

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `EmitIfCount2GE`

```

        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm0,xmm0>
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm1,xmm1>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `EmitIfCountGE`

```
ELSE
        EmitIfCountGE OutputCount, 1, <movss xmm12,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 1, <shufps xmm12,xmm12,0>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `element`

```
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `elements`

```
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `executed`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `existing`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## F

### `FilterCount`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `FilterStride`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `filter`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `from`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `function`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `fused`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## G

### `Generate`

```
;
; Generate the convolution kernels.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `generated`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `generates`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## H

### `has`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## I

### `IFIDNI`

```

IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `IRP`

```

        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `InputStride`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `inner`

```
;
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `input`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## J

### `jnz`

```
        dec     r10
        jnz     ProcessNextOutputCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## K

### `KernelFrame`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `KernelType`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConvPostProcessFloatSseFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConvPostProcessFloatSseFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `LOCAL`

```

        LOCAL   ProcessNextOutputCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `lea`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## M

### `MACRO`

```

ClearBlock MACRO FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      SkipBiasAddition
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      SkipReluActivation
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `MlasConvPostProcessFloatSseFilter`

```

        LEAF_ENTRY MlasConvPostProcessFloatSseFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `macro`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `maxps`

```
        xorps   xmm15,xmm15
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <maxps xmm0,xmm15>
        EmitIfCount2GE FilterCount, 1, OutputCou...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `mov`

```
IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `movss`

```
ELSE
        EmitIfCountGE OutputCount, 1, <movss xmm12,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 1, <shufps xmm12,xmm12,0>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `movups`

```
IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `mulps`

```
        movups  xmm11,XMMWORD PTR [rcx+16]
        mulps   xmm8,xmm10
        addps   xmm0,xmm8
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Nchw`

```

SconvKernelFunction Nchw, 8, Sse
SconvKernelFunction Nchwc, 8, Sse, BiasFilter
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Nchwc`

```
SconvKernelFunction Nchw, 8, Sse
SconvKernelFunction Nchwc, 8, Sse, BiasFilter
SconvKernelDepthwiseFunction 8, Sse
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `nchw8c`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <movups XMMWORD PTR [rbx+rax+16],xmm7>
        add_immed r8,OutputCount*8*4        ; advance ou...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `number`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## O

### `Output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `OutputCount`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `OutputCountLeftPad`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        add     r10,KernelFrame.OutputCount[rsp]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `OutputCountRightPad`

```
        add     r10,KernelFrame.OutputCount[rsp]
        add     r10,KernelFrame.OutputCountRightPad[rsp]

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision convolution
;   operation.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## P

### `PTR`

```
IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ProcessFilterCountN`

```

ProcessFilterCountN MACRO KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ProcessNextOutputCount`

```

        LOCAL   ProcessNextOutputCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ProcessOutputCountN`

```
ProcessNextOutputCount:
        ProcessOutputCountN Sse, KernelFrame, KernelType, 8, FilterCount, 1
        add     rdi,r9                      ; adva...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ProcessPointwiseFilterCountN`

```

ProcessPointwiseFilterCountN MACRO FilterCount

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ProcessPointwiseOutputCountN`

```
ProcessNextOutputCount:
        ProcessPointwiseOutputCountN Sse, 8, FilterCount, 1
        add     rdi,r9                      ; advance input by 1 e...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `parameter`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `plus`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `pointwise`

```
;   This macro generates code to compute the convolution for a specified number
;   of filter rows for a pointwise convolution.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `process`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `produce`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## R

### `ReLU`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `r10`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        add     r10,KernelFrame.OutputCount[rsp]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `r12`

```
;
;   r12 - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `r15`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rax`

```
IF FilterCount GT 2
        lea     rbx,[r8+rax*2]              ; compute output plus 2 rows
ENDIF
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `ret`

```
        add_immed r8,OutputCount*8*4        ; advance output by N nchw8c blocks
        ret

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rows`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `rsp`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        add     r10,KernelFrame.OutputCount[rsp]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## S

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SconvKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
        .list
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SconvKernelDepthwiseFunction`

```
SconvKernelFunction Nchwc, 8, Sse, BiasFilter
SconvKernelDepthwiseFunction 8, Sse
SconvKernelPointwiseFunction Sse, BiasFilter
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SconvKernelFunction`

```

SconvKernelFunction Nchw, 8, Sse
SconvKernelFunction Nchwc, 8, Sse, BiasFilter
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SconvKernelPointwiseFunction`

```
SconvKernelDepthwiseFunction 8, Sse
SconvKernelPointwiseFunction Sse, BiasFilter

```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SconvKernelSse2`

```
;
;   SconvKernelSse2.asm
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SkipAccumulateOutput`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
        EmitIfCount2GE FilterCount, 1, OutputCount, 1,...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SkipBiasAddition`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      SkipBiasAddition
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <movups...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `SkipReluActivation`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      SkipReluActivation
        xorps   xmm15,xmm15
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Sse`

```
;
;   SconvKernelSse2.asm
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Store`

```
;
; Store the output block in the output buffer.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `StrideWidth`

```
;
;   r9 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `Supplies`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `see`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `should`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `shufps`

```
        EmitIfCountGE OutputCount, 1, <movss xmm12,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 1, <shufps xmm12,xmm12,0>
     ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `specified`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `stores`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## T

### `Test`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `test`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `then`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `type`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## V

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## W

### `with`

```
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


## X

### `XMMWORD`

```
IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm0`

```
;
;   xmm0-xmm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm1`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm0,xmm0>
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm1,xmm1>
    ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm10`

```
        movups  xmm9,XMMWORD PTR [rdx+16]
        movups  xmm10,XMMWORD PTR [rcx]
        movups  xmm11,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm11`

```
        movups  xmm10,XMMWORD PTR [rcx]
        movups  xmm11,XMMWORD PTR [rcx+16]
        mulps   xmm8,xmm10
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm12`

```
ELSE
        EmitIfCountGE OutputCount, 1, <movss xmm12,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 1, <shufps xmm12,xmm12,0>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm13`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <movups xmm12,XMMWORD PTR [rbx]>
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <movups...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm14`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <movups xmm13,XMMWORD PTR [rbx+16]>
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <mov...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm15`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <movups xmm14,XMMWORD PTR [rbx+rax]>
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <mo...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm2`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm1,xmm1>
        EmitIfCount2GE FilterCount, 2, OutputCount, 1, <xorps xmm2,xmm2>
    ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm3`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 1, <xorps xmm2,xmm2>
        EmitIfCount2GE FilterCount, 2, OutputCount, 1, <xorps xmm3,xmm3>
    ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm4`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 1, <xorps xmm3,xmm3>
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <xorps xmm4,xmm4>
    ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm5`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <xorps xmm4,xmm4>
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <xorps xmm5,xmm5>
    ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm6`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <xorps xmm5,xmm5>
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <xorps xmm6,xmm6>
    ...
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm7`

```
;
;   xmm0-xmm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm8`

```
IFIDNI <KernelType>, <Depthwise>
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xmm9`

```
        movups  xmm8,XMMWORD PTR [rdx]
        movups  xmm9,XMMWORD PTR [rdx+16]
        movups  xmm10,XMMWORD PTR [rcx]
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)

### `xorps`

```

        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm0,xmm0>
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <xorps xmm1,xmm1>
```

[↑ Back to docs](SconvKernelSse2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
