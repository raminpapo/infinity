# Keywords Index: FgemmKernelLasxCommon.h

**Source:** `third_party/mlas/lib/loongarch64/FgemmKernelLasxCommon.h`
**Total Keywords:** 238

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Alpha`

```

    Alpha f0 - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `above`

```
.endif
	addi.d	$a5, $a5, LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `accumulated`

```
    ZeroMode (sp + 0)- Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `accumulators`

```

    xr8-xr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `actual`

```
    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for thi...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `add`

```

    a0 - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `addi`

```
    xvstelm.w   \src\(), \dst\(), 0, 0
    addi.d  $s2, $s2, -1
    beqz    $s2, .Lstore_exit\@
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `address`

```

    a0 - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `advance`

```

	addi.d	$a2, $a2, 0x40     # advance matrix C by 2 XRWORDs
	move	$a0, $t1	   # reload matrix A
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `alpha`

```

    Alpha f0 - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `and`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `andi`

```
	blt	$a5, $zero, .LOutputMasked2xNBlock\@
	andi	$s0, $t5, 0xff # ZeroMode?
	bnez	$s0, .LStore2xNBlock\@
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `argument`

```

    t5 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## B

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `been`

```

    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `beqz`

```
    move    $s2,    \num\()
    beqz    $s2, .Lstore_exit\@
    xvstelm.w   \src\(), \dst\(), 0, 0
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `bgeu`

```
	ori	$s1, $r0, LFgemmYmmElementCount
	bgeu	$s1, $a5, .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `block`

```

    xr8-xr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `blt`

```
	sub.d	$a5, $a5, $s1
	blt	$a5, $zero, .LOutputMasked2xNBlock\@
	andi	$s0, $t5, 0xff # ZeroMode?
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `bltu`

```
	move	$a0, $t1	   # reload matrix A
	bltu	$s1, $a5, .LProcessNextColumnLoop2xN\@
	beqz	$a5, .LExitKernel
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `bnez`

```
	andi	$s0, $t5, 0xff # ZeroMode?
	bnez	$s0, .LStore2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `bstrpick`

```
.LExitKernel:
    bstrpick.d	$a0, $a4, 31, 0
	ld.d	$s0, $sp, 0
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `bytes`

```

    t0 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## C

### `ComputeBlock`

```

        .macro ComputeBlockLasxBy16 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ComputeBlockLasxBy16`

```

        .macro ComputeBlockLasxBy16 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ComputeBlockLasxBy8`

```

        .macro ComputeBlockLasxBy8 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ComputeBlockLasxLoop`

```

        .macro ComputeBlockLasxLoop ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ComputeBlockLoop`

```
.endif
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 2
.if \RowCount\() > 2
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `CountK`

```

    CountK a3 - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `CountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `CountN`

```
	ori	$s1, $r0, LFgemmYmmElementCount
	bgeu	$s1, $a5, .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `can`

```

    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for th...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `columns`

```

    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `convert`

```
	move	$t1, $a0
	slli.d	$t0, $a6, 2  # convert lda to bytes
	slli.d	$t6, $a7, 2  # convert ldc to bytes
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `correct`

```
.endif
	addi.d	$a5, $a5, LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `data`

```

    a0 - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `definition`

```

    Alpha f0 - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `dimension`

```

    lda a6 - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `dst`

```

    .macro store_n  src, num, dst
    move    $s2,    \num\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## E

### `EmitIfCountGE`

```
	xvld	$xr1, $a1, \VectorOffset\()+32
        EmitIfCountGE \RowCount\(), 1, "xvldrepl $xr3,$a0, \BroadcastOffset\()"
        EmitIfCountGE \RowCount\(...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ExitKernel`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `else`

```
	xvfmadd	$xr9, $xr5, $xr3, $xr9
.else
	xvld	$xr0, $a1, \VectorOffset\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `endif`

```
        EmitIfCountGE \RowCount\(), 4, "xvfmadd $xr15, $xr3, $xr1, $xr15"
.endif

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY \FunctionName\()

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `FgemmKernelLasxCommon`

```

    FgemmKernelLasxCommon.h

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `FgemmKernelLasxFunction`

```

        .macro FgemmKernelLasxFunction FunctionName

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `f16`

```
	fst.s	$f0, $sp, 2*8
    fst.d   $f16, $sp,3*8
    st.d    $s2, $sp, 4*8
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `false`

```
    ZeroMode (sp + 0)- Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `first`

```

    lda a6 - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `fld`

```
	ld.d	$s1, $sp, 8
    fld.d   $f16, $sp,3*8
    ld.d    $s2, $sp, 4*8
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `floating`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `for`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `frame`

```

    t5 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `fst`

```
	st.d	$s1, $sp, 1*8
	fst.s	$f0, $sp, 2*8
    fst.d   $f16, $sp,3*8
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `function`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `generated`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `get`

```
	slli.d	$t6, $a7, 2  # convert ldc to bytes
	ld.d	$t5, $sp, 64 # get zeromode
	fst.s	$f0, $sp, 2*8
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `global`

```
	sub.d	$a5, $zero, $a5
    la.global	$a0, MlasMaskMoveTableLasx
	ori	$s0, $r0, LFgemmElementSize
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## H

### `handled`

```
    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for thi...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `has`

```

    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ifb`

```
	    sub.d	$a5, $zero, $a5
.ifb \Fallthrough\()
        b     .LExitKernel
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `implementation`

```

    This implementation uses LASX instructions.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `implements`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `initialized`

```

    ZeroMode (sp + 0)- Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `inner`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `instructions`

```

    This implementation uses LASX instructions.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `into`

```

    a0 - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `iterate`

```
    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `kernels`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## L

### `LASX`

```

    This implementation uses LASX instructions.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LExitKernel`

```
	bltu	$s1, $a5, .LProcessNextColumnLoop2xN\@
	beqz	$a5, .LExitKernel

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LFgemmElementSize`

```
    la.global	$a0, MlasMaskMoveTableLasx
	ori	$s0, $r0, LFgemmElementSize
	mul.d	$s0, $a5, $s0
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LFgemmYmmElementCount`

```

	ori	$s1, $r0, LFgemmYmmElementCount
	bgeu	$s1, $a5, .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LOutputMasked1xNBlock`

```
        EmitIfCountGE \RowCount\(), 4, "xvfmul $xr15, $xr15, $xr2"
	bltu	$a5, $s1, .LOutputMasked1xNBlock\@
	andi	$s0, $t5, 0xff # ZeroMode?
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LOutputMasked2xNBlock`

```
	sub.d	$a5, $a5, $s1
	blt	$a5, $zero, .LOutputMasked2xNBlock\@
	andi	$s0, $t5, 0xff # ZeroMode?
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LProcessCountMLessThan2`

```
	ori	$s0, $r0, 2
	bltu	$a4, $s0, .LProcessCountMLessThan2
	li.d	$a4, 2	# return 2 rows handled
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LProcessCountMLessThan4`

```
	ori	$s0, $zero, 4
	bltu	$a4, $s0, .LProcessCountMLessThan4
	li.d	$a4, 4	# return 4 rows handled
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LProcessNextColumnLoop2xN`

```

.LProcessNextColumnLoop2xN\@:
        EmitIfCountGE \RowCount\(), 1, "xvxor.v $xr8, $xr8, $xr8"
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LProcessRemainingCountN`

```
	ori	$s1, $r0, LFgemmYmmElementCount
	bgeu	$s1, $a5, .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LStore1xNBlock`

```
	andi	$s0, $t5, 0xff # ZeroMode?
	bnez	$s0, .LStore1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "xvld  $xr16, $a2, 0"
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LStore2xNBlock`

```
	andi	$s0, $t5, 0xff # ZeroMode?
	bnez	$s0, .LStore2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LStoreMasked1xNBlock`

```

	bnez	$s0, .LStoreMasked1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `LStoreMasked2xNBlock`

```
	andi	$s0, $t5, 0xff # ZeroMode?
	bnez	$s0, .LStoreMasked2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Lstore_exit`

```
    move    $s2,    \num\()
    beqz    $s2, .Lstore_exit\@
    xvstelm.w   \src\(), \dst\(), 0, 0
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `lda`

```

    lda a6 - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ldc`

```

    ldc a7 - Supplies the first dimension of matrix C.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `length`

```

    t0 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `MlasMaskMoveTableLasx`

```
	sub.d	$a5, $zero, $a5
    la.global	$a0, MlasMaskMoveTableLasx
	ori	$s0, $r0, LFgemmElementSize
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `MlasSgemmCopyPackB`

```
    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `MlasSgemmTransposePackB`

```
    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `macro`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices.
//
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `matrix`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `maximum`

```

    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for th...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `module`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `move`

```
    .macro store_n  src, num, dst
    move    $s2,    \num\()
    beqz    $s2, .Lstore_exit\@
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `mul`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `multiplier`

```

    Alpha f0 - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `multiply`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `must`

```

    ZeroMode (sp + 0)- Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `name`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `num`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## O

### `Optionally`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `operation`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ori`

```

	ori	$s1, $r0, LFgemmYmmElementCount
	bgeu	$s1, $a5, .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `output`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `over`

```
    a3 - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## P

### `PrefetchOffset`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Process`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `packed`

```

    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `plus`

```

    t7 - Supplies the address into the matrix A data plus 2 rows.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `point`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `prefetch`

```
    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `processed`

```

    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for th...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `reload`

```
	addi.d	$a2, $a2, 0x40     # advance matrix C by 2 XRWORDs
	move	$a0, $t1	   # reload matrix A
	bltu	$s1, $a5, .LProcessNextColumnLoop2xN\@
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `return`

```
	bltu	$a4, $s0, .LProcessCountMLessThan4
	li.d	$a4, 4	# return 4 rows handled
        ProcessCountM 4, Fallthrough
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `row`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `rows`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Stores`

```

    t5 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `scalar`

```

    Alpha f0 - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `see`

```

    Alpha f0 - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `single`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `slli`

```
        # compute matrix A plus 2 rows
	slli.d	$s0, $t0, 1
	add.d	$t7, $a0, $s0
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `src`

```

    .macro store_n  src, num, dst
    move    $s2,    \num\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `stack`

```

    t5 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `store_n`

```

    .macro store_n  src, num, dst
    move    $s2,    \num\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `sub`

```

	sub.d	$a5, $a5, $s1
	sub.d	$a5, $a5, $s1
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `subtract`

```
.endif
	addi.d	$a5, $a5, LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `supplies`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `The`

```

    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `This`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `that`

```

    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for th...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `this`

```
    CountM a4 - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for thi...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `true`

```

    ZeroMode (sp + 0)- Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `uses`

```

    This implementation uses LASX instructions.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `using`

```
    B a1 - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `vr15`

```

    vr4-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `vr4`

```

    vr4-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## X

### `XRWORDs`

```

	addi.d	$a2, $a2, 0x40     # advance matrix C by 2 XRWORDs
	move	$a0, $t1	   # reload matrix A
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr0`

```
.else
	xvld	$xr0, $a1, \VectorOffset\()
	xvld	$xr1, $a1, \VectorOffset\()+32
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr1`

```

    xr8-xr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr10`

```
        EmitIfCountGE \RowCount\(), 2, "xvldrepl $xr3,$s0, \BroadcastOffset\()"
        EmitIfCountGE \RowCount\(), 2, "xvfmadd $xr10, $xr3, $xr0, $xr...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr11`

```
        EmitIfCountGE \RowCount\(), 2, "xvfmadd $xr10, $xr3, $xr0, $xr10"
        EmitIfCountGE \RowCount\(), 2, "xvfmadd $xr11, $xr3, $xr1, $xr11"

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr12`

```
        EmitIfCountGE \RowCount\(), 3, "xvldrepl $xr3,$t7, \BroadcastOffset\()"
        EmitIfCountGE \RowCount\(), 3, "xvfmadd $xr12, $xr3, $xr0, $xr...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr13`

```
        EmitIfCountGE \RowCount\(), 3, "xvfmadd $xr12, $xr3, $xr0, $xr12"
        EmitIfCountGE \RowCount\(), 3, "xvfmadd $xr13, $xr3, $xr1, $xr13"
  ...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr14`

```
        EmitIfCountGE \RowCount\(), 4, "xvldrepl $xr3,$s0, \BroadcastOffset\()"
        EmitIfCountGE \RowCount\(), 4, "xvfmadd $xr14, $xr3, $xr0, $xr...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr15`

```

    xr8-xr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr16`

```
	bnez	$s0, .LStore2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "xvfadd $xr8, $xr8, $x...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr2`

```
        ComputeBlockLasxLoop ComputeBlockLasxBy16, \RowCount\()
        EmitIfCountGE \RowCount\(), 1, "xvfmul $xr8, $xr8, $xr2"
        EmitIfCountGE...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr3`

```
.if \RowCount\() == 1
    xvldrepl.w	$xr3, $a0, \BroadcastOffset\()
	xvld	$xr4, $a1, \VectorOffset\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr4`

```
    xvldrepl.w	$xr3, $a0, \BroadcastOffset\()
	xvld	$xr4, $a1, \VectorOffset\()
	xvfmadd	$xr8, $xr4, $xr3, $xr8
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr5`

```
	xvfmadd	$xr8, $xr4, $xr3, $xr8
	xvld	$xr5, $a1, \VectorOffset\()+32
	xvfmadd	$xr9, $xr5, $xr3, $xr9
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr8`

```

    xr8-xr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xr9`

```
	xvld	$xr5, $a1, \VectorOffset\()+32
	xvfmadd	$xr9, $xr5, $xr3, $xr9
.else
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvand`

```
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "xvand.v $xr8, $xr16, $xr0"
        EmitIfCountGE \...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvfadd`

```
        EmitIfCountGE \RowCount\(), 1, "xvld $xr16, $a2, 0"
        EmitIfCountGE \RowCount\(), 1, "xvfadd $xr8, $xr8, $xr16"
        EmitIfCountGE \R...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvfmadd`

```
	xvld	$xr4, $a1, \VectorOffset\()
	xvfmadd	$xr8, $xr4, $xr3, $xr8
	xvld	$xr5, $a1, \VectorOffset\()+32
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvfmul`

```
        ComputeBlockLasxLoop ComputeBlockLasxBy16, \RowCount\()
        EmitIfCountGE \RowCount\(), 1, "xvfmul $xr8, $xr8, $xr2"
        EmitIfCountGE...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvld`

```
.if \RowCount\() == 1
    xvldrepl.w	$xr3, $a0, \BroadcastOffset\()
	xvld	$xr4, $a1, \VectorOffset\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvldrepl`

```
.if \RowCount\() == 1
    xvldrepl.w	$xr3, $a0, \BroadcastOffset\()
	xvld	$xr4, $a1, \VectorOffset\()
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvldx`

```
        EmitIfCountGE \RowCount\(), 1, "xvfadd $xr9, $xr9, $xr16"
        EmitIfCountGE \RowCount\(), 2, "xvldx $xr16, $a2, $t6"
        EmitIfCountGE...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvst`

```
    beqz    $s2, .Lstore_exit\@
    xvstelm.w   \src\(), \dst\(), 0, 0
    addi.d  $s2, $s2, -1
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvstelm`

```
    beqz    $s2, .Lstore_exit\@
    xvstelm.w   \src\(), \dst\(), 0, 0
    addi.d  $s2, $s2, -1
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvstx`

```
        EmitIfCountGE \RowCount\(), 1, "xvst $xr9, $a2, 0x20"
        EmitIfCountGE \RowCount\(), 2, "xvstx $xr10, $a2, $t6"
        EmitIfCountGE \Ro...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `xvxor`

```
.LProcessNextColumnLoop2xN\@:
        EmitIfCountGE \RowCount\(), 1, "xvxor.v $xr8, $xr8, $xr8"
        EmitIfCountGE \RowCount\(), 1, "xvxor.v $xr9, ...
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## Y

### `YMMWORD`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `YMMWORDs`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


## Z

### `ZeroMode`

```

    t5 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `zero`

```
	sub.d	$a5, $a5, $s1
	blt	$a5, $zero, .LOutputMasked2xNBlock\@
	andi	$s0, $t5, 0xff # ZeroMode?
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)

### `zeromode`

```
	slli.d	$t6, $a7, 2  # convert ldc to bytes
	ld.d	$t5, $sp, 64 # get zeromode
	fst.s	$f0, $sp, 2*8
```

[↑ Back to docs](FgemmKernelLasxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
