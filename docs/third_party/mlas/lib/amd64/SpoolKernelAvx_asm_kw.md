# Keywords Index: SpoolKernelAvx.asm

**Source:** `third_party/mlas/lib/amd64/SpoolKernelAvx.asm`
**Total Keywords:** 163

---


## A

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ActualKernelSize`

```
ELSE
        vcvtsi2ss xmm5,xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `AverageExcludePad`

```
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
        mov     rax,SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `AverageIncludePad`

```
;       PoolingType=AverageExcludePad, else the actual kernel size, if
;       PoolingType=AverageIncludePad.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Avx`

```
;
;   SpoolKernelAvx.asm
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `accessed`

```
;
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `across`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `actual`

```
;   ymm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
;       Po...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `add`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `address`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `advance`

```
        EmitIfCountGE OutputCount, 3, <vmovups YMMWORD PTR [rdx+16*4],ymm2>
        add     rdx,OutputCount*8*4         ; advance output by N nchw8c b...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `and`

```
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `appropriate`

```
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `are`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `asm`

```
;
;   SpoolKernelAvx.asm
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## B

### `block`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `blocks`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `broadcasted`

```
;
;   ymm5 - Supplies a vector containing the minimum float value broadcasted,
;       if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `buffer`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## C

### `ClearBlock`

```

ClearBlock MACRO PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ComputeBlock`

```
;
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `cases`

```
; blocks. OutputCount=1 generates code to count the number of blocks accessed by
; ComputeBlock. Other cases use the kernel size computed by Initializ...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `clear`

```
;
;   This macro generates code to clear the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `cleared`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `code`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `computed`

```
;
;   ymm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `containing`

```
;
;   ymm5 - Supplies a vector containing the minimum float value broadcasted,
;       if PoolingType==Maximum.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `convert`

```
        vxorps  xmm4,xmm4,xmm4
        vcvtsi2ss xmm4,xmm4,rsi             ; convert valid block counter
        vshufps xmm4,xmm4,xmm4,0
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `count`

```
IF OutputCount EQ 1
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `counter`

```
IF OutputCount EQ 1
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## D

### `DWORD`

```
IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `default`

```
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `description`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `divide`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks. OutputCount=1 generates code to count the number of blocks...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `divisor`

```
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## E

### `ELSE`

```
        vbroadcastss ymm5,DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp]
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `END`

```
        vcvtsi2ss xmm5,xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
ENDIF
        vshufps xmm5,xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ENDIF`

```
        vcvtsi2ss xmm5,xmm5,SpoolKernelFrame.ActualKernelSize[rsp]
ENDIF
        vshufps xmm5,xmm5,xmm5,0
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `EmitIfCountGE`

```
IFIDNI <PoolingType>, <Maximum>
        EmitIfCountGE OutputCount, 1, <vmovaps ymm0,ymm5>
        EmitIfCountGE OutputCount, 2, <vmovaps ymm1,ymm5>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `else`

```
;   ymm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
;       Po...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## F

### `For`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `float`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `function`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## G

### `Generate`

```
;
; Generate the pooling kernels.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `generates`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## I

### `IFIDNI`

```

IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SpoolKernelAvxCommon.inc
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `InitializeKernel`

```

InitializeKernel MACRO PoolingType

```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `imul`

```
        mov     rax,SpoolKernelFrame.KernelHeight[rsp]
        imul    rax,SpoolKernelFrame.KernelWidth[rsp]
        vcvtsi2ss xmm5,xmm5,rax
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SpoolKernelAvxCommon.inc
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `increment`

```
IF OutputCount EQ 1
        inc     rsi                         ; increment valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `initialize`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `input`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `intermediates`

```
;
;   This macro generates code to clear the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## K

### `KernelHeight`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        mov     rax,SpoolKernelFrame.KernelHeight[rsp]
        imul    rax,SpoolKernelFrame.KernelWidth[rsp]
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `KernelWidth`

```
        mov     rax,SpoolKernelFrame.KernelHeight[rsp]
        imul    rax,SpoolKernelFrame.KernelWidth[rsp]
        vcvtsi2ss xmm5,xmm5,rax
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `lacks`

```
        vshufps xmm5,xmm5,xmm5,0
        vinsertf128 ymm5,ymm5,xmm5,1        ; AVX lacks "vbroadcastss ymm5,xmm5"
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## M

### `MACRO`

```

InitializeKernel MACRO PoolingType

```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Maximum`

```

IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `macro`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `minimum`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE SpoolKernelAvxCommon.inc
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `mov`

```
IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `nchw8c`

```
        EmitIfCountGE OutputCount, 3, <vmovups YMMWORD PTR [rdx+16*4],ymm2>
        add     rdx,OutputCount*8*4         ; advance output by N nchw8c b...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `non`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks. OutputCount=1 generates code to count the number of blocks...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `number`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## O

### `Other`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Otherwise`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `OutputCount`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision pooling
;   operation.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `output`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## P

### `PTR`

```
IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `PoolingType`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `PostProcessBlock`

```

PostProcessBlock MACRO PoolingType, OutputCount

```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `PreviousP1Home`

```
IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `padding`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks. OutputCount=1 generates code to count the number of blocks...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `parameter`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `pooling`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `process`

```
;
;   This macro generates code to process and store the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `produce`

```
;
;   OutputCount - Supplies the number of output blocks to produce.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## R

### `rax`

```
IFIDNI <PoolingType>, <AverageExcludePad>
        mov     rax,SpoolKernelFrame.KernelHeight[rsp]
        imul    rax,SpoolKernelFrame.KernelWidth[rsp]
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of the input buffer.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address of the output buffer.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `registers`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `reset`

```
IF OutputCount EQ 1
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the number of blocks accessed by ComputeBlock, if
;       PoolingType=AverageExcludePad and OutputCount=1.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `rsp`

```
IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## S

### `SpoolKernelAvx`

```
;
;   SpoolKernelAvx.asm
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `SpoolKernelAvxCommon`

```
INCLUDE mlasi.inc
INCLUDE SpoolKernelAvxCommon.inc
        .list
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `SpoolKernelFrame`

```
IFIDNI <PoolingType>, <Maximum>
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKer...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `SpoolKernelFunction`

```

SpoolKernelFunction Maximum, Avx
SpoolKernelFunction AverageExcludePad, Avx
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Store`

```
;
; Store the output block in the output buffer.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `StrideWidth`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `Supplies`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `sample`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `see`

```
;
;   r8 - Supplies the StrideWidth parameter (see function description).
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `set`

```
;
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `size`

```
;
;   ymm5 - Supplies the kernel size computed by InitializeKernel, if
;       PoolingType=AverageExcludePad, else the actual kernel size, if
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `store`

```
;
;   This macro generates code to process and store the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `string`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `sum`

```
;
; If PoolingType=AverageExcludePad, divide the sum by the number of non-padding
; blocks. OutputCount=1 generates code to count the number of blocks...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the single precision pooling
;   operation.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `type`

```
;
;   PoolingType - Supplies the pooling type string.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `update`

```
;
;   This macro generates code to sample the input buffer and update the pooling
;   intermediates as appropriate.
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `use`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `used`

```
;
;   This macro generates code to initialize registers used across the kernel.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## V

### `vaddps`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vaddps ymm0,ymm0,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount, 2, <vaddps ymm1,ymm1,YMMWORD PTR [r...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `valid`

```
IF OutputCount EQ 1
        xor     rsi,rsi                     ; reset valid block counter
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `value`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vbroadcastss`

```
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp]
ELS...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vcvtsi2ss`

```
        imul    rax,SpoolKernelFrame.KernelWidth[rsp]
        vcvtsi2ss xmm5,xmm5,rax
ELSE
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vdivps`

```
        vinsertf128 ymm4,ymm4,xmm4,1        ; AVX lacks "vbroadcastss ymm4,xmm4"
        vdivps  ymm0,ymm0,ymm4
ELSE
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vector`

```
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vinsertf128`

```
        vshufps xmm5,xmm5,xmm5,0
        vinsertf128 ymm5,ymm5,xmm5,1        ; AVX lacks "vbroadcastss ymm5,xmm5"
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vmaxps`

```
IFIDNI <PoolingType>, <Maximum>
        EmitIfCountGE OutputCount, 1, <vmaxps ymm0,ymm0,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount, 2, <vmax...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vmovaps`

```
IFIDNI <PoolingType>, <Maximum>
        EmitIfCountGE OutputCount, 1, <vmovaps ymm0,ymm5>
        EmitIfCountGE OutputCount, 2, <vmovaps ymm1,ymm5>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vmovups`

```

        EmitIfCountGE OutputCount, 1, <vmovups YMMWORD PTR [rdx],ymm0>
        EmitIfCountGE OutputCount, 2, <vmovups YMMWORD PTR [rdx+8*4],ymm1>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vshufps`

```
ENDIF
        vshufps xmm5,xmm5,xmm5,0
        vinsertf128 ymm5,ymm5,xmm5,1        ; AVX lacks "vbroadcastss ymm5,xmm5"
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `vxorps`

```
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `xmm0`

```
ELSE
        EmitIfCountGE OutputCount, 1, <vxorps xmm0,xmm0,xmm0>
        EmitIfCountGE OutputCount, 2, <vxorps xmm1,xmm1,xmm1>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `xmm1`

```
        EmitIfCountGE OutputCount, 1, <vxorps xmm0,xmm0,xmm0>
        EmitIfCountGE OutputCount, 2, <vxorps xmm1,xmm1,xmm1>
        EmitIfCountGE Outp...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `xmm2`

```
        EmitIfCountGE OutputCount, 2, <vxorps xmm1,xmm1,xmm1>
        EmitIfCountGE OutputCount, 3, <vxorps xmm2,xmm2,xmm2>
ENDIF
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `xmm4`

```
IF OutputCount EQ 1
        vxorps  xmm4,xmm4,xmm4
        vcvtsi2ss xmm4,xmm4,rsi             ; convert valid block counter
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `xmm5`

```
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `xor`

```
ELSE
        vxorps  xmm5,xmm5,xmm5              ; initialize default divisor vector
IFIDNI <PoolingType>, <AverageExcludePad>
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## Y

### `YMMWORD`

```
IFIDNI <PoolingType>, <Maximum>
        EmitIfCountGE OutputCount, 1, <vmaxps ymm0,ymm0,YMMWORD PTR [rcx]>
        EmitIfCountGE OutputCount, 2, <vmax...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ymm0`

```
;
;   ymm0-ymm2 - Supplies the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ymm1`

```
        EmitIfCountGE OutputCount, 1, <vmovaps ymm0,ymm5>
        EmitIfCountGE OutputCount, 2, <vmovaps ymm1,ymm5>
        EmitIfCountGE OutputCount,...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ymm2`

```
;
;   ymm0-ymm2 - Supplies the pooling intermediates.
;
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ymm4`

```
        vshufps xmm4,xmm4,xmm4,0
        vinsertf128 ymm4,ymm4,xmm4,1        ; AVX lacks "vbroadcastss ymm4,xmm4"
        vdivps  ymm0,ymm0,ymm4
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)

### `ymm5`

```
        mov     DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp],0FF7FFFFFh
        vbroadcastss ymm5,DWORD PTR SpoolKernelFrame.PreviousP1Home[rsp]
ELS...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


## Z

### `zero`

```
;   For PoolingType==Maximum, the pooling intermediates are set to the minimum
;   float value. Otherwise, the pooling intermediates are cleared to ze...
```

[↑ Back to docs](SpoolKernelAvx_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
