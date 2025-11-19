# Keywords Index: SpoolKernelCommon.inc

**Source:** `third_party/mlas/lib/amd64/SpoolKernelCommon.inc`
**Total Keywords:** 163

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ActualKernelSize`

```
        InputStride QWORD ?
        ActualKernelSize QWORD ?
        KernelHeight QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `access`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `add`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `address`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `advance`

```
SkipOverPadding:
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `assume`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `base`

```
        sub     r13,KernelFrame.DilatedInputWidth[rsp]
                                            ; advance input base to next row
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `below`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `blocks`

```
;
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `buffer`

```
;
;   rdi - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## C

### `ClearBlock`

```
ENDIF
        ClearBlock PoolingType, OutputCount
        test    r11,r11                     ; zero sized kernel?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ComputeBlock`

```
ENDIF
        ComputeBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `case`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `cmp`

```
        lea     rbx,[rcx+r13]               ; compute (Input - InputBase)
        cmp     rbx,r14                     ; (Input - InputBase) >= InputWi...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `code`

```
;
;   This macro generates the common prologue code for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `columns`

```
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `compute`

```
;
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `convolution`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `counts`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## D

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `DilatedInputWidth`

```
        InputWidth QWORD ?
        DilatedInputWidth QWORD ?
        OutputCountLeftPad QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `DilationWidth`

```
        PreviousP3Home QWORD ?              ; StrideWidth
        PreviousP4Home QWORD ?              ; DilationWidth
        InputStride QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `dec`

```
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `decrement`

```
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `description`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `dilation`

```
SkipOverPadding:
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## E

### `ENDIF`

```
        neg     r13                         ; keep negative for lea usage below
ENDIF
        ClearBlock PoolingType, OutputCount
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ENDS`

```

SpoolKernelFrame ENDS

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `epilogue`

```
;
;   This macro generates the common epilogue code for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## F

### `for`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `frame`

```
;
; Stack frame layout for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `function`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## G

### `generates`

```
;
;   This macro generates the common prologue code for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## H

### `HandlePostProcessing`

```
        LOCAL   SkipOverPadding
        LOCAL   HandlePostProcessing

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `handle`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## I

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `InitializeKernel`

```
        mov     rbp,SpoolKernelFrame.InputStride[rsp]
        InitializeKernel PoolingType

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Input`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Output
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `InputBase`

```
        KernelWidth QWORD ?
        InputBase QWORD ?
        InputWidth QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `InputStride`

```
        PreviousP4Home QWORD ?              ; DilationWidth
        InputStride QWORD ?
        ActualKernelSize QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `InputWidth`

```
        InputBase QWORD ?
        InputWidth QWORD ?
        DilatedInputWidth QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `inc`

```
;
;   SpoolKernelCommon.inc
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `input`

```
;
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## J

### `jae`

```
        cmp     rbx,r14                     ; (Input - InputBase) >= InputWidth?
        jae     SkipOverPadding
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `jnz`

```
        dec     rax                         ; decrement columns remaining
        jnz     ProcessNextColumn
        add     rcx,rbp                   ...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## K

### `KernelFrame`

```

SpoolKernelFrame STRUCT

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `KernelHeight`

```
        ActualKernelSize QWORD ?
        KernelHeight QWORD ?
        KernelWidth QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `KernelWidth`

```
        KernelHeight QWORD ?
        KernelWidth QWORD ?
        InputBase QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `keep`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `kernel`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `kernels`

```
;
; Stack frame layout for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessNextRow
        LOCAL   ProcessNextColumn
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `layout`

```
;
; Stack frame layout for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `lea`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## M

### `MACRO`

```

SpoolKernelEntry MACRO PoolingType

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `matrix`

```
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `mov`

```

        mov     rdi,rcx
        mov     rbp,SpoolKernelFrame.InputStride[rsp]
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `name`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `neg`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `negative`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `next`

```
        jnz     ProcessNextColumn
        add     rcx,rbp                     ; advance input to next row
IF OutputCount EQ 1
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `number`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## O

### `Output`

```
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Output
        PreviousP3Home QWORD ?              ;...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `OutputCount`

```
        DilatedInputWidth QWORD ?
        OutputCountLeftPad QWORD ?
        OutputCount QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `OutputCountLeftPad`

```
        DilatedInputWidth QWORD ?
        OutputCountLeftPad QWORD ?
        OutputCount QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `OutputCountRightPad`

```
        OutputCount QWORD ?
        OutputCountRightPad QWORD ?

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `operation`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `other`

```
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `output`

```
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## P

### `PoolingType`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `PostProcessBlock`

```
HandlePostProcessing:
        PostProcessBlock PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Output
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?              ; Input
        PreviousP2Home QWORD ?              ; Output
        PreviousP3Home QWORD ?              ;...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?              ; Output
        PreviousP3Home QWORD ?              ; StrideWidth
        PreviousP4Home QWORD ?         ...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?              ; StrideWidth
        PreviousP4Home QWORD ?              ; DilationWidth
        InputStride QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ProcessNextColumn`

```
        LOCAL   ProcessNextRow
        LOCAL   ProcessNextColumn
        LOCAL   SkipOverPadding
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ProcessNextRow`

```

        LOCAL   ProcessNextRow
        LOCAL   ProcessNextColumn
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ProcessOutputCountN`

```

ProcessOutputCountN MACRO KernelFrame, PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `padding`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `parameter`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `pooling`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `pop`

```

        pop     r12
        pop     r13
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `precision`

```
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `produce`

```
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `prologue`

```
;
;   This macro generates the common prologue code for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## Q

### `QWORD`

```

        SavedR12 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## R

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?              ; Input
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `r11`

```
        mov     rcx,rdi
        mov     r11,KernelFrame.KernelHeight[rsp]
        mov     r12,KernelFrame.KernelWidth[rsp]
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `r12`

```
        push_reg r13
        push_reg r12

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `r13`

```
        push_reg r14
        push_reg r13
        push_reg r12
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `r14`

```
        push_reg rdi
        push_reg r14
        push_reg r13
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rax`

```
ProcessNextRow:
        mov     rax,r12

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rcx`

```

        mov     rdi,rcx
        mov     rbp,SpoolKernelFrame.InputStride[rsp]
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi
        push_reg r14
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the output buffer.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `remaining`

```
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement columns remainin...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `ret`

```
        pop     rbp
        ret

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `row`

```
        jnz     ProcessNextColumn
        add     rcx,rbp                     ; advance input to next row
IF OutputCount EQ 1
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `rsp`

```
        mov     rdi,rcx
        mov     rbp,SpoolKernelFrame.InputStride[rsp]
        InitializeKernel PoolingType
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## S

### `STRUCT`

```

SpoolKernelFrame STRUCT

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedR12`

```

        SavedR12 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedR13`

```
        SavedR12 QWORD ?
        SavedR13 QWORD ?
        SavedR14 QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedR14`

```
        SavedR13 QWORD ?
        SavedR14 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedRdi`

```
        SavedR14 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SkipOverPadding`

```
        LOCAL   ProcessNextColumn
        LOCAL   SkipOverPadding
        LOCAL   HandlePostProcessing
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SpoolKernelCommon`

```
;
;   SpoolKernelCommon.inc
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SpoolKernelEntry`

```

SpoolKernelEntry MACRO PoolingType

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SpoolKernelExit`

```

SpoolKernelExit MACRO

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SpoolKernelFrame`

```

SpoolKernelFrame STRUCT

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `SpoolKernelSingleFrame`

```

SpoolKernelSingleFrame STRUCT

```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Stack`

```
;
; Stack frame layout for the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `StrideWidth`

```
        PreviousP2Home QWORD ?              ; Output
        PreviousP3Home QWORD ?              ; StrideWidth
        PreviousP4Home QWORD ?         ...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `Supplies`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `see`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `single`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `sized`

```
        ClearBlock PoolingType, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `special`

```
;
;   OutputCount=1 generates special case code to handle padding blocks. All
;   other output counts assume no padding.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `stack`

```
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `string`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `sub`

```
IF OutputCount EQ 1
        sub     r13,KernelFrame.DilatedInputWidth[rsp]
                                            ; advance input base to next ro...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `symbol`

```
;
;   KernelFrame - Supplies the symbol name to access the convolution kernel
;       stack.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## T

### `This`

```
;
;   This module contains common kernel macros and structures for the single
;   precision pooling operation.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `test`

```
        ClearBlock PoolingType, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `type`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)

### `usage`

```
        mov     r14,KernelFrame.InputWidth[rsp]
        neg     r13                         ; keep negative for lea usage below
ENDIF
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## V

### `vector`

```
;
;   This macro generates code to compute pooling for a vector of input blocks
;   to produce a matrix of output blocks.
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## W

### `width`

```
SkipOverPadding:
        add     rcx,r9                      ; advance input by dilation width
        dec     rax                         ; decrement...
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


## Z

### `zero`

```
        ClearBlock PoolingType, OutputCount
        test    r11,r11                     ; zero sized kernel?
        jz      HandlePostProcessing
```

[↑ Back to docs](SpoolKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
