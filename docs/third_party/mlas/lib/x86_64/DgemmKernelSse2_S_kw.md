# Keywords Index: DgemmKernelSse2.S

**Source:** `third_party/mlas/lib/x86_64/DgemmKernelSse2.S`
**Total Keywords:** 172

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `AccumulateAndStoreBlock`

```
        jb      .LOutputPartial8xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 4
        add     rdx,8*8                     # advance matrix...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `above`

```
.LOutputPartial8xNBlock\@:
        add     r9,8                        # correct for over-subtract above
        cmp     r9,2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `accumulators`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `add`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `addpd`

```
        mulpd   xmm5,xmm0
        addpd   xmm8,xmm4
        addpd   xmm9,xmm5
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `address`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `addsd`

```
        jnz     .LSkipAccumulateOutput1xN\@
        EmitIfCountGE \RowCount\(), 1, "addsd xmm8,[rdx]"
        EmitIfCountGE \RowCount\(), 2, "addsd xm...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `advance`

```
        ComputeBlockSseBy8 \RowCount\()
        add     rsi,8*8                     # advance matrix B by 8 columns
        add     rdi,8             ...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `alpha`

```
.LOutput8xNBlock\@:
        movsd   xmm2,.LFgemmKernelFrame_alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `argument`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "DgemmKernelCommon.h"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## B

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `bytes`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## C

### `ComputeBlockSseBy8`

```

        .macro ComputeBlockSseBy8 RowCount

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `CountK`

```
        EmitIfCountGE \RowCount\(), 2, "xorpd xmm15,xmm15"
        mov     rbp,rcx                     # reload CountK

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `check`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        test    r9d,1                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `cmp`

```
        add     r9,8                        # correct for over-subtract above
        cmp     r9,2
        jb      .LOutputPartial1xNBlock\@
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `code`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `column`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `columns`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `compute`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `correct`

```
.LOutputPartial8xNBlock\@:
        add     r9,8                        # correct for over-subtract above
        cmp     r9,2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `count`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        test    r9d,1                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `DgemmKernelCommon`

```
#include "asmmacro.h"
#include "DgemmKernelCommon.h"
#include "FgemmKernelSse2Common.h"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `DgemmKernelSse2`

```

    DgemmKernelSse2.s

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `data`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `dec`

```
        add     rdi,8                       # advance matrix A by 1 column
        dec     rbp
        jne     .LCompute8xNBlockBy1Loop\@
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `double`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `down`

```
        EmitIfCountGE \RowCount\(), 1, "movapd xmm8,xmm11"
                                            # shift remaining elements down
        EmitIfC...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## E

### `EmitIfCountGE`

```
.LProcessNextColumnLoop8xN\@:
        EmitIfCountGE \RowCount\(), 1, "xorpd xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "xorpd xmm9,xmm9"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `ExitKernel`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `elements`

```

    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `end`

```
        movapd  xmm7,xmm5
.endif
        mulpd   xmm4,xmm0
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `endif`

```
        movapd  xmm7,xmm5
.endif
        mulpd   xmm4,xmm0
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## F

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `FgemmKernelSse2Common`

```
#include "DgemmKernelCommon.h"
#include "FgemmKernelSse2Common.h"

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `FgemmKernelSse2Function`

```

FgemmKernelSse2Function MlasGemmDoubleKernelSse

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `for`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `frame`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `from`

```

    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Generate`

```
//
// Generate the GEMM kernel.
//
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `generates`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `ifb`

```
        EmitIfCountGE \RowCount\(), 2, "movsd [rdx+rax],xmm12"
.ifb \Fallthrough\()
        jmp     .LExitKernel
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `implements`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "DgemmKernelCommon.h"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `into`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `iterate`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## J

### `jmp`

```
        jnz     .LProcessNextColumnLoop8xN\@
        jmp     .LExitKernel

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `jne`

```
        dec     rbp
        jne     .LCompute8xNBlockBy1Loop\@

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `jnz`

```
        test    r9,r9
        jnz     .LProcessNextColumnLoop8xN\@
        jmp     .LExitKernel
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## L

### `LCompute8xNBlockBy1Loop`

```

.LCompute8xNBlockBy1Loop\@:
        EmitIfCountGE \RowCount\(), 1, "movsd xmm0,[rdi]"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LExitKernel`

```
        jnz     .LProcessNextColumnLoop8xN\@
        jmp     .LExitKernel

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LFgemmKernelFrame_alpha`

```
.LOutput8xNBlock\@:
        movsd   xmm2,.LFgemmKernelFrame_alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LOutput8xNBlock`

```

.LOutput8xNBlock\@:
        movsd   xmm2,.LFgemmKernelFrame_alpha[rsp]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LOutputPartial1xNBlock`

```
        cmp     r9,2
        jb      .LOutputPartial1xNBlock\@
        cmp     r9,4
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LOutputPartial8xNBlock`

```
        sub     r9,8
        jb      .LOutputPartial8xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 4
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LOutputPartialLessThan4xNBlock`

```
        cmp     r9,4
        jb      .LOutputPartialLessThan4xNBlock\@
        cmp     r9,6
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LOutputPartialLessThan6xNBlock`

```
        cmp     r9,6
        jb      .LOutputPartialLessThan6xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 3
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LProcessNextColumnLoop8xN`

```

.LProcessNextColumnLoop8xN\@:
        EmitIfCountGE \RowCount\(), 1, "xorpd xmm8,xmm8"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `LSkipAccumulateOutput1xN`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput1xN\@
        EmitIfCountGE \RowCount\(), 1, "addsd xmm8...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `length`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `loaded`

```

    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `MlasGemmDoubleKernelSse`

```

FgemmKernelSse2Function MlasGemmDoubleKernelSse

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "DgemmKernelCommon.h"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `matrix`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `module`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `mov`

```

        movapd  xmm4,XMMWORD PTR [rsi]
        movapd  xmm5,XMMWORD PTR [rsi+16]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `movapd`

```

        movapd  xmm4,XMMWORD PTR [rsi]
        movapd  xmm5,XMMWORD PTR [rsi+16]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `movlhps`

```
        EmitIfCountGE \RowCount\(), 1, "movsd xmm0,[rdi]"
        EmitIfCountGE \RowCount\(), 1, "movlhps xmm0,xmm0"
        EmitIfCountGE \RowCount\(...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `movsd`

```
.LCompute8xNBlockBy1Loop\@:
        EmitIfCountGE \RowCount\(), 1, "movsd xmm0,[rdi]"
        EmitIfCountGE \RowCount\(), 1, "movlhps xmm0,xmm0"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `mulpd`

```
.endif
        mulpd   xmm4,xmm0
        mulpd   xmm5,xmm0
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `multiply`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## O

### `Output`

```

.LOutput8xNBlock\@:
        movsd   xmm2,.LFgemmKernelFrame_alpha[rsp]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `one`

```
    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `operation`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `output`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `over`

```
    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## P

### `PTR`

```

        movapd  xmm4,XMMWORD PTR [rsi]
        movapd  xmm5,XMMWORD PTR [rsi+16]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `partial`

```
//
// Output a partial 8xN block to the matrix.
//
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `plus`

```
    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `precision`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## R

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `r10`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `r11`

```

    r11 - Supplies the address of matrix A.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `r15`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `r15b`

```
.LOutputPartial1xNBlock\@:
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput1xN\@
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `r9d`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        test    r9d,1                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rax`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rbp`

```
        EmitIfCountGE \RowCount\(), 2, "xorpd xmm15,xmm15"
        mov     rbp,rcx                     # reload CountK

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rcx`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rdi`

```

    rdi - Supplies the address of matrix A.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rdx`

```

    rdx - Supplies the address of matrix C.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `reload`

```
        EmitIfCountGE \RowCount\(), 2, "xorpd xmm15,xmm15"
        mov     rbp,rcx                     # reload CountK

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `remaining`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        test    r9d,1                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `rsp`

```
.LOutput8xNBlock\@:
        movsd   xmm2,.LFgemmKernelFrame_alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## S

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Stores`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `set`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `shift`

```
        EmitIfCountGE \RowCount\(), 1, "movapd xmm8,xmm11"
                                            # shift remaining elements down
        EmitIfC...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `small`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        test    r9d,1                       # check if remaining count is small
        jz      .LExit...
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `stack`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `sub`

```
        EmitIfCountGE \RowCount\(), 2, "mulpd xmm15,xmm2"
        sub     r9,8
        jb      .LOutputPartial8xNBlock\@
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `subtract`

```
.LOutputPartial8xNBlock\@:
        add     r9,8                        # correct for over-subtract above
        cmp     r9,2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## T

### `This`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `test`

```
        mov     rdi,r11                     # reload matrix A
        test    r9,r9
        jnz     .LProcessNextColumnLoop8xN\@
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `two`

```

    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## V

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## X

### `XMMWORD`

```

        movapd  xmm4,XMMWORD PTR [rsi]
        movapd  xmm5,XMMWORD PTR [rsi+16]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm0`

```

    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm1`

```

    xmm0-xmm1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm10`

```
        mulpd   xmm5,xmm0
        addpd   xmm10,xmm4
        addpd   xmm11,xmm5
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm11`

```
        addpd   xmm10,xmm4
        addpd   xmm11,xmm5
.if \RowCount\() == 2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm12`

```
        mulpd   xmm7,xmm1
        addpd   xmm12,xmm6
        addpd   xmm13,xmm7
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm13`

```
        addpd   xmm12,xmm6
        addpd   xmm13,xmm7
.endif
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm14`

```
        mulpd   xmm7,xmm1
        addpd   xmm14,xmm6
        addpd   xmm15,xmm7
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm15`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm2`

```
.LOutput8xNBlock\@:
        movsd   xmm2,.LFgemmKernelFrame_alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm4`

```

        movapd  xmm4,XMMWORD PTR [rsi]
        movapd  xmm5,XMMWORD PTR [rsi+16]
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm5`

```
        movapd  xmm4,XMMWORD PTR [rsi]
        movapd  xmm5,XMMWORD PTR [rsi+16]
.if \RowCount\() == 2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm6`

```
.if \RowCount\() == 2
        movapd  xmm6,xmm4
        movapd  xmm7,xmm5
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm7`

```
        movapd  xmm6,xmm4
        movapd  xmm7,xmm5
.endif
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm8`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xmm9`

```
        addpd   xmm8,xmm4
        addpd   xmm9,xmm5
.if \RowCount\() == 2
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)

### `xorpd`

```
.LProcessNextColumnLoop8xN\@:
        EmitIfCountGE \RowCount\(), 1, "xorpd xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "xorpd xmm9,xmm9"
```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


## Z

### `ZeroMode`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelSse2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
