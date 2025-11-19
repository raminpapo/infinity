# Keywords Index: snchwc.cpp

**Source:** `third_party/mlas/lib/snchwc.cpp`
**Total Keywords:** 500

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Accumulate`

```
        //
        // Accumulate into the output buffer if this isn't the first input
        // channel contributing to the output element or if the ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Activation`

```
    const float* Bias;
    const MLAS_ACTIVATION* Activation;
    float* Output;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ActivationKind`

```
    const MLAS_ACTIVATION* Activation;
    const MLAS_ACTIVATION_KIND ActivationKind;
    const bool ZeroMode;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ActualKernelSize`

```
    size_t InputStride,
    size_t ActualKernelSize,
    size_t KernelHeight,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Add`

```
            //
            // Add the bias buffer into the output buffer if necessary.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Adjust`

```
        //
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Advance`

```
        //
        // Advance the convolution buffer pointers to the current position
        // computed above.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `After`

```
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels are able ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `AlgorithmType`

```

template<typename AlgorithmType>
void
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Apply`

```
                //
                // Apply the convolution kernel to each row of the output batch.
                //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `able`

```
    Returns the NCHWc block size for the platform. If NCHWc support is not
    available for the platform, then returns one.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `above`

```
        // Advance the convolution buffer pointers to the current position
        // computed above.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `accumulate`

```
            // as a single line which in turn allows the kernel to use wider
            // multiply/accumulate loops. Otherwise, a strided convolutio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output tensor must be zero initialized
        first, else false if the output tensor is accumulated into. This fl...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `across`

```
        // The convolution kernels write to one or more output positions
        // across NCHWc output planes, so the stride is set to the blocked
  ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `activation`

```
            //
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `additional`

```
            //
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `adjust`

```
        // Compute the first input row and kernel height. If this output row
        // uses padding from one or more input padding rows, then adjust ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `affected`

```
    //
    // Compute the number of output elements affected by left and right padding.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `algorithm`

```
//
// Base implementation for neural network algorithms (convolution and pooling).
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `algorithms`

```
//
// Base implementation for neural network algorithms (convolution and pooling).
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `all`

```
    //
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels ar...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `allowed`

```
// Pointwise convolutions have a kernel size of one. To simplify this
// implementation, no input padding is allowed, which matches typical
// usage i...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `allows`

```
            // iteration. Unstrided convolutions can treat the input and output
            // as a single line which in turn allows the kernel to use...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `along`

```
    //
    // Extract the shape information along each dimension.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `amount`

```
        //
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `and`

```
    WorkBlock - Supplies the structure that contains the common convolution
        and pooling parameters.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `apply`

```

    Activation - Supplies the parameters for the activation to apply to the
        convolution output.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `architectures`

```
//
// Convolution and pooling kernel stubs for architectures that do not yet have
// native support.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `are`

```
void
MlasNchwcPrepareWorkBlock(
    MLAS_NCHWC_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `array`

```

    InterpolationWidth - Supplies an array of computed interpolation values of
        length OutputWidth.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `attributes`

```
    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `available`

```
    Returns the NCHWc block size for the platform. If NCHWc support is not
    available for the platform, then returns one.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `avoids`

```

    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `aware`

```
    //
    // N.B. The caller must be aware of the selection algorithm in order to
    // reorder the filter tensor in the expected format for the giv...
```

[↑ Back to docs](snchwc_cpp_docs.md)


## B

### `Base`

```
//
// Base implementation for neural network algorithms (convolution and pooling).
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BatchChannel`

```
        size_t ph = WorkIndex % OutputHeight;
        const size_t BatchChannel = WorkIndex / OutputHeight;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BatchCount`

```
    ptrdiff_t tids;
    size_t BatchCount;
    size_t InputChannels;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BatchGroup`

```
        ph = WorkIndex % OutputHeight;
        const size_t BatchGroupFilterSet = WorkIndex / OutputHeight;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BatchGroupFilterSet`

```
        ph = WorkIndex % OutputHeight;
        const size_t BatchGroupFilterSet = WorkIndex / OutputHeight;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Bias`

```
    const float* Filter;
    const float* Bias;
    const MLAS_ACTIVATION* Activation;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BlockSize`

```
MLASCALL
MlasNchwcGetBlockSize(
    void
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BlockedFilterCount`

```

            size_t BlockedFilterCount = BlockSize * FilterCount;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `BlockedOutputWidth`

```
        size_t FilterCount,
        size_t BlockedOutputWidth
        )
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `base`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `based`

```
        //
        // Setup the convolution state based on the thread index.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `batch`

```
    //
    // Extract and skip over the the batch and channel counts.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `batches`

```
            //
            // Apply the convolution kernel to batches of the input tensor.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `been`

```
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `better`

```
    // output per output line. After reshaping, the NCHWc kernels are able to
    // process multiple outputs per output line which typically performs...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `bias`

```
            //
            // Add the bias buffer into the output buffer if necessary.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `block`

```
    This module implements the single precision operations using the NCHWc
    blocking format.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `blocked`

```
        // The convolution kernels write to one or more output positions
        // across NCHWc output planes, so the stride is set to the blocked
  ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `blocking`

```
    This module implements the single precision operations using the NCHWc
    blocking format.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `blocks`

```
    //
    // Slice the convolution operation such that multiple filter blocks are
    // reused for a given set of input inside the kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `bool`

```
    size_t GroupCount;
    bool ZeroMode;
};
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `bounds`

```
        // uses padding from one or more input padding rows, then adjust the
        // kernel parameters to keep within the input bounds.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `buffer`

```
    //
    // Capture the buffer pointers from the work block.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `builds`

```
    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or ...
```

[↑ Back to docs](snchwc_cpp_docs.md)


## C

### `CanFlattenShape`

```
    size_t OutputSize = 1;
    bool CanFlattenShape = true;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Capture`

```
    //
    // Capture these values from the work block for use as local constants.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ChannelCount`

```
        size_t ic,
        size_t ChannelCount
        )
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `CompleteWork`

```

    void CompleteWork(size_t WorkThisIteration)
    {
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Compute`

```
    //
    // Compute the number of output elements affected by left and right padding.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ComputeEffectiveKernel`

```
    void
    ComputeEffectiveKernel(
        size_t ph,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ComputeFilterCount`

```

    void ComputeFilterCount(void)
    {
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ComputeKernelFlags`

```
    unsigned
    ComputeKernelFlags(
        size_t ic,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Constrain`

```
                    //
                    // Constrain the effective kernel parameters if the output row
                    // uses one or more inpu...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Context`

```
MlasNchwcThreaded(
    void* Context,
    ptrdiff_t Index
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Conv`

```
        // channel contributing to the output element or if the caller has
        // requested that the output buffer not be zero initialized (Conv/S...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ConvDepthwiseFloatKernel`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_DEPTHWISE_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvDepthwiseFloat...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ConvNchwFloatKernel`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvNchwFloatKernel;
#else
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ConvNchwcFloatKernel`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvNchwcFloatKernel;
#else
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ConvPointwiseFloatKernel`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_POINTWISE_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvPointwiseFloat...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Convolution`

```
//
// Convolution and pooling kernel stubs for architectures that do not yet have
// native support.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `cache`

```
            // flushing of intermediate results to the output tensor. Extending
            // the batch sizes causes a slowdown from processor cache ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `caller`

```
        // Accumulate into the output buffer if this isn't the first input
        // channel contributing to the output element or if the caller has
...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `can`

```
            //
            // Compute the number of output blocks that can be computed in this
            // iteration. Unstrided convolutions can tr...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `causes`

```
            //
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `channel`

```
    //
    // Extract and skip over the the batch and channel counts.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `channels`

```
// Depthwise separable convolutions are a form of grouped convolution where
// the number of input and output channels per group are one.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `check`

```
        //
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `cluster`

```
    //
    // Stores the current output line, filter cluster, and group that this thread
    // is operating on.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `common`

```

    WorkBlock - Supplies the structure that contains the common convolution
        and pooling parameters.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `compiler`

```

    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `completed`

```
        //
        // Loop until all of the work has been completed.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `computed`

```
        // Advance the convolution buffer pointers to the current position
        // computed above.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `computing`

```

    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `const`

```
{
    const float* Input;
    const float* Filter;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `constants`

```
    //
    // Capture these values from the work block for use as local constants.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `constexpr`

```
{
    static constexpr size_t HeightShapeIndex = 0;
    static constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `contains`

```

    WorkBlock - Supplies the structure that contains the common convolution
        and pooling parameters.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `context`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `contributing`

```
        // Accumulate into the output buffer if this isn't the first input
        // channel contributing to the output element or if the caller has
...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `convolution`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `convolutions`

```
//
// Pointwise convolutions have a kernel size of one. To simplify this
// implementation, no input padding is allowed, which matches typical
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `copy_n`

```
        for (size_t sh = 1; sh < ScaleHeight; sh++) {
            Output = std::copy_n(OutputBaseRow, OutputWidth * BlockSize, Output);
        }
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `count`

```
    //
    // Extract and skip over the the batch and channel counts.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `counts`

```
    //
    // Extract and skip over the the batch and channel counts.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `cpp`

```

    snchwc.cpp

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `current`

```
    //
    // Stores the current output line, filter cluster, and group that this thread
    // is operating on.
```

[↑ Back to docs](snchwc_cpp_docs.md)


## D

### `Define`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Depthwise`

```
//
// Depthwise separable convolutions are a form of grouped convolution where
// the number of input and output channels per group are one.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Detect`

```
    //
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Determine`

```
    //
    // Determine the type of convolution to perform based on the shape
    // parameters.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DilatedInputWidth`

```
        const size_t InputWidthBytes = BlockSize * InputWidth * sizeof(float);
        const size_t DilatedInputWidthBytes = BlockSize * DilationHeigh...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DilatedInputWidthBytes`

```
        const size_t InputWidthBytes = BlockSize * InputWidth * sizeof(float);
        const size_t DilatedInputWidthBytes = BlockSize * DilationHeigh...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DilationHeight`

```
    const size_t KernelSize;
    const size_t DilationHeight;
    const size_t DilationWidth;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DilationShape`

```
    size_t KernelShape[2];
    size_t DilationShape[2];
    size_t Padding[4];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DilationWidth`

```
    const size_t DilationHeight;
    const size_t DilationWidth;
    const size_t PaddingLeftY;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DilationWidthBytes`

```
        const size_t StrideWidthBytes = BlockSize * StrideWidth * sizeof(float);
        const size_t DilationWidthBytes = BlockSize * DilationWidth *...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Dimensions`

```

    Dimensions - Supplies the number of dimensions.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `DoActivation`

```
    void
    DoActivation(
        float* output,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `decltype`

```
{
    AlgorithmType((decltype(AlgorithmType::WorkBlock))Context).Execute(Index);
}
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `decreased`

```
    // process multiple outputs per output line which typically performs better,
    // despite potentially using fewer threads due to the decreased o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `define`

```

#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `defined`

```
{
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
    return GetMlasPlatform().NchwcBlockSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `depthwise`

```
//
// Implementation of the depthwise separable convolution algorithm.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `despite`

```
    // process multiple outputs per output line which typically performs better,
    // despite potentially using fewer threads due to the decreased o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `dilation`

```

    DilationShape - Supplies the shape of the dilation.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `dilations`

```
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These operatio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `dim`

```
    //
    // Extract the shape information along each dimension.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `dimension`

```
    //
    // Extract the shape information along each dimension.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `dimensions`

```

    Dimensions - Supplies the number of dimensions.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `direct`

```
//
// Implementation of the direct convolution algorithm where the input buffer is
// in NCHWc format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `division`

```
    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `doing`

```
        //
        // Invoke activation doing an inplace update.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `done`

```
        // across NCHWc output planes, so the stride is set to the blocked
        // output size instead of the output width as done in NCHW convolut...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `due`

```
    // process multiple outputs per output line which typically performs better,
    // despite potentially using fewer threads due to the decreased o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `duplicating`

```
        //
        // Scale the input tensor across the height dimension by duplicating
        // the first output line.
```

[↑ Back to docs](snchwc_cpp_docs.md)


## E

### `EffectiveKernelHeight`

```
        size_t* ih,
        size_t* EffectiveKernelHeight
        )
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Execute`

```
{
    AlgorithmType((decltype(AlgorithmType::WorkBlock))Context).Execute(Index);
}
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Extending`

```
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output tensor. Extend...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Extract`

```
    //
    // Extract and skip over the the batch and channel counts.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `each`

```
    //
    // Extract the shape information along each dimension.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `edge`

```

    Padding - Supplies the number of padding elements at the edge of the input
        tensor.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `effective`

```
                    //
                    // Constrain the effective kernel parameters if the output row
                    // uses one or more inpu...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `element`

```

    Padding - Supplies the number of padding elements at the edge of the input
        tensor.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `elements`

```

    Padding - Supplies the number of padding elements at the edge of the input
        tensor.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `else`

```
    return GetMlasPlatform().NchwcBlockSize;
#else
    return 1;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `end`

```
    return 1;
#endif
}
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `endif`

```
    return 1;
#endif
}
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `entire`

```
    //
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `equal`

```
    // are transformed from outputting [N][1] to [1][N] by flattening the
    // operation to a single line using striding equal to the original width...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `expected`

```
    // N.B. The caller must be aware of the selection algorithm in order to
    // reorder the filter tensor in the expected format for the given algo...
```

[↑ Back to docs](snchwc_cpp_docs.md)


## F

### `Filter`

```
    const float* Input;
    const float* Filter;
    const float* Bias;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `FilterCount`

```
        float* output,
        size_t FilterCount,
        size_t BlockedOutputWidth
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `FilterSet`

```

    static constexpr size_t FilterSetSize = 4;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `FilterSetCount`

```

    const size_t FilterSetCount;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `FilterSetSize`

```

    static constexpr size_t FilterSetSize = 4;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `FilterStride`

```
        size_t ph,
        size_t FilterStride,
        const float** filter,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `FilterStrideBytes`

```
        const size_t DilationWidthBytes = BlockSize * DilationWidth * sizeof(float);
        const size_t FilterStrideBytes = BlockSize * InputChannel...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Flags`

```
    unsigned
    ComputeKernelFlags(
        size_t ic,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output tensor must be zero initialized
        first, else false if the output tensor is accumulated into. This fl...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `fewer`

```
    // process multiple outputs per output line which typically performs better,
    // despite potentially using fewer threads due to the decreased o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `fields`

```
    //
    // These fields are updated as the threads step through the convolution
    // operation.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `filter`

```
        size_t FilterStride,
        const float** filter,
        size_t* ih,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `first`

```
        //
        // Accumulate into the output buffer if this isn't the first input
        // channel contributing to the output element or if the ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `flag`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `flags`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `flattening`

```
    // has strides and dilations set to one, and no padding. These operations
    // are transformed from outputting [N][1] to [1][N] by flattening th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `float`

```
{
    const float* Input;
    const float* Filter;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `flushing`

```
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output tensor. Extend...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `for`

```
    This module implements the single precision operations using the NCHWc
    blocking format.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `form`

```
    This module implements the single precision operations using the NCHWc
    blocking format.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `format`

```
    This module implements the single precision operations using the NCHWc
    blocking format.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `four`

```
    output element to input element. The fractional portion supplies the relative
    weights for the four points of the interpolation.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `fractional`

```
    The integer portion of each interpolation float supplies the mapping from
    output element to input element. The fractional portion supplies the...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `from`

```
    // has strides and dilations set to one, and no padding. These operations
    // are transformed from outputting [N][1] to [1][N] by flattening th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `fused`

```
            //
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `fusion`

```
        // requested that the output buffer not be zero initialized (Conv/Sum
        // fusion).
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)


## G

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
    return GetMlasPlatform().NchwcBlockSize;
#else
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Group`

```
    float* Output;
    size_t GroupCount;
    bool ZeroMode;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `GroupBlockCount`

```
    {
        const size_t GroupBlockCount = ((GroupCount + BlockSize - 1) / BlockSize);

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `GroupCount`

```
    float* Output;
    size_t GroupCount;
    bool ZeroMode;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `generic`

```
    //
    // Capture the generic shape parameters to the work block.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `given`

```
    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `greater`

```
        // elements. Pointwise convolution may write multiple logical rows
        // at once, so this output count may be greater than OutputWidth.
 ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `group`

```
//
// Base implementation for grouped convolution algorithms.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `grouped`

```
//
// Base implementation for grouped convolution algorithms.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `groups`

```
                //
                // Reset filter and bias if all groups have been processed.
                //
```

[↑ Back to docs](snchwc_cpp_docs.md)


## H

### `HeightShapeIndex`

```
{
    static constexpr size_t HeightShapeIndex = 0;
    static constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `has`

```
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These operatio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `have`

```
            //
            // Advance the input if the all filter sets have been processed.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `height`

```
    // despite potentially using fewer threads due to the decreased output
    // height.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)


## I

### `Implementation`

```
//
// Implementation of the direct convolution algorithm where the input buffer is
// in NCHWc format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Index`

```
{
    static constexpr size_t HeightShapeIndex = 0;
    static constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Input`

```
    size_t BatchCount;
    size_t InputChannels;
    size_t InputShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputBase`

```
    size_t KernelWidth,
    const float* InputBase,
    size_t InputWidth,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputChannelBatch`

```

            size_t InputChannelBatch;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputChannels`

```
    size_t BatchCount;
    size_t InputChannels;
    size_t InputShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputHeight`

```
    const size_t OutputChannels;
    const size_t InputHeight;
    const size_t InputWidth;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputIndex`

```
    size_t InputLimit,
    ptrdiff_t InputIndex[2],
    MLAS_FLOAT32X4 Multipliers[2]
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputIndexX`

```

        ptrdiff_t InputIndexX[2];
        MLAS_FLOAT32X4 MultipliersX[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputIndexY`

```

    ptrdiff_t InputIndexY[2];
    MLAS_FLOAT32X4 MultipliersY[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputLimit`

```
    float InterpolationValue,
    size_t InputLimit,
    ptrdiff_t InputIndex[2],
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputRowY0`

```

    const float* InputRowY0 = Input + InputIndexY[0] * InputWidth * BlockSize;
    const float* InputRowY1 = Input + InputIndexY[1] * InputWidth * Bl...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputRowY1`

```
    const float* InputRowY0 = Input + InputIndexY[0] * InputWidth * BlockSize;
    const float* InputRowY1 = Input + InputIndexY[1] * InputWidth * Blo...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputShape`

```
    size_t InputChannels;
    size_t InputShape[2];
    size_t InputSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputSize`

```
    size_t InputShape[2];
    size_t InputSize;
    size_t OutputChannels;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputStride`

```
        const size_t DilatedInputWidthBytes = BlockSize * DilationHeight * InputWidth * sizeof(float);
        const size_t InputStrideBytes = Dilated...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputStrideBytes`

```
        const size_t DilatedInputWidthBytes = BlockSize * DilationHeight * InputWidth * sizeof(float);
        const size_t InputStrideBytes = Dilated...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputValue`

```

        const size_t InputValue = size_t(InputShape[dim]);
        const size_t OutputValue = size_t(OutputShape[dim]);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputWidth`

```
    const size_t InputHeight;
    const size_t InputWidth;
    const size_t InputSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InputWidthBytes`

```
        const size_t OutputStrideBytes = BlockSize * OutputSize * sizeof(float);
        const size_t InputWidthBytes = BlockSize * InputWidth * sizeo...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InterpolationHeight`

```
    size_t OutputWidth,
    float InterpolationHeight,
    const float* InterpolationWidth,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InterpolationValue`

```
MlasNchwcExtractInterpolation(
    float InterpolationValue,
    size_t InputLimit,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `InterpolationWidth`

```
    float InterpolationHeight,
    const float* InterpolationWidth,
    const float* Input,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Invoke`

```
        //
        // Invoke activation doing an inplace update.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Iterate`

```
    //
    // Iterate over each line of the input tensor.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `image`

```
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `implement`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `implementation`

```
//
// Base implementation for neural network algorithms (convolution and pooling).
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `implements`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `index`

```
        // Extract the current batch, group, filter cluster, and output line
        // from the starting work index.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `indicate`

```

    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `information`

```
    //
    // Extract the shape information along each dimension.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `initialized`

```
        // channel contributing to the output element or if the caller has
        // requested that the output buffer not be zero initialized (Conv/S...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `inplace`

```
        //
        // Invoke activation doing an inplace update.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `input`

```

    InputShape - Supplies the shape of the input tensor.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `inside`

```
    // Slice the convolution operation such that multiple filter blocks are
    // reused for a given set of input inside the kernel.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `instead`

```
        // across NCHWc output planes, so the stride is set to the blocked
        // output size instead of the output width as done in NCHW convolut...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `int64_t`

```
    MLAS_NCHWC_WORK_BLOCK* WorkBlock,
    const int64_t* InputShape,
    const int64_t* KernelShape,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `integer`

```

    The integer portion of each interpolation float supplies the mapping from
    output element to input element. The fractional portion supplies th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `intermediate`

```
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output tensor. Extend...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `interpolation`

```

    The integer portion of each interpolation float supplies the mapping from
    output element to input element. The fractional portion supplies th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `into`

```
        //
        // Accumulate into the output buffer if this isn't the first input
        // channel contributing to the output element or if the ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `isn`

```
        //
        // Accumulate into the output buffer if this isn't the first input
        // channel contributing to the output element or if the ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `iteration`

```
        //
        // Compute the number of filter set to use for the next iteration.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)


## K

### `Kernel`

```
    size_t OutputSize;
    size_t KernelShape[2];
    size_t DilationShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `KernelFlags`

```
    unsigned
    ComputeKernelFlags(
        size_t ic,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `KernelHeight`

```
    const size_t OutputSize;
    const size_t KernelHeight;
    const size_t KernelWidth;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `KernelShape`

```
    size_t OutputSize;
    size_t KernelShape[2];
    size_t DilationShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `KernelSize`

```
    const size_t KernelWidth;
    const size_t KernelSize;
    const size_t DilationHeight;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `KernelWidth`

```
    const size_t KernelHeight;
    const size_t KernelWidth;
    const size_t KernelSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `keep`

```
        // uses padding from one or more input padding rows, then adjust the
        // kernel parameters to keep within the input bounds.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `kernel`

```
//
// Define the convolution kernel flags.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `kernels`

```
    //
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels ar...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `kind`

```

    PoolingKind - Supplies the kind of pooling operation to perform.

```

[↑ Back to docs](snchwc_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Loop`

```
        //
        // Loop until all of the work has been completed.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `left`

```
    //
    // Compute the number of output elements affected by left and right padding.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `length`

```
    InterpolationWidth - Supplies an array of computed interpolation values of
        length OutputWidth.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `library`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `line`

```
    // are transformed from outputting [N][1] to [1][N] by flattening the
    // operation to a single line using striding equal to the original width...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `linear`

```

    This routine implements the NCHWc upsample linear operation for a single row.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `lines`

```
            //
            // Compute the number of output lines to process in this iteration.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `local`

```
    //
    // Capture these values from the work block for use as local constants.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `logical`

```
        // The width of the output matrix is the number of written output
        // elements. Pointwise convolution may write multiple logical rows
 ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `loops`

```
            // as a single line which in turn allows the kernel to use wider
            // multiply/accumulate loops. Otherwise, a strided convolutio...
```

[↑ Back to docs](snchwc_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasNchwcGetBlockSize(
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_ACTIVATION`

```
    const float* Bias;
    const MLAS_ACTIVATION* Activation;
    float* Output;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_ACTIVATION_KIND`

```
    const MLAS_ACTIVATION* Activation;
    const MLAS_ACTIVATION_KIND ActivationKind;
    const bool ZeroMode;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_DEPTHWISE_FLOAT_KERNEL`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_DEPTHWISE_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvDepthwiseFloat...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_FLOAT_KERNEL`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvNchwcFloatKernel;
#else
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT`

```

#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION`

```
#define MLAS_CONV_KERNEL_FLAG_ACCUMULATE_OUTPUT     0x00000001
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
#define MLAS_CONV_KERNEL...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION`

```
#define MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       0x00000004
#define MLAS_CONV_KERNEL_FLAG_OTHER_ACTIVATION      0x00000008

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION`

```
#define MLAS_CONV_KERNEL_FLAG_BIAS_ADDITION         0x00000002
#define MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION       0x00000004
#define MLAS_CONV_KERNEL...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_CONV_POINTWISE_FLOAT_KERNEL`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_CONV_POINTWISE_FLOAT_KERNEL* Kernel = GetMlasPlatform().ConvPointwiseFloat...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

                MLAS_FLOAT32X4 v0 = MlasLoadFloat32x4(Input);
                MLAS_FLOAT32X4 v1 = MlasLoadFloat32x4(Input + 4);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_CONV_ALGORITHM`

```

struct MLAS_NCHWC_CONV_ALGORITHM : MLAS_NCHWC_NN_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_CONV_DEPTHWISE_ALGORITHM`

```

struct MLAS_NCHWC_CONV_DEPTHWISE_ALGORITHM : MLAS_NCHWC_CONV_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_CONV_NCHWC_ALGORITHM`

```

struct MLAS_NCHWC_CONV_NCHWC_ALGORITHM : MLAS_NCHWC_GROUPED_CONV_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_CONV_NCHW_ALGORITHM`

```

struct MLAS_NCHWC_CONV_NCHW_ALGORITHM : MLAS_NCHWC_GROUPED_CONV_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_CONV_POINTWISE_ALGORITHM`

```

struct MLAS_NCHWC_CONV_POINTWISE_ALGORITHM : MLAS_NCHWC_GROUPED_CONV_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_CONV_WORK_BLOCK`

```

struct MLAS_NCHWC_CONV_WORK_BLOCK : MLAS_NCHWC_WORK_BLOCK
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_GROUPED_CONV_ALGORITHM`

```

struct MLAS_NCHWC_GROUPED_CONV_ALGORITHM : MLAS_NCHWC_CONV_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_NN_ALGORITHM`

```

struct MLAS_NCHWC_NN_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_POOL_ALGORITHM`

```

struct MLAS_NCHWC_POOL_ALGORITHM : MLAS_NCHWC_NN_ALGORITHM
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_POOL_WORK_BLOCK`

```

struct MLAS_NCHWC_POOL_WORK_BLOCK : MLAS_NCHWC_WORK_BLOCK
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_NCHWC_WORK_BLOCK`

```

struct MLAS_NCHWC_WORK_BLOCK
{
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_POOLING_KIND`

```
    float* Output;
    MLAS_POOLING_KIND PoolingKind;
};
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_POOL_FLOAT_KERNEL`

```
#if !defined(MLAS_TARGET_AMD64) && !defined(MLAS_TARGET_LARCH64)
    static MLAS_POOL_FLOAT_KERNEL* const PoolKernels[];
#endif
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```
{
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
    return GetMlasPlatform().NchwcBlockSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_TARGET_LARCH64`

```
{
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
    return GetMlasPlatform().NchwcBlockSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_THREADED_ROUTINE`

```

    MLAS_THREADED_ROUTINE* ThreadedRoutine;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    bool ZeroMode,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(Input);
    MLAS_UNREFERENCED_PARAMETER(Filter);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MaximumInputChannelBatch`

```

                constexpr size_t MaximumInputChannelBatch = 128;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasActivation`

```

        MlasActivation(Activation, output, nullptr, FilterCount,
            BlockedOutputWidth, BlockSize * OutputSize);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasAddFloat32x4`

```

            MLAS_FLOAT32X4 Reduction0 = MlasAddFloat32x4(v00, v01);
            MLAS_FLOAT32X4 Reduction1 = MlasAddFloat32x4(v10, v11);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```

    Multipliers[0] = MlasBroadcastFloat32x4(ScalarMultiplier0);
    Multipliers[1] = MlasBroadcastFloat32x4(ScalarMultiplier1);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasConvDepthwiseFloatKernel`

```
#else
        MLAS_CONV_DEPTHWISE_FLOAT_KERNEL* Kernel = MlasConvDepthwiseFloatKernel;
#endif
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasConvNchwFloatKernel`

```
#else
        MLAS_CONV_FLOAT_KERNEL* Kernel = MlasConvNchwFloatKernel;
#endif
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasConvNchwcFloatKernel`

```
#else
        MLAS_CONV_FLOAT_KERNEL* Kernel = MlasConvNchwcFloatKernel;
#endif
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasConvPointwiseFloatKernel`

```
#else
        MLAS_CONV_POINTWISE_FLOAT_KERNEL* Kernel = MlasConvPointwiseFloatKernel;
#endif
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasExecuteThreaded`

```

    MlasExecuteThreaded(ThreadedRoutine, &WorkBlock, WorkBlock.tids, ThreadPool);
}
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    WorkBlock.tids = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasIdentityActivation`

```
                KernelFlags |= MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION;
            } else if (ActivationKind != MlasIdentityActivation) {
             ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasLoadFloat32x4`

```

                MLAS_FLOAT32X4 v0 = MlasLoadFloat32x4(Input);
                MLAS_FLOAT32X4 v1 = MlasLoadFloat32x4(Input + 4);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```

        MLAS_FLOAT32X4 MultiplierY0X0 = MlasMultiplyFloat32x4(MultipliersY[0], MultipliersX[0]);
        MLAS_FLOAT32X4 MultiplierY0X1 = MlasMultiply...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcConv`

```
MLASCALL
MlasNchwcConv(
    const int64_t* InputShape,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcExtractInterpolation`

```
void
MlasNchwcExtractInterpolation(
    float InterpolationValue,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcGetBlockSize`

```
MLASCALL
MlasNchwcGetBlockSize(
    void
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcPool`

```
MLASCALL
MlasNchwcPool(
    MLAS_POOLING_KIND PoolingKind,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcPrepareWorkBlock`

```
void
MlasNchwcPrepareWorkBlock(
    MLAS_NCHWC_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcThreaded`

```
void
MlasNchwcThreaded(
    void* Context,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcUpsampleLinear`

```
MLASCALL
MlasNchwcUpsampleLinear(
    size_t InputHeight,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasNchwcUpsampleNearest`

```
MLASCALL
MlasNchwcUpsampleNearest(
    const int64_t* InputShape,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasPartitionWork`

```

        MlasPartitionWork(Index, WorkBlock->tids, TotalWork, &WorkIndex, &WorkRemaining);

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasPoolAverageExcludePadFloatKernel`

```
    MlasPoolMaximumFloatKernel,
    MlasPoolAverageExcludePadFloatKernel,
    MlasPoolAverageIncludePadFloatKernel,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasPoolAverageIncludePadFloatKernel`

```
    MlasPoolAverageExcludePadFloatKernel,
    MlasPoolAverageIncludePadFloatKernel,
};
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasPoolMaximumFloatKernel`

```
{
    MlasPoolMaximumFloatKernel,
    MlasPoolAverageExcludePadFloatKernel,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasReluActivation`

```

            if (ActivationKind == MlasReluActivation) {
                KernelFlags |= MLAS_CONV_KERNEL_FLAG_RELU_ACTIVATION;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MlasStoreFloat32x4`

```

                    MlasStoreFloat32x4(Output, v0);
                    MlasStoreFloat32x4(Output + 4, v1);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MultiplierY0X0`

```

        MLAS_FLOAT32X4 MultiplierY0X0 = MlasMultiplyFloat32x4(MultipliersY[0], MultipliersX[0]);
        MLAS_FLOAT32X4 MultiplierY0X1 = MlasMultiply...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MultiplierY0X1`

```
        MLAS_FLOAT32X4 MultiplierY0X0 = MlasMultiplyFloat32x4(MultipliersY[0], MultipliersX[0]);
        MLAS_FLOAT32X4 MultiplierY0X1 = MlasMultiplyF...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MultiplierY1X0`

```
        MLAS_FLOAT32X4 MultiplierY0X1 = MlasMultiplyFloat32x4(MultipliersY[0], MultipliersX[1]);
        MLAS_FLOAT32X4 MultiplierY1X0 = MlasMultiplyF...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MultiplierY1X1`

```
        MLAS_FLOAT32X4 MultiplierY1X0 = MlasMultiplyFloat32x4(MultipliersY[1], MultipliersX[0]);
        MLAS_FLOAT32X4 MultiplierY1X1 = MlasMultiplyF...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Multipliers`

```
    ptrdiff_t InputIndex[2],
    MLAS_FLOAT32X4 Multipliers[2]
    )
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MultipliersX`

```
        ptrdiff_t InputIndexX[2];
        MLAS_FLOAT32X4 MultipliersX[2];

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `MultipliersY`

```
    ptrdiff_t InputIndexY[2];
    MLAS_FLOAT32X4 MultipliersY[2];

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `mapping`

```

    The integer portion of each interpolation float supplies the mapping from
    output element to input element. The fractional portion supplies th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `matches`

```
// Pointwise convolutions have a kernel size of one. To simplify this
// implementation, no input padding is allowed, which matches typical
// usage i...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `math`

```
    warnings in optimized builds when using this value in division or modulus
    math.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `matrix`

```
        //
        // The width of the output matrix is the number of written output
        // elements. Pointwise convolution may write multiple log...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `may`

```
        // The width of the output matrix is the number of written output
        // elements. Pointwise convolution may write multiple logical rows
 ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `min`

```
    {
        FilterCount = std::min(FilterSetSize, (OutputChannels / BlockSize) - FilterSet * FilterSetSize);
    }
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `models`

```
// implementation, no input padding is allowed, which matches typical
// usage in models.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `module`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `modulus`

```
    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `more`

```
        // Compute the first input row and kernel height. If this output row
        // uses padding from one or more input padding rows, then adjust ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `multiple`

```
    // output per output line. After reshaping, the NCHWc kernels are able to
    // process multiple outputs per output line which typically performs...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `multiply`

```
            // as a single line which in turn allows the kernel to use wider
            // multiply/accumulate loops. Otherwise, a strided convolutio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output tensor must be zero initialized
        first, else false if the output tensor is accumulated into. This f...
```

[↑ Back to docs](snchwc_cpp_docs.md)


## N

### `NCHW`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `NCHWc`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `NCWHc`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `NchwcBlockSize`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
    return GetMlasPlatform().NchwcBlockSize;
#else
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `native`

```
// Convolution and pooling kernel stubs for architectures that do not yet have
// native support.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `nearest`

```

    This routine implements the NCHWc upsample nearest operation.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `necessary`

```
            //
            // Add the bias buffer into the output buffer if necessary.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `network`

```
//
// Base implementation for neural network algorithms (convolution and pooling).
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `neural`

```
//
// Base implementation for neural network algorithms (convolution and pooling).
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `next`

```
        //
        // Compute the number of filter set to use for the next iteration.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `non`

```
                    //
                    // Test for fused non-ReLU activation.
                    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `not`

```

    Returns the NCHWc block size for the platform. If NCHWc support is not
    available for the platform, then returns one.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `nullptr`

```

        if (KernelShape != nullptr) {
            WorkBlock->KernelShape[dim] = size_t(KernelShape[dim]);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `number`

```

    Padding - Supplies the number of padding elements at the edge of the input
        tensor.
```

[↑ Back to docs](snchwc_cpp_docs.md)


## O

### `Optionally`

```

    Bias - Optionally supplies the bias vector.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Otherwise`

```
            // as a single line which in turn allows the kernel to use wider
            // multiply/accumulate loops. Otherwise, a strided convolutio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Output`

```
    size_t InputSize;
    size_t OutputChannels;
    size_t OutputShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputBaseRow`

```

        float* OutputBaseRow = Output;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputChannels`

```
    size_t InputSize;
    size_t OutputChannels;
    size_t OutputShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCount`

```
    size_t StrideShape[2];
    size_t OutputCountLeftPad[2];
    size_t OutputCount[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountLeftPad`

```
    size_t StrideShape[2];
    size_t OutputCountLeftPad[2];
    size_t OutputCount[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountLeftPadX`

```
    const size_t OutputCountY;
    const size_t OutputCountLeftPadX;
    const size_t OutputCountX;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountLeftPadY`

```
    const size_t StrideWidth;
    const size_t OutputCountLeftPadY;
    const size_t OutputCountY;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountRightPad`

```
    size_t OutputCount[2];
    size_t OutputCountRightPad[2];
};
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountRightPadX`

```
    const size_t OutputCountX;
    const size_t OutputCountRightPadX;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountWithLeftPad`

```

        size_t OutputCountWithLeftPad;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountX`

```
    const size_t OutputCountLeftPadX;
    const size_t OutputCountX;
    const size_t OutputCountRightPadX;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputCountY`

```
    const size_t OutputCountLeftPadY;
    const size_t OutputCountY;
    const size_t OutputCountLeftPadX;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputHeight`

```
    const size_t InputSize;
    const size_t OutputHeight;
    const size_t OutputWidth;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputShape`

```
    size_t OutputChannels;
    size_t OutputShape[2];
    size_t OutputSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputSize`

```
    size_t OutputShape[2];
    size_t OutputSize;
    size_t KernelShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputStride`

```
        const size_t FilterStrideBytes = BlockSize * InputChannels * KernelSize * sizeof(float);
        const size_t OutputStrideBytes = BlockSize * ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputStrideBytes`

```
        const size_t FilterStrideBytes = BlockSize * InputChannels * KernelSize * sizeof(float);
        const size_t OutputStrideBytes = BlockSize * ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputThisIteration`

```

            const size_t OutputThisIteration = WorkThisIteration * OutputWidth;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputValue`

```
        const size_t InputValue = size_t(InputShape[dim]);
        const size_t OutputValue = size_t(OutputShape[dim]);

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `OutputWidth`

```
    const size_t OutputHeight;
    const size_t OutputWidth;
    const size_t OutputSize;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `object`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `once`

```
        // elements. Pointwise convolution may write multiple logical rows
        // at once, so this output count may be greater than OutputWidth.
 ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `operating`

```
    // Stores the current output line, filter cluster, and group that this thread
    // is operating on.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `operation`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `operations`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `optimized`

```
    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `order`

```
    //
    // N.B. The caller must be aware of the selection algorithm in order to
    // reorder the filter tensor in the expected format for the giv...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `organized`

```
            //
            // Walk over each input image organized as a set of NCHWc blocks.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `original`

```
    // are transformed from outputting [N][1] to [1][N] by flattening the
    // operation to a single line using striding equal to the original width...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `originally`

```
    //
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels ar...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `other`

```
            //
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `output`

```

    OutputShape - Supplies the shape of the output tensor.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `outputs`

```
    // output per output line. After reshaping, the NCHWc kernels are able to
    // process multiple outputs per output line which typically performs...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `outputting`

```
    // has strides and dilations set to one, and no padding. These operations
    // are transformed from outputting [N][1] to [1][N] by flattening th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `outside`

```
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `over`

```
    //
    // Extract and skip over the the batch and channel counts.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)


## P

### `Padding`

```
    size_t DilationShape[2];
    size_t Padding[4];
    size_t StrideShape[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PaddingLeftValue`

```
        const size_t StrideValue = WorkBlock->StrideShape[dim];
        const size_t PaddingLeftValue = WorkBlock->Padding[dim];
        const size_t ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PaddingLeftX`

```
    const size_t PaddingLeftY;
    const size_t PaddingLeftX;
    const size_t StrideHeight;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PaddingLeftY`

```
    const size_t DilationWidth;
    const size_t PaddingLeftY;
    const size_t PaddingLeftX;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Pointwise`

```
        // The width of the output matrix is the number of written output
        // elements. Pointwise convolution may write multiple logical rows
 ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PoolFloatKernel`

```
#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        MLAS_POOL_FLOAT_KERNEL* Kernel = GetMlasPlatform().PoolFloatKernel[WorkBlock->P...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PoolKernels`

```
#if !defined(MLAS_TARGET_AMD64) && !defined(MLAS_TARGET_LARCH64)
    static MLAS_POOL_FLOAT_KERNEL* const PoolKernels[];
#endif
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PoolingKind`

```
    float* Output;
    MLAS_POOLING_KIND PoolingKind;
};
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `PrepareWork`

```
void
MlasNchwcPrepareWorkBlock(
    MLAS_NCHWC_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `padding`

```

    Padding - Supplies the number of padding elements at the edge of the input
        tensor.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `parameters`

```
    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `per`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `perform`

```
    // output per output line. After reshaping, the NCHWc kernels are able to
    // process multiple outputs per output line which typically performs...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `performs`

```
    // output per output line. After reshaping, the NCHWc kernels are able to
    // process multiple outputs per output line which typically performs...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `planes`

```
        // The convolution kernels write to one or more output positions
        // across NCHWc output planes, so the stride is set to the blocked
  ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `platform`

```

    This routine returns the NCHWc block size for the platform.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `pointers`

```
    //
    // Capture the buffer pointers from the work block.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `points`

```
    output element to input element. The fractional portion supplies the relative
    weights for the four points of the interpolation.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `pointwise`

```
//
// Implementation of the pointwise convolution algorithm.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `pool`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `pooling`

```
//
// Define the base thread context for NCWHc convolution or pooling operations.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `portion`

```

    The integer portion of each interpolation float supplies the mapping from
    output element to input element. The fractional portion supplies th...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `position`

```
        //
        // The convolution kernels write to one or more output positions
        // across NCHWc output planes, so the stride is set to the...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `positions`

```
        //
        // The convolution kernels write to one or more output positions
        // across NCHWc output planes, so the stride is set to the...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `potentially`

```
    // process multiple outputs per output line which typically performs better,
    // despite potentially using fewer threads due to the decreased o...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `precision`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `prepares`

```

    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `process`

```
    //
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels ar...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `processed`

```
            //
            // Advance the input if the all filter sets have been processed.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `processor`

```
            // flushing of intermediate results to the output tensor. Extending
            // the batch sizes causes a slowdown from processor cache ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ptrdiff_t`

```
{
    ptrdiff_t tids;
    size_t BatchCount;
```

[↑ Back to docs](snchwc_cpp_docs.md)


## R

### `ReLU`

```
            //
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Reduction`

```

            MLAS_FLOAT32X4 Reduction0 = MlasAddFloat32x4(v00, v01);
            MLAS_FLOAT32X4 Reduction1 = MlasAddFloat32x4(v10, v11);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Reduction0`

```

            MLAS_FLOAT32X4 Reduction0 = MlasAddFloat32x4(v00, v01);
            MLAS_FLOAT32X4 Reduction1 = MlasAddFloat32x4(v10, v11);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Reduction1`

```
            MLAS_FLOAT32X4 Reduction0 = MlasAddFloat32x4(v00, v01);
            MLAS_FLOAT32X4 Reduction1 = MlasAddFloat32x4(v10, v11);

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Reset`

```
                //
                // Reset filter and bias if all groups have been processed.
                //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Returns`

```

    Returns the NCHWc block size for the platform. If NCHWc support is not
    available for the platform, then returns one.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `reached`

```
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `relative`

```
    The integer portion of each interpolation float supplies the mapping from
    output element to input element. The fractional portion supplies the...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `remaining`

```
        //
        // Adjust the amount of work remaining and check if the end of an output
        // image has been reached.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `reorder`

```
    // N.B. The caller must be aware of the selection algorithm in order to
    // reorder the filter tensor in the expected format for the given algo...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `requested`

```
        // channel contributing to the output element or if the caller has
        // requested that the output buffer not be zero initialized (Conv/S...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `required`

```
    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `reshaping`

```
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels are able ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `results`

```
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output tensor. Extend...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `return`

```

    This routine returns the NCHWc block size for the platform.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `returns`

```

    This routine returns the NCHWc block size for the platform.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `reused`

```
    // Slice the convolution operation such that multiple filter blocks are
    // reused for a given set of input inside the kernel.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `routine`

```

    This routine returns the NCHWc block size for the platform.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `row`

```
        //
        // Compute the first input row and kernel height. If this output row
        // uses padding from one or more input padding rows, t...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `rows`

```
        // Compute the first input row and kernel height. If this output row
        // uses padding from one or more input padding rows, then adjust ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `run`

```
            //
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)


## S

### `ScalarMultiplier0`

```

    float ScalarMultiplier0 = InterpolationValue - float(InputIndex[0]);
    float ScalarMultiplier1 = 1.0f - ScalarMultiplier0;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ScalarMultiplier1`

```
    float ScalarMultiplier0 = InterpolationValue - float(InputIndex[0]);
    float ScalarMultiplier1 = 1.0f - ScalarMultiplier0;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Scale`

```
    const int64_t* InputShape,
    const int64_t* Scales,
    const float* Input,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ScaleHeight`

```

    const size_t ScaleHeight = size_t(Scales[0]);
    const size_t ScaleWidth = size_t(Scales[1]);
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ScaleWidth`

```
    const size_t ScaleHeight = size_t(Scales[0]);
    const size_t ScaleWidth = size_t(Scales[1]);

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Scales`

```
    const int64_t* InputShape,
    const int64_t* Scales,
    const float* Input,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Schedule`

```
    //
    // Schedule the operation across a set of worker threads.
    //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Setup`

```
        //
        // Setup the convolution state based on the thread index.
        //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Shrinking`

```
            //
            // Shrinking the batch size causes a slowdown from additional
            // flushing of intermediate results to the output...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Slice`

```
    //
    // Slice the convolution operation such that multiple filter blocks are
    // reused for a given set of input inside the kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `SpanValue`

```

        const size_t SpanValue =
            WorkBlock->DilationShape[dim] * (WorkBlock->KernelShape[dim] - 1) + 1;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Stores`

```
    //
    // Stores the current output line, filter cluster, and group that this thread
    // is operating on.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `StrideHeight`

```
    const size_t PaddingLeftX;
    const size_t StrideHeight;
    const size_t StrideWidth;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `StrideShape`

```
    size_t Padding[4];
    size_t StrideShape[2];
    size_t OutputCountLeftPad[2];
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `StrideValue`

```
            WorkBlock->DilationShape[dim] * (WorkBlock->KernelShape[dim] - 1) + 1;
        const size_t StrideValue = WorkBlock->StrideShape[dim];
   ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `StrideWidth`

```
    const size_t StrideHeight;
    const size_t StrideWidth;
    const size_t OutputCountLeftPadY;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `StrideWidthBytes`

```

        const size_t StrideWidthBytes = BlockSize * StrideWidth * sizeof(float);
        const size_t DilationWidthBytes = BlockSize * DilationWidth ...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Sum`

```
        // channel contributing to the output element or if the caller has
        // requested that the output buffer not be zero initialized (Conv/S...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Supplies`

```

    WorkBlock - Supplies the structure that contains the common convolution
        and pooling parameters.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `scaling`

```

    Scales - Supplies the shape of the spatial scaling.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `selection`

```
    //
    // N.B. The caller must be aware of the selection algorithm in order to
    // reorder the filter tensor in the expected format for the giv...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `separable`

```
//
// Implementation of the depthwise separable convolution algorithm.
//
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `set`

```
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These operatio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `sets`

```
            //
            // Advance the input if the all filter sets have been processed.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `shape`

```
    This routine prepares for a convolution or pooling operation by computing
    required parameters given the shape attributes.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `should`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `simplify`

```
//
// Pointwise convolutions have a kernel size of one. To simplify this
// implementation, no input padding is allowed, which matches typical
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `single`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `size`

```
    ptrdiff_t tids;
    size_t BatchCount;
    size_t InputChannels;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `size_t`

```
    ptrdiff_t tids;
    size_t BatchCount;
    size_t InputChannels;
```

[↑ Back to docs](snchwc_cpp_docs.md)


## T

### `Test`

```
            //
            // Test for fused ReLU activation or other types of activation run
            // outside of the convolution kernel.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `The`

```
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These operatio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `These`

```
    // Detect operations where the kernel is using the entire input width,
    // has strides and dilations set to one, and no padding. These operatio...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `This`

```

    This module implements the single precision operations using the NCHWc
    blocking format.
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ThreadPool`

```
    bool ZeroMode,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `ThreadedRoutine`

```

    MLAS_THREADED_ROUTINE* ThreadedRoutine;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `TotalInputHeight`

```

    const size_t TotalInputHeight = BatchCount * ChannelCount * InputHeight;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `TotalWork`

```
    {
        const size_t TotalWork = BatchCount * GroupCount * FilterSetCount * OutputHeight;

```

[↑ Back to docs](snchwc_cpp_docs.md)


## U

### `Unstrided`

```
            // Compute the number of output blocks that can be computed in this
            // iteration. Unstrided convolutions can treat the input a...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `Using`

```

    N.B. Using the value one as the flag to indicate no support avoids compiler
    warnings in optimized builds when using this value in division or...
```

[↑ Back to docs](snchwc_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](snchwc_cpp_docs.md)


## W

### `Walk`

```
            //
            // Walk over each input image organized as a set of NCHWc blocks.
            //
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `WidthShapeIndex`

```
    static constexpr size_t HeightShapeIndex = 0;
    static constexpr size_t WidthShapeIndex = 1;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `With`

```
    //
    // With the originally shape, the NCHWc kernels would process a single
    // output per output line. After reshaping, the NCHWc kernels ar...
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `WorkBlock`

```
void
MlasNchwcPrepareWorkBlock(
    MLAS_NCHWC_WORK_BLOCK* WorkBlock,
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `WorkIndex`

```

        size_t WorkIndex;

```

[↑ Back to docs](snchwc_cpp_docs.md)

### `WorkRemaining`

```
    size_t Group;
    size_t WorkRemaining;
    size_t FilterCount;
```

[↑ Back to docs](snchwc_cpp_docs.md)

### `WorkThisIteration`

```

    void CompleteWork(size_t WorkThisIteration)
    {
```

[↑ Back to docs](snchwc_cpp_docs.md)


## Z

### `ZeroMode`

```
    size_t GroupCount;
    bool ZeroMode;
};
```

[↑ Back to docs](snchwc_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
