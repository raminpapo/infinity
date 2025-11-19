# Keywords Index: compute.cpp

**Source:** `third_party/mlas/lib/compute.cpp`
**Total Keywords:** 469

---


## A

### `AVX2`

```
        // N.B. The extra code size is not worth the benefit for SSE2 as the
        // MLAS_TARGET_AMD64 build already has specialized AVX2/AVX512F k...
```

[↑ Back to docs](compute_cpp_docs.md)

### `AVX512`

```
            splitting the step of exponent reconstruction into two pieces. This
            yields results similar to an AVX512 implementation using V...
```

[↑ Back to docs](compute_cpp_docs.md)

### `AVX512F`

```
        // N.B. The extra code size is not worth the benefit for SSE2 as the
        // MLAS_TARGET_AMD64 build already has specialized AVX2/AVX512F k...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](compute_cpp_docs.md)

### `Accumulation`

```
#if defined(MLAS_TARGET_AMD64)
            float Accumulation = GetMlasPlatform().ComputeSumExpF32Kernel(Input, nullptr, D, &NegativeMaximum);
#else
```

[↑ Back to docs](compute_cpp_docs.md)

### `Accumulator`

```
    MLAS_FLOAT32X4 NegativeMaximumVector = MlasBroadcastFloat32x4(*NegativeMaximum);
    float Accumulator = 0.0f;

```

[↑ Back to docs](compute_cpp_docs.md)

### `AccumulatorVector`

```

        MLAS_FLOAT32X4 AccumulatorVector = MlasZeroFloat32x4();

```

[↑ Back to docs](compute_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](compute_cpp_docs.md)

### `above`

```
            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the above...
```

[↑ Back to docs](compute_cpp_docs.md)

### `accurate`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)

### `add`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `added`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `address`

```

    NegativeMaximum - Supplies the address of the negative maximum
        value that is added to each element before computing the exponential
```

[↑ Back to docs](compute_cpp_docs.md)

### `algorithm`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `along`

```
    //
    // Partition the operation along the N dimension.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `already`

```
    //
    // The value should already be negative or equal to zero as every value has
    // been reduced by the maximum value.
```

[↑ Back to docs](compute_cpp_docs.md)

### `and`

```
    // from above. To cover the entire single precision floating point range,
    // two scaling factors are needed to handle exponents [-150, 128].
 ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `another`

```
    // keep each thread processing a minimum number of elements before using
    // another thread.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `answer`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `approximation`

```
    //
    // Compute the polynomial approximation of exp(reduced) and reconstruct
    // the final result using the above scaling factors. The final ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `architectures`

```
        //
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
```

[↑ Back to docs](compute_cpp_docs.md)

### `are`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `array`

```

    Parameters - Supplies an array containing the scale value.

```

[↑ Back to docs](compute_cpp_docs.md)

### `assembly`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)

### `author`

```

        2.  The author of the answer further refined the polynomials at:

```

[↑ Back to docs](compute_cpp_docs.md)

### `auto`

```

    const auto RoundingBias = MlasBroadcastFloat32x4(MlasExpConstants.RoundingBias);

```

[↑ Back to docs](compute_cpp_docs.md)

### `avoid`

```
#if defined(MLAS_SSE2_INTRINSICS)
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for th...
```

[↑ Back to docs](compute_cpp_docs.md)


## B

### `BlockCount`

```

    size_t BlockCount = ((N * D) / MinimumElementsPerThread) + 1;

```

[↑ Back to docs](compute_cpp_docs.md)

### `Bundles`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `base`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)

### `based`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `been`

```
    //
    // N.B. For each of use by the assembly kernels, this value has been negated
    // so add the value instead.
```

[↑ Back to docs](compute_cpp_docs.md)

### `before`

```
    NegativeMaximumVector - Supplies the broadcasted negative maximum
        value that is added to each element before computing the exponential
   ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `below`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `benefit`

```
        //
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
```

[↑ Back to docs](compute_cpp_docs.md)

### `biased`

```

    auto biased = MlasMultiplyAddFloat32x4(Vector, MlasExpConstants.Log2Reciprocal, RoundingBias);
    auto m = MlasSubtractFloat32x4(biased, Roundin...
```

[↑ Back to docs](compute_cpp_docs.md)

### `bits`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `block`

```
    //
    // Capture the softmax parameters to the work block.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `bool`

```
    ptrdiff_t ThreadCountN;
    bool LogSoftmax;
    const float* Input;
```

[↑ Back to docs](compute_cpp_docs.md)

### `broadcast`

```
#if defined(MLAS_SSE2_INTRINSICS)
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for th...
```

[↑ Back to docs](compute_cpp_docs.md)

### `broadcasted`

```

    NegativeMaximumVector - Supplies the broadcasted negative maximum
        value that is added to each element before computing the exponential
```

[↑ Back to docs](compute_cpp_docs.md)

### `buffer`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](compute_cpp_docs.md)

### `build`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `building`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `but`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)


## C

### `CacheLineSize`

```
    // TODO: Use std::hardware_constructive_interference_size
    constexpr size_t CacheLineSize = 64;
    constexpr size_t ElementsPerCacheLine = Cac...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Capture`

```
    //
    // Capture the softmax parameters to the work block.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `Clamp`

```
{
    Vector = MlasClampFloat32x4(Vector, MlasExpConstants.LowerRange, MlasExpConstants.UpperRange);

```

[↑ Back to docs](compute_cpp_docs.md)

### `Compute`

```
MLAS_FLOAT32X4
MlasComputeExpVector(
    MLAS_FLOAT32X4 Vector
```

[↑ Back to docs](compute_cpp_docs.md)

### `ComputeExpF32Kernel`

```
MLASCALL
MlasComputeExpF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `ComputeLogSoftmaxOutputF32Kernel`

```
MLASCALL
MlasComputeLogSoftmaxOutputF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `ComputeSoftmaxOutputF32Kernel`

```
MLASCALL
MlasComputeSoftmaxOutputF32Kernel(
    float* Output,
```

[↑ Back to docs](compute_cpp_docs.md)

### `ComputeSumExpF32Kernel`

```
MLASCALL
MlasComputeSumExpF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `Context`

```
MlasComputeSoftmaxThreaded(
    void* Context,
    ptrdiff_t Index
```

[↑ Back to docs](compute_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `CountN`

```
struct MLAS_SOFTMAX_WORK_BLOCK {
    ptrdiff_t ThreadCountN;
    bool LogSoftmax;
```

[↑ Back to docs](compute_cpp_docs.md)

### `can`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `char`

```
        for (size_t i = 0; i * ElementsPerCacheLine < D; i++) {
            _mm_prefetch((char*)(Input + D) + i * CacheLineSize, _MM_HINT_T0);
       ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `closer`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)

### `code`

```
        //
        // N.B. The extra code size is not worth the benefit for SSE2 as the
        // MLAS_TARGET_AMD64 build already has specialized AVX...
```

[↑ Back to docs](compute_cpp_docs.md)

### `columns`

```

    D - Supplies the number of columns per row to process.

```

[↑ Back to docs](compute_cpp_docs.md)

### `com`

```

    compute.cpp

```

[↑ Back to docs](compute_cpp_docs.md)

### `compared`

```

    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.
```

[↑ Back to docs](compute_cpp_docs.md)

### `competitive`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)

### `complexity`

```
    //
    // Compute the number of target threads given the complexity of the softmax
    // operation. Limit the number of threads to the number of ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `computation`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `compute`

```

    compute.cpp

```

[↑ Back to docs](compute_cpp_docs.md)

### `computes`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `computing`

```
    //
    // Range reduction of the input by computing "(2 ^ m) * exp(reduced)".
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `const`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `constants`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `constexpr`

```
    // TODO: Use std::hardware_constructive_interference_size
    constexpr size_t CacheLineSize = 64;
    constexpr size_t ElementsPerCacheLine = Cac...
```

[↑ Back to docs](compute_cpp_docs.md)

### `containing`

```

    Parameters - Supplies an array containing the scale value.

```

[↑ Back to docs](compute_cpp_docs.md)

### `context`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](compute_cpp_docs.md)

### `cover`

```
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating point rang...
```

[↑ Back to docs](compute_cpp_docs.md)

### `cpp`

```

    compute.cpp

```

[↑ Back to docs](compute_cpp_docs.md)

### `current`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](compute_cpp_docs.md)


## D

### `Define`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](compute_cpp_docs.md)

### `defined`

```
    auto normal = overflow;
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
```

[↑ Back to docs](compute_cpp_docs.md)

### `developer`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)

### `different`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `dimension`

```
    //
    // Partition the operation along the N dimension.
    //
```

[↑ Back to docs](compute_cpp_docs.md)


## E

### `ElementsPerCacheLine`

```
    constexpr size_t CacheLineSize = 64;
    constexpr size_t ElementsPerCacheLine = CacheLineSize / sizeof(float);
#endif
```

[↑ Back to docs](compute_cpp_docs.md)

### `each`

```
    NegativeMaximumVector - Supplies the broadcasted negative maximum
        value that is added to each element before computing the exponential
   ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `effective`

```

        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776]...
```

[↑ Back to docs](compute_cpp_docs.md)

### `efficiency`

```
    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.

```

[↑ Back to docs](compute_cpp_docs.md)

### `efficient`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)

### `element`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](compute_cpp_docs.md)

### `elements`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](compute_cpp_docs.md)

### `elif`

```
    normal = _mm_max_epi16(normal, MinimumExponent);
#elif defined(MLAS_LSX_INTRINSICS)
    normal = __lsx_vmin_h(normal, MaximumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `else`

```
    normal = __lsx_vmax_h(normal, MinimumExponent);
#else
    normal = MlasMinimumInt32x4(normal, MaximumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `endif`

```
    normal = MlasMaximumInt32x4(normal, MinimumExponent);
#endif
    overflow = MlasSubtractInt32x4(overflow, normal);
```

[↑ Back to docs](compute_cpp_docs.md)

### `entire`

```
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating point rang...
```

[↑ Back to docs](compute_cpp_docs.md)

### `equal`

```
    //
    // The value should already be negative or equal to zero as every value has
    // been reduced by the maximum value.
```

[↑ Back to docs](compute_cpp_docs.md)

### `erff`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)

### `error`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)

### `even`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)

### `every`

```
    //
    // Subtract the maximum value from every element.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `execute`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `exp`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `expf`

```

    This merges ideas from multiple vectorized expf() implementations:

```

[↑ Back to docs](compute_cpp_docs.md)

### `exponent`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `exponential`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `exponents`

```
    // from above. To cover the entire single precision floating point range,
    // two scaling factors are needed to handle exponents [-150, 128].
 ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `extend`

```

        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776]...
```

[↑ Back to docs](compute_cpp_docs.md)

### `extra`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `extracted`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)


## F

### `FMA3`

```
    base instruction set (typically SSE2) while assembly implementations target
    newer instruction sets (such as FMA3).

```

[↑ Back to docs](compute_cpp_docs.md)

### `Find`

```
        //
        // Find the maximum value for the row.
        //
```

[↑ Back to docs](compute_cpp_docs.md)

### `For`

```
    //
    // N.B. For each of use by the assembly kernels, this value has been negated
    // so add the value instead.
```

[↑ Back to docs](compute_cpp_docs.md)

### `factor`

```
    //
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating poi...
```

[↑ Back to docs](compute_cpp_docs.md)

### `factors`

```
    //
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating poi...
```

[↑ Back to docs](compute_cpp_docs.md)

### `faithfully`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)

### `false`

```

    LogSoftmax - Supplies true if this is a log softmax operation, else false
        if this is a softmax operation.
```

[↑ Back to docs](compute_cpp_docs.md)

### `fffff6p`

```
    0x1.555450p-3,
    0x1.fffff6p-2,
    0x1.000000p+0,
```

[↑ Back to docs](compute_cpp_docs.md)

### `final`

```
    // Compute the polynomial approximation of exp(reduced) and reconstruct
    // the final result using the above scaling factors. The final term of...
```

[↑ Back to docs](compute_cpp_docs.md)

### `find`

```

    This routine implements the generic kernel to find the maximum value of
    the supplied buffer.
```

[↑ Back to docs](compute_cpp_docs.md)

### `float`

```
MLAS_INTERNAL_DATA const struct {
    float LowerRange;
    float UpperRange;
```

[↑ Back to docs](compute_cpp_docs.md)

### `floating`

```
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating point rang...
```

[↑ Back to docs](compute_cpp_docs.md)

### `following`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `for`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `forums`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)

### `from`

```

    This merges ideas from multiple vectorized expf() implementations:

```

[↑ Back to docs](compute_cpp_docs.md)

### `function`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `functions`

```
    This routine implements the generic kernel for the sum of exponential
    functions.

```

[↑ Back to docs](compute_cpp_docs.md)

### `further`

```

        2.  The author of the answer further refined the polynomials at:

```

[↑ Back to docs](compute_cpp_docs.md)


## G

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ComputeExpF32Kernel(Input, Output, N);
#else
```

[↑ Back to docs](compute_cpp_docs.md)

### `generic`

```

    This routine implements the generic kernel for the exponential function.

```

[↑ Back to docs](compute_cpp_docs.md)

### `given`

```
    //
    // Compute the number of target threads given the complexity of the softmax
    // operation. Limit the number of threads to the number of ...
```

[↑ Back to docs](compute_cpp_docs.md)


## H

### `handle`

```
    // from above. To cover the entire single precision floating point range,
    // two scaling factors are needed to handle exponents [-150, 128].
 ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `handles`

```

    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.
```

[↑ Back to docs](compute_cpp_docs.md)

### `hardware_constructive_interference_size`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // TODO: Use std::hardware_constructive_interference_size
    constexpr size_t CacheLineSize = 64;
```

[↑ Back to docs](compute_cpp_docs.md)

### `has`

```

        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776]...
```

[↑ Back to docs](compute_cpp_docs.md)

### `https`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)


## I

### `Index`

```
    void* Context,
    ptrdiff_t Index
    )
```

[↑ Back to docs](compute_cpp_docs.md)

### `Input`

```
    bool LogSoftmax;
    const float* Input;
    float* Output;
```

[↑ Back to docs](compute_cpp_docs.md)

### `InputVector0`

```

                MLAS_FLOAT32X4 InputVector0 = MlasLoadFloat32x4(Input);
                MLAS_FLOAT32X4 InputVector1 = MlasLoadFloat32x4(Input + 4);
```

[↑ Back to docs](compute_cpp_docs.md)

### `InputVector1`

```
                MLAS_FLOAT32X4 InputVector0 = MlasLoadFloat32x4(Input);
                MLAS_FLOAT32X4 InputVector1 = MlasLoadFloat32x4(Input + 4);
  ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `InputVector2`

```
                MLAS_FLOAT32X4 InputVector1 = MlasLoadFloat32x4(Input + 4);
                MLAS_FLOAT32X4 InputVector2 = MlasLoadFloat32x4(Input + 8)...
```

[↑ Back to docs](compute_cpp_docs.md)

### `InputVector3`

```
                MLAS_FLOAT32X4 InputVector2 = MlasLoadFloat32x4(Input + 8);
                MLAS_FLOAT32X4 InputVector3 = MlasLoadFloat32x4(Input + 12...
```

[↑ Back to docs](compute_cpp_docs.md)

### `ideas`

```

    This merges ideas from multiple vectorized expf() implementations:

```

[↑ Back to docs](compute_cpp_docs.md)

### `ignored`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `implementation`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `implementations`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)

### `implements`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `improve`

```
    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.

```

[↑ Back to docs](compute_cpp_docs.md)

### `improved`

```
        //
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
```

[↑ Back to docs](compute_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](compute_cpp_docs.md)

### `index`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](compute_cpp_docs.md)

### `input`

```

    Returns the exponential function of the input.

```

[↑ Back to docs](compute_cpp_docs.md)

### `inputs`

```

    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.
```

[↑ Back to docs](compute_cpp_docs.md)

### `instead`

```
    // are zero, so they can be ignored for this computation, so use PMINSW/PMAXSW
    // instead.
    normal = _mm_min_epi16(normal, MaximumExponent)...
```

[↑ Back to docs](compute_cpp_docs.md)

### `instruction`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `int32_t`

```
    float poly_56;
    int32_t MinimumExponent;
    int32_t MaximumExponent;
```

[↑ Back to docs](compute_cpp_docs.md)

### `intermediate`

```
    Output - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() results. ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `into`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `invoked`

```

    This routine is invoked from a worker thread to execute a segment of a
    softmax or log softmax operation.
```

[↑ Back to docs](compute_cpp_docs.md)

### `is`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)


## K

### `keep`

```
    // operation. Limit the number of threads to the number of rows and try to
    // keep each thread processing a minimum number of elements before ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `kernel`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `kernels`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](compute_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](compute_cpp_docs.md)

### `Limit`

```
    // Compute the number of target threads given the complexity of the softmax
    // operation. Limit the number of threads to the number of rows an...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Log2High`

```
    float Log2Reciprocal;
    float Log2High;
    float Log2Low;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Log2Low`

```
    float Log2High;
    float Log2Low;
    float poly_0;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Log2Reciprocal`

```
    float RoundingBias;
    float Log2Reciprocal;
    float Log2High;
```

[↑ Back to docs](compute_cpp_docs.md)

### `LogSoftmax`

```
    ptrdiff_t ThreadCountN;
    bool LogSoftmax;
    const float* Input;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Logarithm`

```
    const float NegativeMaximum = Parameters[0];
    const float Logarithm = Parameters[1];

```

[↑ Back to docs](compute_cpp_docs.md)

### `LogarithmVector`

```
    const MLAS_FLOAT32X4 NegativeMaximumVector = MlasBroadcastFloat32x4(NegativeMaximum);
    const MLAS_FLOAT32X4 LogarithmVector = MlasBroadcastFloa...
```

[↑ Back to docs](compute_cpp_docs.md)

### `LowerRange`

```
MLAS_INTERNAL_DATA const struct {
    float LowerRange;
    float UpperRange;
```

[↑ Back to docs](compute_cpp_docs.md)

### `LowerRangeSumExp`

```
    float UpperRange;
    float LowerRangeSumExp;
    float UpperRangeSumExp;
```

[↑ Back to docs](compute_cpp_docs.md)

### `lacks`

```
#if defined(MLAS_SSE2_INTRINSICS)
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for th...
```

[↑ Back to docs](compute_cpp_docs.md)

### `level`

```
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
        //
```

[↑ Back to docs](compute_cpp_docs.md)

### `library`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](compute_cpp_docs.md)

### `load`

```
#if defined(MLAS_SSE2_INTRINSICS)
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for th...
```

[↑ Back to docs](compute_cpp_docs.md)

### `log`

```
    This routine implements the generic kernel to produce the final output for
    the log softmax operation.

```

[↑ Back to docs](compute_cpp_docs.md)

### `logarithm`

```
    Parameters - Supplies an array containing the negative maximum and
        logarithm values.

```

[↑ Back to docs](compute_cpp_docs.md)

### `loop`

```
        //
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
```

[↑ Back to docs](compute_cpp_docs.md)

### `lower`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `lowest`

```

MLAS_INTERNAL_DATA const float MlasMinimumF32Value = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](compute_cpp_docs.md)


## M

### `MAXPS`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
```

[↑ Back to docs](compute_cpp_docs.md)

### `MINPS`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
```

[↑ Back to docs](compute_cpp_docs.md)

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](compute_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL
MlasComputeExpF32Kernel(
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_FLOAT32X4`

```
MLAS_FORCEINLINE
MLAS_FLOAT32X4
MlasComputeExpVector(
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
MLAS_FLOAT32X4
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_INTERNAL_DATA`

```

MLAS_INTERNAL_DATA const struct {
    float LowerRange;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_LSX_INTRINSICS`

```
    normal = _mm_max_epi16(normal, MinimumExponent);
#elif defined(MLAS_LSX_INTRINSICS)
    normal = __lsx_vmin_h(normal, MaximumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_ROUNDING_BIAS_MAGIC`

```
    88.3762626647949f,
    MLAS_ROUNDING_BIAS_MAGIC,
    1.44269504088896341f,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_SOFTMAX_WORK_BLOCK`

```

struct MLAS_SOFTMAX_WORK_BLOCK {
    ptrdiff_t ThreadCountN;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
    auto normal = overflow;
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```
{
#if defined(MLAS_TARGET_AMD64)
    GetMlasPlatform().ComputeExpF32Kernel(Input, Output, N);
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_TARGET_LARCH64`

```

#if defined(MLAS_TARGET_AMD64) || defined(MLAS_TARGET_LARCH64)
        float Maximum = GetMlasPlatform().ReduceMaximumF32Kernel(Input, D);
```

[↑ Back to docs](compute_cpp_docs.md)

### `MLAS_THREADPOOL`

```
    bool LogSoftmax,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](compute_cpp_docs.md)

### `Max`

```
    int32_t MinimumExponent;
    int32_t MaximumExponent;
} MlasExpConstants = {
```

[↑ Back to docs](compute_cpp_docs.md)

### `Maximum`

```
    int32_t MinimumExponent;
    int32_t MaximumExponent;
} MlasExpConstants = {
```

[↑ Back to docs](compute_cpp_docs.md)

### `MaximumExponent`

```
    int32_t MinimumExponent;
    int32_t MaximumExponent;
} MlasExpConstants = {
```

[↑ Back to docs](compute_cpp_docs.md)

### `MaximumVector0`

```

        MLAS_FLOAT32X4 MaximumVector0 = MlasBroadcastFloat32x4(Maximum);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MaximumVector1`

```

            MLAS_FLOAT32X4 MaximumVector1 = MaximumVector0;
            MLAS_FLOAT32X4 MaximumVector2 = MaximumVector0;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MaximumVector2`

```
            MLAS_FLOAT32X4 MaximumVector1 = MaximumVector0;
            MLAS_FLOAT32X4 MaximumVector2 = MaximumVector0;
            MLAS_FLOAT32X4 Max...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MaximumVector3`

```
            MLAS_FLOAT32X4 MaximumVector2 = MaximumVector0;
            MLAS_FLOAT32X4 MaximumVector3 = MaximumVector0;

```

[↑ Back to docs](compute_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `Min`

```
    float poly_56;
    int32_t MinimumExponent;
    int32_t MaximumExponent;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MinimumElementsPerThread`

```

    constexpr size_t MinimumElementsPerThread = 16384;

```

[↑ Back to docs](compute_cpp_docs.md)

### `MinimumExponent`

```
    float poly_56;
    int32_t MinimumExponent;
    int32_t MaximumExponent;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MinimumVector0`

```
        MLAS_FLOAT32X4 MaximumVector0 = MlasBroadcastFloat32x4(tmp_max);
        MLAS_FLOAT32X4 MinimumVector0 = MlasBroadcastFloat32x4(tmp_min);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MinimumVector1`

```

            MLAS_FLOAT32X4 MinimumVector1 = MinimumVector0;
            MLAS_FLOAT32X4 MinimumVector2 = MinimumVector0;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MinimumVector2`

```
            MLAS_FLOAT32X4 MinimumVector1 = MinimumVector0;
            MLAS_FLOAT32X4 MinimumVector2 = MinimumVector0;
            MLAS_FLOAT32X4 Min...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MinimumVector3`

```
            MLAS_FLOAT32X4 MinimumVector2 = MinimumVector0;
            MLAS_FLOAT32X4 MinimumVector3 = MinimumVector0;

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasAddFloat32x4`

```

    Vector = MlasAddFloat32x4(Vector, NegativeMaximumVector);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasAddInt32x4`

```
    overflow = MlasSubtractInt32x4(overflow, normal);
    overflow = MlasAddInt32x4(overflow, MaximumExponent);
    normal = MlasAddInt32x4(normal, Ma...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasBroadcastFloat32x4`

```

    const auto RoundingBias = MlasBroadcastFloat32x4(MlasExpConstants.RoundingBias);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasBroadcastInt32x4`

```

    const auto MinimumExponent = MlasBroadcastInt32x4(MlasExpConstants.MinimumExponent);
    const auto MaximumExponent = MlasBroadcastInt32x4(MlasEx...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasClampFloat32x4`

```
{
    Vector = MlasClampFloat32x4(Vector, MlasExpConstants.LowerRange, MlasExpConstants.UpperRange);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeErf`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeExp`

```
MLAS_FLOAT32X4
MlasComputeExpVector(
    MLAS_FLOAT32X4 Vector
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeExpF32Kernel`

```
MLASCALL
MlasComputeExpF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeExpVector`

```
MLAS_FLOAT32X4
MlasComputeExpVector(
    MLAS_FLOAT32X4 Vector
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeLogSoftmaxOutputF32Kernel`

```
MLASCALL
MlasComputeLogSoftmaxOutputF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeSoftmax`

```
MLASCALL
MlasComputeSoftmaxOutputF32Kernel(
    float* Output,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeSoftmaxOutputF32Kernel`

```
MLASCALL
MlasComputeSoftmaxOutputF32Kernel(
    float* Output,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeSoftmaxThreaded`

```
void
MlasComputeSoftmaxThreaded(
    void* Context,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeSumExpF32Kernel`

```
MLASCALL
MlasComputeSumExpF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasComputeSumExpVector`

```
MLAS_FLOAT32X4
MlasComputeSumExpVector(
    MLAS_FLOAT32X4 Vector,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasExecuteThreaded`

```

    MlasExecuteThreaded(MlasComputeSoftmaxThreaded, &WorkBlock, ThreadCountN, ThreadPool);
}
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasExpConstants`

```
    int32_t MaximumExponent;
} MlasExpConstants = {
    -103.9720840454f,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasExtractLaneFloat32x4`

```
        Vector = MlasComputeSumExpVector(Vector, NegativeMaximumVector);
        Accumulator += MlasExtractLaneFloat32x4<0>(Vector);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasGetMaximumThreadCount`

```

    ptrdiff_t ThreadCountN = MlasGetMaximumThreadCount(ThreadPool);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasLoadFloat32x4`

```
        if (N >= 4) {
            Vector = MlasLoadFloat32x4(Input);
        } else {
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMaximumFloat32x4`

```
#endif
    Vector = MlasMaximumFloat32x4(MlasBroadcastFloat32x4(MlasExpConstants.LowerRangeSumExp), Vector);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMaximumInt32x4`

```
    normal = MlasMinimumInt32x4(normal, MaximumExponent);
    normal = MlasMaximumInt32x4(normal, MinimumExponent);
#endif
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMinimumF32Value`

```

MLAS_INTERNAL_DATA const float MlasMinimumF32Value = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMinimumFloat32x4`

```

                MinimumVector0 = MlasMinimumFloat32x4(MinimumVector0, InputVector0);
                MinimumVector1 = MlasMinimumFloat32x4(MinimumVec...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMinimumInt32x4`

```
#else
    normal = MlasMinimumInt32x4(normal, MaximumExponent);
    normal = MlasMaximumInt32x4(normal, MinimumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMultiplyAddFloat32x4`

```

    auto biased = MlasMultiplyAddFloat32x4(Vector, MlasExpConstants.Log2Reciprocal, RoundingBias);
    auto m = MlasSubtractFloat32x4(biased, Roundin...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasMultiplyFloat32x4`

```

    Vector = MlasMultiplyFloat32x4(Vector, MlasReinterpretAsFloat32x4(overflow));
    p = MlasMultiplyAddFloat32x4(p, Vector, MlasReinterpretAsFloat3...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasPartitionWork`

```

    MlasPartitionWork(Index, WorkBlock->ThreadCountN, WorkBlock->N, &n, &CountN);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReduceAddFloat32x4`

```

        Accumulator = MlasReduceAddFloat32x4(AccumulatorVector);
    }
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReduceMaximumF32Kernel`

```
MLASCALL
MlasReduceMaximumF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReduceMaximumFloat32x4`

```

        Maximum = MlasReduceMaximumFloat32x4(MaximumVector0);
    }
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReduceMinimumFloat32x4`

```

        tmp_min = MlasReduceMinimumFloat32x4(MinimumVector0);
        tmp_max = MlasReduceMaximumFloat32x4(MaximumVector0);
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReduceMinimumMaximumF32Kernel`

```
MLASCALL
MlasReduceMinimumMaximumF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReinterpretAsFloat32x4`

```

    Vector = MlasMultiplyFloat32x4(Vector, MlasReinterpretAsFloat32x4(overflow));
    p = MlasMultiplyAddFloat32x4(p, Vector, MlasReinterpretAsFloat3...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasReinterpretAsInt32x4`

```

    auto overflow = MlasShiftLeftInt32x4<23>(MlasReinterpretAsInt32x4(biased));
    auto normal = overflow;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasShiftLeftInt32x4`

```

    auto overflow = MlasShiftLeftInt32x4<23>(MlasReinterpretAsInt32x4(biased));
    auto normal = overflow;
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasStoreFloat32x4`

```

            MlasStoreFloat32x4(Output, Vector);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasStoreLaneFloat32x4`

```

            MlasStoreLaneFloat32x4<0>(Output, Vector);

```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasSubtractFloat32x4`

```
    auto biased = MlasMultiplyAddFloat32x4(Vector, MlasExpConstants.Log2Reciprocal, RoundingBias);
    auto m = MlasSubtractFloat32x4(biased, Rounding...
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasSubtractInt32x4`

```
#endif
    overflow = MlasSubtractInt32x4(overflow, normal);
    overflow = MlasAddInt32x4(overflow, MaximumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `MlasZeroFloat32x4`

```

        MLAS_FLOAT32X4 AccumulatorVector = MlasZeroFloat32x4();

```

[↑ Back to docs](compute_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](compute_cpp_docs.md)

### `max`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `maximum`

```

    NegativeMaximumVector - Supplies the broadcasted negative maximum
        value that is added to each element before computing the exponential
```

[↑ Back to docs](compute_cpp_docs.md)

### `merged`

```
    // the final result using the above scaling factors. The final term of
    // the polynomial (poly_6=1.0f) is merged as the multiply/add of the
  ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `merges`

```

    This merges ideas from multiple vectorized expf() implementations:

```

[↑ Back to docs](compute_cpp_docs.md)

### `min`

```
    // instead.
    normal = _mm_min_epi16(normal, MaximumExponent);
    normal = _mm_max_epi16(normal, MinimumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `minimum`

```
    // operation. Limit the number of threads to the number of rows and try to
    // keep each thread processing a minimum number of elements before ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `miscellaneous`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](compute_cpp_docs.md)

### `module`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `more`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)

### `multiple`

```

    This merges ideas from multiple vectorized expf() implementations:

```

[↑ Back to docs](compute_cpp_docs.md)

### `multiply`

```
    // the final result using the above scaling factors. The final term of
    // the polynomial (poly_6=1.0f) is merged as the multiply/add of the
  ...
```

[↑ Back to docs](compute_cpp_docs.md)


## N

### `NaN`

```
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
#endif
```

[↑ Back to docs](compute_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](compute_cpp_docs.md)

### `NegativeMaximum`

```
    MLAS_FLOAT32X4 Vector,
    MLAS_FLOAT32X4 NegativeMaximumVector
    )
```

[↑ Back to docs](compute_cpp_docs.md)

### `NegativeMaximumVector`

```
    MLAS_FLOAT32X4 Vector,
    MLAS_FLOAT32X4 NegativeMaximumVector
    )
```

[↑ Back to docs](compute_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](compute_cpp_docs.md)

### `Normalize`

```
            //
            // Normalize the softmax output.
            //
```

[↑ Back to docs](compute_cpp_docs.md)

### `narrower`

```

    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.
```

[↑ Back to docs](compute_cpp_docs.md)

### `needed`

```
    // from above. To cover the entire single precision floating point range,
    // two scaling factors are needed to handle exponents [-150, 128].
 ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `negated`

```
    //
    // N.B. For each of use by the assembly kernels, this value has been negated
    // so add the value instead.
```

[↑ Back to docs](compute_cpp_docs.md)

### `negative`

```

    NegativeMaximumVector - Supplies the broadcasted negative maximum
        value that is added to each element before computing the exponential
```

[↑ Back to docs](compute_cpp_docs.md)

### `newer`

```
    base instruction set (typically SSE2) while assembly implementations target
    newer instruction sets (such as FMA3).

```

[↑ Back to docs](compute_cpp_docs.md)

### `next`

```
        //
        // Prefetch the next row of the input buffer.
        //
```

[↑ Back to docs](compute_cpp_docs.md)

### `normal`

```
    auto overflow = MlasShiftLeftInt32x4<23>(MlasReinterpretAsInt32x4(biased));
    auto normal = overflow;
#if defined(MLAS_SSE2_INTRINSICS)
```

[↑ Back to docs](compute_cpp_docs.md)

### `not`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `nullptr`

```

            if (Output != nullptr) {
                MlasStoreFloat32x4(Output, Vector0);
```

[↑ Back to docs](compute_cpp_docs.md)

### `number`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](compute_cpp_docs.md)

### `numeric_limits`

```

MLAS_INTERNAL_DATA const float MlasMinimumF32Value = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](compute_cpp_docs.md)

### `nvidia`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)


## O

### `Optionally`

```

    Output - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() results....
```

[↑ Back to docs](compute_cpp_docs.md)

### `Our`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Output`

```
    const float* Input;
    float* Output;
    size_t N;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Overflow`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `object`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](compute_cpp_docs.md)

### `of`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `operate`

```

    Vector - Supplies the values to operate on.

```

[↑ Back to docs](compute_cpp_docs.md)

### `operation`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `operations`

```
    // from above. The effective range of this function is smaller than
    // MlasComputeExp to reduce the number of operations.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `order`

```
    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.

```

[↑ Back to docs](compute_cpp_docs.md)

### `original`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `output`

```

    Output - Supplies the output buffer.

```

[↑ Back to docs](compute_cpp_docs.md)

### `overflow`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)


## P

### `PMAXSD`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `PMAXSW`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `PMINSD`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `PMINSW`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Parameters`

```
    size_t N,
    const float* Parameters
    )
```

[↑ Back to docs](compute_cpp_docs.md)

### `Partition`

```
    //
    // Partition the operation along the N dimension.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `Prefetch`

```
        //
        // Prefetch the next row of the input buffer.
        //
```

[↑ Back to docs](compute_cpp_docs.md)

### `parallelism`

```
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
        //
```

[↑ Back to docs](compute_cpp_docs.md)

### `parameters`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `per`

```
    float LowerRange;
    float UpperRange;
    float LowerRangeSumExp;
```

[↑ Back to docs](compute_cpp_docs.md)

### `performance`

```

            https://forums.developer.nvidia.com/t/a-more-accurate-performance-competitive-implementation-of-expf/47528/5

```

[↑ Back to docs](compute_cpp_docs.md)

### `pieces`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `place`

```

    N.B. This implementation supports in place updates of the output buffer.

```

[↑ Back to docs](compute_cpp_docs.md)

### `platform`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `point`

```
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating point rang...
```

[↑ Back to docs](compute_cpp_docs.md)

### `pointer`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_0`

```
    float Log2Low;
    float poly_0;
    float poly_1;
```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_1`

```
    float poly_0;
    float poly_1;
    float poly_2;
```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_2`

```
    float poly_1;
    float poly_2;
    float poly_3;
```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_3`

```
    float poly_2;
    float poly_3;
    float poly_4;
```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_4`

```
    float poly_3;
    float poly_4;
    float poly_56;
```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_56`

```
    float poly_4;
    float poly_56;
    int32_t MinimumExponent;
```

[↑ Back to docs](compute_cpp_docs.md)

### `poly_6`

```
    // the final result using the above scaling factors. The final term of
    // the polynomial (poly_6=1.0f) is merged as the multiply/add of the
  ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `polynomial`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `polynomials`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `pool`

```

    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.
```

[↑ Back to docs](compute_cpp_docs.md)

### `post`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `precision`

```
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating point rang...
```

[↑ Back to docs](compute_cpp_docs.md)

### `process`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](compute_cpp_docs.md)

### `processing`

```
    // operation. Limit the number of threads to the number of rows and try to
    // keep each thread processing a minimum number of elements before ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `produce`

```

    This routine implements the generic kernel to produce the final output for
    the softmax operation.
```

[↑ Back to docs](compute_cpp_docs.md)

### `propagates`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
```

[↑ Back to docs](compute_cpp_docs.md)

### `ptrdiff_t`

```
struct MLAS_SOFTMAX_WORK_BLOCK {
    ptrdiff_t ThreadCountN;
    bool LogSoftmax;
```

[↑ Back to docs](compute_cpp_docs.md)


## Q

### `questions`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)


## R

### `Range`

```
MLAS_INTERNAL_DATA const struct {
    float LowerRange;
    float UpperRange;
```

[↑ Back to docs](compute_cpp_docs.md)

### `ReduceMaximumF32Kernel`

```
MLASCALL
MlasReduceMaximumF32Kernel(
    const float* Input,
```

[↑ Back to docs](compute_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](compute_cpp_docs.md)

### `Returns`

```

    Returns the exponential function of the input.

```

[↑ Back to docs](compute_cpp_docs.md)

### `RoundingBias`

```
    float UpperRangeSumExp;
    float RoundingBias;
    float Log2Reciprocal;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](compute_cpp_docs.md)

### `range`

```
        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776] ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `reconstruct`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `reconstruction`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `reduce`

```
    //
    // Range reduction of the input by computing "(2 ^ m) * exp(reduced)".
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `reduced`

```
    //
    // Range reduction of the input by computing "(2 ^ m) * exp(reduced)".
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `reduction`

```
    //
    // Range reduction of the input by computing "(2 ^ m) * exp(reduced)".
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `reference`

```
    // the polynomial (poly_6=1.0f) is merged as the multiply/add of the
    // overflow exponent (reference XNNPACK).
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `refined`

```

        2.  The author of the answer further refined the polynomials at:

```

[↑ Back to docs](compute_cpp_docs.md)

### `refinement`

```

        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776]...
```

[↑ Back to docs](compute_cpp_docs.md)

### `required`

```
        the output buffer is used to store the intermediate exp() results. When
        used for LogSoftmax, the intermediate exp() results are not re...
```

[↑ Back to docs](compute_cpp_docs.md)

### `requires`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `result`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)

### `results`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)

### `return`

```

    return p;
}
```

[↑ Back to docs](compute_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](compute_cpp_docs.md)

### `rounded`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)

### `routine`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `routines`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `row`

```

    This function handles a narrower range of inputs compared to
    MlasComputeExpVector in order to improve efficiency.
```

[↑ Back to docs](compute_cpp_docs.md)

### `rows`

```

    N - Supplies the number of rows to process.

```

[↑ Back to docs](compute_cpp_docs.md)


## S

### `SSE`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)

### `SSE2`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Scale`

```
{
    const float Scale = Parameters[0];

```

[↑ Back to docs](compute_cpp_docs.md)

### `ScaleVector`

```

    const MLAS_FLOAT32X4 ScaleVector = MlasBroadcastFloat32x4(Scale);

```

[↑ Back to docs](compute_cpp_docs.md)

### `Softmax`

```
    ptrdiff_t ThreadCountN;
    bool LogSoftmax;
    const float* Input;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Stack`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Subtract`

```
    auto biased = MlasMultiplyAddFloat32x4(Vector, MlasExpConstants.Log2Reciprocal, RoundingBias);
    auto m = MlasSubtractFloat32x4(biased, Rounding...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Supplies`

```

    Vector - Supplies the values to operate on.

```

[↑ Back to docs](compute_cpp_docs.md)

### `scale`

```
    // Compute the polynomial approximation of exp(reduced) and reconstruct
    // the final result using the above scale factor.
    //
```

[↑ Back to docs](compute_cpp_docs.md)

### `scaling`

```
    //
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating poi...
```

[↑ Back to docs](compute_cpp_docs.md)

### `second`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
```

[↑ Back to docs](compute_cpp_docs.md)

### `segment`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `segments`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `set`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `sets`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `should`

```
    //
    // The value should already be negative or equal to zero as every value has
    // been reduced by the maximum value.
```

[↑ Back to docs](compute_cpp_docs.md)

### `shuffle`

```
#if defined(MLAS_SSE2_INTRINSICS)
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for th...
```

[↑ Back to docs](compute_cpp_docs.md)

### `similar`

```
            splitting the step of exponent reconstruction into two pieces. This
            yields results similar to an AVX512 implementation using V...
```

[↑ Back to docs](compute_cpp_docs.md)

### `single`

```
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating point rang...
```

[↑ Back to docs](compute_cpp_docs.md)

### `size`

```
    float* Output;
    size_t N;
    size_t D;
```

[↑ Back to docs](compute_cpp_docs.md)

### `size_t`

```
    float* Output;
    size_t N;
    size_t D;
```

[↑ Back to docs](compute_cpp_docs.md)

### `sizeof`

```
    constexpr size_t CacheLineSize = 64;
    constexpr size_t ElementsPerCacheLine = CacheLineSize / sizeof(float);
#endif
```

[↑ Back to docs](compute_cpp_docs.md)

### `smaller`

```
    // Compute the scaling factor used to reconstruct the "(2 ^ m)" value
    // from above. The effective range of this function is smaller than
    ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `softmax`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `specialized`

```
        // N.B. The extra code size is not worth the benefit for SSE2 as the
        // MLAS_TARGET_AMD64 build already has specialized AVX2/AVX512F k...
```

[↑ Back to docs](compute_cpp_docs.md)

### `specific`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `splitting`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `stackoverflow`

```

            https://stackoverflow.com/questions/35148198/efficient-faithfully-rounded-implementation-of-error-function-erff

```

[↑ Back to docs](compute_cpp_docs.md)

### `std`

```

MLAS_INTERNAL_DATA const float MlasMinimumF32Value = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](compute_cpp_docs.md)

### `step`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `store`

```
    Output - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() results. ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `struct`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `such`

```
    base instruction set (typically SSE2) while assembly implementations target
    newer instruction sets (such as FMA3).

```

[↑ Back to docs](compute_cpp_docs.md)

### `sum`

```

    This routine implements the generic kernel for the sum of exponential
    functions.
```

[↑ Back to docs](compute_cpp_docs.md)

### `supplied`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `supplies`

```

    Output - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() results....
```

[↑ Back to docs](compute_cpp_docs.md)

### `support`

```

    N.B. This implementation supports in place updates of the output buffer.

```

[↑ Back to docs](compute_cpp_docs.md)

### `supports`

```

    N.B. This implementation supports in place updates of the output buffer.

```

[↑ Back to docs](compute_cpp_docs.md)


## T

### `TODO`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // TODO: Use std::hardware_constructive_interference_size
    constexpr size_t CacheLineSize = 64;
```

[↑ Back to docs](compute_cpp_docs.md)

### `The`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `This`

```

    This module implements miscellaneous computation routines.

```

[↑ Back to docs](compute_cpp_docs.md)

### `ThreadCountN`

```
struct MLAS_SOFTMAX_WORK_BLOCK {
    ptrdiff_t ThreadCountN;
    bool LogSoftmax;
```

[↑ Back to docs](compute_cpp_docs.md)

### `ThreadId`

```

    ThreadId - Supplies the current index of the threaded operation.

```

[↑ Back to docs](compute_cpp_docs.md)

### `ThreadPool`

```
    bool LogSoftmax,
    MLAS_THREADPOOL* ThreadPool
    )
```

[↑ Back to docs](compute_cpp_docs.md)

### `target`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `targets`

```
    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below targets...
```

[↑ Back to docs](compute_cpp_docs.md)

### `term`

```
    // Compute the polynomial approximation of exp(reduced) and reconstruct
    // the final result using the above scaling factors. The final term of...
```

[↑ Back to docs](compute_cpp_docs.md)

### `than`

```
            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the above...
```

[↑ Back to docs](compute_cpp_docs.md)

### `that`

```
    NegativeMaximumVector - Supplies the broadcasted negative maximum
        value that is added to each element before computing the exponential
   ...
```

[↑ Back to docs](compute_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](compute_cpp_docs.md)

### `these`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)

### `they`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `this`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `thread`

```
// Define the parameters to execute segments of a softmax operation on worker
// threads.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `threaded`

```

    Context - Supplies the pointer to the context for the threaded operation.

```

[↑ Back to docs](compute_cpp_docs.md)

### `threading`

```
    ThreadPool - Supplies the thread pool object to use, else nullptr if the
        base library threading support should be used.

```

[↑ Back to docs](compute_cpp_docs.md)

### `threads`

```
// Define the parameters to execute segments of a softmax operation on worker
// threads.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `tmp_max`

```
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](compute_cpp_docs.md)

### `tmp_min`

```
{
    float tmp_min = std::numeric_limits<float>::max();
    float tmp_max = std::numeric_limits<float>::lowest();
```

[↑ Back to docs](compute_cpp_docs.md)

### `true`

```

    LogSoftmax - Supplies true if this is a log softmax operation, else false
        if this is a softmax operation.
```

[↑ Back to docs](compute_cpp_docs.md)

### `try`

```
    // Compute the number of target threads given the complexity of the softmax
    // operation. Limit the number of threads to the number of rows an...
```

[↑ Back to docs](compute_cpp_docs.md)

### `two`

```
            range of results from [-88.376, 88.376] to [-103.972, 88.776] by
            splitting the step of exponent reconstruction into two pieces...
```

[↑ Back to docs](compute_cpp_docs.md)

### `typically`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)


## U

### `UCRT`

```
            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the above...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Unroll`

```
        //
        // Unroll the loop for architectures that can benefit from improved
        // instruction level parallelism.
```

[↑ Back to docs](compute_cpp_docs.md)

### `UpperRange`

```
    float LowerRange;
    float UpperRange;
    float LowerRangeSumExp;
```

[↑ Back to docs](compute_cpp_docs.md)

### `UpperRangeSumExp`

```
    float LowerRangeSumExp;
    float UpperRangeSumExp;
    float RoundingBias;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Use`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // TODO: Use std::hardware_constructive_interference_size
    constexpr size_t CacheLineSize = 64;
```

[↑ Back to docs](compute_cpp_docs.md)

### `Using`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](compute_cpp_docs.md)

### `until`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `updates`

```

    N.B. This implementation supports in place updates of the output buffer.

```

[↑ Back to docs](compute_cpp_docs.md)

### `upper`

```
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for the upper elements.
            Vect...
```

[↑ Back to docs](compute_cpp_docs.md)

### `usage`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `use`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)

### `used`

```
    //
    // Compute the scaling factors used to reconstruct the "(2 ^ m)" value
    // from above. To cover the entire single precision floating poi...
```

[↑ Back to docs](compute_cpp_docs.md)

### `useful`

```

        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776]...
```

[↑ Back to docs](compute_cpp_docs.md)

### `using`

```
            splitting the step of exponent reconstruction into two pieces. This
            yields results similar to an AVX512 implementation using V...
```

[↑ Back to docs](compute_cpp_docs.md)


## V

### `VSCALEFPS`

```
            splitting the step of exponent reconstruction into two pieces. This
            yields results similar to an AVX512 implementation using V...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Value`

```

MLAS_INTERNAL_DATA const float MlasMinimumF32Value = std::numeric_limits<float>::lowest();

```

[↑ Back to docs](compute_cpp_docs.md)

### `Vector`

```
MLAS_FLOAT32X4
MlasComputeExpVector(
    MLAS_FLOAT32X4 Vector
```

[↑ Back to docs](compute_cpp_docs.md)

### `Vector0`

```

            MLAS_FLOAT32X4 Vector0 = MlasLoadFloat32x4(Input);
            MLAS_FLOAT32X4 Vector1 = MlasLoadFloat32x4(Input + 4);
```

[↑ Back to docs](compute_cpp_docs.md)

### `Vector1`

```
            MLAS_FLOAT32X4 Vector0 = MlasLoadFloat32x4(Input);
            MLAS_FLOAT32X4 Vector1 = MlasLoadFloat32x4(Input + 4);

```

[↑ Back to docs](compute_cpp_docs.md)

### `Vector2`

```
            MLAS_FLOAT32X4 MaximumVector1 = MaximumVector0;
            MLAS_FLOAT32X4 MaximumVector2 = MaximumVector0;
            MLAS_FLOAT32X4 Max...
```

[↑ Back to docs](compute_cpp_docs.md)

### `Vector3`

```
            MLAS_FLOAT32X4 MaximumVector2 = MaximumVector0;
            MLAS_FLOAT32X4 MaximumVector3 = MaximumVector0;

```

[↑ Back to docs](compute_cpp_docs.md)

### `value`

```
            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the above...
```

[↑ Back to docs](compute_cpp_docs.md)

### `values`

```
            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the above...
```

[↑ Back to docs](compute_cpp_docs.md)

### `vector`

```

    This routine computes the exponential function for the supplied vector.

```

[↑ Back to docs](compute_cpp_docs.md)

### `vectorized`

```

    This merges ideas from multiple vectorized expf() implementations:

```

[↑ Back to docs](compute_cpp_docs.md)

### `version`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `versions`

```

    Our usage requires building platform specific versions of the algorithm to
    target different instruction sets. The implementation below target...
```

[↑ Back to docs](compute_cpp_docs.md)

### `void`

```

void
MLASCALL
```

[↑ Back to docs](compute_cpp_docs.md)


## W

### `When`

```

    Output - Optionally supplies the output buffer. When used for Softmax,
        the output buffer is used to store the intermediate exp() results....
```

[↑ Back to docs](compute_cpp_docs.md)

### `WorkBlock`

```
{
    const auto* WorkBlock = (MLAS_SOFTMAX_WORK_BLOCK*)Context;

```

[↑ Back to docs](compute_cpp_docs.md)

### `was`

```
        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Over...
```

[↑ Back to docs](compute_cpp_docs.md)

### `were`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignore...
```

[↑ Back to docs](compute_cpp_docs.md)

### `which`

```

        1.  The original polynomials of expf() are extracted from MlasComputeErf, which
            was based on an answer to the following Stack Ove...
```

[↑ Back to docs](compute_cpp_docs.md)

### `while`

```
    target different instruction sets. The implementation below targets the
    base instruction set (typically SSE2) while assembly implementations t...
```

[↑ Back to docs](compute_cpp_docs.md)

### `work`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `worker`

```
//
// Define the parameters to execute segments of a softmax operation on worker
// threads.
```

[↑ Back to docs](compute_cpp_docs.md)

### `worth`

```
        //
        // N.B. The extra code size is not worth the benefit for SSE2 as the
        // MLAS_TARGET_AMD64 build already has specialized AVX...
```

[↑ Back to docs](compute_cpp_docs.md)

### `written`

```
//
// Bundles the constants for use by kernels written in assembly.
//
```

[↑ Back to docs](compute_cpp_docs.md)


## X

### `XNNPACK`

```

        3.  XNNPACK has a further useful refinement to extend the effective
            range of results from [-88.376, 88.376] to [-103.972, 88.776]...
```

[↑ Back to docs](compute_cpp_docs.md)


## Y

### `yields`

```

            Using these polynomials yields even closer results to the Microsoft
            UCRT version of std::expf() than the values from the abov...
```

[↑ Back to docs](compute_cpp_docs.md)


## Z

### `zero`

```
    // N.B. PMINSD/PMAXSD were not added until SSE 4.1, but the lower 16 bits
    // are zero, so they can be ignored for this computation, so use PMI...
```

[↑ Back to docs](compute_cpp_docs.md)

### `zeroes`

```
            // N.B. SSE2 lacks a broadcast load instruction, so avoid a shuffle
            // and use zeroes for the upper elements.
            Vect...
```

[↑ Back to docs](compute_cpp_docs.md)


## _

### `_mm_load_ss`

```
            // and use zeroes for the upper elements.
            Vector = _mm_load_ss(Input);
#elif defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](compute_cpp_docs.md)

### `_mm_max_epi16`

```
    normal = _mm_min_epi16(normal, MaximumExponent);
    normal = _mm_max_epi16(normal, MinimumExponent);
#elif defined(MLAS_LSX_INTRINSICS)
```

[↑ Back to docs](compute_cpp_docs.md)

### `_mm_min_epi16`

```
    // instead.
    normal = _mm_min_epi16(normal, MaximumExponent);
    normal = _mm_max_epi16(normal, MinimumExponent);
```

[↑ Back to docs](compute_cpp_docs.md)

### `_mm_prefetch`

```
        for (size_t i = 0; i * ElementsPerCacheLine < D; i++) {
            _mm_prefetch((char*)(Input + D) + i * CacheLineSize, _MM_HINT_T0);
       ...
```

[↑ Back to docs](compute_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
