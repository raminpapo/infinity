# Keywords Index: SconvKernelAvx.asm

**Source:** `third_party/mlas/lib/amd64/SconvKernelAvx.asm`
**Total Keywords:** 212

---


## A

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Avx`

```
;
;   SconvKernelAvx.asm
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `above`

```
ProcessRemainingOutputCount:
        add     r10,2                       ; correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `accumulated`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `accumulators`

```
;
;   ymm0-ymm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `activation`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `add`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `add_immed`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 3, <vmovups YMMWORD PTR [rbx+rax+64],ymm11>
        add_immed r8,OutputCount*8*4        ; advance ...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `advance`

```
        ProcessOutputCountN Avx, KernelFrame, KernelType, 8, FilterCount, 2
        lea     rdi,[rdi+r9*2]              ; advance input by 2 elements
...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `after`

```
;
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `any`

```
;
; Process the output blocks that do not include any padding.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `asm`

```
;
;   SconvKernelAvx.asm
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## B

### `BiasFilter`

```
SconvKernelFunction Nchw, 8, Avx
SconvKernelFunction Nchwc, 8, Avx, BiasFilter
SconvKernelDepthwiseFunction 8, Avx
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `bias`

```
;
; Test if the bias buffer should be accumulated with the output block.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `block`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `blocks`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `buffer`

```
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## C

### `ComputeBlock`

```

ComputeBlock MACRO KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `call`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleAvxFilter&FilterCount

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `code`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `compute`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `contents`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `convolution`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `correct`

```
ProcessRemainingOutputCount:
        add     r10,2                       ; correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## D

### `DWORD`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ym...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Depthwise`

```

IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `DilationWidth`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `description`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## E

### `ELSE`

```
        EmitIfCountGE OutputCount, 2, <vaddps ymm4,ymm4,ymm9>
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastO...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `END`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 2, <vaddps ymm7,ymm7,ymm11>
ENDIF
ENDIF
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ENDIF`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 2, <vaddps ymm7,ymm7,ymm11>
ENDIF
ENDIF
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `EmitIfCount2GE`

```
        EmitIfCountGE FilterCount, 1, <vmovups ymm12,YMMWORD PTR [rdx+VectorOffset]>
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vmulps ym...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `EmitIfCountGE`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount,...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ExitKernel`

```
        add     r10,KernelFrame.OutputCountRightPad[rsp]
        jz      ExitKernel
        call    MlasConv&KernelType&FloatSingleAvxFilter&FilterCou...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `elements`

```
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `executed`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `existing`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## F

### `FilterCount`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `FilterStride`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `FloatSingleAvxFilter`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleAvxFilter&FilterCount

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `filter`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `from`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `function`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `fused`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## G

### `Generate`

```
;
; Generate the convolution kernels.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `generated`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `generates`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## H

### `has`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## I

### `IFIDNI`

```

IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `IRP`

```

        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1, 2, 3>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `InputStride`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `include`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `inner`

```
;
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `input`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## J

### `jae`

```
        sub     r10,2
        jae     ProcessNextOutputCountBy2

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## K

### `KernelFrame`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `KernelType`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConvPostProcessFloatAvxFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConvPostProcessFloatAvxFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `LOCAL`

```

        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy2
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `lea`

```
        ProcessOutputCountN Avx, KernelFrame, KernelType, 8, FilterCount, 2
        lea     rdi,[rdi+r9*2]              ; advance input by 2 elements
...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `left`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## M

### `MACRO`

```

ComputeBlock MACRO KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      SkipBiasAddition
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      SkipReluActivation
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MlasConv`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleAvxFilter&FilterCount

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MlasConvPostProcessFloatAvxFilter`

```

        LEAF_ENTRY MlasConvPostProcessFloatAvxFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `MlasConvPostProcessFloatFma3Filter`

```

        PUBLIC  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount
MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount::
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `mov`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Nchw`

```

SconvKernelFunction Nchw, 8, Avx
SconvKernelFunction Nchwc, 8, Avx, BiasFilter
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Nchwc`

```
SconvKernelFunction Nchw, 8, Avx
SconvKernelFunction Nchwc, 8, Avx, BiasFilter
SconvKernelDepthwiseFunction 8, Avx
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `nchw8c`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 3, <vmovups YMMWORD PTR [rbx+rax+64],ymm11>
        add_immed r8,OutputCount*8*4        ; advance ...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `not`

```
;
; Process the output blocks that do not include any padding.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `number`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## O

### `Output`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `OutputCount`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `OutputCountLeftPad`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `OutputCountRightPad`

```
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessOutputCountRightPadAndRemaining

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision convolution
;   operation.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `output`

```
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `over`

```
ProcessRemainingOutputCount:
        add     r10,2                       ; correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## P

### `PTR`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `PUBLIC`

```

        PUBLIC  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount
MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount::
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Process`

```

ProcessFilterCountN MACRO KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessFilterCountN`

```

ProcessFilterCountN MACRO KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessNextOutputCountBy2`

```
        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy2
        LOCAL   ProcessRemainingOutputCount
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessOutputCount`

```

        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy2
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessOutputCountN`

```
ProcessNextOutputCountBy2:
        ProcessOutputCountN Avx, KernelFrame, KernelType, 8, FilterCount, 2
        lea     rdi,[rdi+r9*2]              ; a...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessOutputCountRightPadAndRemaining`

```
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessOutputCountRightPadAndRemaining

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessPointwiseFilterCountN`

```

ProcessPointwiseFilterCountN MACRO FilterCount

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessPointwiseOutputCountN`

```
ProcessNextOutputCountBy2:
        ProcessPointwiseOutputCountN Avx, 8, FilterCount, 2
        lea     rdi,[rdi+r9*2]              ; advance input by ...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ProcessRemainingOutputCount`

```
        LOCAL   ProcessNextOutputCountBy2
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessOutputCountRightPadAndRemaining
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `padding`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `parameter`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `plus`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `pointwise`

```
;   This macro generates code to compute the convolution for a specified number
;   of filter rows for a pointwise convolution.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `process`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `produce`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## R

### `ReLU`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `r10`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `r12`

```
;
;   r12 - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `r15`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rax`

```
IF FilterCount GT 2
        lea     rbx,[r8+rax*2]              ; compute output plus 2 rows
ENDIF
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `remaining`

```
;
; Process the output blocks that include right padding plus any remaining output
; blocks from above.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ret`

```
        add_immed r8,OutputCount*8*4        ; advance output by N nchw8c blocks
        ret

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `right`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rows`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `rsp`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## S

### `SconvKernelAvx`

```
;
;   SconvKernelAvx.asm
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SconvKernelAvxCommon`

```
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
        .list
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SconvKernelDepthwiseFunction`

```
SconvKernelFunction Nchwc, 8, Avx, BiasFilter
SconvKernelDepthwiseFunction 8, Avx
SconvKernelPointwiseFunction Avx, BiasFilter
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SconvKernelFunction`

```

SconvKernelFunction Nchw, 8, Avx
SconvKernelFunction Nchwc, 8, Avx, BiasFilter
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SconvKernelPointwiseFunction`

```
SconvKernelDepthwiseFunction 8, Avx
SconvKernelPointwiseFunction Avx, BiasFilter

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SkipAccumulateOutput`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
        EmitIfCount2GE FilterCount, 1, OutputCount, 1,...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SkipBiasAddition`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      SkipBiasAddition
IF OutputCount EQ 1
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `SkipReluActivation`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      SkipReluActivation
        vxorps  xmm15,xmm15,xmm15
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Store`

```
;
; Store the output block in the output buffer.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `StrideWidth`

```
;
;   r9 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `Supplies`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `see`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `should`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `specified`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `stores`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `sub`

```
        mov     r10,KernelFrame.OutputCount[rsp]
        sub     r10,2
        jb      ProcessRemainingOutputCount
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `subtract`

```
ProcessRemainingOutputCount:
        add     r10,2                       ; correct for over-subtract above

```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## T

### `Test`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `test`

```
        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
        jz      ProcessOutputCount
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `that`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `then`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `type`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## V

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `vaddps`

```
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount, 1, <vaddps ymm0,ymm0,ymm8>
        Emit...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `vbroadcastss`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ym...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `vmaxps`

```
        vxorps  xmm15,xmm15,xmm15
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vmaxps ymm0,ymm15,ymm0>
        EmitIfCount2GE FilterCount, ...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `vmovups`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `vmulps`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount,...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `vxorps`

```
        jz      SkipReluActivation
        vxorps  xmm15,xmm15,xmm15
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vmaxps ymm0,ymm15,ymm0>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## W

### `when`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `with`

```
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `xmm15`

```
        jz      SkipReluActivation
        vxorps  xmm15,xmm15,xmm15
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vmaxps ymm0,ymm15,ymm0>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


## Y

### `YMMWORD`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm0`

```
;
;   ymm0-ymm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm1`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm10`

```
        EmitIfCountGE FilterCount, 2, <vaddps ymm1,ymm1,ymm9>
        EmitIfCountGE FilterCount, 3, <vmulps ymm10,ymm13,YMMWORD PTR [rbx+VectorOffset]...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm11`

```
        EmitIfCountGE FilterCount, 3, <vaddps ymm2,ymm2,ymm10>
        EmitIfCountGE FilterCount, 4, <vmulps ymm11,ymm13,YMMWORD PTR [rbx+rsi+VectorOf...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm12`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm13`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ym...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm14`

```
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ymm14,D...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm15`

```
        EmitIfCountGE FilterCount, 3, <vmovups ymm14,YMMWORD PTR [rcx+64]>
        EmitIfCountGE FilterCount, 4, <vmovups ymm15,YMMWORD PTR [rcx+96]>
...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm2`

```
        EmitIfCountGE FilterCount, 3, <vmulps ymm10,ymm13,YMMWORD PTR [rbx+VectorOffset]>
        EmitIfCountGE FilterCount, 3, <vaddps ymm2,ymm2,ymm1...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm3`

```
        EmitIfCountGE FilterCount, 4, <vmulps ymm11,ymm13,YMMWORD PTR [rbx+rsi+VectorOffset]>
        EmitIfCountGE FilterCount, 4, <vaddps ymm3,ymm3,...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm4`

```
        EmitIfCountGE OutputCount, 2, <vmulps ymm9,ymm12,YMMWORD PTR [rcx+r9]>
        EmitIfCountGE OutputCount, 2, <vaddps ymm4,ymm4,ymm9>
ELSE
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm5`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 2, <vmulps ymm11,ymm14,ymm12>
        EmitIfCount2GE FilterCount, 2, OutputCount, 2, <vaddps ymm5,...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm6`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 2, <vmulps ymm9,ymm14,ymm12>
        EmitIfCount2GE FilterCount, 3, OutputCount, 2, <vaddps ymm6,y...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm7`

```
;
;   ymm0-ymm7 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm8`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vmulps ymm8,ymm12,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount,...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)

### `ymm9`

```
        EmitIfCountGE OutputCount, 1, <vaddps ymm0,ymm0,ymm8>
        EmitIfCountGE OutputCount, 2, <vmulps ymm9,ymm12,YMMWORD PTR [rcx+r9]>
        E...
```

[↑ Back to docs](SconvKernelAvx_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
