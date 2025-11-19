# Keywords Index: pooling.cpp

**Source:** `third_party/mlas/lib/pooling.cpp`
**Total Keywords:** 414

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Abstraction`

```
//
// Abstraction for maximum pooling.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Advance`

```
            //
            // Advance the input index vector for the next iteration.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `AllKernelsAreSmall`

```
    bool AllPaddingIsZero = true;
    bool AllKernelsAreSmall = true;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `AllPaddingIsZero`

```
    bool AllStridesAreOne = true;
    bool AllPaddingIsZero = true;
    bool AllKernelsAreSmall = true;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `AllStridesAreOne`

```
    bool InputAndKernelShapeMatch = true;
    bool AllStridesAreOne = true;
    bool AllPaddingIsZero = true;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Apply`

```
    //
    // Apply the pooling operation to each channel.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `AveragePool`

```

    static constexpr float AveragePool(float Reduction, float Size)
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `above`

```
            //
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elemen...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `across`

```
            //
            // Reduce the input across the kernel height and store in a local
            // reduction buffer.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `advance`

```
    //
    // Compute the total number of channels to process and advance the input
    // and output shapes over the batch and channel counts.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `allocate`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `and`

```
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
// ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `any`

```
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elements, so avoid an...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `are`

```
    {
        void PrepareExcludePad(size_t PaddingLeftWidth, size_t InputWidth, size_t KernelWidth)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `auto`

```
        while (c >= 32) {
            auto MaximumVector0 = vec_splats(std::numeric_limits<T8Bits>::lowest());
            auto MaximumVector1 = vec_s...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `average`

```
//
// Abstraction for average pooling.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `avoid`

```
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
// ...
```

[↑ Back to docs](pooling_cpp_docs.md)


## B

### `BUILD_MLAS_NO_ONNXRUNTIME`

```

#ifdef BUILD_MLAS_NO_ONNXRUNTIME
    MLAS_UNREFERENCED_PARAMETER(ThreadPool);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `BitFlipVector`

```
#if defined(MLAS_SSE2_INTRINSICS)
        const __m128i BitFlipVector = _mm_set1_epi32(0x80808080);
        if constexpr (std::is_unsigned<T8Bits>::va...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `bad`

```
    if (Dimensions > 3) {
        MLAS_THROW_EX(std::runtime_error, "bad dimensions");
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `base`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `batch`

```
    // Compute the total number of channels to process and advance the input
    // and output shapes over the batch and channel counts.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `batches`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `bool`

```

    bool InputAndKernelShapeMatch = true;
    bool AllStridesAreOne = true;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `bound`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `break`

```

                        break;
                    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `buffer`

```
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
//
```

[↑ Back to docs](pooling_cpp_docs.md)


## C

### `ChannelCount`

```
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
    size_t ChannelCount,
    const float* Input,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `ChannelOffset`

```

        size_t ChannelOffset = 0;
        size_t c = Channels;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Channels`

```
    T8Bits* Output,
    size_t Channels,
    size_t OutputCount,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Compute`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `change`

```
    // Use an external thread pool if one is provided.
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBat...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `channel`

```

    ChannelCount - Supplies the number of channels to process.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `channels`

```

    ChannelCount - Supplies the number of channels to process.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `column`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `compute`

```
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then compute the number...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `computed`

```
            //
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elemen...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `concurrency`

```
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBatchParallelFor(ThreadPool, static_cast<ptrdiff_t>(TotalC...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `const`

```
(MLAS_POOL_KERNEL_ROUTINE)(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
    size_t ChannelCount,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `constexpr`

```
{
    static constexpr float InitialValue()
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `constructs`

```

    This routine implements the 1D pooling operation using generic constructs.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `consume`

```
    KernelSize - Supplies the total number of channel sized kernel elements to
        consume.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `contains`

```

    WorkBlock - Supplies the structure that contains the pooling parameters.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `contributions`

```
            // range by the padding indices, then compute the number of input
            // column contributions from the delta.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `counts`

```
    // Compute the total number of channels to process and advance the input
    // and output shapes over the batch and channel counts.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `cpp`

```

    pooling.cpp

```

[↑ Back to docs](pooling_cpp_docs.md)


## D

### `Define`

```
//
// Define the parameters to execute segments of a pooling operation on worker
// threads.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `DepthShapeIndex`

```
{
    constexpr size_t DepthShapeIndex = 0;
    constexpr size_t HeightShapeIndex = 1;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Determine`

```
    //
    // Determine which pooling kernel routine to use.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Dimensions`

```
{
    constexpr size_t Dimensions = 2;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `DivideExcludePad`

```

        MLAS_FLOAT32X4 DivideExcludePad(MLAS_FLOAT32X4 Reduction)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `DivideIncludePad`

```

        MLAS_FLOAT32X4 DivideIncludePad(MLAS_FLOAT32X4 Reduction)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `DividerVectorContext`

```

    struct DividerVectorContext
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Divisor`

```
        {
            MLAS_FLOAT32X4 Divisor;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `define`

```

#define MLAS_POOL_REDUCTION_BUFFER_STACK    2048

```

[↑ Back to docs](pooling_cpp_docs.md)

### `defined`

```

#if defined(MLAS_SSE2_INTRINSICS)
                    Reduction = _mm_shuffle_ps(Reduction, Reduction, _MM_SHUFFLE(2, 0, 2, 0));
```

[↑ Back to docs](pooling_cpp_docs.md)

### `delta`

```
            // range by the padding indices, then compute the number of input
            // column contributions from the delta.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `dim`

```

    Dimensions - Supplies the number of dimensions.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `dimensions`

```

    Dimensions - Supplies the number of dimensions.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `divide`

```
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elements, so avoid an...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `divider`

```

    typename PoolingType::DividerVectorContext divider;
    divider.PrepareExcludePad(PaddingLeftWidth, InputWidth, KernelWidth);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `divisors`

```
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for average pool...
```

[↑ Back to docs](pooling_cpp_docs.md)


## E

### `Every`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Execute`

```
    //
    // Execute the pooling kernel routine.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `each`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `edge`

```
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
// ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `edges`

```
    //
    // Fill the edges of the reduction buffer with the padding value.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `either`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `element`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `elements`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `elif`

```

#elif defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](pooling_cpp_docs.md)

### `else`

```
                m = PoolingType::AveragePool(m, float(iwEnd - iwStart));
            } else {
                m = PoolingType::AveragePool(m, float(Ke...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `end`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `endif`

```
                    MlasStoreLaneFloat32x4<2>(Output + 1, Reduction);
#endif

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ending`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `enforcing`

```
            // zero for unused trailing vector elements, so avoid any divide by zero
            // penalty by enforcing a minimum of 1.0f.
          ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `entire`

```
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
// ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `exactly`

```
    // should be kept low in order to keep the divisors for average pooling to
    // be exactly representable as float. The input width plus padding ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `execute`

```
//
// Define the parameters to execute segments of a pooling operation on worker
// threads.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `external`

```
    //
    // Use an external thread pool if one is provided.
    // TODO: change to use MlasExecuteThreaded
```

[↑ Back to docs](pooling_cpp_docs.md)


## F

### `Fill`

```
    //
    // Fill the edges of the reduction buffer with the padding value.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `FillReductionBuffer`

```

    float* FillReductionBuffer = ReductionBuffer;
    float* FillReductionBufferEnd = FillReductionBuffer + PaddingLeftWidth;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `FillReductionBufferEnd`

```
    float* FillReductionBuffer = ReductionBuffer;
    float* FillReductionBufferEnd = FillReductionBuffer + PaddingLeftWidth;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `fit`

```
    // should be kept low in order to keep the divisors for average pooling to
    // be exactly representable as float. The input width plus padding ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `float`

```
    size_t ChannelCount,
    const float* Input,
    float* Output
```

[↑ Back to docs](pooling_cpp_docs.md)

### `for`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `format`

```

    Output - Supplies the output tensor in channels last format.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `from`

```
            // range by the padding indices, then compute the number of input
            // column contributions from the delta.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)


## G

### `generic`

```

    This routine implements the 1D pooling operation using generic constructs.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `global`

```

    This routine implements a global pooling operation.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `grouped`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](pooling_cpp_docs.md)


## H

### `HeightShapeIndex`

```
{
    constexpr size_t HeightShapeIndex = 0;
    constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `handling`

```
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
// ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `height`

```
            //
            // Reduce the input across the kernel height and store in a local
            // reduction buffer.
```

[↑ Back to docs](pooling_cpp_docs.md)


## I

### `InitialValue`

```
{
    static constexpr float InitialValue()
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InitialVector`

```

    static MLAS_FLOAT32X4 InitialVector()
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Input`

```
    MLAS_POOLING_KIND PoolingKind;
    size_t InputShape[3];
    size_t InputSize;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputAdvancePlane`

```
                float* ReductionOutput = &ReductionBuffer[PaddingLeftWidth];
                const size_t InputAdvancePlane = (InputHeight - InputRows...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputAndKernelShapeMatch`

```

    bool InputAndKernelShapeMatch = true;
    bool AllStridesAreOne = true;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputDepth`

```

    const size_t InputDepth = WorkBlock->InputShape[DepthShapeIndex];
    const size_t InputHeight = WorkBlock->InputShape[HeightShapeIndex];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputHeight`

```

    const size_t InputHeight = WorkBlock->InputShape[HeightShapeIndex];
    const size_t InputWidth = WorkBlock->InputShape[WidthShapeIndex];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputIndexDelta`

```

            MLAS_FLOAT32X4 InputIndexDelta =
                MlasSubtractFloat32x4(UpperInputIndex, LowerInputIndex);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputPlanesCount`

```
                const float* InputRowStart = &Input[idStart * InputHeight * InputWidth + ihStart * InputWidth];
                const size_t InputPlan...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputPlanesRemaining`

```
                    const float* InputRow = InputRowStart;
                    size_t InputPlanesRemaining = InputPlanesCount;
                    MLA...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputRow`

```

        void StartNextOutputRow(size_t InputRowsCount)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputRowStart`

```

            const float* InputRowStart = &Input[ihStart * InputWidth];
            const size_t InputRowsCount = ihEnd - ihStart - 1;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputRowsBroadcast`

```
        MLAS_FLOAT32X4 ReductionInputIndex;
        MLAS_FLOAT32X4 InputRowsBroadcast;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputRowsCount`

```

        void StartNextOutputRow(size_t InputRowsCount)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputRowsRemaining`

```
                const float* InputRow = InputRowStart;
                size_t InputRowsRemaining = InputRowsCount;
                MLAS_FLOAT32X4 Redu...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputShape`

```
    MLAS_POOLING_KIND PoolingKind;
    size_t InputShape[3];
    size_t InputSize;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputSize`

```
    size_t InputShape[3];
    size_t InputSize;
    size_t OutputShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputSizeFloat`

```
    const size_t InputSize = WorkBlock->InputSize;
    const float InputSizeFloat = float(InputSize);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputSizeRemaining`

```

        size_t InputSizeRemaining = InputSize;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputVector`

```

                __m128i InputVector0 = _mm_loadu_si128((const __m128i*)&Input[k][ChannelOffset]);
                __m128i InputVector1 = _mm_loadu_si...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputVector0`

```

                __m128i InputVector0 = _mm_loadu_si128((const __m128i*)&Input[k][ChannelOffset]);
                __m128i InputVector1 = _mm_loadu_si...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputVector1`

```
                __m128i InputVector0 = _mm_loadu_si128((const __m128i*)&Input[k][ChannelOffset]);
                __m128i InputVector1 = _mm_loadu_si1...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputWidth`

```
    {
        void PrepareExcludePad(size_t PaddingLeftWidth, size_t InputWidth, size_t KernelWidth)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `InputWidthRemaining`

```
            const size_t InputRowsCount = ihEnd - ihStart - 1;
            size_t InputWidthRemaining = InputWidth;
            float* ReductionOutput...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Iterate`

```
        //
        // Iterate over the input buffer a vector at a time.
        //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `ifdef`

```

#ifdef BUILD_MLAS_NO_ONNXRUNTIME
    MLAS_UNREFERENCED_PARAMETER(ThreadPool);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `implements`

```

    This module implements the pooling operation.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](pooling_cpp_docs.md)

### `index`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `indices`

```
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then compute the number...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `indirection`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](pooling_cpp_docs.md)

### `input`

```
            //
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then com...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `instructions`

```
    This routine implements an optimized 2D pooling operation using vector
    instructions.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `int32_t`

```
#elif defined(MLAS_LSX_INTRINSICS)
        uint32_t val = 0x80808080;
        const __m128i BitFlipVector = __lsx_vreplgr2vr_w(val);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `int64_t`

```
    size_t OutputShape[3];
    int64_t KernelShape[3];
    int64_t Padding[6];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `int8_t`

```
MLASCALL
MlasMaximumPool<int8_t>(
    const int8_t* const* Input,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `int8x16_t`

```

                int8x16_t MaximumVector0 = vdupq_n_s8(-128);
                int8x16_t MaximumVector1 = vdupq_n_s8(-128);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `int8x8_t`

```

                int8x8_t MaximumVector0 = vdup_n_s8(-128);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `is_signed`

```

                if constexpr (std::is_signed<T8Bits>::value) {
                    InputVector0 = _mm_xor_si128(InputVector0, BitFlipVector);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `is_unsigned`

```
        const __m128i BitFlipVector = _mm_set1_epi32(0x80808080);
        if constexpr (std::is_unsigned<T8Bits>::value) {
            MLAS_UNREFERENC...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `iteration`

```
            //
            // Advance the input index vector for the next iteration.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)


## K

### `KernelDepth`

```

    const int64_t KernelDepth = WorkBlock->KernelShape[DepthShapeIndex];
    const int64_t KernelHeight = WorkBlock->KernelShape[HeightShapeIndex];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `KernelHeight`

```

    const int64_t KernelHeight = WorkBlock->KernelShape[HeightShapeIndex];
    const int64_t KernelWidth = WorkBlock->KernelShape[WidthShapeIndex];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `KernelShape`

```
    size_t OutputShape[3];
    int64_t KernelShape[3];
    int64_t Padding[6];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `KernelSize`

```

        void PrepareIncludePad(size_t KernelSize)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `KernelSizeBroadcast`

```
    {
        MLAS_FLOAT32X4 KernelSizeBroadcast;
        MLAS_FLOAT32X4 KernelWidthBroadcast;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `KernelWidth`

```
    {
        void PrepareExcludePad(size_t PaddingLeftWidth, size_t InputWidth, size_t KernelWidth)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `KernelWidthBroadcast`

```
        MLAS_FLOAT32X4 KernelSizeBroadcast;
        MLAS_FLOAT32X4 KernelWidthBroadcast;
        MLAS_FLOAT32X4 PaddingLowerBound;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `keep`

```
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for average pool...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `kept`

```
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for average pool...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `kernel`

```
//
// Define the prototype of the pooling kernel routine.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `kernels`

```
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `kind`

```

    PoolingKind - Supplies the kind of pooling operation to perform.

```

[↑ Back to docs](pooling_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `LowerInputIndex`

```

            MLAS_FLOAT32X4 LowerInputIndex =
                MlasMaximumFloat32x4(ReductionInputIndex, PaddingLowerBound);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `last`

```

    Output - Supplies the output tensor in channels last format.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `length`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `library`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `local`

```
            //
            // Reduce the input across the kernel height and store in a local
            // reduction buffer.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `low`

```
    {
        return std::numeric_limits<float>::lowest();
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `lowest`

```
    {
        return std::numeric_limits<float>::lowest();
    }
```

[↑ Back to docs](pooling_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasPool(
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_AVERAGE_POOLING`

```

struct MLAS_AVERAGE_POOLING
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```

MLAS_DECLSPEC_ALIGN(static const float MlasInitialReductionInputIndex[], sizeof(MLAS_FLOAT32X4)) = { 0.0f, 1.0f, 2.0f, 3.0f };

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

#define MLAS_POOL_REDUCTION_BUFFER_PADDING  ((sizeof(MLAS_FLOAT32X4) / sizeof(float)) - 1)

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```

#elif defined(MLAS_LSX_INTRINSICS)
        uint32_t val = 0x80808080;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_MAXIMUM_POOLING`

```

struct MLAS_MAXIMUM_POOLING
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_NEON_INTRINSICS`

```

#elif defined(MLAS_NEON_INTRINSICS)

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_POOLING_KIND`

```
{
    MLAS_POOLING_KIND PoolingKind;
    size_t InputShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_POOL_KERNEL_ROUTINE`

```
void
(MLAS_POOL_KERNEL_ROUTINE)(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_POOL_REDUCTION_BUFFER_PADDING`

```

#define MLAS_POOL_REDUCTION_BUFFER_PADDING  ((sizeof(MLAS_FLOAT32X4) / sizeof(float)) - 1)

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_POOL_REDUCTION_BUFFER_STACK`

```

#define MLAS_POOL_REDUCTION_BUFFER_STACK    2048

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_POOL_WORK_BLOCK`

```

struct MLAS_POOL_WORK_BLOCK
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```

#if defined(MLAS_SSE2_INTRINSICS)
                    Reduction = _mm_shuffle_ps(Reduction, Reduction, _MM_SHUFFLE(2, 0, 2, 0));
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_TARGET_POWER`

```

#elif defined(MLAS_TARGET_POWER)

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    float* Output,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_THROW_EX`

```
    if (Dimensions > 3) {
        MLAS_THROW_EX(std::runtime_error, "bad dimensions");
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    {
        MLAS_UNREFERENCED_PARAMETER(Size);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MaximumValue`

```

            int32_t MaximumValue = std::numeric_limits<T8Bits>::lowest();

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MaximumVector`

```

            __m128i MaximumVector0 = _mm_setzero_si128();
            __m128i MaximumVector1 = _mm_setzero_si128();
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MaximumVector0`

```

            __m128i MaximumVector0 = _mm_setzero_si128();
            __m128i MaximumVector1 = _mm_setzero_si128();
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MaximumVector1`

```
            __m128i MaximumVector0 = _mm_setzero_si128();
            __m128i MaximumVector1 = _mm_setzero_si128();

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasAddFloat32x4`

```
    {
        return MlasAddFloat32x4(Reduction, Value);
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasAveragePoolingExcludePad`

```

            if (PoolingKind == MlasAveragePoolingExcludePad) {
                m = PoolingType::AveragePool(m, float(iwEnd - iwStart));
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```
    {
        return MlasBroadcastFloat32x4(InitialValue());
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasDivideFloat32x4`

```

            return MlasDivideFloat32x4(Reduction, Divisor);
        }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasExecuteThreaded`

```
    // Use an external thread pool if one is provided.
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBat...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasInitialReductionInputIndex`

```

MLAS_DECLSPEC_ALIGN(static const float MlasInitialReductionInputIndex[], sizeof(MLAS_FLOAT32X4)) = { 0.0f, 1.0f, 2.0f, 3.0f };

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasLoadFloat32x4`

```
        {
            ReductionInputIndex = MlasLoadFloat32x4(MlasInitialReductionInputIndex);
            InputRowsBroadcast = MlasBroadcastFloat32x4...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasMaximumFloat32x4`

```
    {
        return MlasMaximumFloat32x4(Reduction, Value);
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasMaximumPool`

```
MLASCALL
MlasMaximumPool(
    const T8Bits* const* Input,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasMinimumFloat32x4`

```
            MLAS_FLOAT32X4 UpperInputIndex =
                MlasMinimumFloat32x4(ReductionInputEndingIndex, PaddingUpperBound);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```

            Divisor = MlasMultiplyFloat32x4(InputIndexDelta, InputRowsBroadcast);
            Divisor = MlasMaximumFloat32x4(Divisor, MlasBroadcastFl...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPool`

```
void
MlasPool1DKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPool1DKernel`

```
void
MlasPool1DKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPool2DKernel`

```
void
MlasPool2DKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPool2DVectorKernel`

```
void
MlasPool2DVectorKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPool3DKernel`

```
void
MlasPool3DKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPool3DVectorKernel`

```
void
MlasPool3DVectorKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPoolGenericKernels`

```

static MLAS_POOL_KERNEL_ROUTINE* const MlasPoolGenericKernels[][3] =
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPoolGlobalKernel`

```
void
MlasPoolGlobalKernel(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPoolGlobalKernels`

```

static MLAS_POOL_KERNEL_ROUTINE* const MlasPoolGlobalKernels[] =
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasPoolVectorKernels`

```

static MLAS_POOL_KERNEL_ROUTINE* const MlasPoolVectorKernels[][2] =
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasReduceAddFloat32x4`

```
    {
        return MlasReduceAddFloat32x4(Reduction);
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasReduceMaximumFloat32x4`

```
    {
        return MlasReduceMaximumFloat32x4(Reduction);
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasStoreFloat32x4`

```

                MlasStoreFloat32x4(ReductionOutput, Reduction);
                ReductionOutput += 4;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasStoreLaneFloat32x4`

```
                            if (OutputWidthRemaining > 2) {
                                MlasStoreLaneFloat32x4<2>(Output + 2, Reduction);
        ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasStoreLowHalfFloat32x4`

```

                            MlasStoreLowHalfFloat32x4(Output, Reduction);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasSubtractFloat32x4`

```
            MLAS_FLOAT32X4 InputIndexDelta =
                MlasSubtractFloat32x4(UpperInputIndex, LowerInputIndex);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `MlasZeroFloat32x4`

```
    {
        return MlasZeroFloat32x4();
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `max`

```
//
// Abstraction for maximum pooling.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `maximum`

```
//
// Abstraction for maximum pooling.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `may`

```
            //
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elemen...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `min`

```
            // zero for unused trailing vector elements, so avoid any divide by zero
            // penalty by enforcing a minimum of 1.0f.
          ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `minimum`

```
            // zero for unused trailing vector elements, so avoid any divide by zero
            // penalty by enforcing a minimum of 1.0f.
          ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](pooling_cpp_docs.md)

### `module`

```

    This module implements the pooling operation.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `must`

```
    // should be kept low in order to keep the divisors for average pooling to
    // be exactly representable as float. The input width plus padding ...
```

[↑ Back to docs](pooling_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `necessary`

```
        //
        // Apply average pooling if necessary.
        //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `next`

```
            //
            // Advance the input index vector for the next iteration.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `nullptr`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `number`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `numeric_limits`

```
    {
        return std::numeric_limits<float>::lowest();
    }
```

[↑ Back to docs](pooling_cpp_docs.md)


## O

### `Output`

```
    size_t InputSize;
    size_t OutputShape[3];
    int64_t KernelShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputCount`

```
    size_t Channels,
    size_t OutputCount,
    size_t KernelSize
```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputDepth`

```
    const size_t InputSize = WorkBlock->InputSize;
    const size_t OutputDepth = WorkBlock->OutputShape[DepthShapeIndex];
    const size_t OutputHeig...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputHeight`

```
    const size_t InputSize = WorkBlock->InputSize;
    const size_t OutputHeight = WorkBlock->OutputShape[HeightShapeIndex];
    const size_t OutputWi...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputShape`

```
    size_t InputSize;
    size_t OutputShape[3];
    int64_t KernelShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputSize`

```
    size_t InputSize = 1;
    size_t OutputSize = 1;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputWidth`

```
    const size_t InputWidth = WorkBlock->InputShape[WidthShapeIndex];
    const size_t OutputWidth = WorkBlock->OutputShape[WidthShapeIndex];

```

[↑ Back to docs](pooling_cpp_docs.md)

### `OutputWidthRemaining`

```

            size_t OutputWidthRemaining = OutputWidth;
            const float* ReductionInputStart = ReductionBuffer;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `object`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `only`

```
    //
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for avera...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `onnxruntime`

```
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBatchParallelFor(ThreadPool, static_cast<ptrdiff_t>(TotalC...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `operation`

```

    This module implements the pooling operation.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `optimized`

```

    This routine implements an optimized 2D pooling operation using vector
    instructions.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `order`

```
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for average pool...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `output`

```

    Output - Supplies the output tensor.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `over`

```
//
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
```

[↑ Back to docs](pooling_cpp_docs.md)


## P

### `Padding`

```
    int64_t KernelShape[3];
    int64_t Padding[6];
    int64_t StrideShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PaddingLeftDepth`

```
    const int64_t KernelWidth = WorkBlock->KernelShape[WidthShapeIndex];
    const int64_t PaddingLeftDepth = WorkBlock->Padding[DepthShapeIndex];
   ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PaddingLeftHeight`

```
    const int64_t KernelWidth = WorkBlock->KernelShape[WidthShapeIndex];
    const int64_t PaddingLeftHeight = WorkBlock->Padding[HeightShapeIndex];
 ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PaddingLeftWidth`

```
    {
        void PrepareExcludePad(size_t PaddingLeftWidth, size_t InputWidth, size_t KernelWidth)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PaddingLowerBound`

```
        MLAS_FLOAT32X4 KernelWidthBroadcast;
        MLAS_FLOAT32X4 PaddingLowerBound;
        MLAS_FLOAT32X4 PaddingUpperBound;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PaddingRightWidth`

```
    const size_t PaddingLeftWidth = size_t(WorkBlock->Padding[WidthShapeIndex]);
    const size_t PaddingRightWidth = size_t(WorkBlock->Padding[Dimens...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PaddingUpperBound`

```
        MLAS_FLOAT32X4 PaddingLowerBound;
        MLAS_FLOAT32X4 PaddingUpperBound;
        MLAS_FLOAT32X4 ReductionInputIndex;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PoolKernelRoutine`

```

    MLAS_POOL_KERNEL_ROUTINE* PoolKernelRoutine = MlasPoolGenericKernels[PoolingKind][Dimensions - 1];

```

[↑ Back to docs](pooling_cpp_docs.md)

### `PoolingKind`

```
{
    MLAS_POOLING_KIND PoolingKind;
    size_t InputShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PoolingType`

```

template<typename PoolingType>
void
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PrepareExcludePad`

```
    {
        void PrepareExcludePad(size_t PaddingLeftWidth, size_t InputWidth, size_t KernelWidth)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `PrepareIncludePad`

```

        void PrepareIncludePad(size_t KernelSize)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `padding`

```
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then compute the number...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `parameters`

```
//
// Define the parameters to execute segments of a pooling operation on worker
// threads.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `penalty`

```
            // zero for unused trailing vector elements, so avoid any divide by zero
            // penalty by enforcing a minimum of 1.0f.
          ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `per`

```

    This module implements the pooling operation.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `perform`

```

    PoolingKind - Supplies the kind of pooling operation to perform.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `plus`

```
    // should be kept low in order to keep the divisors for average pooling to
    // be exactly representable as float. The input width plus padding ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `pointer`

```
//
// Stores pointers to the pooling kernel routines.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `pointers`

```
//
// Stores pointers to the pooling kernel routines.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `points`

```
    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
  ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `pool`

```

    pooling.cpp

```

[↑ Back to docs](pooling_cpp_docs.md)

### `pooling`

```

    pooling.cpp

```

[↑ Back to docs](pooling_cpp_docs.md)

### `process`

```

    ChannelCount - Supplies the number of channels to process.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `processed`

```
    input tensor or a vector of padding values). These are grouped in batches
    of length KernelSize that are processed by the kernel to produce a s...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `produce`

```
    input tensor or a vector of padding values). These are grouped in batches
    of length KernelSize that are processed by the kernel to produce a s...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `prototype`

```
//
// Define the prototype of the pooling kernel routine.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `provided`

```
    //
    // Use an external thread pool if one is provided.
    // TODO: change to use MlasExecuteThreaded
```

[↑ Back to docs](pooling_cpp_docs.md)

### `ptrdiff_t`

```
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBatchParallelFor(ThreadPool, static_cast<ptrdiff_t>(TotalC...
```

[↑ Back to docs](pooling_cpp_docs.md)


## R

### `Reduce`

```

    static constexpr float Reduce(float Reduction, float Value)
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Reduction`

```

    static constexpr float Reduce(float Reduction, float Value)
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionBuffer`

```

    float ReductionBuffer[MLAS_POOL_REDUCTION_BUFFER_STACK];

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionBufferRemaining`

```

        int64_t ReductionBufferRemaining = MLAS_POOL_REDUCTION_BUFFER_STACK - MLAS_POOL_REDUCTION_BUFFER_PADDING;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionInput`

```

MLAS_DECLSPEC_ALIGN(static const float MlasInitialReductionInputIndex[], sizeof(MLAS_FLOAT32X4)) = { 0.0f, 1.0f, 2.0f, 3.0f };

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionInputEnd`

```

            MLAS_FLOAT32X4 ReductionInputEndingIndex =
                MlasAddFloat32x4(ReductionInputIndex, KernelWidthBroadcast);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionInputEndingIndex`

```

            MLAS_FLOAT32X4 ReductionInputEndingIndex =
                MlasAddFloat32x4(ReductionInputIndex, KernelWidthBroadcast);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionInputIndex`

```

MLAS_DECLSPEC_ALIGN(static const float MlasInitialReductionInputIndex[], sizeof(MLAS_FLOAT32X4)) = { 0.0f, 1.0f, 2.0f, 3.0f };

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionInputStart`

```
            size_t OutputWidthRemaining = OutputWidth;
            const float* ReductionInputStart = ReductionBuffer;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionOutput`

```
            size_t InputWidthRemaining = InputWidth;
            float* ReductionOutput = &ReductionBuffer[PaddingLeftWidth];

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ReductionValue`

```

        float ReductionValue = PoolingType::Reduce(Reduction);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](pooling_cpp_docs.md)

### `range`

```
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then compute the number...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `reading`

```
//
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
```

[↑ Back to docs](pooling_cpp_docs.md)

### `reduction`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `remaining`

```
        //
        // Iterate over the remaining input buffer an element at a time.
        //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `repeated`

```
    of length KernelSize that are processed by the kernel to produce a single
    output of length Channels. These batches are then repeated OutputCou...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `representable`

```
    // should be kept low in order to keep the divisors for average pooling to
    // be exactly representable as float. The input width plus padding ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `return`

```
    {
        return std::numeric_limits<float>::lowest();
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `routine`

```
//
// Define the prototype of the pooling kernel routine.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `routines`

```
//
// Stores pointers to the pooling kernel routines.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `row`

```
            //
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elemen...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `runtime_error`

```
    if (Dimensions > 3) {
        MLAS_THROW_EX(std::runtime_error, "bad dimensions");
    }
```

[↑ Back to docs](pooling_cpp_docs.md)


## S

### `Save`

```
    //
    // Save the pooling parameters.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Size`

```
    size_t InputShape[3];
    size_t InputSize;
    size_t OutputShape[3];
```

[↑ Back to docs](pooling_cpp_docs.md)

### `StartNextOutputRow`

```

        void StartNextOutputRow(size_t InputRowsCount)
        {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Stores`

```
//
// Stores pointers to the pooling kernel routines.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `StrideDepth`

```
    const int64_t PaddingLeftWidth = WorkBlock->Padding[WidthShapeIndex];
    const int64_t StrideDepth = WorkBlock->StrideShape[DepthShapeIndex];
   ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `StrideHeight`

```
    const int64_t PaddingLeftWidth = WorkBlock->Padding[WidthShapeIndex];
    const int64_t StrideHeight = WorkBlock->StrideShape[HeightShapeIndex];
 ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `StrideShape`

```
    int64_t Padding[6];
    int64_t StrideShape[3];
};
```

[↑ Back to docs](pooling_cpp_docs.md)

### `StrideWidth`

```
    const int64_t PaddingLeftWidth = WorkBlock->Padding[WidthShapeIndex];
    const int64_t StrideWidth = WorkBlock->StrideShape[WidthShapeIndex];

```

[↑ Back to docs](pooling_cpp_docs.md)

### `Supplies`

```

    WorkBlock - Supplies the structure that contains the pooling parameters.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `segments`

```
//
// Define the parameters to execute segments of a pooling operation on worker
// threads.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `shape`

```

    InputShape - Supplies the shape of the input tensor.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `shapes`

```
    // Compute the total number of channels to process and advance the input
    // and output shapes over the batch and channel counts.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `should`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `single`

```
        //
        // Reduce the vector to a single float value.
        //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `size`

```
    MLAS_POOLING_KIND PoolingKind;
    size_t InputShape[3];
    size_t InputSize;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `size_t`

```
    MLAS_POOLING_KIND PoolingKind;
    size_t InputShape[3];
    size_t InputSize;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `sized`

```

    OutputCount - Supplies the number of channel sized output elements to
        produce.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `sizeof`

```

#define MLAS_POOL_REDUCTION_BUFFER_PADDING  ((sizeof(MLAS_FLOAT32X4) / sizeof(float)) - 1)

```

[↑ Back to docs](pooling_cpp_docs.md)

### `special`

```
// Define the number of reduction buffer elements reserved for over-reading
// an entire vector to avoid special handling at the right edge of the
// ...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `stack`

```
//
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `static`

```
{
    static constexpr float InitialValue()
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `static_cast`

```
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBatchParallelFor(ThreadPool, static_cast<ptrdiff_t>(TotalC...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `std`

```
    {
        return std::numeric_limits<float>::lowest();
    }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `store`

```
            //
            // Reduce the input across the kernel height and store in a local
            // reduction buffer.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `stride`

```

    StrideShape - Supplies the shape of the stride.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `strides`

```
    //
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for avera...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `struct`

```

struct MLAS_POOL_WORK_BLOCK
{
```

[↑ Back to docs](pooling_cpp_docs.md)

### `structure`

```

    WorkBlock - Supplies the structure that contains the pooling parameters.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `sum`

```
            //
            // Compute the per-column number of input elements used for the sum.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `supplied`

```

    The input is supplied as an indirection buffer. Every pointer in the
    indirection buffer points at a Channels length vector (either from the
```

[↑ Back to docs](pooling_cpp_docs.md)

### `support`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](pooling_cpp_docs.md)


## T

### `T8Bits`

```

template<typename T8Bits>
void
```

[↑ Back to docs](pooling_cpp_docs.md)

### `TODO`

```
    // Use an external thread pool if one is provided.
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBat...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `The`

```
    //
    // The vectorized kernels only support strides of 1 or 2. The kernel size
    // should be kept low in order to keep the divisors for avera...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `These`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `This`

```

    This module implements the pooling operation.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `ThreadPool`

```
    float* Output,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](pooling_cpp_docs.md)

### `TotalChannelCount`

```

    size_t TotalChannelCount = size_t(InputShape[0]) * size_t(InputShape[1]);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `TryBatchParallelFor`

```
    // TODO: change to use MlasExecuteThreaded
    onnxruntime::concurrency::ThreadPool::TryBatchParallelFor(ThreadPool, static_cast<ptrdiff_t>(TotalC...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `template`

```

template<typename PoolingType>
void
```

[↑ Back to docs](pooling_cpp_docs.md)

### `tensor`

```

    Input - Supplies the input tensor.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `that`

```

    WorkBlock - Supplies the structure that contains the pooling parameters.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `then`

```
            // Compute the ending input index for each column and bound the index
            // range by the padding indices, then compute the number...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `thread`

```
// Define the parameters to execute segments of a pooling operation on worker
// threads.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `threading`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `threads`

```
// Define the parameters to execute segments of a pooling operation on worker
// threads.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `time`

```
        //
        // Iterate over the input buffer a vector at a time.
        //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `times`

```
    output of length Channels. These batches are then repeated OutputCount
    times.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `total`

```
    //
    // Compute the total number of channels to process and advance the input
    // and output shapes over the batch and channel counts.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `trailing`

```
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elements, so avoid an...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `transform`

```

    KernelShape - Supplies the shape of the kernel transform.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `true`

```

    bool InputAndKernelShapeMatch = true;
    bool AllStridesAreOne = true;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `typedef`

```

typedef
void
```

[↑ Back to docs](pooling_cpp_docs.md)

### `typename`

```

template<typename PoolingType>
void
```

[↑ Back to docs](pooling_cpp_docs.md)


## U

### `UpperInputIndex`

```
                MlasMaximumFloat32x4(ReductionInputIndex, PaddingLowerBound);
            MLAS_FLOAT32X4 UpperInputIndex =
                MlasMinimum...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `Use`

```
    //
    // Use an external thread pool if one is provided.
    // TODO: change to use MlasExecuteThreaded
```

[↑ Back to docs](pooling_cpp_docs.md)

### `uint32_t`

```
#elif defined(MLAS_LSX_INTRINSICS)
        uint32_t val = 0x80808080;
        const __m128i BitFlipVector = __lsx_vreplgr2vr_w(val);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `uint8_t`

```
MLASCALL
MlasMaximumPool<uint8_t>(
    const uint8_t* const* Input,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `uint8x16_t`

```

                uint8x16_t MaximumVector0 = vdupq_n_u8(0);
                uint8x16_t MaximumVector1 = vdupq_n_u8(0);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `uint8x8_t`

```

                uint8x8_t MaximumVector0 = vdup_n_u8(0);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](pooling_cpp_docs.md)

### `unsigned`

```
        {
            KernelWidthBroadcast = MlasBroadcastFloat32x4(float(unsigned(KernelWidth)));
            PaddingLowerBound = MlasBroadcastFloat3...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `unused`

```
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elements, so avoid an...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `use`

```
            //
            // Compute the per-column number of input elements used for the sum.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `used`

```
            //
            // Compute the per-column number of input elements used for the sum.
            //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `using`

```

    This routine implements the 1D pooling operation using generic constructs.

```

[↑ Back to docs](pooling_cpp_docs.md)


## V

### `Value`

```
{
    static constexpr float InitialValue()
    {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `val`

```
    //
    // Fill the edges of the reduction buffer with the padding value.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `value`

```
    //
    // Fill the edges of the reduction buffer with the padding value.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `values`

```
    indirection buffer points at a Channels length vector (either from the
    input tensor or a vector of padding values). These are grouped in batch...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vdup_n_s8`

```

                int8x8_t MaximumVector0 = vdup_n_s8(-128);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `vdup_n_u8`

```

                uint8x8_t MaximumVector0 = vdup_n_u8(0);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `vdupq_n_s8`

```

                int8x16_t MaximumVector0 = vdupq_n_s8(-128);
                int8x16_t MaximumVector1 = vdupq_n_s8(-128);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vdupq_n_u8`

```

                uint8x16_t MaximumVector0 = vdupq_n_u8(0);
                uint8x16_t MaximumVector1 = vdupq_n_u8(0);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vec_max`

```

                MaximumVector0 = vec_max(MaximumVector0, InputVector0);
                MaximumVector1 = vec_max(MaximumVector1, InputVector1);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vec_splats`

```
        while (c >= 32) {
            auto MaximumVector0 = vec_splats(std::numeric_limits<T8Bits>::lowest());
            auto MaximumVector1 = vec_s...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vec_xl`

```
            for (size_t k = 0; k < KernelSize; k++) {
                auto InputVector0 = vec_xl(0,  &Input[k][ChannelOffset]);
                auto I...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vec_xst`

```

            vec_xst(MaximumVector0, 0, (T8Bits *) Output);
            vec_xst(MaximumVector1, 16, (T8Bits *) Output);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vector`

```
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vectorized`

```
// Define the number of elements to allocate on the stack for the reduction
// buffer in the vectorized kernels.
//
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vld1_s8`

```

                    int8x8_t InputVector0 = vld1_s8(&Input[k][ChannelOffset]);
                    MaximumVector0 = vmax_s8(MaximumVector0, InputVect...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vld1_u8`

```

                    uint8x8_t InputVector0 = vld1_u8(&Input[k][ChannelOffset]);
                    MaximumVector0 = vmax_u8(MaximumVector0, InputVec...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vld1q_s8`

```

                    int8x16_t InputVector0 = vld1q_s8(&Input[k][ChannelOffset]);
                    int8x16_t InputVector1 = vld1q_s8(&Input[k][Chan...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vld1q_u8`

```

                    uint8x16_t InputVector0 = vld1q_u8(&Input[k][ChannelOffset]);
                    uint8x16_t InputVector1 = vld1q_u8(&Input[k][Ch...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vmax_s8`

```
                    int8x8_t InputVector0 = vld1_s8(&Input[k][ChannelOffset]);
                    MaximumVector0 = vmax_s8(MaximumVector0, InputVecto...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vmax_u8`

```
                    uint8x8_t InputVector0 = vld1_u8(&Input[k][ChannelOffset]);
                    MaximumVector0 = vmax_u8(MaximumVector0, InputVect...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vmaxq_s8`

```

                    MaximumVector0 = vmaxq_s8(MaximumVector0, InputVector0);
                    MaximumVector1 = vmaxq_s8(MaximumVector1, InputVecto...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vmaxq_u8`

```

                    MaximumVector0 = vmaxq_u8(MaximumVector0, InputVector0);
                    MaximumVector1 = vmaxq_u8(MaximumVector1, InputVecto...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `void`

```
typedef
void
(MLAS_POOL_KERNEL_ROUTINE)(
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vst1_s8`

```

                vst1_s8(&Output[0], MaximumVector0);
            } else {
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vst1_u8`

```
                }
                vst1_u8(&Output[0], MaximumVector0);
            }
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vst1q_s8`

```

                vst1q_s8(&Output[0], MaximumVector0);
                vst1q_s8(&Output[16], MaximumVector1);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `vst1q_u8`

```

                vst1q_u8(&Output[0], MaximumVector0);
                vst1q_u8(&Output[16], MaximumVector1);
```

[↑ Back to docs](pooling_cpp_docs.md)


## W

### `WidthShapeIndex`

```
{
    constexpr size_t WidthShapeIndex = 0;

```

[↑ Back to docs](pooling_cpp_docs.md)

### `WorkBlock`

```
(MLAS_POOL_KERNEL_ROUTINE)(
    const MLAS_POOL_WORK_BLOCK* WorkBlock,
    size_t ChannelCount,
```

[↑ Back to docs](pooling_cpp_docs.md)

### `which`

```
    //
    // Determine which pooling kernel routine to use.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `while`

```

    while (FillReductionBuffer < FillReductionBufferEnd) {
        *FillReductionBuffer++ = PoolingType::InitialValue();
```

[↑ Back to docs](pooling_cpp_docs.md)

### `width`

```
            //
            // Reduce the input across the kernel width and store to the output
            // tensor.
```

[↑ Back to docs](pooling_cpp_docs.md)

### `with`

```
    //
    // Fill the edges of the reduction buffer with the padding value.
    //
```

[↑ Back to docs](pooling_cpp_docs.md)

### `worker`

```
//
// Define the parameters to execute segments of a pooling operation on worker
// threads.
```

[↑ Back to docs](pooling_cpp_docs.md)


## Z

### `zero`

```
            // At the end of the input row, the index range computed above may be
            // zero for unused trailing vector elements, so avoid an...
```

[↑ Back to docs](pooling_cpp_docs.md)


## _

### `__m128i`

```
#if defined(MLAS_SSE2_INTRINSICS)
        const __m128i BitFlipVector = _mm_set1_epi32(0x80808080);
        if constexpr (std::is_unsigned<T8Bits>::va...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_loadl_epi64`

```

                __m128i InputVector0 = _mm_loadl_epi64((const __m128i*)&Input[k][ChannelOffset]);

```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_loadu_si128`

```

                __m128i InputVector0 = _mm_loadu_si128((const __m128i*)&Input[k][ChannelOffset]);
                __m128i InputVector1 = _mm_loadu_si...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_max_epu8`

```

                MaximumVector0 = _mm_max_epu8(MaximumVector0, InputVector0);
                MaximumVector1 = _mm_max_epu8(MaximumVector1, InputVecto...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_set1_epi32`

```
#if defined(MLAS_SSE2_INTRINSICS)
        const __m128i BitFlipVector = _mm_set1_epi32(0x80808080);
        if constexpr (std::is_unsigned<T8Bits>::va...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_setzero_si128`

```

            __m128i MaximumVector0 = _mm_setzero_si128();
            __m128i MaximumVector1 = _mm_setzero_si128();
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_shuffle_ps`

```
#if defined(MLAS_SSE2_INTRINSICS)
                    Reduction = _mm_shuffle_ps(Reduction, Reduction, _MM_SHUFFLE(2, 0, 2, 0));
                    M...
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_storel_epi64`

```

            _mm_storel_epi64((__m128i*)&Output[0], MaximumVector0);
            Output += 8;
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_storeu_si128`

```

            _mm_storeu_si128((__m128i*)&Output[0], MaximumVector0);
            _mm_storeu_si128((__m128i*)&Output[16], MaximumVector1);
```

[↑ Back to docs](pooling_cpp_docs.md)

### `_mm_xor_si128`

```
                if constexpr (std::is_signed<T8Bits>::value) {
                    InputVector0 = _mm_xor_si128(InputVector0, BitFlipVector);
        ...
```

[↑ Back to docs](pooling_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
