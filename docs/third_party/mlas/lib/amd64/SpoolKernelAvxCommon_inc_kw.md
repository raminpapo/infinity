# Keywords Index: SpoolKernelAvxCommon.inc

**Source:** `third_party/mlas/lib/amd64/SpoolKernelAvxCommon.inc`
**Total Keywords:** 188

---


## A

### `AVX`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `AVX512F`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ActualKernelSize`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `AverageIncludePad`

```
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `above`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `accounted`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `add`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `address`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `advance`

```
;
;   InputStride - Supplies the length in bytes to advance the input buffer to
;       the next input row.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `after`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `any`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `apply`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `are`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## B

### `band`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `base`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `based`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `biased`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `blocked`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `blocks`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `bounds`

```
;       with the following InputWidth parameter in order to validate that the
;       current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `buffer`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `but`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `bytes`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `call`

```
        jz      ProcessOutputCount
        call    MlasPool&PoolingType&FloatSingle&Isa&

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `code`

```
;
;   This macro generates code for the inner pooling kernel.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `compute`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `correct`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `count`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `current`

```
;       with the following InputWidth parameter in order to validate that the
;       current input buffer address in bounds and not in the left or ri...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## D

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `DilatedInputWidth`

```
;
;   DilatedInputWidth - Supplies the length in bytes to advance the input base
;       buffer to the next input row including dilation.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `DilationWidth`

```
;
;   DilationWidth (r9) - Supplies the length in bytes of the blocked dilation
;       width.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `dec`

```
        add     rdi,r8                      ; advance input by 1 element
        dec     r10                         ; decrement output count remainin...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `decrement`

```
        add     rdi,r8                      ; advance input by 1 element
        dec     r10                         ; decrement output count remainin...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `dilation`

```
;
;   DilationWidth (r9) - Supplies the length in bytes of the blocked dilation
;       width.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `dimension`

```
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `dimensions`

```
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `does`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## E

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ExitKernel`

```
        add     r10,SpoolKernelFrame.OutputCountRightPad[rsp]
        jz      ExitKernel
        call    MlasPool&PoolingType&FloatSingle&Isa&
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `edge`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `element`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `elements`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## F

### `FloatKernel`

```

        NESTED_ENTRY MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `FloatSingle`

```
        jz      ProcessOutputCount
        call    MlasPool&PoolingType&FloatSingle&Isa&

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `filter`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `following`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `from`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `function`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## G

### `Generate`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `generates`

```
;
;   This macro generates code for the inner pooling kernel.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## H

### `handling`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `height`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `helpers`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## I

### `INCLUDE`

```

INCLUDE SpoolKernelCommon.inc

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Input`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `InputBase`

```
;
;   InputBase - Supplies the address of the valid input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `InputStride`

```
;
;   InputStride - Supplies the length in bytes to advance the input buffer to
;       the next input row.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `InputWidth`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `inc`

```
;
;   SpoolKernelAvxCommon.inc
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `include`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `including`

```
;   DilatedInputWidth - Supplies the length in bytes to advance the input base
;       buffer to the next input row including dilation.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `inner`

```
;
;   This macro generates code for the inner pooling kernel.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `input`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `instruction`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `involving`

```
;
; Generate out-of-band helpers for handling output blocks involving padding.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## J

### `jae`

```
        sub     r10,3
        jae     ProcessNextOutputCountBy3

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `jnz`

```
        dec     r10                         ; decrement output count remaining
        jnz     ProcessNextOutputCount
        ret
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## K

### `KernelFrame`

```
ProcessOutputCountLeftPad:
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `KernelHeight`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `KernelWidth`

```
;
;   KernelWidth - Supplies the width of the kernel to apply.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `kernel`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `kernels`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasPool&PoolingType&FloatSingle&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasPool&PoolingType&FloatSingle&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `lea`

```
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 3
        lea     rax,[r8*2+r8]
        add     rdi,rax                     ; advance input...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `left`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `length`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `less`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## M

### `MACRO`

```

SpoolKernelFunction MACRO PoolingType, Isa

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `MlasPool`

```

        NESTED_ENTRY MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `may`

```
;
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any pa...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `more`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `mov`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasPool&PoolingType&FloatKernel&Isa&, _TEXT

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `next`

```
;   InputStride - Supplies the length in bytes to advance the input buffer to
;       the next input row.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `not`

```
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for th...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `number`

```
;
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## O

### `Output`

```
;
;   Output (rdx) - Supplies the address of the output buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `OutputCount`

```
;
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `OutputCountLeftPad`

```
;
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `OutputCountRightPad`

```
;
;   OutputCountRightPad - Supplies the number of output elements that include
;       one or more padding elements from the right edge.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `one`

```
;   OutputCountLeftPad - Supplies the number of output elements that include
;       one or more padding elements from the left edge.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `operation`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `order`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `original`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `out`

```
;
; Routine Description:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `outer`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `output`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `over`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## P

### `PoolingType`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessNextOutputCount`

```

ProcessNextOutputCountBy3:
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 3
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessNextOutputCountBy3`

```

ProcessNextOutputCountBy3:
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 3
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessOutputCount`

```

ProcessOutputCountLeftPad:
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessOutputCountLeftPad`

```

ProcessOutputCountLeftPad:
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessOutputCountN`

```
ProcessNextOutputCountBy3:
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 3
        lea     rax,[r8*2+r8]
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessOutputCountRightPad`

```

ProcessOutputCountRightPad:
        add     r10,SpoolKernelFrame.OutputCountRightPad[rsp]
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ProcessRemainingOutputCount`

```
        sub     r10,3
        jb      ProcessRemainingOutputCount

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `padding`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `parameter`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `pooling`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `precision`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## R

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `r10`

```
ProcessOutputCountLeftPad:
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rax`

```
        ProcessOutputCountN SpoolKernelFrame, PoolingType, 3
        lea     rax,[r8*2+r8]
        add     rdi,rax                     ; advance input...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rcx`

```
;
;   Input (rcx) - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rdi`

```
        lea     rax,[r8*2+r8]
        add     rdi,rax                     ; advance input by 3 elements
        sub     r10,3
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rdx`

```
;
;   Output (rdx) - Supplies the address of the output buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `region`

```
;       current input buffer address in bounds and not in the left or right
;       width padding region.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `remaining`

```
        add     rdi,r8                      ; advance input by 1 element
        dec     r10                         ; decrement output count remainin...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `removing`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `ret`

```
        jnz     ProcessNextOutputCount
        ret

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `right`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `routine`

```
;
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `row`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rows`

```
;   This routine is the inner kernel to compute pooling for the elements of an
;   output row for a set of filter rows.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `rsp`

```
ProcessOutputCountLeftPad:
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## S

### `SpoolKernelAvxCommon`

```
;
;   SpoolKernelAvxCommon.inc
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `SpoolKernelCommon`

```

INCLUDE SpoolKernelCommon.inc

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `SpoolKernelEntry`

```

        SpoolKernelEntry PoolingType

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `SpoolKernelExit`

```
        vzeroupper
        SpoolKernelExit

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `SpoolKernelFrame`

```
ProcessOutputCountLeftPad:
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `SpoolKernelFunction`

```

SpoolKernelFunction MACRO PoolingType, Isa

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `SpoolKernelSingleFrame`

```
ProcessNextOutputCount:
        ProcessOutputCountN SpoolKernelSingleFrame.KernelFrame, PoolingType, 1
        add     rdi,r8                      ; a...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `StrideWidth`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `Supplies`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `set`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `similar`

```
;
;       This parameter is similar to the Input parameter, but does not include
;       the padding blocks for the left width dimension. This paramet...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `single`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `size`

```
;
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `stride`

```
;
;   StrideWidth (r8) - Supplies the length in bytes of the blocked stride width.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `string`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `sub`

```
        mov     r10,SpoolKernelFrame.OutputCount[rsp]
        sub     r10,3
        jb      ProcessRemainingOutputCount
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `subtract`

```
ProcessRemainingOutputCount:
        add     r10,3                       ; correct for over-subtract above

```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## T

### `The`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `This`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation for the AVX and AVX512F kernels.
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `tags`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `test`

```
        mov     r10,SpoolKernelFrame.OutputCountLeftPad[rsp]
        test    r10,r10
        jz      ProcessOutputCount
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `than`

```
;   KernelHeight - Supplies the height of the kernel to apply. This height may
;       be less than the original kernel height after removing any padd...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `that`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `these`

```
;       dimension. The address is not biased to include padding rows for the
;       left height dimension; these are accounted for in the outer kerne...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `type`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `used`

```
;   ActualKernelSize - Supplies the size of the kernel based on the original
;       kernel dimensions, used for PoolingType=AverageIncludePad.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `valid`

```
;
;   InputBase - Supplies the address of the valid input buffer.
;
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `validate`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        SpoolKernelExit
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


## W

### `width`

```
;
;       The address is biased to include padding blocks for the left width
;       dimension. The address is not biased to include padding rows for ...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)

### `with`

```
;       the padding blocks for the left width dimension. This parameter is used
;       with the following InputWidth parameter in order to validate t...
```

[↑ Back to docs](SpoolKernelAvxCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
