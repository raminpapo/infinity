# Keywords Index: platform.cpp

**Source:** `third_party/mlas/lib/platform.cpp`
**Total Keywords:** 479

---


## A

### `AMX`

```
bool
MlasInitAMX()
{
```

[↑ Back to docs](platform_cpp_docs.md)

### `ARCH_GET_XCOMP_PERM`

```

#define ARCH_GET_XCOMP_PERM 0x1022
#define ARCH_REQ_XCOMP_PERM 0x1023
```

[↑ Back to docs](platform_cpp_docs.md)

### `ARCH_REQ_XCOMP_PERM`

```
#define ARCH_GET_XCOMP_PERM 0x1022
#define ARCH_REQ_XCOMP_PERM 0x1023

```

[↑ Back to docs](platform_cpp_docs.md)

### `ARM`

```

#if defined(MLAS_TARGET_ARM64)
#if defined(_WIN32)
```

[↑ Back to docs](platform_cpp_docs.md)

### `ARMv8`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ASIMD`

```
// this capability bit.
#ifndef HWCAP_ASIMDDP
#define HWCAP_ASIMDDP (1 << 20)
```

[↑ Back to docs](platform_cpp_docs.md)

### `AT_HWCAP`

```
{
    has_arm_neon_dot_ = ((getauxval(AT_HWCAP) & HWCAP_ASIMDDP) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `AT_HWCAP2`

```

    has_arm_neon_i8mm_ = ((getauxval(AT_HWCAP2) & HWCAP2_I8MM) != 0);
    has_arm_sve_i8mm_ = ((getauxval(AT_HWCAP2) & HWCAP2_SVEI8MM) != 0);
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX`

```
//
// Stores a table of AVX vmaskmovps/vmaskmovpd load/store masks.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX2`

```
            //
            // Check if the processor supports AVX2/FMA3 features.
            //
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX512`

```
//
// Stores a table of AVX512 opmask register values.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX512BW`

```
                    // Check if the processor supports AVX512 core features
                    // (AVX512BW/AVX512DQ/AVX512VL).
                    /...
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX512DQ`

```
                    // Check if the processor supports AVX512 core features
                    // (AVX512BW/AVX512DQ/AVX512VL).
                    /...
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX512F`

```
                //
                // Check if the processor supports AVX512F features and the
                // operating system supports saving AVX...
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX512VL`

```
                    // Check if the processor supports AVX512 core features
                    // (AVX512BW/AVX512DQ/AVX512VL).
                    /...
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVX512VNNI`

```
                        //
                        // Check if the processor supports AVX512VNNI.
                        //
```

[↑ Back to docs](platform_cpp_docs.md)

### `AVXVNNI`

```
                //
                // Check if the processor supports AVXVNNI features.
                //
```

[↑ Back to docs](platform_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](platform_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](platform_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](platform_cpp_docs.md)

### `achieve`

```
    with this library. Buffers that are not byte aligned to this value will
    function, but will not achieve best performance.

```

[↑ Back to docs](platform_cpp_docs.md)

### `additional`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `aligned`

```
    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this value...
```

[↑ Back to docs](platform_cpp_docs.md)

### `alignment`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `and`

```
    //
    // Check if the processor supports the AVX and OSXSAVE features.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `architecture`

```
                //
                // Check if the processor supports Hybrid core architecture.
                //
```

[↑ Back to docs](platform_cpp_docs.md)

### `are`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `arm`

```
{
    has_arm_neon_dot_ = (IsProcessorFeaturePresent(PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `asm`

```
#include <sys/auxv.h>
#include <asm/hwcap.h>
// N.B. Support building with older versions of asm/hwcap.h that do not define
```

[↑ Back to docs](platform_cpp_docs.md)

### `auto`

```
{
    const auto& p = GetMlasPlatform();
    return p.GemmU8U8Dispatch != p.GemmU8S8Dispatch;
```

[↑ Back to docs](platform_cpp_docs.md)

### `auxv`

```
#if defined(MLAS_TARGET_POWER) && defined(__linux__)
#include <sys/auxv.h>
#endif
```

[↑ Back to docs](platform_cpp_docs.md)


## B

### `BUILD_MLAS_NO_ONNXRUNTIME`

```

#if defined(BUILD_MLAS_NO_ONNXRUNTIME)
MLASCPUIDInfo::MLASCPUIDInfo()
```

[↑ Back to docs](platform_cpp_docs.md)

### `Buffers`

```
    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this value...
```

[↑ Back to docs](platform_cpp_docs.md)

### `baseline`

```
    //
    // Default to the baseline SSE2 support.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `best`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `bit`

```
// N.B. Support building with older versions of asm/hwcap.h that do not define
// this capability bit.
#ifndef HWCAP_ASIMDDP
```

[↑ Back to docs](platform_cpp_docs.md)

### `bitmask`

```

    unsigned long bitmask = 0;
    long rc = syscall(SYS_arch_prctl, ARCH_REQ_XCOMP_PERM, XFEATURE_XTILEDATA);
```

[↑ Back to docs](platform_cpp_docs.md)

### `blob`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `bool`

```

bool
MlasInitAMX()
```

[↑ Back to docs](platform_cpp_docs.md)

### `buffers`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `build`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `building`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `but`

```
    with this library. Buffers that are not byte aligned to this value will
    function, but will not achieve best performance.

```

[↑ Back to docs](platform_cpp_docs.md)

### `byte`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)


## C

### `CPUIDInfo`

```
#if defined(BUILD_MLAS_NO_ONNXRUNTIME)
MLASCPUIDInfo::MLASCPUIDInfo()
{
```

[↑ Back to docs](platform_cpp_docs.md)

### `Check`

```
    //
    // Check if the processor supports SSE 4.1 instructions.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `ComputeExpF32Kernel`

```
    this->PoolFloatKernel[MlasAveragePoolingIncludePad] = MlasPoolAverageIncludePadFloatKernelSse;
    this->ComputeExpF32Kernel = MlasComputeExpF32Ke...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ComputeLogSoftmaxOutputF32Kernel`

```
    this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32Kernel;
    this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSoftmaxOutputF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ComputeSoftmaxOutputF32Kernel`

```
    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32Kernel;
    this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32Kernel;
    this->...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ComputeSumExpF32Kernel`

```
    this->ErfKernelRoutine = MlasErfKernel;
    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32Kernel;
    this->ComputeSoftmaxOutputF32Kernel = M...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvDepthwiseFloatKernel`

```
    this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelSse;
    this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelSse;
    this->ConvPoin...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvDepthwiseS8S8Kernel`

```
    this->ConvDepthwiseU8U8Kernel = MlasConvDepthwiseKernel<uint8_t, uint8_t>;
    this->ConvDepthwiseS8S8Kernel = MlasConvDepthwiseKernel<int8_t, int...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvDepthwiseS8U8Kernel`

```
    this->ConvDepthwiseS8S8Kernel = MlasConvDepthwiseKernel<int8_t, int8_t>;
    this->ConvDepthwiseS8U8Kernel = MlasConvDepthwiseKernel<int8_t, uint8...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvDepthwiseU8S8Kernel`

```

    this->ConvDepthwiseU8S8Kernel = MlasConvDepthwiseKernel<uint8_t, int8_t>;
    this->ConvDepthwiseU8U8Kernel = MlasConvDepthwiseKernel<uint8_t, ui...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvDepthwiseU8U8Kernel`

```
    this->ConvDepthwiseU8S8Kernel = MlasConvDepthwiseKernel<uint8_t, int8_t>;
    this->ConvDepthwiseU8U8Kernel = MlasConvDepthwiseKernel<uint8_t, uin...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvNchwFloatKernel`

```
    this->GemmDoubleKernel = MlasGemmDoubleKernelSse;
    this->ConvNchwFloatKernel = MlasConvNchwFloatKernelSse;
    this->ConvNchwcFloatKernel = Mla...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvNchwcFloatKernel`

```
    this->ConvNchwFloatKernel = MlasConvNchwFloatKernelSse;
    this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelSse;
    this->ConvDepthwiseFloat...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvPointwiseFloatKernel`

```
    this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelSse;
    this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelSse;
    this->...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvSymS8S8Dispatch`

```
    this->ConvSymU8S8Dispatch = &MlasConvSymU8DispatchNeon;
    this->ConvSymS8S8Dispatch = &MlasConvSymS8DispatchNeon;

```

[↑ Back to docs](platform_cpp_docs.md)

### `ConvSymU8S8Dispatch`

```
                this->GemmU8U8Kernel = MlasGemmU8U8KernelAvx2;
                this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvx2;

```

[↑ Back to docs](platform_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](platform_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](platform_cpp_docs.md)

### `Cpuid1`

```

    unsigned Cpuid1[4];
#if defined(_WIN32)
```

[↑ Back to docs](platform_cpp_docs.md)

### `Cpuid7`

```

            unsigned Cpuid7[4];
#if defined(_WIN32)
```

[↑ Back to docs](platform_cpp_docs.md)

### `Cpuid7_1`

```

                unsigned Cpuid7_1[4];
#if defined(_WIN32)
```

[↑ Back to docs](platform_cpp_docs.md)

### `cap_lasx`

```
    int hwcap = getauxval(AT_HWCAP);
    bool cap_lasx = hwcap & HWCAP_LOONGARCH_LASX;
    bool cap_lsx = hwcap & HWCAP_LOONGARCH_LSX;
```

[↑ Back to docs](platform_cpp_docs.md)

### `cap_lsx`

```
    bool cap_lasx = hwcap & HWCAP_LOONGARCH_LASX;
    bool cap_lsx = hwcap & HWCAP_LOONGARCH_LSX;

```

[↑ Back to docs](platform_cpp_docs.md)

### `capabilities`

```
// Reads the processor extended control register to determine platform
// capabilities.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `capability`

```
// N.B. Support building with older versions of asm/hwcap.h that do not define
// this capability bit.
#ifndef HWCAP_ASIMDDP
```

[↑ Back to docs](platform_cpp_docs.md)

### `cases`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `causes`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `chips`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `com`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `conditional`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `configuration`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `const`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveAvx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `control`

```
//
// Reads the processor extended control register to determine platform
// capabilities.
```

[↑ Back to docs](platform_cpp_docs.md)

### `core`

```
                //
                // Check if the processor supports Hybrid core architecture.
                //
```

[↑ Back to docs](platform_cpp_docs.md)

### `cpp`

```

    platform.cpp

```

[↑ Back to docs](platform_cpp_docs.md)

### `cpuinfo`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)


## D

### `Default`

```
    //
    // Default to the baseline SSE2 support.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](platform_cpp_docs.md)

### `decltype`

```
#ifdef _MSC_VER
thread_local std::unique_ptr<uint8_t, decltype(&_aligned_free)> ThreadedBufHolder(nullptr, &_aligned_free);
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `define`

```

#if defined(MLAS_TARGET_POWER) && defined(__linux__)
#include <sys/auxv.h>
```

[↑ Back to docs](platform_cpp_docs.md)

### `defined`

```

#if defined(MLAS_TARGET_POWER) && defined(__linux__)
#include <sys/auxv.h>
```

[↑ Back to docs](platform_cpp_docs.md)

### `dependency`

```

        // MlasSQNBitGemmDispatchNeon has a dependency on dot product instructions
        this->SQNBitGemmDispatch = &MlasSQNBitGemmDispatchNeon;
```

[↑ Back to docs](platform_cpp_docs.md)

### `detection`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `determine`

```
//
// Reads the processor extended control register to determine platform
// capabilities.
```

[↑ Back to docs](platform_cpp_docs.md)

### `dot`

```
{
    has_arm_neon_dot_ = (IsProcessorFeaturePresent(PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `downlevel`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)


## E

### `EL1`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ErfKernelRoutine`

```
    this->TanhKernelRoutine = MlasTanhKernel;
    this->ErfKernelRoutine = MlasErfKernel;
    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32Kerne...
```

[↑ Back to docs](platform_cpp_docs.md)

### `eax`

```
#else
    uint32_t eax, edx;

```

[↑ Back to docs](platform_cpp_docs.md)

### `edx`

```
#else
    uint32_t eax, edx;

```

[↑ Back to docs](platform_cpp_docs.md)

### `elif`

```

#elif defined(__linux__)

```

[↑ Back to docs](platform_cpp_docs.md)

### `else`

```

#else

```

[↑ Back to docs](platform_cpp_docs.md)

### `endif`

```
#include <sys/auxv.h>
#endif

```

[↑ Back to docs](platform_cpp_docs.md)

### `errors`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ext_ctrl_reg`

```
MlasReadExtendedControlRegister(
    unsigned int ext_ctrl_reg
)
```

[↑ Back to docs](platform_cpp_docs.md)

### `extended`

```
//
// Reads the processor extended control register to determine platform
// capabilities.
```

[↑ Back to docs](platform_cpp_docs.md)

### `extra`

```
    // Do NOT use ID_AA64ISAR0_EL1. It causes illegal instruction errors on Mac M1 and ARMv8-A chips
    // as well as failing on other ARM chips as i...
```

[↑ Back to docs](platform_cpp_docs.md)


## F

### `FMA3`

```
            //
            // Check if the processor supports AVX2/FMA3 features.
            //
```

[↑ Back to docs](platform_cpp_docs.md)

### `FpQ4GemmDispatch`

```
                        this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvx512Core;
                        this->FpQ4GemmDispatch = &MlasFpQ4GemmDisp...
```

[↑ Back to docs](platform_cpp_docs.md)

### `failing`

```
    // Do NOT use ID_AA64ISAR0_EL1. It causes illegal instruction errors on Mac M1 and ARMv8-A chips
    // as well as failing on other ARM chips as i...
```

[↑ Back to docs](platform_cpp_docs.md)

### `false`

```
    if (rc) {
        return false;
    }
```

[↑ Back to docs](platform_cpp_docs.md)

### `features`

```
    //
    // Check if the processor supports the AVX and OSXSAVE features.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `for`

```

    platform.cpp

```

[↑ Back to docs](platform_cpp_docs.md)

### `free`

```
#ifdef _MSC_VER
thread_local std::unique_ptr<uint8_t, decltype(&_aligned_free)> ThreadedBufHolder(nullptr, &_aligned_free);
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `from`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `function`

```
    with this library. Buffers that are not byte aligned to this value will
    function, but will not achieve best performance.

```

[↑ Back to docs](platform_cpp_docs.md)


## G

### `GemmDoubleKernel`

```
    this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4Sse;
    this->GemmDoubleKernel = MlasGemmDoubleKernelSse;
    this->ConvNchwFloatKer...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmFloatKernel`

```

    this->GemmFloatKernel = MlasGemmFloatKernelSse;
    this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchSse;
```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmS8S8Dispatch`

```
    this->GemmU8S8Dispatch = &MlasGemmX8S8DispatchNeon;
    this->GemmS8S8Dispatch = &MlasGemmX8S8DispatchNeon;
    this->SymmQgemmDispatch = &MlasSym...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmU8S8Dispatch`

```
    this->GemmFloatKernel = MlasGemmFloatKernelSse;
    this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchSse;
    this->GemmU8U8Dispatch = &MlasGemmU8X8D...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmU8S8Kernel`

```
                this->GemmU8S8Dispatch = &MlasGemmU8S8DispatchAvx2;
                this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx2;
                thi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmU8U8Dispatch`

```
    this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchSse;
    this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchSse;

```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmU8U8Kernel`

```
            this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF32KernelAvx;
            this->GemmU8U8Kernel = nullptr;

```

[↑ Back to docs](platform_cpp_docs.md)

### `GemmU8X8Dispatch`

```
    this->GemmFloatKernel = MlasGemmFloatKernelSse;
    this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchSse;
    this->GemmU8U8Dispatch = &MlasGemmU8X8D...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GemvU8S8Kernel`

```
                this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx2;
                this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx2;
                this->Ge...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GetCPUIDInfo`

```
    // HasDotProductInstructions = ((isar0_el1 >> 44) & 0xfu) == 0x1u;
    HasDotProductInstructions = MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeonDot();...
```

[↑ Back to docs](platform_cpp_docs.md)

### `GetMlasPlatform`

```
#if defined(MLAS_TARGET_AMD64)
    return GetMlasPlatform().PreferredBufferAlignment;
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `getauxval`

```
{
    has_arm_neon_dot_ = ((getauxval(AT_HWCAP) & HWCAP_ASIMDDP) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `github`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)


## H

### `HWCAP2_BF16`

```

#ifndef HWCAP2_BF16
#define HWCAP2_BF16 (1 << 14)
```

[↑ Back to docs](platform_cpp_docs.md)

### `HWCAP2_I8MM`

```

#ifndef HWCAP2_I8MM
#define HWCAP2_I8MM (1 << 13)
```

[↑ Back to docs](platform_cpp_docs.md)

### `HWCAP2_SVEI8MM`

```

#ifndef HWCAP2_SVEI8MM
#define HWCAP2_SVEI8MM (1 << 9)
```

[↑ Back to docs](platform_cpp_docs.md)

### `HWCAP_ASIMDDP`

```
// this capability bit.
#ifndef HWCAP_ASIMDDP
#define HWCAP_ASIMDDP (1 << 20)
```

[↑ Back to docs](platform_cpp_docs.md)

### `HWCAP_LOONGARCH_LASX`

```
    int hwcap = getauxval(AT_HWCAP);
    bool cap_lasx = hwcap & HWCAP_LOONGARCH_LASX;
    bool cap_lsx = hwcap & HWCAP_LOONGARCH_LSX;
```

[↑ Back to docs](platform_cpp_docs.md)

### `HWCAP_LOONGARCH_LSX`

```
    bool cap_lasx = hwcap & HWCAP_LOONGARCH_LASX;
    bool cap_lsx = hwcap & HWCAP_LOONGARCH_LSX;

```

[↑ Back to docs](platform_cpp_docs.md)

### `HasArmNeonDot`

```
    // HasDotProductInstructions = ((isar0_el1 >> 44) & 0xfu) == 0x1u;
    HasDotProductInstructions = MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeonDot();...
```

[↑ Back to docs](platform_cpp_docs.md)

### `HasArmNeon_I8MM`

```
    //
    if (MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_I8MM()) {
        this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchUmmla;
```

[↑ Back to docs](platform_cpp_docs.md)

### `HasDotProductInstructions`

```

    bool HasDotProductInstructions;

```

[↑ Back to docs](platform_cpp_docs.md)

### `HasP10Instructions`

```
    (defined(__clang__) && (__clang_major__ >= 12))
    bool HasP10Instructions = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH_3_1));
 ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `HasP9Instructions`

```

    bool HasP9Instructions = hwcap2 & PPC_FEATURE2_ARCH_3_00;
    if (HasP9Instructions) {
```

[↑ Back to docs](platform_cpp_docs.md)

### `Hybrid`

```
                //
                // Check if the processor supports Hybrid core architecture.
                //
```

[↑ Back to docs](platform_cpp_docs.md)

### `hack`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `has`

```
{
    has_arm_neon_dot_ = (IsProcessorFeaturePresent(PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `has_arm_neon_bf16_`

```

    has_arm_neon_bf16_ = ((getauxval(AT_HWCAP2) & HWCAP2_BF16) != 0);
}
```

[↑ Back to docs](platform_cpp_docs.md)

### `has_arm_neon_dot_`

```
{
    has_arm_neon_dot_ = (IsProcessorFeaturePresent(PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `has_arm_neon_i8mm_`

```

    has_arm_neon_i8mm_ = ((getauxval(AT_HWCAP2) & HWCAP2_I8MM) != 0);
    has_arm_sve_i8mm_ = ((getauxval(AT_HWCAP2) & HWCAP2_SVEI8MM) != 0);
```

[↑ Back to docs](platform_cpp_docs.md)

### `has_arm_sve_i8mm_`

```
    has_arm_neon_i8mm_ = ((getauxval(AT_HWCAP2) & HWCAP2_I8MM) != 0);
    has_arm_sve_i8mm_ = ((getauxval(AT_HWCAP2) & HWCAP2_SVEI8MM) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `has_fp16_`

```
    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
}
```

[↑ Back to docs](platform_cpp_docs.md)

### `https`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `hwcap`

```
#include <sys/auxv.h>
#include <asm/hwcap.h>
// N.B. Support building with older versions of asm/hwcap.h that do not define
```

[↑ Back to docs](platform_cpp_docs.md)

### `hwcap2`

```
#if defined(__linux__)
    unsigned long hwcap2 = getauxval(AT_HWCAP2);

```

[↑ Back to docs](platform_cpp_docs.md)


## I

### `I8MM`

```

#ifndef HWCAP2_I8MM
#define HWCAP2_I8MM (1 << 13)
```

[↑ Back to docs](platform_cpp_docs.md)

### `ID_AA64ISAR0_EL1`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `INT8`

```
                //
                // Check if the processor supports AMX-TILE and AMX-INT8
                // features.
```

[↑ Back to docs](platform_cpp_docs.md)

### `IsProcessorFeaturePresent`

```
{
    has_arm_neon_dot_ = (IsProcessorFeaturePresent(PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE) != 0);

```

[↑ Back to docs](platform_cpp_docs.md)

### `ifdef`

```

#ifdef MLAS_TARGET_AMD64_IX86

```

[↑ Back to docs](platform_cpp_docs.md)

### `ifndef`

```
// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
#define PF_ARM_V82_DP_INSTRUCTIONS_A...
```

[↑ Back to docs](platform_cpp_docs.md)

### `illegal`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `implementation`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `implements`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](platform_cpp_docs.md)

### `init`

```

    This routine initializes the platform support for this library.

```

[↑ Back to docs](platform_cpp_docs.md)

### `initializes`

```

    This routine initializes the platform support for this library.

```

[↑ Back to docs](platform_cpp_docs.md)

### `inline`

```

inline
uint64_t
```

[↑ Back to docs](platform_cpp_docs.md)

### `instruction`

```
    //
    // Check if the processor supports SSE 4.1 instructions.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `instructions`

```
    //
    // Check if the processor supports SSE 4.1 instructions.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `int`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveAvx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `int16_t`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const int16_t MlasOpmask16BitTableAvx512[16], 32) = {
    0x0000, 0x0001, 0x0003, 0x0007, 0x000F, 0x001F, 0x00...
```

[↑ Back to docs](platform_cpp_docs.md)

### `int8_t`

```

    this->ConvDepthwiseU8S8Kernel = MlasConvDepthwiseKernel<uint8_t, int8_t>;
    this->ConvDepthwiseU8U8Kernel = MlasConvDepthwiseKernel<uint8_t, ui...
```

[↑ Back to docs](platform_cpp_docs.md)

### `isar0_el1`

```
    //
    // uint64_t isar0_el1;
    // asm("mrs %[reg], ID_AA64ISAR0_EL1\n" : [reg] "=r"(isar0_el1) : :);
```

[↑ Back to docs](platform_cpp_docs.md)


## K

### `KernelM1Routine`

```

            this->KernelM1Routine = MlasSgemmKernelM1Avx;
            this->KernelM1TransposeBRoutine = MlasSgemmKernelM1TransposeBAvx;
```

[↑ Back to docs](platform_cpp_docs.md)

### `KernelM1TransposeBRoutine`

```
            this->KernelM1Routine = MlasSgemmKernelM1Avx;
            this->KernelM1TransposeBRoutine = MlasSgemmKernelM1TransposeBAvx;
            th...
```

[↑ Back to docs](platform_cpp_docs.md)


## L

### `L369`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `L379`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `LSX`

```
    //
    // Default to the baseline LSX support.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](platform_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](platform_cpp_docs.md)

### `Linux`

```

#endif // Windows vs Linux vs Unknown
#else // not MLAS_TARGET_ARM64
```

[↑ Back to docs](platform_cpp_docs.md)

### `LogisticKernelRoutine`

```
    this->ComputeExpF32Kernel = MlasComputeExpF32Kernel;
    this->LogisticKernelRoutine = MlasLogisticKernel;
    this->TanhKernelRoutine = MlasTanhK...
```

[↑ Back to docs](platform_cpp_docs.md)

### `level`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `library`

```

    This routine initializes the platform support for this library.

```

[↑ Back to docs](platform_cpp_docs.md)

### `load`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `logic`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `long`

```

    unsigned long bitmask = 0;
    long rc = syscall(SYS_arch_prctl, ARCH_REQ_XCOMP_PERM, XFEATURE_XTILEDATA);
```

[↑ Back to docs](platform_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasGetPreferredBufferAlignment(
```

[↑ Back to docs](platform_cpp_docs.md)

### `MLASCPUIDInfo`

```
#if defined(BUILD_MLAS_NO_ONNXRUNTIME)
MLASCPUIDInfo::MLASCPUIDInfo()
{
```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_CPUIDINFO`

```
    // HasDotProductInstructions = ((isar0_el1 >> 44) & 0xfu) == 0x1u;
    HasDotProductInstructions = MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeonDot();...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_DECLSPEC_ALIGN`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveAvx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_DEFAULT_PREFERRED_BUFFER_ALIGNMENT`

```
    this->NchwcBlockSize = 8;
    this->PreferredBufferAlignment = MLAS_DEFAULT_PREFERRED_BUFFER_ALIGNMENT;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_INTERNAL_DATA`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveAvx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_MAXIMUM_THREAD_COUNT`

```

    this->MaximumThreadCount = MLAS_MAXIMUM_THREAD_COUNT;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_PLATFORM`

```
#endif
MLAS_PLATFORM::MLAS_PLATFORM(
    void
```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```

#ifdef MLAS_TARGET_AMD64_IX86

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_TARGET_AMD64_IX86`

```

#ifdef MLAS_TARGET_AMD64_IX86

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```

#if defined(MLAS_TARGET_ARM64)
#if defined(_WIN32)
```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_TARGET_LARCH64`

```

#ifdef MLAS_TARGET_LARCH64

```

[↑ Back to docs](platform_cpp_docs.md)

### `MLAS_TARGET_POWER`

```

#if defined(MLAS_TARGET_POWER) && defined(__linux__)
#include <sys/auxv.h>
```

[↑ Back to docs](platform_cpp_docs.md)

### `Mac`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MaximumThreadCount`

```

    this->MaximumThreadCount = MLAS_MAXIMUM_THREAD_COUNT;

```

[↑ Back to docs](platform_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasAveragePoolingExcludePad`

```
    this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelSse;
    this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAvera...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasAveragePoolingIncludePad`

```
    this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAverageExcludePadFloatKernelSse;
    this->PoolFloatKernel[MlasAveragePoolingInclude...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeExpF32Kernel`

```
    this->PoolFloatKernel[MlasAveragePoolingIncludePad] = MlasPoolAverageIncludePadFloatKernelSse;
    this->ComputeExpF32Kernel = MlasComputeExpF32Ke...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeExpF32KernelAvx512F`

```
                    this->PoolFloatKernel[MlasAveragePoolingIncludePad] = MlasPoolAverageIncludePadFloatKernelAvx512F;
                    this->Compu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeExpF32KernelFma3`

```
                this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelFma3;
                this->ComputeExpF32Kernel = MlasComputeExpF32Kernel...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeLogSoftmaxOutputF32Kernel`

```
    this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32Kernel;
    this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSoftmaxOutputF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelAvx`

```
            this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32KernelAvx;
            this->ComputeLogSoftmaxOutputF32Kernel = MlasCompu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeLogSoftmaxOutputF32KernelLasx`

```
        this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32KernelLasx;
        this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSo...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeLogisticF32KernelFma3`

```
                this->ComputeExpF32Kernel = MlasComputeExpF32KernelFma3;
                this->LogisticKernelRoutine = MlasComputeLogisticF32KernelFma...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeSoftmaxOutputF32Kernel`

```
    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32Kernel;
    this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32Kernel;
    this->...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeSoftmaxOutputF32KernelAvx`

```
            this->PoolFloatKernel[MlasAveragePoolingIncludePad] = MlasPoolAverageIncludePadFloatKernelAvx;
            this->ComputeSoftmaxOutputF32Ke...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeSoftmaxOutputF32KernelLasx`

```
        this->ReduceMaximumF32Kernel = MlasReduceMaximumF32KernelLasx;
        this->ComputeSoftmaxOutputF32Kernel = MlasComputeSoftmaxOutputF32Kernel...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeSumExpF32Kernel`

```
    this->ErfKernelRoutine = MlasErfKernel;
    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32Kernel;
    this->ComputeSoftmaxOutputF32Kernel = M...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeSumExpF32KernelAvx512F`

```
                    this->ComputeExpF32Kernel = MlasComputeExpF32KernelAvx512F;
                    this->ComputeSumExpF32Kernel = MlasComputeSumExpF3...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeSumExpF32KernelFma3`

```
                this->ConvDepthwiseS8U8Kernel = MlasConvDepthwiseKernelAvx2<int8_t, uint8_t>;
                this->ComputeSumExpF32Kernel = MlasCompu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasComputeTanhF32KernelFma3`

```
                this->LogisticKernelRoutine = MlasComputeLogisticF32KernelFma3;
                this->TanhKernelRoutine = MlasComputeTanhF32KernelFma3...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseFloatKernelAvx`

```
            this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelAvx;
            this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelAvx;
  ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseFloatKernelAvx512F`

```
                    this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelAvx512F;
                    this->ConvDepthwiseFloatKernel = MlasConvDepthwi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseFloatKernelFma3`

```
                this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelFma3;
                this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKern...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseFloatKernelLSX`

```
        this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelLSX;
        this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelLSX;
        th...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseFloatKernelLasx`

```
        this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelLasx;
        this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelLasx;
        ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseFloatKernelSse`

```
    this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelSse;
    this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelSse;
    this->ConvPoin...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseKernel`

```

    this->ConvDepthwiseU8S8Kernel = MlasConvDepthwiseKernel<uint8_t, int8_t>;
    this->ConvDepthwiseU8U8Kernel = MlasConvDepthwiseKernel<uint8_t, ui...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvDepthwiseKernelAvx2`

```
                this->QLinearAddU8Kernel = MlasQLinearAddU8KernelAvx2;
                this->ConvDepthwiseU8S8Kernel = MlasConvDepthwiseKernelAvx2<uin...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwFloatKernelAvx`

```
            this->GemmDoubleKernel = MlasGemmDoubleKernelAvx;
            this->ConvNchwFloatKernel = MlasConvNchwFloatKernelAvx;
            this->Co...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwFloatKernelAvx512F`

```
                    this->GemmDoubleKernel = MlasGemmDoubleKernelAvx512F;
                    this->ConvNchwFloatKernel = MlasConvNchwFloatKernelAvx51...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwFloatKernelFma3`

```
                this->GemmDoubleKernel = MlasGemmDoubleKernelFma3;
                this->ConvNchwFloatKernel = MlasConvNchwFloatKernelFma3;
          ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwFloatKernelLSX`

```
        this->GemmDoubleKernel = MlasGemmDoubleKernelLSX;
        this->ConvNchwFloatKernel = MlasConvNchwFloatKernelLSX;
        this->ConvNchwcFloat...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwFloatKernelLasx`

```
        this->GemmDoubleKernel = MlasGemmDoubleKernelLasx;
        this->ConvNchwFloatKernel = MlasConvNchwFloatKernelLasx;
        this->ConvNchwcFlo...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwFloatKernelSse`

```
    this->GemmDoubleKernel = MlasGemmDoubleKernelSse;
    this->ConvNchwFloatKernel = MlasConvNchwFloatKernelSse;
    this->ConvNchwcFloatKernel = Mla...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwcFloatKernelAvx`

```
            this->ConvNchwFloatKernel = MlasConvNchwFloatKernelAvx;
            this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelAvx;
            ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwcFloatKernelAvx512F`

```
                    this->ConvNchwFloatKernel = MlasConvNchwFloatKernelAvx512F;
                    this->ConvNchwcFloatKernel = MlasConvNchwcFloatKer...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwcFloatKernelFma3`

```
                this->ConvNchwFloatKernel = MlasConvNchwFloatKernelFma3;
                this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelFma3;
  ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwcFloatKernelLSX`

```
        this->ConvNchwFloatKernel = MlasConvNchwFloatKernelLSX;
        this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelLSX;
        this->ConvDe...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwcFloatKernelLasx`

```
        this->ConvNchwFloatKernel = MlasConvNchwFloatKernelLasx;
        this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelLasx;
        this->Conv...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvNchwcFloatKernelSse`

```
    this->ConvNchwFloatKernel = MlasConvNchwFloatKernelSse;
    this->ConvNchwcFloatKernel = MlasConvNchwcFloatKernelSse;
    this->ConvDepthwiseFloat...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvPointwiseFloatKernelAvx`

```
            this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelAvx;
            this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKerne...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvPointwiseFloatKernelAvx512F`

```
                    this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelAvx512F;
                    this->ConvPointwiseFloatKernel = MlasCon...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvPointwiseFloatKernelFma3`

```
                this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelFma3;
                this->ConvPointwiseFloatKernel = MlasConvPointwiseF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvPointwiseFloatKernelLSX`

```
        this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelLSX;
        this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelLSX;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvPointwiseFloatKernelLasx`

```
        this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelLasx;
        this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelLasx;
...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvPointwiseFloatKernelSse`

```
    this->ConvDepthwiseFloatKernel = MlasConvDepthwiseFloatKernelSse;
    this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelSse;
    this->...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymDispatchAvx2`

```
                this->GemmU8U8Kernel = MlasGemmU8U8KernelAvx2;
                this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvx2;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymDispatchAvx512Core`

```
                        this->GemmU8U8Kernel = MlasGemmU8U8KernelAvx512Core;
                        this->ConvSymU8S8Dispatch = &MlasConvSymDispatchA...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymDispatchAvx512Vnni`

```
                            this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx512Vnni;
                            this->ConvSymU8S8Dispatch = &MlasConvSymD...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymDispatchAvxVnni`

```
                    this->GemvU8S8Kernel = MlasGemvU8S8KernelAvxVnni;
                    this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvxVnni;
   ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymS8DispatchDot`

```
        this->ConvSymU8S8Dispatch = &MlasConvSymU8DispatchDot;
        this->ConvSymS8S8Dispatch = &MlasConvSymS8DispatchDot;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymS8DispatchNeon`

```
    this->ConvSymU8S8Dispatch = &MlasConvSymU8DispatchNeon;
    this->ConvSymS8S8Dispatch = &MlasConvSymS8DispatchNeon;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymU8DispatchDot`

```
        this->SymmQgemmDispatch = &MlasSymmQgemmS8DispatchSdot;
        this->ConvSymU8S8Dispatch = &MlasConvSymU8DispatchDot;
        this->ConvSymS8...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasConvSymU8DispatchNeon`

```
    this->SymmQgemmDispatch = &MlasSymmQgemmS8DispatchNeon;
    this->ConvSymU8S8Dispatch = &MlasConvSymU8DispatchNeon;
    this->ConvSymS8S8Dispatch ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasDgemmKernel`

```
    this->GemmFloatKernel = MlasSgemmKernel;
    this->GemmDoubleKernel = MlasDgemmKernel;
    this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8Kern...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasDgemmKernelPOWER10`

```
        this->GemmFloatKernel = MlasSgemmKernelPOWER10;
        this->GemmDoubleKernel = MlasDgemmKernelPOWER10;
        this->GemmU8X8Dispatch = &Mla...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasErfKernel`

```
    this->TanhKernelRoutine = MlasTanhKernel;
    this->ErfKernelRoutine = MlasErfKernel;
    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32Kerne...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasErfKernelFma3`

```
                this->TanhKernelRoutine = MlasComputeTanhF32KernelFma3;
                this->ErfKernelRoutine = MlasErfKernelFma3;
                th...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasFpQ4GemmDispatchAvx512`

```
                        this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvx512Core;
                        this->FpQ4GemmDispatch = &MlasFpQ4GemmDisp...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemm8X8DispatchPOWER10`

```
        this->GemmDoubleKernel = MlasDgemmKernelPOWER10;
        this->GemmU8X8Dispatch = &MlasGemm8X8DispatchPOWER10;
    }
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmDoubleKernelAvx`

```
            this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4Avx;
            this->GemmDoubleKernel = MlasGemmDoubleKernelAvx;
          ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmDoubleKernelAvx512F`

```
                    this->GemmFloatKernel = MlasGemmFloatKernelAvx512F;
                    this->GemmDoubleKernel = MlasGemmDoubleKernelAvx512F;
    ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmDoubleKernelFma3`

```
                this->GemmFloatKernel = MlasGemmFloatKernelFma3;
                this->GemmDoubleKernel = MlasGemmDoubleKernelFma3;
                th...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmDoubleKernelLSX`

```
        this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4LSX;
        this->GemmDoubleKernel = MlasGemmDoubleKernelLSX;
        this->Conv...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmDoubleKernelLasx`

```
        this->GemmFloatKernel = MlasGemmFloatKernelLasx;
        this->GemmDoubleKernel = MlasGemmDoubleKernelLasx;
        this->ConvNchwFloatKernel ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmDoubleKernelSse`

```
    this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4Sse;
    this->GemmDoubleKernel = MlasGemmDoubleKernelSse;
    this->ConvNchwFloatKer...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmFloatKernelAvx`

```

            this->GemmFloatKernel = MlasGemmFloatKernelAvx;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmFloatKernelAvx512F`

```

                    this->GemmFloatKernel = MlasGemmFloatKernelAvx512F;
                    this->GemmDoubleKernel = MlasGemmDoubleKernelAvx512F;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmFloatKernelFma3`

```

                this->GemmFloatKernel = MlasGemmFloatKernelFma3;
                this->GemmDoubleKernel = MlasGemmDoubleKernelFma3;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmFloatKernelLSX`

```
    }else if( cap_lsx ){
        this->GemmFloatKernel = MlasGemmFloatKernelLSX;
        this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchLSX;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmFloatKernelLasx`

```
    if( cap_lasx ){
        this->GemmFloatKernel = MlasGemmFloatKernelLasx;
        this->GemmDoubleKernel = MlasGemmDoubleKernelLasx;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmFloatKernelSse`

```

    this->GemmFloatKernel = MlasGemmFloatKernelSse;
    this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchSse;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmS8S8DispatchSdot`

```
        this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchUdot;
        this->GemmS8S8Dispatch = &MlasGemmS8S8DispatchSdot;
        this->SymmQgemmDispatc...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmS8S8DispatchSmmla`

```
        this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchUmmla;
        this->GemmS8S8Dispatch = &MlasGemmS8S8DispatchSmmla;
    }
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8DispatchAmx`

```
                    if (MlasInitAMX()) {
                        this->GemmU8U8Dispatch = &MlasGemmU8S8DispatchAmx;
                        this->Gemm...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8DispatchAvx2`

```

                this->GemmU8S8Dispatch = &MlasGemmU8S8DispatchAvx2;
                this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx2;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8DispatchSse41`

```
    if ((Cpuid1[2] & 0x80000) != 0) {
        this->GemmU8S8Dispatch = &MlasGemmU8S8DispatchSse41;
    }
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8KernelAvx2`

```
                this->GemmU8S8Dispatch = &MlasGemmU8S8DispatchAvx2;
                this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx2;
                thi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8KernelAvx512Core`

```

                        this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx512Core;
                        this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx512C...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8KernelAvx512Vnni`

```
                            this->GemmU8U8Dispatch = &MlasGemmU8S8DispatchAvx2;
                            this->GemmU8S8Kernel = MlasGemmU8S8KernelA...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8S8KernelAvxVnni`

```
                    this->GemmU8U8Dispatch = &MlasGemmU8S8DispatchAvx2;
                    this->GemmU8S8Kernel = MlasGemmU8S8KernelAvxVnni;
        ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8U8DispatchAvx2`

```
                this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx2;
                this->GemmU8U8Dispatch = &MlasGemmU8U8DispatchAvx2;
                thi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8U8KernelAvx2`

```
                this->GemmU8U8Dispatch = &MlasGemmU8U8DispatchAvx2;
                this->GemmU8U8Kernel = MlasGemmU8U8KernelAvx2;
                thi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8U8KernelAvx512Core`

```
                        this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx512Core;
                        this->GemmU8U8Kernel = MlasGemmU8U8KernelAvx512Co...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8X8DispatchLSX`

```

        this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchLSX;
        this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchLSX;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8X8DispatchNeon`

```

    this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchNeon;
    this->GemmU8S8Dispatch = &MlasGemmX8S8DispatchNeon;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8X8DispatchSse`

```
    this->GemmFloatKernel = MlasGemmFloatKernelSse;
    this->GemmU8S8Dispatch = &MlasGemmU8X8DispatchSse;
    this->GemmU8U8Dispatch = &MlasGemmU8X8D...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8X8DispatchUdot`

```
    if (HasDotProductInstructions) {
        this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchUdot;
        this->GemmU8S8Dispatch = &MlasGemmU8X8Dispatc...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmU8X8DispatchUmmla`

```
    if (MLAS_CPUIDINFO::GetCPUIDInfo().HasArmNeon_I8MM()) {
        this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchUmmla;
        this->GemmU8S8Dispatc...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemmX8S8DispatchNeon`

```
    this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchNeon;
    this->GemmU8S8Dispatch = &MlasGemmX8S8DispatchNeon;
    this->GemmS8S8Dispatch = &MlasGemm...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemvU8S8KernelAvx2`

```
                this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx2;
                this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx2;
                this->Ge...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemvU8S8KernelAvx512Core`

```
                        this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx512Core;
                        this->GemvU8S8Kernel = MlasGemvU8S8KernelAvx512Co...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemvU8S8KernelAvx512Vnni`

```
                            this->GemmU8S8Kernel = MlasGemmU8S8KernelAvx512Vnni;
                            this->GemvU8S8Kernel = MlasGemvU8S8Kernel...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGemvU8S8KernelAvxVnni`

```
                    this->GemmU8S8Kernel = MlasGemmU8S8KernelAvxVnni;
                    this->GemvU8S8Kernel = MlasGemvU8S8KernelAvxVnni;
          ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasGetPreferredBufferAlignment`

```
MLASCALL
MlasGetPreferredBufferAlignment(
    void
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasInitAMX`

```
bool
MlasInitAMX()
{
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasLogisticKernel`

```
    this->ComputeExpF32Kernel = MlasComputeExpF32Kernel;
    this->LogisticKernelRoutine = MlasLogisticKernel;
    this->TanhKernelRoutine = MlasTanhK...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasMaskMoveAvx`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveAvx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasMaskMoveLasx`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveLasx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasMaskMoveTableAvx`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveTableAvx[16], 32) = {
    0xFFFFFFFF, 0xFFFFFFFF, 0xFFFFFFFF, 0xFFFFFFFF, 0xFFFFFFF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasMaskMoveTableLasx`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveTableLasx[16], 32) = {
    0xFFFFFFFF, 0xFFFFFFFF, 0xFFFFFFFF, 0xFFFFFFFF, 0xFFFFFF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasMaximumPooling`

```
    this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelSse;
    this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelSse;
 ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasOpmask16BitTableAvx512`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const int16_t MlasOpmask16BitTableAvx512[16], 32) = {
    0x0000, 0x0001, 0x0003, 0x0007, 0x000F, 0x001F, 0x00...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPlatformU8S8Overflow`

```
MLASCALL
MlasPlatformU8S8Overflow(
    void
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageExcludePadFloatKernelAvx`

```
            this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelAvx;
            this->PoolFloatKernel[MlasAveragePoolingExcludePad]...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageExcludePadFloatKernelAvx512F`

```
                    this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelAvx512F;
                    this->PoolFloatKernel[MlasAvera...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageExcludePadFloatKernelLSX`

```
        this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelLSX;
        this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasP...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageExcludePadFloatKernelLasx`

```
        this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelLasx;
        this->PoolFloatKernel[MlasAveragePoolingExcludePad] = Mlas...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageExcludePadFloatKernelSse`

```
    this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelSse;
    this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAvera...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageIncludePadFloatKernelAvx`

```
            this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAverageExcludePadFloatKernelAvx;
            this->PoolFloatKernel[MlasAvera...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageIncludePadFloatKernelAvx512F`

```
                    this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAverageExcludePadFloatKernelAvx512F;
                    this->PoolF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageIncludePadFloatKernelLSX`

```
        this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAverageExcludePadFloatKernelLSX;
        this->PoolFloatKernel[MlasAveragePoolin...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageIncludePadFloatKernelLasx`

```
        this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAverageExcludePadFloatKernelLasx;
        this->PoolFloatKernel[MlasAveragePooli...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolAverageIncludePadFloatKernelSse`

```
    this->PoolFloatKernel[MlasAveragePoolingExcludePad] = MlasPoolAverageExcludePadFloatKernelSse;
    this->PoolFloatKernel[MlasAveragePoolingInclude...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolMaximumFloatKernelAvx`

```
            this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelAvx;
            this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumF...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolMaximumFloatKernelAvx512F`

```
                    this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelAvx512F;
                    this->PoolFloatKernel[MlasMaximumPooling...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolMaximumFloatKernelLSX`

```

        this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelLSX;
        this->PoolFloatKernel[MlasAveragePoolingExcludePad] = Mlas...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolMaximumFloatKernelLasx`

```
        this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelLasx;
        this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKer...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasPoolMaximumFloatKernelSse`

```
    this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelSse;
    this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelSse;
 ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQ8Q4GemmDispatchAvx512vnni`

```
                            this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvx512Vnni;
                            this->Q8Q4GemmDispatch = &MlasQ8Q4...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQLinearAddS8Kernel`

```
    this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF32Kernel;
    this->QLinearAddS8Kernel = MlasQLinearAddS8Kernel;
    this->QLinearA...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQLinearAddS8KernelAvx2`

```
                this->ErfKernelRoutine = MlasErfKernelFma3;
                this->QLinearAddS8Kernel = MlasQLinearAddS8KernelAvx2;
                thi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQLinearAddU8Kernel`

```
    this->QLinearAddS8Kernel = MlasQLinearAddS8Kernel;
    this->QLinearAddU8Kernel = MlasQLinearAddU8Kernel;
    this->QuantizeLinearS8Kernel = MlasQ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQLinearAddU8KernelAvx2`

```
                this->QLinearAddS8Kernel = MlasQLinearAddS8KernelAvx2;
                this->QLinearAddU8Kernel = MlasQLinearAddU8KernelAvx2;
        ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearS16Kernel`

```
    this->QuantizeLinearU8Kernel = MlasQuantizeLinearU8Kernel;
    this->QuantizeLinearS16Kernel = MlasQuantizeLinearS16Kernel;
    this->QuantizeLine...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearS4Kernel`

```
    this->QuantizeLinearU16Kernel = MlasQuantizeLinearU16Kernel;
    this->QuantizeLinearS4Kernel = MlasQuantizeLinearS4Kernel;
    this->QuantizeLine...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearS8Kernel`

```
    this->QLinearAddU8Kernel = MlasQLinearAddU8Kernel;
    this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8Kernel;
    this->QuantizeLinearU8Kernel...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearS8KernelAvx512F`

```
                    this->ReduceMaximumF32Kernel = MlasReduceMaximumF32KernelAvx512F;
                    this->QuantizeLinearS8Kernel = MlasQuantizeL...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearS8KernelVSX`

```
    if (HasP9Instructions) {
        this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8KernelVSX;
        this->QuantizeLinearU8Kernel = MlasQuantize...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearU16Kernel`

```
    this->QuantizeLinearS16Kernel = MlasQuantizeLinearS16Kernel;
    this->QuantizeLinearU16Kernel = MlasQuantizeLinearU16Kernel;
    this->QuantizeLi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearU4Kernel`

```
    this->QuantizeLinearS4Kernel = MlasQuantizeLinearS4Kernel;
    this->QuantizeLinearU4Kernel = MlasQuantizeLinearU4Kernel;

```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearU8Kernel`

```
    this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8Kernel;
    this->QuantizeLinearU8Kernel = MlasQuantizeLinearU8Kernel;
    this->QuantizeLinear...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearU8KernelAvx512F`

```
                    this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8KernelAvx512F;
                    this->QuantizeLinearU8Kernel = MlasQuantizeL...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasQuantizeLinearU8KernelVSX`

```
        this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8KernelVSX;
        this->QuantizeLinearU8Kernel = MlasQuantizeLinearU8KernelVSX;
    }
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReadExtendedControlRegister`

```
uint64_t
MlasReadExtendedControlRegister(
    unsigned int ext_ctrl_reg
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReduceMaximumF32Kernel`

```
    this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSoftmaxOutputF32Kernel;
    this->ReduceMaximumF32Kernel = MlasReduceMaximumF32Kernel;
    ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReduceMaximumF32KernelAvx`

```
            this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSoftmaxOutputF32KernelAvx;
            this->ReduceMaximumF32Kernel = MlasReduceMax...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReduceMaximumF32KernelAvx512F`

```
                    this->ComputeSumExpF32Kernel = MlasComputeSumExpF32KernelAvx512F;
                    this->ReduceMaximumF32Kernel = MlasReduceMax...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReduceMaximumF32KernelLasx`

```
        this->PoolFloatKernel[MlasAveragePoolingIncludePad] = MlasPoolAverageIncludePadFloatKernelLasx;
        this->ReduceMaximumF32Kernel = MlasRed...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReduceMinimumMaximumF32Kernel`

```
    this->ReduceMaximumF32Kernel = MlasReduceMaximumF32Kernel;
    this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF32Kernel;
    this->...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasReduceMinimumMaximumF32KernelAvx`

```
            this->ReduceMaximumF32Kernel = MlasReduceMaximumF32KernelAvx;
            this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF3...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSQNBitGemmDispatchAvx2`

```
                this->ComputeSumExpF32Kernel = MlasComputeSumExpF32KernelFma3;
                this->SQNBitGemmDispatch = &MlasSQNBitGemmDispatchAvx2;...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSQNBitGemmDispatchAvx512`

```
                        this->FpQ4GemmDispatch = &MlasFpQ4GemmDispatchAvx512;
                        this->SQNBitGemmDispatch = &MlasSQNBitGemmDispat...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSQNBitGemmDispatchAvx512vnni`

```
                            this->Q8Q4GemmDispatch = &MlasQ8Q4GemmDispatchAvx512vnni;
                            this->SQNBitGemmDispatch = &MlasSQNB...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSQNBitGemmDispatchNeon`

```

        // MlasSQNBitGemmDispatchNeon has a dependency on dot product instructions
        this->SQNBitGemmDispatch = &MlasSQNBitGemmDispatchNeon;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmKernel`

```

            this->KernelM1Routine = MlasSgemmKernelM1Avx;
            this->KernelM1TransposeBRoutine = MlasSgemmKernelM1TransposeBAvx;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmKernelM1Avx`

```

            this->KernelM1Routine = MlasSgemmKernelM1Avx;
            this->KernelM1TransposeBRoutine = MlasSgemmKernelM1TransposeBAvx;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmKernelM1TransposeBAvx`

```
            this->KernelM1Routine = MlasSgemmKernelM1Avx;
            this->KernelM1TransposeBRoutine = MlasSgemmKernelM1TransposeBAvx;
            th...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmKernelPOWER10`

```
    if (HasP10Instructions) {
        this->GemmFloatKernel = MlasSgemmKernelPOWER10;
        this->GemmDoubleKernel = MlasDgemmKernelPOWER10;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmTransposePackB16x4Avx`

```
            this->KernelM1TransposeBRoutine = MlasSgemmKernelM1TransposeBAvx;
            this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmTransposePackB16x4LSX`

```
        this->GemmU8U8Dispatch = &MlasGemmU8X8DispatchLSX;
        this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4LSX;
        this->Gem...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmTransposePackB16x4Lasx`

```
        this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSoftmaxOutputF32KernelLasx;
        this->TransposePackB16x4Routine = MlasSgemmTranspos...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSgemmTransposePackB16x4Sse`

```

    this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4Sse;
    this->GemmDoubleKernel = MlasGemmDoubleKernelSse;
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSymmQgemmS8DispatchNeon`

```
    this->GemmS8S8Dispatch = &MlasGemmX8S8DispatchNeon;
    this->SymmQgemmDispatch = &MlasSymmQgemmS8DispatchNeon;
    this->ConvSymU8S8Dispatch = &M...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasSymmQgemmS8DispatchSdot`

```
        this->GemmS8S8Dispatch = &MlasGemmS8S8DispatchSdot;
        this->SymmQgemmDispatch = &MlasSymmQgemmS8DispatchSdot;
        this->ConvSymU8S8D...
```

[↑ Back to docs](platform_cpp_docs.md)

### `MlasTanhKernel`

```
    this->LogisticKernelRoutine = MlasLogisticKernel;
    this->TanhKernelRoutine = MlasTanhKernel;
    this->ErfKernelRoutine = MlasErfKernel;
```

[↑ Back to docs](platform_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](platform_cpp_docs.md)

### `mach`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `mask`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `masks`

```
//
// Stores a table of AVX vmaskmovps/vmaskmovpd load/store masks.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](platform_cpp_docs.md)

### `module`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `more`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `mrs`

```
    // uint64_t isar0_el1;
    // asm("mrs %[reg], ID_AA64ISAR0_EL1\n" : [reg] "=r"(isar0_el1) : :);
    // HasDotProductInstructions = ((isar0_el1 >>...
```

[↑ Back to docs](platform_cpp_docs.md)

### `mutex`

```
#include <thread>
#include <mutex>

```

[↑ Back to docs](platform_cpp_docs.md)


## N

### `NOT`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](platform_cpp_docs.md)

### `NchwcBlockSize`

```

    this->NchwcBlockSize = 8;
    this->PreferredBufferAlignment = MLAS_DEFAULT_PREFERRED_BUFFER_ALIGNMENT;
```

[↑ Back to docs](platform_cpp_docs.md)

### `Need`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](platform_cpp_docs.md)

### `not`

```
#include <asm/hwcap.h>
// N.B. Support building with older versions of asm/hwcap.h that do not define
// this capability bit.
```

[↑ Back to docs](platform_cpp_docs.md)

### `nullptr`

```
            this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF32KernelAvx;
            this->GemmU8U8Kernel = nullptr;

```

[↑ Back to docs](platform_cpp_docs.md)


## O

### `ORT_MINIMAL_BUILD`

```

#if !defined(ORT_MINIMAL_BUILD)

```

[↑ Back to docs](platform_cpp_docs.md)

### `OSXSAVE`

```
    //
    // Check if the processor supports the AVX and OSXSAVE features.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `older`

```
#include <asm/hwcap.h>
// N.B. Support building with older versions of asm/hwcap.h that do not define
// this capability bit.
```

[↑ Back to docs](platform_cpp_docs.md)

### `operating`

```
        //
        // Check if the operating system supports saving SSE and AVX states.
        //
```

[↑ Back to docs](platform_cpp_docs.md)

### `opmask`

```
//
// Stores a table of AVX512 opmask register values.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `other`

```
    // Do NOT use ID_AA64ISAR0_EL1. It causes illegal instruction errors on Mac M1 and ARMv8-A chips
    // as well as failing on other ARM chips as i...
```

[↑ Back to docs](platform_cpp_docs.md)


## P

### `PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE`

```
// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
#define PF_ARM_V82_DP_INSTRUCTIONS_A...
```

[↑ Back to docs](platform_cpp_docs.md)

### `POWER10`

```

#if defined(POWER10)
#if (defined(__GNUC__) && ((__GNUC__ > 10) || (__GNUC__== 10 && __GNUC_MINOR__ >= 2))) || \
```

[↑ Back to docs](platform_cpp_docs.md)

### `PPC_FEATURE2_ARCH_3_00`

```

    bool HasP9Instructions = hwcap2 & PPC_FEATURE2_ARCH_3_00;
    if (HasP9Instructions) {
```

[↑ Back to docs](platform_cpp_docs.md)

### `PPC_FEATURE2_ARCH_3_1`

```
    (defined(__clang__) && (__clang_major__ >= 12))
    bool HasP10Instructions = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH_3_1));
 ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `PPC_FEATURE2_MMA`

```
    (defined(__clang__) && (__clang_major__ >= 12))
    bool HasP10Instructions = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH_3_1));
 ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `PoolFloatKernel`

```
    this->ConvPointwiseFloatKernel = MlasConvPointwiseFloatKernelSse;
    this->PoolFloatKernel[MlasMaximumPooling] = MlasPoolMaximumFloatKernelSse;
 ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `PreferredBufferAlignment`

```
    this->NchwcBlockSize = 8;
    this->PreferredBufferAlignment = MLAS_DEFAULT_PREFERRED_BUFFER_ALIGNMENT;

```

[↑ Back to docs](platform_cpp_docs.md)

### `performance`

```
    with this library. Buffers that are not byte aligned to this value will
    function, but will not achieve best performance.

```

[↑ Back to docs](platform_cpp_docs.md)

### `platform`

```

    platform.cpp

```

[↑ Back to docs](platform_cpp_docs.md)

### `precise`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `preferred`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `privileges`

```
    // as well as failing on other ARM chips as it is an EL1 level register that requires extra
    // privileges to read.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `processor`

```
//
// Reads the processor extended control register to determine platform
// capabilities.
```

[↑ Back to docs](platform_cpp_docs.md)

### `product`

```
    //
    // Check if the processor supports ASIMD dot product instructions.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `pytorch`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)


## Q

### `Q8Q4GemmDispatch`

```
                            this->ConvSymU8S8Dispatch = &MlasConvSymDispatchAvx512Vnni;
                            this->Q8Q4GemmDispatch = &MlasQ8Q4...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QLinearAddS8Kernel`

```
    this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF32Kernel;
    this->QLinearAddS8Kernel = MlasQLinearAddS8Kernel;
    this->QLinearA...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QLinearAddU8Kernel`

```
    this->QLinearAddS8Kernel = MlasQLinearAddS8Kernel;
    this->QLinearAddU8Kernel = MlasQLinearAddU8Kernel;
    this->QuantizeLinearS8Kernel = MlasQ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QuantizeLinearS16Kernel`

```
    this->QuantizeLinearU8Kernel = MlasQuantizeLinearU8Kernel;
    this->QuantizeLinearS16Kernel = MlasQuantizeLinearS16Kernel;
    this->QuantizeLine...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QuantizeLinearS4Kernel`

```
    this->QuantizeLinearU16Kernel = MlasQuantizeLinearU16Kernel;
    this->QuantizeLinearS4Kernel = MlasQuantizeLinearS4Kernel;
    this->QuantizeLine...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QuantizeLinearS8Kernel`

```
    this->QLinearAddU8Kernel = MlasQLinearAddU8Kernel;
    this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8Kernel;
    this->QuantizeLinearU8Kernel...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QuantizeLinearU16Kernel`

```
    this->QuantizeLinearS16Kernel = MlasQuantizeLinearS16Kernel;
    this->QuantizeLinearU16Kernel = MlasQuantizeLinearU16Kernel;
    this->QuantizeLi...
```

[↑ Back to docs](platform_cpp_docs.md)

### `QuantizeLinearU4Kernel`

```
    this->QuantizeLinearS4Kernel = MlasQuantizeLinearS4Kernel;
    this->QuantizeLinearU4Kernel = MlasQuantizeLinearU4Kernel;

```

[↑ Back to docs](platform_cpp_docs.md)

### `QuantizeLinearU8Kernel`

```
    this->QuantizeLinearS8Kernel = MlasQuantizeLinearS8Kernel;
    this->QuantizeLinearU8Kernel = MlasQuantizeLinearU8Kernel;
    this->QuantizeLinear...
```

[↑ Back to docs](platform_cpp_docs.md)


## R

### `Reads`

```
//
// Reads the processor extended control register to determine platform
// capabilities.
```

[↑ Back to docs](platform_cpp_docs.md)

### `ReduceMaximumF32Kernel`

```
    this->ComputeLogSoftmaxOutputF32Kernel = MlasComputeLogSoftmaxOutputF32Kernel;
    this->ReduceMaximumF32Kernel = MlasReduceMaximumF32Kernel;
    ...
```

[↑ Back to docs](platform_cpp_docs.md)

### `ReduceMinimumMaximumF32Kernel`

```
    this->ReduceMaximumF32Kernel = MlasReduceMaximumF32Kernel;
    this->ReduceMinimumMaximumF32Kernel = MlasReduceMinimumMaximumF32Kernel;
    this->...
```

[↑ Back to docs](platform_cpp_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](platform_cpp_docs.md)

### `Returns`

```

    Returns the preferred byte alignment for buffers.

```

[↑ Back to docs](platform_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](platform_cpp_docs.md)

### `raw`

```

    // raw hack! Need CPUIDInfo implementation for more precise detection
    has_fp16_ = has_arm_neon_dot_;
```

[↑ Back to docs](platform_cpp_docs.md)

### `read`

```

#include <thread>
#include <mutex>
```

[↑ Back to docs](platform_cpp_docs.md)

### `reg`

```
//
// Stores a table of AVX512 opmask register values.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `register`

```
//
// Stores a table of AVX512 opmask register values.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `requires`

```
    // Do NOT use ID_AA64ISAR0_EL1. It causes illegal instruction errors on Mac M1 and ARMv8-A chips
    // as well as failing on other ARM chips as i...
```

[↑ Back to docs](platform_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](platform_cpp_docs.md)

### `return`

```
#if defined(_WIN32)
    return _xgetbv(ext_ctrl_reg);
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `returns`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](platform_cpp_docs.md)

### `routine`

```

    This routine initializes the platform support for this library.

```

[↑ Back to docs](platform_cpp_docs.md)


## S

### `SDK`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `SQNBitGemmDispatch`

```
                this->ComputeSumExpF32Kernel = MlasComputeSumExpF32KernelFma3;
                this->SQNBitGemmDispatch = &MlasSQNBitGemmDispatchAvx2;...
```

[↑ Back to docs](platform_cpp_docs.md)

### `SSE`

```
    //
    // Default to the baseline SSE2 support.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `SSE2`

```
    //
    // Default to the baseline SSE2 support.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `SYS_arch_prctl`

```
    unsigned long bitmask = 0;
    long rc = syscall(SYS_arch_prctl, ARCH_REQ_XCOMP_PERM, XFEATURE_XTILEDATA);
    if (rc) {
```

[↑ Back to docs](platform_cpp_docs.md)

### `Stores`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `Support`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `SymmQgemmDispatch`

```
    this->GemmS8S8Dispatch = &MlasGemmX8S8DispatchNeon;
    this->SymmQgemmDispatch = &MlasSymmQgemmS8DispatchNeon;
    this->ConvSymU8S8Dispatch = &M...
```

[↑ Back to docs](platform_cpp_docs.md)

### `saving`

```
        //
        // Check if the operating system supports saving SSE and AVX states.
        //
```

[↑ Back to docs](platform_cpp_docs.md)

### `select`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `size_t`

```

size_t
MLASCALL
```

[↑ Back to docs](platform_cpp_docs.md)

### `some`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `special`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `src`

```
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959002f82...
```

[↑ Back to docs](platform_cpp_docs.md)

### `state`

```
        //
        // Check if the operating system supports saving SSE and AVX states.
        //
```

[↑ Back to docs](platform_cpp_docs.md)

### `states`

```
        //
        // Check if the operating system supports saving SSE and AVX states.
        //
```

[↑ Back to docs](platform_cpp_docs.md)

### `std`

```
#include <sys/syscall.h>
#include <unistd.h>
#endif
```

[↑ Back to docs](platform_cpp_docs.md)

### `store`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `support`

```

    This routine initializes the platform support for this library.

```

[↑ Back to docs](platform_cpp_docs.md)

### `supports`

```
    //
    // Check if the processor supports SSE 4.1 instructions.
    //
```

[↑ Back to docs](platform_cpp_docs.md)

### `sys`

```
#if defined(MLAS_TARGET_POWER) && defined(__linux__)
#include <sys/auxv.h>
#endif
```

[↑ Back to docs](platform_cpp_docs.md)

### `syscall`

```
#if defined(__linux__)
#include <sys/syscall.h>
#include <unistd.h>
```

[↑ Back to docs](platform_cpp_docs.md)

### `sysctl`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `system`

```
        //
        // Check if the operating system supports saving SSE and AVX states.
        //
```

[↑ Back to docs](platform_cpp_docs.md)


## T

### `TILE`

```

#if !defined(XFEATURE_MASK_XTILE)
#define XFEATURE_XTILECFG 17
```

[↑ Back to docs](platform_cpp_docs.md)

### `TanhKernelRoutine`

```
    this->LogisticKernelRoutine = MlasLogisticKernel;
    this->TanhKernelRoutine = MlasTanhKernel;
    this->ErfKernelRoutine = MlasErfKernel;
```

[↑ Back to docs](platform_cpp_docs.md)

### `This`

```

    This module implements logic to select the best configuration for the
    this platform.
```

[↑ Back to docs](platform_cpp_docs.md)

### `ThreadedBufHolder`

```
#ifdef _MSC_VER
thread_local std::unique_ptr<uint8_t, decltype(&_aligned_free)> ThreadedBufHolder(nullptr, &_aligned_free);
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `ThreadedBufSize`

```

thread_local size_t ThreadedBufSize = 0;
#ifdef _MSC_VER
```

[↑ Back to docs](platform_cpp_docs.md)

### `TransposePackB16x4Routine`

```

    this->TransposePackB16x4Routine = MlasSgemmTransposePackB16x4Sse;
    this->GemmDoubleKernel = MlasGemmDoubleKernelSse;
```

[↑ Back to docs](platform_cpp_docs.md)

### `table`

```
//
// Stores a table of AVX vmaskmovps/vmaskmovpd load/store masks.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `that`

```
#include <asm/hwcap.h>
// N.B. Support building with older versions of asm/hwcap.h that do not define
// this capability bit.
```

[↑ Back to docs](platform_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](platform_cpp_docs.md)

### `this`

```
    This module implements logic to select the best configuration for the
    this platform.

```

[↑ Back to docs](platform_cpp_docs.md)

### `thread`

```

#include <thread>
#include <mutex>
```

[↑ Back to docs](platform_cpp_docs.md)

### `thread_local`

```

thread_local size_t ThreadedBufSize = 0;
#ifdef _MSC_VER
```

[↑ Back to docs](platform_cpp_docs.md)

### `true`

```
    if (bitmask & XFEATURE_MASK_XTILE) {
        return true;
    }
```

[↑ Back to docs](platform_cpp_docs.md)


## U

### `Unknown`

```

#endif // Windows vs Linux vs Unknown
#else // not MLAS_TARGET_ARM64
```

[↑ Back to docs](platform_cpp_docs.md)

### `Use`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `uint32_t`

```

MLAS_INTERNAL_DATA MLAS_DECLSPEC_ALIGN(const uint32_t MlasMaskMoveAvx[8], 32) = { 0, 1, 2, 3, 4, 5, 6, 7 };

```

[↑ Back to docs](platform_cpp_docs.md)

### `uint64_t`

```
inline
uint64_t
MlasReadExtendedControlRegister(
```

[↑ Back to docs](platform_cpp_docs.md)

### `uint8_t`

```

    this->ConvDepthwiseU8S8Kernel = MlasConvDepthwiseKernel<uint8_t, int8_t>;
    this->ConvDepthwiseU8U8Kernel = MlasConvDepthwiseKernel<uint8_t, ui...
```

[↑ Back to docs](platform_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](platform_cpp_docs.md)

### `unique_ptr`

```
#ifdef _MSC_VER
thread_local std::unique_ptr<uint8_t, decltype(&_aligned_free)> ThreadedBufHolder(nullptr, &_aligned_free);
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `unistd`

```
#include <sys/syscall.h>
#include <unistd.h>
#endif
```

[↑ Back to docs](platform_cpp_docs.md)

### `unsigned`

```
MlasReadExtendedControlRegister(
    unsigned int ext_ctrl_reg
)
```

[↑ Back to docs](platform_cpp_docs.md)

### `use`

```
    // https://github.com/pytorch/cpuinfo/blob/959002f82d7962a473d8bf301845f2af720e0aa4/src/arm/mach/init.c#L369-L379
    // Do NOT use ID_AA64ISAR0_E...
```

[↑ Back to docs](platform_cpp_docs.md)

### `used`

```

    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this valu...
```

[↑ Back to docs](platform_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](platform_cpp_docs.md)

### `value`

```
//
// Stores a table of AVX512 opmask register values.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `values`

```
//
// Stores a table of AVX512 opmask register values.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `vector`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `versions`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `vmaskmovpd`

```
//
// Stores a table of AVX vmaskmovps/vmaskmovpd load/store masks.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `vmaskmovps`

```
//
// Stores a vector to build a conditional load/store mask for vmaskmovps.
//
```

[↑ Back to docs](platform_cpp_docs.md)

### `void`

```
MLAS_PLATFORM::MLAS_PLATFORM(
    void
    )
```

[↑ Back to docs](platform_cpp_docs.md)


## W

### `Windows`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)

### `well`

```
    // Do NOT use ID_AA64ISAR0_EL1. It causes illegal instruction errors on Mac M1 and ARMv8-A chips
    // as well as failing on other ARM chips as i...
```

[↑ Back to docs](platform_cpp_docs.md)

### `which`

```
#else
    // Use the cpuinfo value which is read from sysctl and has some additional special cases.
    // https://github.com/pytorch/cpuinfo/blob/959...
```

[↑ Back to docs](platform_cpp_docs.md)

### `will`

```
    This routine returns the preferred byte alignment for buffers that are used
    with this library. Buffers that are not byte aligned to this value...
```

[↑ Back to docs](platform_cpp_docs.md)

### `with`

```

// N.B. Support building with downlevel versions of the Windows SDK.
#ifndef PF_ARM_V82_DP_INSTRUCTIONS_AVAILABLE
```

[↑ Back to docs](platform_cpp_docs.md)


## X

### `XFEATURE_MASK_XTILE`

```

#if !defined(XFEATURE_MASK_XTILE)
#define XFEATURE_XTILECFG 17
```

[↑ Back to docs](platform_cpp_docs.md)

### `XFEATURE_MASK_XTILECFG`

```
#define XFEATURE_XTILEDATA 18
#define XFEATURE_MASK_XTILECFG (1 << XFEATURE_XTILECFG)
#define XFEATURE_MASK_XTILEDATA (1 << XFEATURE_XTILEDATA)
```

[↑ Back to docs](platform_cpp_docs.md)

### `XFEATURE_MASK_XTILEDATA`

```
#define XFEATURE_MASK_XTILECFG (1 << XFEATURE_XTILECFG)
#define XFEATURE_MASK_XTILEDATA (1 << XFEATURE_XTILEDATA)
#define XFEATURE_MASK_XTILE (XFEATUR...
```

[↑ Back to docs](platform_cpp_docs.md)

### `XFEATURE_XTILECFG`

```
#if !defined(XFEATURE_MASK_XTILE)
#define XFEATURE_XTILECFG 17
#define XFEATURE_XTILEDATA 18
```

[↑ Back to docs](platform_cpp_docs.md)

### `XFEATURE_XTILEDATA`

```
#define XFEATURE_XTILECFG 17
#define XFEATURE_XTILEDATA 18
#define XFEATURE_MASK_XTILECFG (1 << XFEATURE_XTILECFG)
```

[↑ Back to docs](platform_cpp_docs.md)

### `xcr0`

```

        uint64_t xcr0 = MlasReadExtendedControlRegister(_XCR_XFEATURE_ENABLED_MASK);

```

[↑ Back to docs](platform_cpp_docs.md)

### `xgetbv`

```
#if defined(_WIN32)
    return _xgetbv(ext_ctrl_reg);
#else
```

[↑ Back to docs](platform_cpp_docs.md)


## _

### `_aligned_free`

```
#ifdef _MSC_VER
thread_local std::unique_ptr<uint8_t, decltype(&_aligned_free)> ThreadedBufHolder(nullptr, &_aligned_free);
#else
```

[↑ Back to docs](platform_cpp_docs.md)

### `_xgetbv`

```
#if defined(_WIN32)
    return _xgetbv(ext_ctrl_reg);
#else
```

[↑ Back to docs](platform_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
