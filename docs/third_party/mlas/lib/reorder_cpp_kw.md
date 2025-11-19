# Keywords Index: reorder.cpp

**Source:** `third_party/mlas/lib/reorder.cpp`
**Total Keywords:** 252

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `AlignedOutputChannels`

```
            BlockSize : OutputChannels - BlockSize * LastTaskInBatchIndex;
        const size_t AlignedOutputChannelsThisIteration = OutputChannelsThi...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `AlignedOutputChannelsThisIteration`

```
            BlockSize : OutputChannels - BlockSize * LastTaskInBatchIndex;
        const size_t AlignedOutputChannelsThisIteration = OutputChannelsThi...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `across`

```
    //
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to a...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `address`

```

    S - Supplies the address of the source buffer.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `affiliates`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `aligned`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `and`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `associated`

```
    //
    // Transpose NCHWc blocks associated with tasks in the range [TaskStart, TaskEnd)
    // from the source buffer to the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `auto`

```
{
    const auto* WorkBlock = (MLAS_REORDER_OUTPUT_NCHW_BLOCK*)Context;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `available`

```
    // tensor is sufficienly large. Limit the number of threads to at least
    // the number of available tasks.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)


## B

### `BatchCount`

```
    const size_t TasksPerBatch = size_t(ceil(((float)WorkBlock.OutputChannels) / BlockSize));
    const size_t BatchCount = size_t(OutputShape[0]);
  ...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `BlockPadding`

```

                size_t BlockPadding = BlockSize - InputChannelsThisIteration;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `BlockSize`

```
{
    const size_t BlockSize = MlasNchwcGetBlockSize();

```

[↑ Back to docs](reorder_cpp_docs.md)

### `BufferSize`

```
    ptrdiff_t TargetThreadCount = 1;
    const size_t BufferSize = BatchCount * WorkBlock.OutputChannels * WorkBlock.OutputSize;
    if (BufferSize > ...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `batch`

```
    //
    // Iterate over BlockSize batches of the input channels.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `batches`

```
    //
    // Iterate over BlockSize batches of the input channels.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `below`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `block`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `blocked`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `blocks`

```
    //
    // Transpose NCHWc blocks associated with tasks in the range [TaskStart, TaskEnd)
    // from the source buffer to the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `buffer`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `buffers`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `but`

```
    //
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
```

[↑ Back to docs](reorder_cpp_docs.md)


## C

### `Capture`

```
    //
    // Capture the NCHW reorder output operation parameters to the work block.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Compute`

```
    //
    // Compute the range of task indices to use for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Construct`

```
                //
                // Construct a filter block of BlockSize by BlockSize.
                //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Context`

```
MlasReorderOutputNchwThreaded(
    void* Context,
    ptrdiff_t Index
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `ceil`

```
    const size_t BlockSize = MlasNchwcGetBlockSize();
    const size_t TasksPerBatch = size_t(ceil(((float)OutputChannels) / BlockSize));
    const si...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `channels`

```

    InputChannels - Supplies the number of NCHW channels.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `const`

```
    ptrdiff_t TargetThreadCount;
    const float* S;
    float* D;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `constexpr`

```

        constexpr size_t OuterRowCountBatch = 32;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `context`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `copy_n`

```

                    std::copy_n(ss, InputChannelsThisIteration, dd);
                    std::fill_n(dd + InputChannelsThisIteration, BlockPadding, 0...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `count`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `cpp`

```

    reorder.cpp

```

[↑ Back to docs](reorder_cpp_docs.md)

### `current`

```

    Index - Supplies the current index of the threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)


## D

### `Define`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `defined`

```
{
#if defined(MLAS_SSE41_INTRINSICS)
    __m128 v = _mm_load_ss(&S[0 * GatherStride]);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `destination`

```
    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.

```

[↑ Back to docs](reorder_cpp_docs.md)


## E

### `each`

```
            //
            // Iterate over each index of the kernel.
            //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `elements`

```

    GatherStride - Supplies the stride to read elements from the source buffer.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `elif`

```
    MlasStoreFloat32x4(&D[ScatterStride * 3], v[3]);
#elif  defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](reorder_cpp_docs.md)

### `else`

```
    _mm_storeu_ps(D, v);
#else
    float f0 = S[0 * GatherStride];
```

[↑ Back to docs](reorder_cpp_docs.md)

### `endif`

```
    D[3] = f3;
#endif
}
```

[↑ Back to docs](reorder_cpp_docs.md)

### `execute`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)


## F

### `FilterShape`

```
MlasReorderFilterOIHWBiBo(
    const int64_t* FilterShape,
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `FirstBatchIndex`

```

    size_t FirstBatchIndex = TaskStart / TasksPerBatch;
    size_t FirstTaskInBatchIndex = TaskStart % TasksPerBatch;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `FirstTaskInBatchIndex`

```
    size_t FirstBatchIndex = TaskStart / TasksPerBatch;
    size_t FirstTaskInBatchIndex = TaskStart % TasksPerBatch;
    S += BlockSize * OutputSize ...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `FullRowCount`

```
    size_t RowCount,
    size_t FullRowCount
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `fill_n`

```
                    std::copy_n(ss, InputChannelsThisIteration, dd);
                    std::fill_n(dd + InputChannelsThisIteration, BlockPadding, 0....
```

[↑ Back to docs](reorder_cpp_docs.md)

### `filter`

```

    This routine reorders a filter buffer from OIHW to OIHWBiBo format.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `final`

```
    //
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `float`

```
    ptrdiff_t TargetThreadCount;
    const float* S;
    float* D;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `floats`

```

    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `for`

```
    This module implements routines to reorder buffers to and from blocked
    formats.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `format`

```
    This module implements routines to reorder buffers to and from blocked
    formats.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `formats`

```
    This module implements routines to reorder buffers to and from blocked
    formats.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `from`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)


## G

### `GatherStride`

```
    float* D,
    size_t GatherStride
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `gathers`

```

    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)


## I

### `Index`

```
    void* Context,
    ptrdiff_t Index
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `InnerRowCountRemaining`

```
            float* dd = d;
            size_t InnerRowCountRemaining = OuterRowCountThisIteration;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputChannel`

```
    float* D,
    size_t InputChannels,
    size_t InputSize
```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputChannelBlock`

```
    //  OutputChannelBlock[0] = {
    //      InputChannelBlock[0] = {
    //          Kernel[0][0] = {
```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputChannels`

```
    float* D,
    size_t InputChannels,
    size_t InputSize
```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputChannelsThisIteration`

```

        const size_t InputChannelsThisIteration = std::min(i, BlockSize);
        i -= InputChannelsThisIteration;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputSize`

```
    size_t InputChannels,
    size_t InputSize
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputSizeRemaining`

```
        float* d = D;
        size_t InputSizeRemaining = InputSize;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `InputStride`

```
    const size_t KernelSize = KernelHeight * KernelWidth;
    const size_t InputStride = InputChannels * KernelSize;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `Iterate`

```
    //
    // Iterate over BlockSize batches of the input channels.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `image`

```

    FullRowCount - Supplies the total number of NHWC rows per image.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `implements`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `improve`

```
    //
    // Iterate over batches of the input size to improve locality.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](reorder_cpp_docs.md)

### `index`

```

    Index - Supplies the current index of the threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `indices`

```
    //
    // Compute the range of task indices to use for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `input`

```

    This routine reorders an input buffer from NCHW to NCHWc format.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `int64_t`

```
MlasReorderOutputNchw(
    const int64_t* OutputShape,
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `invoked`

```

    This routine is invoked from a worker thread to execute a segment of a
    NCHW output reordering operation.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `its`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.

```

[↑ Back to docs](reorder_cpp_docs.md)


## K

### `Kernel`

```
    const size_t InputChannels = size_t(FilterShape[1]);
    const size_t KernelHeight = size_t(FilterShape[2]);
    const size_t KernelWidth = size_t...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `KernelHeight`

```
    const size_t InputChannels = size_t(FilterShape[1]);
    const size_t KernelHeight = size_t(FilterShape[2]);
    const size_t KernelWidth = size_t...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `KernelSize`

```

    const size_t KernelSize = KernelHeight * KernelWidth;
    const size_t InputStride = InputChannels * KernelSize;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `KernelWidth`

```
    const size_t KernelHeight = size_t(FilterShape[2]);
    const size_t KernelWidth = size_t(FilterShape[3]);

```

[↑ Back to docs](reorder_cpp_docs.md)

### `kernel`

```
            //
            // Iterate over each index of the kernel.
            //
```

[↑ Back to docs](reorder_cpp_docs.md)


## L

### `LastTaskInBatchIndex`

```
    const size_t TasksPerBatch = size_t(ceil(((float)OutputChannels) / BlockSize));
    const size_t LastTaskInBatchIndex = TasksPerBatch - 1;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `Limit`

```
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to at least...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `large`

```
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to at least...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `least`

```
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to at least...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `less`

```
    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `locality`

```
    //
    // Iterate over batches of the input size to improve locality.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasReorderInputNchw(
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
#if defined(MLAS_SSE41_INTRINSICS) || defined(MLAS_NEON_INTRINSICS)
    MLAS_FLOAT32X4 v = MlasLoadFloat32x4(S);

```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```
    MlasStoreFloat32x4(&D[ScatterStride * 3], v[3]);
#elif  defined(MLAS_LSX_INTRINSICS)

```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```
{
#if defined(MLAS_SSE41_INTRINSICS) || defined(MLAS_NEON_INTRINSICS)
    MLAS_FLOAT32X4 v = MlasLoadFloat32x4(S);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_REORDER_OUTPUT_NCHW_BLOCK`

```

struct MLAS_REORDER_OUTPUT_NCHW_BLOCK {
    ptrdiff_t TargetThreadCount;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
{
#if defined(MLAS_SSE2_INTRINSICS)
    MLAS_FLOAT32X4 v[4];
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_SSE41_INTRINSICS`

```
{
#if defined(MLAS_SSE41_INTRINSICS)
    __m128 v = _mm_load_ss(&S[0 * GatherStride]);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    float* D,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasExecuteThreaded`

```

    MlasExecuteThreaded(MlasReorderOutputNchwThreaded, &WorkBlock, TargetThreadCount, ThreadPool);
}
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```
    if (BufferSize > 1024 && TasksCount > 1) {
        TargetThreadCount = MlasGetMaximumThreadCount(ThreadPool);
        if (size_t(TargetThreadCount...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasLoadFloat32x4`

```
#if defined(MLAS_SSE41_INTRINSICS) || defined(MLAS_NEON_INTRINSICS)
    MLAS_FLOAT32X4 v = MlasLoadFloat32x4(S);

```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasNchwcGetBlockSize`

```
{
    const size_t BlockSize = MlasNchwcGetBlockSize();

```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(Index, WorkBlock->TargetThreadCount, WorkBlock->TasksCount,
        &TaskStart, &TasksRemaining);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderFilterOIHWBiBo`

```
MLASCALL
MlasReorderFilterOIHWBiBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderFilterOIHWBo`

```
MLASCALL
MlasReorderFilterOIHWBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderGatherFloat32x4`

```
void
MlasReorderGatherFloat32x4(
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderInputNchw`

```
MLASCALL
MlasReorderInputNchw(
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderInputNhwc`

```
MLASCALL
MlasReorderInputNhwc(
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderOutputNchw`

```
void
MlasReorderOutputNchwThreaded(
    void* Context,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderOutputNchwThreaded`

```
void
MlasReorderOutputNchwThreaded(
    void* Context,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderOutputNhwc`

```
MLASCALL
MlasReorderOutputNhwc(
    const int64_t* OutputShape,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderScatterFloat32x4`

```
void
MlasReorderScatterFloat32x4(
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasReorderTransposeFloat32x4x4`

```
void
MlasReorderTransposeFloat32x4x4(
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasStoreFloat32x4`

```

    MlasStoreFloat32x4(&D[ScatterStride * 0], v[0]);
    MlasStoreFloat32x4(&D[ScatterStride * 1], v[1]);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasStoreLaneFloat32x4`

```

    MlasStoreLaneFloat32x4<0>(&D[ScatterStride * 0], v);
    MlasStoreLaneFloat32x4<1>(&D[ScatterStride * 1], v);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `MlasZeroFloat32x4`

```

    const MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](reorder_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `matrix`

```

    This routine transposes a 4x4 float matrix read from the source buffer and
    writes the result to the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `may`

```

    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `min`

```

        const size_t InputChannelsThisIteration = std::min(i, BlockSize);
        i -= InputChannelsThisIteration;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](reorder_cpp_docs.md)

### `module`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `multiple`

```
    //
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `must`

```
    //
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
```

[↑ Back to docs](reorder_cpp_docs.md)


## N

### `NCHW`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `NCHWc`

```

    This routine reorders an input buffer from NCHW to NCHWc format.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `NHWC`

```

    This routine reorders an input buffer from NHWC to NCHWc format.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `not`

```
                    // buffer. Zero pad the filter block if the output channels
                    // is not block aligned.
                    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `number`

```

    InputChannels - Supplies the number of NCHW channels.

```

[↑ Back to docs](reorder_cpp_docs.md)


## O

### `OIHW`

```
MLASCALL
MlasReorderFilterOIHWBiBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OIHWBiBo`

```
MLASCALL
MlasReorderFilterOIHWBiBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OIHWBo`

```
MLASCALL
MlasReorderFilterOIHWBo(
    const int64_t* FilterShape,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Oracle`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `OuterRowCountBatch`

```

        constexpr size_t OuterRowCountBatch = 32;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `OuterRowCountRemaining`

```

    for (size_t OuterRowCountRemaining = RowCount; OuterRowCountRemaining > 0; ) {

```

[↑ Back to docs](reorder_cpp_docs.md)

### `OuterRowCountThisIteration`

```

        const size_t OuterRowCountThisIteration = std::min(OuterRowCountRemaining, OuterRowCountBatch);
        OuterRowCountRemaining -= OuterRowCou...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OutputChannelBlock`

```
    //
    //  OutputChannelBlock[0] = {
    //      InputChannelBlock[0] = {
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OutputChannels`

```
    float* D;
    size_t OutputChannels;
    size_t OutputSize;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OutputChannelsThisIteration`

```

        const size_t OutputChannelsThisIteration = (TaskInBatchIndex < LastTaskInBatchIndex) ?
            BlockSize : OutputChannels - BlockSize * L...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OutputShape`

```
MlasReorderOutputNchw(
    const int64_t* OutputShape,
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OutputSize`

```
    size_t OutputChannels;
    size_t OutputSize;
    size_t TasksCount;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `OutputSizeRemaining`

```
        float* d = D;
        size_t OutputSizeRemaining = OutputSize;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `operation`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `output`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `over`

```
    //
    // Iterate over BlockSize batches of the input channels.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)


## P

### `pad`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `padding`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `parameters`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `per`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `pointer`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `pointers`

```
    //
    // Rebase the pointers to the source and destination buffers for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `process`

```

    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `ptrdiff_t`

```
struct MLAS_REORDER_OUTPUT_NCHW_BLOCK {
    ptrdiff_t TargetThreadCount;
    const float* S;
```

[↑ Back to docs](reorder_cpp_docs.md)


## R

### `Rebase`

```
    //
    // Rebase the pointers to the source and destination buffers for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `RowCount`

```
    size_t InputChannels,
    size_t RowCount,
    size_t FullRowCount
```

[↑ Back to docs](reorder_cpp_docs.md)

### `range`

```
    //
    // Compute the range of task indices to use for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `read`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `reorder`

```

    reorder.cpp

```

[↑ Back to docs](reorder_cpp_docs.md)

### `reordering`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `reorders`

```

    This routine reorders an input buffer from NCHW to NCHWc format.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `result`

```
    This routine transposes a 4x4 float matrix read from the source buffer and
    writes the result to the destination buffer.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `results`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright (c) 2019, 2022, Oracle and/or its affiliates. All rights reserved.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `routine`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `routines`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `rows`

```

    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.
```

[↑ Back to docs](reorder_cpp_docs.md)


## S

### `S_BlockSize`

```

                const float* S_BlockSize = S_KernelSize;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `S_InputChannels`

```

        const float* S_InputChannels = S;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `S_KernelSize`

```

            const float* S_KernelSize = S_InputChannels;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `ScatterStride`

```
    float* D,
    size_t ScatterStride
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Schedule`

```
    //
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to a...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Supplies`

```

    S - Supplies the address of the source buffer.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `scatters`

```

    This routine scatters a vector read from the source buffer to the
    destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `segment`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `segments`

```
//
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `set`

```
    //
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to a...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `shape`

```

    OutputShape - Supplies the shape of the output tensor.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `size`

```
    float* D;
    size_t OutputChannels;
    size_t OutputSize;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `size_t`

```
    float* D;
    size_t OutputChannels;
    size_t OutputSize;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `source`

```

    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `spatial`

```

    InputSize - Supplies the spatial input size of the tensors.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `std`

```

        const size_t InputChannelsThisIteration = std::min(i, BlockSize);
        i -= InputChannelsThisIteration;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `stride`

```

    GatherStride - Supplies the stride to read elements from the source buffer.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `struct`

```

struct MLAS_REORDER_OUTPUT_NCHW_BLOCK {
    ptrdiff_t TargetThreadCount;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `sufficienly`

```
    // Schedule the operation across a set of worker threads if the output
    // tensor is sufficienly large. Limit the number of threads to at least...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `support`

```
    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)


## T

### `TargetThreadCount`

```
struct MLAS_REORDER_OUTPUT_NCHW_BLOCK {
    ptrdiff_t TargetThreadCount;
    const float* S;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `TaskEnd`

```

    size_t TaskEnd = TaskStart + TasksRemaining;
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `TaskInBatchIndex`

```
    const size_t TasksPerBatch = size_t(ceil(((float)OutputChannels) / BlockSize));
    const size_t LastTaskInBatchIndex = TasksPerBatch - 1;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `TaskStart`

```

    size_t TaskStart;
    size_t TasksRemaining;
```

[↑ Back to docs](reorder_cpp_docs.md)

### `TasksCount`

```
    size_t OutputSize;
    size_t TasksCount;
};
```

[↑ Back to docs](reorder_cpp_docs.md)

### `TasksPerBatch`

```
    const size_t BlockSize = MlasNchwcGetBlockSize();
    const size_t TasksPerBatch = size_t(ceil(((float)OutputChannels) / BlockSize));
    const si...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `TasksRemaining`

```
    size_t TaskStart;
    size_t TasksRemaining;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `The`

```
    //
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `This`

```

    This module implements routines to reorder buffers to and from blocked
    formats.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `ThreadPool`

```
    float* D,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Transform`

```
    //
    // Transform the filter tensor from format OIHW to OIHWBiBo:
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `Transpose`

```
void
MlasReorderTransposeFloat32x4x4(
    const float* S,
```

[↑ Back to docs](reorder_cpp_docs.md)

### `task`

```
    //
    // Compute the range of task indices to use for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `tasks`

```
    //
    // Transpose NCHWc blocks associated with tasks in the range [TaskStart, TaskEnd)
    // from the source buffer to the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `tensor`

```

    S - Supplies the address of the source tensor.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `tensors`

```

    InputSize - Supplies the spatial input size of the tensors.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `than`

```
    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `this`

```
    //
    // Compute the range of task indices to use for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `thread`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `threaded`

```
    RowCount - Supplies the number of NHWC rows to process. This number may be
        less than FullRowCount to support threaded operation.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `threads`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `total`

```

    FullRowCount - Supplies the total number of NHWC rows per image.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `transposes`

```

    This routine transposes a 4x4 float matrix read from the source buffer and
    writes the result to the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)


## U

### `unaligned`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](reorder_cpp_docs.md)

### `use`

```
    //
    // Compute the range of task indices to use for this thread.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](reorder_cpp_docs.md)

### `vector`

```

    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `vectors`

```

    ScatterStride - Supplies the stride to write vectors to the destination
        buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `void`

```
MLAS_FORCEINLINE
void
MlasReorderGatherFloat32x4(
```

[↑ Back to docs](reorder_cpp_docs.md)


## W

### `WorkBlock`

```
{
    const auto* WorkBlock = (MLAS_REORDER_OUTPUT_NCHW_BLOCK*)Context;

```

[↑ Back to docs](reorder_cpp_docs.md)

### `while`

```

                    while (InnerRowCountRemaining-- > 0) {

```

[↑ Back to docs](reorder_cpp_docs.md)

### `with`

```
    //
    // Transpose NCHWc blocks associated with tasks in the range [TaskStart, TaskEnd)
    // from the source buffer to the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `work`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `worker`

```
// Define the parameters to execute segments of a NCHW output reordering
// operation on worker threads.
//
```

[↑ Back to docs](reorder_cpp_docs.md)

### `write`

```

    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)

### `writes`

```

    This routine gathers floats from the source buffer and writes a vector to
    the destination buffer.
```

[↑ Back to docs](reorder_cpp_docs.md)


## Z

### `Zero`

```

    const MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](reorder_cpp_docs.md)

### `ZeroFloat32x4`

```

    const MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](reorder_cpp_docs.md)

### `zero`

```
    // The final batch may be less than BlockSize, but must be a multiple of 4.
    // The unaligned count results in zero padding below.
    //
```

[↑ Back to docs](reorder_cpp_docs.md)


## _

### `_mm_insert_ps`

```
    __m128 v = _mm_load_ss(&S[0 * GatherStride]);
    v = _mm_insert_ps(v, _mm_load_ss(&S[1 * GatherStride]), 0x10);
    v = _mm_insert_ps(v, _mm_load...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `_mm_load_ss`

```
#if defined(MLAS_SSE41_INTRINSICS)
    __m128 v = _mm_load_ss(&S[0 * GatherStride]);
    v = _mm_insert_ps(v, _mm_load_ss(&S[1 * GatherStride]), 0x10)...
```

[↑ Back to docs](reorder_cpp_docs.md)

### `_mm_movehl_ps`

```
    v[0] = _mm_movelh_ps(t[0], t[1]);
    v[1] = _mm_movehl_ps(t[1], t[0]);
    v[2] = _mm_movelh_ps(t[2], t[3]);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `_mm_movelh_ps`

```

    v[0] = _mm_movelh_ps(t[0], t[1]);
    v[1] = _mm_movehl_ps(t[1], t[0]);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `_mm_storeu_ps`

```

    _mm_storeu_ps(D, v);
#else
```

[↑ Back to docs](reorder_cpp_docs.md)

### `_mm_unpackhi_ps`

```
    t[0] = _mm_unpacklo_ps(v[0], v[1]);
    t[2] = _mm_unpackhi_ps(v[0], v[1]);
    t[1] = _mm_unpacklo_ps(v[2], v[3]);
```

[↑ Back to docs](reorder_cpp_docs.md)

### `_mm_unpacklo_ps`

```

    t[0] = _mm_unpacklo_ps(v[0], v[1]);
    t[2] = _mm_unpackhi_ps(v[0], v[1]);
```

[↑ Back to docs](reorder_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
