# Keywords Index: ConvSymKernelCommon.inc

**Source:** `third_party/mlas/lib/amd64/ConvSymKernelCommon.inc`
**Total Keywords:** 89

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## B

### `Bias`

```

        Bias QWORD ?
        Scale QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `block`

```
;
; Define the structure of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## C

### `ChannelCount`

```
        OutputChannels QWORD ?
        ChannelCount QWORD ?
        OutputCount QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `ChannelOffset`

```
        Channels QWORD ?
        ChannelOffset QWORD ?
        ChannelCount QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Channels`

```
        PreviousP4Home QWORD ?
        InputChannels QWORD ?
        OutputChannels QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `ConvSymDepthwiseKernelFrame`

```

ConvSymDepthwiseKernelFrame STRUCT

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `ConvSymKernelCommon`

```
;
;   ConvSymKernelCommon.inc
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `ConvSymKernelFrame`

```

ConvSymKernelFrame STRUCT

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `ConvSymPostProcessParams`

```

ConvSymPostProcessParams STRUCT

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `convolution`

```
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## D

### `DWORD`

```
        Scale QWORD ?
        MinimumValue DWORD ?
        MaximumValue DWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Define`

```
;
; Define the convolution kernel flags.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## E

### `ENDS`

```

ConvSymPostProcessParams ENDS

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `EQU`

```

MLAS_CONV_SYM_FLAG_INPUT_DIRECT             EQU     00000001h
MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE        EQU     00000002h
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## F

### `flags`

```
;
; Define the convolution kernel flags.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `frame`

```
;
; Stack frame layout for the symmetric convolution kernels.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## I

### `InputChannels`

```
        PreviousP4Home QWORD ?
        InputChannels QWORD ?
        OutputChannels QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `inc`

```
;
;   ConvSymKernelCommon.inc
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `integer`

```
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## K

### `KernelFlags`

```
        PostProcessParams QWORD ?
        KernelFlags QWORD ?

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `kernel`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `kernels`

```
;
; Stack frame layout for the symmetric convolution kernels.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `layout`

```
;
; Stack frame layout for the symmetric convolution kernels.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

MLAS_CONV_SYM_FLAG_INPUT_DIRECT             EQU     00000001h
MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE        EQU     00000002h
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
MLAS_CONV_SYM_FLAG_INPUT_DIRECT             EQU     00000001h
MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE        EQU     00000002h

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `MaximumValue`

```
        MinimumValue DWORD ?
        MaximumValue DWORD ?
        OutputZeroPoint DWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `MinimumValue`

```
        Scale QWORD ?
        MinimumValue DWORD ?
        MaximumValue DWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## O

### `OWORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `OutputChannels`

```
        InputChannels QWORD ?
        OutputChannels QWORD ?
        ChannelCount QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `OutputCount`

```
        ChannelCount QWORD ?
        OutputCount QWORD ?
        PostProcessParams QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `OutputZeroPoint`

```
        MaximumValue DWORD ?
        OutputZeroPoint DWORD ?

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `operation`

```
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## P

### `Padding`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR15 QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `PostProcessParams`

```

ConvSymPostProcessParams STRUCT

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        InputChannels QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `parameter`

```
;
; Define the structure of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `post`

```
;
; Define the structure of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `process`

```
;
; Define the structure of the post process parameter block.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## Q

### `QWORD`

```

        Bias QWORD ?
        Scale QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `quantized`

```
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## R

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## S

### `STRUCT`

```

ConvSymPostProcessParams STRUCT

```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedR12`

```
        SavedR13 QWORD ?
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedR13`

```
        SavedR14 QWORD ?
        SavedR13 QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedR14`

```
        SavedR15 QWORD ?
        SavedR14 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedR15`

```
        Padding QWORD ?
        SavedR15 QWORD ?
        SavedR14 QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedRdi`

```
        SavedR12 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm11`

```
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm12`

```
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm13`

```
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm14`

```
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm15`

```
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm6`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Scale`

```
        Bias QWORD ?
        Scale QWORD ?
        MinimumValue DWORD ?
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `Stack`

```
;
; Stack frame layout for the symmetric convolution kernels.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `structure`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `symmetric`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## T

### `This`

```
;
;   This module contains common kernel macros and structures for the symmetric
;   quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](ConvSymKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
