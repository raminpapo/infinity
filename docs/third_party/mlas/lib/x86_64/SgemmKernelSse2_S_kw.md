# Keywords Index: SgemmKernelSse2.S

**Source:** `third_party/mlas/lib/x86_64/SgemmKernelSse2.S`
**Total Keywords:** 194

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `AccumulateAndStoreBlock`

```
        jb      .LOutputPartial16xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 4
        add     rdx,16*4                    # advance matri...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `above`

```
.LProcessRemaining16xNBlocks\@:
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutput16xNBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `accumulators`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `add`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `addps`

```
        mulps   xmm5,xmm2
        addps   xmm8,xmm4
        addps   xmm9,xmm5
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `address`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `addss`

```
        jnz     .LSkipAccumulateOutput1xN\@
        EmitIfCountGE \RowCount\(), 1, "addss xmm8,[rdx]"
        EmitIfCountGE \RowCount\(), 2, "addss xm...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `advance`

```
        ComputeBlockSseBy16 2, 16*4, 0x55
        sub     rsi,-32*4                   # advance matrix B by 32 columns
        ComputeBlockSseBy16 2, ...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `alpha`

```
.LOutput16xNBlock\@:
        movss   xmm2,.LFgemmKernelFrame_alpha[rsp]
        shufps  xmm2,xmm2,0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `argument`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "SgemmKernelCommon.h"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## B

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `bytes`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## C

### `ComputeBlockSseBy16`

```

        .macro ComputeBlockSseBy16 RowCount, VectorOffset, Shuffle

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `CountK`

```
        EmitIfCountGE \RowCount\(), 2, "xorps xmm15,xmm15"
        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `check`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        and     r9d,3                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `cmp`

```
        add     r9,16                       # correct for over-subtract above
        cmp     r9,4
        jb      .LOutputPartialLessThan4xNBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `code`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `column`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `columns`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `compute`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `correct`

```
.LProcessRemaining16xNBlocks\@:
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutput16xNBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `count`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        and     r9d,3                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `data`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `dec`

```
        add     rdi,4                       # advance matrix A by 1 column
        dec     rbp
        jne     .LCompute16xNBlockBy1Loop\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `down`

```
        EmitIfCountGE \RowCount\(), 1, "movaps xmm8,xmm11"
                                            # shift remaining elements down
        EmitIfC...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## E

### `EmitIfCountGE`

```
.LProcessNextColumnLoop16xN\@:
        EmitIfCountGE \RowCount\(), 1, "xorps xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "xorps xmm9,xmm9"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ExitKernel`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `element`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `end`

```
        movaps  xmm7,xmm5
.endif
        mulps   xmm4,xmm2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `endif`

```
        movaps  xmm7,xmm5
.endif
        mulps   xmm4,xmm2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `extract`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## F

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `FgemmKernelSse2Common`

```
#include "SgemmKernelCommon.h"
#include "FgemmKernelSse2Common.h"

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `FgemmKernelSse2Function`

```

FgemmKernelSse2Function MlasGemmFloatKernelSse

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `four`

```

    xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `frame`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Generate`

```
//
// Generate the GEMM kernel.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `generates`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ifb`

```
        EmitIfCountGE \RowCount\(), 2, "movss [rdx+rax],xmm12"
.ifb \Fallthrough\()
        jmp     .LExitKernel
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "SgemmKernelCommon.h"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `into`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `iterate`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## J

### `jae`

```
        sub     rbp,4
        jae     .LCompute16xNBlockBy4Loop\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jmp`

```
        jnz     .LProcessNextColumnLoop16xN\@
        jmp     .LExitKernel

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jne`

```
        dec     rbp
        jne     .LCompute16xNBlockBy1Loop\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `jnz`

```
        test    r9,r9
        jnz     .LProcessNextColumnLoop16xN\@
        jmp     .LExitKernel
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## L

### `LCompute16xNBlockBy1Loop`

```

.LCompute16xNBlockBy1Loop\@:
        EmitIfCountGE \RowCount\(), 1, "movss xmm0,[rdi]"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LCompute16xNBlockBy4Loop`

```

.LCompute16xNBlockBy4Loop\@:
        EmitIfCountGE \RowCount\(), 1, "movups xmm0,XMMWORD PTR [rdi]"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LExitKernel`

```
        jnz     .LProcessNextColumnLoop16xN\@
        jmp     .LExitKernel

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LFgemmKernelFrame_alpha`

```
.LOutput16xNBlock\@:
        movss   xmm2,.LFgemmKernelFrame_alpha[rsp]
        shufps  xmm2,xmm2,0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutput16xNBlock`

```
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutput16xNBlock\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputPartial16xNBlock`

```
        sub     r9,16
        jb      .LOutputPartial16xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputPartial1xNBlock`

```
        test    r9d,2
        jz      .LOutputPartial1xNBlock\@
        test    r15b,r15b                   # ZeroMode?
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputPartialLessThan12xNBlock`

```
        cmp     r9,12
        jb      .LOutputPartialLessThan12xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 3
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputPartialLessThan4xNBlock`

```
        cmp     r9,4
        jb      .LOutputPartialLessThan4xNBlock\@
        cmp     r9,8
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LOutputPartialLessThan8xNBlock`

```
        cmp     r9,8
        jb      .LOutputPartialLessThan8xNBlock\@
        cmp     r9,12
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessNextColumnLoop16xN`

```

.LProcessNextColumnLoop16xN\@:
        EmitIfCountGE \RowCount\(), 1, "xorps xmm8,xmm8"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LProcessRemaining16xNBlocks`

```
        sub     rbp,4
        jb      .LProcessRemaining16xNBlocks\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateOutput1xN`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput1xN\@
        EmitIfCountGE \RowCount\(), 1, "addss xmm8...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `LSkipAccumulateOutput2xN`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput2xN\@
        EmitIfCountGE \RowCount\(), 1, "movsd xmm0...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `length`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `loaded`

```

    xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `MlasGemmFloatKernelSse`

```

FgemmKernelSse2Function MlasGemmFloatKernelSse

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "SgemmKernelCommon.h"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `mask`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `mov`

```

        movaps  xmm4,XMMWORD PTR [rsi+\VectorOffset\()]
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movaps`

```

        movaps  xmm4,XMMWORD PTR [rsi+\VectorOffset\()]
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movhlps`

```
        jz      .LExitKernel
        EmitIfCountGE \RowCount\(), 1, "movhlps xmm8,xmm8"
                                            # shift third elem...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movsd`

```
        jnz     .LSkipAccumulateOutput2xN\@
        EmitIfCountGE \RowCount\(), 1, "movsd xmm0,QWORD PTR [rdx]"
        EmitIfCountGE \RowCount\(), 2,...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movss`

```
.LCompute16xNBlockBy1Loop\@:
        EmitIfCountGE \RowCount\(), 1, "movss xmm0,[rdi]"
        EmitIfCountGE \RowCount\(), 2, "movss xmm1,[rdi+r10]"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `movups`

```
.LCompute16xNBlockBy4Loop\@:
        EmitIfCountGE \RowCount\(), 1, "movups xmm0,XMMWORD PTR [rdi]"
        EmitIfCountGE \RowCount\(), 2, "movups xmm...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `mulps`

```
.endif
        mulps   xmm4,xmm2
        mulps   xmm5,xmm2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## O

### `Output`

```
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutput16xNBlock\@

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `odd`

```
        EmitIfCountGE \RowCount\(), 2, "movsd QWORD PTR [rdx+rax],xmm12"
        test    r9d,1                       # check if remaining count is odd...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `one`

```
    xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `output`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `over`

```
    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## P

### `PTR`

```

        movaps  xmm4,XMMWORD PTR [rsi+\VectorOffset\()]
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `partial`

```
//
// Output a partial 16xN block to the matrix.
//
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `plus`

```
    xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `pshufd`

```
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
        pshufd  xmm2,xmm0,\Shuffle\()
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## Q

### `QWORD`

```
        jnz     .LSkipAccumulateOutput2xN\@
        EmitIfCountGE \RowCount\(), 1, "movsd xmm0,QWORD PTR [rdx]"
        EmitIfCountGE \RowCount\(), 2,...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## R

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `r10`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `r11`

```

    r11 - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `r15`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `r15b`

```
        jz      .LOutputPartial1xNBlock\@
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput2xN\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `r9d`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        and     r9d,3                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rax`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rbp`

```
        EmitIfCountGE \RowCount\(), 2, "xorps xmm15,xmm15"
        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rcx`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rdi`

```

    rdi - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of matrix C.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `reload`

```
        EmitIfCountGE \RowCount\(), 2, "xorps xmm15,xmm15"
        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `remaining`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        and     r9d,3                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `rsp`

```
.LOutput16xNBlock\@:
        movss   xmm2,.LFgemmKernelFrame_alpha[rsp]
        shufps  xmm2,xmm2,0
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `SgemmKernelCommon`

```
#include "asmmacro.h"
#include "SgemmKernelCommon.h"
#include "FgemmKernelSse2Common.h"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `SgemmKernelSse2`

```

    SgemmKernelSse2.s

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Shuffle`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Stores`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `shift`

```
        EmitIfCountGE \RowCount\(), 1, "movaps xmm8,xmm11"
                                            # shift remaining elements down
        EmitIfC...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `shuffle`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `shufps`

```
        movss   xmm2,.LFgemmKernelFrame_alpha[rsp]
        shufps  xmm2,xmm2,0
        EmitIfCountGE \RowCount\(), 1, "mulps xmm8,xmm2"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `small`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        and     r9d,3                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `stack`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `sub`

```
        mov     rbp,rcx                     # reload CountK
        sub     rbp,4
        jb      .LProcessRemaining16xNBlocks\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `subtract`

```
.LProcessRemaining16xNBlocks\@:
        add     rbp,4                       # correct for over-subtract above
        jz      .LOutput16xNBlock\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `test`

```
        mov     rdi,r11                     # reload matrix A
        test    r9,r9
        jnz     .LProcessNextColumnLoop16xN\@
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `third`

```
        EmitIfCountGE \RowCount\(), 1, "movhlps xmm8,xmm8"
                                            # shift third element down
        EmitIfCountG...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## X

### `XMMWORD`

```

        movaps  xmm4,XMMWORD PTR [rsi+\VectorOffset\()]
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm0`

```

    xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm1`

```

    xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm10`

```
        mulps   xmm5,xmm2
        addps   xmm10,xmm4
        addps   xmm11,xmm5
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm11`

```
        addps   xmm10,xmm4
        addps   xmm11,xmm5
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm12`

```
        mulps   xmm7,xmm3
        addps   xmm12,xmm6
        addps   xmm13,xmm7
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm13`

```
        addps   xmm12,xmm6
        addps   xmm13,xmm7
.endif
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm14`

```
        mulps   xmm7,xmm3
        addps   xmm14,xmm6
        addps   xmm15,xmm7
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm15`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm2`

```
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
        pshufd  xmm2,xmm0,\Shuffle\()
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm3`

```
.if \RowCount\() == 2
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm6,xmm4
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm4`

```

        movaps  xmm4,XMMWORD PTR [rsi+\VectorOffset\()]
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm5`

```
        movaps  xmm4,XMMWORD PTR [rsi+\VectorOffset\()]
        movaps  xmm5,XMMWORD PTR [rsi+\VectorOffset\()+16]
        pshufd  xmm2,xmm0,\Shuffle\...
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm6`

```
        pshufd  xmm3,xmm1,\Shuffle\()
        movaps  xmm6,xmm4
        movaps  xmm7,xmm5
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm7`

```
        movaps  xmm6,xmm4
        movaps  xmm7,xmm5
.endif
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm8`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xmm9`

```
        addps   xmm8,xmm4
        addps   xmm9,xmm5
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)

### `xorps`

```
.LProcessNextColumnLoop16xN\@:
        EmitIfCountGE \RowCount\(), 1, "xorps xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "xorps xmm9,xmm9"
```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


## Z

### `ZeroMode`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelSse2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
