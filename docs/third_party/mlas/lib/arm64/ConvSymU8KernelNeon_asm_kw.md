# Keywords Index: ConvSymU8KernelNeon.asm

**Source:** `third_party/mlas/lib/arm64/ConvSymU8KernelNeon.asm`
**Total Keywords:** 255

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `AccumulatorsToFloat`

```
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `accumulators`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `add`

```

    Input (x0) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `additional`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `addp`

```
AccumulatorsToFloat
        addp    v16.4s,v16.4s,v18.4s
        addp    v20.4s,v20.4s,v22.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `address`

```

    Input (x0) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `advance`

```
        cmp     x7,2                    // test if OutputCount < 2
        add     x0,x0,8                 // indirect A advance to next pointer, prep...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `are`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `asm`

```

    ConvSymU8KernelNeon.asm

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## B

### `BlockLoopEpilogue`

```
        ldr     d7,[x15],8
        blo     BlockLoopEpilogue       // need 32 input channel for full unrolled loop

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `BlockLoopPrologue`

```
        add     x15,x0,x16              // x15 -> A1 = A0 + input channels
        b       BlockLoopPrologue

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Blockloop`

```

Blockloop
        eor     v0.8b,v0.8b,v12.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `BroadcastScaleValue`

```
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale ve...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `batches`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `beq`

```
        ldr     d5,[x1,8]
        beq     InputIndirection

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `bias`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `bic`

```
        csel    x5,x2,x5,lo             // if OutputCount < 2  c1 = c0
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumul...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `blo`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `block`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `buffer`

```

    Input (x0) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## C

### `ChannelCount`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Channels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymFrame_KernelFlags`

```
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_SavedRegisters
#define     ConvSymFrame_KernelFlags          8 + ConvSymFrame_SavedRegi...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymFrame_PostProcessParams`

```
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_Saved...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymFrame_SavedNeonRegisters`

```
//
#define     ConvSymFrame_SavedNeonRegisters   (8 * 8)
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymFrame_SavedRegisters`

```
#define     ConvSymFrame_SavedNeonRegisters   (8 * 8)
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
#define     Co...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Bias`

```

#define     ConvSymPostProcessParams_Bias      0
#define     ConvSymPostProcessParams_Scale     8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Max`

```
#define     ConvSymPostProcessParams_Min       16
#define     ConvSymPostProcessParams_Max       20
#define     ConvSymPostProcessParams_ZeroPoint 24
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Min`

```
#define     ConvSymPostProcessParams_Scale     8
#define     ConvSymPostProcessParams_Min       16
#define     ConvSymPostProcessParams_Max       20
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Scale`

```
#define     ConvSymPostProcessParams_Bias      0
#define     ConvSymPostProcessParams_Scale     8
#define     ConvSymPostProcessParams_Min       16
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_ZeroPoint`

```
#define     ConvSymPostProcessParams_Max       20
#define     ConvSymPostProcessParams_ZeroPoint 24

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ConvSymU8KernelNeon`

```

    ConvSymU8KernelNeon.asm

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `channel`

```

    InputChannels (x4) - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `channels`

```

    InputChannels (x4) - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `clear`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `cmp`

```
        ldr     x12,[x8,#ConvSymPostProcessParams_Scale]
        cmp     x7,2                    // if OutputCount < 2
        add     x5,x2,x5       ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `compute`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `controlling`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `convert`

```
        addp    v3.4s,v25.4s,v29.4s
        scvtf   v0.4s,v0.4s             // convert to float
        scvtf   v1.4s,v1.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `convolution`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `count`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `csel`

```
        add     x4,x4,7                 // kc = (kc + 7) & ~7
        csel    x5,x2,x5,lo             // if OutputCount < 2  c1 = c0
        bic     x...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `d10`

```
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `d11`

```
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `d12`

```
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `d13`

```
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `d14`

```
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
        mov     x9,x3                   // save kernel size
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `d15`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `deep`

```
        movi    v12.8b,128
        blo     InputChannel8           // less than 16 deep, no unroll

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `define`

```

#define     MLAS_CONV_SYM_FLAG_INPUT_DIRECT      1
#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `directly`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `dup`

```
        fcvtns  v1.4s,v1.4s
        dup     v9.8h,w11
        fcvtns  v2.4s,v2.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## E

### `END`

```

        NESTED_END MlasConvSymU8KernelNeon

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
ExitKernel
        EPILOG_RESTORE_REG_PAIR  d14,d15,#48
        EPILOG_RESTORE_REG_PAIR  d12,d13,#32
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR  d8,d9,#64!
        EPILOG_RETURN

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Each`

```
// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output cha...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Every`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ExitKernel`

```

ExitKernel
        EPILOG_RESTORE_REG_PAIR  d14,d15,#48
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `either`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `elements`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `eor`

```
Blockloop
        eor     v0.8b,v0.8b,v12.8b
        eor     v1.8b,v1.8b,v12.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## F

### `Filter`

```

    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `fcvtns`

```
        fmul    v3.4s,v3.4s,v5.4s
        fcvtns  v0.4s,v0.4s             // convert to int
        fcvtns  v1.4s,v1.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `filter`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `flags`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `float`

```
        addp    v3.4s,v25.4s,v29.4s
        scvtf   v0.4s,v0.4s             // convert to float
        scvtf   v1.4s,v1.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `fmul`

```
        scvtf   v3.4s,v3.4s
        fmul    v0.4s,v0.4s,v4.4s       // multiply by scale
        fmul    v1.4s,v1.4s,v5.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `for`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `from`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `full`

```
        ldr     d7,[x15],8
        blo     BlockLoopEpilogue       // need 32 input channel for full unrolled loop

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## G

### `greater`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `grouped`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## I

### `Input`

```

    Input (x0) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `InputChannel8`

```
        movi    v12.8b,128
        blo     InputChannel8           // less than 16 deep, no unroll

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `InputChannels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `InputDirect`

```

InputDirect
        mov     x13,x0                  // x13 -> A0
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `InputIndirection`

```
        ldr     d5,[x1,8]
        beq     InputIndirection

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `implementation`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `implements`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `indirect`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `indirection`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `init`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `inner`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `input`

```

    Input (x0) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `int`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `int8`

```
        sqadd   v2.8h,v2.8h,v9.8h
        sqxtun  v0.8b,v0.8h             // shorten to int8
        sqxtun2 v0.16b,v2.8h
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `integer`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `iteration`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## K

### `KernelFlags`

```
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_SavedRegisters
#define     ConvSymFrame_KernelFlags          8 + ConvSymFrame_SavedRegi...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `KernelSize`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `KernelSizeLoop`

```

KernelSizeLoop

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `kernel`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Load`

```

        // Load next 2 A pointers
        tst     w10,#MLAS_CONV_SYM_FLAG_INPUT_DIRECT
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ld1`

```
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ld1r`

```
BroadcastScaleValue
        ld1r    {v4.4s},[x12]           // load scale Value
        mov     v5.16b, v4.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ldc`

```
        cmp     x7,2                    // if OutputCount < 2
        add     x5,x2,x5                // c1 = c0 + ldc
        add     x4,x4,7        ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ldp`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG_PAIR  d8,d9,#-64!
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_NOP    ldrb    w10,[sp,...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `ldrb`

```
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `length`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `less`

```
        movi    v12.8b,128
        blo     InputChannel8           // less than 16 deep, no unroll

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `load`

```
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `loop`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `loops`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `lsl`

```
        blo     SkipLoadA1
        ldr     x15,[x0,x3,lsl#3]       // x15 -> A1
SkipLoadA1
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

#define     MLAS_CONV_SYM_FLAG_INPUT_DIRECT      1
#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
#define     MLAS_CONV_SYM_FLAG_INPUT_DIRECT      1
#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `MlasConvSymU8KernelNeon`

```
--*/
        NESTED_ENTRY MlasConvSymU8KernelNeon

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `module`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `mov`

```
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
        mov     x9,x3                   // save kernel size
        ldr     x11,[x8,#ConvSymPostProcessParam...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `movi`

```
        subs    x14,x4,16               // input channel - 16
        movi    v12.8b,128
        blo     InputChannel8           // less than 16 deep,...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `multiple`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `multiply`

```
        scvtf   v3.4s,v3.4s
        fmul    v0.4s,v0.4s,v4.4s       // multiply by scale
        fmul    v1.4s,v1.4s,v5.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasConvSymU8KernelNeon

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `NESTED_ENTRY`

```
--*/
        NESTED_ENTRY MlasConvSymU8KernelNeon

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Nested`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `need`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `next`

```

        // Load next 2 A pointers
        tst     w10,#MLAS_CONV_SYM_FLAG_INPUT_DIRECT
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `number`

```

    InputChannels (x4) - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## O

### `Output`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `OutputChannels`

```

    OutputChannels (x5) - Supplies the number of output channels.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `OutputCount`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `operation`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `output`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `outter`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## P

### `PROLOG_NOP`

```
        PROLOG_SAVE_REG_PAIR  d8,d9,#-64!
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_NOP    ldrb    w10,[sp,...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR  d8,d9,#-64!
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `PostProcessParams`

```
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_Saved...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `padding`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `parameter`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `pixels`

```
// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output cha...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `pointer`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `pointers`

```

        // Load next 2 A pointers
        tst     w10,#MLAS_CONV_SYM_FLAG_INPUT_DIRECT
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `points`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `post`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `prepare`

```
        cmp     x7,2                    // test if OutputCount < 2
        add     x0,x0,8                 // indirect A advance to next pointer, prep...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `preserved`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `process`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `processes`

```
// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output cha...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `produces`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## Q

### `quantized`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## R

### `Read`

```
        smull   v13.8h,v4.8b,v1.8b
        ldr     d4,[x1]                 // Read B
        sadalp  v25.4s,v3.8h
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Requantize`

```

Requantize
        ldr     w11,[x8,#ConvSymPostProcessParams_ZeroPoint]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `registers`

```
// When Input Channels greater than 16, unroll:
// A registers v6 v7,
// B registers v8 v9
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `remaining`

```

BlockLoopEpilogue            // remaining 16 input channels
        eor     v0.8b,v0.8b,v12.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `repeated`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `requires`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `row`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `rows`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## S

### `SkipLoadA1`

```
        ldr     x13,[x0]                // x13 -> A0
        blo     SkipLoadA1
        ldr     x15,[x0,x3,lsl#3]       // x15 -> A1
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Stack`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `Supplies`

```

    Input (x0) - Supplies the address of the input buffer.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s16`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s18`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s20`

```
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s22`

```
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s24`

```
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s26`

```
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s28`

```
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `s30`

```
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `sadalp`

```
        smull   v12.8h,v4.8b,v0.8b
        sadalp  v16.4s,v2.8h
        smull   v13.8h,v4.8b,v1.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `save`

```
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
        mov     x9,x3                   // save kernel size
        ldr     x11,[x8,#ConvSymPostProcessParam...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `scale`

```
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `scvtf`

```
        addp    v3.4s,v25.4s,v29.4s
        scvtf   v0.4s,v0.4s             // convert to float
        scvtf   v1.4s,v1.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `set`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `shorten`

```
        sqadd   v2.8h,v2.8h,v9.8h
        sqxtun  v0.8b,v0.8h             // shorten to int8
        sqxtun2 v0.16b,v2.8h
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `should`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then kernel size should be 1.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `size`

```

    KernelSize (x3) - Supplies the size of the kernel.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `smlal`

```
        eor     v7.8b,v7.8b,v12.8b
        smlal   v2.8h,v8.8b,v6.8b
        smlal   v3.8h,v8.8b,v7.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `smull`

```
        eor     v1.8b,v1.8b,v12.8b
        smull   v2.8h,v4.8b,v0.8b
        smull   v3.8h,v4.8b,v1.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `sqadd`

```
        sqxtn2  v2.8h,v3.4s
        sqadd   v0.8h,v0.8h,v9.8h
        sqadd   v2.8h,v2.8h,v9.8h
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `sqxtn`

```
        fcvtns  v3.4s,v3.4s
        sqxtn   v0.4h,v0.4s
        sqxtn2  v0.8h,v1.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `sqxtn2`

```
        sqxtn   v0.4h,v0.4s
        sqxtn2  v0.8h,v1.4s
        sqxtn   v2.4h,v2.4s
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `sqxtun`

```
        sqadd   v2.8h,v2.8h,v9.8h
        sqxtun  v0.8b,v0.8h             // shorten to int8
        sqxtun2 v0.16b,v2.8h
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `sqxtun2`

```
        sqxtun  v0.8b,v0.8h             // shorten to int8
        sqxtun2 v0.16b,v2.8h
        st1     {v0.d}[1],[x5]          // full 2x8 store to c...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `st1`

```
        sqxtun2 v0.16b,v2.8h
        st1     {v0.d}[1],[x5]          // full 2x8 store to c 
        st1     {v0.8b},[x2]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `store`

```
        sqxtun2 v0.16b,v2.8h
        st1     {v0.d}[1],[x5]          // full 2x8 store to c 
        st1     {v0.8b},[x2]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `subs`

```
        csel    x15,x13,x15,lo          // if OutputCount < 2  x15 -> A0
        subs    x14,x4,16               // input channel - 16
        movi   ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `symmetric`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `These`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `This`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `tbnz`

```
        movi    v12.8b,128
        tbnz    x14,3,InputChannel8

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `tensor`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `test`

```
InputIndirection
        cmp     x7,2                    // test if OutputCount < 2
        ldr     x13,[x0]                // x13 -> A0
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `than`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `then`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `this`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `times`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `tst`

```
        // Load next 2 A pointers
        tst     w10,#MLAS_CONV_SYM_FLAG_INPUT_DIRECT
        ldr     d4,[x1]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `unroll`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `unrolled`

```
        ldr     d7,[x15],8
        blo     BlockLoopEpilogue       // need 32 input channel for full unrolled loop

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `used`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v10`

```
        ldr     d4,[x1,16]
        smull   v10.8h,v5.8b,v0.8b
        smull   v11.8h,v5.8b,v1.8b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v11`

```
        smull   v10.8h,v5.8b,v0.8b
        smull   v11.8h,v5.8b,v1.8b
        ldr     d5,[x1,24]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v12`

```
        subs    x14,x4,16               // input channel - 16
        movi    v12.8b,128
        blo     InputChannel8           // less than 16 deep,...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v13`

```
        sadalp  v16.4s,v2.8h
        smull   v13.8h,v4.8b,v1.8b
        ldr     d4,[x1,32]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v14`

```
        sadalp  v17.4s,v3.8h
        smull   v14.8h,v5.8b,v0.8b
        sadalp  v18.4s,v10.8h
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v15`

```
        sadalp  v18.4s,v10.8h
        smull   v15.8h,v5.8b,v1.8b
        ldr     d5,[x1,40]
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v16`

```
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v17`

```
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v18`

```
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v19`

```
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v20`

```
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v21`

```
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v22`

```
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v23`

```
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v24`

```
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v25`

```
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v26`

```
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v27`

```
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v28`

```
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v29`

```
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v30`

```
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `v31`

```
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b

```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `values`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `vector`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## W

### `When`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `w10`

```
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `w11`

```
Requantize
        ldr     w11,[x8,#ConvSymPostProcessParams_ZeroPoint]
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `with`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


## X

### `x11`

```
        mov     x9,x3                   // save kernel size
        ldr     x11,[x8,#ConvSymPostProcessParams_Bias]
        mov     x16,x4            ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x12`

```
        mov     x16,x4                  // save input channels
        ldr     x12,[x8,#ConvSymPostProcessParams_Scale]
        cmp     x7,2          ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x13`

```
//       ------------------  ------------------------------------------------------------------
// x13-> |v0.b[0]..v0.b[7]|  |v16.4s   v18.4s  v20.4s ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x14`

```
        csel    x15,x13,x15,lo          // if OutputCount < 2  x15 -> A0
        subs    x14,x4,16               // input channel - 16
        movi   ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x15`

```
// x13-> |v0.b[0]..v0.b[7]|  |v16.4s   v18.4s  v20.4s  v22.4s  v24.4s  v26.4s  v28.4s  v30.4s |
// x15-> |v1.b[0]..v1.b[7]|  |v17.4s   v19.4s  v21.4s ...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x16`

```
        ldr     x11,[x8,#ConvSymPostProcessParams_Bias]
        mov     x16,x4                  // save input channels
        ldr     x12,[x8,#ConvSy...
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x19`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)

### `x30`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymU8KernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
