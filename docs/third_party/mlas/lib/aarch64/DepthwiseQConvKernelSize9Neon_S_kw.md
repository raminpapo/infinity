# Keywords Index: DepthwiseQConvKernelSize9Neon.S

**Source:** `third_party/mlas/lib/aarch64/DepthwiseQConvKernelSize9Neon.S`
**Total Keywords:** 257

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `acc`

```
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64       // bias vacc 0-15 for outs
     ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `add`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `additional`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `address`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `and`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `asm`

```

    DepthwiseQConvKernelSize9Neon.asm

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## B

### `Bias`

```

        .equ  .LConvSymDepthwisePostProcessParams_Bias,            0
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `bhs`

```
        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSize...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `bias`

```
        umov    x1, v12.D[0]                // filter
        umov    x5, v13.D[0]                // bias
        umov    x7, v13.D[1]                ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `blo`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `block`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `buffer`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## C

### `Channels`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `cbnz`

```
        add     x9, x9, x2, LSL #1
        cbnz    x4, .LMlasConvSymDepthwiseKernelSize9_OutputLoop

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `cbz`

```
        add     x9, x3, x2                  // x9 <---- Ouput1
        cbz     x4, .LMlasConvSymDepthwiseKernelSize9_Exit

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `channels`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `cmp`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `combine`

```

        sqxtn   v16.4h, v16.4s              // +zp, narrow and combine
        sqxtn   v18.4h, v18.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `compute`

```

    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for u8s8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `controlling`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `conv`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `convolution`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `count`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## D

### `DepthwiseQConvKernelSize9Neon`

```

    DepthwiseQConvKernelSize9Neon.asm

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `d10`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d8_d9,      80
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d10_d11,    96
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `d11`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d8_d9,      80
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d10_d11,    96
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `d12`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d10_d11,    96
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d12_d13,    112
        ....
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `d13`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d10_d11,    96
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d12_d13,    112
        ....
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `d14`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d12_d13,    112
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d14_d15,    128
        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `d15`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `depthwise`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `down`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `dup`

```

        saddw   v16.4s, v6.4s, v24.4h       // dup acc for out1
        saddw2  v17.4s, v7.4s, v24.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## E

### `end`

```

        .end

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `eor`

```

        eor     x8, x8, x8                  // Processed channels
        umov    x1, v12.D[0]                // filter
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `equ`

```

        .equ  .LConvSymDepthwisePostProcessParams_Bias,            0
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasConvSymDepthwiseKernelSize9Arm64U8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Filter`

```

    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `fcvtns`

```

        fcvtns  v16.4s, v16.4s
        fcvtns  v17.4s, v17.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `filter`

```

    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `flags`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `flip`

```
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80                // flip 0x80

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `fmul`

```

        fmul    v16.4s, v16.4s, v1.4s
        fmul    v17.4s, v17.4s, v2.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `for`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `frame`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## H

### `here`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## I

### `Input`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `image`

```

    OutputCount (x4)- Supplies the number of image pixels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `implements`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `indirection`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `inner`

```

    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for u8s8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `input`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ins`

```
        add     x5, x5, #.LConvSymDepthwisePostProcessParams_ZeroPoint
        ins     v12.d[0], x1                // Filter
        ins     v13.d[0],...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `int8`

```

        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `integer`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## K

### `KernelFlags`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `kernel`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## L

### `LConvSymDepthwisePostProcessParams_Bias`

```

        .equ  .LConvSymDepthwisePostProcessParams_Bias,            0
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LConvSymDepthwisePostProcessParams_Scale`

```
        .equ  .LConvSymDepthwisePostProcessParams_Bias,            0
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
        .equ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LConvSymDepthwisePostProcessParams_ZeroPoint`

```
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
        .equ  .LConvSymDepthwisePostProcessParams_ZeroPoint,       24

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LDonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9`

```

        tbz     x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LDonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9
        ld1     {v1....
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LDonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9S8S8`

```

        tbz     x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LDonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9S8S8
        ld1     ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX`

```

        .equ  .LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX,    1

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_Channels16_Loop`

```

.LMlasConvSymDepthwiseKernelSize9S8S8_Channels16_Loop:
        ld1     {v10.16b}, [x1], x2         // vk0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_Dup_Inputs`

```

        cbz     x4, .LMlasConvSymDepthwiseKernelSize9S8S8_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_Exit`

```
        add     x9, x3, x2                  // x9 <---- Ouput1
        cbz     x4, .LMlasConvSymDepthwiseKernelSize9S8S8_Exit

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_Finish_Channels16_Loop`

```
        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSize...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_Loaded_Input`

```
        ldur    x19, [x0, #-8]
        b       .LMlasConvSymDepthwiseKernelSize9S8S8_Loaded_Input

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_OutputLoop`

```

.LMlasConvSymDepthwiseKernelSize9S8S8_OutputLoop:
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9S8S8_SkipPerTensorScaleInit`

```

        tbnz    x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LMlasConvSymDepthwiseKernelSize9S8S8_SkipPerTensorScaleInit
        ld1r    {...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_Channels16_Loop`

```

.LMlasConvSymDepthwiseKernelSize9_Channels16_Loop:
        ld1     {v10.16b}, [x1], x2         // vk0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_Dup_Inputs`

```

        cbz     x4, .LMlasConvSymDepthwiseKernelSize9_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_Exit`

```
        add     x9, x3, x2                  // x9 <---- Ouput1
        cbz     x4, .LMlasConvSymDepthwiseKernelSize9_Exit

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_Finish_Channels16_Loop`

```
        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSize...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_Loaded_Input`

```
        ldur    x19, [x0, #-8]
        b       .LMlasConvSymDepthwiseKernelSize9_Loaded_Input

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_OutputLoop`

```

.LMlasConvSymDepthwiseKernelSize9_OutputLoop:
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_SavedRegisters`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d14_d15,    128
        .equ  .LMlasConvSymDepthwiseKernelSize9_SavedRegisters,    144
        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_SavedRegisters_Neg`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_SavedRegisters,    144
        .equ  .LMlasConvSymDepthwiseKernelSize9_SavedRegisters_Neg, -144

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit`

```

        tbnz    x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LMlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_d10_d11`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d8_d9,      80
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d10_d11,    96
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_d12_d13`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d10_d11,    96
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d12_d13,    112
        ....
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_d14_d15`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d12_d13,    112
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d14_d15,    128
        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_d8_d9`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x27_x28,    64
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d8_d9,      80
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_x19_x20`

```
//
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x19_x20,    0
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_x21_x22`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x19_x20,    0
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
        .eq...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_x23_x24`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x23_x24,    32
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_x25_x26`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x23_x24,    32
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x25_x26,    48
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LMlasConvSymDepthwiseKernelSize9_backup_x27_x28`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x25_x26,    48
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x27_x28,    64
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `LSL`

```
.LMlasConvSymDepthwiseKernelSize9_Finish_Channels16_Loop:
        add     x3, x3, x2, LSL #1
        add     x9, x9, x2, LSL #1
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `layout`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ld1`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80          ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ld1r`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80          ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ldp`

```
.LMlasConvSymDepthwiseKernelSize9_OutputLoop:
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
        ldp     x22, x23, [x0, #-5...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ldr`

```

        ldr     x9, [x5, #.LConvSymDepthwisePostProcessParams_Bias]
        ldr     x8, [x5, #.LConvSymDepthwisePostProcessParams_Scale]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ldur`

```
        ldp     x26, x27, [x0, #-24]
        ldur    x28, [x0, #-8]

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `load`

```
        tbnz    x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LMlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `MlasConvSymDepthwiseKernelSize9Arm64S8S8`

```

        FUNCTION_ENTRY MlasConvSymDepthwiseKernelSize9Arm64S8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `MlasConvSymDepthwiseKernelSize9Arm64U8S8`

```

        FUNCTION_ENTRY MlasConvSymDepthwiseKernelSize9Arm64U8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `module`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `mov`

```
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80                // flip 0x80

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `movi`

```
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80                // flip 0x80

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `narrow`

```

        sqxtn   v16.4h, v16.4s              // +zp, narrow and combine
        sqxtn   v18.4h, v18.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `need`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `not`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `number`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## O

### `Ouput1`

```

        add     x9, x3, x2                  // x9 <---- Ouput1
        cbz     x4, .LMlasConvSymDepthwiseKernelSize9_Exit
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Output`

```

    Output (x3) - Supplies the address of the output buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Output0`

```
.LMlasConvSymDepthwiseKernelSize9_OutputLoop:
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
        ldp     x22, x23, [x0, #-5...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Output1`

```
.LMlasConvSymDepthwiseKernelSize9_Dup_Inputs:
        mov     x9, x3                      // Output1 <-- Output0
        mov     x10, x20
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `OutputCount`

```

    OutputCount (x4)- Supplies the number of image pixels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `operation`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `out0`

```
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `out1`

```
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `output`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `outs`

```
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64       // bias vacc 0-15 for outs
     ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## P

### `PostProcessParams`

```

        .equ  .LConvSymDepthwisePostProcessParams_Bias,            0
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Processed`

```

        eor     x8, x8, x8                  // Processed channels
        umov    x1, v12.D[0]                // filter
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `parameter`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `pixels`

```

    OutputCount (x4)- Supplies the number of image pixels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `point`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80          ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `post`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `process`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ptrs`

```
.LMlasConvSymDepthwiseKernelSize9_OutputLoop:
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
        ldp     x22, x23, [x0, #-5...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## Q

### `q10`

```
        eor     v23.16b, v23.16b, v5.16b
        ldr     q10, [x1]                   // vk8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q16`

```
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q17`

```
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q18`

```
        ld1     {v11.16b}, [x1], x2         // vk1
        ldr     q18, [x21, x8]              // out0 vi1
        ldr     q19, [x11, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q19`

```
        ldr     q18, [x21, x8]              // out0 vi1
        ldr     q19, [x11, x8]              // out1 vi1

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q20`

```

        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q21`

```
        smull2  v25.8h, v10.16b, v16.16b
        ldr     q21, [x12, x8]              // out1 vi2
        smull   v26.8h, v10.8b, v17.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q22`

```
        smull2  v27.8h, v10.16b, v17.16b
        ldr     q22, [x23, x8]              // out0 vi3
        smull   v28.8h, v11.8b, v18.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `q23`

```
        smull2  v29.8h, v11.16b, v18.16b
        ldr     q23, [x13, x8]              // out1 vi3
        smull   v30.8h, v11.8b, v19.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `quantized`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## R

### `Requantize`

```

        scvtf   v16.4s, v16.4s              // Requantize
        scvtf   v17.4s, v17.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `register`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `ret`

```
        ldp     x19, x20, [sp], #.LMlasConvSymDepthwiseKernelSize9_SavedRegisters
        ret

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `routine`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## S

### `Save`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_d14_d15,    128
        .equ  .LMlasConvSymDepthwiseKernelSize9_SavedRegisters,    144
        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Scale`

```
        .equ  .LConvSymDepthwisePostProcessParams_Bias,            0
        .equ  .LConvSymDepthwisePostProcessParams_Scale,           8
        .equ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `Supplies`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `s8s8`

```
    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for s8s8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `saddw`

```

        saddw   v16.4s, v6.4s, v24.4h       // dup acc for out1
        saddw2  v17.4s, v7.4s, v24.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `saddw2`

```
        saddw   v16.4s, v6.4s, v24.4h       // dup acc for out1
        saddw2  v17.4s, v7.4s, v24.8h
        saddw   v18.4s, v8.4s, v25.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `save`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `scale`

```
        tbnz    x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LMlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `scales`

```
        tbz     x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LDonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9
        ld1     {v1.4...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `scvtf`

```

        scvtf   v16.4s, v16.4s              // Requantize
        scvtf   v17.4s, v17.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `signed`

```

        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `size`

```
    operation with symmetrically quantized integer values for kernel
    size 9. ie, 3x3, 1x9, 9x1

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `smlal`

```

        smlal   v24.8h, v14.8b, v20.8b
        smlal2  v25.8h, v14.16b, v20.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `smlal2`

```
        smlal   v24.8h, v14.8b, v20.8b
        smlal2  v25.8h, v14.16b, v20.16b
        smlal   v26.8h, v14.8b, v21.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `smull`

```
        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `smull2`

```
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
        ldr     q21, [x12, x8]              // out1 vi2
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `sqadd`

```
        sqxtn2  v8.8h, v9.4s
        sqadd   v16.8h, v16.8h, v0.8h
        sqadd   v18.8h, v18.8h, v0.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `sqxtn`

```

        sqxtn   v16.4h, v16.4s              // +zp, narrow and combine
        sqxtn   v18.4h, v18.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `sqxtn2`

```
        sqxtn   v8.4h, v8.4s
        sqxtn2  v16.8h, v17.4s
        sqxtn2  v18.8h, v19.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `sqxtun`

```
        sqadd   v8.8h, v8.8h, v0.8h
        sqxtun  v16.8b, v16.8h
        sqxtun2 v16.16b, v18.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `sqxtun2`

```
        sqxtun  v16.8b, v16.8h
        sqxtun2 v16.16b, v18.8h
        sqxtun  v6.8b, v6.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `stp`

```

        stp     x19, x20, [sp, #.LMlasConvSymDepthwiseKernelSize9_SavedRegisters_Neg]!
        stp     x21, x22, [sp, #.LMlasConvSymDepthwiseKernelSi...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `sub`

```
        ldp     x22, x23, [x0, #-56]
        sub     x4, x4, #1
        ldp     x24, x25, [x0, #-40]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `symmetrically`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## T

### `This`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `tbnz`

```

        tbnz    x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LMlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `tbz`

```

        tbz     x6, #.LMLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, .LDonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9
        ld1     {v1....
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## U

### `u8s8`

```
    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for u8s8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `umov`

```
        eor     x8, x8, x8                  // Processed channels
        umov    x1, v12.D[0]                // filter
        umov    x5, v13.D[0]  ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `using`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     .LMlasConvSymDepthwiseKernelSiz...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v10`

```
.LMlasConvSymDepthwiseKernelSize9_Channels16_Loop:
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // o...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v11`

```
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64       // bias vacc 0-15 for outs
        ld1     {v11.16b}, [x1], x2         // vk1
        ld...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v12`

```
        add     x5, x5, #.LConvSymDepthwisePostProcessParams_ZeroPoint
        ins     v12.d[0], x1                // Filter
        ins     v13.d[0],...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v13`

```
        ins     v12.d[0], x1                // Filter
        ins     v13.d[0], x9                // Bias
        ins     v13.d[1], x8                ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v14`

```
        eor     v17.16b, v17.16b, v5.16b
        ld1     {v14.16b}, [x1], x2         // vk2
        eor     v18.16b, v18.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v15`

```
        smull   v26.8h, v10.8b, v17.8b
        ld1     {v15.16b}, [x1], x2         // vk3
        smull2  v27.8h, v10.16b, v17.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v16`

```

        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v17`

```
        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
        ld1     {v14.16b}, [x1], x2       ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v18`

```
        ld1     {v14.16b}, [x1], x2         // vk2
        eor     v18.16b, v18.16b, v5.16b
        eor     v19.16b, v19.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v19`

```
        eor     v18.16b, v18.16b, v5.16b
        eor     v19.16b, v19.16b, v5.16b

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v20`

```

        eor     v20.16b, v20.16b, v5.16b
        eor     v21.16b, v21.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v21`

```
        eor     v20.16b, v20.16b, v5.16b
        eor     v21.16b, v21.16b, v5.16b
        eor     v22.16b, v22.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v22`

```
        eor     v21.16b, v21.16b, v5.16b
        eor     v22.16b, v22.16b, v5.16b
        eor     v23.16b, v23.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v23`

```
        eor     v22.16b, v22.16b, v5.16b
        eor     v23.16b, v23.16b, v5.16b
        ld1     {v10.16b}, [x1], x2         // vk4
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v24`

```
        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v25`

```
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
        ldr     q21, [x12, x8]              // out1 vi2
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v26`

```
        ldr     q21, [x12, x8]              // out1 vi2
        smull   v26.8h, v10.8b, v17.8b
        ld1     {v15.16b}, [x1], x2         // vk3
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v27`

```
        ld1     {v15.16b}, [x1], x2         // vk3
        smull2  v27.8h, v10.16b, v17.16b
        ldr     q22, [x23, x8]              // out0 vi3
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v28`

```
        ldr     q22, [x23, x8]              // out0 vi3
        smull   v28.8h, v11.8b, v18.8b
        smull2  v29.8h, v11.16b, v18.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v29`

```
        smull   v28.8h, v11.8b, v18.8b
        smull2  v29.8h, v11.16b, v18.16b
        ldr     q23, [x13, x8]              // out1 vi3
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v30`

```
        ldr     q23, [x13, x8]              // out1 vi3
        smull   v30.8h, v11.8b, v19.8b
        smull2  v31.8h, v11.16b, v19.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `v31`

```
        smull   v30.8h, v11.8b, v19.8b
        smull2  v31.8h, v11.16b, v19.16b

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vacc`

```
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64       // bias vacc 0-15 for outs
     ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `value`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `values`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi0`

```
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi1`

```
        ld1     {v11.16b}, [x1], x2         // vk1
        ldr     q18, [x21, x8]              // out0 vi1
        ldr     q19, [x11, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi2`

```

        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi3`

```
        smull2  v27.8h, v10.16b, v17.16b
        ldr     q22, [x23, x8]              // out0 vi3
        smull   v28.8h, v11.8b, v18.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi4`

```

        ldr     q20, [x24, x8]              // out0 vi4
        saddw   v6.4s, v6.4s, v26.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi5`

```
        saddw2  v9.4s, v9.4s, v27.8h
        ldr     q22, [x25, x8]              // out0 vi5
        saddw   v16.4s, v16.4s, v28.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi6`

```

        ldr     q20, [x26, x8]              // out0 vi6
        ldr     q21, [x16, x8]              // out1 vi6
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi7`

```
        ldr     q21, [x16, x8]              // out1 vi6
        ldr     q22, [x27, x8]              // out0 vi7
        ldr     q23, [x17, x8]        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vi8`

```
        saddw2  v19.4s, v19.4s, v25.8h
        ldr     q20, [x28, x8]              // out0 vi8
        saddw   v6.4s, v6.4s, v26.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk0`

```
.LMlasConvSymDepthwiseKernelSize9_Channels16_Loop:
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // o...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk1`

```
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64       // bias vacc 0-15 for outs
        ld1     {v11.16b}, [x1], x2         // vk1
        ld...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk2`

```
        eor     v17.16b, v17.16b, v5.16b
        ld1     {v14.16b}, [x1], x2         // vk2
        eor     v18.16b, v18.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk3`

```
        smull   v26.8h, v10.8b, v17.8b
        ld1     {v15.16b}, [x1], x2         // vk3
        smull2  v27.8h, v10.16b, v17.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk4`

```
        eor     v23.16b, v23.16b, v5.16b
        ld1     {v10.16b}, [x1], x2         // vk4

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk5`

```
        smlal2  v31.8h, v15.16b, v23.16b
        ld1     {v11.16b}, [x1], x2         // vk5

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk6`

```
        saddw2  v19.4s, v19.4s, v29.8h
        ld1     {v14.16b}, [x1], x2         // vk6

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk7`

```
        eor     v23.16b, v23.16b, v5.16b
        ld1     {v15.16b}, [x1], x2         // vk7
        saddw   v8.4s, v8.4s, v31.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `vk8`

```
        eor     v23.16b, v23.16b, v5.16b
        ldr     q10, [x1]                   // vk8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## W

### `with`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## X

### `x10`

```
        cbz     x4, .LMlasConvSymDepthwiseKernelSize9_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp    ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x11`

```
        cbz     x4, .LMlasConvSymDepthwiseKernelSize9_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp    ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x12`

```
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp     x12, x13, [x0, #-56]
        sub     x4, x4, #1
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x13`

```
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp     x12, x13, [x0, #-56]
        sub     x4, x4, #1
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x14`

```
        sub     x4, x4, #1
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x15`

```
        sub     x4, x4, #1
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x16`

```
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
        ldur    x19, [x0, #-8]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x17`

```
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
        ldur    x19, [x0, #-8]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x19`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x20`

```
//
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x19_x20,    0
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x21`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x19_x20,    0
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
        .eq...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x22`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x19_x20,    0
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
        .eq...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x23`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x23_x24,    32
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x24`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x21_x22,    16
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x23_x24,    32
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x25`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x23_x24,    32
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x25_x26,    48
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x26`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x23_x24,    32
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x25_x26,    48
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x27`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x25_x26,    48
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x27_x28,    64
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x28`

```
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x25_x26,    48
        .equ  .LMlasConvSymDepthwiseKernelSize9_backup_x27_x28,    64
        .e...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)

### `x30`

```
//
// Stack frame layout for the depthwise conv kernel. d8-d15, x19-x30 need save
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


## Z

### `zero`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // zero point
        movi    v5.16b, #0x80          ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
