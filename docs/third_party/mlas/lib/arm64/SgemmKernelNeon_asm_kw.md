# Keywords Index: SgemmKernelNeon.asm

**Source:** `third_party/mlas/lib/arm64/SgemmKernelNeon.asm`
**Total Keywords:** 234

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Add`

```
        MACRO
        OutputRow1Element $Mode, $AddrReg, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `AddrReg`

```
        MACRO
        OutputRow1Element $Mode, $AddrReg, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Alpha`

```
;
; MultiplyAlphaRow
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `above`

```
$Mode.ProcessRemaining$Columns.x$Rows.Blocks
        add     x9,x9,#4                    ; correct for over-subtract above
        cbz     x9,$Mode.Ou...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `accumulate`

```
;
; Generates the code to multiply and accumulate a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `accumulators`

```
;
; Generates the code to clear the accumulators for a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `actual`

```
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `add`

```
    IF $Rows >= 2
        add     x10,x0,x6 lsl #2            ; compute matrix A plus 1 row
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `address`

```
;
;   A (x0) - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `alpha`

```
;
; Generates the code to multiply a single row of the output block by the alpha
; value.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `and`

```
;
; Generates the code to multiply and accumulate a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `asm`

```
;
;   SgemmKernelNeon.asm
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## B

### `Block`

```
;
; ClearBlockAccumulators
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `BlockBy1Loop`

```

$Mode.Compute$Columns.x$Rows.BlockBy1Loop
        LoadMatrixAElementsBy1 $Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `BlockBy4Loop`

```

$Mode.Compute$Columns.x$Rows.BlockBy4Loop
        LoadMatrixAElementsBy4 $Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Blocks`

```
        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Broadcast`

```
        MACRO
        MultiplyAccumulateRow $Columns, $MatrixAReg, $Broadcast, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `been`

```
;
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `bgt`

```
        cmp     x5,#8
        bgt     $Mode.ProcessNextColumnLoop16x$Rows
        cbz     x5,$Mode.ExitKernel
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ble`

```
        cmp     x5,#8
        ble     $Mode.ProcessRemainingCountN$Rows

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `block`

```
; Generates the code to clear the accumulators for a single row of the output
; block.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `blt`

```
        cmp     x4,#4
        blt     $Mode.ProcessCountMLessThan4
        ProcessRows $Mode,4
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## C

### `ClearBlockAccumulators`

```
;
; ClearBlockAccumulators
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ClearRowAccumulators`

```
;
; ClearRowAccumulators
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Columns`

```
        MACRO
        ClearRowAccumulators $Columns, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Compute`

```
;
; ComputeBlockLoop
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ComputeBlockLoop`

```
;
; ComputeBlockLoop
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `CountK`

```
;
;   CountK (x3) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `CountM`

```
;
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `CountN`

```
        cmp     x5,#8
        ble     $Mode.ProcessRemainingCountN$Rows

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `can`

```
;
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `cbnz`

```
        sub     x9,x9,#1
        cbnz    x9,$Mode.Compute$Columns.x$Rows.BlockBy1Loop

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `cbz`

```
        add     x9,x9,#4                    ; correct for over-subtract above
        cbz     x9,$Mode.Output$Columns.x$Rows.Block

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `clear`

```
;
; Generates the code to clear the accumulators for a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `cmp`

```
        mov     x4,#$Rows                   ; return number of rows handled
        cmp     x5,#8
        ble     $Mode.ProcessRemainingCountN$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `code`

```
;
; Generates the code to clear the accumulators for a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `columns`

```
;
;   CountK (x3) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `compute`

```
    IF $Rows >= 2
        add     x10,x0,x6 lsl #2            ; compute matrix A plus 1 row
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `correct`

```
$Mode.ProcessRemaining$Columns.x$Rows.Blocks
        add     x9,x9,#4                    ; correct for over-subtract above
        cbz     x9,$Mode.Ou...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `count`

```

        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## D

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `d10`

```
        PROLOG_SAVE_REG_PAIR d8,d9,#-32!
        PROLOG_SAVE_REG_PAIR d10,d11,#16

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `d11`

```
        PROLOG_SAVE_REG_PAIR d8,d9,#-32!
        PROLOG_SAVE_REG_PAIR d10,d11,#16

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `data`

```
;
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `decrement`

```

        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `definition`

```
;
;   Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `dimension`

```
;
;   lda (x6) - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `down`

```
    ENDIF
        dup     $Vec1Reg..4s,$Vec1Reg..s[2] ; shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `dup`

```
    ENDIF
        dup     $Vec1Reg..4s,$Vec1Reg..s[2] ; shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## E

### `ELIF`

```
        fmul    $Vec1Reg..4s,$Vec1Reg..4s,v0.s[0]
    ELIF $Columns <= 8
        fmul    $Vec1Reg..4s,$Vec1Reg..4s,v0.s[0]
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ELSE`

```
        fmul    $Vec3Reg..4s,$Vec3Reg..4s,v0.s[0]
    ELSE
        fmul    $Vec1Reg..4s,$Vec1Reg..4s,v0.s[0]
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `END`

```
        movi    $Vec4Reg..16b,#0
    ENDIF

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ENDIF`

```
        movi    $Vec4Reg..16b,#0
    ENDIF

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `EPILOG_RESTORE_REG_PAIR`

```
        mov     x0,x4
        EPILOG_RESTORE_REG_PAIR d10,d11,#16
        EPILOG_RESTORE_REG_PAIR d8,d9,#32!
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `EPILOG_RETURN`

```
        EPILOG_RESTORE_REG_PAIR d8,d9,#32!
        EPILOG_RETURN

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Element`

```
;
; LoadMatrixAElementsBy4
; LoadMatrixAElementsBy1
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ExitKernel`

```
        bgt     $Mode.ProcessNextColumnLoop16x$Rows
        cbz     x5,$Mode.ExitKernel

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `element`

```
;
; Generates the code to load 1 or 4 elements from matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `elements`

```
;
; Generates the code to load 1 or 4 elements from matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `entries`

```
;
; Generates the code to loop over K entries of the input matrices to produce
; the output block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## F

### `first`

```
;
;   lda (x6) - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `fixed`

```
; Generates the code to process a compute and store the output block for a
; fixed number of rows.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `fmla`

```

        fmla    $Vec1Reg..4s,v4.4s,$MatrixAReg..s[$Broadcast]
        fmla    $Vec2Reg..4s,v5.4s,$MatrixAReg..s[$Broadcast]
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `fmul`

```
    IF $Columns <= 4
        fmul    $Vec1Reg..4s,$Vec1Reg..4s,v0.s[0]
    ELIF $Columns <= 8
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `from`

```
;
; Generates the code to load 1 or 4 elements from matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## G

### `Generates`

```
;
; Generates the code to clear the accumulators for a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## H

### `handled`

```

        mov     x4,#$Rows                   ; return number of rows handled
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `has`

```
;
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## I

### `implementation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `include`

```

#include "kxarm64.h"

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `increment`

```
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
        st1     {v4.s}[0],[$AddrReg]        ; post-increment not needed for last element
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `input`

```
;
; Generates the code to loop over K entries of the input matrices to produce
; the output block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `into`

```
;
; Generates the code to multiply and accumulate into the output block.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `iterate`

```
;   CountK (x3) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `kxarm64`

```

#include "kxarm64.h"

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `LoadMatrixAElementsBy1`

```
; LoadMatrixAElementsBy4
; LoadMatrixAElementsBy1
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `LoadMatrixAElementsBy4`

```
;
; LoadMatrixAElementsBy4
; LoadMatrixAElementsBy1
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `last`

```
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
        st1     {v4.s}[0],[$AddrReg]        ; post-increment not needed for last element
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ld1`

```
    IF "$Mode"=="Add"
        ld1     {v4.s}[0],[$AddrReg]
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `lda`

```
;
;   lda (x6) - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ldc`

```
;
;   ldc (x7) - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ldp`

```
        LoadMatrixAElementsBy4 $Rows
        ldp     v4,v5,[x1],#64*4
    IF $Columns > 8
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ldr`

```

        ldr     v8,[x0],#16
    IF $Rows >= 2
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `load`

```
;
; Generates the code to load 1 or 4 elements from matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `loop`

```
;
; Generates the code to loop over K entries of the input matrices to produce
; the output block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `lsl`

```
    IF $Rows >= 2
        add     x10,x0,x6 lsl #2            ; compute matrix A plus 1 row
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## M

### `MACRO`

```

        MACRO
        ClearRowAccumulators $Columns, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MEND`

```

        MEND

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MatrixAReg`

```
        MACRO
        MultiplyAccumulateRow $Columns, $MatrixAReg, $Broadcast, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MlasSgemmCopyPackB`

```
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MlasSgemmKernel`

```

        NESTED_ENTRY MlasSgemmKernel$Mode

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MlasSgemmTransposePackB`

```
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Mode`

```
        MACRO
        ComputeBlockLoop $Mode, $Columns, $Rows

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MultiplyAccumulateBlock`

```
;
; MultiplyAccumulateBlock
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MultiplyAccumulateRow`

```
;
; MultiplyAccumulateRow
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MultiplyAlphaBlock`

```
;
; MultiplyAlphaBlock
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `MultiplyAlphaRow`

```
;
; MultiplyAlphaRow
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `matrices`

```
;
; Generates the code to loop over K entries of the input matrices to produce
; the output block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `maximum`

```
;
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `mov`

```

        movi    $Vec1Reg..16b,#0
        movi    $Vec2Reg..16b,#0
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `movi`

```

        movi    $Vec1Reg..16b,#0
        movi    $Vec2Reg..16b,#0
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `multiplication`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `multiplier`

```
;
;   Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasSgemmKernel$Mode

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `needed`

```
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
        st1     {v4.s}[0],[$AddrReg]        ; post-increment not needed for last element
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `not`

```
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
        st1     {v4.s}[0],[$AddrReg]        ; post-increment not needed for last element
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `number`

```
; Generates the code to process a compute and store the output block for a
; fixed number of rows.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## O

### `Output`

```
        add     x9,x9,#4                    ; correct for over-subtract above
        cbz     x9,$Mode.Output$Columns.x$Rows.Block

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputBlock`

```
;
; OutputBlock
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputMasked16x`

```
        sub     x5,x5,#16
        tbnz    x5,#63,$Mode.OutputMasked16x$Rows.Block
        OutputBlock $Mode,16,$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRemaining1x`

```
$Mode.OutputRemaining3x$Rows.Block
        tbz     x5,#1,$Mode.OutputRemaining1x$Rows.Block
        OutputBlock $Mode,2,$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRemaining3x`

```
$Mode.OutputRemaining7x$Rows.Block
        tbz     x5,#2,$Mode.OutputRemaining3x$Rows.Block
        OutputBlock $Mode,4,$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRemaining7x`

```
$Mode.OutputMasked16x$Rows.Block
        tbz     x5,#3,$Mode.OutputRemaining7x$Rows.Block
        OutputBlock $Mode,8,$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRow`

```
;
; OutputRow1Element
; OutputRow2Element
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRow16Element`

```
; OutputRow8Element
; OutputRow16Element
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRow1Element`

```
;
; OutputRow1Element
; OutputRow2Element
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRow2Element`

```
; OutputRow1Element
; OutputRow2Element
; OutputRow4Element
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRow4Element`

```
; OutputRow2Element
; OutputRow4Element
; OutputRow8Element
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `OutputRow8Element`

```
; OutputRow4Element
; OutputRow8Element
; OutputRow16Element
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `output`

```
;
; Generates the code to clear the accumulators for a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `over`

```
;
; Generates the code to loop over K entries of the input matrices to produce
; the output block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## P

### `PROLOG_SAVE_REG_PAIR`

```

        PROLOG_SAVE_REG_PAIR d8,d9,#-32!
        PROLOG_SAVE_REG_PAIR d10,d11,#16
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Process`

```
        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ProcessCountMLessThan2`

```
        cmp     x4,#2
        blt     $Mode.ProcessCountMLessThan2
        ProcessRows $Mode,2
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ProcessCountMLessThan4`

```
        cmp     x4,#4
        blt     $Mode.ProcessCountMLessThan4
        ProcessRows $Mode,4
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ProcessNextColumnLoop16x`

```

$Mode.ProcessNextColumnLoop16x$Rows
        ComputeBlockLoop $Mode,16,$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ProcessRemaining`

```
        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ProcessRemainingCountN`

```
        cmp     x5,#8
        ble     $Mode.ProcessRemainingCountN$Rows

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `ProcessRows`

```
;
; ProcessRows
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `packed`

```
;
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `plus`

```
    IF $Rows >= 2
        add     x10,x0,x6 lsl #2            ; compute matrix A plus 1 row
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `post`

```
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
        st1     {v4.s}[0],[$AddrReg]        ; post-increment not needed for last element
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `process`

```

        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `processed`

```
;
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `produce`

```
;
; Generates the code to loop over K entries of the input matrices to produce
; the output block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Rows`

```
        MACRO
        ClearBlockAccumulators $Columns, $Rows

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `reload`

```
        OutputBlock $Mode,16,$Rows
        mov     x0,x8                       ; reload matrix A
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `remaining`

```
    ENDIF
        dup     $Vec1Reg..4s,$Vec1Reg..s[2] ; shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `return`

```

        mov     x4,#$Rows                   ; return number of rows handled
        cmp     x5,#8
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `row`

```
;
; Generates the code to clear the accumulators for a single row of the output
; block.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `rows`

```
    IF $Rows >= 4
        add     x11,x10,x6 lsl #2           ; compute matrix A plus 2 rows
        add     x12,x11,x6 lsl #2           ; compute mat...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `SUBT`

```

        SUBT    "SGEMM kernel"
;++
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `SgemmKernelNeon`

```
;
;   SgemmKernelNeon.asm
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `SgemmKernelNeonFunction`

```
        MACRO
        SgemmKernelNeonFunction $Mode

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Supplies`

```
;
;   A (x0) - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `s10`

```
    IF $Rows >= 4
        ldr     s10,[x11],#4
        ldr     s11,[x12],#4
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `s11`

```
        ldr     s10,[x11],#4
        ldr     s11,[x12],#4
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `save`

```
        add     x15,x14,x7 lsl #2           ; compute matrix C plus 3 rows
        mov     x8,x0                       ; save matrix A

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `scalar`

```
;
;   Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `see`

```
;
;   Alpha (s0) - Supplies the scalar multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `set`

```
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `shift`

```
    ENDIF
        dup     $Vec1Reg..4s,$Vec1Reg..s[2] ; shift remaining elements down

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `st1`

```
        fmla    v4.2s,$Vec1Reg..2s,v0.s[0]
        st1     {v4.s}[0],[$AddrReg]        ; post-increment not needed for last element
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `store`

```
;
; Generates the code to store elements to the output block.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `stp`

```
        fmla    v5.4s,$Vec2Reg..4s,v0.s[0]
        stp     v4,v5,[$AddrReg],#8*4
    ELSE
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `sub`

```

        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `subtract`

```
$Mode.ProcessRemaining$Columns.x$Rows.Blocks
        add     x9,x9,#4                    ; correct for over-subtract above
        cbz     x9,$Mode.Ou...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## T

### `TEXTAREA`

```

        TEXTAREA

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `The`

```
;
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `tbnz`

```
        sub     x9,x3,#4                    ; decrement block count to process
        tbnz    x9,#63,$Mode.ProcessRemaining$Columns.x$Rows.Blocks

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `tbz`

```
        sub     x9,x9,#4
        tbz     x9,#63,$Mode.Compute$Columns.x$Rows.BlockBy4Loop

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `that`

```
;
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `this`

```
;   CountM (x4) - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `using`

```
;   B (x1) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Vec1Reg`

```
        MACRO
        ClearRowAccumulators $Columns, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Vec2Reg`

```
        MACRO
        ClearRowAccumulators $Columns, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Vec3Reg`

```
        MACRO
        ClearRowAccumulators $Columns, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `Vec4Reg`

```
        MACRO
        ClearRowAccumulators $Columns, $Vec1Reg, $Vec2Reg, $Vec3Reg, $Vec4Reg

```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v10`

```
    IF $Rows >= 4
        ldr     v10,[x11],#16
        ldr     v11,[x12],#16
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v11`

```
        ldr     v10,[x11],#16
        ldr     v11,[x12],#16
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v16`

```

        ClearRowAccumulators $Columns, v16, v17, v18, v19
    IF $Rows >= 2
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v17`

```

        ClearRowAccumulators $Columns, v16, v17, v18, v19
    IF $Rows >= 2
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v18`

```

        ClearRowAccumulators $Columns, v16, v17, v18, v19
    IF $Rows >= 2
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v19`

```

        ClearRowAccumulators $Columns, v16, v17, v18, v19
    IF $Rows >= 2
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v20`

```
    IF $Rows >= 2
        ClearRowAccumulators $Columns, v20, v21, v22, v23
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v21`

```
    IF $Rows >= 2
        ClearRowAccumulators $Columns, v20, v21, v22, v23
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v22`

```
    IF $Rows >= 2
        ClearRowAccumulators $Columns, v20, v21, v22, v23
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v23`

```
    IF $Rows >= 2
        ClearRowAccumulators $Columns, v20, v21, v22, v23
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v24`

```
    IF $Rows >= 4
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v25`

```
    IF $Rows >= 4
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v26`

```
    IF $Rows >= 4
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v27`

```
    IF $Rows >= 4
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v28`

```
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v29`

```
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v30`

```
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `v31`

```
        ClearRowAccumulators $Columns, v24, v25, v26, v27
        ClearRowAccumulators $Columns, v28, v29, v30, v31
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `value`

```
; Generates the code to multiply a single row of the output block by the alpha
; value.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## X

### `x10`

```
    IF $Rows >= 2
        ldr     v9,[x10],#16
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `x11`

```
    IF $Rows >= 4
        ldr     v10,[x11],#16
        ldr     v11,[x12],#16
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `x12`

```
        ldr     v10,[x11],#16
        ldr     v11,[x12],#16
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `x13`

```
    IF $Rows >= 2
        OutputRow$Columns.Element $Mode, x13, v20, v21, v22, v23
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `x14`

```
    IF $Rows >= 4
        OutputRow$Columns.Element $Mode, x14, v24, v25, v26, v27
        OutputRow$Columns.Element $Mode, x15, v28, v29, v30, v31
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)

### `x15`

```
        OutputRow$Columns.Element $Mode, x14, v24, v25, v26, v27
        OutputRow$Columns.Element $Mode, x15, v28, v29, v30, v31
    ENDIF
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


## Z

### `Zero`

```
        ComputeBlockLoop $Mode,16,$Rows
    IF "$Mode"=="Zero"
        MultiplyAlphaBlock 16,$Rows
```

[↑ Back to docs](SgemmKernelNeon_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
