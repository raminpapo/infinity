# Keywords Index: convsym.cpp

**Source:** `third_party/mlas/lib/convsym.cpp`
**Total Keywords:** 221

---


## A

### `ARM64`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx512Vnni;
#elif defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL MlasConvSymS8Kernel...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](convsym_cpp_docs.md)

### `AlignedGroupCount`

```
#endif
            size_t AlignedGroupCount = (GroupCount + GroupAlign - 1) & ~(GroupAlign - 1);

```

[↑ Back to docs](convsym_cpp_docs.md)

### `AlignedOutputChannels`

```

        size_t AlignedOutputChannels = (OutputChannels + OutputChannelPackCount - 1) / OutputChannelPackCount * OutputChannelPackCount;
        retur...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `and`

```
//
// Specialized depthwise conv kernels for 3x3 and 5x5 filters
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `auto`

```
#if defined(MLAS_TARGET_ARM64)
    const auto Kernel =
        (Params.InputIsSigned && MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd())
```

[↑ Back to docs](convsym_cpp_docs.md)


## B

### `Bias`

```

            PostProcessParams.Bias = Params.Bias + co;
            PostProcessParams.Scale = Params.Scale + (Params.PerChannelScale ? co : 0);
```

[↑ Back to docs](convsym_cpp_docs.md)

### `bool`

```
    uint8_t KernelDepthwiseOutputCount;
    bool FixupInputZeroPoint;
};
```

[↑ Back to docs](convsym_cpp_docs.md)

### `buffer`

```
        if (KernelSize <= 1) {
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
```

[↑ Back to docs](convsym_cpp_docs.md)


## C

### `ChannelCount`

```
    size_t OutputChannels,
    unsigned ChannelCount,
    unsigned OutputCount,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `ChannelOffset`

```
    size_t Channels,
    size_t ChannelOffset,
    unsigned ChannelCount,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Channels`

```
    size_t KernelSize,
    size_t InputChannels,
    size_t OutputChannels,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `ConvSymDispatch`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx2 = {
    MlasConvSymKernelAvx2,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `ConvSymS8S8Dispatch`

```
GetConvSymDispatch(bool InputIsSigned){
    return InputIsSigned ? GetMlasPlatform().ConvSymS8S8Dispatch : GetMlasPlatform().ConvSymU8S8Dispatch;
}
```

[↑ Back to docs](convsym_cpp_docs.md)

### `ConvSymU8S8Dispatch`

```
GetConvSymDispatch(bool InputIsSigned){
    return InputIsSigned ? GetMlasPlatform().ConvSymS8S8Dispatch : GetMlasPlatform().ConvSymU8S8Dispatch;
}
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `Currently`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)

### `called`

```
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to know whether this is called by tests?
            re...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `common`

```
//
// Processor for common kernel sized (e.g. 3x3, 5x5)
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `const`

```
(MLASCALL MLAS_CONV_SYM_KERNEL)(
    const void* Input,
    const void* Filter,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `constexpr`

```
#ifdef MLAS_TARGET_ARM64
            constexpr size_t GroupAlign = 8;
#else
```

[↑ Back to docs](convsym_cpp_docs.md)

### `conv`

```

    convsym.cpp

```

[↑ Back to docs](convsym_cpp_docs.md)

### `conv_out`

```
            const size_t ChannelCount = std::min<size_t>(OutputChannels - co, KernelChannelCount);
            void* conv_out = static_cast<int8_t*>(P...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `convolution`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)

### `convsym`

```

    convsym.cpp

```

[↑ Back to docs](convsym_cpp_docs.md)

### `core`

```
#if defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL* KernelLittle; // kernel for little core
#endif
```

[↑ Back to docs](convsym_cpp_docs.md)

### `cpp`

```

    convsym.cpp

```

[↑ Back to docs](convsym_cpp_docs.md)

### `current`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)


## D

### `Define`

```
//
// Define the prototypes of the platform optimized routines.
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Depthwise3x3Proc`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL* DepthwiseKernel;
    MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC* Depthwise3x3Proc;
    MLAS_SYMM_QCONV_DEPTHWISE_FIX...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Depthwise5x5Proc`

```
    MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC* Depthwise3x3Proc;
    MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC* Depthwise5x5Proc;
    uint8_t FilterInpu...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `DepthwiseKernel`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx2;
    MLAS_CONV_SYM_KERNEL MlasConvSy...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `defined`

```

#if defined(MLAS_TARGET_AMD64)
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `depthwise`

```
//
// Specialized depthwise conv kernels for 3x3 and 5x5 filters
//
```

[↑ Back to docs](convsym_cpp_docs.md)


## E

### `elif`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx512Vnni;
#elif defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL MlasConvSymS8Kernel...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `else`

```
            constexpr size_t GroupAlign = 8;
#else
            constexpr size_t GroupAlign = 16;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `endif`

```

#endif
}
```

[↑ Back to docs](convsym_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](convsym_cpp_docs.md)


## F

### `Filter`

```
    const void* Input,
    const void* Filter,
    void* Output,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `FilterInputChannelPackCount`

```
    MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC* Depthwise5x5Proc;
    uint8_t FilterInputChannelPackCount;
    uint8_t FilterOutputChannelPackCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `FilterOutputChannelPackCount`

```
    uint8_t FilterInputChannelPackCount;
    uint8_t FilterOutputChannelPackCount;
    uint8_t KernelChannelCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `FixupInputZeroPoint`

```
    uint8_t KernelDepthwiseOutputCount;
    bool FixupInputZeroPoint;
};
```

[↑ Back to docs](convsym_cpp_docs.md)

### `false`

```
    4,                                      // KernelDepthwiseOutputCount
    false,                                  // FixupInputZeroPoint
};
```

[↑ Back to docs](convsym_cpp_docs.md)

### `filters`

```
//
// Specialized depthwise conv kernels for 3x3 and 5x5 filters
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `float`

```
                                    : std::numeric_limits<uint8_t>::max();
    PostProcessParams.MinimumValue = static_cast<float>(minimum - OutputZer...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `for`

```
//
// Define the prototypes of the platform optimized routines.
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `functional`

```
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to kn...
```

[↑ Back to docs](convsym_cpp_docs.md)


## G

### `GetCPUIDInfo`

```
    const auto Kernel =
        (Params.InputIsSigned && MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd())
            ? ConvSymDispatch->K...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `GetConvSymDispatch`

```
MLAS_CONV_SYM_DISPATCH*
GetConvSymDispatch(bool InputIsSigned){
    return InputIsSigned ? GetMlasPlatform().ConvSymS8S8Dispatch : GetMlasPlatform().C...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `GetMlasPlatform`

```
GetConvSymDispatch(bool InputIsSigned){
    return InputIsSigned ? GetMlasPlatform().ConvSymS8S8Dispatch : GetMlasPlatform().ConvSymU8S8Dispatch;
}
```

[↑ Back to docs](convsym_cpp_docs.md)

### `GroupAlign`

```
#ifdef MLAS_TARGET_ARM64
            constexpr size_t GroupAlign = 8;
#else
```

[↑ Back to docs](convsym_cpp_docs.md)

### `GroupCount`

```
MlasConvSymPackWSize(
    size_t GroupCount,
    size_t InputChannels,
```

[↑ Back to docs](convsym_cpp_docs.md)


## H

### `have`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)


## I

### `Input`

```
(MLASCALL MLAS_CONV_SYM_KERNEL)(
    const void* Input,
    const void* Filter,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `InputChannelPackCount`

```
    MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC* Depthwise5x5Proc;
    uint8_t FilterInputChannelPackCount;
    uint8_t FilterOutputChannelPackCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `InputChannels`

```
    size_t KernelSize,
    size_t InputChannels,
    size_t OutputChannels,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `InputDirect`

```
                } else {
                    Input = static_cast<const int8_t*>(Params.InputDirect) + (oc_outside + oc) * InputChannels;
             ...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `InputIndirection`

```
(MLASCALL MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC)(
    void const* const* InputIndirection,
    int8_t const* Filter,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `InputIsSigned`

```
    int32_t OutputZeroPoint,
    bool InputIsSigned
    )
```

[↑ Back to docs](convsym_cpp_docs.md)

### `IsCurrentCoreArmv8NarrowLd`

```
    const auto Kernel =
        (Params.InputIsSigned && MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd())
            ? ConvSymDispatch->K...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `ic_pack`

```

                    const size_t ic_pack_size = std::min(InputChannels - ic, InputChannelPackCount);

```

[↑ Back to docs](convsym_cpp_docs.md)

### `ic_pack_size`

```

                    const size_t ic_pack_size = std::min(InputChannels - ic, InputChannelPackCount);

```

[↑ Back to docs](convsym_cpp_docs.md)

### `ifdef`

```
            InputChannels == 1 && OutputChannels == 1) {
#ifdef MLAS_TARGET_ARM64
            constexpr size_t GroupAlign = 8;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `im2col`

```
        if (KernelSize <= 1) {
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
```

[↑ Back to docs](convsym_cpp_docs.md)

### `implements`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](convsym_cpp_docs.md)

### `indirect`

```
        if (KernelSize <= 1) {
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
```

[↑ Back to docs](convsym_cpp_docs.md)

### `indirected`

```
        if (KernelSize <= 1) {
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
```

[↑ Back to docs](convsym_cpp_docs.md)

### `int32_t`

```
    MLAS_CONV_SYM_POST_PROCESS_PARAMS& PostProcessParams,
    int32_t OutputZeroPoint,
    bool InputIsSigned
```

[↑ Back to docs](convsym_cpp_docs.md)

### `int8_t`

```
    void const* const* InputIndirection,
    int8_t const* Filter,
    size_t Channels,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `integer`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)


## J

### `just`

```
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
            return 0;
```

[↑ Back to docs](convsym_cpp_docs.md)


## K

### `Kernel`

```
    void* Output,
    size_t KernelSize,
    size_t InputChannels,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelChannelCount`

```
    uint8_t FilterOutputChannelPackCount;
    uint8_t KernelChannelCount;
    uint8_t KernelOutputCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelDepthwiseChannelCount`

```
    uint8_t KernelOutputChannelAlignment;
    uint8_t KernelDepthwiseChannelCount;
    uint8_t KernelDepthwiseOutputCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelDepthwiseOutputCount`

```
    uint8_t KernelDepthwiseChannelCount;
    uint8_t KernelDepthwiseOutputCount;
    bool FixupInputZeroPoint;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelFlags`

```
    const struct MLAS_CONV_SYM_POST_PROCESS_PARAMS* PostProcessParams,
    unsigned KernelFlags
    );
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelInputChannelAlignment`

```
    uint8_t KernelOutputCount;
    uint8_t KernelInputChannelAlignment;
    uint8_t KernelOutputChannelAlignment;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelLittle`

```
#if defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL* KernelLittle; // kernel for little core
#endif
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelOutputChannelAlignment`

```
    uint8_t KernelInputChannelAlignment;
    uint8_t KernelOutputChannelAlignment;
    uint8_t KernelDepthwiseChannelCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelOutputCount`

```
    uint8_t KernelChannelCount;
    uint8_t KernelOutputCount;
    uint8_t KernelInputChannelAlignment;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `KernelSize`

```
    void* Output,
    size_t KernelSize,
    size_t InputChannels,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `kernel`

```
//
// Processor for common kernel sized (e.g. 3x3, 5x5)
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `kernel_dim`

```

        size_t kernel_dim = InputChannels * KernelSize;

```

[↑ Back to docs](convsym_cpp_docs.md)

### `kernels`

```
//
// Specialized depthwise conv kernels for 3x3 and 5x5 filters
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `know`

```
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to know whether this is called by tests?
            re...
```

[↑ Back to docs](convsym_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `little`

```
#if defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL* KernelLittle; // kernel for little core
#endif
```

[↑ Back to docs](convsym_cpp_docs.md)

### `lowest`

```
{
    int32_t minimum = InputIsSigned ? std::numeric_limits<int8_t>::lowest()
                                    : std::numeric_limits<uint8_t>::lowe...
```

[↑ Back to docs](convsym_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLASCALL`

```
void
(MLASCALL MLAS_CONV_SYM_KERNEL)(
    const void* Input,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_DEPTHWISE_KERNEL`

```
void
(MLASCALL MLAS_CONV_SYM_DEPTHWISE_KERNEL)(
    const void* Input,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_DISPATCH`

```

struct MLAS_CONV_SYM_DISPATCH {
    MLAS_CONV_SYM_KERNEL* Kernel;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```
    if (Params.InputIndirection == nullptr) {
        KernelFlags |= MLAS_CONV_SYM_FLAG_INPUT_DIRECT;
    }
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
    if (Params.PerChannelScale) {
        KernelFlags |= MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE;
    }
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_KERNEL`

```
void
(MLASCALL MLAS_CONV_SYM_KERNEL)(
    const void* Input,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_PARAMS`

```
MlasConvSym(
    const MLAS_CONV_SYM_PARAMS& Params
    )
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CONV_SYM_POST_PROCESS_PARAMS`

```
    unsigned OutputCount,
    const struct MLAS_CONV_SYM_POST_PROCESS_PARAMS* PostProcessParams,
    unsigned KernelFlags
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_CPUIDINFO`

```
    const auto Kernel =
        (Params.InputIsSigned && MLAS_CPUIDINFO::GetCPUIDInfo().IsCurrentCoreArmv8NarrowLd())
            ? ConvSymDispatch->K...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
void
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC`

```
void
(MLASCALL MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC)(
    void const* const* InputIndirection,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_TARGET_AMD64`

```

#if defined(MLAS_TARGET_AMD64)
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MLAS_TARGET_ARM64`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx512Vnni;
#elif defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL MlasConvSymS8Kernel...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MaximumValue`

```
    PostProcessParams.MinimumValue = static_cast<float>(minimum - OutputZeroPoint);
    PostProcessParams.MaximumValue = static_cast<float>(maximum - ...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `MinimumValue`

```
                                    : std::numeric_limits<uint8_t>::max();
    PostProcessParams.MinimumValue = static_cast<float>(minimum - OutputZer...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSym`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx2;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwise`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx2;
    MLAS_CONV_SYM_KERNEL MlasConvSy...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseGetKernelOutputCnt`

```
int32_t
MlasConvSymDepthwiseGetKernelOutputCnt(
    bool InputIsSigned
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelAvx2`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx2;
    MLAS_CONV_SYM_KERNEL MlasConvSy...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelAvx512Core`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx512Core;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx512Core;
    MLAS_CONV_SYM_KERNE...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelAvx512Vnni`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx512Vnni;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx512Vnni;
#elif defined(MLAS_TARG...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelAvxVnni`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvxVnni;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvxVnni;
    MLAS_CONV_SYM_KERNEL Mlas...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelSize25ArmS8S8`

```
MLASCALL
MlasConvSymDepthwiseKernelSize25ArmS8S8(
    void const* const* InputIndirection,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelSize25ArmU8S8`

```
MLASCALL
MlasConvSymDepthwiseKernelSize25ArmU8S8(
    void const* const* InputIndirection,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelSize9Arm64S8S8`

```
MLASCALL
MlasConvSymDepthwiseKernelSize9Arm64S8S8(
    void const* const* InputIndirection,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseKernelSize9Arm64U8S8`

```
MLASCALL
MlasConvSymDepthwiseKernelSize9Arm64U8S8(
    void const* const* InputIndirection,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseS8KernelNeon`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseU8KernelNeon;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseS8KernelNeon;

```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDepthwiseU8KernelNeon`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymU8KernelDot;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseU8KernelNeon;
    MLAS_CONV_SYM_DEPTHWISE_KERN...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDispatchAvx2`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx2 = {
    MlasConvSymKernelAvx2,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDispatchAvx512Core`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx512Core = {
    MlasConvSymKernelAvx512Core,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDispatchAvx512Vnni`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvx512Vnni = {
    MlasConvSymKernelAvx512Vnni,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymDispatchAvxVnni`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymDispatchAvxVnni = {
    MlasConvSymKernelAvxVnni,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymFixupInputZeroPoint`

```
int32_t
MlasConvSymFixupInputZeroPoint(
    int32_t zero_point_value,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymGetKernelOutputCount`

```
int32_t
MlasConvSymGetKernelOutputCount(
    bool InputIsSigned
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymKernelAvx2`

```
#if defined(MLAS_TARGET_AMD64)
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx2;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx2;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymKernelAvx512Core`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvxVnni;
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx512Core;
    MLAS_CONV_SYM_DEPTHWIS...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymKernelAvx512Vnni`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx512Core;
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvx512Vnni;
    MLAS_CONV_SYM_DEPTH...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymKernelAvxVnni`

```
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDepthwiseKernelAvx2;
    MLAS_CONV_SYM_KERNEL MlasConvSymKernelAvxVnni;
    MLAS_CONV_SYM_DEPTHWISE_KERN...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymPackW`

```
size_t
MlasConvSymPackWSize(
    size_t GroupCount,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymPackWSize`

```
size_t
MlasConvSymPackWSize(
    size_t GroupCount,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymS8DispatchDot`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymS8DispatchDot = {
    MlasConvSymS8KernelDot,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymS8DispatchNeon`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymS8DispatchNeon = {
    MlasConvSymS8KernelNeon,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymS8KernelDot`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymU8KernelNeon;
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelDot;
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelDotLd64...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymS8KernelDotLd64`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelDot;
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelDotLd64;
    MLAS_CONV_SYM_KERNEL MlasConvSymU8KernelDot;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymS8KernelNeon`

```
#elif defined(MLAS_TARGET_ARM64)
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelNeon;
    MLAS_CONV_SYM_KERNEL MlasConvSymU8KernelNeon;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymSetOutputZeroPoint`

```
void
MlasConvSymSetOutputZeroPoint(
    MLAS_CONV_SYM_POST_PROCESS_PARAMS& PostProcessParams,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymU8DispatchDot`

```

const MLAS_CONV_SYM_DISPATCH MlasConvSymU8DispatchDot = {
    MlasConvSymU8KernelDot,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymU8DispatchNeon`

```
#elif defined(MLAS_TARGET_ARM64)
const MLAS_CONV_SYM_DISPATCH MlasConvSymU8DispatchNeon = {
    MlasConvSymU8KernelNeon,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymU8KernelDot`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelDotLd64;
    MLAS_CONV_SYM_KERNEL MlasConvSymU8KernelDot;
    MLAS_CONV_SYM_DEPTHWISE_KERNEL MlasConvSymDe...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `MlasConvSymU8KernelNeon`

```
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelNeon;
    MLAS_CONV_SYM_KERNEL MlasConvSymU8KernelNeon;
    MLAS_CONV_SYM_KERNEL MlasConvSymS8KernelDot;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](convsym_cpp_docs.md)

### `max`

```
                                    : std::numeric_limits<uint8_t>::lowest();
    int32_t maximum = InputIsSigned ? std::numeric_limits<int8_t>::max()...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `maximum`

```
                                    : std::numeric_limits<uint8_t>::lowest();
    int32_t maximum = InputIsSigned ? std::numeric_limits<int8_t>::max()...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `memset`

```
{
    memset(PackedW, 0, PackedWSize);

```

[↑ Back to docs](convsym_cpp_docs.md)

### `min`

```
{
    int32_t minimum = InputIsSigned ? std::numeric_limits<int8_t>::lowest()
                                    : std::numeric_limits<uint8_t>::lowe...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `minimum`

```
{
    int32_t minimum = InputIsSigned ? std::numeric_limits<int8_t>::lowest()
                                    : std::numeric_limits<uint8_t>::lowe...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](convsym_cpp_docs.md)

### `module`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](convsym_cpp_docs.md)

### `needed`

```
        if (KernelSize <= 1) {
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
```

[↑ Back to docs](convsym_cpp_docs.md)

### `not`

```
        if (KernelSize <= 1) {
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
```

[↑ Back to docs](convsym_cpp_docs.md)

### `nullptr`

```
    MlasConvSymDepthwiseKernelAvx2,
    nullptr,
    nullptr,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `numeric_limits`

```
{
    int32_t minimum = InputIsSigned ? std::numeric_limits<int8_t>::lowest()
                                    : std::numeric_limits<uint8_t>::lowe...
```

[↑ Back to docs](convsym_cpp_docs.md)


## O

### `ORT_MINIMAL_BUILD`

```

#if !defined(ORT_MINIMAL_BUILD)

```

[↑ Back to docs](convsym_cpp_docs.md)

### `Output`

```
    const void* Filter,
    void* Output,
    size_t KernelSize,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `OutputChannelPackCount`

```
    uint8_t FilterInputChannelPackCount;
    uint8_t FilterOutputChannelPackCount;
    uint8_t KernelChannelCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `OutputChannels`

```
    size_t InputChannels,
    size_t OutputChannels,
    unsigned ChannelCount,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `OutputCount`

```
    unsigned ChannelCount,
    unsigned OutputCount,
    const struct MLAS_CONV_SYM_POST_PROCESS_PARAMS* PostProcessParams,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `OutputCountRemaining`

```

    for (size_t OutputCountRemaining = Params.OutputCount; OutputCountRemaining > 0;) {

```

[↑ Back to docs](convsym_cpp_docs.md)

### `OutputZeroPoint`

```
void
MlasConvSymSetOutputZeroPoint(
    MLAS_CONV_SYM_POST_PROCESS_PARAMS& PostProcessParams,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `oc_outside`

```

    for (size_t oc_outside = 0; oc_outside < Params.OutputCount;) {

```

[↑ Back to docs](convsym_cpp_docs.md)

### `oc_outside_block_size`

```

        const size_t oc_outside_block_size = std::min<size_t>(Params.OutputCount - oc_outside, 240);
        const int8_t* pwb = static_cast<const in...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `oc_pack`

```

            const size_t oc_pack_size = std::min(OutputChannels - oc, OutputChannelPackCount);

```

[↑ Back to docs](convsym_cpp_docs.md)

### `oc_pack_size`

```

            const size_t oc_pack_size = std::min(OutputChannels - oc, OutputChannelPackCount);

```

[↑ Back to docs](convsym_cpp_docs.md)

### `only`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)

### `operation`

```
    This module implements the symmetric quantized integer convolution
    operation.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `optimized`

```
//
// Define the prototypes of the platform optimized routines.
//
```

[↑ Back to docs](convsym_cpp_docs.md)


## P

### `PackedW`

```
    const int8_t* W,
    int8_t* PackedW,
    size_t PackedWSize,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `PackedWSize`

```
    int8_t* PackedW,
    size_t PackedWSize,
    bool InputIsSigned
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Params`

```
    unsigned OutputCount,
    const struct MLAS_CONV_SYM_POST_PROCESS_PARAMS* PostProcessParams,
    unsigned KernelFlags
```

[↑ Back to docs](convsym_cpp_docs.md)

### `PerChannelScale`

```

    if (Params.PerChannelScale) {
        KernelFlags |= MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Pick`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)

### `PostProcessParams`

```
    unsigned OutputCount,
    const struct MLAS_CONV_SYM_POST_PROCESS_PARAMS* PostProcessParams,
    unsigned KernelFlags
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Processor`

```
//
// Processor for common kernel sized (e.g. 3x3, 5x5)
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `path`

```
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
            return 0;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `platform`

```
//
// Define the prototypes of the platform optimized routines.
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `pointwise`

```
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
            return 0;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the platform optimized routines.
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `pwb`

```
        const size_t oc_outside_block_size = std::min<size_t>(Params.OutputCount - oc_outside, 240);
        const int8_t* pwb = static_cast<const int...
```

[↑ Back to docs](convsym_cpp_docs.md)


## Q

### `qgemm`

```
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
            return 0;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `quantized`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)


## R

### `remove`

```
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to kn...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `return`

```
GetConvSymDispatch(bool InputIsSigned){
    return InputIsSigned ? GetMlasPlatform().ConvSymS8S8Dispatch : GetMlasPlatform().ConvSymU8S8Dispatch;
}
```

[↑ Back to docs](convsym_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the platform optimized routines.
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `runs`

```
        if (InputChannels < 64) {
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
```

[↑ Back to docs](convsym_cpp_docs.md)


## S

### `Scale`

```

    if (Params.PerChannelScale) {
        KernelFlags |= MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Shallow`

```
        if (InputChannels < 64) {
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
```

[↑ Back to docs](convsym_cpp_docs.md)

### `Specialized`

```
//
// Specialized depthwise conv kernels for 3x3 and 5x5 filters
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `s8s8`

```
    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
#if defined(MLAS_TARGET_ARM64)
```

[↑ Back to docs](convsym_cpp_docs.md)

### `size_t`

```
    void* Output,
    size_t KernelSize,
    size_t InputChannels,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `sized`

```
//
// Processor for common kernel sized (e.g. 3x3, 5x5)
//
```

[↑ Back to docs](convsym_cpp_docs.md)

### `slower`

```
        if (InputChannels < 64) {
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
```

[↑ Back to docs](convsym_cpp_docs.md)

### `specialized`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)

### `static_cast`

```
                                    : std::numeric_limits<uint8_t>::max();
    PostProcessParams.MinimumValue = static_cast<float>(minimum - OutputZer...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `std`

```
{
    int32_t minimum = InputIsSigned ? std::numeric_limits<int8_t>::lowest()
                                    : std::numeric_limits<uint8_t>::lowe...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `struct`

```
    unsigned OutputCount,
    const struct MLAS_CONV_SYM_POST_PROCESS_PARAMS* PostProcessParams,
    unsigned KernelFlags
```

[↑ Back to docs](convsym_cpp_docs.md)

### `suitable`

```

    // Pick the suitable kernel for current core. Currently we only have specialized core for 
    // s8s8 under ARM64
```

[↑ Back to docs](convsym_cpp_docs.md)

### `symmetric`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)


## T

### `TODO`

```
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to kn...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `This`

```

    This module implements the symmetric quantized integer convolution
    operation.
```

[↑ Back to docs](convsym_cpp_docs.md)

### `testing`

```
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to kn...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `tests`

```
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to know whether this is called by tests?
            re...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `there`

```
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to know whether this is called by tests?
            re...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `this`

```
            // Shallow indirect conv runs slower.
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to kn...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `true`

```
    4,   // KernelDepthwiseOutputCount
    true
};
```

[↑ Back to docs](convsym_cpp_docs.md)

### `typedef`

```

typedef
void
```

[↑ Back to docs](convsym_cpp_docs.md)


## U

### `uint8_t`

```
    MLAS_SYMM_QCONV_DEPTHWISE_FIXFILTER_PROC* Depthwise5x5Proc;
    uint8_t FilterInputChannelPackCount;
    uint8_t FilterOutputChannelPackCount;
```

[↑ Back to docs](convsym_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](convsym_cpp_docs.md)

### `unsigned`

```
    size_t OutputChannels,
    unsigned ChannelCount,
    unsigned OutputCount,
```

[↑ Back to docs](convsym_cpp_docs.md)

### `use`

```
            // im2col not needed, indirected buffer not needed
            // just use qgemm path for pointwise
            return 0;
```

[↑ Back to docs](convsym_cpp_docs.md)


## V

### `void`

```
typedef
void
(MLASCALL MLAS_CONV_SYM_KERNEL)(
```

[↑ Back to docs](convsym_cpp_docs.md)


## W

### `way`

```
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to know whether this is called by tests?
            re...
```

[↑ Back to docs](convsym_cpp_docs.md)

### `whether`

```
            // TODO!! remove this for functional testing!
            // TODO!! is there a way to know whether this is called by tests?
            re...
```

[↑ Back to docs](convsym_cpp_docs.md)


## Z

### `zero_point_value`

```
MlasConvSymFixupInputZeroPoint(
    int32_t zero_point_value,
    bool InputIsSigned
```

[↑ Back to docs](convsym_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
