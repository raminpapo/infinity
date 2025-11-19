# Keywords Index: SconvKernelAvx512F.asm

**Source:** `third_party/mlas/lib/amd64/SconvKernelAvx512F.asm`
**Total Keywords:** 243

---


## A

### `AVX`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `AVX512F`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Avx512F`

```
;
;   SconvKernelAvx512F.asm
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `above`

```
ProcessRemainingOutputCount:
        add     r10,6                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `accumulated`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `accumulators`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `activation`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `add`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `add_immed`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 6, <vmovups ZMMWORD PTR [rbx+rax+80*4],zmm23>
        add_immed r8,OutputCount*16*4       ; advanc...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `advance`

```
        lea     rax,[r9*2+r9]
        lea     rdi,[rdi+rax*2]             ; advance input by 6 elements
        sub     r10,6
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `after`

```
;
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `aligned`

```
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `any`

```
;
; Process the output blocks that do not include any padding.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `asm`

```
;
;   SconvKernelAvx512F.asm
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## B

### `BCST`

```
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,DWORD BCST [rcx+BroadcastOffset]>
 ...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `BiasFilter`

```
;
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `bias`

```
;
; Test if the bias buffer should be accumulated with the output block.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `block`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `blocks`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `buffer`

```
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## C

### `ClearBlock`

```

ClearBlock MACRO FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ComputeBlock`

```

ComputeBlock MACRO KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `call`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleAvx512FFilter&FilterCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `clear`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `cmp`

```
        jz      ProcessOutputCountRightPadAndRemaining
        cmp     r10,3
        jb      ProcessRemainingOutputCountLessThan3
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `code`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `compresses`

```
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `compute`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `contents`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `convolution`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `correct`

```
ProcessRemainingOutputCount:
        add     r10,6                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## D

### `DWORD`

```
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,DWORD BCST [rcx+BroadcastOffset]>
 ...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Depthwise`

```

IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `DilationWidth`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `description`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## E

### `ELSE`

```
        EmitIfCountGE OutputCount, 6, <vfmadd231ps zmm20,zmm24,ZMMWORD PTR [r14+r9*2+BroadcastOffset]>
ELSE
IF FilterCount EQ 1
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `END`

```

        ENDM

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ENDIF`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 6, <vfmadd231ps zmm23,zmm31,zmm24>
ENDIF
ENDIF
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `EVEX`

```
;
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `EmitIfCount2GE`

```

        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vpxord zmm0,zmm0,zmm0>
        EmitIfCount2GE FilterCount, 1, OutputCount, 2, <vpxord zmm4,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `EmitIfCountGE`

```
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZMMWORD PTR [rcx+BroadcastOffset]>
...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ExitKernel`

```
        add     r10,KernelFrame.OutputCountRightPad[rsp]
        jz      ExitKernel
        call    MlasConv&KernelType&FloatSingleAvx512FFilter&Filte...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `efficiently`

```
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `elements`

```
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `encoding`

```
;
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `executed`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `existing`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## F

### `FilterCount`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `FilterStride`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `FloatSingleAvx512FFilter`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleAvx512FFilter&FilterCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `filter`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `from`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `function`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `fused`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## G

### `Generate`

```
;
; Generate the convolution kernels.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `generated`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `generates`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## H

### `has`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `here`

```
;
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## I

### `IFIDNI`

```

IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `IRP`

```

        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1, 2, 3, 6>
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `InputStride`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `include`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `inner`

```
;
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `input`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `instruction`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## J

### `jae`

```
        sub     r10,6
        jae     ProcessNextOutputCountBy6

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `jmp`

```
        ProcessPointwiseOutputCountN Avx512F, 16, FilterCount, 2
        jmp     ExitKernel

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## K

### `KernelFrame`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `KernelType`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConvPostProcessFloatAvx512FFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConvPostProcessFloatAvx512FFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `LOCAL`

```

        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy6
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `lea`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `left`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## M

### `MACRO`

```

ClearBlock MACRO FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      SkipBiasAddition
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```

        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      SkipReluActivation
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `MlasConv`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleAvx512FFilter&FilterCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `MlasConvPostProcessFloatAvx512FFilter`

```

        LEAF_ENTRY MlasConvPostProcessFloatAvx512FFilter&FilterCount&Output&OutputCount, _TEXT

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `macro`

```
;
;   This macro generates code to clear the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `mov`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZM...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Nchw`

```

SconvKernelFunction Nchw, 16, Avx512F
SconvKernelFunction Nchwc, 16, Avx512F
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Nchwc`

```
SconvKernelFunction Nchw, 16, Avx512F
SconvKernelFunction Nchwc, 16, Avx512F
SconvKernelDepthwiseFunction 16, Avx512F
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `nchw16c`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 6, <vmovups ZMMWORD PTR [rbx+rax+80*4],zmm23>
        add_immed r8,OutputCount*16*4       ; advanc...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `not`

```
;
; Process the output blocks that do not include any padding.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `number`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## O

### `Output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `OutputCount`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `OutputCountLeftPad`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `OutputCountRightPad`

```
        LOCAL   ProcessRemainingOutputCount1
        LOCAL   ProcessOutputCountRightPadAndRemaining

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `offsets`

```
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision convolution
;   operation.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `over`

```
ProcessRemainingOutputCount:
        add     r10,6                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## P

### `PTR`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZM...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Process`

```

ProcessFilterCountN MACRO KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessFilterCountN`

```

ProcessFilterCountN MACRO KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessNextOutputCountBy6`

```
        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy6
        LOCAL   ProcessRemainingOutputCount
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessOutputCount`

```

        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy6
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessOutputCountN`

```
ProcessNextOutputCountBy6:
        ProcessOutputCountN Avx512F, KernelFrame, KernelType, 16, FilterCount, 6
        lea     rax,[r9*2+r9]
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessOutputCountRightPadAndRemaining`

```
        LOCAL   ProcessRemainingOutputCount1
        LOCAL   ProcessOutputCountRightPadAndRemaining

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessPointwiseFilterCountN`

```

ProcessPointwiseFilterCountN MACRO FilterCount

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessPointwiseOutputCountN`

```
ProcessNextOutputCountBy6:
        ProcessPointwiseOutputCountN Avx512F, 16, FilterCount, 6
        lea     rax,[r9*2+r9]
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessRemainingOutputCount`

```
        LOCAL   ProcessNextOutputCountBy6
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessRemainingOutputCountLessThan3
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessRemainingOutputCount1`

```
        LOCAL   ProcessRemainingOutputCountLessThan3
        LOCAL   ProcessRemainingOutputCount1
        LOCAL   ProcessOutputCountRightPadAndRemaini...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ProcessRemainingOutputCountLessThan3`

```
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessRemainingOutputCountLessThan3
        LOCAL   ProcessRemainingOutputCount1
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `padding`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `parameter`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `plus`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `pointwise`

```
;   This macro generates code to compute the convolution for a specified number
;   of filter rows for a pointwise convolution.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `process`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `produce`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## R

### `ReLU`

```
;
; Test for fused ReLU activation.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `r10`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `r12`

```
;
;   r12 - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `r14`

```
;
;   r14 - Supplies the address of the input buffer plus 3 * StrideWidth.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `r15`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rax`

```
        ProcessOutputCountN Avx512F, KernelFrame, KernelType, 16, FilterCount, 6
        lea     rax,[r9*2+r9]
        lea     rdi,[rdi+rax*2]        ...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `relative`

```
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `remaining`

```
;
; Process the output blocks that include right padding plus any remaining output
; blocks from above.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `ret`

```
        add_immed r8,OutputCount*16*4       ; advance output by N nchw16c blocks
        ret

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `right`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rows`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `rsp`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## S

### `SconvKernelAvx512F`

```
;
;   SconvKernelAvx512F.asm
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SconvKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE SconvKernelCommon.inc
        .list
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SconvKernelDepthwiseFunction`

```
SconvKernelFunction Nchwc, 16, Avx512F
SconvKernelDepthwiseFunction 16, Avx512F
SconvKernelPointwiseFunction Avx512F
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SconvKernelFunction`

```

SconvKernelFunction Nchw, 16, Avx512F
SconvKernelFunction Nchwc, 16, Avx512F
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SconvKernelPointwiseFunction`

```
SconvKernelDepthwiseFunction 16, Avx512F
SconvKernelPointwiseFunction Avx512F

```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SkipAccumulateOutput`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT
        jz      SkipAccumulateOutput
        EmitIfCount2GE FilterCount, 1, OutputCount, 1,...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SkipBiasAddition`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION
        jz      SkipBiasAddition
IF OutputCount EQ 1
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `SkipReluActivation`

```
        test    dl,MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION
        jz      SkipReluActivation
        vpxord  zmm24,zmm24,zmm24
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Store`

```
;
; Store the output block in the output buffer.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `StrideWidth`

```
;
;   r9 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `Supplies`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `see`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `should`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `specified`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `stores`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `sub`

```
        mov     r10,KernelFrame.OutputCount[rsp]
        sub     r10,6
        jb      ProcessRemainingOutputCount
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `subtract`

```
ProcessRemainingOutputCount:
        add     r10,6                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## T

### `Test`

```
;
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `test`

```
        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
        jz      ProcessOutputCount
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `that`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `then`

```
;   This macro generates code to process an output block after the inner
;   convolution kernel has executed and then stores the output block to the
;...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `type`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `used`

```
;
; N.B. BiasFilter is not used here as the AVX-512 EVEX instruction encoding
; efficiently compresses aligned relative byte offsets.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## V

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `vaddps`

```
        jz      SkipAccumulateOutput
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vaddps zmm0,zmm0,ZMMWORD PTR [r8]>
        EmitIfCount2GE...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `vbroadcastss`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss zmm26,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `vfmadd231ps`

```
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZMMWORD PTR [rcx+BroadcastOffset]>
...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `vmaxps`

```
        vpxord  zmm24,zmm24,zmm24
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vmaxps zmm0,zmm24,zmm0>
        EmitIfCount2GE FilterCount, ...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `vmovups`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZM...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `vpxord`

```

        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vpxord zmm0,zmm0,zmm0>
        EmitIfCount2GE FilterCount, 1, OutputCount, 2, <vpxord zmm4,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## W

### `when`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `with`

```
; Test if the existing contents of the output buffer should be accumulated
; with the output block.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


## Z

### `ZMMWORD`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZM...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm0`

```
;
;   zmm0-zmm23 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm1`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 3, <vpxord zmm8,zmm8,zmm8>
        EmitIfCount2GE FilterCount, 1, OutputCount, 4, <vpxord zmm12,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm10`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 2, <vpxord zmm6,zmm6,zmm6>
        EmitIfCount2GE FilterCount, 3, OutputCount, 3, <vpxord zmm10,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm11`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 2, <vpxord zmm7,zmm7,zmm7>
        EmitIfCount2GE FilterCount, 4, OutputCount, 3, <vpxord zmm11,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm12`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 3, <vpxord zmm8,zmm8,zmm8>
        EmitIfCount2GE FilterCount, 1, OutputCount, 4, <vpxord zmm12,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm13`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 3, <vpxord zmm9,zmm9,zmm9>
        EmitIfCount2GE FilterCount, 2, OutputCount, 4, <vpxord zmm13,zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm14`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 3, <vpxord zmm10,zmm10,zmm10>
        EmitIfCount2GE FilterCount, 3, OutputCount, 4, <vpxord zmm14...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm15`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 3, <vpxord zmm11,zmm11,zmm11>
        EmitIfCount2GE FilterCount, 4, OutputCount, 4, <vpxord zmm15...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm16`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 4, <vpxord zmm12,zmm12,zmm12>
        EmitIfCount2GE FilterCount, 1, OutputCount, 5, <vpxord zmm16...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm17`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 4, <vpxord zmm13,zmm13,zmm13>
        EmitIfCount2GE FilterCount, 2, OutputCount, 5, <vpxord zmm17...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm18`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 4, <vpxord zmm14,zmm14,zmm14>
        EmitIfCount2GE FilterCount, 3, OutputCount, 5, <vpxord zmm18...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm19`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 4, <vpxord zmm15,zmm15,zmm15>
        EmitIfCount2GE FilterCount, 4, OutputCount, 5, <vpxord zmm19...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm2`

```
;
;   zmm0-zmm23 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm20`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 5, <vpxord zmm16,zmm16,zmm16>
        EmitIfCount2GE FilterCount, 1, OutputCount, 6, <vpxord zmm20...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm21`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 5, <vpxord zmm17,zmm17,zmm17>
        EmitIfCount2GE FilterCount, 2, OutputCount, 6, <vpxord zmm21...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm22`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 5, <vpxord zmm18,zmm18,zmm18>
        EmitIfCount2GE FilterCount, 3, OutputCount, 6, <vpxord zmm22...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm23`

```
;
;   zmm0-zmm23 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm24`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups zmm24,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps zmm0,zmm24,ZM...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm26`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss zmm26,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm27`

```
        EmitIfCountGE OutputCount, 1, <vbroadcastss zmm26,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss zmm27,D...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm28`

```
        EmitIfCountGE OutputCount, 2, <vbroadcastss zmm27,DWORD PTR [rcx+r9+BroadcastOffset]>
        EmitIfCountGE OutputCount, 3, <vbroadcastss zmm2...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm29`

```
        EmitIfCountGE OutputCount, 3, <vbroadcastss zmm28,DWORD PTR [rcx+r9*2+BroadcastOffset]>
        EmitIfCountGE OutputCount, 4, <vbroadcastss zm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm3`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 6, <vpxord zmm22,zmm22,zmm22>
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <vpxord zmm3,...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm30`

```
        EmitIfCountGE OutputCount, 4, <vbroadcastss zmm29,DWORD PTR [r14+BroadcastOffset]>
        EmitIfCountGE OutputCount, 5, <vbroadcastss zmm30,D...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm31`

```
        EmitIfCountGE OutputCount, 5, <vbroadcastss zmm30,DWORD PTR [r14+r9+BroadcastOffset]>
        EmitIfCountGE OutputCount, 6, <vbroadcastss zmm3...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm4`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vpxord zmm0,zmm0,zmm0>
        EmitIfCount2GE FilterCount, 1, OutputCount, 2, <vpxord zmm4,zmm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm5`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 1, <vpxord zmm1,zmm1,zmm1>
        EmitIfCount2GE FilterCount, 2, OutputCount, 2, <vpxord zmm5,zmm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm6`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <vpxord zmm2,zmm2,zmm2>
        EmitIfCount2GE FilterCount, 3, OutputCount, 2, <vpxord zmm6,zmm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm7`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <vpxord zmm3,zmm3,zmm3>
        EmitIfCount2GE FilterCount, 4, OutputCount, 2, <vpxord zmm7,zmm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm8`

```
        EmitIfCount2GE FilterCount, 1, OutputCount, 2, <vpxord zmm4,zmm4,zmm4>
        EmitIfCount2GE FilterCount, 1, OutputCount, 3, <vpxord zmm8,zmm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)

### `zmm9`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 2, <vpxord zmm5,zmm5,zmm5>
        EmitIfCount2GE FilterCount, 2, OutputCount, 3, <vpxord zmm9,zmm...
```

[↑ Back to docs](SconvKernelAvx512F_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
