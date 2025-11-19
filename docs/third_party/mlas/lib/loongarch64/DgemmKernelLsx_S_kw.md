# Keywords Index: DgemmKernelLsx.S

**Source:** `third_party/mlas/lib/loongarch64/DgemmKernelLsx.S`
**Total Keywords:** 163

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `AccumulateAndStoreBlock`

```
        sub.d   $a5, $a5, $s0
        AccumulateAndStoreBlock \RowCount\(), 4
        addi.d  $a2, $a2, 8*8       # advance matrix C by 8 columns
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `accumulators`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `addi`

```
        ComputeBlockSseBy8 \RowCount\()
        addi.d     $a1, $a1, 8*8                     # advance matrix B by 8 columns
        addi.d     $a0, $...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `address`

```

    a1 (rsi) - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `advance`

```
        ComputeBlockSseBy8 \RowCount\()
        addi.d     $a1, $a1, 8*8                     # advance matrix B by 8 columns
        addi.d     $a0, $...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `alpha`

```
        vreplgr2vr.d    $vr2, $s0
                                            # multiply by alpha
        EmitIfCountGE \RowCount\(), 1, "vfmul.d $vr8...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `and`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `andi`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        andi    $s0, $a5, 1                  # check if remaining count is small
        beqz    $s0, ...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `argument`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## B

### `beqz`

```
        andi    $s0, $a5, 1                  # check if remaining count is small
        beqz    $s0, .LExitKernel
        EmitIfCountGE \RowCount\(),...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `block`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `blt`

```
        li.d    $s0, 8
        blt     $a5, $s0, .LOutputPartial8xNBlock\@
        sub.d   $a5, $a5, $s0
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `bnez`

```
        addi.d     $t7, $t7, -1
        bnez       $t7, .LCompute8xNBlockBy1Loop\@

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `bytes`

```

    t7 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## C

### `ComputeBlockSseBy8`

```

        .macro ComputeBlockSseBy8 RowCount

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `CountK`

```
        EmitIfCountGE \RowCount\(), 2, "vxor.v $vr15,$vr15,$vr15"
        move     $t7,$a3                     # reload CountK
.LCompute8xNBlockBy1Loo...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `check`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        andi    $s0, $a5, 1                  # check if remaining count is small
        beqz    $s0, ...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `code`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `column`

```

    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `columns`

```

    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `compute`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `count`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        andi    $s0, $a5, 1                  # check if remaining count is small
        beqz    $s0, ...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `DgemmKernelLsx`

```

    DgemmKernelLsx.s

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `data`

```

    a1 (rsi) - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `double`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `down`

```
        EmitIfCountGE \RowCount\(), 1, "vmove $vr8,$vr11"
                                            # shift remaining elements down
        EmitIfCo...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## E

### `EmitIfCountGE`

```
.LProcessNextColumnLoop8xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr8,$vr8,$vr8"
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr9,$vr9,...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `ExitKernel`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `elements`

```

    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `end`

```
        vmove   $vr7, $vr5
.endif
        vfmadd.d    $vr8, $vr4, $vr0, $vr8
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `endif`

```
        vmove   $vr7, $vr5
.endif
        vfmadd.d    $vr8, $vr4, $vr0, $vr8
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## F

### `FGEMM_TYPED_INSTRUCTION`

```

FGEMM_TYPED_INSTRUCTION(vfadd, vfadd.d)
/*++
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `FgemmKernelLsxCommon`

```
#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `FgemmKernelLsxFunction`

```

FgemmKernelLsxFunction MlasGemmDoubleKernelLSX

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `f12`

```
        EmitIfCountGE \RowCount\(), 2, "fldx.d   $f16, $a2, $t6"
        EmitIfCountGE \RowCount\(), 2, "fadd.d  $f16, $f16, $f12"

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `f15`

```

        EmitIfCountGE \RowCount\(), 1, "fld.d    $f15, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "fadd.d  $f15, $f15, $f8"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `f16`

```
        EmitIfCountGE \RowCount\(), 1, "fadd.d  $f15, $f15, $f8"
        EmitIfCountGE \RowCount\(), 2, "fldx.d   $f16, $a2, $t6"
        EmitIfCountG...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `f24`

```
.LOutput8xNBlock\@:
        movfr2gr.d      $s0,  $f24
        vreplgr2vr.d    $vr2, $s0
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fadd`

```

FGEMM_TYPED_INSTRUCTION(vfadd, vfadd.d)
/*++
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fld`

```

        EmitIfCountGE \RowCount\(), 1, "fld.d    $f15, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "fadd.d  $f15, $f15, $f8"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fldx`

```
        EmitIfCountGE \RowCount\(), 1, "fadd.d  $f15, $f15, $f8"
        EmitIfCountGE \RowCount\(), 2, "fldx.d   $f16, $a2, $t6"
        EmitIfCountG...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `for`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `frame`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `from`

```

    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fst`

```
.LSkipAccumulateOutput1xN\@:
        EmitIfCountGE \RowCount\(), 1, "fst.d    $f15, $a2, 0"
        EmitIfCountGE \RowCount\(), 2, "fstx.d    $f16, $a...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `fstx`

```
        EmitIfCountGE \RowCount\(), 1, "fst.d    $f15, $a2, 0"
        EmitIfCountGE \RowCount\(), 2, "fstx.d    $f16, $a2, $t6"
.ifb \Fallthrough\()
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Generate`

```
//
// Generate the GEMM kernel.
//
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `generates`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `ifb`

```
        EmitIfCountGE \RowCount\(), 2, "fstx.d    $f16, $a2, $t6"
.ifb \Fallthrough\()
        b     .LExitKernel
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `implementation`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `implements`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `instructions`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `into`

```

    a1 (rsi) - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `iterate`

```

    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## L

### `LCompute8xNBlockBy1Loop`

```
        move     $t7,$a3                     # reload CountK
.LCompute8xNBlockBy1Loop\@:
        EmitIfCountGE \RowCount\(), 1, "ld.d    $s0, $a0, 0"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LExitKernel`

```
        bnez    $a5, .LProcessNextColumnLoop8xN\@
        b       .LExitKernel

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LOutput8xNBlock`

```

.LOutput8xNBlock\@:
        movfr2gr.d      $s0,  $f24
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LOutputPartial1xNBlock`

```
        li.d    $s0, 2
        blt     $a5, $s0, .LOutputPartial1xNBlock\@
        li.d    $s0, 4
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LOutputPartial8xNBlock`

```
        li.d    $s0, 8
        blt     $a5, $s0, .LOutputPartial8xNBlock\@
        sub.d   $a5, $a5, $s0
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LOutputPartialLessThan4xNBlock`

```
        li.d    $s0, 4
        blt     $a5, $s0, .LOutputPartialLessThan4xNBlock\@
        li.d    $s0, 6
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LOutputPartialLessThan6xNBlock`

```
        li.d    $s0, 6
        blt     $a5, $s0, .LOutputPartialLessThan6xNBlock\@
        AccumulateAndStoreBlock \RowCount\(), 3
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LProcessNextColumnLoop8xN`

```
        .macro ProcessCountM RowCount, Fallthrough
.LProcessNextColumnLoop8xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr8,$vr8,$vr8"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `LSkipAccumulateOutput1xN`

```
.LOutputPartial1xNBlock\@:
        bnez    $t5, .LSkipAccumulateOutput1xN\@     # ZeroMode?

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Lsx`

```

    DgemmKernelLsx.s

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `ldx`

```
        EmitIfCountGE \RowCount\(), 1, "vreplgr2vr.d    $vr0, $s0"
        EmitIfCountGE \RowCount\(), 2, "ldx.d    $s0, $a0, $t0"
        EmitIfCount...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `length`

```

    t7 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `loaded`

```

    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `MlasGemmDoubleKernelLSX`

```

FgemmKernelLsxFunction MlasGemmDoubleKernelLSX

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "FgemmKernelLsxCommon.h"
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `matrix`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `module`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `move`

```
.if \RowCount\() == 2
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `movfr2gr`

```
.LOutput8xNBlock\@:
        movfr2gr.d      $s0,  $f24
        vreplgr2vr.d    $vr2, $s0
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `multiply`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## O

### `Output`

```

.LOutput8xNBlock\@:
        movfr2gr.d      $s0,  $f24
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `one`

```
    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `operation`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `output`

```

    This macro multiplies and accumulates for a 8xN block of the output matrix.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `over`

```
    a5 - Supplies the number of columns from matrix B and matrix C to iterate
        over.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## P

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough
.LProcessNextColumnLoop8xN\@:
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `partial`

```
//
// Output a partial 8xN block to the matrix.
//
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `plus`

```
    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `precision`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## R

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `reload`

```
        EmitIfCountGE \RowCount\(), 2, "vxor.v $vr15,$vr15,$vr15"
        move     $t7,$a3                     # reload CountK
.LCompute8xNBlockBy1Loo...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `remaining`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        andi    $s0, $a5, 1                  # check if remaining count is small
        beqz    $s0, ...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `rsi`

```

    a1 (rsi) - Supplies the address into the matrix B data.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## S

### `Stores`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `set`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `shift`

```
        EmitIfCountGE \RowCount\(), 1, "vmove $vr8,$vr11"
                                            # shift remaining elements down
        EmitIfCo...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `small`

```
        AccumulateAndStoreBlock \RowCount\(), 3
        andi    $s0, $a5, 1                  # check if remaining count is small
        beqz    $s0, ...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `stack`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `sub`

```
        blt     $a5, $s0, .LOutputPartial8xNBlock\@
        sub.d   $a5, $a5, $s0
        AccumulateAndStoreBlock \RowCount\(), 4
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `This`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `two`

```

    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `uses`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## V

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vfadd`

```

FGEMM_TYPED_INSTRUCTION(vfadd, vfadd.d)
/*++
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vfmadd`

```
.endif
        vfmadd.d    $vr8, $vr4, $vr0, $vr8
        vfmadd.d    $vr9, $vr5, $vr0, $vr9
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vfmul`

```
                                            # multiply by alpha
        EmitIfCountGE \RowCount\(), 1, "vfmul.d $vr8, $vr8, $vr2"
        EmitIfCountG...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vld`

```

        vld     $vr4, $a1, 0
        vld     $vr5, $a1, 16
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vmove`

```
.if \RowCount\() == 2
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr0`

```

    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr1`

```

    vr0-vr1 - Supplies up to two elements loaded from matrix A and matrix A
        plus one row.
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr10`

```
.endif
        vfmadd.d    $vr10, $vr4, $vr0, $vr10
        vfmadd.d    $vr11, $vr5, $vr0, $vr11
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr11`

```
        vfmadd.d    $vr10, $vr4, $vr0, $vr10
        vfmadd.d    $vr11, $vr5, $vr0, $vr11
.if \RowCount\() == 2
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr12`

```
.if \RowCount\() == 2
        vfmadd.d    $vr12, $vr6, $vr1, $vr12
        vfmadd.d    $vr13, $vr7, $vr1, $vr13
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr13`

```
        vfmadd.d    $vr12, $vr6, $vr1, $vr12
        vfmadd.d    $vr13, $vr7, $vr1, $vr13
.endif
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr14`

```
.if \RowCount\() == 2
        vfmadd.d    $vr14, $vr6, $vr1, $vr14
        vfmadd.d    $vr15, $vr7, $vr1, $vr15
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr15`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr2`

```
        movfr2gr.d      $s0,  $f24
        vreplgr2vr.d    $vr2, $s0
                                            # multiply by alpha
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr4`

```

        vld     $vr4, $a1, 0
        vld     $vr5, $a1, 16
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr5`

```
        vld     $vr4, $a1, 0
        vld     $vr5, $a1, 16
.if \RowCount\() == 2
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr6`

```
.if \RowCount\() == 2
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr7`

```
        vmove   $vr6, $vr4
        vmove   $vr7, $vr5
.endif
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr8`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vr9`

```
        vfmadd.d    $vr8, $vr4, $vr0, $vr8
        vfmadd.d    $vr9, $vr5, $vr0, $vr9
.if \RowCount\() == 2
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vreplgr2vr`

```
        EmitIfCountGE \RowCount\(), 1, "ld.d    $s0, $a0, 0"
        EmitIfCountGE \RowCount\(), 1, "vreplgr2vr.d    $vr0, $s0"
        EmitIfCountGE ...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)

### `vxor`

```
.LProcessNextColumnLoop8xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr8,$vr8,$vr8"
        EmitIfCountGE \RowCount\(), 1, "vxor.v $vr9,$vr9,...
```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


## Z

### `ZeroMode`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](DgemmKernelLsx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
