# Keywords Index: pooling_fp16.cpp

**Source:** `third_party/mlas/lib/pooling_fp16.cpp`
**Total Keywords:** 113

---


## A

### `Abstract`

```

Abstract:
    This module implements the pooling operation for fp16
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `AggregationType`

```

template <typename AggregationType>
typename AggregationType::CtxType
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `AveragePoolAggregation`

```

struct AveragePoolAggregation {
    typedef MLAS_FLOAT16X8 CtxType;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `agg`

```
MLAS_FLOAT16X8
PoolAggregate16x8(MLAS_FLOAT16X8 agg, MLAS_FLOAT16X8 element);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## B

### `bytes`

```
        if (c > 0) {
            // possible over read by 7 bytes
            MLAS_FLOAT16X4 MaximumVector0 = PoolInit16x4<AggregationType>();
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## C

### `ChannelOffset`

```
    while (OutputCount > 0) {
        size_t ChannelOffset = 0;
        size_t c = Channels;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Channels`

```
    _mlas_fp16_* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `CtxType`

```
template <typename AggregationType>
typename AggregationType::CtxType
PoolCreateContext(size_t KernelSize);
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `cnt`

```
            MLAS_FLOAT16X8 MaximumVector3 = MaximumVector0;
            size_t cnt = 0;

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `compilers`

```
struct MaxPoolAggregation {
    typedef size_t CtxType; // useless type to satisfy compilers
};
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `const`

```
MlasPoolFp16HWC(
    const _mlas_fp16_* const* Input,
    _mlas_fp16_* Output,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `context`

```
MLAS_FLOAT16X8
PoolSummary16x8(MLAS_FLOAT16X8 agg, typename AggregationType::CtxType context);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `continue`

```
                if (Input[k] == nullptr) {
                    continue;
                }
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `cpp`

```
Module Name:
    pooling_fp16.cpp

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## E

### `element`

```
MLAS_FLOAT16X8
PoolAggregate16x8(MLAS_FLOAT16X8 agg, MLAS_FLOAT16X8 element);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `endif`

```

#endif  // MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## F

### `float`

```
{
    return MlasBroadcastFloat16x8(MLAS_Float2Half(float(KernelSize)));
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `for`

```
Abstract:
    This module implements the pooling operation for fp16
    tensors in NHWC format.
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `format`

```
    This module implements the pooling operation for fp16
    tensors in NHWC format.
--*/
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `fp16`

```
Module Name:
    pooling_fp16.cpp

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `fp16_common`

```

#include "fp16_common.h"

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## I

### `Input`

```
MlasPoolFp16HWC(
    const _mlas_fp16_* const* Input,
    _mlas_fp16_* Output,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `InputVector0`

```
                }
                MLAS_FLOAT16X8 InputVector0 = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
                MLAS_FLOAT16X8 InputVecto...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `InputVector1`

```
                MLAS_FLOAT16X8 InputVector0 = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
                MLAS_FLOAT16X8 InputVector1 = MlasLoadFloat...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `InputVector2`

```
                MLAS_FLOAT16X8 InputVector1 = MlasLoadFloat16x8(&Input[k][ChannelOffset + 8]);
                MLAS_FLOAT16X8 InputVector2 = MlasLoadF...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `InputVector3`

```
                MLAS_FLOAT16X8 InputVector2 = MlasLoadFloat16x8(&Input[k][ChannelOffset + 16]);
                MLAS_FLOAT16X8 InputVector3 = MlasLoad...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `ifdef`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `implements`

```
Abstract:
    This module implements the pooling operation for fp16
    tensors in NHWC format.
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `input_ptr`

```
{
    const _mlas_fp16_* const* input_ptr = reinterpret_cast<const _mlas_fp16_* const*>(Input);
    _mlas_fp16_* output_ptr = reinterpret_cast<_mlas_f...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## K

### `KernelSize`

```
typename AggregationType::CtxType
PoolCreateContext(size_t KernelSize);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `lowest`

```
{
    // lowest fp16 -65504.0f
    return MlasBroadcastFloat16x8(0xfbff);
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasNhwcMaxPool(
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_F16VEC_INTRINSICS_SUPPORTED`

```

#ifdef MLAS_F16VEC_INTRINSICS_SUPPORTED

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_FLOAT16X4`

```
template <typename AggregationType>
MLAS_FLOAT16X4
PoolInit16x4();
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_FLOAT16X8`

```
template <typename AggregationType>
MLAS_FLOAT16X8
PoolInit16x8();
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <>
MLAS_FORCEINLINE
size_t
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_FP16`

```
MlasNhwcMaxPool(
    const MLAS_FP16* const* Input,
    MLAS_FP16* Output,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_Float2Half`

```
{
    return MlasBroadcastFloat16x8(MLAS_Float2Half(float(KernelSize)));
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(KernelSize);
    return 0;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MaxPoolAggregation`

```

struct MaxPoolAggregation {
    typedef size_t CtxType; // useless type to satisfy compilers
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MaximumVector0`

```
        while (c >= 32) {
            MLAS_FLOAT16X8 MaximumVector0 = PoolInit16x8<AggregationType>();
            MLAS_FLOAT16X8 MaximumVector1 = Max...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MaximumVector1`

```
            MLAS_FLOAT16X8 MaximumVector0 = PoolInit16x8<AggregationType>();
            MLAS_FLOAT16X8 MaximumVector1 = MaximumVector0;
            M...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MaximumVector2`

```
            MLAS_FLOAT16X8 MaximumVector1 = MaximumVector0;
            MLAS_FLOAT16X8 MaximumVector2 = MaximumVector0;
            MLAS_FLOAT16X8 Max...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MaximumVector3`

```
            MLAS_FLOAT16X8 MaximumVector2 = MaximumVector0;
            MLAS_FLOAT16X8 MaximumVector3 = MaximumVector0;
            size_t cnt = 0;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasAddFloat16x4`

```
{
    return MlasAddFloat16x4(agg, element);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasAddFloat16x8`

```
{
    return MlasAddFloat16x8(agg, element);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasBroadcastFloat16x4`

```
    // lowest fp16 -65504.0f
    return MlasBroadcastFloat16x4(0xfbff);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasBroadcastFloat16x8`

```
    // lowest fp16 -65504.0f
    return MlasBroadcastFloat16x8(0xfbff);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasDivFloat16x4`

```
{
    return MlasDivFloat16x4(agg, MlasToLowHalfFloat16x4(context));
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasDivFloat16x8`

```
{
    return MlasDivFloat16x8(agg, context);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasLoadFloat16x4`

```
                }
                MLAS_FLOAT16X4 InputVector0 = MlasLoadFloat16x4(&Input[k][ChannelOffset]);
                MaximumVector0 = PoolAggr...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasLoadFloat16x8`

```
                }
                MLAS_FLOAT16X8 InputVector0 = MlasLoadFloat16x8(&Input[k][ChannelOffset]);
                MLAS_FLOAT16X8 InputVecto...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasMaximumFloat16x4`

```
{
    return MlasMaximumFloat16x4(agg, element);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasMaximumFloat16x8`

```
{
    return MlasMaximumFloat16x8(agg, element);
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasNhwcAvgPool`

```
MLASCALL
MlasNhwcAvgPool(
    const MLAS_FP16* const* Input,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasNhwcMaxPool`

```
MLASCALL
MlasNhwcMaxPool(
    const MLAS_FP16* const* Input,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasPoolFp16HWC`

```
void
MlasPoolFp16HWC(
    const _mlas_fp16_* const* Input,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasStoreFloat16x4`

```

            MlasStoreFloat16x4(&Output[0], MaximumVector0);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasStoreFloat16x8`

```

            MlasStoreFloat16x8(&Output[0], MaximumVector0);
            MlasStoreFloat16x8(&Output[8], MaximumVector1);
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasStorePartialFloat16x4`

```

            MlasStorePartialFloat16x4(&Output[0], MaximumVector0, c);
            Output += c;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasToLowHalfFloat16x4`

```
{
    return MlasDivFloat16x4(agg, MlasToLowHalfFloat16x4(context));
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasZeroFloat16x4`

```
{
    return MlasZeroFloat16x4();
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `MlasZeroFloat16x8`

```
{
    return MlasZeroFloat16x8();
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Module`

```

Module Name:
    pooling_fp16.cpp
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `module`

```
Abstract:
    This module implements the pooling operation for fp16
    tensors in NHWC format.
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## N

### `NHWC`

```
    This module implements the pooling operation for fp16
    tensors in NHWC format.
--*/
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `Name`

```

Module Name:
    pooling_fp16.cpp
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `nullptr`

```
            for (size_t k = 0; k < KernelSize; k++) {
                if (Input[k] == nullptr) {
                    continue;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## O

### `Output`

```
    const _mlas_fp16_* const* Input,
    _mlas_fp16_* Output,
    size_t Channels,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `OutputCount`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `operation`

```
Abstract:
    This module implements the pooling operation for fp16
    tensors in NHWC format.
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `output_ptr`

```
    const _mlas_fp16_* const* input_ptr = reinterpret_cast<const _mlas_fp16_* const*>(Input);
    _mlas_fp16_* output_ptr = reinterpret_cast<_mlas_fp1...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `over`

```
        if (c > 0) {
            // possible over read by 7 bytes
            MLAS_FLOAT16X4 MaximumVector0 = PoolInit16x4<AggregationType>();
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## P

### `PoolAggregate16x4`

```
MLAS_FLOAT16X4
PoolAggregate16x4(MLAS_FLOAT16X4 agg, MLAS_FLOAT16X4 element);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `PoolAggregate16x8`

```
MLAS_FLOAT16X8
PoolAggregate16x8(MLAS_FLOAT16X8 agg, MLAS_FLOAT16X8 element);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `PoolCreateContext`

```
typename AggregationType::CtxType
PoolCreateContext(size_t KernelSize);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `PoolInit16x4`

```
MLAS_FLOAT16X4
PoolInit16x4();

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `PoolInit16x8`

```
MLAS_FLOAT16X8
PoolInit16x8();

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `PoolSummary16x4`

```
MLAS_FLOAT16X4
PoolSummary16x4(MLAS_FLOAT16X4 agg, typename AggregationType::CtxType context);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `PoolSummary16x8`

```
MLAS_FLOAT16X8
PoolSummary16x8(MLAS_FLOAT16X8 agg, typename AggregationType::CtxType context);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `pooling`

```
Module Name:
    pooling_fp16.cpp

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `pooling_fp16`

```
Module Name:
    pooling_fp16.cpp

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `possible`

```
        if (c > 0) {
            // possible over read by 7 bytes
            MLAS_FLOAT16X4 MaximumVector0 = PoolInit16x4<AggregationType>();
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## R

### `read`

```
        if (c > 0) {
            // possible over read by 7 bytes
            MLAS_FLOAT16X4 MaximumVector0 = PoolInit16x4<AggregationType>();
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `reinterpret_cast`

```
{
    const _mlas_fp16_* const* input_ptr = reinterpret_cast<const _mlas_fp16_* const*>(Input);
    _mlas_fp16_* output_ptr = reinterpret_cast<_mlas_f...
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `return`

```
    MLAS_UNREFERENCED_PARAMETER(KernelSize);
    return 0;
}
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## S

### `satisfy`

```
struct MaxPoolAggregation {
    typedef size_t CtxType; // useless type to satisfy compilers
};
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `size`

```
typename AggregationType::CtxType
PoolCreateContext(size_t KernelSize);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `size_t`

```
typename AggregationType::CtxType
PoolCreateContext(size_t KernelSize);

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `struct`

```

struct MaxPoolAggregation {
    typedef size_t CtxType; // useless type to satisfy compilers
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## T

### `This`

```
Abstract:
    This module implements the pooling operation for fp16
    tensors in NHWC format.
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `template`

```

template <typename AggregationType>
typename AggregationType::CtxType
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `tensors`

```
    This module implements the pooling operation for fp16
    tensors in NHWC format.
--*/
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `type`

```

template <typename AggregationType>
typename AggregationType::CtxType
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `typedef`

```
struct MaxPoolAggregation {
    typedef size_t CtxType; // useless type to satisfy compilers
};
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `typename`

```

template <typename AggregationType>
typename AggregationType::CtxType
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_fp16_cpp_docs.md)

### `useless`

```
struct MaxPoolAggregation {
    typedef size_t CtxType; // useless type to satisfy compilers
};
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## V

### `void`

```
MLAS_FORCEINLINE
void
MlasPoolFp16HWC(
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## W

### `while`

```
{
    while (OutputCount > 0) {
        size_t ChannelOffset = 0;
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


## _

### `_mlas_fp16_`

```
MlasPoolFp16HWC(
    const _mlas_fp16_* const* Input,
    _mlas_fp16_* Output,
```

[↑ Back to docs](pooling_fp16_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
