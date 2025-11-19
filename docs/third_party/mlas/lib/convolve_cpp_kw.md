# Keywords Index: convolve.cpp

**Source:** `third_party/mlas/lib/convolve.cpp`
**Total Keywords:** 427

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Activation`

```

        MlasActivation(Parameters->Activation, SegmentOutput, Bias, FilterCount,
            CountN, OutputSize);
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Advance`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Algorithm`

```

    const MLAS_CONV_ALGORITHM Algorithm = Parameters->Algorithm;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `AllDilationsAreOne`

```
    bool AllStridesAreOne = true;
    bool AllDilationsAreOne = true;
    bool AllPaddingIsZero = true;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `AllPaddingIsZero`

```
    bool AllDilationsAreOne = true;
    bool AllPaddingIsZero = true;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `AllStridesAreOne`

```

    bool AllStridesAreOne = true;
    bool AllDilationsAreOne = true;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Apply`

```
        //
        // Apply the activation with optional bias.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Attempt`

```
                    //
                    // Attempt to launch the convolution across multiple threads or fall
                    // back to a singl...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `across`

```

    This routine attempts to launch a convolution operation across multiple
    threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `activation`

```
        //
        // Apply the activation with optional bias.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `advance`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `all`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `allocate`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `allocated`

```
    //
    // Iterate over the batch and groups allocated to this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `along`

```
    //
    // Step through each slice of the input tensor along the N dimension.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `already`

```
    all of the convolution patches at once, when the underyling GEMM
    implementation will already break up the operation into panels. Multiple
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `also`

```
    implementation will already break up the operation into panels. Multiple
    threads can also be used to process different portions of the image.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `and`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `apply`

```

    Activation - Supplies the parameters for the activation to apply to the
        convolution output.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `appropriate`

```
    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `are`

```
    WorkingBuffer - Supplies a working buffer sized to the number of elements
        returned by MlasConvPrepare.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `arithmetic`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](convolve_cpp_docs.md)

### `attempts`

```

    This routine attempts to launch a convolution operation across multiple
    threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `avoids`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)


## B

### `BatchCount`

```
    const size_t GroupCount = Parameters->GroupCount;
    const size_t BatchGroupCount = Parameters->BatchCount * GroupCount;
    const float Beta = P...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `BatchGroupCount`

```
    const size_t GroupCount = Parameters->GroupCount;
    const size_t BatchGroupCount = Parameters->BatchCount * GroupCount;
    const float Beta = P...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `BatchGroupEnd`

```

    size_t BatchGroupEnd = BatchGroupStart + BatchGroupRemaining;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `BatchGroupRemaining`

```
    size_t BatchGroupStart;
    size_t BatchGroupRemaining;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `BatchGroupStart`

```

    size_t BatchGroupStart;
    size_t BatchGroupRemaining;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Beta`

```
        size_t CountK;
        float beta = Parameters->Beta;
        float* SegmentOutput = Output + SegmentStartN + n;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Bias`

```
    const float* Filter;
    const float* Bias;
    float* WorkingBuffer;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Buffer`

```
    const float* Bias;
    float* WorkingBuffer;
    float* Output;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `back`

```
            //
            // Check if the input is in the top/bottom or front/back padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `base`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `batch`

```
    //
    // Iterate over the batch and groups allocated to this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `batches`

```
    //
    // Schedule batches of GEMMs across multiple threads.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `begin`

```

    k - Supplies the K to begin sampling the convolution patches.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `beta`

```
        size_t CountK;
        float beta = Parameters->Beta;
        float* SegmentOutput = Output + SegmentStartN + n;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `between`

```

    Dimensions - Supplies the number of dimensions (must be between 1 and 3).

```

[↑ Back to docs](convolve_cpp_docs.md)

### `bias`

```

    Bias - Optionally supplies the bias vector.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `block`

```
    //
    // Initialize the common fields of the work block.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `bool`

```
inline
bool
MlasConvTryMultithread(
```

[↑ Back to docs](convolve_cpp_docs.md)

### `bottom`

```
            //
            // Check if the input is in the top/bottom padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `break`

```
    all of the convolution patches at once, when the underyling GEMM
    implementation will already break up the operation into panels. Multiple
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `buffer`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `buffers`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)


## C

### `CblasNoTrans`

```

            MlasSgemmOperation(CblasNoTrans, CblasNoTrans, FilterCount, CountN,
                CountK, 1.0f, Filter + k, K, ColumnBuffer, CountN, be...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `CblasTrans`

```
                Parameters->Algorithm = MlasConvAlgorithmGemmDirect;
                Parameters->u.GemmDirect.TransB = CblasTrans;
                Par...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Chance`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Check`

```
            //
            // Check if the input is in the top/bottom padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `ColumnBuffer`

```
    const float* Input,
    float* ColumnBuffer,
    size_t k,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Complexity`

```
        ptrdiff_t TargetThreadCount;
        double Complexity = double(FilterCount) * double(OutputSize) * double(K);

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Compute`

```
    //
    // Compute the strides to step through slices of the local segment.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Context`

```
MlasConvOperationThreaded(
    void* Context,
    ptrdiff_t Index
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `CountCopyX`

```

                        size_t CountCopyX = InputWidth - InputX;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `CountK`

```
    size_t k,
    size_t CountK,
    size_t n,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `CountN`

```
        size_t StartN;
        size_t CountN;
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `CountX`

```

    size_t OutputCountX = OutputWidth - nx;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `CountY`

```
    size_t OutputCountX = OutputWidth - nx;
    size_t OutputCountY = OutputHeight - ny;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Currently`

```
        // Scalar direct conv for depthwise convolution.
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
        // T...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `can`

```
    implementation will already break up the operation into panels. Multiple
    threads can also be used to process different portions of the image.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `case`

```

                case MlasConvAlgorithmGemmDirect:
                {
```

[↑ Back to docs](convolve_cpp_docs.md)

### `channel`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `channels`

```

    InputChannels - Supplies the number of input channels per group.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `column`

```
                        //
                        // Copy input elements to the column buffer.
                        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `common`

```
    //
    // Initialize the common fields of the work block.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `complete`

```
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `completed`

```

    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `complexity`

```
        //
        // Compute the number of target threads given the complexity of the
        // convolution operation. Small requests should run usi...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `computed`

```

    Parameters - Supplies the structure that stores the provided and computed
        parameters for the convolution operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `computing`

```

    This routine prepares for a convolution operation by computing required
    parameters including the required working buffer size for intermediat...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `const`

```
struct MLAS_CONV_WORK_BLOCK {
    const MLAS_CONV_PARAMETERS* Parameters;
    const float* Input;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `constexpr`

```
{
    constexpr size_t HeightShapeIndex = 0;
    constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `contains`

```

    Parameters - Supplies the structure that contains the convolution
        parameters.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `context`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `conv`

```

    convolve.cpp

```

[↑ Back to docs](convolve_cpp_docs.md)

### `converts`

```

    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `convolution`

```

    This module implements the convolution operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `convolutions`

```
    //
    // Promote 1D convolutions to 2D convolutions.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `convolve`

```

    convolve.cpp

```

[↑ Back to docs](convolve_cpp_docs.md)

### `could`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](convolve_cpp_docs.md)

### `count`

```

    CountK - Supplies the count of K to sample for the convolution patches.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `cpp`

```

    convolve.cpp

```

[↑ Back to docs](convolve_cpp_docs.md)

### `current`

```

    Index - Supplies the current index of the threaded operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `currently`

```
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length for the zeros are input image wide + 2 currently.
...
```

[↑ Back to docs](convolve_cpp_docs.md)


## D

### `Define`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `DepthShapeIndex`

```
{
    constexpr size_t DepthShapeIndex = 0;
    constexpr size_t HeightShapeIndex = 1;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Detect`

```
        //
        // Detect a pointwise convolution.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `DilationDepth`

```

    const size_t DilationDepth = Parameters->DilationShape[DepthShapeIndex];
    const size_t DilationHeight = Parameters->DilationShape[HeightShapeI...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `DilationHeight`

```

    const size_t DilationHeight = Parameters->DilationShape[HeightShapeIndex];
    const size_t DilationWidth = Parameters->DilationShape[WidthShapeI...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `DilationShape`

```

    const size_t DilationHeight = Parameters->DilationShape[HeightShapeIndex];
    const size_t DilationWidth = Parameters->DilationShape[WidthShapeI...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `DilationWidth`

```
    const size_t DilationHeight = Parameters->DilationShape[HeightShapeIndex];
    const size_t DilationWidth = Parameters->DilationShape[WidthShapeIn...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Dimensions`

```

            if (Parameters->Dimensions == 2) {
                MlasConvIm2Col(Parameters, Input, ColumnBuffer, k, CountK,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Dispatch`

```
            //
            // Dispatch the convolution.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `define`

```

#define MLAS_CONV_WORKING_BUFFER_SIZE_PER_THREAD \
    (MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK)
```

[↑ Back to docs](convolve_cpp_docs.md)

### `defined`

```

#if defined(MLAS_TARGET_WASM_SCALAR)

```

[↑ Back to docs](convolve_cpp_docs.md)

### `depthwise`

```
    if (Algorithm == MlasConvAlgorithmDepthwise) {
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `different`

```
    implementation will already break up the operation into panels. Multiple
    threads can also be used to process different portions of the image.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `dilation`

```

    DilationShape - Supplies the shape of the dilation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `dilations`

```
        // Scalar direct conv for depthwise convolution.
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
        // T...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `dim`

```
    //
    // Step through each slice of the input tensor along the N dimension.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `dimension`

```
    //
    // Step through each slice of the input tensor along the N dimension.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `dimensions`

```

    Dimensions - Supplies the number of dimensions (must be between 1 and 3).

```

[↑ Back to docs](convolve_cpp_docs.md)

### `direct`

```
        //
        // Invoke the non-threaded GEMM directly with the input tensor.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `directly`

```
        //
        // Invoke the non-threaded GEMM directly with the input tensor.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `disable`

```
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
#endif
```

[↑ Back to docs](convolve_cpp_docs.md)

### `double`

```
        ptrdiff_t TargetThreadCount;
        double Complexity = double(FilterCount) * double(OutputSize) * double(K);

```

[↑ Back to docs](convolve_cpp_docs.md)


## E

### `EndingK`

```

    for (size_t EndingK = k + CountK; k < EndingK; k++) {

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Evaluate`

```
    //
    // Evaluate how the convolution will be performed.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Expand`

```
    const size_t OutputSize = Parameters->OutputSize;
    const size_t ThreadStrideN = Parameters->u.ExpandThenGemmSegmented.ThreadStrideN;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `ExpandThenGemmSegmented`

```
    const size_t OutputSize = Parameters->OutputSize;
    const size_t ThreadStrideN = Parameters->u.ExpandThenGemmSegmented.ThreadStrideN;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `each`

```
    //
    // Step through each slice of the input tensor along the N dimension.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `edge`

```

    Padding - Supplies the number of zero padding elements at the edge of the
        input tensor.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `elements`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `else`

```

                    } else if (StrideWidth == 1) {

```

[↑ Back to docs](convolve_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](convolve_cpp_docs.md)

### `entire`

```
                //
                // The entire input row is in the padding region.
                //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `execute`

```
//
// Define the parameters to execute segments of a convolution operation on
// worker threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `expansion`

```
        // The filter count is larger than the output dimensions, so perform the
        // full matrix expansion and then invoke the threaded GEMM.
 ...
```

[↑ Back to docs](convolve_cpp_docs.md)


## F

### `Fill`

```
    if (Algorithm == MlasConvAlgorithmDepthwise) {
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Filter`

```
    const float* Input;
    const float* Filter;
    const float* Bias;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `FilterCount`

```
{
    const size_t FilterCount = Parameters->FilterCount;
    const size_t OutputSize = Parameters->OutputSize;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `FilterGroupSize`

```
    const size_t OutputGroupSize = FilterCount * OutputSize;
    const size_t FilterGroupSize = FilterCount * K;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `fall`

```
    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `false`

```
    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `fields`

```
    //
    // Initialize the common fields of the work block.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `fill_n`

```
        // The length for the zeros are input image wide + 2 currently.
        std::fill_n(WorkingBuffer, Parameters->InputShape[1] + 2, 0.0f);
    }
```

[↑ Back to docs](convolve_cpp_docs.md)

### `filter`

```

    Filter - Supplies the filter tensor.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `float`

```
    const MLAS_CONV_PARAMETERS* Parameters;
    const float* Input;
    const float* Filter;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `for`

```
    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `from`

```

    This routine is invoked from a worker thread to execute a segment of a
    convolution operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `front`

```
            //
            // Check if the input is in the top/bottom or front/back padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `full`

```
        // The filter count is larger than the output dimensions, so perform the
        // full matrix expansion and then invoke the threaded GEMM.
 ...
```

[↑ Back to docs](convolve_cpp_docs.md)


## G

### `GEMM`

```
#define MLAS_CONV_WORKING_BUFFER_SIZE_PER_THREAD \
    (MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK)

```

[↑ Back to docs](convolve_cpp_docs.md)

### `GEMMs`

```
    //
    // Schedule batches of GEMMs across multiple threads.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `GemmDirect`

```
void
MlasConvGemmDirectThreaded(
    void* Context,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `GroupCount`

```

    const size_t GroupCount = Parameters->GroupCount;
    const size_t BatchGroupCount = Parameters->BatchCount * GroupCount;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `general`

```
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
        // TODO: support more general depthwise convolution.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `given`

```
        //
        // Compute the number of target threads given the complexity of the
        // convolution operation. Small requests should run usi...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `group`

```
    //
    // Iterate over the batch and groups allocated to this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `groups`

```
    //
    // Iterate over the batch and groups allocated to this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)


## H

### `HeightShapeIndex`

```
{
    constexpr size_t HeightShapeIndex = 0;
    constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `height`

```
            // Detect convolutions where the kernel is using the entire input
            // width or height.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `how`

```
    //
    // Evaluate how the convolution will be performed.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)


## I

### `Index`

```
{
    constexpr size_t HeightShapeIndex = 0;
    constexpr size_t WidthShapeIndex = 1;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InitialInputX`

```
        size_t InputY = (ky * DilationHeight) + OriginInputY - PaddingLeftY;
        const size_t RowInitialInputX = (kx * DilationWidth) - PaddingLef...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Initialize`

```
    //
    // Initialize the common fields of the work block.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Input`

```
    const MLAS_CONV_PARAMETERS* Parameters;
    const float* Input;
    const float* Filter;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputChannels`

```

    const size_t InputGroupSize = Parameters->InputChannels * Parameters->InputSize;
    const size_t OutputGroupSize = FilterCount * OutputSize;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputDepth`

```

    const size_t InputDepth = Parameters->InputShape[DepthShapeIndex];
    const size_t InputHeight = Parameters->InputShape[HeightShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputGroupSize`

```

    const size_t InputGroupSize = Parameters->InputChannels * Parameters->InputSize;
    const size_t OutputGroupSize = FilterCount * OutputSize;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputHeight`

```

    const size_t InputHeight = Parameters->InputShape[HeightShapeIndex];
    const size_t InputWidth = Parameters->InputShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputRow`

```
                size_t InputX = InitialInputX;
                const float* InputRow = &Input[InputY * InputWidth];

```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputShape`

```

    const size_t InputHeight = Parameters->InputShape[HeightShapeIndex];
    const size_t InputWidth = Parameters->InputShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputSize`

```
    const size_t InputWidth = Parameters->InputShape[WidthShapeIndex];
    const size_t InputSize = Parameters->InputSize;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputWidth`

```
    const size_t InputHeight = Parameters->InputShape[HeightShapeIndex];
    const size_t InputWidth = Parameters->InputShape[WidthShapeIndex];
    co...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputX`

```

    const size_t OriginInputX = nx * StrideWidth;
    const size_t OriginInputY = ny * StrideHeight;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputY`

```
    const size_t OriginInputX = nx * StrideWidth;
    const size_t OriginInputY = ny * StrideHeight;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `InputZ`

```
    const size_t OriginInputY = ny * StrideHeight;
    const size_t OriginInputZ = nz * StrideDepth;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Invoke`

```
        //
        // Invoke the non-threaded GEMM directly with the input tensor.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Iterate`

```
    //
    // Iterate over the batch and groups allocated to this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `image`

```

    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `implementation`

```

    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
```

[↑ Back to docs](convolve_cpp_docs.md)

### `implements`

```

    This module implements the convolution operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](convolve_cpp_docs.md)

### `including`

```
    This routine prepares for a convolution operation by computing required
    parameters including the required working buffer size for intermediate...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `index`

```

    Index - Supplies the current index of the threaded operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `indices`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `inline`

```

inline
bool
```

[↑ Back to docs](convolve_cpp_docs.md)

### `input`

```

    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `int32_t`

```

    uint32_t StrideN = MLAS_SGEMM_STRIDEN;
    uint32_t StrideK = MLAS_SGEMM_STRIDEK;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `int64_t`

```
    size_t InputChannels,
    const int64_t* InputShape,
    const int64_t* KernelShape,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `intermediate`

```
    This routine prepares for a convolution operation by computing required
    parameters including the required working buffer size for intermediate...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `into`

```
    all of the convolution patches at once, when the underyling GEMM
    implementation will already break up the operation into panels. Multiple
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `invoke`

```

    This routine is invoked from a worker thread to execute a segment of a
    convolution operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `invoked`

```

    This routine is invoked from a worker thread to execute a segment of a
    convolution operation.
```

[↑ Back to docs](convolve_cpp_docs.md)


## K

### `KernelDepth`

```

    const size_t KernelDepth = Parameters->KernelShape[DepthShapeIndex];
    const size_t KernelHeight = Parameters->KernelShape[HeightShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `KernelHeight`

```

    const size_t KernelHeight = Parameters->KernelShape[HeightShapeIndex];
    const size_t KernelWidth = Parameters->KernelShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `KernelShape`

```

    const size_t KernelHeight = Parameters->KernelShape[HeightShapeIndex];
    const size_t KernelWidth = Parameters->KernelShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `KernelWidth`

```
    const size_t KernelHeight = Parameters->KernelShape[HeightShapeIndex];
    const size_t KernelWidth = Parameters->KernelShape[WidthShapeIndex];

```

[↑ Back to docs](convolve_cpp_docs.md)

### `kernel`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `large`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `larger`

```
        //
        // The filter count is larger than the output dimensions, so perform the
        // full matrix expansion and then invoke the threa...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `launch`

```

    This routine attempts to launch a convolution operation across multiple
    threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `ldb`

```
        MlasSgemmOperation(CblasNoTrans, Parameters->u.GemmDirect.TransB, FilterCount, OutputSize,
                           K, 1.0f, filter, K, inpu...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `left`

```
                    //
                    // Check if the input is in the left/right padding region.
                    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `length`

```
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length for the zeros are input image wide + 2 currently.
...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `library`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `local`

```

    ColumnBuffer - Supplies the thread local slice of the working buffer.

```

[↑ Back to docs](convolve_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasConv(
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_ACTIVATION`

```
    size_t FilterCount,
    const MLAS_ACTIVATION* Activation,
    size_t* WorkingBufferSize,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_CONV_ALGORITHM`

```

    const MLAS_CONV_ALGORITHM Algorithm = Parameters->Algorithm;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_CONV_PARAMETERS`

```
struct MLAS_CONV_WORK_BLOCK {
    const MLAS_CONV_PARAMETERS* Parameters;
    const float* Input;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_CONV_WORKING_BUFFER_SIZE_PER_THREAD`

```

#define MLAS_CONV_WORKING_BUFFER_SIZE_PER_THREAD \
    (MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK)
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_CONV_WORK_BLOCK`

```

struct MLAS_CONV_WORK_BLOCK {
    const MLAS_CONV_PARAMETERS* Parameters;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_FLOAT32X4`

```

                MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_MAXIMUM_THREAD_COUNT`

```
        size_t CountN;
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
    ptrdiff_t TargetThreadCount;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_SGEMM_STRIDEK`

```
#define MLAS_CONV_WORKING_BUFFER_SIZE_PER_THREAD \
    (MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK)

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_SGEMM_STRIDEN`

```
#define MLAS_CONV_WORKING_BUFFER_SIZE_PER_THREAD \
    (MLAS_SGEMM_STRIDEN * MLAS_SGEMM_STRIDEK)

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_SGEMM_STRIDEN_THREAD_ALIGN`

```

            StrideN = (StrideN + MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1) & ~(MLAS_SGEMM_STRIDEN_THREAD_ALIGN - 1);

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_SGEMM_THREAD_COMPLEXITY`

```

        if (Complexity < double(MLAS_SGEMM_THREAD_COMPLEXITY * MLAS_MAXIMUM_THREAD_COUNT)) {
            TargetThreadCount = ptrdiff_t(Complexity / d...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_TARGET_WASM_SCALAR`

```

#if defined(MLAS_TARGET_WASM_SCALAR)

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    float* Output,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MaximumThreadCount`

```

        ptrdiff_t TargetThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasActivation`

```

        MlasActivation(Parameters->Activation, SegmentOutput, Bias, FilterCount,
            CountN, OutputSize);
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConv`

```
void
MlasConvIm2Col(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvAlgorithmDepthwise`

```

    if (Algorithm == MlasConvAlgorithmDepthwise) {
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvAlgorithmExpandThenGemm`

```

                case MlasConvAlgorithmExpandThenGemm:
                {
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvAlgorithmExpandThenGemmSegmented`

```

                case MlasConvAlgorithmExpandThenGemmSegmented:
                {
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvAlgorithmGemmDirect`

```

    if (Algorithm == MlasConvAlgorithmGemmDirect && ((BatchCount > 1) || (GroupCount > 1))) {

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvDepthwiseFloat_CHW`

```
                {
                    MlasConvDepthwiseFloat_CHW(Parameters, Input, filter, Output, WorkingBuffer);
                    MlasActivation...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvGemmDirectThreaded`

```
void
MlasConvGemmDirectThreaded(
    void* Context,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvIm2Col`

```
void
MlasConvIm2Col(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvOperation`

```
void
MlasConvOperation(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvOperationThreaded`

```
void
MlasConvOperationThreaded(
    void* Context,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvPrepare`

```
    WorkingBuffer - Supplies a working buffer sized to the number of elements
        returned by MlasConvPrepare.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvTryMultithread`

```
bool
MlasConvTryMultithread(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasConvVol2Col`

```
void
MlasConvVol2Col(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasExecuteThreaded`

```

    MlasExecuteThreaded(MlasConvOperationThreaded, &WorkBlock, Index, ThreadPool);

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasGemm`

```

                    MlasGemm(CblasNoTrans, Parameters->u.GemmDirect.TransB, FilterCount, OutputSize,
                             K, 1.0f, filter, K,...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

        ptrdiff_t TargetThreadCount = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasLoadFloat32x4`

```
                        while (CountCopyX >= 4) {
                            MlasStoreFloat32x4(ColumnBuffer, MlasLoadFloat32x4(&InputRow[InputX]));
...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(Index, WorkBlock->TargetThreadCount, BatchGroupCount,
        &BatchGroupStart, &BatchGroupRemaining);
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasSgemmOperation`

```
    //
    // See MlasSgemmOperation.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasSgemmTryMultithread`

```
        // Segment the operation across multiple threads by slicing the N
        // dimension (see MlasSgemmTryMultithread).
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasStoreFloat32x4`

```
                        while (CountCopyX >= 4) {
                            MlasStoreFloat32x4(ColumnBuffer, MlasLoadFloat32x4(&InputRow[InputX]));
...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasStoreLaneFloat32x4`

```
                while (CountX > 0) {
                    MlasStoreLaneFloat32x4<0>(ColumnBuffer, ZeroFloat32x4);
                    ColumnBuffer++;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `MlasZeroFloat32x4`

```

                MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Multiple`

```
    all of the convolution patches at once, when the underyling GEMM
    implementation will already break up the operation into panels. Multiple
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `matrix`

```

    FilterCount - Supplies the number of rows of the filter matrix per group.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](convolve_cpp_docs.md)

### `module`

```

    This module implements the convolution operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `more`

```
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
        // TODO: support more general depthwise convolution.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `multiple`

```

    This routine attempts to launch a convolution operation across multiple
    threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `must`

```

    Dimensions - Supplies the number of dimensions (must be between 1 and 3).

```

[↑ Back to docs](convolve_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `need`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `next`

```
        //
        // Advance the kernel indices and advance to the next channel if the
        // entire kernel is complete.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `non`

```
        //
        // Invoke the non-threaded GEMM directly with the input tensor.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `nullptr`

```

        if (bias != nullptr) {
            bias += group * FilterCount;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `number`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)


## O

### `Optionally`

```

    Bias - Optionally supplies the bias vector.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `OriginInputX`

```

    const size_t OriginInputX = nx * StrideWidth;
    const size_t OriginInputY = ny * StrideHeight;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `OriginInputY`

```
    const size_t OriginInputX = nx * StrideWidth;
    const size_t OriginInputY = ny * StrideHeight;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `OriginInputZ`

```
    const size_t OriginInputY = ny * StrideHeight;
    const size_t OriginInputZ = nz * StrideDepth;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Output`

```
    float* WorkingBuffer;
    float* Output;
    struct SEGMENT {
```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputCountX`

```

    size_t OutputCountX = OutputWidth - nx;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputCountY`

```
    size_t OutputCountX = OutputWidth - nx;
    size_t OutputCountY = OutputHeight - ny;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputGroupSize`

```
    const size_t InputGroupSize = Parameters->InputChannels * Parameters->InputSize;
    const size_t OutputGroupSize = FilterCount * OutputSize;
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputHeight`

```

    const size_t OutputHeight = Parameters->OutputShape[HeightShapeIndex];
    const size_t OutputWidth = Parameters->OutputShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputShape`

```

    const size_t OutputWidth = Parameters->OutputShape[WidthShapeIndex];

```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputSize`

```
    const size_t FilterCount = Parameters->FilterCount;
    const size_t OutputSize = Parameters->OutputSize;
    const size_t K = Parameters->K;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `OutputWidth`

```

    const size_t OutputWidth = Parameters->OutputShape[WidthShapeIndex];

```

[↑ Back to docs](convolve_cpp_docs.md)

### `object`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `once`

```
    patches. This avoids the need to allocate very large buffers to store
    all of the convolution patches at once, when the underyling GEMM
    imp...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `only`

```
        // Scalar direct conv for depthwise convolution.
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
        // T...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `operation`

```

    This module implements the convolution operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `optional`

```
        //
        // Apply the activation with optional bias.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `output`

```

    Output - Supplies the output tensor.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `over`

```
    //
    // Iterate over the batch and groups allocated to this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `overflow`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](convolve_cpp_docs.md)


## P

### `Padding`

```

    const size_t PaddingLeftY = Parameters->Padding[HeightShapeIndex];
    const size_t PaddingLeftX = Parameters->Padding[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `PaddingLeftX`

```
    const size_t PaddingLeftY = Parameters->Padding[HeightShapeIndex];
    const size_t PaddingLeftX = Parameters->Padding[WidthShapeIndex];

```

[↑ Back to docs](convolve_cpp_docs.md)

### `PaddingLeftY`

```

    const size_t PaddingLeftY = Parameters->Padding[HeightShapeIndex];
    const size_t PaddingLeftX = Parameters->Padding[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `PaddingLeftZ`

```

    const size_t PaddingLeftZ = Parameters->Padding[DepthShapeIndex];
    const size_t PaddingLeftY = Parameters->Padding[HeightShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Parameters`

```
struct MLAS_CONV_WORK_BLOCK {
    const MLAS_CONV_PARAMETERS* Parameters;
    const float* Input;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Promote`

```
    //
    // Promote 1D convolutions to 2D convolutions.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `padding`

```
            //
            // Check if the input is in the top/bottom padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `panels`

```
    all of the convolution patches at once, when the underyling GEMM
    implementation will already break up the operation into panels. Multiple
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `parameters`

```
//
// Define the parameters to execute segments of a convolution operation on
// worker threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `patches`

```

    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `path`

```
        // convolution operation. Small requests should run using the single
        // threaded path.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `per`

```

    This module implements the convolution operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `perform`

```
    //
    // Evaluate how the convolution will be performed.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `performed`

```
    //
    // Evaluate how the convolution will be performed.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `pointer`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `pointers`

```
            //
            // Advance the buffer pointers.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `pointwise`

```
        //
        // Detect a pointwise convolution.
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `pool`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `pop`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(pop)
#endif
```

[↑ Back to docs](convolve_cpp_docs.md)

### `portion`

```

    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
```

[↑ Back to docs](convolve_cpp_docs.md)

### `portions`

```
    implementation will already break up the operation into panels. Multiple
    threads can also be used to process different portions of the image.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `pragma`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](convolve_cpp_docs.md)

### `prepares`

```

    This routine prepares for a convolution operation by computing required
    parameters including the required working buffer size for intermediat...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `process`

```
    implementation will already break up the operation into panels. Multiple
    threads can also be used to process different portions of the image.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `processed`

```

    BatchCount - Supplies the number of batches to the processed.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `provided`

```

    Parameters - Supplies the structure that stores the provided and computed
        parameters for the convolution operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `ptrdiff_t`

```
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
    ptrdiff_t TargetThreadCount;
};
```

[↑ Back to docs](convolve_cpp_docs.md)

### `push`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](convolve_cpp_docs.md)


## R

### `Receives`

```

    WorkingBufferSize - Receives the number of elements to allocate for the
        working buffer for intermediate results.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `RemainingN`

```
        size_t InitialInputX = RowInitialInputX + OriginInputX;
        size_t RemainingN = CountN;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Returns`

```

    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `RowInitialInputX`

```
        size_t InputY = (ky * DilationHeight) + OriginInputY - PaddingLeftY;
        const size_t RowInitialInputX = (kx * DilationWidth) - PaddingLef...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `RowInitialInputY`

```
        size_t InputZ = (kz * DilationDepth) + OriginInputZ - PaddingLeftZ;
        const size_t RowInitialInputY = (ky * DilationHeight) - PaddingLef...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `range`

```
    //
    // Compute the range of indices to use for this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `receive`

```

    ColumnBuffer - Supplies the buffer to receive the convolution patches.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `reduced`

```
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
#pragma warning(disable : 26451)
```

[↑ Back to docs](convolve_cpp_docs.md)

### `region`

```
            //
            // Check if the input is in the top/bottom padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `requests`

```
        // Compute the number of target threads given the complexity of the
        // convolution operation. Small requests should run using the sing...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `required`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `results`

```
    parameters including the required working buffer size for intermediate
    results.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `return`

```
    WorkingBuffer - Supplies a working buffer sized to the number of elements
        returned by MlasConvPrepare.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `returned`

```
    WorkingBuffer - Supplies a working buffer sized to the number of elements
        returned by MlasConvPrepare.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `right`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `routine`

```

    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `row`

```
                //
                // The entire input row is in the padding region.
                //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows of the filter matrix per group.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `run`

```
        // Compute the number of target threads given the complexity of the
        // convolution operation. Small requests should run using the sing...
```

[↑ Back to docs](convolve_cpp_docs.md)


## S

### `SEGMENT`

```
    float* Output;
    struct SEGMENT {
        size_t StartN;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Save`

```
    //
    // Save the convolution parameters.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Scalar`

```

        // Scalar direct conv for depthwise convolution.
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Schedule`

```
    //
    // Schedule batches of GEMMs across multiple threads.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `See`

```
    //
    // See MlasSgemmOperation.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Segment`

```
        size_t CountN;
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
    ptrdiff_t TargetThreadCount;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `SegmentCountN`

```
    size_t SegmentStartN,
    size_t SegmentCountN
    )
```

[↑ Back to docs](convolve_cpp_docs.md)

### `SegmentOutput`

```
        float beta = Parameters->Beta;
        float* SegmentOutput = Output + SegmentStartN + n;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `SegmentStartN`

```
    float* Output,
    size_t SegmentStartN,
    size_t SegmentCountN
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Segments`

```
        size_t CountN;
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
    ptrdiff_t TargetThreadCount;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Small`

```
        // Compute the number of target threads given the complexity of the
        // convolution operation. Small requests should run using the sing...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `StartN`

```
    struct SEGMENT {
        size_t StartN;
        size_t CountN;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `Step`

```
    //
    // Step through each slice of the input tensor along the N dimension.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `StrideDepth`

```

    const size_t StrideDepth = Parameters->StrideShape[DepthShapeIndex];
    const size_t StrideHeight = Parameters->StrideShape[HeightShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `StrideHeight`

```

    const size_t StrideHeight = Parameters->StrideShape[HeightShapeIndex];
    const size_t StrideWidth = Parameters->StrideShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `StrideK`

```
    uint32_t StrideN = MLAS_SGEMM_STRIDEN;
    uint32_t StrideK = MLAS_SGEMM_STRIDEK;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `StrideN`

```

    uint32_t StrideN = MLAS_SGEMM_STRIDEN;
    uint32_t StrideK = MLAS_SGEMM_STRIDEK;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `StrideShape`

```

    const size_t StrideHeight = Parameters->StrideShape[HeightShapeIndex];
    const size_t StrideWidth = Parameters->StrideShape[WidthShapeIndex];
```

[↑ Back to docs](convolve_cpp_docs.md)

### `StrideWidth`

```
    const size_t StrideHeight = Parameters->StrideShape[HeightShapeIndex];
    const size_t StrideWidth = Parameters->StrideShape[WidthShapeIndex];

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Supplies`

```

    Parameters - Supplies the structure that contains the convolution
        parameters.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `sample`

```

    CountK - Supplies the count of K to sample for the convolution patches.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `sampling`

```

    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
```

[↑ Back to docs](convolve_cpp_docs.md)

### `see`

```
        // Segment the operation across multiple threads by slicing the N
        // dimension (see MlasSgemmTryMultithread).
        //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `segment`

```
//
// Define the parameters to execute segments of a convolution operation on
// worker threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `segments`

```
//
// Define the parameters to execute segments of a convolution operation on
// worker threads.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `set`

```

    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `shape`

```

    InputShape - Supplies the shape of the input tensor.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `should`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `single`

```
    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `size`

```
    struct SEGMENT {
        size_t StartN;
        size_t CountN;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `size_t`

```
    struct SEGMENT {
        size_t StartN;
        size_t CountN;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `sized`

```

    WorkingBuffer - Supplies a working buffer sized to the number of elements
        returned by MlasConvPrepare.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `slice`

```

    ColumnBuffer - Supplies the thread local slice of the working buffer.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `slices`

```
    //
    // Compute the strides to step through slices of the local segment.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `slicing`

```
        //
        // Segment the operation across multiple threads by slicing the N
        // dimension (see MlasSgemmTryMultithread).
```

[↑ Back to docs](convolve_cpp_docs.md)

### `std`

```
        // The length for the zeros are input image wide + 2 currently.
        std::fill_n(WorkingBuffer, Parameters->InputShape[1] + 2, 0.0f);
    }
```

[↑ Back to docs](convolve_cpp_docs.md)

### `step`

```
    //
    // Compute the strides to step through slices of the local segment.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `store`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `stores`

```

    Parameters - Supplies the structure that stores the provided and computed
        parameters for the convolution operation.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `stride`

```
    //
    // Compute the strides to step through slices of the local segment.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `strides`

```
    //
    // Compute the strides to step through slices of the local segment.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `struct`

```

struct MLAS_CONV_WORK_BLOCK {
    const MLAS_CONV_PARAMETERS* Parameters;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `structure`

```

    Parameters - Supplies the structure that contains the convolution
        parameters.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `supplies`

```

    Bias - Optionally supplies the bias vector.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `support`

```

    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
```

[↑ Back to docs](convolve_cpp_docs.md)

### `supports`

```

    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
```

[↑ Back to docs](convolve_cpp_docs.md)

### `switch`

```

            switch (Algorithm) {

```

[↑ Back to docs](convolve_cpp_docs.md)


## T

### `TODO`

```
        // Currently only support 3x3 kernel with padding <=1 and dilations = 1.
        // TODO: support more general depthwise convolution.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `TargetThreadCount`

```
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
    ptrdiff_t TargetThreadCount;
};
```

[↑ Back to docs](convolve_cpp_docs.md)

### `The`

```
                //
                // The entire input row is in the padding region.
                //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `This`

```

    This module implements the convolution operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `ThreadCount`

```
    } Segments[MLAS_MAXIMUM_THREAD_COUNT];
    ptrdiff_t TargetThreadCount;
};
```

[↑ Back to docs](convolve_cpp_docs.md)

### `ThreadPool`

```
    float* Output,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](convolve_cpp_docs.md)

### `ThreadStrideN`

```
    const size_t OutputSize = Parameters->OutputSize;
    const size_t ThreadStrideN = Parameters->u.ExpandThenGemmSegmented.ThreadStrideN;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `TransB`

```

        MlasSgemmOperation(CblasNoTrans, Parameters->u.GemmDirect.TransB, FilterCount, OutputSize,
                           K, 1.0f, filter, K, inp...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `target`

```
        //
        // Compute the number of target threads given the complexity of the
        // convolution operation. Small requests should run usi...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `tensor`

```

    Input - Supplies the input tensor.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `than`

```
        //
        // The filter count is larger than the output dimensions, so perform the
        // full matrix expansion and then invoke the threa...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `that`

```

    Parameters - Supplies the structure that contains the convolution
        parameters.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `then`

```
                    //
                    // Expand the input tensor to the working buffer and then invoke the
                    // threaded GEMM.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `this`

```
    //
    // Compute the range of indices to use for this thread.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `thread`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `threaded`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `threading`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `threads`

```
// Define the parameters to execute segments of a convolution operation on
// worker threads.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `through`

```
    //
    // Compute the strides to step through slices of the local segment.
    //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `top`

```
            //
            // Check if the input is in the top/bottom padding region.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `transform`

```

    KernelShape - Supplies the shape of the kernel transform.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `true`

```

    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.
```

[↑ Back to docs](convolve_cpp_docs.md)


## U

### `uint32_t`

```

    uint32_t StrideN = MLAS_SGEMM_STRIDEN;
    uint32_t StrideK = MLAS_SGEMM_STRIDEK;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `underyling`

```
    patches. This avoids the need to allocate very large buffers to store
    all of the convolution patches at once, when the underyling GEMM
    imp...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `use`

```
    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `used`

```
    implementation will already break up the operation into panels. Multiple
    threads can also be used to process different portions of the image.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `using`

```
            //
            // Detect convolutions where the kernel is using the entire input
            // width or height.
```

[↑ Back to docs](convolve_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](convolve_cpp_docs.md)

### `vector`

```

    Bias - Optionally supplies the bias vector.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `very`

```
    This implementation supports sampling a portion of the convolution
    patches. This avoids the need to allocate very large buffers to store
    a...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `void`

```

void
MlasConvIm2Col(
```

[↑ Back to docs](convolve_cpp_docs.md)

### `volume`

```

    This routine converts the input volume to a set of convolution patches
    appropriate for use with a GEMM operation.
```

[↑ Back to docs](convolve_cpp_docs.md)


## W

### `WidthShapeIndex`

```
    constexpr size_t HeightShapeIndex = 0;
    constexpr size_t WidthShapeIndex = 1;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `WorkBlock`

```
{
    MLAS_CONV_WORK_BLOCK* WorkBlock = (MLAS_CONV_WORK_BLOCK*)Context;

```

[↑ Back to docs](convolve_cpp_docs.md)

### `Working`

```
    const float* Bias;
    float* WorkingBuffer;
    float* Output;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `WorkingBuffer`

```
    const float* Bias;
    float* WorkingBuffer;
    float* Output;
```

[↑ Back to docs](convolve_cpp_docs.md)

### `WorkingBufferSize`

```
    const MLAS_ACTIVATION* Activation,
    size_t* WorkingBufferSize,
    float Beta,
```

[↑ Back to docs](convolve_cpp_docs.md)

### `warning`

```
#if defined(_MSC_VER) && !defined(__clang__)
#pragma warning(push)
// Chance of arithmetic overflow could be reduced
```

[↑ Back to docs](convolve_cpp_docs.md)

### `was`

```

    Returns true if the operation was completed across multiple threads, else
    false if the operation should fall back to a single thread.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `when`

```
    patches. This avoids the need to allocate very large buffers to store
    all of the convolution patches at once, when the underyling GEMM
    imp...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `where`

```
            //
            // Detect convolutions where the kernel is using the entire input
            // width or height.
```

[↑ Back to docs](convolve_cpp_docs.md)

### `while`

```

                        while (CountCopyX >= 4) {
                            MlasStoreFloat32x4(ColumnBuffer, MlasLoadFloat32x4(&InputRow[InputX]));
```

[↑ Back to docs](convolve_cpp_docs.md)

### `wide`

```
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length for the zeros are input image wide + 2 currently.
...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `width`

```
            // Detect convolutions where the kernel is using the entire input
            // width or height.
            //
```

[↑ Back to docs](convolve_cpp_docs.md)

### `will`

```
    all of the convolution patches at once, when the underyling GEMM
    implementation will already break up the operation into panels. Multiple
    ...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `with`

```
    This routine converts the input image to a set of convolution patches
    appropriate for use with a GEMM operation.

```

[↑ Back to docs](convolve_cpp_docs.md)

### `work`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `worker`

```
// Define the parameters to execute segments of a convolution operation on
// worker threads.
//
```

[↑ Back to docs](convolve_cpp_docs.md)

### `working`

```
//
// Define the number of working buffer elements required per thread.
//
```

[↑ Back to docs](convolve_cpp_docs.md)


## Z

### `Zero`

```

                MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](convolve_cpp_docs.md)

### `ZeroFloat32x4`

```

                MLAS_FLOAT32X4 ZeroFloat32x4 = MlasZeroFloat32x4();

```

[↑ Back to docs](convolve_cpp_docs.md)

### `zero`

```
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length for the zeros are input image wide + 2 currently.
...
```

[↑ Back to docs](convolve_cpp_docs.md)

### `zeros`

```
        // Fill the Working Buffer with Zero for use by the depthwise kernel.
        // The length for the zeros are input image wide + 2 currently.
...
```

[↑ Back to docs](convolve_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
