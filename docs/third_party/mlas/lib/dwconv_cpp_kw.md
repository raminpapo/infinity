# Keywords Index: dwconv.cpp

**Source:** `third_party/mlas/lib/dwconv.cpp`
**Total Keywords:** 74

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Accumulator`

```
        while (c >= 8) {
            MLAS_FLOAT16X8 Accumulator = MlasZeroFloat16x8();
            size_t ChannelKernelOffset = ChannelOffset;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## C

### `ChannelKernelOffset`

```
            MLAS_FLOAT16X8 Accumulator = MlasZeroFloat16x8();
            size_t ChannelKernelOffset = ChannelOffset;

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `ChannelOffset`

```
    while (OutputCount > 0) {
        size_t ChannelOffset = 0;
        size_t c = Channels;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Channels`

```
    _mlas_fp16_* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `const`

```
MlasConvDepthwiseKernel(
    const _mlas_fp16_* const* Input,
    const _mlas_fp16_* Filter,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `convolution`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `cpp`

```

    dwconv.cpp

```

[↑ Back to docs](dwconv_cpp_docs.md)


## D

### `depthwise`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `dwconv`

```

    dwconv.cpp

```

[↑ Back to docs](dwconv_cpp_docs.md)


## E

### `else`

```

#else

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `endif`

```

#endif // MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](dwconv_cpp_docs.md)


## F

### `Filter`

```
    const _mlas_fp16_* const* Input,
    const _mlas_fp16_* Filter,
    _mlas_fp16_* Output,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `FilterValue`

```
                MLAS_FLOAT16X4 InputValue = MlasLoadFloat16x4(&Input[k][ChannelOffset]);
                MLAS_FLOAT16X4 FilterValue = MlasLoadFloat16x...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `FilterVector`

```
                MLAS_FLOAT16X8 InputVector = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
                MLAS_FLOAT16X8 FilterVector = MlasLoadFloat1...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `float`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `floating`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `for`

```

            for (size_t k = 0; k < KernelSize; k++) {
                MLAS_FLOAT16X8 InputVector = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `fp16_common`

```

#include "fp16_common.h"

```

[↑ Back to docs](dwconv_cpp_docs.md)


## H

### `half`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## I

### `Input`

```
MlasConvDepthwiseKernel(
    const _mlas_fp16_* const* Input,
    const _mlas_fp16_* Filter,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `InputValue`

```
            for (size_t k = 0; k < KernelSize; k++) {
                MLAS_FLOAT16X4 InputValue = MlasLoadFloat16x4(&Input[k][ChannelOffset]);
       ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `InputVector`

```
            for (size_t k = 0; k < KernelSize; k++) {
                MLAS_FLOAT16X8 InputVector = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
      ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `ifdef`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `implements`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `include`

```

#include "fp16_common.h"

```

[↑ Back to docs](dwconv_cpp_docs.md)


## K

### `KernelSize`

```
    size_t OutputCount,
    size_t KernelSize,
    MLAS_HALF_GEMM_POSTPROCESSOR* PostProc
```

[↑ Back to docs](dwconv_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasConvDepthwise(
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_FLOAT16X4`

```
        if (c >= 4) {
            MLAS_FLOAT16X4 Accumulator = MlasZeroFloat16x4();
            size_t ChannelKernelOffset = ChannelOffset;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_FLOAT16X8`

```
        while (c >= 8) {
            MLAS_FLOAT16X8 Accumulator = MlasZeroFloat16x8();
            size_t ChannelKernelOffset = ChannelOffset;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_FP16`

```
        if (PostProc) {
            PostProc->Process(reinterpret_cast<MLAS_FP16*>(Output - Channels), 0, 0, 1, Channels,
                            ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_Float2Half`

```
            }
            *Output++ = MLAS_Float2Half(Accumulator);
        }
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_HALF_GEMM_POSTPROCESSOR`

```
    size_t KernelSize,
    MLAS_HALF_GEMM_POSTPROCESSOR* PostProc
    )
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MLAS_Half2Float`

```
            for (size_t k = 0; k < KernelSize; k++) {
                Accumulator += MLAS_Half2Float(Input[k][ChannelOffset]) * MLAS_Half2Float(Filter...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasConvDepthwise`

```
void
MlasConvDepthwiseKernel(
    const _mlas_fp16_* const* Input,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasConvDepthwiseKernel`

```
void
MlasConvDepthwiseKernel(
    const _mlas_fp16_* const* Input,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasLoadFloat16x4`

```
            for (size_t k = 0; k < KernelSize; k++) {
                MLAS_FLOAT16X4 InputVector = MlasLoadFloat16x4(&Input[k][ChannelOffset]);
      ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasLoadFloat16x8`

```
            for (size_t k = 0; k < KernelSize; k++) {
                MLAS_FLOAT16X8 InputVector = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
      ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasMultiplyAddFloat16x4`

```

                Accumulator = MlasMultiplyAddFloat16x4(InputVector, FilterVector, Accumulator);
                ChannelKernelOffset += Channels;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasMultiplyAddFloat16x8`

```

                Accumulator = MlasMultiplyAddFloat16x8(InputVector, FilterVector, Accumulator);
                ChannelKernelOffset += Channels;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasStoreFloat16x4`

```
            }
            MlasStoreFloat16x4(Output, Accumulator);
            Output += 4;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasStoreFloat16x8`

```
            }
            MlasStoreFloat16x8(Output, Accumulator);
            Output += 8;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasStorePartialFloat16x4`

```
            }
            MlasStorePartialFloat16x4(Output, Accumulator, c);
            Output += c;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasZeroFloat16x4`

```
        if (c >= 4) {
            MLAS_FLOAT16X4 Accumulator = MlasZeroFloat16x4();
            size_t ChannelKernelOffset = ChannelOffset;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `MlasZeroFloat16x8`

```
        while (c >= 8) {
            MLAS_FLOAT16X8 Accumulator = MlasZeroFloat16x8();
            size_t ChannelKernelOffset = ChannelOffset;
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `module`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](dwconv_cpp_docs.md)


## O

### `Output`

```
    const _mlas_fp16_* Filter,
    _mlas_fp16_* Output,
    size_t Channels,
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `OutputCount`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize,
```

[↑ Back to docs](dwconv_cpp_docs.md)


## P

### `PostProc`

```
    size_t KernelSize,
    MLAS_HALF_GEMM_POSTPROCESSOR* PostProc
    )
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `Process`

```
        if (PostProc) {
            PostProc->Process(reinterpret_cast<MLAS_FP16*>(Output - Channels), 0, 0, 1, Channels,
                            ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `point`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `precision`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## R

### `reinterpret_cast`

```
        if (PostProc) {
            PostProc->Process(reinterpret_cast<MLAS_FP16*>(Output - Channels), 0, 0, 1, Channels,
                            ...
```

[↑ Back to docs](dwconv_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `routines`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## S

### `size_t`

```
    _mlas_fp16_* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](dwconv_cpp_docs.md)


## T

### `This`

```

    This module implements the half precision floating point depthwise convolution routines.

```

[↑ Back to docs](dwconv_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](dwconv_cpp_docs.md)


## V

### `void`

```
MLAS_FORCEINLINE
void
MlasConvDepthwiseKernel(
```

[↑ Back to docs](dwconv_cpp_docs.md)


## W

### `while`

```
{
    while (OutputCount > 0) {
        size_t ChannelOffset = 0;
```

[↑ Back to docs](dwconv_cpp_docs.md)


## _

### `_mlas_fp16_`

```
MlasConvDepthwiseKernel(
    const _mlas_fp16_* const* Input,
    const _mlas_fp16_* Filter,
```

[↑ Back to docs](dwconv_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
