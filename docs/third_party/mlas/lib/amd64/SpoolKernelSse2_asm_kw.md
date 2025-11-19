# Keywords Index: SpoolKernelSse2.asm

**Source:** `third_party/mlas/lib/amd64/SpoolKernelSse2.asm`
**Total Keywords:** 228

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ActualKernelSize`

```
IFIDNI <PoolingType>, <AverageIncludePad>
        cvtsi2ss xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `AverageExcludePad`

```
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `AverageIncludePad`

```

IFIDNI <PoolingType>, <AverageIncludePad>
        cvtsi2ss xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `accessed`

```
;
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `accounted`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `across`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `actual`

```
;   xmm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
;       Po...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `add`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `addps`

```
ELSE
        addps   xmm0,XMMWORD PTR [rcx]
        addps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `advance`

```
        movups  XMMWORD PTR [rdx+16],xmm1
        add     rdx,8*4                     ; advance output by 1 nchw8c block

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `after`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `and`

```
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `any`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `apply`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `appropriate`

```
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `are`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `asm`

```
;
;   SpoolKernelSse2.asm
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## B

### `base`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `based`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `biased`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `block`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `blocked`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `blocks`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `bounds`

```
;       with the following InputWidth parameter in order to validate that the
;       current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `broadcasted`

```
;
;   xmm5 - Supplies a vector containing the minimum float value broadcasted,
;       if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `buffer`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `but`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `bytes`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## C

### `ClearBlock`

```

ClearBlock MACRO PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ComputeBlock`

```
;
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `clear`

```
;
;   This macro generates code to clear the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `cleared`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `code`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `compute`

```
;
;   xmm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `computed`

```
;
;   xmm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `containing`

```
;
;   xmm5 - Supplies a vector containing the minimum float value broadcasted,
;       if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `convert`

```
        xorps   xmm4,xmm4
        cvtsi2ss xmm4,rsi                   ; convert valid block counter
        shufps xmm4,xmm4,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `counter`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `current`

```
;       with the following InputWidth parameter in order to validate that the
;       current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `cvtsi2ss`

```
IFIDNI <PoolingType>, <AverageIncludePad>
        cvtsi2ss xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## D

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `DilatedInputWidth`

```
;
;   DilatedInputWidth - Supplies the length in bytes to advance the input base
;       buffer to the next input row including dilation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `DilationWidth`

```
;
;   DilationWidth (r9) - Supplies the length in bytes of the blocked dilation
;       width.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `dec`

```
        add     rdi,r8                      ; advance input by 1 element
        dec     r10
        jnz     ProcessNextOutputCount
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `description`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `dilation`

```
;
;   DilationWidth (r9) - Supplies the length in bytes of the blocked dilation
;       width.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `dimension`

```
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `dimensions`

```
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `divide`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `divps`

```
        shufps xmm4,xmm4,0
        divps  xmm0,xmm4
        divps  xmm1,xmm4
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `does`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## E

### `ELSE`

```
        movaps  xmm1,xmm5
ELSE
        xorps   xmm0,xmm0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `END`

```
        shufps  xmm5,xmm5,0
ENDIF

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ENDIF`

```
        shufps  xmm5,xmm5,0
ENDIF

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ExitKernel`

```
        add     r10,SpoolKernelFrame.OutputCountRightPad[rsp]
        jz      ExitKernel

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `eax`

```
IFIDNI <PoolingType>, <Maximum>
        mov     eax,0FF7FFFFFh
        movd    xmm5,eax
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `edge`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `element`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `elements`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `else`

```
;   xmm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
;       Po...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## F

### `FloatKernel`

```

        NESTED_ENTRY MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `For`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `filter`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `float`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `following`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `from`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `function`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## G

### `Generate`

```
;
; Generate the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `generates`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## H

### `height`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## I

### `IFIDNI`

```

IFIDNI <PoolingType>, <Maximum>
        mov     eax,0FF7FFFFFh
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SpoolKernelCommon.inc
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `InitializeKernel`

```

InitializeKernel MACRO PoolingType

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `InputBase`

```
;
;   InputBase - Supplies the address of the valid input buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `InputStride`

```
;
;   InputStride - Supplies the length in bytes to advance the input buffer to
;       the next input row.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `InputWidth`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SpoolKernelCommon.inc
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `include`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `including`

```
;   DilatedInputWidth - Supplies the length in bytes to advance the input base
;       buffer to the next input row including dilation.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `increment`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        inc     rsi                         ; increment valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `initialize`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `inner`

```
;
;   This macro generates code for the inner pooling kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `input`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `instruction`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `intermediates`

```
;
;   This macro generates code to clear the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## J

### `jnz`

```
        dec     r10
        jnz     ProcessNextOutputCount

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## K

### `KernelHeight`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `KernelWidth`

```
;
;   KernelWidth - Supplies the width of the kernel to apply.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `left`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `length`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `less`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## M

### `MACRO`

```

InitializeKernel MACRO PoolingType

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Maximum`

```

IFIDNI <PoolingType>, <Maximum>
        mov     eax,0FF7FFFFFh
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `MlasPool`

```

        NESTED_ENTRY MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `macro`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `maxps`

```
IFIDNI <PoolingType>, <Maximum>
        maxps   xmm0,XMMWORD PTR [rcx]
        maxps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `may`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `minimum`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SpoolKernelCommon.inc
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `more`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `mov`

```
IFIDNI <PoolingType>, <Maximum>
        mov     eax,0FF7FFFFFh
        movd    xmm5,eax
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `movaps`

```
IFIDNI <PoolingType>, <Maximum>
        movaps  xmm0,xmm5
        movaps  xmm1,xmm5
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `movd`

```
        mov     eax,0FF7FFFFFh
        movd    xmm5,eax
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `movups`

```

        movups  XMMWORD PTR [rdx],xmm0
        movups  XMMWORD PTR [rdx+16],xmm1
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `nchw8c`

```
        movups  XMMWORD PTR [rdx+16],xmm1
        add     rdx,8*4                     ; advance output by 1 nchw8c block

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `next`

```
;   InputStride - Supplies the length in bytes to advance the input buffer to
;       the next input row.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `non`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `not`

```
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `number`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## O

### `Otherwise`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `OutputCount`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `OutputCountLeftPad`

```
;
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `OutputCountRightPad`

```
;
;   OutputCountRightPad - Supplies the number of output elements that include
;       one or more padding elements from the right edge.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `one`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision pooling
;   operation.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `order`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `original`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `outer`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## P

### `PTR`

```
IFIDNI <PoolingType>, <Maximum>
        maxps   xmm0,XMMWORD PTR [rcx]
        maxps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `PoolingType`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `PostProcessBlock`

```

PostProcessBlock MACRO PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ProcessNextOutputCount`

```

ProcessNextOutputCount:
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 1
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `ProcessOutputCountN`

```
ProcessNextOutputCount:
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 1
        add     rdi,r8                      ; advance input by 1 ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `padding`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `parameter`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `pooling`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `process`

```
;
;   This macro generates code to process and store the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `produce`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## R

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `r10`

```

        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
        add     r10,SpoolKernelFrame.OutputCount[rsp]
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rdi`

```
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 1
        add     rdi,r8                      ; advance input by 1 element
        dec     ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the output buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `region`

```
;       current input buffer address in bounds and not in the left or right
;       width padding region.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `registers`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `removing`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `reset`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `right`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `routine`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `row`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rows`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `rsp`

```
IFIDNI <PoolingType>, <AverageIncludePad>
        cvtsi2ss xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## S

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `SpoolKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE SpoolKernelCommon.inc
        .list
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `SpoolKernelEntry`

```

        SpoolKernelEntry PoolingType

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `SpoolKernelExit`

```
ExitKernel:
        SpoolKernelExit

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `SpoolKernelFrame`

```
IFIDNI <PoolingType>, <AverageIncludePad>
        cvtsi2ss xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `SpoolKernelFunction`

```

SpoolKernelFunction MACRO PoolingType, Isa

```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `SpoolKernelSse2`

```
;
;   SpoolKernelSse2.asm
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Sse`

```
;
;   SpoolKernelSse2.asm
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Store`

```
;
; Store the output block in the output buffer.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `StrideWidth`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `Supplies`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `sample`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `see`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `set`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `shufps`

```
        movd    xmm5,eax
        shufps  xmm5,xmm5,0
ENDIF
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `similar`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `size`

```
;
;   xmm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `store`

```
;
;   This macro generates code to process and store the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `stride`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `string`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `sum`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## T

### `The`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `tags`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `than`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `that`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `these`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `type`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `update`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `used`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `valid`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `validate`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `value`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `vector`

```
;
;   xmm5 - Supplies a vector containing the minimum float value broadcasted,
;       if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## W

### `width`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `with`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## X

### `XMMWORD`

```
IFIDNI <PoolingType>, <Maximum>
        maxps   xmm0,XMMWORD PTR [rcx]
        maxps   xmm1,XMMWORD PTR [rcx+16]
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xmm0`

```
;
;   xmm0-xmm1 - Supplies the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xmm1`

```
;
;   xmm0-xmm1 - Supplies the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xmm4`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        xorps   xmm4,xmm4
        cvtsi2ss xmm4,rsi                   ; convert valid block counter
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xmm5`

```
        mov     eax,0FF7FFFFFh
        movd    xmm5,eax
        shufps  xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xor`

```
ELSE
        xorps   xmm0,xmm0
        xorps   xmm1,xmm1
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)

### `xorps`

```
ELSE
        xorps   xmm0,xmm0
        xorps   xmm1,xmm1
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


## Z

### `zero`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelSse2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
