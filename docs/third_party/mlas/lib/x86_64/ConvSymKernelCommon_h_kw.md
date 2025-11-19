# Keywords Index: ConvSymKernelCommon.h

**Source:** `third_party/mlas/lib/x86_64/ConvSymKernelCommon.h`
**Total Keywords:** 77

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## B

### `block`

```
//
// Define the structure of the post process parameter block.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## C

### `ConvSymKernelCommon`

```

    ConvSymKernelCommon.h

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `convolution`

```
    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## D

### `Define`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `define`

```

#define MLAS_CONV_SYM_FLAG_INPUT_DIRECT         0x00000001
#define MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE    0x00000002
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## E

### `equ`

```

        .equ    .LConvSymPostProcessParams_Bias, 0
        .equ    .LConvSymPostProcessParams_Scale, 8
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## F

### `flags`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `frame`

```
//
// Stack frame layout for the symmetric convolution kernels.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## I

### `integer`

```
    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `kernels`

```
//
// Stack frame layout for the symmetric convolution kernels.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## L

### `LConvSymDepthwiseKernelFrame_ChannelCount`

```
        .equ    .LConvSymDepthwiseKernelFrame_ReturnAddress, 72
        .equ    .LConvSymDepthwiseKernelFrame_ChannelCount, 80
        .equ    .LConvS...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_ChannelOffset`

```
        .equ    .LConvSymDepthwiseKernelFrame_Channels, 0
        .equ    .LConvSymDepthwiseKernelFrame_ChannelOffset, 8
        .equ    .LConvSymDept...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_Channels`

```

        .equ    .LConvSymDepthwiseKernelFrame_Channels, 0
        .equ    .LConvSymDepthwiseKernelFrame_ChannelOffset, 8
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_KernelFlags`

```
        .equ    .LConvSymDepthwiseKernelFrame_PostProcessParams, 96
        .equ    .LConvSymDepthwiseKernelFrame_KernelFlags, 104

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_OutputCount`

```
        .equ    .LConvSymDepthwiseKernelFrame_ChannelCount, 80
        .equ    .LConvSymDepthwiseKernelFrame_OutputCount, 88
        .equ    .LConvSym...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_Padding`

```
        .equ    .LConvSymDepthwiseKernelFrame_ChannelOffset, 8
        .equ    .LConvSymDepthwiseKernelFrame_Padding, 16
        .equ    .LConvSymDept...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_PostProcessParams`

```
        .equ    .LConvSymDepthwiseKernelFrame_OutputCount, 88
        .equ    .LConvSymDepthwiseKernelFrame_PostProcessParams, 96
        .equ    .LCo...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_ReturnAddress`

```
        .equ    .LConvSymDepthwiseKernelFrame_SavedRbp, 64
        .equ    .LConvSymDepthwiseKernelFrame_ReturnAddress, 72
        .equ    .LConvSymDe...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedR12`

```
        .equ    .LConvSymDepthwiseKernelFrame_SavedR13, 40
        .equ    .LConvSymDepthwiseKernelFrame_SavedR12, 48
        .equ    .LConvSymDepthwi...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedR13`

```
        .equ    .LConvSymDepthwiseKernelFrame_SavedR14, 32
        .equ    .LConvSymDepthwiseKernelFrame_SavedR13, 40
        .equ    .LConvSymDepthwi...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedR14`

```
        .equ    .LConvSymDepthwiseKernelFrame_SavedR15, 24
        .equ    .LConvSymDepthwiseKernelFrame_SavedR14, 32
        .equ    .LConvSymDepthwi...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedR15`

```
        .equ    .LConvSymDepthwiseKernelFrame_Padding, 16
        .equ    .LConvSymDepthwiseKernelFrame_SavedR15, 24
        .equ    .LConvSymDepthwis...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedRbp`

```
        .equ    .LConvSymDepthwiseKernelFrame_SavedRbx, 56
        .equ    .LConvSymDepthwiseKernelFrame_SavedRbp, 64
        .equ    .LConvSymDepthwi...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymDepthwiseKernelFrame_SavedRbx`

```
        .equ    .LConvSymDepthwiseKernelFrame_SavedR12, 48
        .equ    .LConvSymDepthwiseKernelFrame_SavedRbx, 56
        .equ    .LConvSymDepthwi...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_ChannelCount`

```
        .equ    .LConvSymKernelFrame_ReturnAddress, 72
        .equ    .LConvSymKernelFrame_ChannelCount, 80
        .equ    .LConvSymKernelFrame_Outp...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_InputChannels`

```

        .equ    .LConvSymKernelFrame_InputChannels, 0
        .equ    .LConvSymKernelFrame_OutputChannels, 8
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_KernelFlags`

```
        .equ    .LConvSymKernelFrame_PostProcessParams, 96
        .equ    .LConvSymKernelFrame_KernelFlags, 104

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_OutputChannels`

```
        .equ    .LConvSymKernelFrame_InputChannels, 0
        .equ    .LConvSymKernelFrame_OutputChannels, 8
        .equ    .LConvSymKernelFrame_Padd...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_OutputCount`

```
        .equ    .LConvSymKernelFrame_ChannelCount, 80
        .equ    .LConvSymKernelFrame_OutputCount, 88
        .equ    .LConvSymKernelFrame_PostPr...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_Padding`

```
        .equ    .LConvSymKernelFrame_OutputChannels, 8
        .equ    .LConvSymKernelFrame_Padding, 16
        .equ    .LConvSymKernelFrame_SavedR15,...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_PostProcessParams`

```
        .equ    .LConvSymKernelFrame_OutputCount, 88
        .equ    .LConvSymKernelFrame_PostProcessParams, 96
        .equ    .LConvSymKernelFrame_K...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_ReturnAddress`

```
        .equ    .LConvSymKernelFrame_SavedRbp, 64
        .equ    .LConvSymKernelFrame_ReturnAddress, 72
        .equ    .LConvSymKernelFrame_ChannelC...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_SavedR12`

```
        .equ    .LConvSymKernelFrame_SavedR13, 40
        .equ    .LConvSymKernelFrame_SavedR12, 48
        .equ    .LConvSymKernelFrame_SavedRbx, 56
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_SavedR13`

```
        .equ    .LConvSymKernelFrame_SavedR14, 32
        .equ    .LConvSymKernelFrame_SavedR13, 40
        .equ    .LConvSymKernelFrame_SavedR12, 48
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_SavedR14`

```
        .equ    .LConvSymKernelFrame_SavedR15, 24
        .equ    .LConvSymKernelFrame_SavedR14, 32
        .equ    .LConvSymKernelFrame_SavedR13, 40
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_SavedR15`

```
        .equ    .LConvSymKernelFrame_Padding, 16
        .equ    .LConvSymKernelFrame_SavedR15, 24
        .equ    .LConvSymKernelFrame_SavedR14, 32
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_SavedRbp`

```
        .equ    .LConvSymKernelFrame_SavedRbx, 56
        .equ    .LConvSymKernelFrame_SavedRbp, 64
        .equ    .LConvSymKernelFrame_ReturnAddress...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymKernelFrame_SavedRbx`

```
        .equ    .LConvSymKernelFrame_SavedR12, 48
        .equ    .LConvSymKernelFrame_SavedRbx, 56
        .equ    .LConvSymKernelFrame_SavedRbp, 64
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymPostProcessParams_Bias`

```

        .equ    .LConvSymPostProcessParams_Bias, 0
        .equ    .LConvSymPostProcessParams_Scale, 8
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymPostProcessParams_MaximumValue`

```
        .equ    .LConvSymPostProcessParams_MinimumValue, 16
        .equ    .LConvSymPostProcessParams_MaximumValue, 20
        .equ    .LConvSymPostP...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymPostProcessParams_MinimumValue`

```
        .equ    .LConvSymPostProcessParams_Scale, 8
        .equ    .LConvSymPostProcessParams_MinimumValue, 16
        .equ    .LConvSymPostProcessPa...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymPostProcessParams_OutputZeroPoint`

```
        .equ    .LConvSymPostProcessParams_MaximumValue, 20
        .equ    .LConvSymPostProcessParams_OutputZeroPoint, 24

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `LConvSymPostProcessParams_Scale`

```
        .equ    .LConvSymPostProcessParams_Bias, 0
        .equ    .LConvSymPostProcessParams_Scale, 8
        .equ    .LConvSymPostProcessParams_Mini...
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `layout`

```
//
// Stack frame layout for the symmetric convolution kernels.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

#define MLAS_CONV_SYM_FLAG_INPUT_DIRECT         0x00000001
#define MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE    0x00000002
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
#define MLAS_CONV_SYM_FLAG_INPUT_DIRECT         0x00000001
#define MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE    0x00000002

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## O

### `operation`

```
    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## P

### `parameter`

```
//
// Define the structure of the post process parameter block.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `post`

```
//
// Define the structure of the post process parameter block.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `process`

```
//
// Define the structure of the post process parameter block.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## Q

### `quantized`

```
    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## S

### `Stack`

```
//
// Stack frame layout for the symmetric convolution kernels.
//
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `structure`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `symmetric`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the symmetric
    quantized integer convolution operation.
```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
