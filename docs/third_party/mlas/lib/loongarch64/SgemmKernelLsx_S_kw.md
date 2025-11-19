# Keywords Index: SgemmKernelLsx.S

**Source:** `third_party/mlas/lib/loongarch64/SgemmKernelLsx.S`
**Total Keywords:** 186

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `AccumulateAndStoreBlock`

```
        sub.d   $a5, $a5, $s0
        AccumulateAndStoreBlock \RowCount\(), 4
        addi.d  $a2, $a2, 16*4          # advance matrix C by 16 columns
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `accumulators`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `addi`

```
        ComputeBlockSseBy16 2, 16*4, 0x1
        addi.d  $a1, $a1, 32*4                 # advance matrix B by 32 columns
        ComputeBlockSseBy16 2...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `address`

```

    a1 - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `advance`

```
        ComputeBlockSseBy16 2, 16*4, 0x1
        addi.d  $a1, $a1, 32*4                 # advance matrix B by 32 columns
        ComputeBlockSseBy16 2...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `alpha`

```
        EmitIfCountGE \RowCount\(), 1, "vfmul.s $vr8,$vr8,$vr2"
                                            # multiply by alpha
        EmitIfCountGE ...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `andi`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        andi  $a5, $a5, 3
        beqz    $a5, .LExitKernel
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `argument`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## B

### `beqz`

```
.LProcessRemaining16xNBlocks\@:
        beqz    $t8, .LOutput16xNBlock\@

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `bge`

```
        li.d    $s0, 4                          #check matrix A remaining less than 4
        bge     $t8, $s0, .LCompute16xNBlockBy4Loop\@

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `blt`

```
        li.d    $s0, 4
        blt     $t8, $s0, .LProcessRemaining16xNBlocks\@
.LCompute16xNBlockBy4Loop\@:
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `bnez`

```
        addi.d  $t8, $t8, -1
        bnez    $t8, .LCompute16xNBlockBy1Loop\@

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `bytes`

```

    t7 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## C

### `ComputeBlockSseBy16`

```

        .macro ComputeBlockSseBy16 RowCount, VectorOffset, Shuffle
        vld     $vr4, $a1, \VectorOffset
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `check`

```
        addi.d  $t8, $t8, -4
        li.d    $s0, 4                          #check matrix A remaining less than 4
        bge     $t8, $s0, .LCompute...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `code`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `column`

```

    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `columns`

```

    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `compute`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `data`

```

    a1 - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `down`

```
        EmitIfCountGE \RowCount\(), 1, "vmove $vr8, $vr11"
                                            # shift remaining elements down
        EmitIfC...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## E

### `EmitIfCountGE`

```
.LProcessNextColumnLoop16xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr8, $vr8,$vr8"
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr9, $v...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `ExitKernel`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `element`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `end`

```
        vmove   $vr7, $vr5
.endif
        vfmadd.s $vr8, $vr4, $vr2, $vr8
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `endif`

```
        vmove   $vr7, $vr5
.endif
        vfmadd.s $vr8, $vr4, $vr2, $vr8
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `endm`

```
.endif
        .endm

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `extract`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## F

### `FGEMM_TYPED_INSTRUCTION`

```

FGEMM_TYPED_INSTRUCTION(vfadd, vfadd.s)

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `FgemmKernelLsxCommon`

```
#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `FgemmKernelLsxFunction`

```

FgemmKernelLsxFunction MlasGemmFloatKernelLSX

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `f12`

```
        EmitIfCountGE \RowCount\(), 2, "fldx.s $f17, $a2, $t6"
        EmitIfCountGE \RowCount\(), 2, "fadd.s $f12, $f12, $f17"

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `f16`

```

        EmitIfCountGE \RowCount\(), 1, "fld.s $f16, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "fadd.s $f8, $f16, $f8"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `f17`

```
        EmitIfCountGE \RowCount\(), 1, "fadd.s $f8, $f16, $f8"
        EmitIfCountGE \RowCount\(), 2, "fldx.s $f17, $a2, $t6"
        EmitIfCountGE \R...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `f24`

```
.LOutput16xNBlock\@:
        movfr2gr.s      $s0,  $f24
        vreplgr2vr.w    $vr2, $s0
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fadd`

```

FGEMM_TYPED_INSTRUCTION(vfadd, vfadd.s)

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fld`

```

        EmitIfCountGE \RowCount\(), 1, "fld.s $f16, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "fadd.s $f8, $f16, $f8"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fldx`

```
        EmitIfCountGE \RowCount\(), 1, "fadd.s $f8, $f16, $f8"
        EmitIfCountGE \RowCount\(), 2, "fldx.s $f17, $a2, $t6"
        EmitIfCountGE \R...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `four`

```

    vr0-vr1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `frame`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fst`

```
.LSkipAccumulateOutput1xN\@:
        EmitIfCountGE \RowCount\(), 1, "fst.s $f8, $a2, 0"
        EmitIfCountGE \RowCount\(), 2, "fstx.s $f12, $a2, $t6"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `fstx`

```
        EmitIfCountGE \RowCount\(), 1, "fst.s $f8, $a2, 0"
        EmitIfCountGE \RowCount\(), 2, "fstx.s $f12, $a2, $t6"
.ifb \Fallthrough\()
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Generate`

```
//
// Generate the GEMM kernel.
//
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `generates`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `ifb`

```
        EmitIfCountGE \RowCount\(), 2, "fstx.s $f12, $a2, $t6"
.ifb \Fallthrough\()
        b     .LExitKernel
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `implementation`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `instructions`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `into`

```

    a1 - Supplies the address into the matrix B data.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `iterate`

```

    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## L

### `LCompute16xNBlockBy1Loop`

```

.LCompute16xNBlockBy1Loop\@:
        EmitIfCountGE \RowCount\(), 1, "ld.w $s0, $a0, 0"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LCompute16xNBlockBy4Loop`

```
        blt     $t8, $s0, .LProcessRemaining16xNBlocks\@
.LCompute16xNBlockBy4Loop\@:
        EmitIfCountGE \RowCount\(), 1, "vld $vr0, $a0, 0"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LExitKernel`

```
        bnez    $a5, .LProcessNextColumnLoop16xN\@
        b       .LExitKernel

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LOutput16xNBlock`

```
.LProcessRemaining16xNBlocks\@:
        beqz    $t8, .LOutput16xNBlock\@

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LOutputPartial16xNBlock`

```
        li.d    $s0, 16
        blt     $a5, $s0, .LOutputPartial16xNBlock\@
        sub.d   $a5, $a5, $s0
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LOutputPartial1xNBlock`

```
        andi  $s0, $a5, 2
        beqz    $s0, .LOutputPartial1xNBlock\@
        and     $s0,  $t5, $t5       # ZeroMode?
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LOutputPartialLessThan12xNBlock`

```
        li.d    $s0, 12
        blt     $a5, $s0, .LOutputPartialLessThan12xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 3
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LOutputPartialLessThan4xNBlock`

```
        li.d    $s0, 4
        blt     $a5, $s0, .LOutputPartialLessThan4xNBlock\@
        li.d    $s0, 8
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LOutputPartialLessThan8xNBlock`

```
        li.d    $s0, 8
        blt     $a5, $s0, .LOutputPartialLessThan8xNBlock\@
        li.d    $s0, 12
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LProcessNextColumnLoop16xN`

```
        .macro ProcessCountM RowCount, Fallthrough
.LProcessNextColumnLoop16xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr8, $vr8,$vr8"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LProcessRemaining16xNBlocks`

```
        li.d    $s0, 4
        blt     $t8, $s0, .LProcessRemaining16xNBlocks\@
.LCompute16xNBlockBy4Loop\@:
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LSkipAccumulateOutput1xN`

```
        and    $s0, $t5, $t5                   # ZeroMode?
        bnez    $s0, .LSkipAccumulateOutput1xN\@

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `LSkipAccumulateOutput2xN`

```
        and     $s0,  $t5, $t5       # ZeroMode?
        bnez    $s0, .LSkipAccumulateOutput2xN\@
        EmitIfCountGE \RowCount\(), 1, "vxor.v  $vr0...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Lsx`

```

    SgemmKernelLsx.s

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `ldx`

```
        EmitIfCountGE \RowCount\(), 1, "vld $vr0, $a0, 0"
        EmitIfCountGE \RowCount\(), 2, "vldx $vr1, $a0, $t0"    #second line of A
        Co...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `length`

```

    t7 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `less`

```
        addi.d  $t8, $t8, -4
        li.d    $s0, 4                          #check matrix A remaining less than 4
        bge     $t8, $s0, .LCompute...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `line`

```
        EmitIfCountGE \RowCount\(), 1, "vld $vr0, $a0, 0"
        EmitIfCountGE \RowCount\(), 2, "vldx $vr1, $a0, $t0"    #second line of A
        Co...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `loaded`

```

    vr0-vr1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `MlasGemmFloatKernelLSX`

```

FgemmKernelLsxFunction MlasGemmFloatKernelLSX

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `mask`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `move`

```
        vreplvei.w   $vr3, $vr1, \Shuffle
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `movfr2gr`

```
.LOutput16xNBlock\@:
        movfr2gr.s      $s0,  $f24
        vreplgr2vr.w    $vr2, $s0
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## O

### `Output`

```
.LProcessRemaining16xNBlocks\@:
        beqz    $t8, .LOutput16xNBlock\@

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `one`

```
    vr0-vr1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `output`

```

    This macro multiplies and accumulates for a 16xN block of the output matrix.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `over`

```
    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## P

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough
.LProcessNextColumnLoop16xN\@:
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `partial`

```
//
// Output a partial 16xN block to the matrix.
//
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `plus`

```
    vr0-vr1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## R

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `reload`

```
        addi.d  $a2, $a2, 16*4          # advance matrix C by 16 columns
        move    $a0, $t1                # reload matrix A
        bnez    $a5...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `remaining`

```
        addi.d  $t8, $t8, -4
        li.d    $s0, 4                          #check matrix A remaining less than 4
        bge     $t8, $s0, .LCompute...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `SgemmKernelLsx`

```

    SgemmKernelLsx.s

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Shuffle`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Stores`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `second`

```
        EmitIfCountGE \RowCount\(), 1, "vld $vr0, $a0, 0"
        EmitIfCountGE \RowCount\(), 2, "vldx $vr1, $a0, $t0"    #second line of A
        Co...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `shift`

```
        EmitIfCountGE \RowCount\(), 1, "vmove $vr8, $vr11"
                                            # shift remaining elements down
        EmitIfC...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `shuffle`

```

    Shuffle - Supplies the shuffle mask to extract the element from matrix A.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `stack`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `stx`

```
        EmitIfCountGE \RowCount\(), 2, "vpickve2gr.d    $s0, $vr12, 0"
        EmitIfCountGE \RowCount\(), 2, "stx.d    $s0, $a2, $t6"
        andi   ...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `sub`

```
        blt     $a5, $s0, .LOutputPartial16xNBlock\@
        sub.d   $a5, $a5, $s0
        AccumulateAndStoreBlock \RowCount\(), 4
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `than`

```
        addi.d  $t8, $t8, -4
        li.d    $s0, 4                          #check matrix A remaining less than 4
        bge     $t8, $s0, .LCompute...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `third`

```
        EmitIfCountGE \RowCount\(), 1, "vpermi.w $vr8, $vr8, 0xee"
                                            # shift third element down
        Emit...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `uses`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## V

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vfadd`

```

FGEMM_TYPED_INSTRUCTION(vfadd, vfadd.s)

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vfmadd`

```
.endif
        vfmadd.s $vr8, $vr4, $vr2, $vr8
        vfmadd.s $vr9, $vr5, $vr2, $vr9
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vfmul`

```
        vreplgr2vr.w    $vr2, $s0
        EmitIfCountGE \RowCount\(), 1, "vfmul.s $vr8,$vr8,$vr2"
                                            # multip...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vinsgr2vr`

```
        EmitIfCountGE \RowCount\(), 1, "ld.w $s0, $a0, 0"
        EmitIfCountGE \RowCount\(), 1, "vinsgr2vr.w $vr0, $s0, 0"
        EmitIfCountGE \Row...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vld`

```
        .macro ComputeBlockSseBy16 RowCount, VectorOffset, Shuffle
        vld     $vr4, $a1, \VectorOffset
        vld     $vr5, $a1, \VectorOffset +...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vldx`

```
        EmitIfCountGE \RowCount\(), 1, "vld $vr0, $a0, 0"
        EmitIfCountGE \RowCount\(), 2, "vldx $vr1, $a0, $t0"    #second line of A
        Co...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vmove`

```
        vreplvei.w   $vr3, $vr1, \Shuffle
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vpermi`

```
        beqz    $s0, .LExitKernel
        EmitIfCountGE \RowCount\(), 1, "vpermi.w $vr8, $vr8, 0xee"
                                            # shi...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vpickve2gr`

```
        EmitIfCountGE \RowCount\(), 1, "vstelm.d    $vr8, $a2, 0, 0"
        EmitIfCountGE \RowCount\(), 2, "vpickve2gr.d    $s0, $vr12, 0"
        Em...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr0`

```

    vr0-vr1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr1`

```

    vr0-vr1 - Supplies up to four elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr10`

```
.endif
        vfmadd.s $vr10, $vr4, $vr2, $vr10
        vfmadd.s $vr11, $vr5, $vr2, $vr11
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr11`

```
        vfmadd.s $vr10, $vr4, $vr2, $vr10
        vfmadd.s $vr11, $vr5, $vr2, $vr11
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr12`

```
.if \RowCount\() == 2
        vfmadd.s $vr12, $vr6, $vr3, $vr12
        vfmadd.s $vr13, $vr7, $vr3, $vr13
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr13`

```
        vfmadd.s $vr12, $vr6, $vr3, $vr12
        vfmadd.s $vr13, $vr7, $vr3, $vr13
.endif
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr14`

```
.if \RowCount\() == 2
        vfmadd.s $vr14, $vr6, $vr3, $vr14
        vfmadd.s $vr15, $vr7, $vr3, $vr15
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr15`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr2`

```
        vld     $vr5, $a1, \VectorOffset + 16
        vreplvei.w   $vr2, $vr0, \Shuffle
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr3`

```
.if \RowCount\() == 2
        vreplvei.w   $vr3, $vr1, \Shuffle
        vmove   $vr6, $vr4
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr4`

```
        .macro ComputeBlockSseBy16 RowCount, VectorOffset, Shuffle
        vld     $vr4, $a1, \VectorOffset
        vld     $vr5, $a1, \VectorOffset +...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr5`

```
        vld     $vr4, $a1, \VectorOffset
        vld     $vr5, $a1, \VectorOffset + 16
        vreplvei.w   $vr2, $vr0, \Shuffle
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr6`

```
        vreplvei.w   $vr3, $vr1, \Shuffle
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr7`

```
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
.endif
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr8`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vr9`

```
        vfmadd.s $vr8, $vr4, $vr2, $vr8
        vfmadd.s $vr9, $vr5, $vr2, $vr9
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vreplgr2vr`

```
        movfr2gr.s      $s0,  $f24
        vreplgr2vr.w    $vr2, $s0
        EmitIfCountGE \RowCount\(), 1, "vfmul.s $vr8,$vr8,$vr2"
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vreplvei`

```
        vld     $vr5, $a1, \VectorOffset + 16
        vreplvei.w   $vr2, $vr0, \Shuffle
.if \RowCount\() == 2
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vstelm`

```
.LSkipAccumulateOutput2xN\@:
        EmitIfCountGE \RowCount\(), 1, "vstelm.d    $vr8, $a2, 0, 0"
        EmitIfCountGE \RowCount\(), 2, "vpickve2gr.d...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)

### `vxor`

```
.LProcessNextColumnLoop16xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr8, $vr8,$vr8"
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr9, $v...
```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


## Z

### `ZeroMode`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](SgemmKernelLsx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
