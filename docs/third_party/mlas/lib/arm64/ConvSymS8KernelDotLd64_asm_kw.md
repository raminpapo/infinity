# Keywords Index: ConvSymS8KernelDotLd64.asm

**Source:** `third_party/mlas/lib/arm64/ConvSymS8KernelDotLd64.asm`
**Total Keywords:** 260

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `AccumulatorsToFloat`

```
        ldp     q2,q3,[x19],32
        b       AccumulatorsToFloat

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Additional`

```

    KernelFlags - (w10) Additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `AssembleDotProduct`

```
#include "kxarm64.h"
#include "AssembleDotProduct.h"

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `accumulators`

```
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `add`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `advance`

```
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advance to next point...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `align`

```
        PROLOG_SAVE_REG          x21,#48
        PROLOG_NOP       add     x4,x4,3                 // InputChannels align to 4
        PROLOG_SAVE_REG ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `are`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `around`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## B

### `BroadcastScaleValue`

```
        ldr     w13,[x8,#ConvSymPostProcessParams_ZeroPoint]
        beq     BroadcastScaleValue
        ldp     q0,q1,[x19],32          // load scale...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `batches`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `beq`

```
        ldr     w13,[x8,#ConvSymPostProcessParams_ZeroPoint]
        beq     BroadcastScaleValue
        ldp     q0,q1,[x19],32          // load scale...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `biases`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `bic`

```
        csel    x17,x16,x17,ls          // if OutputCount <= 2  x17/C2 -> C1
        bic     x4,x4,3
        cmp     x7,4                    // Output...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `block`

```

    PostProcessParams (x8) - Points to the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `buffer`

```

    Input (x0) - Points to the input buffer.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## C

### `ChannelCount`

```

    ChannelCount (x6) - Number of output channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymFrame_KernelFlags`

```
#define     ConvSymFrame_PostProcessParams      (0 + ConvSymFrame_SavedRegisters)
#define     ConvSymFrame_KernelFlags            (8 + ConvSymFrame_Sa...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymFrame_PostProcessParams`

```
#define     ConvSymFrame_SavedRegisters         (10 * 8)
#define     ConvSymFrame_PostProcessParams      (0 + ConvSymFrame_SavedRegisters)
#define    ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymFrame_SavedRegisters`

```
//
#define     ConvSymFrame_SavedRegisters         (10 * 8)
#define     ConvSymFrame_PostProcessParams      (0 + ConvSymFrame_SavedRegisters)
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymPostProcessParams_Bias`

```

#define     ConvSymPostProcessParams_Bias       0
#define     ConvSymPostProcessParams_Scale      8
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymPostProcessParams_Max`

```
#define     ConvSymPostProcessParams_Min        16
#define     ConvSymPostProcessParams_Max        20
#define     ConvSymPostProcessParams_ZeroPoint  ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymPostProcessParams_Min`

```
#define     ConvSymPostProcessParams_Scale      8
#define     ConvSymPostProcessParams_Min        16
#define     ConvSymPostProcessParams_Max        2...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymPostProcessParams_Scale`

```
#define     ConvSymPostProcessParams_Bias       0
#define     ConvSymPostProcessParams_Scale      8
#define     ConvSymPostProcessParams_Min        16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymPostProcessParams_ZeroPoint`

```
#define     ConvSymPostProcessParams_Max        20
#define     ConvSymPostProcessParams_ZeroPoint  24

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ConvSymS8KernelDotLd64`

```

    ConvSymS8KernelDotLd64.S

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `channels`

```

    InputChannels (x4/x7) - Number of input channels.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `clear`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `cmp`

```
        PROLOG_SAVE_REG          d10,#16
        PROLOG_NOP       cmp     x7,2                    // OutputCount < 2 ?
        PROLOG_SAVE_REG        ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `commonly`

```

    KernelSize (x3/x9) - Size of the kernel (most commonly. 3x3=9, 5x5=25).

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `compute`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `controlling`

```

    KernelFlags - (w10) Additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `convert`

```
AccumulatorsToFloat
        scvtf   v16.4s,v16.4s           // convert to float
        scvtf   v17.4s,v17.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `convolution`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `count`

```

        This implementation requires the count to be no larger than 4.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `csel`

```
        PROLOG_SAVE_REG          x20,#40
        PROLOG_NOP       csel    x16,x2,x16,lo           // if OutputCount < 2  x16/C1 -> C0
        PROLOG_S...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `d10`

```
        PROLOG_NOP       ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
        PROLOG_SAVE_REG          d10,#16
        PROLOG_NOP       cmp     x7,...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `d11`

```
        PROLOG_NOP       cmp     x7,2                    // OutputCount < 2 ?
        PROLOG_SAVE_REG          d11,#24
        PROLOG_NOP       add   ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `d15`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `define`

```

#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `directly`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `divisible`

```
        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
OutputChannelLoop
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `dup`

```
        sqxtn   v27.4h,v27.4s
        dup     v4.8h,w13               // zero point
        sqxtn2  v16.8h,v20.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## E

### `END`

```

        NESTED_END MlasConvSymS8KernelDotLd64

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `EPILOG_RESTORE_REG`

```
ExitKernel
        EPILOG_RESTORE_REG          x23,#64
        EPILOG_RESTORE_REG_PAIR     x21,x22,#48
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
        EPILOG_RESTORE_REG          x23,#64
        EPILOG_RESTORE_REG_PAIR     x21,x22,#48
        EPILOG_RESTORE_REG_PAIR     x19,x20,#32
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR     d8,d9,#ConvSymFrame_SavedRegisters!
        EPILOG_RETURN

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Every`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ExitKernel`

```

ExitKernel
        EPILOG_RESTORE_REG          x23,#64
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `either`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `elements`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## F

### `Filter`

```

    Filter (x1) - Points to the filter buffer.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `FinishLoadAPtr`

```
        ldr     x15,[x0,x15]            // x15 -> A3
        b       FinishLoadAPtr
SkipLoadA1
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `fcvtns`

```
        fmul    v31.4s,v31.4s,v3.4s
        fcvtns  v16.4s,v16.4s           // convert to int
        fcvtns  v17.4s,v17.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `filter`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `flags`

```

    KernelFlags - (w10) Additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `float`

```
AccumulatorsToFloat
        scvtf   v16.4s,v16.4s           // convert to float
        scvtf   v17.4s,v17.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `fmul`

```
        scvtf   v31.4s,v31.4s
        fmul    v16.4s,v16.4s,v0.4s     // multiply by scale
        fmul    v17.4s,v17.4s,v0.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `for`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `from`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `full`

```

        st1     {v3.16b},[x5],16    // Store full 4 x 16
        st1     {v2.16b},[x17],16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## G

### `grouped`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## I

### `InChLoopEpilogue`

```
        ldr     d7,[x1],#8
        b.lo    InChLoopEpilogue        // Need 32 input channels for main loop

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `InChannels4`

```
InChannels8
        tbz     x7,3,InChannels4
        ldr     d0,[x12],8
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `InChannels8`

```
        add     x0,x0,8                 // indirect A advance to next pointer, prepare for kernel size loop
        b.lo    InChannels8

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Init`

```
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Input`

```

    Input (x0) - Points to the input buffer.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `InputChannelLoop`

```

InputChannelLoop
        SdotByElement    16, 4, 0,0
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `InputChannels`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `implementation`

```

        This implementation requires the count to be no larger than 4.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `implements`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `include`

```

#include "kxarm64.h"
#include "AssembleDotProduct.h"
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `indirect`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `indirection`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `inner`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `input`

```

    Input (x0) - Points to the input buffer.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ins`

```
        SdotByElement    17, 4, 1,0
        ins     v5.d[1],x21
        SdotByElement    18, 4, 2,0
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `int`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `int8_t`

```
        PROLOG_SAVE_REG          x19,#32
        PROLOG_NOP       lsl     x3,x3,#3                // KernelSize * sizeof(int8_t*)
        PROLOG_SAVE_...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `integer`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `iteration`

```

    ChannelCount (x6) - Number of output channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## K

### `KernelFlags`

```
#define     ConvSymFrame_PostProcessParams      (0 + ConvSymFrame_SavedRegisters)
#define     ConvSymFrame_KernelFlags            (8 + ConvSymFrame_Sa...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `KernelSize`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `KernelSizeLoop`

```

KernelSizeLoop
        ldr     x12,[x0]                // x12 -> A0
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `kernel`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"
#include "AssembleDotProduct.h"
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## L

### `LT2Store`

```
LT4Store
        tbz     x6,1, LT2Store
        str     h3,[x5],2
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `LT4Store`

```
LT8Store
        tbz     x6,2,LT4Store
        str     s3,[x5],4
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `LT8Store`

```
PartialStore
        tbz     x6,3,LT8Store
        str     d3,[x5],8           // no less than 8 channels
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `larger`

```

        This implementation requires the count to be no larger than 4.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ld1r`

```
BroadcastScaleValue
        ld1r    {v0.4s},[x19]           // load scale Value
        mov     v1.16b, v0.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ldp`

```
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG_PAIR     d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP       ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
       ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `length`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `less`

```
        tbz     x6,3,LT8Store
        str     d3,[x5],8           // no less than 8 channels
        str     d2,[x17],8
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `load`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `loading`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `loop`

```
FinishLoadAPtr
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advanc...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `lsl`

```
        PROLOG_SAVE_REG          x19,#32
        PROLOG_NOP       lsl     x3,x3,#3                // KernelSize * sizeof(int8_t*)
        PROLOG_SAVE_...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```

#define     MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE 2

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `MlasConvSymS8KernelDotLd64`

```
--*/
        NESTED_ENTRY MlasConvSymS8KernelDotLd64

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `main`

```
        ldr     d7,[x1],#8
        b.lo    InChLoopEpilogue        // Need 32 input channels for main loop

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `module`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `most`

```

    KernelSize (x3/x9) - Size of the kernel (most commonly. 3x3=9, 5x5=25).

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `mov`

```
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
        mov     v18.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `multiply`

```
        scvtf   v31.4s,v31.4s
        fmul    v16.4s,v16.4s,v0.4s     // multiply by scale
        fmul    v17.4s,v17.4s,v0.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasConvSymS8KernelDotLd64

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `NESTED_ENTRY`

```
--*/
        NESTED_ENTRY MlasConvSymS8KernelDotLd64

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Need`

```
FinishLoadAPtr
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advanc...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Number`

```

    InputChannels (x4/x7) - Number of input channels.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `need`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `next`

```
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advance to next point...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `none`

```
        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
OutputChannelLoop
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## O

### `Output`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `OutputChannelLoop`

```
        // output channels none divisible by 16
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `OutputChannels`

```

    OutputChannels (x5) - Number of output channels.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `OutputCount`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `operation`

```
    This module implements the kernels for the symmetric quantized integer
    convolution operation.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `output`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## P

### `PROLOG_NOP`

```
        PROLOG_SAVE_REG_PAIR     d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP       ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
       ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `PROLOG_SAVE_REG`

```

        PROLOG_SAVE_REG_PAIR     d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP       ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR     d8,d9,#-ConvSymFrame_SavedRegisters!
        PROLOG_NOP       ldr     x8,[sp,#ConvSymFrame_PostProcessParams]
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `PartialStore`

```
        sqxtn2  v3.16b,v27.8h
        b.lo    PartialStore

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Points`

```

    Input (x0) - Points to the input buffer.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `PostProcessParams`

```
#define     ConvSymFrame_SavedRegisters         (10 * 8)
#define     ConvSymFrame_PostProcessParams      (0 + ConvSymFrame_SavedRegisters)
#define    ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `padding`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `parameter`

```

    PostProcessParams (x8) - Points to the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `point`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `pointer`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is clear, then the input buffer is an
        indirection buffer. Every pointer in the indirection buffer p...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `points`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `post`

```

    PostProcessParams (x8) - Points to the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `prepare`

```
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advance to next point...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `preserved`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `process`

```

    PostProcessParams (x8) - Points to the post process parameter block.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `processed`

```
        sqxtn2  v1.16b,v25.8h
        subs    x6,x6,16            // processed 16 output channels
        sqxtn2  v2.16b,v26.8h
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `produces`

```

    ChannelCount (x6) - Number of output channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## Q

### `q16`

```
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `q20`

```
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `q24`

```
        mov     v18.16b,v16.16b
        ldp     q24,q28,[x11],32
        mov     v19.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `q28`

```
        mov     v18.16b,v16.16b
        ldp     q24,q28,[x11],32
        mov     v19.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `quantized`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## R

### `Register`

```
//
#define     ConvSymFrame_SavedRegisters         (10 * 8)
#define     ConvSymFrame_PostProcessParams      (0 + ConvSymFrame_SavedRegisters)
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Requantize`

```

Requantize
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Restore`

```
        st1     {v2.16b},[x17],16
        sub     x0,x0,x3            // Restore pointer to A: a -= ks
        st1     {v1.16b},[x16],16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `repeated`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `requires`

```

        This implementation requires the count to be no larger than 4.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `restore`

```
        mov     v31.16b,v28.16b
        mov     x9,x3                   // restore KernelSize * sizeof(int8_t*)

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `row`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `rows`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## S

### `SdotByElement`

```
InputChannelLoop
        SdotByElement    16, 4, 0,0
        ldr     x23,[x1],#8
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Size`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `SkipInCh4`

```
        SdotByElement    31, 7, 3,1
        tbz     x7,2,SkipInCh4

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `SkipLoadA1`

```
        cmp     x16,x2
        b.eq    SkipLoadA1              // C1==C0 -> A0=A1=A2=A3
        cmp     x17,x16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `SkipLoadA2`

```
        ldr     x13,[x0,x3]             // x13 -> A1
        b.eq    SkipLoadA2              // C2==C1 -> A1=A2=A3
        cmp     x5,x17
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `SkipLoadA3`

```
        ldr     x14,[x0,x14]            // x14 -> A2
        b.eq    SkipLoadA3              // C3==C2 -> A2=A3
        ldr     x15,[x0,x15]          ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Stack`

```
//
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `Store`

```
        sqxtn2  v3.16b,v27.8h
        b.lo    PartialStore

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `scale`

```
        beq     BroadcastScaleValue
        ldp     q0,q1,[x19],32          // load scale vector
        ldp     q2,q3,[x19],32
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `scvtf`

```
AccumulatorsToFloat
        scvtf   v16.4s,v16.4s           // convert to float
        scvtf   v17.4s,v17.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `set`

```
    This routine is the inner kernel to compute a convolution for the elements
    of an output row for a set of filter rows.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `should`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then kernel size should be 1.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `size`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then kernel size should be 1.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `sizeof`

```
        PROLOG_SAVE_REG          x19,#32
        PROLOG_NOP       lsl     x3,x3,#3                // KernelSize * sizeof(int8_t*)
        PROLOG_SAVE_...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `sqadd`

```
        sqxtn2  v27.8h,v31.4s
        sqadd   v16.8h,v16.8h,v4.8h
        sqadd   v17.8h,v17.8h,v4.8h
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `sqxtn`

```

        sqxtn   v16.4h,v16.4s
        sqxtn   v17.4h,v17.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `sqxtn2`

```
        dup     v4.8h,w13               // zero point
        sqxtn2  v16.8h,v20.4s
        sqxtn2  v17.8h,v21.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `st1`

```

        st1     {v3.16b},[x5],16    // Store full 4 x 16
        st1     {v2.16b},[x17],16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `sub`

```
FinishLoadAPtr
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advanc...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `subs`

```
FinishLoadAPtr
        subs    x7,x4,16                // Need 16 input channels for loop
        add     x0,x0,8                 // indirect A advanc...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `support`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `symmetric`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `TODO`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `These`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `This`

```

    This module implements the kernels for the symmetric quantized integer
    convolution operation.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `tbz`

```
InChannels8
        tbz     x7,3,InChannels4
        ldr     d0,[x12],8
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `tensor`

```
        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `than`

```

        This implementation requires the count to be no larger than 4.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `then`

```

        If MLAS_CONV_SYM_FLAG_INPUT_DIRECT is set, then the input buffer points
        directly at the input tensor.
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `this`

```

    ChannelCount (x6) - Number of output channels this iteration produces.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `times`

```
        padding values). These are grouped in batches of length KernelSize.
        These batches are then repeated OutputCount times.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `tiptoe`

```

        // TODO!! tiptoe around loading biases if we need to support
        // output channels none divisible by 16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `tst`

```

        tst     x7,15
        b.ne    InChannels8             // 4 ~ 12 InputChannels
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## U

### `Usage`

```

// Register Usage
//                                            B (x1) -> 4x16
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `used`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v16`

```
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
        mov     v18.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v17`

```
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
        mov     v18.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v18`

```
        mov     v17.16b,v16.16b
        mov     v18.16b,v16.16b
        ldp     q24,q28,[x11],32
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v19`

```
        ldp     q24,q28,[x11],32
        mov     v19.16b,v16.16b
        mov     v21.16b,v20.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v20`

```
        mov     v19.16b,v16.16b
        mov     v21.16b,v20.16b
        mov     v22.16b,v20.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v21`

```
        mov     v19.16b,v16.16b
        mov     v21.16b,v20.16b
        mov     v22.16b,v20.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v22`

```
        mov     v21.16b,v20.16b
        mov     v22.16b,v20.16b
        mov     v23.16b,v20.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v23`

```
        mov     v22.16b,v20.16b
        mov     v23.16b,v20.16b
        mov     v25.16b,v24.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v24`

```
        mov     v23.16b,v20.16b
        mov     v25.16b,v24.16b
        mov     v26.16b,v24.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v25`

```
        mov     v23.16b,v20.16b
        mov     v25.16b,v24.16b
        mov     v26.16b,v24.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v26`

```
        mov     v25.16b,v24.16b
        mov     v26.16b,v24.16b
        mov     v27.16b,v24.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v27`

```
        mov     v26.16b,v24.16b
        mov     v27.16b,v24.16b
        mov     v29.16b,v28.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v28`

```
        mov     v27.16b,v24.16b
        mov     v29.16b,v28.16b
        mov     v30.16b,v28.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v29`

```
        mov     v27.16b,v24.16b
        mov     v29.16b,v28.16b
        mov     v30.16b,v28.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v30`

```
        mov     v29.16b,v28.16b
        mov     v30.16b,v28.16b
        mov     v31.16b,v28.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `v31`

```
        mov     v30.16b,v28.16b
        mov     v31.16b,v28.16b
        mov     x9,x3                   // restore KernelSize * sizeof(int8_t*)
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `values`

```
        InputChannels length vector (either from the input tensor or a vector of
        padding values). These are grouped in batches of length Kerne...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `vector`

```
        indirection buffer. Every pointer in the indirection buffer points at a
        InputChannels length vector (either from the input tensor or a...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## W

### `w10`

```

    KernelFlags - (w10) Additional flags controlling the operation.

```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `w13`

```
        tst     w10,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        ldr     w13,[x8,#ConvSymPostProcessParams_ZeroPoint]
        beq     BroadcastScaleV...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `with`

```
OutputChannelLoop
        ldp     q16,q20,[x11],32        // Init accumulators with biases
        mov     v17.16b,v16.16b
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## X

### `x11`

```
        PROLOG_SAVE_REG          x23,#64
        ldr     x11,[x8,#ConvSymPostProcessParams_Bias]
        csel    x17,x16,x17,ls          // if OutputC...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x12`

```
KernelSizeLoop
        ldr     x12,[x0]                // x12 -> A0
        cmp     x16,x2
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x13`

```
        lsl     x14,x3,#1
        ldr     x13,[x0,x3]             // x13 -> A1
        b.eq    SkipLoadA2              // C2==C1 -> A1=A2=A3
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x14`

```
        cmp     x17,x16
        lsl     x14,x3,#1
        ldr     x13,[x0,x3]             // x13 -> A1
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x15`

```
        cmp     x5,x17
        add     x15,x3,x3,lsl#1
        ldr     x14,[x0,x14]            // x14 -> A2
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x16`

```
        PROLOG_SAVE_REG          d11,#24
        PROLOG_NOP       add     x16,x2,x5               // x16 -> C1
        PROLOG_SAVE_REG          x19,#3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x17`

```
        PROLOG_SAVE_REG          x22,#56
        PROLOG_NOP       add     x17,x16,x5              // x17 -> C2
        PROLOG_SAVE_REG          x23,#6...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x19`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x20`

```
        PROLOG_NOP       lsl     x3,x3,#3                // KernelSize * sizeof(int8_t*)
        PROLOG_SAVE_REG          x20,#40
        PROLOG_NOP  ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x21`

```
        PROLOG_NOP       csel    x16,x2,x16,lo           // if OutputCount < 2  x16/C1 -> C0
        PROLOG_SAVE_REG          x21,#48
        PROLOG_N...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x22`

```
        PROLOG_NOP       add     x4,x4,3                 // InputChannels align to 4
        PROLOG_SAVE_REG          x22,#56
        PROLOG_NOP      ...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x23`

```
        PROLOG_NOP       add     x17,x16,x5              // x17 -> C2
        PROLOG_SAVE_REG          x23,#64
        ldr     x11,[x8,#ConvSymPostPro...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `x30`

```
// Stack frame layout for the symmetric convolution kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## Z

### `zero`

```
        sqxtn   v27.4h,v27.4s
        dup     v4.8h,w13               // zero point
        sqxtn2  v16.8h,v20.4s
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


## _

### `_v16`

```
//     ------------------ ----------------------------------------------------------------------------
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v17`

```
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]|  x2
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v18`

```
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x14 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v19`

```
// x14 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v23.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v31.s[3]| x17
// x15 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v20`

```
//     ------------------ ----------------------------------------------------------------------------
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v21`

```
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]|  x2
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v23`

```
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x14 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v24`

```
//     ------------------ ----------------------------------------------------------------------------
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v25`

```
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]|  x2
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v26`

```
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x14 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v27`

```
// x14 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3] v22.s[0]_v23.s[3]  v26.s[0]_v26.s[3]   v30.s[0]_v31.s[3]| x17
// x15 |v3.b[0]..v3.b[3]| |v19.s[0]_v19.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v28`

```
//     ------------------ ----------------------------------------------------------------------------
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v2...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v29`

```
// x12 |v0.b[0]..v0.b[3]| |v16.s[0]_v16.s[3] v20.s[0]_v20.s[3]  v24.s[0]_v24.s[3]   v28.s[0]_v28.s[3]|  x2
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)

### `_v31`

```
// x13 |v1.b[0]..v1.b[3]| |v17.s[0]_v17.s[3] v21.s[0]_v21.s[3]  v25.s[0]_v25.s[3]   v29.s[0]_v29.s[3]| x16
// x14 |v2.b[0]..v2.b[3]| |v18.s[0]_v18.s[3...
```

[↑ Back to docs](ConvSymS8KernelDotLd64_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
