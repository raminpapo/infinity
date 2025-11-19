# Keywords Index: FgemmKernelCommon.h

**Source:** `third_party/mlas/lib/loongarch64/FgemmKernelCommon.h`
**Total Keywords:** 106

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `AdvanceMatrixAPlusRows`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `accumulators`

```

    vr4-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `addi`

```
        \ComputeBlock\() \RowCount\(), 2*32, LFgemmElementSize*1, 64*4
        addi.d $a1, $a1, 2*2*32                # advance matrix B by 128 bytes
...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `address`

```

    a0 - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `advance`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `advanced`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `also`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## B

### `beqz`

```
.LProcessRemainingBlocks\@:
        beqz    $t8,      .LOutputBlock\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `bge`

```
        li.d        $s0, 4
        bge     $t8, $s0, .LComputeBlockBy4Loop\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `block`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `blt`

```
        li.d    $s0, 4
        blt     $t8, $s0, .LProcessRemainingBlocks\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `bnez`

```
        addi.d     $t8, $t8, -1
        bnez    $t8,     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `bytes`

```
        \ComputeBlock\() \RowCount\(), 2*32, LFgemmElementSize*1, 64*4
        addi.d $a1, $a1, 2*2*32                # advance matrix B by 128 bytes
...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## C

### `ComputeBlock`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `ComputeBlockLoop`

```

        .macro ComputeBlockLoop ComputeBlock, RowCount, AdvanceMatrixAPlusRows

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `CountK`

```

        move     $t8, $a3                     # reload CountK
        li.d    $s0, 4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `columns`

```

    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## D

### `DGEMM`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Define`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `data`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `define`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## E

### `element`

```
        addi.d  $a1, $a1, 2*2*32                # advance matrix B by 128 bytes
        addi.d  $a0, $a0, 4*LFgemmElementSize    # advance matrix A by...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `elements`

```
        addi.d  $a1, $a1, 2*2*32                # advance matrix B by 128 bytes
        addi.d  $a0, $a0, 4*LFgemmElementSize    # advance matrix A by...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `endif`

```
        addi.d     $t4,, $t4, 4*LFgemmElementSize
.endif
.endif
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `endm`

```
#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## F

### `FGEMM_TYPED_INSTRUCTION`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `FgemmKernelCommon`

```

    FgemmKernelCommon.h

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `floating`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `from`

```

    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## G

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `instruction`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `into`

```

    a0 - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `iterate`

```
    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## L

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        \ComputeBlock\() \RowCount\(), 0, 0
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        \ComputeBlock\() \RowCount\(), 0, LFgemmElementSize*0, 64*4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LFgemmElementSize`

```
.LComputeBlockBy4Loop\@:
        \ComputeBlock\() \RowCount\(), 0, LFgemmElementSize*0, 64*4
        \ComputeBlock\() \RowCount\(), 2*32, LFgemmElemen...
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LOutputBlock`

```
.LProcessRemainingBlocks\@:
        beqz    $t8,      .LOutputBlock\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `LProcessRemainingBlocks`

```
        li.d    $s0, 4
        blt     $t8, $s0, .LProcessRemainingBlocks\@

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `loop`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `matrix`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `move`

```

        move     $t8, $a3                     # reload CountK
        li.d    $s0, 4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `multiply`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `non`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## O

### `Operand`

```
#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `over`

```
    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## P

### `part`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `plus`

```

    t7 - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `point`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `pointer`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## R

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rbx`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `reload`

```

        move     $t8, $a3                     # reload CountK
        li.d    $s0, 4
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## S

### `SGEMM`

```
    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Supplies`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `should`

```
    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `single`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `This`

```

    This module contains common kernel macros and structures for the floating
    point matrix/matrix multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `Typed`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `template`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `typed`

```
//
// Define the typed instruction template.
//
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## U

### `Untyped`

```

#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## V

### `value`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `vararg`

```
#define FGEMM_TYPED_INSTRUCTION(Untyped, Typed) \
        .macro Untyped Operand:vararg; Typed \Operand\(); .endm;

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `vr15`

```

    vr4-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)

### `vr4`

```

    vr4-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


## Z

### `zero`

```

    AdvanceMatrixAPlusRows - Supplies a non-zero value if the data pointer
        in rbx should also be advanced as part of the loop.
```

[↑ Back to docs](FgemmKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
