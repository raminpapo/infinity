# Keywords Index: SconvKernelFma3.asm

**Source:** `third_party/mlas/lib/amd64/SconvKernelFma3.asm`
**Total Keywords:** 190

---


## A

### `AVX`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `above`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `accumulators`

```
;
;   ymm0-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `add`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `advance`

```
        lea     rax,[r9*2+r9]
        add     rdi,rax                     ; advance input by 3 elements
        sub     r10,3
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `any`

```
;
; Process the output blocks that do not include any padding.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `asm`

```
;
;   SconvKernelFma3.asm
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## B

### `BiasFilter`

```
SconvKernelFunction Nchw, 8, Fma3
SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
SconvKernelDepthwiseFunction 8, Fma3
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `block`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `blocks`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `buffer`

```
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## C

### `ComputeBlock`

```

ComputeBlock MACRO KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `call`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleFma3Filter&FilterCount

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `cmp`

```
        jz      ProcessOutputCountRightPadAndRemaining
        cmp     r10,2
        jb      ProcessOutputCountRightPadAndRemaining
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `code`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `compute`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `convolution`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `correct`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## D

### `DWORD`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]>
        EmitIfCountGE OutputCou...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Depthwise`

```

IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `DilationWidth`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `description`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## E

### `ELSE`

```
        EmitIfCountGE OutputCount, 3, <vfmadd231ps ymm8,ymm12,DWORD PTR [rcx+r9*2]>
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWO...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `END`

```

        ENDM
        ENDM
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ENDIF`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 3, <vfmadd231ps ymm11,ymm15,ymm12>
ENDIF
ENDIF
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ENDM`

```

        ENDM
        ENDM
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount:NEAR

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `EmitIfCount2GE`

```
        EmitIfCountGE FilterCount, 1, <vmovups ymm12,YMMWORD PTR [rdx+VectorOffset]>
        EmitIfCount2GE FilterCount, 1, OutputCount, 1, <vfmadd231...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `EmitIfCountGE`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]>
        EmitIfCountGE OutputCou...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ExitKernel`

```
        add     r10,KernelFrame.OutputCountRightPad[rsp]
        jz      ExitKernel
        call    MlasConv&KernelType&FloatSingleFma3Filter&FilterCo...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `elements`

```
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## F

### `FilterCount`

```

        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1, 2, 3>
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `FilterStride`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `FloatSingleFma3Filter`

```
        jz      ProcessOutputCount
        call    MlasConv&KernelType&FloatSingleFma3Filter&FilterCount

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Fma3`

```
;
;   SconvKernelFma3.asm
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `filter`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `from`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `function`

```
;
; Share the post process functions with the AVX implementation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `functions`

```
;
; Share the post process functions with the AVX implementation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `fused`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## G

### `Generate`

```
;
; Generate the convolution kernels.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `generated`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `generates`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## I

### `IFIDNI`

```

IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `IRP`

```

        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1, 2, 3>
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `InputStride`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `include`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `input`

```
;
;   BroadcastOffset - Supplies the byte offset from the input buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## J

### `jae`

```
        sub     r10,3
        jae     ProcessNextOutputCountBy3

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `jmp`

```
        ProcessPointwiseOutputCountN Fma3, 8, FilterCount, 2
        jmp     ExitKernel

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## K

### `KernelFrame`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `KernelType`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessOutputCountLeftPad
        LOCAL   ProcessOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `lea`

```
        ProcessOutputCountN Fma3, KernelFrame, KernelType, 8, FilterCount, 3
        lea     rax,[r9*2+r9]
        add     rdi,rax                    ...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `left`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## M

### `MACRO`

```

ComputeBlock MACRO KernelType, FilterCount, OutputCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `MlasConv`

```

        EXTERN  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount:NEAR

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `MlasConvPostProcessFloatFma3Filter`

```

        EXTERN  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount:NEAR

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `mov`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `multiply`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount:NEAR

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Nchw`

```

SconvKernelFunction Nchw, 8, Fma3
SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Nchwc`

```
SconvKernelFunction Nchw, 8, Fma3
SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
SconvKernelDepthwiseFunction 8, Fma3
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `not`

```
;
; Process the output blocks that do not include any padding.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `number`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## O

### `Output`

```
        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1, 2, 3>

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `OutputCount`

```
        IRP     FilterCount, <1, 2, 3, 4>
        IRP     OutputCount, <1, 2, 3>

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `OutputCountLeftPad`

```

        LOCAL   ProcessOutputCountLeftPad
        LOCAL   ProcessOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `OutputCountRightPad`

```
        LOCAL   ProcessRemainingOutputCount1
        LOCAL   ProcessOutputCountRightPadAndRemaining

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision convolution
;   operation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `output`

```
;   This macro multiplies and accumulates for FilterCount by OutputCount block
;   of the output buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `over`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## P

### `PTR`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Process`

```

        EXTERN  MlasConvPostProcessFloatFma3Filter&FilterCount&Output&OutputCount:NEAR

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessFilterCountN`

```

ProcessFilterCountN MACRO KernelFrame, KernelType, FilterCount

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessNextOutputCountBy3`

```
        LOCAL   ProcessOutputCount
        LOCAL   ProcessNextOutputCountBy3
        LOCAL   ProcessRemainingOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessOutputCount`

```

        LOCAL   ProcessOutputCountLeftPad
        LOCAL   ProcessOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessOutputCountLeftPad`

```

        LOCAL   ProcessOutputCountLeftPad
        LOCAL   ProcessOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessOutputCountN`

```
ProcessNextOutputCountBy3:
        ProcessOutputCountN Fma3, KernelFrame, KernelType, 8, FilterCount, 3
        lea     rax,[r9*2+r9]
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessOutputCountRightPadAndRemaining`

```
        LOCAL   ProcessRemainingOutputCount1
        LOCAL   ProcessOutputCountRightPadAndRemaining

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessPointwiseFilterCountN`

```

ProcessPointwiseFilterCountN MACRO FilterCount

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessPointwiseOutputCountN`

```
ProcessNextOutputCountBy3:
        ProcessPointwiseOutputCountN Fma3, 8, FilterCount, 3
        lea     rax,[r9*2+r9]
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessRemainingOutputCount`

```
        LOCAL   ProcessNextOutputCountBy3
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessRemainingOutputCount1
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ProcessRemainingOutputCount1`

```
        LOCAL   ProcessRemainingOutputCount
        LOCAL   ProcessRemainingOutputCount1
        LOCAL   ProcessOutputCountRightPadAndRemaining
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `padding`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `parameter`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `plus`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `pointwise`

```
;   This macro generates code to compute the convolution for a specified number
;   of filter rows for a pointwise convolution.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `post`

```
;
; Share the post process functions with the AVX implementation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `process`

```
;
; Share the post process functions with the AVX implementation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `produce`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## R

### `r10`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `r12`

```
;
;   r12 - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `r15`

```
;
;   r15 - Supplies the InputStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rax`

```
        ProcessOutputCountN Fma3, KernelFrame, KernelType, 8, FilterCount, 3
        lea     rax,[r9*2+r9]
        add     rdi,rax                    ...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the DilationWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address of the filter buffer plus 2 * FilterStride.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the filter buffer.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `remaining`

```
;
; Process the output blocks that include right padding plus any remaining output
; blocks from above.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `right`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rows`

```
;
;   FilterCount - Supplies the number of rows from the filter to process.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `rsp`

```

        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## S

### `SconvKernelAvxCommon`

```
INCLUDE mlasi.inc
INCLUDE SconvKernelAvxCommon.inc
        .list
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `SconvKernelDepthwiseFunction`

```
SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
SconvKernelDepthwiseFunction 8, Fma3
SconvKernelPointwiseFunction Fma3, BiasFilter
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `SconvKernelFma3`

```
;
;   SconvKernelFma3.asm
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `SconvKernelFunction`

```

SconvKernelFunction Nchw, 8, Fma3
SconvKernelFunction Nchwc, 8, Fma3, BiasFilter
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `SconvKernelPointwiseFunction`

```
SconvKernelDepthwiseFunction 8, Fma3
SconvKernelPointwiseFunction Fma3, BiasFilter

```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Share`

```
;
; Share the post process functions with the AVX implementation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `StrideWidth`

```
;
;   r9 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `Supplies`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `see`

```
;
;   rsi - Supplies the FilterStride parameter (see function description).
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `specified`

```
;
;   This macro generates code to compute the convolution for a specified number
;   of filter rows.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `sub`

```
        mov     r10,KernelFrame.OutputCount[rsp]
        sub     r10,3
        jb      ProcessRemainingOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `subtract`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above
        jz      ProcessOutputCountRightPadA...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the single precision convolution
;   operation.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `test`

```
        mov     r10,KernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
        jz      ProcessOutputCount
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `that`

```
;
; Process the output blocks that include left padding.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `type`

```
;
;   KernelType - Supplies the type of kernel to be generated.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## V

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from the filter buffer to fetch
;       elements.
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `vbroadcastss`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ym...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `vfmadd231ps`

```
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]>
        EmitIfCountGE OutputCou...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `vmovups`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## W

### `when`

```
;
;   rsi - Supplies the FilterStride parameter (see function description) when
;       KernelType!=Depthwise. Supplies the address of the filter buff...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `with`

```
;
; Share the post process functions with the AVX implementation.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


## Y

### `YMMWORD`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm0`

```
;
;   ymm0-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm1`

```
;
;   ymm0-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm10`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 2, <vfmadd231ps ymm6,ymm14,ymm12>
        EmitIfCount2GE FilterCount, 3, OutputCount, 3, <vfmadd23...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm11`

```
;
;   ymm0-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm12`

```
IFIDNI <KernelType>, <Depthwise>
        vmovups ymm12,YMMWORD PTR [rdx]
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm13`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ym...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm14`

```
        EmitIfCountGE OutputCount, 1, <vbroadcastss ymm13,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCountGE OutputCount, 2, <vbroadcastss ymm14,D...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm15`

```
        EmitIfCountGE OutputCount, 2, <vbroadcastss ymm14,DWORD PTR [rcx+r9+BroadcastOffset]>
        EmitIfCountGE OutputCount, 3, <vbroadcastss ymm1...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm2`

```
        EmitIfCountGE FilterCount, 2, <vfmadd231ps ymm1,ymm13,YMMWORD PTR [rdx+rsi+VectorOffset]>
        EmitIfCountGE FilterCount, 3, <vfmadd231ps y...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm3`

```
        EmitIfCountGE FilterCount, 3, <vfmadd231ps ymm2,ymm13,YMMWORD PTR [rbx+VectorOffset]>
        EmitIfCountGE FilterCount, 4, <vfmadd231ps ymm3,...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm4`

```
        EmitIfCountGE OutputCount, 1, <vfmadd231ps ymm0,ymm12,DWORD PTR [rcx]>
        EmitIfCountGE OutputCount, 2, <vfmadd231ps ymm4,ymm12,DWORD PTR...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm5`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 1, <vfmadd231ps ymm1,ymm13,ymm12>
        EmitIfCount2GE FilterCount, 2, OutputCount, 2, <vfmadd23...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm6`

```
        EmitIfCount2GE FilterCount, 3, OutputCount, 1, <vfmadd231ps ymm2,ymm13,ymm12>
        EmitIfCount2GE FilterCount, 3, OutputCount, 2, <vfmadd23...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm7`

```
        EmitIfCount2GE FilterCount, 4, OutputCount, 1, <vfmadd231ps ymm3,ymm13,ymm12>
        EmitIfCount2GE FilterCount, 4, OutputCount, 2, <vfmadd23...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm8`

```
        EmitIfCountGE OutputCount, 2, <vfmadd231ps ymm4,ymm12,DWORD PTR [rcx+r9]>
        EmitIfCountGE OutputCount, 3, <vfmadd231ps ymm8,ymm12,DWORD ...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)

### `ymm9`

```
        EmitIfCount2GE FilterCount, 2, OutputCount, 2, <vfmadd231ps ymm5,ymm14,ymm12>
        EmitIfCount2GE FilterCount, 2, OutputCount, 3, <vfmadd23...
```

[↑ Back to docs](SconvKernelFma3_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
