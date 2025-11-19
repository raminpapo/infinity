# Keywords Index: DepthwiseQConvKernelSize9Neon.asm

**Source:** `third_party/mlas/lib/arm64/DepthwiseQConvKernelSize9Neon.asm`
**Total Keywords:** 262

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `acc`

```
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64         // bias vacc 0-15 for outs
   ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `add`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `additional`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `address`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `and`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `asm`

```

    DepthwiseQConvKernelSize9Neon.asm

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## B

### `Bias`

```

#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `beginning`

```
        add     x8, x8, #16
        umov    x1, v12.d[0]                // filter's beginning
        cmp     x8, x2
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `bhs`

```
        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9_...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `bias`

```
        umov    x1, v12.d[0]                // filter
        umov    x5, v13.d[0]                // bias
        umov    x7, v13.d[1]                ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `blo`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `block`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `buffer`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## C

### `Channels`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_Bias`

```

#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_Scale`

```
#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
#define  ConvSymDepthwisePos...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_ZeroPoint`

```
#define  ConvSymDepthwisePostProcessParams_Scale           8
#define  ConvSymDepthwisePostProcessParams_ZeroPoint       24

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `cbnz`

```
        add     x9, x9, x2, LSL #1
        cbnz    x4, MlasConvSymDepthwiseKernelSize9_OutputLoop

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `cbz`

```
        add     x9, x3, x2                   // x9 <---- Ouput1, x3 is Ouput0
        cbz     x4, MlasConvSymDepthwiseKernelSize9_Exit

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `channels`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `cmp`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `combine`

```

        sqxtn   v16.4h, v16.4s              // +zp, narrow and combine
        sqxtn   v18.4h, v18.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `compute`

```

    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for U8S8.
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `controlling`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `conv`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `convolution`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `count`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## D

### `DepthwiseQConvKernelSize9Neon`

```

    DepthwiseQConvKernelSize9Neon.asm

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `DonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9`

```
        ldr     q23, [x17, x8]              // out1 vi7
        tbz     x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, DonePerChannelScaleLoad_M...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `DonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9S8S8`

```
        ldr     q23, [x17, x8]              // out1 vi7
        tbz     x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, DonePerChannelScaleLoad_M...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `d10`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d8_d9      80
#define  MlasConvSymDepthwiseKernelSize9_backup_d10_d11    96
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `d11`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d8_d9      80
#define  MlasConvSymDepthwiseKernelSize9_backup_d10_d11    96
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `d12`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d10_d11    96
#define  MlasConvSymDepthwiseKernelSize9_backup_d12_d13    112
#define  MlasConvSymDepth...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `d13`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d10_d11    96
#define  MlasConvSymDepthwiseKernelSize9_backup_d12_d13    112
#define  MlasConvSymDepth...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `d14`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d12_d13    112
#define  MlasConvSymDepthwiseKernelSize9_backup_d14_d15    128
#define  MlasConvSymDept...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `d15`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `define`

```

#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `depthwise`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `down`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `dup`

```
        tbnz    x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, MlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s}, [...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasConvSymDepthwiseKernelSize9Arm64U8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
MlasConvSymDepthwiseKernelSize9_Exit
        EPILOG_RESTORE_REG_PAIR      d14, d15, #MlasConvSymDepthwiseKernelSize9_backup_d14_d15
        EPILOG_RES...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR      x19, x20, #MlasConvSymDepthwiseKernelSize9_SavedRegisters !
        EPILOG_RETURN

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `eor`

```

        eor     x8, x8, x8                  // Processed channels
        umov    x1, v12.d[0]                // filter
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## F

### `Filter`

```

    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `fcvtns`

```

        fcvtns  v16.4s, v16.4s
        fcvtns  v17.4s, v17.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `filter`

```

    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `flags`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `fmul`

```

        fmul     v16.4s, v16.4s, v1.4s
        fmul     v17.4s, v17.4s, v2.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `for`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## H

### `here`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## I

### `Input`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `image`

```

    OutputCount (x4)- Supplies the number of image pixels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `implements`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `indirection`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `inner`

```

    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for U8S8.
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `input`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ins`

```
        add     x5, x5, #ConvSymDepthwisePostProcessParams_ZeroPoint
        ins     v12.d[0], x1                // Filter
        ins     v13.d[0], x...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `int8`

```

        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `integer`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## K

### `KernelFlags`

```

    KernelFlags (x6) - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `kernel`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConvSymDepthwiseKernelSize9Arm64U8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConvSymDepthwiseKernelSize9Arm64U8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `LSL`

```
MlasConvSymDepthwiseKernelSize9_Finish_Channels16_Loop
        add     x3, x3, x2, LSL #1
        add     x9, x9, x2, LSL #1
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ld1`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        mo...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ld1r`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        mo...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ldp`

```
MlasConvSymDepthwiseKernelSize9_OutputLoop
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
        ldp     x22, x23, [x0, #-56]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ldr`

```

        ldr     x9, [x5, #ConvSymDepthwisePostProcessParams_Bias]
        ldr     x8, [x5, #ConvSymDepthwisePostProcessParams_Scale]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ldur`

```
        ldp     x26, x27, [x0, #-24]
        ldur    x28, [x0, #-8]

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `load`

```
        tbnz    x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, MlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s}, [...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX`

```

#define  MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX    1

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9Arm64S8S8`

```

        LEAF_ENTRY MlasConvSymDepthwiseKernelSize9Arm64S8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9Arm64U8S8`

```

        LEAF_ENTRY MlasConvSymDepthwiseKernelSize9Arm64U8S8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_Channels16_Loop`

```

MlasConvSymDepthwiseKernelSize9S8S8_Channels16_Loop
        ld1     {v10.16b}, [x1], x2         // vk0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_Dup_Inputs`

```

        cbz     x4, MlasConvSymDepthwiseKernelSize9S8S8_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_Exit`

```
        add     x9, x3, x2                   // x9 <---- Ouput1, x3 is Ouput0
        cbz     x4, MlasConvSymDepthwiseKernelSize9S8S8_Exit

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_Finish_Channels16_Loop`

```
        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9S...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_Loaded_Input`

```
        ldur    x19, [x0, #-8]
        b       MlasConvSymDepthwiseKernelSize9S8S8_Loaded_Input

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_OutputLoop`

```

MlasConvSymDepthwiseKernelSize9S8S8_OutputLoop
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9S8S8_SkipPerTensorScaleInit`

```

        tbnz    x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, MlasConvSymDepthwiseKernelSize9S8S8_SkipPerTensorScaleInit
        ld1r    {v1.4...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_Channels16_Loop`

```

MlasConvSymDepthwiseKernelSize9_Channels16_Loop
        ld1     {v10.16b}, [x1], x2         // vk0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_Dup_Inputs`

```

        cbz     x4, MlasConvSymDepthwiseKernelSize9_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_Exit`

```
        add     x9, x3, x2                   // x9 <---- Ouput1, x3 is Ouput0
        cbz     x4, MlasConvSymDepthwiseKernelSize9_Exit

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_Finish_Channels16_Loop`

```
        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9_...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_Loaded_Input`

```
        ldur    x19, [x0, #-8]
        b       MlasConvSymDepthwiseKernelSize9_Loaded_Input

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_OutputLoop`

```

MlasConvSymDepthwiseKernelSize9_OutputLoop
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_SavedRegisters`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d14_d15    128
#define  MlasConvSymDepthwiseKernelSize9_SavedRegisters    144
#define  MlasConvSymDept...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_SavedRegisters_Neg`

```
#define  MlasConvSymDepthwiseKernelSize9_SavedRegisters    144
#define  MlasConvSymDepthwiseKernelSize9_SavedRegisters_Neg -144

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit`

```

        tbnz    x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, MlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s}, ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_d10_d11`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d8_d9      80
#define  MlasConvSymDepthwiseKernelSize9_backup_d10_d11    96
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_d12_d13`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d10_d11    96
#define  MlasConvSymDepthwiseKernelSize9_backup_d12_d13    112
#define  MlasConvSymDepth...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_d14_d15`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d12_d13    112
#define  MlasConvSymDepthwiseKernelSize9_backup_d14_d15    128
#define  MlasConvSymDept...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_d8_d9`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x27_x28    64
#define  MlasConvSymDepthwiseKernelSize9_backup_d8_d9      80
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_x19_x20`

```

#define  MlasConvSymDepthwiseKernelSize9_backup_x19_x20    0
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_x21_x22`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x19_x20    0
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
#define  MlasConvSymDepthwi...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_x23_x24`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
#define  MlasConvSymDepthwiseKernelSize9_backup_x23_x24    32
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_x25_x26`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x23_x24    32
#define  MlasConvSymDepthwiseKernelSize9_backup_x25_x26    48
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `MlasConvSymDepthwiseKernelSize9_backup_x27_x28`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x25_x26    48
#define  MlasConvSymDepthwiseKernelSize9_backup_x27_x28    64
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `module`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `mov`

```
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        movi    v5.16b, #0x80

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `movi`

```
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        movi    v5.16b, #0x80

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `narrow`

```

        sqxtn   v16.4h, v16.4s              // +zp, narrow and combine
        sqxtn   v18.4h, v18.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `need`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `not`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `number`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## O

### `Ouput0`

```

        add     x9, x3, x2                   // x9 <---- Ouput1, x3 is Ouput0
        cbz     x4, MlasConvSymDepthwiseKernelSize9_Exit
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Ouput1`

```

        add     x9, x3, x2                   // x9 <---- Ouput1, x3 is Ouput0
        cbz     x4, MlasConvSymDepthwiseKernelSize9_Exit
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Output`

```

    Output (x3) - Supplies the address of the output buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Output0`

```
MlasConvSymDepthwiseKernelSize9_OutputLoop
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
        ldp     x22, x23, [x0, #-56]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Output1`

```
MlasConvSymDepthwiseKernelSize9_Dup_Inputs
        mov     x9, x3                      // Output1 <-- Output0
        mov     x10, x20
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `OutputCount`

```

    OutputCount (x4)- Supplies the number of image pixels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `one`

```

    None.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `operation`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `out0`

```
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `out1`

```
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `output`

```

    Channels (x2) - Supplies the number of input and output channels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `outs`

```
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64         // bias vacc 0-15 for outs
   ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## P

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR      x19, x20, #MlasConvSymDepthwiseKernelSize9_SavedRegisters_Neg !
        PROLOG_SAVE_REG_PAIR      x21, x22, #MlasCo...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `PostProcessParams`

```

#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Processed`

```

        eor     x8, x8, x8                  // Processed channels
        umov    x1, v12.d[0]                // filter
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `parameter`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `pixels`

```

    OutputCount (x4)- Supplies the number of image pixels.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `point`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        mo...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `post`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `preserved`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `process`

```

    PostProcessParams (x5) - Supplies the address of the post process parameter block.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `ptrs`

```
MlasConvSymDepthwiseKernelSize9_OutputLoop
        ldp     x20, x21, [x0], #72         // input ptrs for Output0
        ldp     x22, x23, [x0, #-56]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## Q

### `q10`

```
        eor     v23.16b, v23.16b, v5.16b
        ldr     q10, [x1]                   // vk8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q16`

```
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q17`

```
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q18`

```
        ld1     {v11.16b}, [x1], x2         // vk1
        ldr     q18, [x21, x8]              // out0 vi1
        ldr     q19, [x11, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q19`

```
        ldr     q18, [x21, x8]              // out0 vi1
        ldr     q19, [x11, x8]              // out1 vi1

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q20`

```

        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q21`

```
        smull2  v25.8h, v10.16b, v16.16b
        ldr     q21, [x12, x8]              // out1 vi2
        smull   v26.8h, v10.8b, v17.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q22`

```
        smull2  v27.8h, v10.16b, v17.16b
        ldr     q22, [x23, x8]              // out0 vi3
        smull   v28.8h, v11.8b, v18.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `q23`

```
        smull2  v29.8h, v11.16b, v18.16b
        ldr     q23, [x13, x8]              // out1 vi3
        smull   v30.8h, v11.8b, v19.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `quantized`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## R

### `Requantize`

```

        scvtf    v16.4s, v16.4s             // Requantize
        scvtf    v17.4s, v17.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `register`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `routine`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## S

### `S8S8`

```
    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for S8S8.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Save`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_d14_d15    128
#define  MlasConvSymDepthwiseKernelSize9_SavedRegisters    144
#define  MlasConvSymDept...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Scale`

```
#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
#define  ConvSymDepthwisePos...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Stack`

```
//
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `Supplies`

```

    Input (x0) - Supplies the address of the indirection buffer.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `saddw`

```

        saddw   v16.4s, v6.4s, v24.4h       // dup acc for out1
        saddw2  v17.4s, v7.4s, v24.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `saddw2`

```
        saddw   v16.4s, v6.4s, v24.4h       // dup acc for out1
        saddw2  v17.4s, v7.4s, v24.8h
        saddw   v18.4s, v8.4s, v25.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `scale`

```
        tbnz    x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, MlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s}, [...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `scales`

```
        tbz     x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, DonePerChannelScaleLoad_MlasConvSymDepthwiseKernelSize9
        ld1     {v1.4s, v...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `scvtf`

```

        scvtf    v16.4s, v16.4s             // Requantize
        scvtf    v17.4s, v17.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `signed`

```

        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `size`

```
    operation with symmetrically quantized integer values for kernel
    size 9. ie, 3x3, 1x9, 9x1

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `smlal`

```

        smlal   v24.8h, v14.8b, v20.8b
        smlal2  v25.8h, v14.16b, v20.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `smlal2`

```
        smlal   v24.8h, v14.8b, v20.8b
        smlal2  v25.8h, v14.16b, v20.16b
        smlal   v26.8h, v14.8b, v21.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `smull`

```
        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `smull2`

```
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
        ldr     q21, [x12, x8]              // out1 vi2
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `sqadd`

```
        sqxtn2  v8.8h, v9.4s
        sqadd   v16.8h, v16.8h, v0.8h
        sqadd   v18.8h, v18.8h, v0.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `sqxtn`

```

        sqxtn   v16.4h, v16.4s              // +zp, narrow and combine
        sqxtn   v18.4h, v18.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `sqxtn2`

```
        sqxtn   v8.4h, v8.4s
        sqxtn2  v16.8h, v17.4s
        sqxtn2  v18.8h, v19.4s
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `sqxtun`

```
        sqadd   v8.8h, v8.8h, v0.8h
        sqxtun  v16.8b, v16.8h
        sqxtun2 v16.16b, v18.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `sqxtun2`

```
        sqxtun  v16.8b, v16.8h
        sqxtun2 v16.16b, v18.8h
        sqxtun  v6.8b, v6.8h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `sub`

```
        ldp     x22, x23, [x0, #-56]
        sub     x4, x4, #1
        ldp     x24, x25, [x0, #-40]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `symmetrically`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `This`

```

    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `tbnz`

```

        tbnz    x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, MlasConvSymDepthwiseKernelSize9_SkipPerTensorScaleInit
        ld1r    {v1.4s}, ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `tbz`

```
        ldr     q23, [x17, x8]              // out1 vi7
        tbz     x6, #MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE_BIT_INDEX, DonePerChannelScaleLoad_M...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## U

### `U8S8`

```
    This routine is the inner kernel to compute a depthwise quantized convolution
    on kernel size 9 for U8S8.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `umov`

```
        eor     x8, x8, x8                  // Processed channels
        umov    x1, v12.d[0]                // filter
        umov    x5, v13.d[0]  ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `used`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `using`

```

        cmp     x8, x2                      // Save one register by not using count down to zero here
        bhs     MlasConvSymDepthwiseKernelSize9...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v10`

```
MlasConvSymDepthwiseKernelSize9_Channels16_Loop
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v11`

```
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64         // bias vacc 0-15 for outs
        ld1     {v11.16b}, [x1], x2         // vk1
        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v12`

```
        add     x5, x5, #ConvSymDepthwisePostProcessParams_ZeroPoint
        ins     v12.d[0], x1                // Filter
        ins     v13.d[0], x...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v13`

```
        ins     v12.d[0], x1                // Filter
        ins     v13.d[0], x9                // Bias
        ins     v13.d[1], x8                ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v14`

```
        eor     v17.16b, v17.16b, v5.16b
        ld1     {v14.16b}, [x1], x2         // vk2
        eor     v18.16b, v18.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v15`

```
        smull   v26.8h, v10.8b, v17.8b
        ld1     {v15.16b}, [x1], x2         // vk3
        smull2  v27.8h, v10.16b, v17.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v16`

```

        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v17`

```
        eor     v16.16b, v16.16b, v5.16b    // -128 to signed int8
        eor     v17.16b, v17.16b, v5.16b
        ld1     {v14.16b}, [x1], x2       ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v18`

```
        ld1     {v14.16b}, [x1], x2         // vk2
        eor     v18.16b, v18.16b, v5.16b
        eor     v19.16b, v19.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v19`

```
        eor     v18.16b, v18.16b, v5.16b
        eor     v19.16b, v19.16b, v5.16b

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v20`

```

        eor     v20.16b, v20.16b, v5.16b
        eor     v21.16b, v21.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v21`

```
        eor     v20.16b, v20.16b, v5.16b
        eor     v21.16b, v21.16b, v5.16b
        eor     v22.16b, v22.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v22`

```
        eor     v21.16b, v21.16b, v5.16b
        eor     v22.16b, v22.16b, v5.16b
        eor     v23.16b, v23.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v23`

```
        eor     v22.16b, v22.16b, v5.16b
        eor     v23.16b, v23.16b, v5.16b
        ld1     {v10.16b}, [x1], x2         // vk4
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v24`

```
        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v25`

```
        smull   v24.8h, v10.8b, v16.8b
        smull2  v25.8h, v10.16b, v16.16b
        ldr     q21, [x12, x8]              // out1 vi2
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v26`

```
        ldr     q21, [x12, x8]              // out1 vi2
        smull   v26.8h, v10.8b, v17.8b
        ld1     {v15.16b}, [x1], x2         // vk3
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v27`

```
        ld1     {v15.16b}, [x1], x2         // vk3
        smull2  v27.8h, v10.16b, v17.16b
        ldr     q22, [x23, x8]              // out0 vi3
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v28`

```
        ldr     q22, [x23, x8]              // out0 vi3
        smull   v28.8h, v11.8b, v18.8b
        smull2  v29.8h, v11.16b, v18.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v29`

```
        smull   v28.8h, v11.8b, v18.8b
        smull2  v29.8h, v11.16b, v18.16b
        ldr     q23, [x13, x8]              // out1 vi3
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v30`

```
        ldr     q23, [x13, x8]              // out1 vi3
        smull   v30.8h, v11.8b, v19.8b
        smull2  v31.8h, v11.16b, v19.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `v31`

```
        smull   v30.8h, v11.8b, v19.8b
        smull2  v31.8h, v11.16b, v19.16b

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vacc`

```
        ldr     q17, [x10, x8]              // out1 vi0
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64         // bias vacc 0-15 for outs
   ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `value`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `values`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vector`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        mo...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi0`

```
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0 vi0
        ldr     q17, [x10, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi1`

```
        ld1     {v11.16b}, [x1], x2         // vk1
        ldr     q18, [x21, x8]              // out0 vi1
        ldr     q19, [x11, x8]             ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi2`

```

        ldr     q20, [x22, x8]              // out0 vi2
        smull   v24.8h, v10.8b, v16.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi3`

```
        smull2  v27.8h, v10.16b, v17.16b
        ldr     q22, [x23, x8]              // out0 vi3
        smull   v28.8h, v11.8b, v18.8b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi4`

```

        ldr     q20, [x24, x8]              // out0 vi4
        saddw   v6.4s, v6.4s, v26.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi5`

```
        saddw2  v9.4s, v9.4s, v27.8h
        ldr     q22, [x25, x8]              // out0 vi5
        saddw   v16.4s, v16.4s, v28.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi6`

```

        ldr     q20, [x26, x8]              // out0 vi6
        ldr     q21, [x16, x8]              // out1 vi6
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi7`

```
        ldr     q21, [x16, x8]              // out1 vi6
        ldr     q22, [x27, x8]              // out0 vi7
        ldr     q23, [x17, x8]        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vi8`

```
        saddw2  v19.4s, v19.4s, v25.8h
        ldr     q20, [x28, x8]              // out0 vi8
        saddw   v6.4s, v6.4s, v26.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk0`

```
MlasConvSymDepthwiseKernelSize9_Channels16_Loop
        ld1     {v10.16b}, [x1], x2         // vk0
        ldr     q16, [x20, x8]              // out0...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk1`

```
        ld1     {v6.4s, v7.4s, v8.4s, v9.4s}, [x5], #64         // bias vacc 0-15 for outs
        ld1     {v11.16b}, [x1], x2         // vk1
        ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk2`

```
        eor     v17.16b, v17.16b, v5.16b
        ld1     {v14.16b}, [x1], x2         // vk2
        eor     v18.16b, v18.16b, v5.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk3`

```
        smull   v26.8h, v10.8b, v17.8b
        ld1     {v15.16b}, [x1], x2         // vk3
        smull2  v27.8h, v10.16b, v17.16b
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk4`

```
        eor     v23.16b, v23.16b, v5.16b
        ld1     {v10.16b}, [x1], x2         // vk4

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk5`

```
        smlal2  v31.8h, v15.16b, v23.16b
        ld1     {v11.16b}, [x1], x2         // vk5

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk6`

```
        saddw2  v19.4s, v19.4s, v29.8h
        ld1     {v14.16b}, [x1], x2         // vk6

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk7`

```
        eor     v23.16b, v23.16b, v5.16b
        ld1     {v15.16b}, [x1], x2         // vk7
        saddw   v8.4s, v8.4s, v31.4h
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `vk8`

```
        eor     v23.16b, v23.16b, v5.16b
        ldr     q10, [x1]                   // vk8

```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## W

### `with`

```
    This module implements the routine for the depthwise convolution
    operation with symmetrically quantized integer values for kernel
    size 9. ...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## X

### `x10`

```
        cbz     x4, MlasConvSymDepthwiseKernelSize9_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp     x...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x11`

```
        cbz     x4, MlasConvSymDepthwiseKernelSize9_Dup_Inputs
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp     x...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x12`

```
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp     x12, x13, [x0, #-56]
        sub     x4, x4, #1
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x13`

```
        ldp     x10, x11, [x0], #72         // input ptrs for Output0
        ldp     x12, x13, [x0, #-56]
        sub     x4, x4, #1
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x14`

```
        sub     x4, x4, #1
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x15`

```
        sub     x4, x4, #1
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x16`

```
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
        ldur    x19, [x0, #-8]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x17`

```
        ldp     x14, x15, [x0, #-40]
        ldp     x16, x17, [x0, #-24]
        ldur    x19, [x0, #-8]
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x19`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x20`

```

#define  MlasConvSymDepthwiseKernelSize9_backup_x19_x20    0
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x21`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x19_x20    0
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
#define  MlasConvSymDepthwi...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x22`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x19_x20    0
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
#define  MlasConvSymDepthwi...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x23`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
#define  MlasConvSymDepthwiseKernelSize9_backup_x23_x24    32
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x24`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x21_x22    16
#define  MlasConvSymDepthwiseKernelSize9_backup_x23_x24    32
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x25`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x23_x24    32
#define  MlasConvSymDepthwiseKernelSize9_backup_x25_x26    48
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x26`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x23_x24    32
#define  MlasConvSymDepthwiseKernelSize9_backup_x25_x26    48
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x27`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x25_x26    48
#define  MlasConvSymDepthwiseKernelSize9_backup_x27_x28    64
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x28`

```
#define  MlasConvSymDepthwiseKernelSize9_backup_x25_x26    48
#define  MlasConvSymDepthwiseKernelSize9_backup_x27_x28    64
#define  MlasConvSymDepthw...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)

### `x30`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


## Z

### `zero`

```
        ins     v13.d[1], x8                // Scale
        ld1r    {v0.8h}, [x5]               // v0.8h <--- vector for output zero point
        mo...
```

[↑ Back to docs](DepthwiseQConvKernelSize9Neon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
