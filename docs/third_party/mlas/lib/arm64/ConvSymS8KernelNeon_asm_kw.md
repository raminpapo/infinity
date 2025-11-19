# Keywords Index: ConvSymS8KernelNeon.asm

**Source:** `third_party/mlas/lib/arm64/ConvSymS8KernelNeon.asm`
**Total Keywords:** 247

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `AccumulatorsToFloat`

```
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `accumulators`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `add`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `additional`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `addp`

```
AccumulatorsToFloat
        addp    v16.4s,v16.4s,v18.4s
        addp    v20.4s,v20.4s,v22.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `address`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `advance`

```
        ldr     x15,[x0,x3,lsl#3]       // x15 -> A1
        add     x0,x0,8                 // indirect A advance to next pointer, prepare for kernel...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `are`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `asm`

```

    ConvSymS8KernelNeon.asm

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## B

### `BlockLoopEpilogue`

```
        ldr     d7,[x15],8
        blo     BlockLoopEpilogue       // need 32 input channel for full unrolled loop

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `BlockLoopPrologue`

```
        ldr     x15,[x0],#8             // x15 -> A0
        b       BlockLoopPrologue
LoadA1
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Blockloop`

```

Blockloop
        smull   v2.8h,v4.8b,v0.8b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `BroadcastScaleValue`

```
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale ve...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `batches`

```
        from the input tensor or a vector of padding values). These are grouped
        in batches of length KernelSize.
        These batches are the...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `beq`

```
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale ve...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `bhs`

```
        ldr     x13,[x0]                // x13 -> A0
        bhs     LoadA1
        ldr     x15,[x0],#8             // x15 -> A0
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `bias`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `bic`

```
        csel    x5,x2,x5,lo             // if OutputCount < 2  c1 = c0
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumul...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `blo`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `block`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `buffer`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## C

### `ChannelCount`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Channels`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymFrame_KernelFlags`

```
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_SavedRegisters
#define     ConvSymFrame_KernelFlags          8 + ConvSymFrame_SavedRegi...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymFrame_PostProcessParams`

```
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_Saved...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymFrame_SavedNeonRegisters`

```
//
#define     ConvSymFrame_SavedNeonRegisters   (8 * 8)
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymFrame_SavedRegisters`

```
#define     ConvSymFrame_SavedNeonRegisters   (8 * 8)
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
#define     Co...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Bias`

```

#define     ConvSymPostProcessParams_Bias      0
#define     ConvSymPostProcessParams_Scale     8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Max`

```
#define     ConvSymPostProcessParams_Min       16
#define     ConvSymPostProcessParams_Max       20
#define     ConvSymPostProcessParams_ZeroPoint 24
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Min`

```
#define     ConvSymPostProcessParams_Scale     8
#define     ConvSymPostProcessParams_Min       16
#define     ConvSymPostProcessParams_Max       20
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_Scale`

```
#define     ConvSymPostProcessParams_Bias      0
#define     ConvSymPostProcessParams_Scale     8
#define     ConvSymPostProcessParams_Min       16
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymPostProcessParams_ZeroPoint`

```
#define     ConvSymPostProcessParams_Max       20
#define     ConvSymPostProcessParams_ZeroPoint 24

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ConvSymS8KernelNeon`

```

    ConvSymS8KernelNeon.asm

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `channel`

```

    InputChannels (x4) - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `channels`

```

    InputChannels (x4) - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `cmp`

```
        ldr     x12,[x8,#ConvSymPostProcessParams_Scale]
        cmp     x7,2                    // if OutputCount < 2
        add     x5,x2,x5       ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `compute`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `controlling`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `convert`

```
        addp    v3.4s,v25.4s,v29.4s
        scvtf   v0.4s,v0.4s             // convert to float
        scvtf   v1.4s,v1.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `convolution`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `count`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `csel`

```
        add     x4,x4,7                 // kc = (kc + 7) & ~7
        csel    x5,x2,x5,lo             // if OutputCount < 2  c1 = c0
        bic     x...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `d10`

```
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `d11`

```
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `d12`

```
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `d13`

```
        PROLOG_SAVE_REG_PAIR  d10,d11,#16
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `d14`

```
        PROLOG_SAVE_REG_PAIR  d12,d13,#32
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
        mov     x9,x3                   // save kernel size
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `d15`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `deep`

```
        ldr     d5,[x1,8]
        blo     InputChannel8           // less than 16 deep, no unroll

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `define`

```

#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `dup`

```
        fcvtns  v1.4s,v1.4s
        dup     v9.8h,w11
        fcvtns  v2.4s,v2.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## E

### `END`

```

        NESTED_END MlasConvSymS8KernelNeon

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
ExitKernel
        EPILOG_RESTORE_REG_PAIR  d14,d15,#48
        EPILOG_RESTORE_REG_PAIR  d12,d13,#32
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR  d8,d9,#64!
        EPILOG_RETURN

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Each`

```
// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output cha...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Every`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ExitKernel`

```

ExitKernel
        EPILOG_RESTORE_REG_PAIR  d14,d15,#48
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `either`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `elements`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## F

### `Filter`

```

    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `fcvtns`

```
        fmul    v3.4s,v3.4s,v5.4s
        fcvtns  v0.4s,v0.4s             // convert to int
        fcvtns  v1.4s,v1.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `filter`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `flags`

```

    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `float`

```
        addp    v3.4s,v25.4s,v29.4s
        scvtf   v0.4s,v0.4s             // convert to float
        scvtf   v1.4s,v1.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `fmul`

```
        scvtf   v3.4s,v3.4s
        fmul    v0.4s,v0.4s,v4.4s       // multiply by scale
        fmul    v1.4s,v1.4s,v5.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `for`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `from`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `full`

```
        ldr     d7,[x15],8
        blo     BlockLoopEpilogue       // need 32 input channel for full unrolled loop

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## G

### `greater`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `grouped`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## I

### `Input`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `InputChannel8`

```
        ldr     d5,[x1,8]
        blo     InputChannel8           // less than 16 deep, no unroll

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `InputChannels`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `implementation`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `implements`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `indirect`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `indirection`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `init`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `inner`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `input`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `int`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `int8`

```
        sqadd   v2.8h,v2.8h,v9.8h
        sqxtn  v0.8b,v0.8h             // shorten to int8
        sqxtn2 v0.16b,v2.8h
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `integer`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `iteration`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## K

### `KernelFlags`

```
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_SavedRegisters
#define     ConvSymFrame_KernelFlags          8 + ConvSymFrame_SavedRegi...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `KernelSize`

```
        from the input tensor or a vector of padding values). These are grouped
        in batches of length KernelSize.
        These batches are the...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `KernelSizeLoop`

```

KernelSizeLoop

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `kernel`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Load`

```

        // Load next 2 A pointers
        cmp     x7,2                    // test if OutputCount < 2
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `LoadA1`

```
        ldr     x13,[x0]                // x13 -> A0
        bhs     LoadA1
        ldr     x15,[x0],#8             // x15 -> A0
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ld1`

```
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ld1r`

```
BroadcastScaleValue
        ld1r    {v4.4s},[x12]           // load scale Value
        mov     v5.16b, v4.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ldc`

```
        cmp     x7,2                    // if OutputCount < 2
        add     x5,x2,x5                // c1 = c0 + ldc
        add     x4,x4,7        ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ldp`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG_PAIR  d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLO...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `ldrb`

```
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `length`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `less`

```
        ldr     d5,[x1,8]
        blo     InputChannel8           // less than 16 deep, no unroll

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `load`

```
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `loop`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `loops`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `lsl`

```
LoadA1
        ldr     x15,[x0,x3,lsl#3]       // x15 -> A1
        add     x0,x0,8                 // indirect A advance to next pointer, prepare for...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```

#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `MlasConvSymS8KernelNeon`

```
--*/
        NESTED_ENTRY MlasConvSymS8KernelNeon

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Must`

```

    KernelSize (x3) - Supplies the size of the kernel. Must be > 1

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `module`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `mov`

```
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
        mov     x9,x3                   // save kernel size
        ldr     x11,[x8,#ConvSymPostProcessParam...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `multiple`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `multiply`

```
        scvtf   v3.4s,v3.4s
        fmul    v0.4s,v0.4s,v4.4s       // multiply by scale
        fmul    v1.4s,v1.4s,v5.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasConvSymS8KernelNeon

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `NESTED_ENTRY`

```
--*/
        NESTED_ENTRY MlasConvSymS8KernelNeon

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Nested`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `need`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `next`

```

        // Load next 2 A pointers
        cmp     x7,2                    // test if OutputCount < 2
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `number`

```

    InputChannels (x4) - Supplies the number of input channels.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## O

### `Output`

```
        in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `OutputChannels`

```

    OutputChannels (x5) - Supplies the number of output channels.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `OutputCount`

```
        in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `operation`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `output`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `outter`

```

// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output ch...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## P

### `PROLOG_NOP`

```
        PROLOG_SAVE_REG_PAIR  d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLO...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR  d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `PostProcessParams`

```
#define     ConvSymFrame_SavedRegisters           ConvSymFrame_SavedNeonRegisters
#define     ConvSymFrame_PostProcessParams    0 + ConvSymFrame_Saved...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `padding`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `parameter`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `pixels`

```
// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output cha...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `pointer`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `pointers`

```

        // Load next 2 A pointers
        cmp     x7,2                    // test if OutputCount < 2
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `points`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `post`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `prepare`

```
        ldr     x15,[x0,x3,lsl#3]       // x15 -> A1
        add     x0,x0,8                 // indirect A advance to next pointer, prepare for kernel...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `preserved`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `process`

```

    PostProcessParams - Supplies the address of the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `processes`

```
// Nested loops, inner loop: input channel; outter loop: kernel size
// Each inner iteration processes 8 input channels, 2 output pixels, 8 output cha...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `produces`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## Q

### `quantized`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## R

### `Read`

```
        smull   v13.8h,v4.8b,v1.8b
        ldr     d4,[x1]                 // Read B
        sadalp  v25.4s,v3.8h
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Requantize`

```

Requantize
        ldr     w11,[x8,#ConvSymPostProcessParams_ZeroPoint]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `registers`

```
// When Input Channels greater than 16, unroll:
// A registers v6 v7,
// B registers v8 v9
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `remaining`

```

BlockLoopEpilogue            // remaining 16 input channels
        smull   v2.8h,v4.8b,v0.8b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `repeated`

```
        in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `requires`

```

        This implementation requires the count to be a multiple of 8.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `row`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `rows`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## S

### `Stack`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `Supplies`

```

    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s16`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s18`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s20`

```
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s22`

```
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s24`

```
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s26`

```
        ldp     s20,s22,[x11],8
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s28`

```
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `s30`

```
        ldp     s24,s26,[x11],8
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `sadalp`

```
        smull   v12.8h,v4.8b,v0.8b
        sadalp  v16.4s,v2.8h
        smull   v13.8h,v4.8b,v1.8b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `save`

```
        PROLOG_SAVE_REG_PAIR  d14,d15,#48
        mov     x9,x3                   // save kernel size
        ldr     x11,[x8,#ConvSymPostProcessParam...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `scale`

```
        beq     BroadcastScaleValue
        ld1     {v4.4s,v5.4s},[x12]     // load scale vector
        b       AccumulatorsToFloat
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `scvtf`

```
        addp    v3.4s,v25.4s,v29.4s
        scvtf   v0.4s,v0.4s             // convert to float
        scvtf   v1.4s,v1.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `set`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `shorten`

```
        sqadd   v2.8h,v2.8h,v9.8h
        sqxtn  v0.8b,v0.8h             // shorten to int8
        sqxtn2 v0.16b,v2.8h
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `size`

```

    KernelSize (x3) - Supplies the size of the kernel. Must be > 1

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `smlal`

```
        ldr     d5,[x1,24]
        smlal   v2.8h,v8.8b,v6.8b
        smlal   v3.8h,v8.8b,v7.8b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `smull`

```
Blockloop
        smull   v2.8h,v4.8b,v0.8b
        smull   v3.8h,v4.8b,v1.8b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `sqadd`

```
        sqxtn2  v2.8h,v3.4s
        sqadd   v0.8h,v0.8h,v9.8h
        sqadd   v2.8h,v2.8h,v9.8h
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `sqxtn`

```
        fcvtns  v3.4s,v3.4s
        sqxtn   v0.4h,v0.4s
        sqxtn2  v0.8h,v1.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `sqxtn2`

```
        sqxtn   v0.4h,v0.4s
        sqxtn2  v0.8h,v1.4s
        sqxtn   v2.4h,v2.4s
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `st1`

```
        sqxtn2 v0.16b,v2.8h
        st1     {v0.d}[1],[x5]          // full 2x8 store to c 
        st1     {v0.8b},[x2]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `store`

```
        sqxtn2 v0.16b,v2.8h
        st1     {v0.d}[1],[x5]          // full 2x8 store to c 
        st1     {v0.8b},[x2]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `subs`

```
        ldr     d4,[x1]
        subs    x14,x4,16               // input channel - 16
        ldr     d5,[x1,8]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `symmetric`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `These`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `This`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `tbnz`

```
        sadalp  v31.4s,v15.8h
        tbnz    x14,3,InputChannel8

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `tensor`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `test`

```
        // Load next 2 A pointers
        cmp     x7,2                    // test if OutputCount < 2
        ldr     x13,[x0]                // x13 ->...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `than`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `then`

```
        in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `this`

```

    ChannelCount (x6) - Supplies the number of channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `times`

```
        in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `tst`

```
        ldr     w11,[x8,#ConvSymPostProcessParams_ZeroPoint]
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        beq     BroadcastScaleV...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `unroll`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `unrolled`

```
        ldr     d7,[x15],8
        blo     BlockLoopEpilogue       // need 32 input channel for full unrolled loop

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `used`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v10`

```
        ldr     d4,[x1,16]
        smull   v10.8h,v5.8b,v0.8b
        smull   v11.8h,v5.8b,v1.8b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v11`

```
        smull   v10.8h,v5.8b,v0.8b
        smull   v11.8h,v5.8b,v1.8b
        ldr     d5,[x1,24]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v12`

```
        ldr     d9,[x1,88]
        smull   v12.8h,v4.8b,v0.8b
        sadalp  v16.4s,v2.8h
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v13`

```
        sadalp  v16.4s,v2.8h
        smull   v13.8h,v4.8b,v1.8b
        ldr     d4,[x1,32]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v14`

```
        sadalp  v17.4s,v3.8h
        smull   v14.8h,v5.8b,v0.8b
        sadalp  v18.4s,v10.8h
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v15`

```
        sadalp  v18.4s,v10.8h
        smull   v15.8h,v5.8b,v1.8b
        ldr     d5,[x1,40]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v16`

```
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v17`

```
        ldp     s28,s30,[x11],8
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v18`

```
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v19`

```
        mov     v17.16b,v16.16b
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v20`

```
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v21`

```
        mov     v19.16b,v18.16b
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v22`

```
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v23`

```
        mov     v21.16b,v20.16b
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v24`

```
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v25`

```
        mov     v23.16b,v22.16b
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v26`

```
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v27`

```
        mov     v25.16b,v24.16b
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v28`

```
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v29`

```
        mov     v27.16b,v26.16b
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v30`

```
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `v31`

```
        mov     v29.16b,v28.16b
        mov     v31.16b,v30.16b

```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `values`

```
        the indirection buffer points at a InputChannels length vector (either
        from the input tensor or a vector of padding values). These are...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `vector`

```
    Input (x0) - Supplies the address of the indirect buffer. Every pointer in
        the indirection buffer points at a InputChannels length vector ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## W

### `When`

```
//       ------------------  ------------------------------------------------------------------
// When Input Channels greater than 16, unroll:
// A r...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `w10`

```
        PROLOG_NOP    ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_NOP    ldrb    w10,[sp,#ConvSymFrame_KernelFlags]
        PROLOG_...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `w11`

```
Requantize
        ldr     w11,[x8,#ConvSymPostProcessParams_ZeroPoint]
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `with`

```
        bic     x4,x4,7
        ldp     s16,s18,[x11],8         // init accumulators with bias
        ldp     s20,s22,[x11],8
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


## X

### `x11`

```
        mov     x9,x3                   // save kernel size
        ldr     x11,[x8,#ConvSymPostProcessParams_Bias]
        mov     x16,x4            ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x12`

```
        mov     x16,x4                  // save input channels
        ldr     x12,[x8,#ConvSymPostProcessParams_Scale]
        cmp     x7,2          ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x13`

```
//       ------------------  ------------------------------------------------------------------
// x13-> |v0.b[0]..v0.b[7]|  |v16.4s   v18.4s  v20.4s ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x14`

```
        ldr     d4,[x1]
        subs    x14,x4,16               // input channel - 16
        ldr     d5,[x1,8]
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x15`

```
// x13-> |v0.b[0]..v0.b[7]|  |v16.4s   v18.4s  v20.4s  v22.4s  v24.4s  v26.4s  v28.4s  v30.4s |
// x15-> |v1.b[0]..v1.b[7]|  |v17.4s   v19.4s  v21.4s ...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x16`

```
        ldr     x11,[x8,#ConvSymPostProcessParams_Bias]
        mov     x16,x4                  // save input channels
        ldr     x12,[x8,#ConvSy...
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x19`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)

### `x30`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
