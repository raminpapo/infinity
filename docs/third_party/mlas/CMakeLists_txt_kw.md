# Keywords Index: CMakeLists.txt

**Source:** `third_party/mlas/CMakeLists.txt`
**Total Keywords:** 500

---


## A

### `ALLOW_MEMORY_GROWTH`

```
#    if (onnxruntime_ENABLE_WEBASSEMBLY_THREADS)
#      set_target_properties(onnxruntime_mlas_q4dq PROPERTIES LINK_FLAGS "-s ALLOW_MEMORY_GROWTH=1 -s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AND`

```
        endforeach()
        if (NVCC_HAS_STRICT_ALIASING AND "${target_name}" MATCHES "cuda")
            target_compile_options(${target_name} PRIVA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ANDROID`

```
        endforeach()
    elseif(ANDROID)
        if (CMAKE_ANDROID_ARCH_ABI STREQUAL "armeabi-v7a")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND`

```
        # float16.h:90:12: error: ‘tmp’ is used uninitialized
        list(APPEND ORT_HIP_WARNING_FLAGS -Wno-uninitialized)
        list(APPEND ORT_HI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPEND_STRING`

```
            set_property(TARGET ${target_name}
                    APPEND_STRING PROPERTY LINK_FLAGS " -Xlinker --version-script=${ONNXRUNTIME_ROOT}/p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `APPLE`

```

    if(APPLE)
        get_target_property(ONNXRUNTIME_MLAS_OSX_ARCH onnxruntime_mlas OSX_ARCHITECTURES)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARC`

```

    # enable ARC for Objective-C/C++
    set(objective_c_cc_srcs ${srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARCHIVE`

```
    install(TARGETS onnxruntime_mlas
            ARCHIVE   DESTINATION ${CMAKE_INSTALL_LIBDIR}
            LIBRARY   DESTINATION ${CMAKE_INSTALL_LIBDI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARGN`

```
function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
        if(TARGET ${src_target})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARM`

```
    # Keep BinSkim happy
    if(MSVC AND NOT onnxruntime_target_platform MATCHES "ARM")
        target_link_options(${target_name} PRIVATE "/CETCOMPAT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARM64`

```
  #Don't use it for other platforms.
  if((onnxruntime_target_platform STREQUAL "ARM64") OR (onnxruntime_target_platform STREQUAL "ARM64EC"))
    set(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARM64EC`

```
  #Don't use it for other platforms.
  if((onnxruntime_target_platform STREQUAL "ARM64") OR (onnxruntime_target_platform STREQUAL "ARM64EC"))
    set(...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ARMASM_FLAGS`

```
  if((onnxruntime_target_platform STREQUAL "ARM64") OR (onnxruntime_target_platform STREQUAL "ARM64EC"))
    set(PREPROCESS_ARMASM_FLAGS "")
    set(A...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ASM`

```

#TODO: set MASM flags properly
function(setup_mlas_source_for_windows)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ASM_DIALECT`

```
        # not including the logic to set this flag for the assembler.
        set(CMAKE_ASM${ASM_DIALECT}_OSX_DEPLOYMENT_TARGET_FLAG "${CMAKE_C_OSX_DE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AT_HWCAP2`

```
              int main() {
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AVX`

```
    )
    set_source_files_properties(${mlas_platform_srcs_avx} PROPERTIES COMPILE_FLAGS "/arch:AVX")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AVX2`

```
    )
    set_source_files_properties(${mlas_platform_srcs_avx2} PROPERTIES COMPILE_FLAGS "/arch:AVX2")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Add`

```

        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Advapi32`

```
#  if(WIN32)
#    target_link_libraries(onnxruntime_mlas_q4dq PRIVATE debug Dbghelp Advapi32)
#  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `All`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Android`

```
        #arm64v8/ubuntu -> aarch64
        #Android: armv7-a aarch64 i686 x86_64
        #chasun: I don't think anyone uses 'arm64'
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `AppleClang`

```
        target_compile_options(${target_name} PRIVATE "$<$<NOT:$<COMPILE_LANGUAGE:CUDA>>:-Wextra>")
        if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `aarch32`

```
        set(mlas_platform_srcs
          ${MLAS_SRC_DIR}/aarch32/QgemmU8X8KernelNeon.S
          ${MLAS_SRC_DIR}/arm/sgemmc.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `aarch64`

```
        #Example values:
        #arm64v8/ubuntu -> aarch64
        #arm32v6/alpine -> armv7l
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `acc0`

```
            int main() {
              __vector_quad acc0;
              __builtin_mma_xxsetaccz (&acc0);
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `activate`

```
  ${MLAS_SRC_DIR}/snchwc.cpp
  ${MLAS_SRC_DIR}/activate.cpp
  ${MLAS_SRC_DIR}/logistic.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `activate_fp16`

```
  target_sources(onnxruntime_mlas PRIVATE
    ${MLAS_SRC_DIR}/activate_fp16.cpp
    ${MLAS_SRC_DIR}/dwconv.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add`

```

function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_custom_command`

```
      set(obj_filename ${CMAKE_CURRENT_BINARY_DIR}/${asm_filename_base}.obj)
      add_custom_command(
        OUTPUT ${obj_filename}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_executable`

```

function(onnxruntime_add_executable target_name)
    add_executable(${target_name} ${ARGN})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `add_library`

```
function(onnxruntime_add_static_library target_name)
    add_library(${target_name} STATIC ${ARGN})
    onnxruntime_configure_target(${target_name})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `added`

```

  #The onnxruntime_target_platform variable was added by Windows AI team in onnxruntime_common.cmake
  #Don't use it for other platforms.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `agnostic`

```
#
# All hardware agnostic source files here
# hardware specific files would cause trouble in
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `aliasing`

```
        if (NVCC_HAS_STRICT_ALIASING AND "${target_name}" MATCHES "cuda")
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `all`

```
        # Enable warning
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wall>" "$<$<NOT:$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `alpine`

```
        #arm64v8/ubuntu -> aarch64
        #arm32v6/alpine -> armv7l
        #arm32v7/centos -> armv7l
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `also`

```
        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F ins...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `altivec`

```
          check_cxx_source_compiles("
            #include <altivec.h>
            int main() {
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `amd64`

```
      ${MLAS_SRC_DIR}/sqnbitgemm_kernel_avx512vnni.cpp
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelAmx.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `analyze`

```
        if (onnxruntime_ENABLE_STATIC_ANALYSIS)
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `and`

```
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may mix gcc and hipclang
        ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `android_shared_libs`

```
#  if (CMAKE_SYSTEM_NAME STREQUAL "Android")
#    target_link_libraries(onnxruntime_mlas_q4dq PRIVATE ${android_shared_libs})
#  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `anyone`

```
        #Android: armv7-a aarch64 i686 x86_64
        #chasun: I don't think anyone uses 'arm64'
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `apple`

```
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffunction-sections -fdata-sections"
  tar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `appropriate`

```
        # turning on support via command-line option. Group the sources by the
        # instruction set extension and explicitly set the compiler fla...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arc`

```
    list(FILTER objective_c_cc_srcs INCLUDE REGEX "\\.mm?$")
    set_property(SOURCE ${objective_c_cc_srcs} APPEND PROPERTY COMPILE_OPTIONS "-fobjc-ar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arch`

```
    )
    set_source_files_properties(${mlas_platform_srcs_avx} PROPERTIES COMPILE_FLAGS "/arch:AVX")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `are`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /wd6385>" )
            # There are man...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arena`

```
        if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang" OR CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
            #external/protobuf/src/google/protobuf/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm`

```
      set(mlas_platform_preprocess_srcs
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDotLd64.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm32v6`

```
        #arm64v8/ubuntu -> aarch64
        #arm32v6/alpine -> armv7l
        #arm32v7/centos -> armv7l
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm32v7`

```
        #arm32v6/alpine -> armv7l
        #arm32v7/centos -> armv7l
        #ppc64le/debian -> ppc64le
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm64`

```
      set(mlas_platform_preprocess_srcs
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDotLd64.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm64e`

```
      set(mlas_platform_preprocess_srcs
        ${MLAS_SRC_DIR}/arm64ec/QgemmU8X8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64ec/SgemmKernelNeon.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm64ec`

```
      set(mlas_platform_preprocess_srcs
        ${MLAS_SRC_DIR}/arm64ec/QgemmU8X8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64ec/SgemmKernelNeon.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `arm64v8`

```
        #Example values:
        #arm64v8/ubuntu -> aarch64
        #arm32v6/alpine -> armv7l
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `armasm64`

```
          COMMAND
              armasm64.exe ${ARMASM_FLAGS} ${preprocess_filename} ${obj_filename}
        DEPENDS ${asm_filename}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `armeabi`

```
    elseif(ANDROID)
        if (CMAKE_ANDROID_ARCH_ABI STREQUAL "armeabi-v7a")
          set(ARM TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `armv7`

```
        #arm64v8/ubuntu -> aarch64
        #arm32v6/alpine -> armv7l
        #arm32v7/centos -> armv7l
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `armv7l`

```
        #arm64v8/ubuntu -> aarch64
        #arm32v6/alpine -> armv7l
        #arm32v7/centos -> armv7l
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `armv8`

```
        set_source_files_properties(${MLAS_SRC_DIR}/sqnbitgemm_kernel_neon.cpp
                                    PROPERTIES COMPILE_FLAGS " -march=a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `around`

```
        # Forward the flags for the minimum target platform version from the C
        # compiler to the assembler. This works around CMakeASMCompiler...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `asm`

```
      set(mlas_platform_preprocess_srcs
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDotLd64.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `asm_filename`

```
    # Run the C precompiler on each input before the assembler.
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
      get_filename_componen...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `asm_filename_base`

```
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
      get_filename_component(asm_filename_base ${asm_filename} NAME_WLE)
      set(preproce...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `assembler`

```

    # Run the C precompiler on each input before the assembler.
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `atomic`

```

        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `autolog`

```
            if (onnxruntime_REDIRECT_STATIC_ANALYSIS_OUTPUTS_TO_FILE)
                target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `auxv`

```
            check_cxx_source_compiles("
              #include <sys/auxv.h>
              int main() {
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avoid`

```
        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
        if(ANDROI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx`

```

    file(GLOB_RECURSE mlas_platform_srcs_avx CONFIGURE_DEPENDS
      "${MLAS_SRC_DIR}/intrinsics/avx/*.cpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx2`

```

    file(GLOB_RECURSE mlas_platform_srcs_avx2 CONFIGURE_DEPENDS
      "${MLAS_SRC_DIR}/intrinsics/avx2/*.cpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `avx512`

```
      ${MLAS_SRC_DIR}/qgemm_kernel_sse41.cpp
      ${MLAS_SRC_DIR}/intrinsics/avx512/quantize_avx512f.cpp
      ${MLAS_SRC_DIR}/sqnbitgemm_kernel_avx2...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## B

### `BUILD_INTERFACE`

```
                    if(onnxruntime_external_lib_include_dir MATCHES "^\\$")
                        if(onnxruntime_external_lib_include_dir MATCHES "^...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BYPRODUCTS`

```
        DEPENDS ${asm_filename}
        BYPRODUCTS ${preprocess_filename}
      )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `BinSkim`

```

    # Keep BinSkim happy
    if(MSVC AND NOT onnxruntime_target_platform MATCHES "ARM")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `based`

```
#  # Command line tool for quantization and de-quantization of 2-D fp32 tensors
#  # based on block-wise quantization of int4
#  #
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `because`

```
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may mix gcc and hipclang
        ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `before`

```

    # Run the C precompiler on each input before the assembler.
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `below`

```
    endif()
    #If ONNXRUNTIME_MLAS_MULTI_ARCH is true, we need to go through every if branch below
    #and split MLAS to multiple static libraries.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bf16`

```
          set_source_files_properties(${MLAS_SRC_DIR}/aarch64/QgemmU8X8KernelUmmla.S PROPERTIES COMPILE_FLAGS " -march=armv8.2-a+i8mm ")
          set...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `block`

```
  ${MLAS_SRC_DIR}/sqnbitgemm.cpp
  ${MLAS_SRC_DIR}/sqnbitgemm_q8_block.h
)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `bool`

```
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `branch`

```
    endif()
    #If ONNXRUNTIME_MLAS_MULTI_ARCH is true, we need to go through every if branch below
    #and split MLAS to multiple static libraries.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `build`

```
# hardware specific files would cause trouble in
# multi-target build
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `builtin`

```

        # otherwise error: builtin __has_trivial_assign is deprecated; use __is_trivially_assignable instead
        if (ROCM_VERSION_DEV VERSION_GRE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `builtins`

```
        if (ROCM_VERSION_DEV VERSION_GREATER_EQUAL "5.4")
            list(APPEND ORT_HIP_WARNING_FLAGS "-Wno-deprecated-builtins")
        endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `busybox`

```
        #s390x/ubuntu -> s390x
        #ppc64le/busybox -> ppc64le
        #arm64v8/ubuntu -> aarch64
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## C

### `C6011`

```
            # There are many such warnings from STL:
            # include\list(148): warning C6011: Dereferencing NULL pointer '_Mycont'. : Lines: 14...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CETCOMPAT`

```
    if(MSVC AND NOT onnxruntime_target_platform MATCHES "ARM")
        target_link_options(${target_name} PRIVATE "/CETCOMPAT")
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_ANDROID_ARCH_ABI`

```
    elseif(ANDROID)
        if (CMAKE_ANDROID_ARCH_ABI STREQUAL "armeabi-v7a")
          set(ARM TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_ASM`

```

        set(CMAKE_ASM_FLAGS "${CMAKE_ASM_FLAGS} -mfpu=neon")
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -mfpu=neon")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_ASM_FLAGS`

```

        set(CMAKE_ASM_FLAGS "${CMAKE_ASM_FLAGS} -mfpu=neon")
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -mfpu=neon")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_BUILD_TYPE`

```

    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
      string(APPEND ARMASM_FLAGS " -g")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES`

```
    if (MSVC)
        foreach(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY ${CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES})
            target_compile_options(${tar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY`

```
    if (MSVC)
        foreach(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY ${CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES})
            target_compile_options(${tar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_BINARY_DIR`

```
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CXX,C>:/external:I${CMAKE_CURRENT_SOURCE_DIR}>" "$<$<COMPILE_LANGUAGE:CUDA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CURRENT_SOURCE_DIR`

```
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CXX,C>:/external:templates->" "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_COMPILER_ID`

```
        target_compile_options(${target_name} PRIVATE "$<$<NOT:$<COMPILE_LANGUAGE:CUDA>>:-Wextra>")
        if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_CXX_FLAGS`

```
        set(CMAKE_ASM_FLAGS "${CMAKE_ASM_FLAGS} -mfpu=neon")
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -mfpu=neon")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_FLAGS`

```
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffunction-sections -fdata-sections"
  target_compile_options(onnxruntime_mlas PRIV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_C_OSX_DEPLOYMENT_TARGET_FLAG`

```
        # not including the logic to set this flag for the assembler.
        set(CMAKE_ASM${ASM_DIALECT}_OSX_DEPLOYMENT_TARGET_FLAG "${CMAKE_C_OSX_DE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_DL_LIBS`

```
#  if(NOT WIN32)
#    target_link_libraries(onnxruntime_mlas_q4dq PRIVATE nsync::nsync_cpp ${CMAKE_DL_LIBS})
#  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_HOST_SYSTEM_PROCESSOR`

```
        if(NOT ONNXRUNTIME_MLAS_OSX_ARCH)
         set(ONNXRUNTIME_MLAS_OSX_ARCH ${CMAKE_HOST_SYSTEM_PROCESSOR})
        endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_BINDIR`

```
            LIBRARY   DESTINATION ${CMAKE_INSTALL_LIBDIR}
            RUNTIME   DESTINATION ${CMAKE_INSTALL_BINDIR}
            FRAMEWORK DESTINATION ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_INSTALL_LIBDIR`

```
    install(TARGETS onnxruntime_mlas
            ARCHIVE   DESTINATION ${CMAKE_INSTALL_LIBDIR}
            LIBRARY   DESTINATION ${CMAKE_INSTALL_LIBDI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_REQUIRED_FLAGS`

```
        if(HAS_POWER10)
          set(CMAKE_REQUIRED_FLAGS "-mcpu=power10")
          check_cxx_source_compiles("
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SOURCE_DIR`

```

set(MLAS_ROOT ${CMAKE_SOURCE_DIR}/third_party/mlas)
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_NAME`

```

if (CMAKE_SYSTEM_NAME STREQUAL "Emscripten")
  if (onnxruntime_ENABLE_WEBASSEMBLY_SIMD)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMAKE_SYSTEM_PROCESSOR`

```
        #Linux/FreeBSD/PowerPC/...
        #The value of CMAKE_SYSTEM_PROCESSOR should be from `uname -m`
        #Example values:
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CMakeASMCompiler`

```
        # Forward the flags for the minimum target platform version from the C
        # compiler to the assembler. This works around CMakeASMCompiler...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMMAND`

```
    # Remove double quotes from flag strings.
    separate_arguments(PREPROCESS_ARMASM_FLAGS NATIVE_COMMAND "${PREPROCESS_ARMASM_FLAGS}")
    separate...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILES_P10`

```
            }"
            COMPILES_P10
          )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_FLAGS`

```
    )
    set_source_files_properties(${mlas_platform_srcs_avx} PROPERTIES COMPILE_FLAGS "/arch:AVX")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_LANGUAGE`

```
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_OPTIONS`

```
    list(FILTER objective_c_cc_srcs INCLUDE REGEX "\\.mm?$")
    set_property(SOURCE ${objective_c_cc_srcs} APPEND PROPERTY COMPILE_OPTIONS "-fobjc-ar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `COMPILE_WARNING_AS_ERROR`

```

    set_target_properties(${target_name} PROPERTIES COMPILE_WARNING_AS_ERROR ON)
    if (onnxruntime_USE_CUDA)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CONFIGURE_DEPENDS`

```

    file(GLOB_RECURSE mlas_platform_srcs_avx CONFIGURE_DEPENDS
      "${MLAS_SRC_DIR}/intrinsics/avx/*.cpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CPUINFO_SUPPORTED`

```
function(onnxruntime_set_compile_flags target_name)
    if (CPUINFO_SUPPORTED)
        onnxruntime_add_include_to_target(${target_name} cpuinfo::cpuin...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CUDA`

```
    set_target_properties(${target_name} PROPERTIES COMPILE_WARNING_AS_ERROR ON)
    if (onnxruntime_USE_CUDA)
        # Suppress a "conversion_functi...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `CXX`

```
        foreach(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY ${CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES})
            target_compile_options(${target_name} PRIV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Clang`

```
        target_compile_options(${target_name} PRIVATE "$<$<NOT:$<COMPILE_LANGUAGE:CUDA>>:-Wextra>")
        if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Command`

```
#  #
#  # Command line tool for quantization and de-quantization of 2-D fp32 tensors
#  # based on block-wise quantization of int4
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymKernelAvx2`

```
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvxVnni.asm
      ${MLAS_SRC_DIR}/amd64/ConvSymKernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/ConvSymKernelAvx5...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymKernelAvx512Core`

```
      ${MLAS_SRC_DIR}/amd64/ConvSymKernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/ConvSymKernelAvx512Core.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelSse2....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymS8KernelDot`

```
      set(mlas_platform_preprocess_srcs
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDotLd64.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymS8KernelDotLd64`

```
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDotLd64.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymU8K...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymS8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/ConvSymU8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymU8Kern...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymU8KernelDot`

```
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelDotLd64.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymU8KernelDot.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymS8K...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ConvSymU8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/ConvSymS8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/ConvSymU8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/DepthwiseQCo...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Copyright`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Corporation`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cause`

```
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may mix gcc and hipclang
        ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `centos`

```
        #arm32v6/alpine -> armv7l
        #arm32v7/centos -> armv7l
        #ppc64le/debian -> ppc64le
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `chasun`

```
        #Android: armv7-a aarch64 i686 x86_64
        #chasun: I don't think anyone uses 'arm64'
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `check_cxx_compiler_flag`

```

        check_cxx_compiler_flag("-mcpu=power9" HAS_POWER9)
        if (HAS_POWER9)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `check_cxx_source_compiles`

```
          set(CMAKE_REQUIRED_FLAGS "-mcpu=power10")
          check_cxx_source_compiles("
            #include <altivec.h>
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cmake_path`

```
                            string(REGEX REPLACE "^\\$<BUILD_INTERFACE:([^>]+)>$" "\\1" onnxruntime_external_lib_include_dir_cmake "${onnxruntime_exte...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `command`

```
      set(obj_filename ${CMAKE_CURRENT_BINARY_DIR}/${asm_filename_base}.obj)
      add_custom_command(
        OUTPUT ${obj_filename}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `common`

```
  #
  # Sources common for all platforms.
  #
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compare`

```
        set(ORT_HIP_WARNING_FLAGS ${ORT_WARNING_FLAGS})
        list(REMOVE_ITEM ORT_HIP_WARNING_FLAGS -Wno-nonnull-compare)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compilation`

```
if (PLATFORM_NAME STREQUAL "macabi")
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compiler`

```
        endif()
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /utf-8>" "$<$<COMPILE_LANGU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `compute`

```
  ${MLAS_SRC_DIR}/erf.cpp
  ${MLAS_SRC_DIR}/compute.cpp
  ${MLAS_SRC_DIR}/quantize.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `contains`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `conversion_function_not_usable`

```
    if (onnxruntime_USE_CUDA)
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `convolve`

```
  ${MLAS_SRC_DIR}/qdwconv.cpp
  ${MLAS_SRC_DIR}/convolve.cpp
  ${MLAS_SRC_DIR}/convsym.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `convsym`

```
  ${MLAS_SRC_DIR}/convolve.cpp
  ${MLAS_SRC_DIR}/convsym.cpp
  ${MLAS_SRC_DIR}/pooling.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `copy`

```
        #too many such errors in eigen
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wno...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpp`

```
        target_compile_definitions(${target_name} PUBLIC -DNSYNC_ATOMIC_CPP11)
        onnxruntime_add_include_to_target(${target_name} nsync::nsync_c...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cpuinfo`

```
    if (CPUINFO_SUPPORTED)
        onnxruntime_add_include_to_target(${target_name} cpuinfo::cpuinfo)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cuda`

```
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `cvtfp16a`

```
      ${MLAS_SRC_DIR}/amd64/sgemma.asm
      ${MLAS_SRC_DIR}/amd64/cvtfp16a.asm
      ${MLAS_SRC_DIR}/amd64/SoftmaxKernelAvx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## D

### `DDISABLE_CUSPARSE_DEPRECATED`

```
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:-Xcudafe \"--diag_suppress=conversion_function_not_usable\">")...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DEPENDS`

```
              armasm64.exe ${ARMASM_FLAGS} ${preprocess_filename} ${obj_filename}
        DEPENDS ${asm_filename}
        BYPRODUCTS ${preprocess_file...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DESTINATION`

```
    install(TARGETS onnxruntime_mlas
            ARCHIVE   DESTINATION ${CMAKE_INSTALL_LIBDIR}
            LIBRARY   DESTINATION ${CMAKE_INSTALL_LIBDI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DISABLE_ABSEIL`

```
    endif()
    if(onnxruntime_DISABLE_ABSEIL)
        target_compile_definitions(${target_name} PRIVATE DISABLE_ABSEIL)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DISABLE_CONTRIB_OPS`

```
    target_compile_definitions(${target_name} PRIVATE EIGEN_USE_THREADS)
    if (onnxruntime_DISABLE_CONTRIB_OPS)
        target_compile_definitions($...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DISABLE_FLOAT8_TYPES`

```

    if (onnxruntime_DISABLE_FLOAT8_TYPES)
        target_compile_definitions(${target_name} PRIVATE DISABLE_FLOAT8_TYPES)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DISABLE_ML_OPS`

```

    if (onnxruntime_DISABLE_ML_OPS)
        target_compile_definitions(${target_name} PRIVATE DISABLE_ML_OPS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DISABLE_OPTIONAL_TYPE`

```

    if (onnxruntime_DISABLE_OPTIONAL_TYPE)
        target_compile_definitions(${target_name} PRIVATE DISABLE_OPTIONAL_TYPE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DISABLE_SPARSE_TENSORS`

```

    if (onnxruntime_DISABLE_SPARSE_TENSORS)
        target_compile_definitions(${target_name} PRIVATE DISABLE_SPARSE_TENSORS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNOGDI`

```
        endforeach()
        target_compile_definitions(${target_name} PRIVATE -DPLATFORM_WINDOWS -DNOGDI -DNOMINMAX -D_USE_MATH_DEFINES -D_SILENCE_AL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNOMINMAX`

```
        endforeach()
        target_compile_definitions(${target_name} PRIVATE -DPLATFORM_WINDOWS -DNOGDI -DNOMINMAX -D_USE_MATH_DEFINES -D_SILENCE_AL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DNSYNC_ATOMIC_CPP11`

```
        endif()
        target_compile_definitions(${target_name} PUBLIC -DNSYNC_ATOMIC_CPP11)
        onnxruntime_add_include_to_target(${target_name...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DONNXRUNTIME_ENABLE_MEMLEAK_CHECK`

```
        if (onnxruntime_ENABLE_MEMLEAK_CHECKER)
            target_compile_definitions(${target_name} PRIVATE -DONNXRUNTIME_ENABLE_MEMLEAK_CHECK)
    ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DPLATFORM_WINDOWS`

```
        endforeach()
        target_compile_definitions(${target_name} PRIVATE -DPLATFORM_WINDOWS -DNOGDI -DNOMINMAX -D_USE_MATH_DEFINES -D_SILENCE_AL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DPOWER10`

```
            if (HAS_P10_RUNTIME)
              set_source_files_properties(${MLAS_SRC_DIR}/platform.cpp PROPERTIES COMPILE_FLAGS "-DPOWER10")
        ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DSINGLE`

```
        )
        set_source_files_properties(${MLAS_SRC_DIR}/power/SgemmKernelPower.cpp PROPERTIES COMPILE_FLAGS "-DSINGLE")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_SILENCE_ALL_CXX17_DEPRECATION_WARNINGS`

```
        endforeach()
        target_compile_definitions(${target_name} PRIVATE -DPLATFORM_WINDOWS -DNOGDI -DNOMINMAX -D_USE_MATH_DEFINES -D_SILENCE_AL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `D_USE_MATH_DEFINES`

```
        endforeach()
        target_compile_definitions(${target_name} PRIVATE -DPLATFORM_WINDOWS -DNOGDI -DNOMINMAX -D_USE_MATH_DEFINES -D_SILENCE_AL...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Dbghelp`

```
#  if(WIN32)
#    target_link_libraries(onnxruntime_mlas_q4dq PRIVATE debug Dbghelp Advapi32)
#  endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Debug`

```

    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
      string(APPEND ARMASM_FLAGS " -g")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DepthwiseQConvKernelSize9Neon`

```
        ${MLAS_SRC_DIR}/arm64/DepthwiseQConvSymU8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/DepthwiseQConvKernelSize9Neon.asm
        ${MLAS_SRC_DIR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DepthwiseQConvSymS8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/ConvSymU8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/DepthwiseQConvSymS8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/De...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DepthwiseQConvSymU8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/DepthwiseQConvSymS8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/DepthwiseQConvSymU8KernelNeon.asm
        ${MLAS_SRC_DIR...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Dereferencing`

```
            # There are many such warnings from STL:
            # include\list(148): warning C6011: Dereferencing NULL pointer '_Mycont'. : Lines: 14...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelAvx`

```
      ${MLAS_SRC_DIR}/amd64/DgemmKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelAvx512F`

```
      ${MLAS_SRC_DIR}/amd64/DgemmKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelSse2.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/DgemmKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelAvx512F.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelLasx`

```
          ${MLAS_SRC_DIR}/loongarch64/DgemmKernelLsx.S
          ${MLAS_SRC_DIR}/loongarch64/DgemmKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelLsx`

```
          ${MLAS_SRC_DIR}/loongarch64/SgemmKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/DgemmKernelLsx.S
          ${MLAS_SRC_DIR}/loongarch64/D...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelPOWER10`

```
              ${MLAS_SRC_DIR}/power/SgemmKernelPOWER10.cpp
              ${MLAS_SRC_DIR}/power/DgemmKernelPOWER10.cpp
              ${MLAS_SRC_DIR}/po...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelPower`

```
          ${MLAS_SRC_DIR}/dgemm.cpp
          ${MLAS_SRC_DIR}/power/DgemmKernelPower.cpp
          ${MLAS_SRC_DIR}/power/QuantizePower.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `DgemmKernelSse2`

```
      ${MLAS_SRC_DIR}/amd64/ConvSymKernelAvx512Core.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/DgemmKernelAvx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Don`

```
  #The onnxruntime_target_platform variable was added by Windows AI team in onnxruntime_common.cmake
  #Don't use it for other platforms.
  if((onnxru...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `debian`

```
        #arm32v7/centos -> armv7l
        #ppc64le/debian -> ppc64le
        #s390x/ubuntu -> s390x
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `debug`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dependency`

```
        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
        if(ANDROI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `deprecated`

```
        #too many such errors in eigen
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wno...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `detected`

```
    if (onnxruntime_USE_ROCM)
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dgemm`

```
    target_sources(onnxruntime_mlas PRIVATE
      ${MLAS_SRC_DIR}/dgemm.cpp
      ${mlas_platform_srcs_avx}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `diag_suppress`

```
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `directive`

```

        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F in...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `does`

```

        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F in...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `doesn`

```
        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F ins...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `don`

```
        #Android: armv7-a aarch64 i686 x86_64
        #chasun: I don't think anyone uses 'arm64'
        if(CMAKE_SYSTEM_PROCESSOR MATCHES "^arm64.*")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dotprod`

```
        set_source_files_properties(${MLAS_SRC_DIR}/sqnbitgemm_kernel_neon.cpp
                                    PROPERTIES COMPILE_FLAGS " -march=a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `double`

```

    # Remove double quotes from flag strings.
    separate_arguments(PREPROCESS_ARMASM_FLAGS NATIVE_COMMAND "${PREPROCESS_ARMASM_FLAGS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dst_target`

```

function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `dwconv`

```
  ${MLAS_SRC_DIR}/qgemm.cpp
  ${MLAS_SRC_DIR}/qdwconv.cpp
  ${MLAS_SRC_DIR}/convolve.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## E

### `EIGEN_USE_THREADS`

```
    endif()
    target_compile_definitions(${target_name} PRIVATE EIGEN_USE_THREADS)
    if (onnxruntime_DISABLE_CONTRIB_OPS)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_ATEN`

```

    if (onnxruntime_ENABLE_ATEN)
        target_compile_definitions(${target_name} PRIVATE ENABLE_ATEN)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_CPU_FP16_TRAINING_OPS`

```
    if (onnxruntime_ENABLE_CPU_FP16_OPS)
        target_compile_definitions(${target_name} PRIVATE ENABLE_CPU_FP16_TRAINING_OPS)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ENABLE_LAZY_TENSOR`

```
    endif()
    if(onnxruntime_ENABLE_LAZY_TENSOR)
        target_compile_definitions(${target_name} PRIVATE ENABLE_LAZY_TENSOR)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EXIT_RUNTIME`

```
#    if (onnxruntime_ENABLE_WEBASSEMBLY_THREADS)
#      set_target_properties(onnxruntime_mlas_q4dq PROPERTIES LINK_FLAGS "-s ALLOW_MEMORY_GROWTH=1 -s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Emscripten`

```

if (CMAKE_SYSTEM_NAME STREQUAL "Emscripten")
  if (onnxruntime_ENABLE_WEBASSEMBLY_SIMD)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Enable`

```
    else()
        # Enable warning
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wall>"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `EnableVisualStudioCodeAnalysis`

```
    if(WIN32 AND onnxruntime_ENABLE_STATIC_ANALYSIS AND onnxruntime_USE_CUSTOM_STATIC_ANALYSIS_RULES)
        set_target_properties(${target_name} PRO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ErfKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/TanhKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/ErfKernelFma3.asm
    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Example`

```
        #The value of CMAKE_SYSTEM_PROCESSOR should be from `uname -m`
        #Example values:
        #arm64v8/ubuntu -> aarch64
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `each`

```
function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
        if(TARGET ${src_target})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `eigen`

```
    if (HAS_DEPRECATED_COPY)
        #too many such errors in eigen
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `else`

```
                        endif()
                    else()
                        cmake_path(NATIVE_PATH onnxruntime_external_lib_include_dir NORMALI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `elseif`

```
    endforeach()
  elseif(onnxruntime_target_platform STREQUAL "ARM")
    target_sources(onnxruntime_mlas PRIVATE
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `enable`

```

    # enable ARC for Objective-C/C++
    set(objective_c_cc_srcs ${srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `enable_language`

```
    if(ARM)
        enable_language(ASM)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endblock`

```
  source_group(TREE ${MLAS_ROOT} FILES ${source_group_srcs})
endblock()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endforeach`

```
        endif()
    endforeach()
endfunction()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endfunction`

```
    endforeach()
endfunction()

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `endif`

```
            target_sources(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_SOURCES>)
        endif()
    endforeach()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `erf`

```
  ${MLAS_SRC_DIR}/tanh.cpp
  ${MLAS_SRC_DIR}/erf.cpp
  ${MLAS_SRC_DIR}/compute.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `error`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `errors`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `every`

```
    endif()
    #If ONNXRUNTIME_MLAS_MULTI_ARCH is true, we need to go through every if branch below
    #and split MLAS to multiple static libraries.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `exclude`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `exe`

```

function(onnxruntime_add_executable target_name)
    add_executable(${target_name} ${ARGN})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `experimental`

```
        # We do not treat warnings from 3rd-party libraries as errors. In order to do that, we need to add their header files locations to /external:I...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `explicitly`

```
        # turning on support via command-line option. Group the sources by the
        # instruction set extension and explicitly set the compiler fla...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ext`

```
        foreach(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY ${CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES})
            target_compile_options(${target_name} PRIV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `extension`

```
        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F ins...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `extensions`

```
        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F ins...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `external`

```
        foreach(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY ${CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES})
            target_compile_options(${target_name} PRIV...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## F

### `FILES`

```
  endforeach()
  source_group(TREE ${MLAS_ROOT} FILES ${source_group_srcs})
endblock()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FILTER`

```
    set(objective_c_cc_srcs ${srcs})
    list(FILTER objective_c_cc_srcs INCLUDE REGEX "\\.mm?$")
    set_property(SOURCE ${objective_c_cc_srcs} APPEN...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FLAG`

```
    endif()
    foreach(ORT_FLAG ${ORT_PROVIDER_FLAGS})
        target_compile_definitions(${target_name} PRIVATE ${ORT_FLAG})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FOLDER`

```

    set_target_properties(${mlas_target} PROPERTIES FOLDER "ONNXRuntime")
endforeach()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FRAMEWORK`

```
            RUNTIME   DESTINATION ${CMAKE_INSTALL_BINDIR}
            FRAMEWORK DESTINATION ${CMAKE_INSTALL_BINDIR})
endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Forward`

```

        # Forward the flags for the minimum target platform version from the C
        # compiler to the assembler. This works around CMakeASMCompile...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `FreeBSD`

```
    else()
        #Linux/FreeBSD/PowerPC/...
        #The value of CMAKE_SYSTEM_PROCESSOR should be from `uname -m`
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fail`

```

        # some #pragma unroll will fail, do not treat them as error
        # #warning must not be treated as error
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `failed`

```
        # #warning must not be treated as error
        list(APPEND ORT_HIP_WARNING_FLAGS -Wno-error=pass-failed "-Wno-error=#warnings")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fdata`

```
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffunction-sections -fdata-sections"
  tar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ffunction`

```
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffunction-sections -fdata-sections"
  tar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `file`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `files`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `flag`

```

function(onnxruntime_set_compile_flags target_name)
    if (CPUINFO_SUPPORTED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `flags`

```

function(onnxruntime_set_compile_flags target_name)
    if (CPUINFO_SUPPORTED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `float16`

```

        # float16.h:90:12: error: ‘tmp’ is used uninitialized
        list(APPEND ORT_HIP_WARNING_FLAGS -Wno-uninitialized)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fobjc`

```
    list(FILTER objective_c_cc_srcs INCLUDE REGEX "\\.mm?$")
    set_property(SOURCE ${objective_c_cc_srcs} APPEND PROPERTY COMPILE_OPTIONS "-fobjc-ar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `for`

```
function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
        if(TARGET ${src_target})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `foreach`

```
function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
        if(TARGET ${src_target})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fp16`

```
  target_sources(onnxruntime_mlas PRIVATE
    ${MLAS_SRC_DIR}/activate_fp16.cpp
    ${MLAS_SRC_DIR}/dwconv.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `fp32`

```
#  #
#  # Command line tool for quantization and de-quantization of 2-D fp32 tensors
#  # based on block-wise quantization of int4
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `from`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `function`

```

function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## G

### `GLOB_RECURSE`

```

    file(GLOB_RECURSE mlas_platform_srcs_avx CONFIGURE_DEPENDS
      "${MLAS_SRC_DIR}/intrinsics/avx/*.cpp"
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GREATER`

```
        # otherwise error: builtin __has_trivial_assign is deprecated; use __is_trivially_assignable instead
        if (ROCM_VERSION_DEV VERSION_GREA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `GSL_TARGET`

```
    target_include_directories(${mlas_target} PRIVATE ${MLAS_INC_DIR} ${MLAS_SRC_DIR})
    onnxruntime_add_include_to_target(${mlas_target} ${GSL_TARG...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Group`

```
        # set extensions and also doesn't support AVX-512F instructions without
        # turning on support via command-line option. Group the source...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gcc`

```
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may mix gcc and hipclang
        ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `get_filename_component`

```
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
      get_filename_component(asm_filename_base ${asm_filename} NAME_WLE)
      set(preproce...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `get_pc_thunk`

```

        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `get_target_property`

```
            if(TARGET ${onnxruntime_external_lib})
                get_target_property(onnxruntime_external_lib_include_dirs ${onnxruntime_external_li...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `getauxval`

```
              int main() {
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `google`

```
        if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang" OR CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
            #external/protobuf/src/google/protobuf/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `group`

```

# set up source group for MLAS source files
block()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `gsl`

```
    if (onnxruntime_USE_CUDA)
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## H

### `HAS_DEPRECATED_COPY`

```
    endforeach()
    if (HAS_DEPRECATED_COPY)
        #too many such errors in eigen
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAS_P10_RUNTIME`

```
              }"
              HAS_P10_RUNTIME
            )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAS_POWER10`

```

        check_cxx_compiler_flag("-mcpu=power10" HAS_POWER10)
        if(HAS_POWER10)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAS_POWER9`

```

        check_cxx_compiler_flag("-mcpu=power9" HAS_POWER9)
        if (HAS_POWER9)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HAS_STRICT_ALIASING`

```
        endforeach()
        if (NVCC_HAS_STRICT_ALIASING AND "${target_name}" MATCHES "cuda")
            target_compile_options(${target_name} PRIVA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HIP`

```
        # because we may mix gcc and hipclang
        set(ORT_HIP_WARNING_FLAGS ${ORT_WARNING_FLAGS})
        list(REMOVE_ITEM ORT_HIP_WARNING_FLAGS -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HalfGemmKernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/DepthwiseQConvKernelSize9Neon.asm
        ${MLAS_SRC_DIR}/arm64/HalfGemmKernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/Qge...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `HasP10`

```
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `halfgemm`

```
  ${MLAS_SRC_DIR}/sgemm.cpp
  ${MLAS_SRC_DIR}/halfgemm.cpp
  ${MLAS_SRC_DIR}/qgemm.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `halfgemm_kernel_neon`

```
      target_sources(onnxruntime_mlas PRIVATE
        ${MLAS_SRC_DIR}/halfgemm_kernel_neon.cpp
        ${MLAS_SRC_DIR}/qgemm_kernel_neon.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `happy`

```

    # Keep BinSkim happy
    if(MSVC AND NOT onnxruntime_target_platform MATCHES "ARM")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `hardware`

```
#
# All hardware agnostic source files here
# hardware specific files would cause trouble in
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `header`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `here`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /wd6385>" )
            # There are man...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `hipclang`

```
    if (onnxruntime_USE_ROCM)
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `hwcap2`

```
              int main() {
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## I

### `INCLUDE`

```
        if(TARGET ${src_target})
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_INCLUDE_DIRECT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERFACE_COMPILE_DEFINITIONS`

```
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_INCLUDE_DIRECTORIES>)
            target_compil...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERFACE_INCLUDE_DIRECTORIES`

```
        if(TARGET ${src_target})
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_INCLUDE_DIRECT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERFACE_SOURCES`

```
            target_compile_definitions(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_COMPILE_DEFINITIONS>)
            target_source...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERPROCEDURAL_OPTIMIZATION_MINSIZEREL`

```
        set_target_properties(${target_name} PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO TRUE)
        set_target_properties(${target_name}...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERPROCEDURAL_OPTIMIZATION_RELEASE`

```
    if (onnxruntime_ENABLE_LTO)
        set_target_properties(${target_name} PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE)
        set_target_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO`

```
        set_target_properties(${target_name} PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE)
        set_target_properties(${target_name} PROPER...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `IS_PREFIX`

```
    foreach(mlas_target_src ${mlas_target_srcs})
      cmake_path(IS_PREFIX MLAS_ROOT ${mlas_target_src} in_mlas_root)
      if(in_mlas_root)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `i386`

```
      ${MLAS_SRC_DIR}/qgemm_kernel_sse41.cpp
      ${MLAS_SRC_DIR}/i386/SgemmKernelSse2.asm
      ${MLAS_SRC_DIR}/i386/SgemmKernelAvx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `i686`

```
        #arm64v8/ubuntu -> aarch64
        #Android: armv7-a aarch64 i686 x86_64
        #chasun: I don't think anyone uses 'arm64'
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `i8mm`

```
          set_source_files_properties(${MLAS_SRC_DIR}/aarch64/HalfGemmKernelNeon.S PROPERTIES COMPILE_FLAGS " -march=armv8.2-a+fp16 ")
          set_s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `implementation`

```
        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
        if(ANDROI...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `in_mlas_root`

```
    foreach(mlas_target_src ${mlas_target_srcs})
      cmake_path(IS_PREFIX MLAS_ROOT ${mlas_target_src} in_mlas_root)
      if(in_mlas_root)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `inc`

```
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
set(MLAS_INC_DIR ${MLAS_ROOT}/inc)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `include`

```

function(onnxruntime_add_include_to_target dst_target)
    foreach(src_target ${ARGN})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `including`

```
        # compiler to the assembler. This works around CMakeASMCompiler.cmake.in
        # not including the logic to set this flag for the assembler....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `input`

```

    # Run the C precompiler on each input before the assembler.
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `install`

```
if (NOT onnxruntime_BUILD_SHARED_LIB)
    install(TARGETS onnxruntime_mlas
            ARCHIVE   DESTINATION ${CMAKE_INSTALL_LIBDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `instead`

```

        # otherwise error: builtin __has_trivial_assign is deprecated; use __is_trivially_assignable instead
        if (ROCM_VERSION_DEV VERSION_GRE...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `instruction`

```

        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F in...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `instructions`

```
        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F ins...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `int`

```
            # There are many such warnings from STL:
            # include\list(148): warning C6011: Dereferencing NULL pointer '_Mycont'. : Lines: 14...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `int4`

```
#  # Command line tool for quantization and de-quantization of 2-D fp32 tensors
#  # based on block-wise quantization of int4
#  #
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `intrinsics`

```
    file(GLOB_RECURSE mlas_platform_srcs_avx CONFIGURE_DEPENDS
      "${MLAS_SRC_DIR}/intrinsics/avx/*.cpp"
    )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ios14`

```
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffunction-sections -fdata-sections"
  tar...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## K

### `Keep`

```

    # Keep BinSkim happy
    if(MSVC AND NOT onnxruntime_target_platform MATCHES "ARM")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `kernel_explorer`

```
            set_property(TARGET ${target_name}
                    APPEND_STRING PROPERTY LINK_FLAGS " -Xlinker --version-script=${ONNXRUNTIME_ROOT}/p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `keywords`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## L

### `LENGTH`

```
    endif()
    list(LENGTH ONNXRUNTIME_MLAS_MACOSX_ARCH ONNXRUNTIME_MLAS_MACOSX_ARCH_LENGTH)
    if(ONNXRUNTIME_MLAS_MACOSX_ARCH_LENGTH GREATER 1)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LIBRARY`

```
        get_target_property(target_type ${target_name} TYPE)
        if (target_type STREQUAL "MODULE_LIBRARY" OR target_type STREQUAL "SHARED_LIBRARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LINK_FLAGS`

```
            set_property(TARGET ${target_name}
                    APPEND_STRING PROPERTY LINK_FLAGS " -Xlinker --version-script=${ONNXRUNTIME_ROOT}/p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LISTS`

```

        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". W...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LLVM`

```

        # The LLVM assembler does not support the .arch directive to enable instruction
        # set extensions and also doesn't support AVX-512F in...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LOONGARCH64`

```
        elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "^loongarch64.*")
          set(LOONGARCH64 TRUE)
        endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `License`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Licensed`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Lines`

```
            # There are many such warnings from STL:
            # include\list(148): warning C6011: Dereferencing NULL pointer '_Mycont'. : Lines: 14...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Linux`

```
    else()
        #Linux/FreeBSD/PowerPC/...
        #The value of CMAKE_SYSTEM_PROCESSOR should be from `uname -m`
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `LogisticKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/TransKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/LogisticKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/TanhKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `language`

```
    if (onnxruntime_USE_ROCM)
        # flags are detected with CXX language mode, some flags are not supported with hipclang
        # because we may...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lds`

```
            set_property(TARGET ${target_name}
                    APPEND_STRING PROPERTY LINK_FLAGS " -Xlinker --version-script=${ONNXRUNTIME_ROOT}/p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `lib`

```
set(MLAS_ROOT ${CMAKE_SOURCE_DIR}/third_party/mlas)
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
set(MLAS_INC_DIR ${MLAS_ROOT}/inc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libatomic`

```

        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `libraries`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `like`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `line`

```
        # set extensions and also doesn't support AVX-512F instructions without
        # turning on support via command-line option. Group the source...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `list`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `locations`

```
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do not treat warnings from 3rd-party libraries ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `logic`

```
        # compiler to the assembler. This works around CMakeASMCompiler.cmake.in
        # not including the logic to set this flag for the assembler....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `logistic`

```
  ${MLAS_SRC_DIR}/activate.cpp
  ${MLAS_SRC_DIR}/logistic.cpp
  ${MLAS_SRC_DIR}/tanh.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `long`

```
              int main() {
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `loongarch64`

```
          set(X86_64 TRUE)
        elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "^loongarch64.*")
          set(LOONGARCH64 TRUE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## M

### `MASM`

```

#TODO: set MASM flags properly
function(setup_mlas_source_for_windows)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MATCHES`

```
                foreach(onnxruntime_external_lib_include_dir IN LISTS onnxruntime_external_lib_include_dirs)
                    if(onnxruntime_extern...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MIT`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MLAS`

```

set(MLAS_ROOT ${CMAKE_SOURCE_DIR}/third_party/mlas)
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MLAS_INC_DIR`

```
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
set(MLAS_INC_DIR ${MLAS_ROOT}/inc)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MLAS_ROOT`

```

set(MLAS_ROOT ${CMAKE_SOURCE_DIR}/third_party/mlas)
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MLAS_SOURCE_IS_NOT_SET`

```
    #Otherwise, it works like if(...) elseif(...) elseif(...) endif()
    set(MLAS_SOURCE_IS_NOT_SET 1)
    if(ARM)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MLAS_SRC_DIR`

```
set(MLAS_ROOT ${CMAKE_SOURCE_DIR}/third_party/mlas)
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
set(MLAS_INC_DIR ${MLAS_ROOT}/inc)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MODULE_LIBRARY`

```
        get_target_property(target_type ${target_name} TYPE)
        if (target_type STREQUAL "MODULE_LIBRARY" OR target_type STREQUAL "SHARED_LIBRARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `MSVC`

```
    endif()
    if (MSVC)
        foreach(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORY ${CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Microsoft`

```
# Copyright (c) Microsoft Corporation. All rights reserved.
# Licensed under the MIT License.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `macabi`

```

if (PLATFORM_NAME STREQUAL "macabi")
  # Needed for maccatalyst C compilation
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `maccatalyst`

```
if (PLATFORM_NAME STREQUAL "macabi")
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `machine`

```
      string(APPEND PREPROCESS_ARMASM_FLAGS " /arm64EC")
      string(APPEND ARMASM_FLAGS " -machine ARM64EC")
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `main`

```
            #include <altivec.h>
            int main() {
              __vector_quad acc0;
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `many`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /wd6385>" )
            # There are man...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `march`

```
        set_source_files_properties(${MLAS_SRC_DIR}/sqnbitgemm_kernel_neon.cpp
                                    PROPERTIES COMPILE_FLAGS " -march=a...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx`

```
        )
        set_source_files_properties(${mlas_platform_srcs_avx} PROPERTIES COMPILE_FLAGS "-mavx")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx2`

```
        )
        set_source_files_properties(${mlas_platform_srcs_avx2} PROPERTIES COMPILE_FLAGS "-mavx2 -mfma")

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `mavx512bw`

```
        )
        set_source_files_properties(${mlas_platform_srcs_avx512core} PROPERTIES COMPILE_FLAGS "-mavx512bw -mavx512dq -mavx512vl")

```

[↑ Back to docs](CMakeLists_txt_docs.md)


## N

### `NAME_WLE`

```
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
      get_filename_component(asm_filename_base ${asm_filename} NAME_WLE)
      set(preproce...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NATIVE_COMMAND`

```
    # Remove double quotes from flag strings.
    separate_arguments(PREPROCESS_ARMASM_FLAGS NATIVE_COMMAND "${PREPROCESS_ARMASM_FLAGS}")
    separate...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NATIVE_PATH`

```
                            string(REGEX REPLACE "^\\$<BUILD_INTERFACE:([^>]+)>$" "\\1" onnxruntime_external_lib_include_dir_cmake "${onnxruntime_exte...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NDK`

```

        # In r23, NDK remove __x86.get_pc_thunk.* from libatomic. Add our own
        # implementation to avoid external dependency.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NORMALIZE`

```
                            string(REGEX REPLACE "^\\$<BUILD_INTERFACE:([^>]+)>$" "\\1" onnxruntime_external_lib_include_dir_cmake "${onnxruntime_exte...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NOT`

```
        # Enable warning
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wall>" "$<$<NOT:$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NULL`

```
            # There are many such warnings from STL:
            # include\list(148): warning C6011: Dereferencing NULL pointer '_Mycont'. : Lines: 14...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `NVCC_HAS_STRICT_ALIASING`

```
        endforeach()
        if (NVCC_HAS_STRICT_ALIASING AND "${target_name}" MATCHES "cuda")
            target_compile_options(${target_name} PRIVA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Needed`

```
if (PLATFORM_NAME STREQUAL "macabi")
  # Needed for maccatalyst C compilation
  # i.e. the flags below add "--target=x86_64-apple-ios14.0-macabi -ffun...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## O

### `ONNXRUNTIME_MLAS_LIBS`

```

set(ONNXRUNTIME_MLAS_LIBS onnxruntime_mlas)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRUNTIME_MLAS_MACOSX_ARCH`

```
    if(APPLE)
      get_target_property(ONNXRUNTIME_MLAS_MACOSX_ARCH onnxruntime_mlas OSX_ARCHITECTURES)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRUNTIME_MLAS_MACOSX_ARCH_LENGTH`

```
    endif()
    list(LENGTH ONNXRUNTIME_MLAS_MACOSX_ARCH ONNXRUNTIME_MLAS_MACOSX_ARCH_LENGTH)
    if(ONNXRUNTIME_MLAS_MACOSX_ARCH_LENGTH GREATER 1)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRUNTIME_MLAS_MULTI_ARCH`

```
    if(ONNXRUNTIME_MLAS_MACOSX_ARCH_LENGTH GREATER 1)
        set(ONNXRUNTIME_MLAS_MULTI_ARCH TRUE)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRUNTIME_MLAS_OSX_ARCH`

```
    if(APPLE)
        get_target_property(ONNXRUNTIME_MLAS_OSX_ARCH onnxruntime_mlas OSX_ARCHITECTURES)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRUNTIME_ROOT`

```
    endif()
    target_include_directories(${target_name} PRIVATE ${CMAKE_CURRENT_BINARY_DIR} ${ONNXRUNTIME_ROOT} ${abseil_cpp_SOURCE_DIR})
    if (on...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRuntime`

```

    set_target_properties(${mlas_target} PROPERTIES FOLDER "ONNXRuntime")
endforeach()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ONNXRuntimeTest`

```
#  target_include_directories(onnxruntime_mlas_q4dq PRIVATE ${MLAS_INC_DIR} ${MLAS_SRC_DIR})
#  set_target_properties(onnxruntime_mlas_q4dq PROPERTIES...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORTTRAINING_ROOT`

```
    if (onnxruntime_ENABLE_TRAINING_OPS)
        target_include_directories(${target_name} PRIVATE ${ORTTRAINING_ROOT})
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_BINARY_DIR`

```
        set_target_properties(${target_name}
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_FLAG`

```
    endif()
    foreach(ORT_FLAG ${ORT_PROVIDER_FLAGS})
        target_compile_definitions(${target_name} PRIVATE ${ORT_FLAG})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_HIP_WARNING_FLAGS`

```
        # because we may mix gcc and hipclang
        set(ORT_HIP_WARNING_FLAGS ${ORT_WARNING_FLAGS})
        list(REMOVE_ITEM ORT_HIP_WARNING_FLAGS -...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_NEURAL_SPEED`

```
    if(USE_NEURAL_SPEED)
        target_compile_definitions(${target_name} PRIVATE ORT_NEURAL_SPEED)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_PROVIDER_FLAGS`

```
    endif()
    foreach(ORT_FLAG ${ORT_PROVIDER_FLAGS})
        target_compile_definitions(${target_name} PRIVATE ${ORT_FLAG})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_SOURCE_DIR`

```
        set_target_properties(${target_name}
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ORT_WARNING_FLAGS`

```
    endif()
    foreach(FLAG ${ORT_WARNING_FLAGS})
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CXX>:${FLAG}>")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OSX_ARCH`

```
    if(APPLE)
        get_target_property(ONNXRUNTIME_MLAS_OSX_ARCH onnxruntime_mlas OSX_ARCHITECTURES)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OSX_ARCHITECTURES`

```
    if(APPLE)
        get_target_property(ONNXRUNTIME_MLAS_OSX_ARCH onnxruntime_mlas OSX_ARCHITECTURES)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `OUTPUT`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /analyze>" "$<$<COMPILE_LANGUAGE:CXX,C>...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Objective`

```

    # enable ARC for Objective-C/C++
    set(objective_c_cc_srcs ${srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Otherwise`

```
    #and split MLAS to multiple static libraries.
    #Otherwise, it works like if(...) elseif(...) elseif(...) endif()
    set(MLAS_SOURCE_IS_NOT_SET...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## P

### `PLATFORM_NAME`

```

if (PLATFORM_NAME STREQUAL "macabi")
  # Needed for maccatalyst C compilation
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PLATFORM_POSIX`

```
    if(UNIX)
        target_compile_definitions(${target_name} PRIVATE PLATFORM_POSIX)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `POWER`

```
        elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "^(powerpc.*|ppc.*)")
          set(POWER TRUE)
        elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "^(i.86|x8...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PPC_FEATURE2_ARCH_3_1`

```
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PPC_FEATURE2_MMA`

```
                unsigned long hwcap2 = getauxval(AT_HWCAP2);
                bool HasP10 = ((hwcap2 & PPC_FEATURE2_MMA) && (hwcap2 & PPC_FEATURE2_ARCH...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PREPROCESS_ARMASM_FLAGS`

```
  if((onnxruntime_target_platform STREQUAL "ARM64") OR (onnxruntime_target_platform STREQUAL "ARM64EC"))
    set(PREPROCESS_ARMASM_FLAGS "")
    set(A...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PRIVATE`

```
        if(TARGET ${src_target})
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_INCLUDE_DIRECT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROJECT_SOURCE_DIR`

```
    if(WIN32 AND onnxruntime_ENABLE_STATIC_ANALYSIS AND onnxruntime_USE_CUSTOM_STATIC_ANALYSIS_RULES)
        set_target_properties(${target_name} PRO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTIES`

```

    set_target_properties(${target_name} PROPERTIES COMPILE_WARNING_AS_ERROR ON)
    if (onnxruntime_USE_CUDA)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROPERTY`

```
        if(TARGET ${src_target})
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_INCLUDE_DIRECT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PROXY_TO_PTHREAD`

```
#    if (onnxruntime_ENABLE_WEBASSEMBLY_THREADS)
#      set_target_properties(onnxruntime_mlas_q4dq PROPERTIES LINK_FLAGS "-s ALLOW_MEMORY_GROWTH=1 -s...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PUBLIC`

```
        endif()
        target_compile_definitions(${target_name} PUBLIC -DNSYNC_ATOMIC_CPP11)
        onnxruntime_add_include_to_target(${target_name...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `PowerPC`

```
    else()
        #Linux/FreeBSD/PowerPC/...
        #The value of CMAKE_SYSTEM_PROCESSOR should be from `uname -m`
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## Q

### `QgemmS8S8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/QgemmU8X8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/QgemmS8S8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/QgemmU8X8Ker...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmS8S8KernelSdot`

```
        ${MLAS_SRC_DIR}/arm64/QgemmU8X8KernelUdot.asm
        ${MLAS_SRC_DIR}/arm64/QgemmS8S8KernelSdot.asm
        ${MLAS_SRC_DIR}/arm64/SgemmKernelN...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmS8S8KernelSmmla`

```
            ${MLAS_SRC_DIR}/aarch64/HalfGemmKernelNeon.S
            ${MLAS_SRC_DIR}/aarch64/QgemmS8S8KernelSmmla.S
            ${MLAS_SRC_DIR}/aarch6...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8S8KernelAmx`

```
      ${MLAS_SRC_DIR}/sqnbitgemm_kernel_avx512vnni.cpp
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelAmx.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8S8KernelAmxCommon`

```
            ${mlas_platform_srcs}
	        ${MLAS_SRC_DIR}/x86_64/QgemmU8S8KernelAmxCommon.S
            ${MLAS_SRC_DIR}/qgemm_kernel_amx.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8S8KernelAvx2`

```
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelAmx.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8U8KernelAvx2...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8U8KernelAvx2`

```
      ${MLAS_SRC_DIR}/amd64/QgemmU8S8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8U8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8X8KernelAvx...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8X8KernelAvx2`

```
      ${MLAS_SRC_DIR}/amd64/QgemmU8U8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8X8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8X8KernelAvx...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8X8KernelAvx512Core`

```
      ${MLAS_SRC_DIR}/amd64/QgemmU8X8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemmU8X8KernelAvx512Core.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8Ker...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8X8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/HalfGemmKernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/QgemmU8X8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/QgemmS8S8Kern...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8X8KernelUdot`

```
        ${MLAS_SRC_DIR}/arm64/QgemmS8S8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/QgemmU8X8KernelUdot.asm
        ${MLAS_SRC_DIR}/arm64/QgemmS8S8Ker...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemmU8X8KernelUmmla`

```
            ${MLAS_SRC_DIR}/aarch64/QgemmS8S8KernelSmmla.S
            ${MLAS_SRC_DIR}/aarch64/QgemmU8X8KernelUmmla.S
            ${MLAS_SRC_DIR}/aarc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemvU8S8KernelAvx2`

```
      ${MLAS_SRC_DIR}/amd64/QgemmU8X8KernelAvx512Core.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8Ker...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemvU8S8KernelAvx512Core`

```
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvx2.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvx512Core.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8Ker...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemvU8S8KernelAvx512Vnni`

```
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvx512Core.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvx512Vnni.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QgemvU8S8KernelAvxVnni`

```
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvx512Vnni.asm
      ${MLAS_SRC_DIR}/amd64/QgemvU8S8KernelAvxVnni.asm
      ${MLAS_SRC_DIR}/amd64/ConvSymKe...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QuantizePower`

```
          ${MLAS_SRC_DIR}/power/DgemmKernelPower.cpp
          ${MLAS_SRC_DIR}/power/QuantizePower.cpp
        )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `QuantizePowerVSX`

```
            ${mlas_platform_srcs}
            ${MLAS_SRC_DIR}/power/QuantizePowerVSX.cpp
          )
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## R

### `REGEX`

```
                        if(onnxruntime_external_lib_include_dir MATCHES "^\\$<BUILD_INTERFACE:([^>]+)>$")
                            string(REGEX REP...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `REMOVE_ITEM`

```
        set(ORT_HIP_WARNING_FLAGS ${ORT_WARNING_FLAGS})
        list(REMOVE_ITEM ORT_HIP_WARNING_FLAGS -Wno-nonnull-compare)

```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `REPLACE`

```
                        if(onnxruntime_external_lib_include_dir MATCHES "^\\$<BUILD_INTERFACE:([^>]+)>$")
                            string(REGEX REP...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `ROCM_VERSION_DEV`

```
        # otherwise error: builtin __has_trivial_assign is deprecated; use __is_trivially_assignable instead
        if (ROCM_VERSION_DEV VERSION_GREA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `RUNTIME`

```
        if (onnxruntime_ENABLE_MEMLEAK_CHECKER)
            target_compile_definitions(${target_name} PRIVATE -DONNXRUNTIME_ENABLE_MEMLEAK_CHECK)
    ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Remove`

```

    # Remove double quotes from flag strings.
    separate_arguments(PREPROCESS_ARMASM_FLAGS NATIVE_COMMAND "${PREPROCESS_ARMASM_FLAGS}")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Run`

```

    # Run the C precompiler on each input before the assembler.
    foreach(asm_filename ${mlas_platform_preprocess_srcs})
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## S

### `SAFESEH`

```
    if (MSVC AND onnxruntime_target_platform STREQUAL "x86")
        target_link_options(${target_name} PRIVATE /SAFESEH)
    endif()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SHARED_LIBRARY`

```
        get_target_property(target_type ${target_name} TYPE)
        if (target_type STREQUAL "MODULE_LIBRARY" OR target_type STREQUAL "SHARED_LIBRARY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SHELL`

```
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SOURCE`

```

set(MLAS_ROOT ${CMAKE_SOURCE_DIR}/third_party/mlas)
set(MLAS_SRC_DIR ${MLAS_ROOT}/lib)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SOURCES`

```
            target_compile_definitions(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_COMPILE_DEFINITIONS>)
            target_source...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STATIC`

```
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CXX,C>:/external:I${CMAKE_CURRENT_BINARY_DIR}>" "$<$<COMPILE_LANGUAGE:CUDA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STL`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /wd6385>" )
            # There are man...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `STREQUAL`

```
        target_compile_options(${target_name} PRIVATE "$<$<NOT:$<COMPILE_LANGUAGE:CUDA>>:-Wextra>")
        if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang"...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SbgemmKernelNeon`

```
            ${MLAS_SRC_DIR}/aarch64/QgemmU8X8KernelUmmla.S
            ${MLAS_SRC_DIR}/aarch64/SbgemmKernelNeon.S
            ${MLAS_SRC_DIR}/activate...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SconvKernelAvx`

```
      ${MLAS_SRC_DIR}/amd64/SconvKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SconvKernelAvx512F`

```
      ${MLAS_SRC_DIR}/amd64/SconvKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/SpoolKernelSse2.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SconvKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/SconvKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelAvx512F.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SconvKernelLasx`

```
          ${MLAS_SRC_DIR}/loongarch64/SconvKernelLsx.S
          ${MLAS_SRC_DIR}/loongarch64/SconvKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SconvKernelLsx`

```
          ${MLAS_SRC_DIR}/loongarch64/SgemmKernelLsx.S
          ${MLAS_SRC_DIR}/loongarch64/SconvKernelLsx.S
          ${MLAS_SRC_DIR}/loongarch64/Sc...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SconvKernelSse2`

```
      ${MLAS_SRC_DIR}/amd64/SgemmKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelAvx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelAvx`

```
      ${MLAS_SRC_DIR}/amd64/SgemmKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelM1Avx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelAvx512F`

```
      ${MLAS_SRC_DIR}/amd64/SgemmKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/SconvKernelSse2.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/SgemmKernelM1Avx.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelAvx512F.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelLasx`

```
          ${MLAS_SRC_DIR}/qgemm_kernel_lsx.cpp
          ${MLAS_SRC_DIR}/loongarch64/SgemmKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/DgemmKern...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelLsx`

```
          ${MLAS_SRC_DIR}/loongarch64/DgemmKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/SgemmKernelLsx.S
          ${MLAS_SRC_DIR}/loongarch64/S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelM1Avx`

```
      ${MLAS_SRC_DIR}/amd64/SgemmKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelM1Avx.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelM1TransposeBAvx`

```
          ${MLAS_SRC_DIR}/x86_64/SgemmKernelM1Avx.S
          ${MLAS_SRC_DIR}/x86_64/SgemmKernelM1TransposeBAvx.S
          ${MLAS_SRC_DIR}/x86_64/Sge...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/QgemmS8S8KernelSdot.asm
        ${MLAS_SRC_DIR}/arm64/SgemmKernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/SgemvKernelNeon....
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelPOWER10`

```
            set(mlas_platform_srcs_power10
              ${MLAS_SRC_DIR}/power/SgemmKernelPOWER10.cpp
              ${MLAS_SRC_DIR}/power/DgemmKernelP...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelPower`

```
        set(mlas_platform_srcs
          ${MLAS_SRC_DIR}/power/SgemmKernelPower.cpp
          ${MLAS_SRC_DIR}/dgemm.cpp
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmKernelSse2`

```
      ${MLAS_SRC_DIR}/amd64/DgemmKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/SgemmKernelAvx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmTransposePackB16x4Avx`

```
          ${MLAS_SRC_DIR}/x86_64/SgemmKernelM1TransposeBAvx.S
          ${MLAS_SRC_DIR}/x86_64/SgemmTransposePackB16x4Avx.S
          ${MLAS_SRC_DIR}/...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmTransposePackB16x4LSX`

```
          ${MLAS_SRC_DIR}/loongarch64/SpoolKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/SgemmTransposePackB16x4LSX.S
          ${MLAS_SRC_DIR}/l...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmTransposePackB16x4Lasx`

```
          ${MLAS_SRC_DIR}/loongarch64/SgemmTransposePackB16x4LSX.S
          ${MLAS_SRC_DIR}/loongarch64/SgemmTransposePackB16x4Lasx.S
          ${MLA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemmTransposePackB16x4Sse2`

```
          ${MLAS_SRC_DIR}/x86_64/SgemmKernelSse2.S
          ${MLAS_SRC_DIR}/x86_64/SgemmTransposePackB16x4Sse2.S
          ${MLAS_SRC_DIR}/x86_64/Sco...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SgemvKernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/SgemmKernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/SgemvKernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8KernelNeon...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SoftmaxKernelAvx`

```
      ${MLAS_SRC_DIR}/amd64/cvtfp16a.asm
      ${MLAS_SRC_DIR}/amd64/SoftmaxKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SoftmaxKernelAvx512F.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SoftmaxKernelAvx512F`

```
      ${MLAS_SRC_DIR}/amd64/SoftmaxKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SoftmaxKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/TransKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SoftmaxKernelLasx`

```
          ${MLAS_SRC_DIR}/loongarch64/SgemmTransposePackB16x4Lasx.S
          ${MLAS_SRC_DIR}/loongarch64/SoftmaxKernelLasx.S
            )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Sources`

```
  #
  # Sources common for all platforms.
  #
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SpoolKernelAvx`

```
      ${MLAS_SRC_DIR}/amd64/SpoolKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/SpoolKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SpoolKernelAvx512F.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SpoolKernelAvx512F`

```
      ${MLAS_SRC_DIR}/amd64/SpoolKernelAvx.asm
      ${MLAS_SRC_DIR}/amd64/SpoolKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/sgemma.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SpoolKernelLSX`

```
          ${MLAS_SRC_DIR}/loongarch64/SconvKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/SpoolKernelLSX.S
          ${MLAS_SRC_DIR}/loongarch64/S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SpoolKernelLasx`

```
          ${MLAS_SRC_DIR}/loongarch64/SpoolKernelLSX.S
          ${MLAS_SRC_DIR}/loongarch64/SpoolKernelLasx.S
          ${MLAS_SRC_DIR}/loongarch64/S...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SpoolKernelSse2`

```
      ${MLAS_SRC_DIR}/amd64/SconvKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/SpoolKernelSse2.asm
      ${MLAS_SRC_DIR}/amd64/SpoolKernelAvx.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Suppress`

```
    if (onnxruntime_USE_CUDA)
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} ...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SymQgemmS8KernelNeon`

```
        ${MLAS_SRC_DIR}/arm64/SgemvKernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8Kerne...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SymQgemmS8KernelSDot`

```
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8KernelNeon.asm
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8KernelSDot.asm
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SymQgemmS8KernelSDotLd64`

```
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8KernelSDot.asm
        ${MLAS_SRC_DIR}/arm64/SymQgemmS8KernelSDotLd64.asm
      )
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SymQgemmS8KernelSdot`

```
          ${MLAS_SRC_DIR}/aarch64/SymQgemmS8KernelNeon.S
          ${MLAS_SRC_DIR}/aarch64/SymQgemmS8KernelSdot.S
          ${MLAS_SRC_DIR}/aarch64/Sy...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `SymQgemmS8KernelSdotLd64`

```
          ${MLAS_SRC_DIR}/aarch64/SymQgemmS8KernelSdot.S
          ${MLAS_SRC_DIR}/aarch64/SymQgemmS8KernelSdotLd64.S
          ${MLAS_SRC_DIR}/qgemm_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## T

### `TARGET`

```
    foreach(src_target ${ARGN})
        if(TARGET ${src_target})
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TARGETS`

```
if (NOT onnxruntime_BUILD_SHARED_LIB)
    install(TARGETS onnxruntime_mlas
            ARCHIVE   DESTINATION ${CMAKE_INSTALL_LIBDIR}
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TARGET_PROPERTY`

```
        if(TARGET ${src_target})
            target_include_directories(${dst_target} PRIVATE $<TARGET_PROPERTY:${src_target},INTERFACE_INCLUDE_DIRECT...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TODO`

```
        foreach(onnxruntime_external_lib IN LISTS onnxruntime_EXTERNAL_LIBRARIES)
            #TODO: the list contains cmake keywords like "debug". We...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TREE`

```
  endforeach()
  source_group(TREE ${MLAS_ROOT} FILES ${source_group_srcs})
endblock()
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TRUE`

```
    if (onnxruntime_ENABLE_LTO)
        set_target_properties(${target_name} PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELEASE TRUE)
        set_target_...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TYPE`

```

    if (onnxruntime_DISABLE_OPTIONAL_TYPE)
        target_compile_definitions(${target_name} PRIVATE DISABLE_OPTIONAL_TYPE)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TanhKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/LogisticKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/TanhKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/ErfKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `The`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /wd6385>" )
            # There are man...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `There`

```
            target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options /wd6385>" )
            # There are man...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `This`

```
        # Forward the flags for the minimum target platform version from the C
        # compiler to the assembler. This works around CMakeASMCompiler...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Threads`

```
#  endif()
#  target_link_libraries(onnxruntime_mlas_q4dq PRIVATE Threads::Threads)
#
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TransKernelAvx512F`

```
      ${MLAS_SRC_DIR}/amd64/TransKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/TransKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/LogisticKernelFma3.asm
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `TransKernelFma3`

```
      ${MLAS_SRC_DIR}/amd64/SoftmaxKernelAvx512F.asm
      ${MLAS_SRC_DIR}/amd64/TransKernelFma3.asm
      ${MLAS_SRC_DIR}/amd64/TransKernelAvx512F.as...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## U

### `UNIX`

```
    endif()
    if(UNIX)
        target_compile_definitions(${target_name} PRIVATE PLATFORM_POSIX)
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `USE_NEURAL_SPEED`

```

    if(USE_NEURAL_SPEED)
        target_compile_definitions(${target_name} PRIVATE ORT_NEURAL_SPEED)
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## V

### `VERSION_GREATER_EQUAL`

```
        # otherwise error: builtin __has_trivial_assign is deprecated; use __is_trivially_assignable instead
        if (ROCM_VERSION_DEV VERSION_GREA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VS_GLOBAL_CAExcludePath`

```
        set_target_properties(${target_name}
                PROPERTIES VS_GLOBAL_CAExcludePath "${ORT_BINARY_DIR};${ORT_SOURCE_DIR}")
        # We do...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `VS_USER_PROPS`

```
    if(WIN32 AND onnxruntime_ENABLE_STATIC_ANALYSIS AND onnxruntime_USE_CUSTOM_STATIC_ANALYSIS_RULES)
        set_target_properties(${target_name} PRO...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## W

### `WIN32`

```
    onnxruntime_set_source_file_properties(${target_name})
    if(WIN32 AND onnxruntime_ENABLE_STATIC_ANALYSIS AND onnxruntime_USE_CUSTOM_STATIC_ANALY...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wall`

```
        # Enable warning
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wall>" "$<$<NOT:$...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wextra`

```
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:CUDA>:SHELL:--compiler-options -Wall>" "$<$<NOT:$<COMPILE_LANGUAGE:CUDA>>:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Windows`

```

  #The onnxruntime_target_platform variable was added by Windows AI team in onnxruntime_common.cmake
  #Don't use it for other platforms.
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Wno`

```
            #external/protobuf/src/google/protobuf/arena.h:445:18: error: unused parameter 'p'
            target_compile_options(${target_name} PRIVA...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


## X

### `X86`

```
        elseif (OSX_ARCH STREQUAL "x86_64")
            set(X86_64 TRUE)
        elseif (OSX_ARCH STREQUAL "i386")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `X86_64`

```
        elseif (OSX_ARCH STREQUAL "x86_64")
            set(X86_64 TRUE)
        elseif (OSX_ARCH STREQUAL "i386")
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Xcudafe`

```
        # Suppress a "conversion_function_not_usable" warning in gsl/span
        target_compile_options(${target_name} PRIVATE "$<$<COMPILE_LANGUAGE:...
```

[↑ Back to docs](CMakeLists_txt_docs.md)

### `Xlinker`

```
            set_property(TARGET ${target_name}
                    APPEND_STRING PROPERTY LINK_FLAGS " -Xlinker --version-script=${ONNXRUNTIME_ROOT}/p...
```

[↑ Back to docs](CMakeLists_txt_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
