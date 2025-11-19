# Keywords Index: SconvDepthwiseKernelScalar.cpp

**Source:** `third_party/mlas/lib/scalar/SconvDepthwiseKernelScalar.cpp`
**Total Keywords:** 159

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `add`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `adjusted`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `all`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `and`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `are`

```

    Filter - Whole filters are of F x CpG x FH x FW, this filter point to single FH x FW filter data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `arrive`

```
            // last 1 or 2 rows are from the padding zero row.
            // out_row == 1 when arrive here
            if (pad_bottom == 1) {
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `auto`

```
        for (size_t h = 0, out_row = Parameters->OutputShape[0]; out_row > 0; --out_row) {
            auto out_col = Parameters->OutputShape[1];

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## B

### `Beta`

```
    const size_t W = Parameters->InputShape[1];
    const float beta = Parameters->Beta;

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `based`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `beta`

```
    const size_t W = Parameters->InputShape[1];
    const float beta = Parameters->Beta;

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `buffer`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `CpG`

```

    Filter - Whole filters are of F x CpG x FH x FW, this filter point to single FH x FW filter data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Currently`

```

    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `calculated`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `case`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `channel`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `check`

```
Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `checking`

```
Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `col`

```
        for (size_t h = 0, out_row = Parameters->OutputShape[0]; out_row > 0; --out_row) {
            auto out_col = Parameters->OutputShape[1];

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `consistent`

```

        // Make sure pad_bottom is consistent with other parameters.
        size_t pad_bottom = ((out_row - 1) * stride_h + 3) > (pad_top + H) ?
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `const`

```
MlasConv2dSingleChannel_CHW_Kernel3x3_Pad01_Dilation1(
    const MLAS_CONV_PARAMETERS* Parameters,
    const float* Input,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `controls`

```
Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `conv`

```

    SconvDepthwiseKernelScalar.cpp

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `convolution`

```
    This module implements the kernels for the single precision direct
    convolution kernels.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `could`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `cpp`

```

    SconvDepthwiseKernelScalar.cpp

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `data`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `depthwise`

```

    This routine is an inner kernel to compute depthwise convolution for one filter channel on one input channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `dilations`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `direct`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `dotsum`

```
            if (pad_left == 1) {
                float dotsum = w01 * row0[1] + w02 * row0[2] + w11 * row1[1] + w12 * row1[2] +
                      ...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## E

### `effective`

```
        const float* row0 = (pad_top > 0) ? Zeros : (Input - pad_left);
        // Need to handle effective pad_bottom is 2 when H == 1
        const ...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `else`

```

    } else { // W == 1

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `etc`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## F

### `Filter`

```
    const float* Input,
    const float* Filter,
    float* Output,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `filled`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `filter`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `filters`

```

    Filter - Whole filters are of F x CpG x FH x FW, this filter point to single FH x FW filter data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `float`

```
    const MLAS_CONV_PARAMETERS* Parameters,
    const float* Input,
    const float* Filter,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `for`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `from`

```
        if (out_row > 0) {
            // last 1 or 2 rows are from the padding zero row.
            // out_row == 1 when arrive here
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## G

### `general`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `generating`

```
Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## H

### `handle`

```
        const float* row0 = (pad_top > 0) ? Zeros : (Input - pad_left);
        // Need to handle effective pad_bottom is 2 when H == 1
        const ...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `hard`

```

        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other p...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `here`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## I

### `Input`

```
    const MLAS_CONV_PARAMETERS* Parameters,
    const float* Input,
    const float* Filter,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `InputShape`

```
{
    const size_t W = Parameters->InputShape[1];
    const float beta = Parameters->Beta;
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `image`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `implements`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `init`

```
        const float w2 = Filter[pad_left ? 7 : 6];
        auto init_v = (beta == 0.f ? 0.f : *Output * beta);

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `init_v`

```
        const float w2 = Filter[pad_left ? 7 : 6];
        auto init_v = (beta == 0.f ? 0.f : *Output * beta);

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `input`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Logic`

```
Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `last`

```
        if (out_row > 0) {
            // last 1 or 2 rows are from the padding zero row.
            // out_row == 1 when arrive here
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `later`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `like`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `loop`

```
Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `MLAS_CONV_PARAMETERS`

```
MlasConv2dSingleChannel_CHW_Kernel3x3_Pad01_Dilation1(
    const MLAS_CONV_PARAMETERS* Parameters,
    const float* Input,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Make`

```

        // Make sure pad_bottom is consistent with other parameters.
        size_t pad_bottom = ((out_row - 1) * stride_h + 3) > (pad_top + H) ?
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `MlasConv2dSingleChannel_CHW_Kernel3x3_Pad01_Dilation1`

```
void
MlasConv2dSingleChannel_CHW_Kernel3x3_Pad01_Dilation1(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `MlasConvDepthwiseFloat_CHW`

```
void
MlasConvDepthwiseFloat_CHW(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `match`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `module`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `more`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## N

### `NCHW`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Need`

```
        const float* row0 = (pad_top > 0) ? Zeros : (Input - pad_left);
        // Need to handle effective pad_bottom is 2 when H == 1
        const ...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Note`

```

Note:
    No checking here as it is inner loop. Logic in generating Parameters controls the check.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `needed`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `not`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## O

### `Output`

```
    const float* Filter,
    float* Output,
    const float* Zeros
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `OutputShape`

```
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other parameters.
        const size_t pad_right = (((Parameters...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `one`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `only`

```

    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `other`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `out_col`

```
        for (size_t h = 0, out_row = Parameters->OutputShape[0]; out_row > 0; --out_row) {
            auto out_col = Parameters->OutputShape[1];

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `out_row`

```

        for (size_t h = 0, out_row = Parameters->OutputShape[0]; out_row > 0; --out_row) {
            auto out_col = Parameters->OutputShape[1];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `output`

```

    Output - whole output are of N x F x OH x OW. This pointer point to single OH x OW output image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## P

### `Padding`

```
        const size_t H = Parameters->InputShape[0];
        const size_t pad_top = Parameters->Padding[0];
        const size_t pad_left = Parameters-...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Parameters`

```
MlasConv2dSingleChannel_CHW_Kernel3x3_Pad01_Dilation1(
    const MLAS_CONV_PARAMETERS* Parameters,
    const float* Input,
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Point`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `pad_bottom`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `pad_left`

```
        const size_t pad_top = Parameters->Padding[0];
        const size_t pad_left = Parameters->Padding[1];
        const size_t stride_h = Paramet...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `pad_right`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `pad_top`

```
        const size_t H = Parameters->InputShape[0];
        const size_t pad_top = Parameters->Padding[0];
        const size_t pad_left = Parameters-...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `padding`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `padding_top`

```
                *Output++ = w0 * row[0] + w1 * row[1] + init_v;
            } else { // pad_bottom == 2 and H == 1 and padding_top == 0
              ...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `parameters`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `pixels`

```
        for (const float* row = Input + pad_top * stride_h - pad_top; out_row > pad_bottom; --out_row) {
            // All pixels are in the input co...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `point`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `pointer`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `precision`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## R

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `require`

```

        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other p...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `row`

```

        const float* row0 = (pad_top > 0) ? Zeros : (Input - pad_left);
        // Need to handle effective pad_bottom is 2 when H == 1
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `row0`

```

        const float* row0 = (pad_top > 0) ? Zeros : (Input - pad_left);
        // Need to handle effective pad_bottom is 2 when H == 1
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `row1`

```
        // Need to handle effective pad_bottom is 2 when H == 1
        const float* row1 = (H + pad_top <= 1) ? Zeros : (Input + (1 - pad_top) * W) -...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `row2`

```
        const float* row1 = (H + pad_top <= 1) ? Zeros : (Input + (1 - pad_top) * W) - pad_left;
        const float* row2 = (H + pad_top <= 2) ? Zero...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `rows`

```
        if (out_row > 0) {
            // last 1 or 2 rows are from the padding zero row.
            // out_row == 1 when arrive here
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## S

### `SconvDepthwiseKernelScalar`

```

    SconvDepthwiseKernelScalar.cpp

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `StrideShape`

```
        const size_t pad_left = Parameters->Padding[1];
        const size_t stride_h = Parameters->StrideShape[0];
        const size_t stride_w = Pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `single`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `size_t`

```
{
    const size_t W = Parameters->InputShape[1];
    const float beta = Parameters->Beta;
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `special`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `start`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `static`

```

static
void
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `stride_h`

```
        const size_t pad_left = Parameters->Padding[1];
        const size_t stride_h = Parameters->StrideShape[0];
        const size_t stride_w = Pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `stride_w`

```
        const size_t stride_h = Parameters->StrideShape[0];
        const size_t stride_w = Parameters->StrideShape[1];

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `strides`

```

    Parameters - conv parameters calculated based on conv parameters like padding, strides, dilations, etc.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `support`

```

    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `sure`

```

        // Make sure pad_bottom is consistent with other parameters.
        size_t pad_bottom = ((out_row - 1) * stride_h + 3) > (pad_top + H) ?
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision direct
    convolution kernels.
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `they`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `this`

```

    Input - input channel data start. Input is NCHW, so this pointer point to single H x W image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `treat`

```

        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other p...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## V

### `void`

```
static
void
MlasConv2dSingleChannel_CHW_Kernel3x3_Pad01_Dilation1(
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## W

### `While`

```
        // We treat pad_left, pad_top are hard require.
        // While pad_right and pad_bottom could be adjusted if they do not 100% match other pa...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Whole`

```

    Filter - Whole filters are of F x CpG x FH x FW, this filter point to single FH x FW filter data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Will`

```
    Currently only support 2d kernel 3x3.
    Will add general case and more special case if needed later.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w00`

```

        const float w00 = Filter[0];
        const float w01 = Filter[1];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w01`

```
        const float w00 = Filter[0];
        const float w01 = Filter[1];
        const float w02 = Filter[2];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w02`

```
        const float w01 = Filter[1];
        const float w02 = Filter[2];
        const float w10 = Filter[3];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w10`

```
        const float w02 = Filter[2];
        const float w10 = Filter[3];
        const float w11 = Filter[4];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w11`

```
        const float w10 = Filter[3];
        const float w11 = Filter[4];
        const float w12 = Filter[5];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w12`

```
        const float w11 = Filter[4];
        const float w12 = Filter[5];
        const float w20 = Filter[6];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w20`

```
        const float w12 = Filter[5];
        const float w20 = Filter[6];
        const float w21 = Filter[7];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w21`

```
        const float w20 = Filter[6];
        const float w21 = Filter[7];
        const float w22 = Filter[8];
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `w22`

```
        const float w21 = Filter[7];
        const float w22 = Filter[8];

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `when`

```
        const float* row0 = (pad_top > 0) ? Zeros : (Input - pad_left);
        // Need to handle effective pad_bottom is 2 when H == 1
        const ...
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `where`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `whole`

```

    Output - whole output are of N x F x OH x OW. This pointer point to single OH x OW output image data.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `with`

```

    This routine is an inner kernel to compute convolution on one channel input with one filter channel.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `working`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


## Z

### `Zeroes`

```

    Zeroes - Point to working buffer where all 0.0f are filled.

```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `Zeros`

```
    float* Output,
    const float* Zeros
    )
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)

### `zero`

```
        if (out_row > 0) {
            // last 1 or 2 rows are from the padding zero row.
            // out_row == 1 when arrive here
```

[↑ Back to docs](SconvDepthwiseKernelScalar_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
