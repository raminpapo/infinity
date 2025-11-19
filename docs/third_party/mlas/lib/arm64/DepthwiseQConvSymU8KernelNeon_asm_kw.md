# Keywords Index: DepthwiseQConvSymU8KernelNeon.asm

**Source:** `third_party/mlas/lib/arm64/DepthwiseQConvSymU8KernelNeon.asm`
**Total Keywords:** 261

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `accumulators`

```
        cmp     x7,4
        ldp     q24,q25,[x16],#32           // init accumulators with bias
        csel    x15,x0,x15,lo               // x15 -> ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `add`

```

    Input (x0) - Supplies the address of the indirection buffer.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `additional`

```
 
    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `address`

```

    Input (x0) - Supplies the address of the indirection buffer.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `all`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `and`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `asm`

```

    DepthwiseQConvSymU8KernelNeon.asm

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## B

### `BlockLoopC16`

```

BlockLoopC16

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `BlockLoopC8`

```

BlockLoopC8
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `base`

```
 
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `bias`

```
        cmp     x7,4
        ldp     q24,q25,[x16],#32           // init accumulators with bias
        csel    x15,x0,x15,lo               // x15 -> ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `bit`

```
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
        dup     v8.4s,w10                   // bit flip vector
        ldr     x16,[x8,#ConvSymDepthwise...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `bits`

```
        //
        eor     v4.16b,v4.16b,v8.16b        // fix sign bits
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `block`

```
 
    PostProcessParams - Supplies the address of the post process parameter block.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `blocks`

```
        ldr     q2,[x12,x5]                 // A0 iter 1
        subs    x3,x3,2                     // decrement input blocks remaining
        mov  ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `broadcast`

```
        b.ne    SkipScaleBroadcast
        mov     v11.16b,v4.16b               // broadcast scale val if not per channel
        mov     v6.16b,v4.16...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `buffer`

```

    Input (x0) - Supplies the address of the indirection buffer.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `byte`

```
 
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## C

### `Channel`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ChannelCount`

```
 
    ChannelCount (x6) - Supplies the number of channels this iteration produces.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ChannelOffset`

```
 
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Channels`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwiseKernelFrame_KernelFlags`

```
#define  ConvSymDepthwiseKernelFrame_PostProcessParams     0 + ConvSymDepthwiseKernelFrame_SavedRegisters
#define  ConvSymDepthwiseKernelFrame_KernelF...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwiseKernelFrame_PostProcessParams`

```
#define  ConvSymDepthwiseKernelFrame_SavedRegisters            ConvSymDepthwiseKernelFrame_SavedNeonRegisters
#define  ConvSymDepthwiseKernelFrame_Pos...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwiseKernelFrame_SavedNeonRegisters`

```

#define  ConvSymDepthwiseKernelFrame_SavedNeonRegisters    (8 * 8)
#define  ConvSymDepthwiseKernelFrame_SavedRegisters            ConvSymDepthwiseKer...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwiseKernelFrame_SavedRegisters`

```
#define  ConvSymDepthwiseKernelFrame_SavedNeonRegisters    (8 * 8)
#define  ConvSymDepthwiseKernelFrame_SavedRegisters            ConvSymDepthwiseKern...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_Bias`

```

#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_Max`

```
#define  ConvSymDepthwisePostProcessParams_Min             16
#define  ConvSymDepthwisePostProcessParams_Max             20
#define  ConvSymDepthwiseP...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_Min`

```
#define  ConvSymDepthwisePostProcessParams_Scale           8
#define  ConvSymDepthwisePostProcessParams_Min             16
#define  ConvSymDepthwisePo...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_Scale`

```
#define  ConvSymDepthwisePostProcessParams_Bias            0
#define  ConvSymDepthwisePostProcessParams_Scale           8
#define  ConvSymDepthwisePos...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ConvSymDepthwisePostProcessParams_ZeroPoint`

```
#define  ConvSymDepthwisePostProcessParams_Max             20
#define  ConvSymDepthwisePostProcessParams_ZeroPoint       24

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `channel`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `channels`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `cmp`

```
        ldr     x16,[x8,#ConvSymDepthwisePostProcessParams_Bias]
        cmp     x7,2
        add     x9,x0,x3,lsl#3              // x9 -> &A1
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `compute`

```

    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `controlling`

```
 
    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `conv`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `convert`

```
Dequantization
        scvtf   v24.4s,v24.4s               // convert to float
        scvtf   v25.4s,v25.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `convolution`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `count`

```
 
        This implementation requires the count to be 16 or 8
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `csel`

```
        add     x15,x9,x3,lsl#4             // x15 -> &A3
        csel    x9,x0,x9,lo                 // x9 -> &A0 if OutputCount < 2
        csel    ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## D

### `DepthwiseQConvSymU8KernelNeon`

```

    DepthwiseQConvSymU8KernelNeon.asm

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `DequantC8`

```
        saddw2  v21.4s,v21.4s,v14.8h
        b       DequantC8

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Dequantization`

```
        saddw2  v23.4s,v23.4s,v15.8h
        b       Dequantization

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d10`

```
        PROLOG_NOP        mov     w10,#0x80808080
        PROLOG_SAVE_REG_PAIR      d10,d11,#16
        PROLOG_SAVE_REG_PAIR      d12,d13,#32
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d11`

```
        PROLOG_NOP        mov     w10,#0x80808080
        PROLOG_SAVE_REG_PAIR      d10,d11,#16
        PROLOG_SAVE_REG_PAIR      d12,d13,#32
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d12`

```
        PROLOG_SAVE_REG_PAIR      d10,d11,#16
        PROLOG_SAVE_REG_PAIR      d12,d13,#32
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d13`

```
        PROLOG_SAVE_REG_PAIR      d10,d11,#16
        PROLOG_SAVE_REG_PAIR      d12,d13,#32
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d14`

```
        PROLOG_SAVE_REG_PAIR      d12,d13,#32
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
        dup     v8.4s,w10                   // bit flip ve...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d15`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `d20`

```
        b.lo    ExitKernel                // exit if OutputCount < 4
        str     d20,[x2]
        b       ExitKernel
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `decrement`

```
        ldr     q2,[x12,x5]                 // A0 iter 1
        subs    x3,x3,2                     // decrement input blocks remaining
        mov  ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `define`

```

#define  ConvSymDepthwiseKernelFrame_SavedNeonRegisters    (8 * 8)
#define  ConvSymDepthwiseKernelFrame_SavedRegisters            ConvSymDepthwiseKer...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `depthwise`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `dequantization`

```
        // Loop epilogue (process last 2 pixels) mixed
        // with loading of dequantization params
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `dup`

```
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
        dup     v8.4s,w10                   // bit flip vector
        ldr     x16,[x8,#ConvSymDepthwise...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## E

### `END`

```
        b       ExitKernel
        NESTED_END MlasConvSymDepthwiseU8KernelNeon

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
ExitKernel
        EPILOG_RESTORE_REG_PAIR d14,d15,#48
        EPILOG_RESTORE_REG_PAIR d12,d13,#32
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR d8,d9,#64!
        EPILOG_RETURN

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EpilogueC16P1`

```
        mov     v23.16b,v27.16b
        b       EpilogueC16P1

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EpilogueC16P2`

```
        ldr     q4,[x10,x5]                 // A2 iter 0
        b.eq    EpilogueC16P2
        smull   v14.8h,v0.8b,v6.8b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EpilogueC16P3`

```
        smlal2  v13.8h,v1.16b,v2.16b
        b.eq    EpilogueC16P3             // 3 pixel remains      
        eor     v10.16b,v10.16b,v8.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EpilogueC8P1`

```
        mov     v21.16b,v25.16b
        b       EpilogueC8P1

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EpilogueC8P2`

```
        smull   v14.8h,v0.8b,v6.8b
        b.eq    EpilogueC8P2
        ldr     x10,[x0],#8                 // x10 -> A0 iter 2
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `EpilogueC8P3`

```
        ldr     d2,[x12,x5]                 // A2 iter 1
        b.eq    EpilogueC8P3                // 3 pixel remains      
        ldr     d10,[x13...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ExitKernel`

```
        st1     {v24.16b},[x2],x4
        b.lo    ExitKernel                // exit if OutputCount < 2
        st1     {v28.16b},[x2],x4
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `each`

```
//
// Process an input block of length Channels for each element of the kernel.
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `element`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `elements`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `eor`

```
        //
        eor     v4.16b,v4.16b,v8.16b        // fix sign bits
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `epilogue`

```
        //
        // Loop epilogue (process last 2 pixels) mixed
        // with loading of dequantization params
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `exit`

```
        st1     {v24.16b},[x2],x4
        b.lo    ExitKernel                // exit if OutputCount < 2
        st1     {v28.16b},[x2],x4
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## F

### `Filter`

```
 
    Filter (x1) - Supplies the address of the filter buffer.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `fcvtns`

```
        fmul    v23.4s,v23.4s,v9.4s
        fcvtns  v24.4s,v24.4s               // convert to int
        fcvtns  v25.4s,v25.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `filter`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `fix`

```
        //
        eor     v4.16b,v4.16b,v8.16b        // fix sign bits
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `flags`

```
 
    KernelFlags - Supplies additional flags controlling the operation.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `flip`

```
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
        dup     v8.4s,w10                   // bit flip vector
        ldr     x16,[x8,#ConvSymDepthwise...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `float`

```
Dequantization
        scvtf   v24.4s,v24.4s               // convert to float
        scvtf   v25.4s,v25.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `fmul`

```
SkipScaleBroadcast
        fmul    v24.4s,v24.4s,v4.4s         // multiply by scale
        fmul    v25.4s,v25.4s,v11.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `for`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `frame`

```
//
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `from`

```
 
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## I

### `Input`

```

    Input (x0) - Supplies the address of the indirection buffer.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `implementation`

```
 
        This implementation requires the count to be 16 or 8
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `implements`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `indirection`

```

    Input (x0) - Supplies the address of the indirection buffer.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `init`

```
        cmp     x7,4
        ldp     q24,q25,[x16],#32           // init accumulators with bias
        csel    x15,x0,x15,lo               // x15 -> ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `inner`

```

    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `input`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `int`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `int16`

```
        fcvtns  v23.4s,v23.4s
        sqxtn   v24.4h,v24.4s               // shorten to int16
        sqxtn   v26.4h,v26.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `int8`

```
        sqadd   v22.8h,v22.8h,v0.8h
        sqxtun  v24.8b,v24.8h               // shorten to int8
        sqxtun2 v24.16b,v26.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `integer`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `iter`

```
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `iteration`

```
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## K

### `KernelFlags`

```
#define  ConvSymDepthwiseKernelFrame_PostProcessParams     0 + ConvSymDepthwiseKernelFrame_SavedRegisters
#define  ConvSymDepthwiseKernelFrame_KernelF...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `KernelSize`

```

    KernelSize (x3) - Supplies the size of the kernel.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `kernel`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `kernels`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Loop`

```

BlockLoopC16

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `last`

```
        //
        // Loop epilogue (process last 2 pixels) mixed
        // with loading of dequantization params
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `layout`

```
//
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ld1`

```
        mov     v29.16b,v25.16b
        ld1     {v0.16b},[x1],x4            // filter iter 0
        ld1     {v1.16b},[x1],x4            // filter ite...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ld1r`

```
        tst     w9,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        ld1r    {v4.4s},[x12]               // load scale val
        b.eq    SkipScaleVecLoa...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ldp`

```
        cmp     x7,4
        ldp     q24,q25,[x16],#32           // init accumulators with bias
        csel    x15,x0,x15,lo               // x15 -> ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ldr`

```
        PROLOG_SAVE_REG_PAIR      d8,d9,#-64!
        PROLOG_NOP        ldr     x8,[sp,#ConvSymDepthwiseKernelFrame_PostProcessParams]
        PROLOG_...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `length`

```
//
// Process an input block of length Channels for each element of the kernel.
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `load`

```
        //
        // Process 2 pixels, and load next two pixels
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `loading`

```
        // Loop epilogue (process last 2 pixels) mixed
        // with loading of dequantization params
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `lsl`

```
        cmp     x7,2
        add     x9,x0,x3,lsl#3              // x9 -> &A1
        add     x14,x0,x3,lsl#4             // x14 -> &A2
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_INPUT_DIRECT`

```

#define  MLAS_CONV_SYM_FLAG_INPUT_DIRECT                   1
#define  MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE              2
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE`

```
#define  MLAS_CONV_SYM_FLAG_INPUT_DIRECT                   1
#define  MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE              2

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `MlasConvSymDepthwiseU8KernelNeon`

```

        NESTED_ENTRY MlasConvSymDepthwiseU8KernelNeon

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `mixed`

```
        //
        // Loop epilogue (process last 2 pixels) mixed
        // with loading of dequantization params
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `module`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `mov`

```
        PROLOG_NOP        ldr     x8,[sp,#ConvSymDepthwiseKernelFrame_PostProcessParams]
        PROLOG_NOP        mov     w10,#0x80808080
        PRO...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `multiply`

```
SkipScaleBroadcast
        fmul    v24.4s,v24.4s,v4.4s         // multiply by scale
        fmul    v25.4s,v25.4s,v11.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## N

### `NESTED_END`

```
        b       ExitKernel
        NESTED_END MlasConvSymDepthwiseU8KernelNeon

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasConvSymDepthwiseU8KernelNeon

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `need`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `next`

```
        //
        // Process 2 pixels, and load next two pixels
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `not`

```
        b.ne    SkipScaleBroadcast
        mov     v11.16b,v4.16b               // broadcast scale val if not per channel
        mov     v6.16b,v4.16...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `number`

```
 
    Channels (x4) - Supplies the number of input and output channels.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## O

### `Output`

```

    Output (x2) - Supplies the address of the output buffer.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `OutputCount`

```
 
    OutputCount (x7)- Supplies the number of output elements this iteration produces.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `offset`

```
 
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `operation`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `output`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## P

### `PROLOG_NOP`

```
        PROLOG_SAVE_REG_PAIR      d8,d9,#-64!
        PROLOG_NOP        ldr     x8,[sp,#ConvSymDepthwiseKernelFrame_PostProcessParams]
        PROLOG_...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR      d8,d9,#-64!
        PROLOG_NOP        ldr     x8,[sp,#ConvSymDepthwiseKernelFrame_PostProcessParams]
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `PostProcessParams`

```
#define  ConvSymDepthwiseKernelFrame_SavedRegisters            ConvSymDepthwiseKernelFrame_SavedNeonRegisters
#define  ConvSymDepthwiseKernelFrame_Pos...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ProcC16P1`

```
        ldp     q26,q27,[x16]
        b.eq    ProcC16P1

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `ProcC8P1`

```
        cmp     x3,1
        b.eq    ProcC8P1

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Process`

```
#define  ConvSymDepthwiseKernelFrame_SavedRegisters            ConvSymDepthwiseKernelFrame_SavedNeonRegisters
#define  ConvSymDepthwiseKernelFrame_Pos...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Process16Channels`

```

Process16Channels
        cmp     x3,1
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Process8Channels`

```
        ldr     x10,[x0],#8                 // x10 -> A0 iter 0
        b.lo    Process8Channels

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `parameter`

```
 
    PostProcessParams - Supplies the address of the post process parameter block.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `params`

```
        // Loop epilogue (process last 2 pixels) mixed
        // with loading of dequantization params
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `per`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `pixel`

```
        //
        // Process 2 pixels, and load next two pixels
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `pixels`

```
        //
        // Process 2 pixels, and load next two pixels
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `point`

```
        sqxtn2  v22.8h,v23.4s
        sqadd   v24.8h,v24.8h,v0.8h         // add zero point
        sqadd   v26.8h,v26.8h,v0.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `post`

```
 
    PostProcessParams - Supplies the address of the post process parameter block.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `preserved`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `process`

```
 
    PostProcessParams - Supplies the address of the post process parameter block.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `produces`

```
 
    ChannelCount (x6) - Supplies the number of channels this iteration produces.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## Q

### `q10`

```
        mov     v19.16b,v27.16b
        ldr     q10,[x13,x5]                // A1 iter 1
        mov     v22.16b,v26.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `q11`

```
        b.eq    SkipScaleVecLoad2
        ldp     q4,q11,[x12],#32            // load scale vector if per channel
        ldp     q6,q9,[x12]
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `q20`

```
        b.lo    ExitKernel                // exit if OutputCount < 4
        str     q20,[x2]

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `q24`

```
        cmp     x7,4
        ldp     q24,q25,[x16],#32           // init accumulators with bias
        csel    x15,x0,x15,lo               // x15 -> ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `q25`

```
        cmp     x7,4
        ldp     q24,q25,[x16],#32           // init accumulators with bias
        csel    x15,x0,x15,lo               // x15 -> ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `q26`

```
        cmp     x3,1
        ldp     q26,q27,[x16]
        b.eq    ProcC16P1
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `q27`

```
        cmp     x3,1
        ldp     q26,q27,[x16]
        b.eq    ProcC16P1
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `quantized`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `range`

```
 
        This implementation requires the count to be in the range 1 to 2.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `reachable`

```
        // Channel 16 kernel size 1
        // TODO!! is this reachable at all?
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `remaining`

```
        ldr     q2,[x12,x5]                 // A0 iter 1
        subs    x3,x3,2                     // decrement input blocks remaining
        mov  ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `remains`

```
        smlal2  v13.8h,v1.16b,v2.16b
        b.eq    EpilogueC16P3             // 3 pixel remains      
        eor     v10.16b,v10.16b,v8.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `requires`

```
 
        This implementation requires the count to be 16 or 8
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `routine`

```

    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `row`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `rows`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## S

### `SkipScaleBroadcast`

```
        scvtf   v23.4s,v23.4s
        b.ne    SkipScaleBroadcast
        mov     v11.16b,v4.16b               // broadcast scale val if not per channe...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `SkipScaleBroadcastC8`

```
        scvtf   v21.4s,v21.4s
        b.ne    SkipScaleBroadcastC8
        mov     v11.16b,v4.16b              // broadcast scale val if not per chann...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `SkipScaleVecLoad`

```
        ld1r    {v4.4s},[x12]               // load scale val
        b.eq    SkipScaleVecLoad2
        ldp     q4,q11,[x12],#32            // load sc...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `SkipScaleVecLoad2`

```
        ld1r    {v4.4s},[x12]               // load scale val
        b.eq    SkipScaleVecLoad2
        ldp     q4,q11,[x12],#32            // load sc...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `SkipScaleVecLoad2C8`

```
        ld1r    {v4.4s},[x12]               // load scale val
        b.eq    SkipScaleVecLoad2C8
        ldp     q4,q11,[x12],#32            // load ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `SkipScaleVecLoadC8`

```
        ld1r    {v4.4s},[x12]               // load scale val
        b.eq    SkipScaleVecLoadC8
        ldp     q4,q11,[x12]                // load s...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Stack`

```
//
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `Supplies`

```

    Input (x0) - Supplies the address of the indirection buffer.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `saddw`

```
        ldr     q10,[x13,x5]                // A3 iter 1
        saddw   v24.4s,v24.4s,v12.4h
        saddw2  v25.4s,v25.4s,v12.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `saddw2`

```
        saddw   v24.4s,v24.4s,v12.4h
        saddw2  v25.4s,v25.4s,v12.8h
        ldr     x13,[x9],#8                 // x13 -> A1 iter 3
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `scale`

```
        tst     w9,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        ld1r    {v4.4s},[x12]               // load scale val
        b.eq    SkipScaleVecLoa...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `scvtf`

```
Dequantization
        scvtf   v24.4s,v24.4s               // convert to float
        scvtf   v25.4s,v25.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `set`

```
    This routine is the inner kernel to compute a depthwise convolution for the
    elements of an output row for a set of filter rows.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `shorten`

```
        fcvtns  v23.4s,v23.4s
        sqxtn   v24.4h,v24.4s               // shorten to int16
        sqxtn   v26.4h,v26.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `sign`

```
        //
        eor     v4.16b,v4.16b,v8.16b        // fix sign bits
        smull   v12.8h,v0.8b,v4.8b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `single`

```
        //
        // Loop epilogue (process last single pixel) mixed with loading of dequantization params
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `size`

```

    KernelSize (x3) - Supplies the size of the kernel.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `smlal`

```
        ldr     q6,[x11,x5]                 // A3 iter 0
        smlal   v12.8h,v1.8b,v2.8b
        ldr     x11,[x9],#8                 // x11 -> A1 i...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `smlal2`

```
        ldr     x11,[x9],#8                 // x11 -> A1 iter 2
        smlal2  v13.8h,v1.16b,v2.16b
        b.eq    EpilogueC16P3             // 3 pi...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `smull`

```
        eor     v4.16b,v4.16b,v8.16b        // fix sign bits
        smull   v12.8h,v0.8b,v4.8b
        smull2  v13.8h,v0.16b,v4.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `smull2`

```
        smull   v12.8h,v0.8b,v4.8b
        smull2  v13.8h,v0.16b,v4.16b
        eor     v6.16b,v6.16b,v8.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `sqadd`

```
        sqxtn2  v22.8h,v23.4s
        sqadd   v24.8h,v24.8h,v0.8h         // add zero point
        sqadd   v26.8h,v26.8h,v0.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `sqxtn`

```
        fcvtns  v23.4s,v23.4s
        sqxtn   v24.4h,v24.4s               // shorten to int16
        sqxtn   v26.4h,v26.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `sqxtn2`

```
        sqxtn   v26.4h,v26.4s
        sqxtn2  v24.8h,v25.4s
        sqxtn2  v26.8h,v27.4s
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `sqxtun`

```
        sqadd   v22.8h,v22.8h,v0.8h
        sqxtun  v24.8b,v24.8h               // shorten to int8
        sqxtun2 v24.16b,v26.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `sqxtun2`

```
        sqxtun  v24.8b,v24.8h               // shorten to int8
        sqxtun2 v24.16b,v26.8h
        sqxtun  v28.8b,v28.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `st1`

```
        cmp     x7,2                        // OutputCount < 2 ?
        st1     {v24.16b},[x2],x4
        b.lo    ExitKernel                // exit i...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `str`

```

Abstract:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `subs`

```
        ldr     q2,[x12,x5]                 // A0 iter 1
        subs    x3,x3,2                     // decrement input blocks remaining
        mov  ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `symmetrically`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `TODO`

```
        // Channel 16 kernel size 1
        // TODO!! is this reachable at all?
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `This`

```

    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `this`

```
    ChannelOffset (x5) - Supplies the byte offset from the indirection buffer base
        address for this iteration.
 
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `tst`

```
        smlal2  v15.8h,v1.16b,v10.16b
        tst     w9,#MLAS_CONV_SYM_FLAG_PER_CHANNEL_SCALE
        ld1r    {v4.4s},[x12]               // load sca...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `two`

```
        //
        // Process 2 pixels, and load next two pixels
        //
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `unroll`

```
// Filter:  v0,
//          v1       // unroll
// Input:
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `used`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v10`

```
// x9  -> x11 -> v6
//     -> x13 -> v10 // unroll
// x14 -> x10 -> v4
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v11`

```
        b.ne    SkipScaleBroadcast
        mov     v11.16b,v4.16b               // broadcast scale val if not per channel
        mov     v6.16b,v4.16...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v12`

```
        eor     v4.16b,v4.16b,v8.16b        // fix sign bits
        smull   v12.8h,v0.8b,v4.8b
        smull2  v13.8h,v0.16b,v4.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v13`

```
        smull   v12.8h,v0.8b,v4.8b
        smull2  v13.8h,v0.16b,v4.16b
        eor     v6.16b,v6.16b,v8.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v14`

```
        b.eq    EpilogueC16P2
        smull   v14.8h,v0.8b,v6.8b
        ldr     x10,[x0],#8                 // x10 -> A0 iter 2
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v15`

```
        ldr     x10,[x0],#8                 // x10 -> A0 iter 2
        smull2  v15.8h,v0.16b,v6.16b
        eor     v2.16b,v2.16b,v8.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v16`

```
        ld1     {v1.16b},[x1],x4            // filter iter 1
        mov     v16.16b,v24.16b
        mov     v17.16b,v25.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v17`

```
        mov     v16.16b,v24.16b
        mov     v17.16b,v25.16b
        ldr     q4,[x10,x5]                 // A0 iter 0
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v18`

```
        subs    x3,x3,2                     // decrement input blocks remaining
        mov     v18.16b,v26.16b
        ldr     x12,[x14],#8          ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v19`

```
        ldr     x12,[x14],#8                // x12 -> A2 iter 1
        mov     v19.16b,v27.16b
        ldr     q10,[x13,x5]                // A1 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v20`

```
        ldr     q4,[x10,x5]                 // A0 iter 0
        mov     v20.16b,v24.16b
        ldr     x10,[x14],#8                // x10 -> A2 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v21`

```
        ldr     x10,[x14],#8                // x10 -> A2 iter 0
        mov     v21.16b,v25.16b
        ldr     q6,[x11,x5]                 // A1 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v22`

```
        ldr     q10,[x13,x5]                // A1 iter 1
        mov     v22.16b,v26.16b
        ldr     x13,[x15],#8                // x13 -> A3 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v23`

```
        ldr     x13,[x15],#8                // x13 -> A3 iter 1
        mov     v23.16b,v27.16b

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v24`

```
        ldr     x13,[x9],#8                 // x13 -> A1 iter 1
        mov     v28.16b,v24.16b
        mov     v29.16b,v25.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v25`

```
        mov     v28.16b,v24.16b
        mov     v29.16b,v25.16b
        ld1     {v0.16b},[x1],x4            // filter iter 0
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v26`

```
        ldr     q6,[x11,x5]                 // A1 iter 0
        mov     v30.16b,v26.16b
        ldr     x11,[x15],#8                // x11 -> A3 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v27`

```
        ldr     x11,[x15],#8                // x11 -> A3 iter 0
        mov     v31.16b,v27.16b
        ldr     q2,[x12,x5]                 // A0 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v28`

```
        ldr     x13,[x9],#8                 // x13 -> A1 iter 1
        mov     v28.16b,v24.16b
        mov     v29.16b,v25.16b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v29`

```
        mov     v28.16b,v24.16b
        mov     v29.16b,v25.16b
        ld1     {v0.16b},[x1],x4            // filter iter 0
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v30`

```
        ldr     q6,[x11,x5]                 // A1 iter 0
        mov     v30.16b,v26.16b
        ldr     x11,[x15],#8                // x11 -> A3 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `v31`

```
        ldr     x11,[x15],#8                // x11 -> A3 iter 0
        mov     v31.16b,v27.16b
        ldr     q2,[x12,x5]                 // A0 iter...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `val`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `values`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `vector`

```
        PROLOG_SAVE_REG_PAIR      d14,d15,#48
        dup     v8.4s,w10                   // bit flip vector
        ldr     x16,[x8,#ConvSymDepthwise...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## W

### `w10`

```
        PROLOG_NOP        ldr     x8,[sp,#ConvSymDepthwiseKernelFrame_PostProcessParams]
        PROLOG_NOP        mov     w10,#0x80808080
        PRO...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `w15`

```
        eor     v6.16b,v6.16b,v8.16b
        ldr     w15,[x8,#ConvSymDepthwisePostProcessParams_ZeroPoint]
        smull   v14.8h,v0.8b,v6.8b
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `with`

```
    This module implements the kernels for the depthwise convolution
    operation with symmetrically quantized integer values

```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## X

### `x10`

```
        cmp     x6,16
        ldr     x10,[x0],#8                 // x10 -> A0 iter 0
        b.lo    Process8Channels
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x11`

```
        csel    x14,x0,x14,ls               // x14 -> &A0 if OutputCount <= 2
        ldr     x11,[x9],#8                 // x11 -> A1 iter 0
        ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x12`

```
// x0  -> x10 -> v4
//     -> x12 -> v2  // unroll
// x9  -> x11 -> v6
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x13`

```
// x9  -> x11 -> v6
//     -> x13 -> v10 // unroll
// x14 -> x10 -> v4
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x14`

```
        add     x9,x0,x3,lsl#3              // x9 -> &A1
        add     x14,x0,x3,lsl#4             // x14 -> &A2
        add     x15,x9,x3,lsl#4    ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x15`

```
        add     x14,x0,x3,lsl#4             // x14 -> &A2
        add     x15,x9,x3,lsl#4             // x15 -> &A3
        csel    x9,x0,x9,lo       ...
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x16`

```
        dup     v8.4s,w10                   // bit flip vector
        ldr     x16,[x8,#ConvSymDepthwisePostProcessParams_Bias]
        cmp     x7,2
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x19`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)

### `x30`

```
// Stack frame layout for the depthwise conv kernel.
// d8-d15, x19-x30 need to be preserved if used
//
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


## Z

### `zero`

```
        sqxtn2  v22.8h,v23.4s
        sqadd   v24.8h,v24.8h,v0.8h         // add zero point
        sqadd   v26.8h,v26.8h,v0.8h
```

[↑ Back to docs](DepthwiseQConvSymU8KernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
