# Keywords Index: mlasi.h

**Source:** `third_party/mlas/lib/mlasi.h`
**Total Keywords:** 500

---


## A

### `A32`

```

    /** ARM Cortex-A32. */
    cpuinfo_uarch_cortex_a32 = 0x00300332,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A35`

```
    cpuinfo_uarch_cortex_a32 = 0x00300332,
    /** ARM Cortex-A35. */
    cpuinfo_uarch_cortex_a35 = 0x00300335,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A53`

```
    cpuinfo_uarch_cortex_a35 = 0x00300335,
    /** ARM Cortex-A53. */
    cpuinfo_uarch_cortex_a53 = 0x00300353,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A55`

```
    cpuinfo_uarch_cortex_a53 = 0x00300353,
    /** ARM Cortex-A55 revision 0 (restricted dual-issue capabilities compared to revision 1+). */
    cpui...
```

[↑ Back to docs](mlasi_h_docs.md)

### `A57`

```
    cpuinfo_uarch_cortex_a55 = 0x00300355,
    /** ARM Cortex-A57. */
    cpuinfo_uarch_cortex_a57 = 0x00300357,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A65`

```
    cpuinfo_uarch_cortex_a57 = 0x00300357,
    /** ARM Cortex-A65. */
    cpuinfo_uarch_cortex_a65 = 0x00300365,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A72`

```
    cpuinfo_uarch_cortex_a65 = 0x00300365,
    /** ARM Cortex-A72. */
    cpuinfo_uarch_cortex_a72 = 0x00300372,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A73`

```
    cpuinfo_uarch_cortex_a72 = 0x00300372,
    /** ARM Cortex-A73. */
    cpuinfo_uarch_cortex_a73 = 0x00300373,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A75`

```
    cpuinfo_uarch_cortex_a73 = 0x00300373,
    /** ARM Cortex-A75. */
    cpuinfo_uarch_cortex_a75 = 0x00300375,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A76`

```
    cpuinfo_uarch_cortex_a75 = 0x00300375,
    /** ARM Cortex-A76. */
    cpuinfo_uarch_cortex_a76 = 0x00300376,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A77`

```
    cpuinfo_uarch_cortex_a76 = 0x00300376,
    /** ARM Cortex-A77. */
    cpuinfo_uarch_cortex_a77 = 0x00300377,
```

[↑ Back to docs](mlasi_h_docs.md)

### `A78`

```
    cpuinfo_uarch_cortex_a77 = 0x00300377,
    /** ARM Cortex-A78. */
    cpuinfo_uarch_cortex_a78 = 0x00300378,
```

[↑ Back to docs](mlasi_h_docs.md)

### `ANDROID_LOG_ERROR`

```
#if defined(__ANDROID__)
    __android_log_print(ANDROID_LOG_ERROR, "mlas", "%s", msg.c_str());
#else
```

[↑ Back to docs](mlasi_h_docs.md)

### `ARM`

```

    // ARM
    bool HasArmNeonDot() const { return has_arm_neon_dot_; }
```

[↑ Back to docs](mlasi_h_docs.md)

### `ARM64`

```

#if defined(MLAS_TARGET_ARM64)
/**
```

[↑ Back to docs](mlasi_h_docs.md)

### `AVX`

```
//
// All of the SGEMM kernels can efficiently handle 16 elements. AVX512F can
// efficiently handle 32 elements, but making this value dynamic is not...
```

[↑ Back to docs](mlasi_h_docs.md)

### `AVX512F`

```
//
// All of the SGEMM kernels can efficiently handle 16 elements. AVX512F can
// efficiently handle 32 elements, but making this value dynamic is not...
```

[↑ Back to docs](mlasi_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](mlasi_h_docs.md)

### `ActualKernelSize`

```
    size_t InputStride,
    size_t ActualKernelSize,
    size_t KernelHeight,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Aligned`

```
void
MlasStoreAlignedFloat32x4(float* Buffer, MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Also`

```
//
// Also define additional standard NEON intrinsics using the MSVC aliases.
//
```

[↑ Back to docs](mlasi_h_docs.md)


## B

### `BUILD_MLAS_NO_ONNXRUNTIME`

```
//
// N.B. BUILD_MLAS_NO_ONNXRUNTIME is used to build MLAS test code outside
// of the ONNX Runtime source tree. OpenMP may or may not be enabled in t...
```

[↑ Back to docs](mlasi_h_docs.md)

### `Bias`

```
    size_t ldc,
    const float* Bias
);
```

[↑ Back to docs](mlasi_h_docs.md)

### `Buffer`

```
    uint32_t NchwcBlockSize;
    uint32_t PreferredBufferAlignment;
    int32_t MaximumThreadCount;
```

[↑ Back to docs](mlasi_h_docs.md)

### `Bug`

```
#if defined(__x86_64__) || defined(__i386__)
#if !defined(signature_VORTEX_ebx) && !defined(signature_NEXGEN_ebx) && !defined(signature_AMD_ebx)//work...
```

[↑ Back to docs](mlasi_h_docs.md)


## C

### `CBLAS_TRANSPOSE`

```
MlasSgemmOperation(
    CBLAS_TRANSPOSE TransA,
    CBLAS_TRANSPOSE TransB,
```

[↑ Back to docs](mlasi_h_docs.md)

### `CPUIDInfo`

```
#include "core/common/cpuid_info.h"
using MLAS_CPUIDINFO = onnxruntime::CPUIDInfo;

```

[↑ Back to docs](mlasi_h_docs.md)

### `Can`

```
 *
 * Copied from python cpuinfo package. Can't use the definition
 * from cpuinfo directly as it causes lots of compilation issues
```

[↑ Back to docs](mlasi_h_docs.md)

### `Channels`

```
    size_t StrideWidth,
    size_t InputChannels,
    size_t FilterCount,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Clear`

```

    *Dst &= Mask; // Clear 4-bit lane
    *Dst |= static_cast<uint8_t>((Value & 0xF) << Shift); // Set 4-bit lane
```

[↑ Back to docs](mlasi_h_docs.md)

### `ColumnSumVector`

```
    const int32_t* RowSumVector,
    const int32_t* ColumnSumVector,
    const int32_t* ZeroPointB,
```

[↑ Back to docs](mlasi_h_docs.md)

### `ComputeExpF32Kernel`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasErfKernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32Kernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ComputeLogSoftmaxOutputF32Kernel`

```
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelLasx;
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeLogSoft...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ComputeSoftmaxOutputF32Kernel`

```
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelLasx;
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelLas...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ComputeSumExpF32Kernel`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasTanhKernel;
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasComputeSumExpF32Kernel;
    MLAS_COMPUTE_SOFTMAX_OUTPUT_F...
```

[↑ Back to docs](mlasi_h_docs.md)

### `Context`

```
(MLAS_THREADED_ROUTINE)(
    void* Context,
    ptrdiff_t Index
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvDepthwiseFloatKernel`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLSX;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLSX;
    MLAS_CONV_POINTWISE_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvDepthwiseS8S8Kernel`

```
    MLAS_QUANT_KERNEL<uint8_t, uint8_t>::DepthwiseKernel* ConvDepthwiseU8U8Kernel;
    MLAS_QUANT_KERNEL<int8_t, int8_t>::DepthwiseKernel* ConvDepthwi...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvDepthwiseS8U8Kernel`

```
    MLAS_QUANT_KERNEL<int8_t, int8_t>::DepthwiseKernel* ConvDepthwiseS8S8Kernel;
    MLAS_QUANT_KERNEL<int8_t, uint8_t>::DepthwiseKernel* ConvDepthwis...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvDepthwiseU8S8Kernel`

```

    MLAS_QUANT_KERNEL<uint8_t, int8_t>::DepthwiseKernel* ConvDepthwiseU8S8Kernel;
    MLAS_QUANT_KERNEL<uint8_t, uint8_t>::DepthwiseKernel* ConvDepth...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvDepthwiseU8U8Kernel`

```
    MLAS_QUANT_KERNEL<uint8_t, int8_t>::DepthwiseKernel* ConvDepthwiseU8S8Kernel;
    MLAS_QUANT_KERNEL<uint8_t, uint8_t>::DepthwiseKernel* ConvDepthw...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvNchwFloatKernel`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelLasx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcF...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvNchwcFloatKernel`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLSX;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvPointwiseFloatKernel`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLSX;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLSX;
    MLAS_C...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvSymS8S8Dispatch`

```
    const MLAS_CONV_SYM_DISPATCH* ConvSymU8S8Dispatch{nullptr};
    const MLAS_CONV_SYM_DISPATCH* ConvSymS8S8Dispatch{nullptr};

```

[↑ Back to docs](mlasi_h_docs.md)

### `ConvSymU8S8Dispatch`

```

    const MLAS_CONV_SYM_DISPATCH* ConvSymU8S8Dispatch{nullptr};
    const MLAS_CONV_SYM_DISPATCH* ConvSymS8S8Dispatch{nullptr};
```

[↑ Back to docs](mlasi_h_docs.md)

### `Copied`

```
 *
 * Copied from python cpuinfo package. Can't use the definition
 * from cpuinfo directly as it causes lots of compilation issues
```

[↑ Back to docs](mlasi_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Cortex`

```

    /** ARM Cortex-A32. */
    cpuinfo_uarch_cortex_a32 = 0x00300332,
```

[↑ Back to docs](mlasi_h_docs.md)

### `CountK`

```
    float* C,
    size_t CountK,
    size_t CountM,
```

[↑ Back to docs](mlasi_h_docs.md)

### `CountM`

```
    size_t CountK,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](mlasi_h_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Cross`

```
//
// Cross-platform wrappers for 32-bit vector intrinsics.
//
```

[↑ Back to docs](mlasi_h_docs.md)


## D

### `DECLSPEC_ALIGN`

```
#ifdef _WIN32
#define MLAS_DECLSPEC_ALIGN(variable, alignment) DECLSPEC_ALIGN(alignment) variable
#else
```

[↑ Back to docs](mlasi_h_docs.md)

### `Define`

```
//
// Define MLAS_FP16
//
```

[↑ Back to docs](mlasi_h_docs.md)

### `DegreeOfParallelism`

```
#else
    return onnxruntime::concurrency::ThreadPool::DegreeOfParallelism(ThreadPool);
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `DepthwiseKernel`

```
    void
    (MLASCALL DepthwiseKernel)(
        const InputType* const* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `DilatedInputWidth`

```
    size_t InputWidth,
    size_t DilatedInputWidth,
    size_t OutputCountLeftPad,
```

[↑ Back to docs](mlasi_h_docs.md)

### `DilationWidth`

```
    size_t StrideWidth,
    size_t DilationWidth,
    size_t FilterCount,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Distribute`

```
/**
 * @brief Distribute multiple iterations of work over a thread pool if supported
 *
```

[↑ Back to docs](mlasi_h_docs.md)

### `Don`

```
#elif defined(MLAS_VSX_INTRINSICS)
    // Don't use vec_max to avoid undefined behavior if NAN
    return vec_sel(Vector2, Vector1, vec_cmpgt(Vector1,...
```

[↑ Back to docs](mlasi_h_docs.md)

### `Dst`

```
    const uint8_t Mask = static_cast<uint8_t>(0xF0 >> Shift);
    uint8_t* Dst = &Output[OutputIndex];

```

[↑ Back to docs](mlasi_h_docs.md)


## E

### `Either`

```
    const size_t NibbleIndex = ElemIndex & 0x1; // which 4-bit elem in the byte
    const uint8_t Shift = static_cast<uint8_t>(NibbleIndex << 2); // E...
```

[↑ Back to docs](mlasi_h_docs.md)

### `ElemIndex`

```
void
MlasSetInt4Element(uint8_t* Output, size_t ElemIndex, UnpackedType Value)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `Environment`

```
//
// Environment information class.
//
```

[↑ Back to docs](mlasi_h_docs.md)

### `ErfKernelRoutine`

```
    MLAS_POOL_FLOAT_KERNEL* PoolFloatKernel[MlasPoolingKindCount];
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL* ErfKernelRoutine;
    MLAS_QLINEAR_BINARY_OP_S...
```

[↑ Back to docs](mlasi_h_docs.md)


## F

### `FP16_SIZE`

```

static_assert(sizeof(MLAS_FP16) == FP16_SIZE);

```

[↑ Back to docs](mlasi_h_docs.md)

### `Filter`

```
    const float* Input,
    const float* Filter,
    float* Output,
```

[↑ Back to docs](mlasi_h_docs.md)

### `FilterCount`

```
    size_t DilationWidth,
    size_t FilterCount,
    size_t InputStride,
```

[↑ Back to docs](mlasi_h_docs.md)

### `FilterStride`

```
    size_t InputStride,
    size_t FilterStride,
    size_t OutputStride,
```

[↑ Back to docs](mlasi_h_docs.md)

### `FilterType`

```

template<typename InputType, typename FilterType>
struct MLAS_QUANT_KERNEL
```

[↑ Back to docs](mlasi_h_docs.md)

### `FilterZeroPoint`

```
        const FilterType* Filter,
        FilterType FilterZeroPoint,
        int32_t* Output,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Float`

```
{
struct MLFloat16 {
    uint16_t val{0};
```

[↑ Back to docs](mlasi_h_docs.md)

### `FloatValue`

```
MlasBitsOfFp32(
    float FloatValue
    )
```

[↑ Back to docs](mlasi_h_docs.md)

### `FpQ4GemmDispatch`

```

extern const MLAS_FPQ4GEMM_DISPATCH MlasFpQ4GemmDispatchAvx512;

```

[↑ Back to docs](mlasi_h_docs.md)


## G

### `GCC`

```
#if defined(__GNUC__) && __GNUC__ >= 12
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wmaybe-uninitialized"  // GCC 12 warns about unin...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GEMM`

```

#define MLAS_SGEMM_STRIDEN                          128
#define MLAS_SGEMM_STRIDEK                          128
```

[↑ Back to docs](mlasi_h_docs.md)

### `GEN_INT32X4`

```
#elif defined(MLAS_LSX_INTRINSICS)
    typedef int32_t GEN_INT32X4 __attribute__ ((vector_size(16)));
    return __builtin_shuffle(Vector1, Vector2, G...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmDoubleKernel`

```
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx512F;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelSse;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDouble...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmFloatKernel`

```
#if defined(MLAS_TARGET_AMD64_IX86)
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelSse;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx;
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmS8S8Dispatch`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUdot;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSdot;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmU8S8Dispatch`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchLSX;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchSse41;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmU8S8Kernel`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx2;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx2;
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmU8U8Dispatch`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAvx2;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8U8DispatchAvx2;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmU8U8Kernel`

```
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvxVnni;
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8KernelAvx2;
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8KernelAvx...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemmU8X8Dispatch`

```

extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchSse;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchLSX;
```

[↑ Back to docs](mlasi_h_docs.md)

### `GemvU8S8Kernel`

```
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx2;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx2;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx512...
```

[↑ Back to docs](mlasi_h_docs.md)

### `GetCPUIDInfo`

```
   public:
    static const MLASCPUIDInfo& GetCPUIDInfo()
    {
```

[↑ Back to docs](mlasi_h_docs.md)

### `GetCoreUarch`

```

    int32_t GetCoreUarch(uint32_t coreId) const { return -1; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `GetCurrentCoreIdx`

```

    uint32_t GetCurrentCoreIdx() const { return 0xFFFFFFFF; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `GetCurrentUarch`

```

    int32_t GetCurrentUarch() const { return -1; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `GetMlasPlatform`

```
inline
MLAS_PLATFORM& GetMlasPlatform(){
    static MLAS_PLATFORM MlasPlatform;
```

[↑ Back to docs](mlasi_h_docs.md)


## H

### `HasArmNeonDot`

```
    // ARM
    bool HasArmNeonDot() const { return has_arm_neon_dot_; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `HasArmNeon_BF16`

```

    bool HasArmNeon_BF16() const { return has_arm_neon_bf16_; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `HasArmNeon_I8MM`

```

    bool HasArmNeon_I8MM() const { return has_arm_neon_i8mm_; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `HasArmSVE_I8MM`

```

    bool HasArmSVE_I8MM() const { return has_arm_sve_i8mm_; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `HasFp16VectorAcceleration`

```

    bool HasFp16VectorAcceleration() const { return has_fp16_; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `Helpers`

```
//
// Helpers to cast a floating point type to and from an integer bit format.
//
```

[↑ Back to docs](mlasi_h_docs.md)


## I

### `IDs`

```
/**
 * @brief IDs for cpu microarchitectures.
 *
```

[↑ Back to docs](mlasi_h_docs.md)

### `INT4`

```
//
// Utilities for INT4 quantization.
//
```

[↑ Back to docs](mlasi_h_docs.md)

### `Ignored`

```
 *
 * @param ThreadPool [IN]          Optional thread pool. Ignored when using OpenMP
 * @param Iterations [IN]          Total number of iterations
```

[↑ Back to docs](mlasi_h_docs.md)

### `Index`

```
    void* Context,
    ptrdiff_t Index
    );
```

[↑ Back to docs](mlasi_h_docs.md)

### `Index0`

```

template<unsigned Index0, unsigned Index1, unsigned Index2, unsigned Index3>
MLAS_FORCEINLINE
```

[↑ Back to docs](mlasi_h_docs.md)

### `Index1`

```

template<unsigned Index0, unsigned Index1, unsigned Index2, unsigned Index3>
MLAS_FORCEINLINE
```

[↑ Back to docs](mlasi_h_docs.md)

### `Index2`

```

template<unsigned Index0, unsigned Index1, unsigned Index2, unsigned Index3>
MLAS_FORCEINLINE
```

[↑ Back to docs](mlasi_h_docs.md)

### `Index3`

```

template<unsigned Index0, unsigned Index1, unsigned Index2, unsigned Index3>
MLAS_FORCEINLINE
```

[↑ Back to docs](mlasi_h_docs.md)

### `Input`

```
(MLASCALL MLAS_CONV_FLOAT_KERNEL)(
    const float* Input,
    const float* Filter,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputA`

```
(MLASCALL MLAS_QLINEAR_BINARY_OP_S8_KERNEL)(
    const int8_t* InputA,
    float ScaleA,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputB`

```
    size_t KernelWidth,
    const float* InputBase,
    size_t InputWidth,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputBase`

```
    size_t KernelWidth,
    const float* InputBase,
    size_t InputWidth,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputChannels`

```
    size_t StrideWidth,
    size_t InputChannels,
    size_t FilterCount,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputStride`

```
    size_t FilterCount,
    size_t InputStride,
    size_t FilterStride,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputType`

```

template<typename InputType, typename FilterType>
struct MLAS_QUANT_KERNEL
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputWidth`

```
    const float* InputBase,
    size_t InputWidth,
    size_t DilatedInputWidth,
```

[↑ Back to docs](mlasi_h_docs.md)

### `InputZeroPoint`

```
        const InputType* const* Input,
        InputType InputZeroPoint,
        const FilterType* Filter,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Int4Traits`

```
template<bool Signed>
struct Int4Traits;

```

[↑ Back to docs](mlasi_h_docs.md)

### `IntegerValue`

```
    union {
        uint32_t IntegerValue;
        float FloatValue;
```

[↑ Back to docs](mlasi_h_docs.md)

### `IsCoreArmv8NarrowLd`

```

    bool IsCoreArmv8NarrowLd(uint32_t coreId) const { return false; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `IsCurrentCoreArmv8NarrowLd`

```

    bool IsCurrentCoreArmv8NarrowLd() const { return false; }

```

[↑ Back to docs](mlasi_h_docs.md)

### `IsScalarB`

```
    size_t N,
    bool IsScalarB
    );
```

[↑ Back to docs](mlasi_h_docs.md)

### `Iterations`

```
    void* Context,
    ptrdiff_t Iterations,
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](mlasi_h_docs.md)


## K

### `KernelFlags`

```
    const float* Bias,
    unsigned KernelFlags
    );
```

[↑ Back to docs](mlasi_h_docs.md)

### `KernelHeight`

```
    size_t OutputStride,
    size_t KernelHeight,
    size_t KernelWidth,
```

[↑ Back to docs](mlasi_h_docs.md)

### `KernelM1Routine`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_SGEMM_KERNEL_M1_ROUTINE* KernelM1Routine;
    MLAS_SGEMM_KERNEL_M1_ROUTINE* KernelM1TransposeBRoutine;
```

[↑ Back to docs](mlasi_h_docs.md)

### `KernelM1TransposeBRoutine`

```
    MLAS_SGEMM_KERNEL_M1_ROUTINE* KernelM1Routine;
    MLAS_SGEMM_KERNEL_M1_ROUTINE* KernelM1TransposeBRoutine;
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_R...
```

[↑ Back to docs](mlasi_h_docs.md)

### `KernelSize`

```
    size_t InputStride,
    size_t ActualKernelSize,
    size_t KernelHeight,
```

[↑ Back to docs](mlasi_h_docs.md)

### `KernelWidth`

```
    size_t KernelHeight,
    size_t KernelWidth,
    const float* InputBase,
```

[↑ Back to docs](mlasi_h_docs.md)


## L

### `LARGE_INTEGER`

```
#else
    LARGE_INTEGER PerformanceCounter;

```

[↑ Back to docs](mlasi_h_docs.md)

### `Lane`

```

template<unsigned Lane>
MLAS_FORCEINLINE
```

[↑ Back to docs](mlasi_h_docs.md)

### `Learning`

```
    This module contains the private data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.

```

[↑ Back to docs](mlasi_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Logic`

```
 * @param Iterations [IN]          Total number of iterations
 * @param Work [IN]                Logic for computing a range of iterations [begin, end...
```

[↑ Back to docs](mlasi_h_docs.md)

### `LogisticKernelRoutine`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL* ComputeExpF32Kernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL* LogisticKernelRoutine;
    MLAS_COMPUTE_UNARY_FLOAT_KER...
```

[↑ Back to docs](mlasi_h_docs.md)

### `LowerRange`

```
MLAS_FLOAT32X4
MlasClampFloat32x4(MLAS_FLOAT32X4 Value, float LowerRange, float UpperRange)
{
```

[↑ Back to docs](mlasi_h_docs.md)


## M

### `MAXPS`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
```

[↑ Back to docs](mlasi_h_docs.md)

### `MINPS`

```
#if defined(MLAS_SSE2_INTRINSICS)
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
```

[↑ Back to docs](mlasi_h_docs.md)

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS`

```

#ifdef MLAS_NO_EXCEPTION
#if defined(__ANDROID__)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLASCALL`

```
size_t
(MLASCALL MLAS_GEMM_FLOAT_KERNEL)(
    const float* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLASCPUIDInfo`

```

class MLASCPUIDInfo
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_AVX2_INTRINSICS`

```
#if defined(__AVX2__)
#define MLAS_AVX2_INTRINSICS
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_AVX_INTRINSICS`

```
#if defined(__AVX__)
#define MLAS_AVX_INTRINSICS
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL)(
    float* Output,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL`

```
float
(MLASCALL MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_COMPUTE_UNARY_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_COMPUTE_UNARY_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_DEPTHWISE_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_CONV_DEPTHWISE_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_CONV_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_PARAMETERS`

```
MlasConvDepthwiseFloat_CHW(
    const MLAS_CONV_PARAMETERS* Parameters,
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_POINTWISE_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_CONV_POINTWISE_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_SYM_DISPATCH`

```

struct MLAS_CONV_SYM_DISPATCH;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

#define MLAS_CONV_SYM_FLAG_INPUT_DIRECT             0x00000001
#define MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE        0x00000002
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
#define MLAS_CONV_SYM_FLAG_INPUT_DIRECT             0x00000001
#define MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE        0x00000002

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CONV_SYM_POST_PROCESS_PARAMS`

```

struct MLAS_CONV_SYM_POST_PROCESS_PARAMS {
    const int32_t* Bias;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_CPUIDINFO`

```
#include "core/common/cpuid_info.h"
using MLAS_CPUIDINFO = onnxruntime::CPUIDInfo;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```
#ifdef _WIN32
#define MLAS_DECLSPEC_ALIGN(variable, alignment) DECLSPEC_ALIGN(alignment) variable
#else
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_DEFAULT_PREFERRED_BUFFER_ALIGNMENT`

```

#define MLAS_DEFAULT_PREFERRED_BUFFER_ALIGNMENT     64

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_DGEMM_STRIDEK`

```
#define MLAS_DGEMM_STRIDEN                          64
#define MLAS_DGEMM_STRIDEK                          128

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_DGEMM_STRIDEN`

```
#define MLAS_SGEMM_PACKED_STRIDEK                   256
#define MLAS_DGEMM_STRIDEN                          64
#define MLAS_DGEMM_STRIDEK             ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_DGEMM_STRIDEN_THREAD_ALIGN`

```
#define MLAS_SGEMM_STRIDEN_THREAD_ALIGN             16
#define MLAS_DGEMM_STRIDEN_THREAD_ALIGN             8
#define MLAS_QGEMM_STRIDEN_THREAD_ALIGN  ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_DGEMM_THREAD_COMPLEXITY`

```
#define MLAS_SGEMM_THREAD_COMPLEXITY                (size_t(64) * size_t(1024))
#define MLAS_DGEMM_THREAD_COMPLEXITY                (size_t(64) * size...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FLOAT32X4`

```
#if defined(MLAS_NEON_INTRINSICS)
typedef float32x4_t MLAS_FLOAT32X4;
typedef int32x4_t MLAS_INT32X4;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FLOAT64X2`

```
#if defined(MLAS_SSE2_INTRINSICS)
typedef __m128d MLAS_FLOAT64X2;
#elif defined(MLAS_VSX_INTRINSICS)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FLOAT64X2_UNSUPPORTED`

```
#else
#define MLAS_FLOAT64X2_UNSUPPORTED
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FMA3_INTRINSICS`

```
#if defined(__FMA__) || (defined(_MSC_VER) && defined(__AVX2__))
#define MLAS_FMA3_INTRINSICS
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FORCEINLINE`

```
#if defined(_MSC_VER)
#define MLAS_FORCEINLINE __forceinline
#else
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FP16`

```
//
// Define MLAS_FP16
//
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_FPQ4GEMM_DISPATCH`

```

struct MLAS_FPQ4GEMM_DISPATCH;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_Float2Half`

```
    explicit constexpr MLFloat16(uint16_t x) : val(x) {}
    explicit MLFloat16(float ff) : val(MLAS_Float2Half(ff)) {}

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMM_DOUBLE_KERNEL`

```
size_t
(MLASCALL MLAS_GEMM_DOUBLE_KERNEL)(
    const double* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMM_FLOAT_KERNEL`

```
size_t
(MLASCALL MLAS_GEMM_FLOAT_KERNEL)(
    const float* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

struct MLAS_GEMM_QUANT_DISPATCH;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMM_U8S8_KERNEL`

```
size_t
(MLASCALL MLAS_GEMM_U8S8_KERNEL)(
    const uint8_t* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMM_U8U8_KERNEL`

```
size_t
(MLASCALL MLAS_GEMM_U8U8_KERNEL)(
    const int16_t* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMV_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_GEMV_FLOAT_KERNEL)(
    const float* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_GEMV_U8S8_KERNEL`

```
size_t
(MLASCALL MLAS_GEMV_U8S8_KERNEL)(
    const uint8_t* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_Half2Float`

```

    float ToFloat() const { return MLAS_Half2Float(val); }

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_INT32X4`

```
typedef float32x4_t MLAS_FLOAT32X4;
typedef int32x4_t MLAS_INT32X4;
#elif defined(MLAS_SSE2_INTRINSICS)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_INTERNAL_DATA`

```
#if defined(_MSC_VER)
#define MLAS_INTERNAL_DATA extern "C"
#else
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_LSX_INTRINSICS`

```
#elif defined(MLAS_TARGET_LARCH64)
#define MLAS_LSX_INTRINSICS
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_MAXIMUM_THREAD_COUNT`

```

#define MLAS_MAXIMUM_THREAD_COUNT                   16

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_NEON32_INTRINSICS`

```
#define MLAS_NEON_INTRINSICS
#define MLAS_NEON32_INTRINSICS
#elif defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_NEON64_INTRINSICS`

```
#define MLAS_NEON_INTRINSICS
#define MLAS_NEON64_INTRINSICS
#elif defined(MLAS_TARGET_POWER)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_NEON_INTRINSICS`

```
#if defined(MLAS_TARGET_ARM)
#define MLAS_NEON_INTRINSICS
#define MLAS_NEON32_INTRINSICS
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_NO_EXCEPTION`

```

#ifdef MLAS_NO_EXCEPTION
#if defined(__ANDROID__)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_PLATFORM`

```

struct MLAS_PLATFORM {

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_POOL_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_POOL_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_Q8Q4GEMM_DISPATCH`

```

struct MLAS_Q8Q4GEMM_DISPATCH;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QGEMM_STRIDEN_THREAD_ALIGN`

```
#define MLAS_DGEMM_STRIDEN_THREAD_ALIGN             8
#define MLAS_QGEMM_STRIDEN_THREAD_ALIGN             16

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QGEMM_THREAD_COMPLEXITY`

```
#define MLAS_DGEMM_THREAD_COMPLEXITY                (size_t(64) * size_t(1024))
#define MLAS_QGEMM_THREAD_COMPLEXITY                65536

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QLINEAR_BINARY_OP_S8_KERNEL`

```
void
(MLASCALL MLAS_QLINEAR_BINARY_OP_S8_KERNEL)(
    const int8_t* InputA,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QLINEAR_BINARY_OP_U8_KERNEL`

```
void
(MLASCALL MLAS_QLINEAR_BINARY_OP_U8_KERNEL)(
    const uint8_t* InputA,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANTIZE_LINEAR_S16_KERNEL`

```
void
(MLASCALL MLAS_QUANTIZE_LINEAR_S16_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANTIZE_LINEAR_S4_KERNEL`

```
void
(MLASCALL MLAS_QUANTIZE_LINEAR_S4_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANTIZE_LINEAR_S8_KERNEL`

```
void
(MLASCALL MLAS_QUANTIZE_LINEAR_S8_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANTIZE_LINEAR_U16_KERNEL`

```
void
(MLASCALL MLAS_QUANTIZE_LINEAR_U16_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANTIZE_LINEAR_U4_KERNEL`

```
void
(MLASCALL MLAS_QUANTIZE_LINEAR_U4_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANTIZE_LINEAR_U8_KERNEL`

```
void
(MLASCALL MLAS_QUANTIZE_LINEAR_U8_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_QUANT_KERNEL`

```
template<typename InputType, typename FilterType>
struct MLAS_QUANT_KERNEL
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL`

```
float
(MLASCALL MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_REDUCE_MINIMUM_MAXIMUM_FLOAT_KERNEL`

```
void
(MLASCALL MLAS_REDUCE_MINIMUM_MAXIMUM_FLOAT_KERNEL)(
    const float* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_ROUNDING_BIAS_MAGIC`

```

#define MLAS_ROUNDING_BIAS_MAGIC                    12582912.f
#define MLAS_ROUNDING_BIAS_MAGIC_BITS               0x4B400000
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_ROUNDING_BIAS_MAGIC_BITS`

```
#define MLAS_ROUNDING_BIAS_MAGIC                    12582912.f
#define MLAS_ROUNDING_BIAS_MAGIC_BITS               0x4B400000

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SBGEMM_FLOAT_KERNEL`

```
#if defined(__aarch64__) && defined(__linux__)
typedef size_t(MLASCALL MLAS_SBGEMM_FLOAT_KERNEL)(
    const float* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SBGEMM_THREAD_COMPLEXITY`

```
#if defined(__aarch64__) && defined(__linux__)
#define MLAS_SBGEMM_THREAD_COMPLEXITY (size_t(64) * size_t(1024))
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_KERNEL_M1_ROUTINE`

```
void
(MLASCALL MLAS_SGEMM_KERNEL_M1_ROUTINE)(
    const float* A,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_PACKED_STRIDEK`

```
#define MLAS_SGEMM_PACKED_STRIDEN                   128
#define MLAS_SGEMM_PACKED_STRIDEK                   256
#define MLAS_DGEMM_STRIDEN            ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_PACKED_STRIDEN`

```
#define MLAS_SGEMM_STRIDEK                          128
#define MLAS_SGEMM_PACKED_STRIDEN                   128
#define MLAS_SGEMM_PACKED_STRIDEK     ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_STRIDEK`

```
#define MLAS_SGEMM_STRIDEN                          128
#define MLAS_SGEMM_STRIDEK                          128
#define MLAS_SGEMM_PACKED_STRIDEN     ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_STRIDEN`

```

#define MLAS_SGEMM_STRIDEN                          128
#define MLAS_SGEMM_STRIDEK                          128
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_STRIDEN_THREAD_ALIGN`

```

#define MLAS_SGEMM_STRIDEN_THREAD_ALIGN             16
#define MLAS_DGEMM_STRIDEN_THREAD_ALIGN             8
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_THREAD_COMPLEXITY`

```

#define MLAS_SGEMM_THREAD_COMPLEXITY                (size_t(64) * size_t(1024))
#define MLAS_DGEMM_THREAD_COMPLEXITY                (size_t(64) * siz...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE`

```
void
(MLASCALL MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE)(
    float* D,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SQNBIT_GEMM_DISPATCH`

```

struct MLAS_SQNBIT_GEMM_DISPATCH;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SSE2_INTRINSICS`

```
#elif defined(MLAS_TARGET_AMD64_IX86)
#define MLAS_SSE2_INTRINSICS
#if defined(__SSE4_1__) || (defined(_MSC_VER) && defined(__AVX__))
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SSE41_INTRINSICS`

```
#if defined(__SSE4_1__) || (defined(_MSC_VER) && defined(__AVX__))
#define MLAS_SSE41_INTRINSICS
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_SYMM_QGEMM_DISPATCH`

```
//
struct MLAS_SYMM_QGEMM_DISPATCH;
extern const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchNeon;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_AMD64`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || \
    defined(MLAS_TARGET_LARCH64)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || \
    defined(MLAS_TARGET_LARCH64)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_ARM`

```

#if defined(MLAS_TARGET_ARM64)
/**
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_ARM64`

```

#if defined(MLAS_TARGET_ARM64)
/**
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_ARM64EC`

```
#define MLAS_NEON32_INTRINSICS
#elif defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_ARM64EC)
#define MLAS_NEON_INTRINSICS
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_LARCH64`

```
#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || \
    defined(MLAS_TARGET_LARCH64)

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_POWER`

```

#if defined(MLAS_TARGET_AMD64_IX86) || defined(MLAS_TARGET_POWER) || \
    defined(MLAS_TARGET_LARCH64)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_WASM`

```
#endif
#if defined(MLAS_TARGET_WASM_SIMD)
#include <wasm_simd128.h>
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_WASM_SCALAR`

```

#if defined(MLAS_TARGET_WASM_SCALAR)

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_TARGET_WASM_SIMD`

```
#endif
#if defined(MLAS_TARGET_WASM_SIMD)
#include <wasm_simd128.h>
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_THREADED_ROUTINE`

```
void
(MLAS_THREADED_ROUTINE)(
    void* Context,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_THREADPOOL`

```
    ptrdiff_t Iterations,
    MLAS_THREADPOOL* ThreadPool
    );
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_THROW_EX`

```

#define MLAS_THROW_EX(ex, what)     \
    do {                            \
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_UINT32X4`

```
typedef __vector int MLAS_INT32X4;
typedef __vector unsigned MLAS_UINT32X4;
#elif defined(MLAS_WASM_SIMD_INTRINSICS)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```

#define MLAS_UNREFERENCED_PARAMETER(parameter) ((void)(parameter))

```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_VSX_INTRINSICS`

```
#elif defined(MLAS_TARGET_POWER)
#define MLAS_VSX_INTRINSICS
#elif defined(MLAS_TARGET_AMD64_IX86)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLAS_WASM_SIMD_INTRINSICS`

```
#elif defined(MLAS_TARGET_WASM_SIMD)
#define MLAS_WASM_SIMD_INTRINSICS
#elif defined(MLAS_TARGET_LARCH64)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MLFloat16`

```
{
struct MLFloat16 {
    uint16_t val{0};
```

[↑ Back to docs](mlasi_h_docs.md)

### `MSVC`

```
//
// Also define additional standard NEON intrinsics using the MSVC aliases.
//
```

[↑ Back to docs](mlasi_h_docs.md)

### `Machine`

```
    This module contains the private data structures and procedure prototypes
    for the Microsoft Machine Learning algebra subprogram library.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Macro`

```
//
// Macro to place variables at a specified alignment.
//
```

[↑ Back to docs](mlasi_h_docs.md)

### `Mask`

```
    const uint8_t Shift = static_cast<uint8_t>(NibbleIndex << 2); // Either 0 or 4
    const uint8_t Mask = static_cast<uint8_t>(0xF0 >> Shift);
    u...
```

[↑ Back to docs](mlasi_h_docs.md)

### `Max`

```
    size_t N,
    const float* NegativeMaximum
    );
```

[↑ Back to docs](mlasi_h_docs.md)

### `MaximumThreadCount`

```
    uint32_t PreferredBufferAlignment;
    int32_t MaximumThreadCount;
#elif defined(MLAS_TARGET_ARM64)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MaximumValue`

```
    float MinimumValue;
    float MaximumValue;
    int32_t OutputZeroPoint;
```

[↑ Back to docs](mlasi_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation.  All rights reserved.

```

[↑ Back to docs](mlasi_h_docs.md)

### `Min`

```
    const float* Input,
    float* Min,
    float* Max,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MinimumValue`

```
    const float* Scale;
    float MinimumValue;
    float MaximumValue;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasAddFloat32x4`

```
MLAS_FLOAT32X4
MlasAddFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasAddInt32x4`

```
MLAS_INT32X4
MlasAddInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasAndFloat32x4`

```
MLAS_FLOAT32X4
MlasAndFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasAndInt32x4`

```
MLAS_INT32X4
MlasAndInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasAndNotFloat32x4`

```
MLAS_FLOAT32X4
MlasAndNotFloat32x4(MLAS_FLOAT32X4 VectorNot, MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasAndNotInt32x4`

```
MLAS_INT32X4
MlasAndNotInt32x4(MLAS_INT32X4 VectorNot, MLAS_INT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasBitsOfFp32`

```
  #pragma warning(push)
  // VC++ suggests we can attempt to make 'MlasBitsOfFp32' constexpr, but it is not valid.
  #pragma warning(disable:26497)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasBlendFloat32x4`

```
MLAS_FLOAT32X4
MlasBlendFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2, MLAS_FLOAT32X4 Selection)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasBlendInt32x4`

```
MLAS_INT32X4
MlasBlendInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2, MLAS_INT32X4 Selection)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasBroadcastFloat32x4`

```
MLAS_FLOAT32X4
MlasBroadcastFloat32x4(float Value)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasBroadcastFloat64x2`

```
MLAS_FLOAT64X2
MlasBroadcastFloat64x2(const double *Value)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasBroadcastInt32x4`

```
MLAS_INT32X4
MlasBroadcastInt32x4(int32_t Value)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasCastToFloat32x4`

```
MLAS_FLOAT32X4
MlasCastToFloat32x4(MLAS_INT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasCastToInt32x4`

```
MLAS_INT32X4
MlasCastToInt32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasClampFloat32x4`

```
MLAS_FLOAT32X4
MlasClampFloat32x4(MLAS_FLOAT32X4 Value, float LowerRange, float UpperRange)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeExpF32Kernel`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasErfKernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32Kernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeExpF32KernelAvx512F`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32KernelFma3;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32KernelAvx512F;
    MLAS_COMPUTE_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeExpF32KernelFma3`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasErfKernelFma3;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32KernelFma3;
    MLAS_COMPUTE_UNARY_FLOAT_K...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeLogSoftmaxOutputF32Kernel`

```
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelLasx;
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeLogSoft...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelAvx`

```
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelAvx;
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeLogSoftm...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelLasx`

```
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelLasx;
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeLogSoft...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeLogisticF32KernelFma3`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32KernelAvx512F;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeLogisticF32KernelFma3;
    MLAS_COM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeSoftmaxOutputF32Kernel`

```
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelLasx;
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelLas...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeSoftmaxOutputF32KernelAvx`

```
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasComputeSumExpF32KernelAvx512F;
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32Kernel...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeSoftmaxOutputF32KernelLasx`

```
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelLasx;
    MLAS_COMPUTE_SOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeSoftmaxOutputF32KernelLas...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeSumExpF32Kernel`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasTanhKernel;
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasComputeSumExpF32Kernel;
    MLAS_COMPUTE_SOFTMAX_OUTPUT_F...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeSumExpF32KernelAvx512F`

```
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasComputeSumExpF32KernelFma3;
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasComputeSumExpF32KernelAvx512F;
    MLAS_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeSumExpF32KernelFma3`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeTanhF32KernelFma3;
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasComputeSumExpF32KernelFma3;
    MLAS_COMPUT...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasComputeTanhF32KernelFma3`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeLogisticF32KernelFma3;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeTanhF32KernelFma3;
    MLAS_COMPU...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernel`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLSX;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLSX;
    MLAS_CONV_POINTWISE_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernelAvx`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelAvx;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelAvx;
    MLAS_CONV_POINTWISE_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernelAvx512F`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelAvx512F;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelAvx512F;
    MLAS_CONV_PO...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernelFma3`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelFma3;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelFma3;
    MLAS_CONV_POINTWIS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernelLSX`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLSX;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLSX;
    MLAS_CONV_POINTWISE_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernelLasx`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLasx;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLasx;
    MLAS_CONV_POINTWIS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloatKernelSse`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelSse;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelSse;
    MLAS_CONV_POINTWISE_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseFloat_CHW`

```
MLASCALL
MlasConvDepthwiseFloat_CHW(
    const MLAS_CONV_PARAMETERS* Parameters,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseKernel`

```
MLASCALL
MlasConvDepthwiseKernel(
    const InputType* const* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvDepthwiseKernelAvx2`

```
MLASCALL
MlasConvDepthwiseKernelAvx2(
    const InputType* const* Input,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernel`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelLasx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcF...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernelAvx`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelSse;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelAvx;
    MLAS_CONV_FLOAT_KERNE...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernelAvx512F`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelFma3;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelAvx512F;
    MLAS_CONV_FLOAT_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernelFma3`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelAvx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelFma3;
    MLAS_CONV_FLOAT_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernelLSX`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelLasx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcF...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernelLasx`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLasx;
    MLAS_CONV_FLOAT_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwFloatKernelSse`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelSse;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelSse;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernel`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLSX;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernelAvx`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelAvx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelAvx;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernelAvx512F`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelAvx512F;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelAvx512F;
    MLAS_CONV_DEPTHWISE_FLOAT_K...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernelFma3`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelFma3;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelFma3;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernelLSX`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLSX;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLSX;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernelLasx`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelLasx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelLasx;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvNchwcFloatKernelSse`

```
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloatKernelSse;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwcFloatKernelSse;
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL Ml...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernel`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLSX;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLSX;
    MLAS_C...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernelAvx`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelAvx;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelAvx;
    MLAS_C...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernelAvx512F`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelAvx512F;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelAvx512F;
  ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernelFma3`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelFma3;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelFma3;
    MLAS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernelLSX`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLSX;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLSX;
    MLAS_C...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernelLasx`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelLasx;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLasx;
    MLAS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvPointwiseFloatKernelSse`

```
    MLAS_CONV_DEPTHWISE_FLOAT_KERNEL MlasConvDepthwiseFloatKernelSse;
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelSse;
    MLAS_C...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymDispatchAvx2`

```

extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx2;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvxVnni;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymDispatchAvx512Core`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvxVnni;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx512Core;
extern const MLAS_C...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymDispatchAvx512Vnni`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx512Core;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx512Vnni;
extern const MLA...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymDispatchAvxVnni`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx2;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvxVnni;
extern const MLAS_CONV_SY...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymS8DispatchDot`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymU8DispatchDot;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymS8DispatchDot;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymS8DispatchNeon`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymU8DispatchNeon;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymS8DispatchNeon;
extern const MLAS_CONV_S...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymU8DispatchDot`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymS8DispatchNeon;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymU8DispatchDot;
extern const MLAS_CONV_SY...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasConvSymU8DispatchNeon`

```
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx512Vnni;
extern const MLAS_CONV_SYM_DISPATCH MlasConvSymU8DispatchNeon;
extern const MLAS_CO...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasCoreType`

```

enum MlasCoreType { mlas_core_unknown = 0, mlas_core_little = 2, mlas_core_big = 3 };

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasDgemmKernel`

```
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelPOWER10;
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernel;
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelPOWER10;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasDgemmKernelAdd`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelZero;
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelAdd;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasDgemmKernelPOWER10`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernel;
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelPOWER10;
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinear...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasDgemmKernelZero`

```
#endif
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelZero;
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelAdd;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasDivRoundup`

```
size_t
MlasDivRoundup(size_t up, size_t down)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasDivideFloat32x4`

```
MLAS_FLOAT32X4
MlasDivideFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasErfKernel`

```

    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasErfKernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32Kernel;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasErfKernelFma3`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasErfKernelFma3;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32KernelFma3;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasExecuteThreaded`

```
void
MlasExecuteThreaded(
    MLAS_THREADED_ROUTINE* ThreadedRoutine,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasExtractLaneFloat32x4`

```
float
MlasExtractLaneFloat32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasExtractLaneFloat64x2`

```
double
MlasExtractLaneFloat64x2(MLAS_FLOAT64X2 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasFp32FromBits`

```
float
MlasFp32FromBits(
    uint32_t IntegerValue
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasFpQ4GemmDispatchAvx512`

```

extern const MLAS_FPQ4GEMM_DISPATCH MlasFpQ4GemmDispatchAvx512;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemm8X8DispatchPOWER10`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmQuantDispatchDefault;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemm8X8DispatchPOWER10;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmDoubleKernelAvx`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelSse;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelAvx;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKe...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmDoubleKernelAvx512F`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelFma3;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelAvx512F;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmDoubleKernelFma3`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelAvx;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelFma3;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleK...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmDoubleKernelLSX`

```
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelLasx;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelLSX;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKer...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmDoubleKernelLasx`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelLSX;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelLasx;
    MLAS_CONV_FLOAT_KERNEL MlasConvNchwFloa...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmDoubleKernelSse`

```
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx512F;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKernelSse;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDouble...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmFloatKernelAvx`

```
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelSse;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx;
#if defined(MLAS_TARGET_AMD64)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmFloatKernelAvx512F`

```
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelFma3;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx512F;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleK...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmFloatKernelFma3`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelFma3;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx512F;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmFloatKernelLSX`

```
#elif defined(MLAS_TARGET_LARCH64)
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelLSX;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelLasx;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmFloatKernelLasx`

```
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelLSX;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelLasx;
    MLAS_GEMM_DOUBLE_KERNEL MlasGemmDoubleKerne...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmFloatKernelSse`

```
#if defined(MLAS_TARGET_AMD64_IX86)
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelSse;
    MLAS_GEMM_FLOAT_KERNEL MlasGemmFloatKernelAvx;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmQuantDispatchDefault`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchWasmSimd;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmQuantDispatchDefault;
extern const M...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmS8S8DispatchSdot`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUdot;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSdot;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmS8S8DispatchSmmla`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUmmla;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSmmla;
extern const MLAS_GE...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8DispatchAmx`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8U8DispatchAvx2;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAmx;
extern const MLAS_GEMM_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8DispatchAvx2`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchSse41;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAvx2;
extern const MLAS_GEM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8DispatchSse41`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchLSX;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchSse41;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8KernelAvx2`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx2;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx2;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8KernelAvx512Core`

```
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx2;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx512Core;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8Kernel...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8KernelAvx512Vnni`

```
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx512Core;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx512Vnni;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8S8KernelAvxVnni`

```
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx512Vnni;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvxVnni;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8Ker...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8U8DispatchAvx2`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAvx2;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8U8DispatchAvx2;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8U8KernelAvx2`

```
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvxVnni;
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8KernelAvx2;
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8KernelAvx...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8U8KernelAvx512Core`

```
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8KernelAvx2;
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8KernelAvx512Core;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8X8DispatchLSX`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchSse;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchLSX;
extern const MLAS_GEMM_Q...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8X8DispatchNeon`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8S8DispatchAmx;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchNeon;
extern const MLAS_GEMM_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8X8DispatchSse`

```

extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchSse;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchLSX;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8X8DispatchUdot`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmX8S8DispatchNeon;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUdot;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8X8DispatchUmmla`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSdot;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchUmmla;
extern const MLAS_GEM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmU8X8DispatchWasmSimd`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSmmla;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchWasmSimd;
extern const MLAS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemmX8S8DispatchNeon`

```
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmU8X8DispatchNeon;
extern const MLAS_GEMM_QUANT_DISPATCH MlasGemmX8S8DispatchNeon;
extern const MLAS_GEMM...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemvFloatKernel`

```
#elif defined(MLAS_TARGET_ARM64) || defined(MLAS_TARGET_WASM)
    MLAS_GEMV_FLOAT_KERNEL MlasGemvFloatKernel;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemvU8S8KernelAvx2`

```
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx2;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx2;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx512...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemvU8S8KernelAvx512Core`

```
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx512Core;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx512Core;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemvU8S8KernelAvx512Vnni`

```
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvx512Vnni;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvx512Vnni;
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGemvU8S8KernelAvxVnni`

```
    MLAS_GEMM_U8S8_KERNEL MlasGemmU8S8KernelAvxVnni;
    MLAS_GEMV_U8S8_KERNEL MlasGemvU8S8KernelAvxVnni;
    MLAS_GEMM_U8U8_KERNEL MlasGemmU8U8Kernel...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGetMaximumThreadCount`

```
ptrdiff_t
MlasGetMaximumThreadCount(
    MLAS_THREADPOOL* ThreadPool
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasGreaterThanFloat32x4`

```
MLAS_FLOAT32X4
MlasGreaterThanFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasInterleaveHighFloat32x4`

```
MLAS_FLOAT32X4
MlasInterleaveHighFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasInterleaveLowFloat32x4`

```
MLAS_FLOAT32X4
MlasInterleaveLowFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasLoadFloat32x4`

```
MLAS_FLOAT32X4
MlasLoadFloat32x4(const float* Buffer)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasLoadFloat64x2`

```
MLAS_FLOAT64X2
MlasLoadFloat64x2(const double* Buffer)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasLoadInt32x4`

```
MLAS_INT32X4
MlasLoadInt32x4(const int32_t* Buffer)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasLogisticKernel`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasComputeExpF32Kernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasLogisticKernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMaximumFloat32x4`

```
MLAS_FLOAT32X4
MlasMaximumFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMaximumInt32x4`

```
MLAS_INT32X4
MlasMaximumInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMinimumFloat32x4`

```
MLAS_FLOAT32X4
MlasMinimumFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMinimumInt32x4`

```
MLAS_INT32X4
MlasMinimumInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMultiplyAddFloat32x4`

```
MLAS_FLOAT32X4
MlasMultiplyAddFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2, MLAS_FLOAT32X4 Vector3)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMultiplyAddFloat64x2`

```
MLAS_FLOAT64X2
MlasMultiplyAddFloat64x2(MLAS_FLOAT64X2 Vector1, MLAS_FLOAT64X2 Vector2, MLAS_FLOAT64X2 Vector3)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMultiplyFloat32x4`

```
MLAS_FLOAT32X4
MlasMultiplyFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasMultiplyFloat64x2`

```
MLAS_FLOAT64X2
MlasMultiplyFloat64x2(MLAS_FLOAT64X2 Vector1, MLAS_FLOAT64X2 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasOrFloat32x4`

```
MLAS_FLOAT32X4
MlasOrFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasOrInt32x4`

```
MLAS_INT32X4
MlasOrInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPackInt4Elements`

```
void
MlasPackInt4Elements(uint8_t* Output, UnpackedType ValueLow, UnpackedType ValueHigh)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPartitionWork`

```
void
MlasPartitionWork(
    ptrdiff_t ThreadId,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPlatform`

```
inline
MLAS_PLATFORM& GetMlasPlatform(){
    static MLAS_PLATFORM MlasPlatform;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageExcludePadFloatKernel`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelLSX;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelLSX;
    MLAS_POOL_FLOAT_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageExcludePadFloatKernelAvx`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelSse;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelAvx;
    MLAS_POOL_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageExcludePadFloatKernelAvx512F`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelAvx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelAvx512F;
    MLAS_P...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageExcludePadFloatKernelLSX`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelLSX;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelLSX;
    MLAS_POOL_FLOAT_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageExcludePadFloatKernelLasx`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelLasx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelLasx;
    MLAS_POOL_FLOAT_KE...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageExcludePadFloatKernelSse`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelAvx512F;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelSse;
    MLAS_POOL_FLOAT_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageIncludePadFloatKernel`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelLSX;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelLSX;
    MLAS_POOL_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageIncludePadFloatKernelAvx`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelSse;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelAvx;
    MLAS_POOL_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageIncludePadFloatKernelAvx512F`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelAvx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelAvx512F;
#else
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageIncludePadFloatKernelLSX`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelLSX;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelLSX;
    MLAS_POOL_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageIncludePadFloatKernelLasx`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelLasx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelLasx;
    MLAS_SGE...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolAverageIncludePadFloatKernelSse`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageExcludePadFloatKernelAvx512F;
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelSse;
    MLAS_P...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolMaximumFloatKernel`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLasx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelLSX;
    MLAS_POOL_FLOAT_K...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolMaximumFloatKernelAvx`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelSse;
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelAvx;
    MLAS_POOL_FLOAT_KERNEL MlasPoo...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolMaximumFloatKernelAvx512F`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelAvx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelAvx512F;
    MLAS_POOL_FLOAT_KERNEL Mla...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolMaximumFloatKernelLSX`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelLasx;
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelLSX;
    MLAS_POOL_FLOAT_K...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolMaximumFloatKernelLasx`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelLSX;
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelLasx;
    MLAS_POOL_FLOAT_KER...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolMaximumFloatKernelSse`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL MlasConvPointwiseFloatKernelAvx512F;
    MLAS_POOL_FLOAT_KERNEL MlasPoolMaximumFloatKernelSse;
    MLAS_POOL_FLOA...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPoolingKindCount`

```
    MLAS_CONV_POINTWISE_FLOAT_KERNEL* ConvPointwiseFloatKernel;
    MLAS_POOL_FLOAT_KERNEL* PoolFloatKernel[MlasPoolingKindCount];
    MLAS_SGEMM_TRAN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPowerOf2Float32x4`

```
MLAS_FLOAT32X4
MlasPowerOf2Float32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasPrintFinalMessage`

```
void
MlasPrintFinalMessage(const std::string& msg)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQ8Q4GemmDispatchAvx512vnni`

```

extern const MLAS_Q8Q4GEMM_DISPATCH MlasQ8Q4GemmDispatchAvx512vnni;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQLinearAddS8Kernel`

```
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeLogSoftmaxOutputF32Kernel;
    MLAS_QLINEAR_BINARY_OP_S8_KERNEL MlasQLinearAddS8Kernel;
   ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQLinearAddS8KernelAvx2`

```
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL MlasComputeLogSoftmaxOutputF32KernelAvx;
    MLAS_QLINEAR_BINARY_OP_S8_KERNEL MlasQLinearAddS8KernelAv...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQLinearAddU8Kernel`

```
    MLAS_QLINEAR_BINARY_OP_S8_KERNEL MlasQLinearAddS8Kernel;
    MLAS_QLINEAR_BINARY_OP_U8_KERNEL MlasQLinearAddU8Kernel;
    MLAS_QUANTIZE_LINEAR_S8_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQLinearAddU8KernelAvx2`

```
    MLAS_QLINEAR_BINARY_OP_S8_KERNEL MlasQLinearAddS8KernelAvx2;
    MLAS_QLINEAR_BINARY_OP_U8_KERNEL MlasQLinearAddU8KernelAvx2;
    MLAS_QUANTIZE_LI...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearS16Kernel`

```
    MLAS_QUANTIZE_LINEAR_U8_KERNEL MlasQuantizeLinearU8Kernel;
    MLAS_QUANTIZE_LINEAR_S16_KERNEL MlasQuantizeLinearS16Kernel;
    MLAS_QUANTIZE_LINE...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearS4Kernel`

```
    MLAS_QUANTIZE_LINEAR_U16_KERNEL MlasQuantizeLinearU16Kernel;
    MLAS_QUANTIZE_LINEAR_S4_KERNEL MlasQuantizeLinearS4Kernel;
    MLAS_QUANTIZE_LINE...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearS8Kernel`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelPOWER10;
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinearS8KernelVSX;
    MLAS_QUANTIZE_LINEAR_U8_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearS8KernelAvx512F`

```
    MLAS_QLINEAR_BINARY_OP_U8_KERNEL MlasQLinearAddU8KernelAvx2;
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinearS8KernelAvx512F;
    MLAS_QUANTI...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearS8KernelVSX`

```
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernelPOWER10;
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinearS8KernelVSX;
    MLAS_QUANTIZE_LINEAR_U8_KERN...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearU16Kernel`

```
    MLAS_QUANTIZE_LINEAR_S16_KERNEL MlasQuantizeLinearS16Kernel;
    MLAS_QUANTIZE_LINEAR_U16_KERNEL MlasQuantizeLinearU16Kernel;
    MLAS_QUANTIZE_LI...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearU4Kernel`

```
    MLAS_QUANTIZE_LINEAR_S4_KERNEL MlasQuantizeLinearS4Kernel;
    MLAS_QUANTIZE_LINEAR_U4_KERNEL MlasQuantizeLinearU4Kernel;
#if defined(MLAS_TARGET_...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearU8Kernel`

```
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinearS8KernelVSX;
    MLAS_QUANTIZE_LINEAR_U8_KERNEL MlasQuantizeLinearU8KernelVSX;
#elif defined(MLAS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearU8KernelAvx512F`

```
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinearS8KernelAvx512F;
    MLAS_QUANTIZE_LINEAR_U8_KERNEL MlasQuantizeLinearU8KernelAvx512F;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasQuantizeLinearU8KernelVSX`

```
    MLAS_QUANTIZE_LINEAR_S8_KERNEL MlasQuantizeLinearS8KernelVSX;
    MLAS_QUANTIZE_LINEAR_U8_KERNEL MlasQuantizeLinearU8KernelVSX;
#elif defined(MLAS...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReadTimeStampCounter`

```
uint64_t
MlasReadTimeStampCounter(void)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceAddFloat32x4`

```
float
MlasReduceAddFloat32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMaximumF32Kernel`

```
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4Lasx;
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelLasx;
   ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMaximumF32KernelAvx`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelAvx;
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaxi...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMaximumF32KernelAvx512F`

```
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelAvx;
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelAvx512F;
    MLAS_R...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMaximumF32KernelLasx`

```
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4Lasx;
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelLasx;
   ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMaximumFloat32x4`

```
float
MlasReduceMaximumFloat32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMinimumFloat32x4`

```
float
MlasReduceMinimumFloat32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMinimumMaximumF32Kernel`

```
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32Kernel;
    MLAS_REDUCE_MINIMUM_MAXIMUM_FLOAT_KERNEL MlasReduceMinimumMaximumF32Kernel;
#if d...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReduceMinimumMaximumF32KernelAvx`

```
    MLAS_REDUCE_MAXIMUM_FLOAT_KERNEL MlasReduceMaximumF32KernelAvx512F;
    MLAS_REDUCE_MINIMUM_MAXIMUM_FLOAT_KERNEL MlasReduceMinimumMaximumF32Kernel...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReinterpretAsFloat32x4`

```
MLAS_FLOAT32X4
MlasReinterpretAsFloat32x4(MLAS_INT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasReinterpretAsInt32x4`

```
MLAS_INT32X4
MlasReinterpretAsInt32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSQNBitGemmDispatchAvx2`

```

extern const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx2;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSQNBitGemmDispatchAvx512`

```

extern const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx512;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSQNBitGemmDispatchAvx512vnni`

```

extern const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchAvx512vnni;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSQNBitGemmDispatchNeon`

```

extern const MLAS_SQNBIT_GEMM_DISPATCH MlasSQNBitGemmDispatchNeon;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSbgemmKernelAdd`

```
    MLAS_SBGEMM_FLOAT_KERNEL MlasSbgemmKernelZero;
    MLAS_SBGEMM_FLOAT_KERNEL MlasSbgemmKernelAdd;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSbgemmKernelZero`

```
#if defined(__aarch64__) && defined(__linux__)
    MLAS_SBGEMM_FLOAT_KERNEL MlasSbgemmKernelZero;
    MLAS_SBGEMM_FLOAT_KERNEL MlasSbgemmKernelAdd;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSetInt4Element`

```
void
MlasSetInt4Element(uint8_t* Output, size_t ElemIndex, UnpackedType Value)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmKernel`

```
#elif defined(MLAS_TARGET_POWER)
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernel;
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelPOWER10;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmKernelAdd`

```
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelZero;
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelAdd;
#if defined(__aarch64__) && defined(__linux__)
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmKernelM1Avx`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_SGEMM_KERNEL_M1_ROUTINE MlasSgemmKernelM1Avx;
    MLAS_SGEMM_KERNEL_M1_ROUTINE MlasSgemmKernelM1TransposeBAvx;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmKernelM1TransposeBAvx`

```
    MLAS_SGEMM_KERNEL_M1_ROUTINE MlasSgemmKernelM1Avx;
    MLAS_SGEMM_KERNEL_M1_ROUTINE MlasSgemmKernelM1TransposeBAvx;
#elif defined(MLAS_TARGET_ARM6...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmKernelPOWER10`

```
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernel;
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelPOWER10;
    MLAS_GEMM_DOUBLE_KERNEL MlasDgemmKernel;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmKernelZero`

```
#else
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelZero;
    MLAS_GEMM_FLOAT_KERNEL MlasSgemmKernelAdd;
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmOperation`

```
void
MlasSgemmOperation(
    CBLAS_TRANSPOSE TransA,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmTransposePackB16x4Avx`

```
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4Sse;
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4A...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmTransposePackB16x4LSX`

```
    MLAS_POOL_FLOAT_KERNEL MlasPoolAverageIncludePadFloatKernelLasx;
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4LSX;
    ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmTransposePackB16x4Lasx`

```
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4LSX;
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4L...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSgemmTransposePackB16x4Sse`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTINE MlasSgemmTransposePackB16x4Sse;
    MLAS_SGEMM_TRANSPOSE_PACKB_BLOCK_ROUTI...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasShiftLeftInt32x4`

```
MLAS_INT32X4
MlasShiftLeftInt32x4(MLAS_INT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasShuffleFloat32x4`

```
MLAS_FLOAT32X4
MlasShuffleFloat32x4(MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreAlignedFloat32x4`

```
void
MlasStoreAlignedFloat32x4(float* Buffer, MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreAlignedFloat64x2`

```
void
MlasStoreAlignedFloat64x2(double* Buffer, MLAS_FLOAT64X2 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreFloat32x4`

```
void
MlasStoreFloat32x4(float* Buffer, MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreFloat64x2`

```
void
MlasStoreFloat64x2(double* Buffer, MLAS_FLOAT64X2 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreInt32x4`

```
void
MlasStoreInt32x4(int32_t* Buffer, MLAS_INT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreLaneFloat32x4`

```
void
MlasStoreLaneFloat32x4(float* Buffer, MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasStoreLowHalfFloat32x4`

```
void
MlasStoreLowHalfFloat32x4(float* Buffer, MLAS_FLOAT32X4 Vector)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSubtractFloat32x4`

```
MLAS_FLOAT32X4
MlasSubtractFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSubtractInt32x4`

```
MLAS_INT32X4
MlasSubtractInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSymmQgemmS8DispatchNeon`

```
struct MLAS_SYMM_QGEMM_DISPATCH;
extern const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchNeon;
extern const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgem...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasSymmQgemmS8DispatchSdot`

```
extern const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchNeon;
extern const MLAS_SYMM_QGEMM_DISPATCH MlasSymmQgemmS8DispatchSdot;

```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasTanhKernel`

```
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasLogisticKernel;
    MLAS_COMPUTE_UNARY_FLOAT_KERNEL MlasTanhKernel;
    MLAS_COMPUTE_SUMEXP_FLOAT_KERNEL MlasC...
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasThreadedBufAlloc`

```
void
MlasThreadedBufAlloc(size_t size)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasTryBatchParallel`

```
void
MlasTryBatchParallel(
	MLAS_THREADPOOL * ThreadPool,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasTrySimpleParallel`

```
void
MlasTrySimpleParallel(
    MLAS_THREADPOOL* ThreadPool,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasUArch`

```
 */
enum MlasUArch {
    cpuinfo_uarch_unknown = 0,
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasXorFloat32x4`

```
MLAS_FLOAT32X4
MlasXorFloat32x4(MLAS_FLOAT32X4 Vector1, MLAS_FLOAT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasXorInt32x4`

```
MLAS_INT32X4
MlasXorInt32x4(MLAS_INT32X4 Vector1, MLAS_INT32X4 Vector2)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasZeroFloat32x4`

```
MLAS_FLOAT32X4
MlasZeroFloat32x4(void)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `MlasZeroFloat64x2`

```
MLAS_FLOAT64X2
MlasZeroFloat64x2(void)
{
```

[↑ Back to docs](mlasi_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](mlasi_h_docs.md)


## N

### `NAN`

```
#elif defined(MLAS_VSX_INTRINSICS)
    // Don't use vec_max to avoid undefined behavior if NAN
    return vec_sel(Vector2, Vector1, vec_cmpgt(Vector1,...
```

[↑ Back to docs](mlasi_h_docs.md)

### `NEON`

```
//
// Define the missing ARM64 NEON intrinsic macros from arm64_neon.h that enable
// cross-compiler support.
```

[↑ Back to docs](mlasi_h_docs.md)

### `NOMINMAX`

```
#endif
#ifndef NOMINMAX
#define NOMINMAX
```

[↑ Back to docs](mlasi_h_docs.md)

### `NSLog`

```
    // output might not be easily accesible on some systems such as mobile
    // TODO, see if we need to change the output of the error message from ...
```

[↑ Back to docs](mlasi_h_docs.md)

### `NaN`

```
    // N.B. MINPS and MAXPS propagates the value from the second vector if the
    // value is a NaN.
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](mlasi_h_docs.md)

### `NchwcBlockSize`

```
    MLAS_COMPUTE_LOGSOFTMAX_OUTPUT_FLOAT_KERNEL* ComputeLogSoftmaxOutputF32Kernel;
    uint32_t NchwcBlockSize;
#endif
```

[↑ Back to docs](mlasi_h_docs.md)

### `NegativeMaximum`

```
    size_t N,
    const float* NegativeMaximum
    );
```

[↑ Back to docs](mlasi_h_docs.md)

### `NibbleIndex`

```
    const size_t OutputIndex = ElemIndex >> 1;  // which byte
    const size_t NibbleIndex = ElemIndex & 0x1; // which 4-bit elem in the byte
    cons...
```

[↑ Back to docs](mlasi_h_docs.md)


## O

### `ONNX`

```
//
// N.B. BUILD_MLAS_NO_ONNXRUNTIME is used to build MLAS test code outside
// of the ONNX Runtime source tree. OpenMP may or may not be enabled in t...
```

[↑ Back to docs](mlasi_h_docs.md)

### `OpenMP`

```
// N.B. BUILD_MLAS_NO_ONNXRUNTIME is used to build MLAS test code outside
// of the ONNX Runtime source tree. OpenMP may or may not be enabled in this...
```

[↑ Back to docs](mlasi_h_docs.md)

### `Optional`

```
 *
 * @param ThreadPool [IN]          Optional thread pool. Ignored when using OpenMP
 * @param Iterations [IN]          Total number of iterations
```

[↑ Back to docs](mlasi_h_docs.md)

### `Output`

```
    const float* Filter,
    float* Output,
    size_t StrideWidth,
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputC`

```
    size_t DilatedInputWidth,
    size_t OutputCountLeftPad,
    size_t OutputCount,
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputCount`

```
    size_t DilatedInputWidth,
    size_t OutputCountLeftPad,
    size_t OutputCount,
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputCountLeftPad`

```
    size_t DilatedInputWidth,
    size_t OutputCountLeftPad,
    size_t OutputCount,
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputCountRightPad`

```
    size_t OutputCount,
    size_t OutputCountRightPad,
    const float* Bias,
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputIndex`

```

    const size_t OutputIndex = ElemIndex >> 1;  // which byte
    const size_t NibbleIndex = ElemIndex & 0x1; // which 4-bit elem in the byte
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputStride`

```
    size_t FilterStride,
    size_t OutputStride,
    size_t KernelHeight,
```

[↑ Back to docs](mlasi_h_docs.md)

### `OutputZeroPoint`

```
    float MaximumValue;
    int32_t OutputZeroPoint;
};
```

[↑ Back to docs](mlasi_h_docs.md)


## P

### `PackedCountK`

```
    int32_t* C,
    size_t PackedCountK,
    size_t CountM,
```

[↑ Back to docs](mlasi_h_docs.md)

### `Parameters`

```
    size_t N,
    const float* Parameters
    );
```

[↑ Back to docs](mlasi_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
