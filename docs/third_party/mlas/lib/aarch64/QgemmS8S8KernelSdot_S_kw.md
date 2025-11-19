# Keywords Index: QgemmS8S8KernelSdot.S

**Source:** `third_party/mlas/lib/aarch64/QgemmS8S8KernelSdot.S`
**Total Keywords:** 332

---


## A

### `A55`

```
//
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 12...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ARM`

```

    This implementation uses ARM v8.4 dot product instructions.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `AddMode`

```
.LGemmS8S8.M8.StoreOutputPartial:
        cbz     x13,.LGemmS8S8.M8.StoreOutputPartialAddMode

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Apple`

```
// register tile is too small for processors with high out of order execution
// windows (such as the Apple M1). The dot product instructions for a gi...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `AssembleDotProduct`

```
#include "asmmacro.h"
#include "AssembleDotProduct.h"

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `about`

```
        // postfix, compute tail values and prepare to write results
        // We are either about to go to ProcessNextColumnLoopM8
        // where ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `accumulated`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `accumulating`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `accumulator`

```

// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `accumulators`

```

// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `actual`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `add`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `added`

```
// cell are too close to each other to avoid dependencies. To workaround this,
// the below loop uses a pair of accumulator registers that are then ad...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `address`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `adjust`

```
        add     x7,x4,x6,lsl #2             // compute output row 8
        subs    x5,x5,#8                    // adjust CountN remaining
        Sdo...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `affect`

```
// packed matrix A. At the time of this implementation, using a wider 128-bit
// load did not affect performance for higher end cores.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `alternating`

```
// packed matrix A and a pair of eight quad vectors from packed matrix B.
// With this scheme, alternating loads from the packed matrices can be
// in...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `and`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `are`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "AssembleDotProduct.h"
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `avoid`

```
// windows (such as the Apple M1). The dot product instructions for a given
// cell are too close to each other to avoid dependencies. To workaround t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## B

### `B0_next4k`

```
        add     v19.4s,v7.4s,v19.4s
        ld1     {v2.16b},[x1],#16           // load packed B0_next4k
        add     v21.4s,v7.4s,v21.4s
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `B1_next4k`

```
        sub     x3,x3,#1
        ld1     {v3.16b},[x1],#16           // load packed B1_next4k
        SdotByElement 16, 0, 4, 0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `based`

```
//
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 12...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `been`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `below`

```
// cell are too close to each other to avoid dependencies. To workaround this,
// the below loop uses a pair of accumulator registers that are then ad...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `beq`

```
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmS8S8.M1.ProcessLoop
        cmp     x4,#4                       // C...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `bit`

```
//
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 12...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `blo`

```
        cmp     x4,#4                       // CountM < 4?
        blo     .LGemmS8S8.M2.ProcessLoop
        cmp     x4,#8                       // Co...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `block`

```
// Row Sums: v8 ~ v9 
//                                          B 4x8 block
//                            -----------------------------------------
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `broadcast`

```
//                    of row and column sums
        dup     v17.4s,v8.s[0]              // broadcast row sums
        dup     v19.4s,v8.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## C

### `ColumnSumBuffer`

```
        .equ    .LGemmS8S8KernelFrame_SavedRegisters, .LGemmS8S8KernelFrame_SavedNeonRegisters
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer, ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ColumnSumBuffer0`

```
        mov     x0,x14                      // reload matrix A
        ld1     {v2.4s},[x8],#16            // load ColumnSumBuffer0
        mov     x3...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ColumnSumBuffer1`

```
        mov     x3,x15                      // reload PackedCountK
        ld1     {v3.4s},[x8],#16            // load ColumnSumBuffer1
        cbz   ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ComputeBlockLoop`

```
        add     v31.4s,v7.4s,v31.4s
        b       .LGemmS8S8.M8.ComputeBlockLoop

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ComputeBlockLoopFinish`

```
        SdotByElement 22, 0, 4, 3
        cbz     x3,.LGemmS8S8.M8.ComputeBlockLoopFinish
        SdotByElement 17, 1, 4, 0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ComputeBlockLoopStart`

```
        add     v23.4s,v3.4s,v23.4s
        b       .LGemmS8S8.M4.ComputeBlockLoopStart

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `CountM`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `CountN`

```

    CountN (x5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `can`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `cbnz`

```
        blo     .LGemmS8S8.M8.StoreOutputPartial
        cbnz    x13,.LGemmS8S8.M8.SkipAccumulateOutput
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `cbz`

```
        ld1     {v7.4s},[x8],#16            // load ColumnSumBuffer[4]
        cbz     x9,.LGemmS8S8.M8.SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `cell`

```
// windows (such as the Apple M1). The dot product instructions for a given
// cell are too close to each other to avoid dependencies. To workaround t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `close`

```
// windows (such as the Apple M1). The dot product instructions for a given
// cell are too close to each other to avoid dependencies. To workaround t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `cmp`

```
        mov     x15,x3
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmS8S8.M1.ProcessLoop
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `column`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `columns`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `combination`

```

// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `consequence`

```
//
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order exe...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `contents`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `cores`

```
//
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 12...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## D

### `Defining`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `data`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `dependencies`

```
// windows (such as the Apple M1). The dot product instructions for a given
// cell are too close to each other to avoid dependencies. To workaround t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `did`

```
// packed matrix A. At the time of this implementation, using a wider 128-bit
// load did not affect performance for higher end cores.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `dimension`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `dot`

```

    QgemmS8S8KernelSdot.S

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `down`

```
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift remaining elements down
        st1     {v18.4s},[x10],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `dup`

```
//                    of row and column sums
        dup     v17.4s,v8.s[0]              // broadcast row sums
        dup     v19.4s,v8.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## E

### `ExitKernel`

```

.LGemmS8S8.M8.ExitKernel:
        mov     x0,#8                       // return number of rows handled
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `each`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `eight`

```
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
// W...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `either`

```
        // postfix, compute tail values and prepare to write results
        // We are either about to go to ProcessNextColumnLoopM8
        // where ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `elements`

```
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift remaining elements down
        st1     {v18.4s},[x10],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `else`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `end`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `equ`

```

        .equ    .LGemmS8S8KernelFrame_SavedNeonRegisters, (2 * 8)
        .equ    .LGemmS8S8KernelFrame_SavedRegisters, .LGemmS8S8KernelFrame_SavedNe...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `every`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `execution`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `existing`

```
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `exit`

```
        // We are either about to go to ProcessNextColumnLoopM8
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmS8S8KernelSDot

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `finished`

```
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
        // so we can use x0 x3 x4 x7 as output row pointers
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `finishes`

```
// the below loop uses a pair of accumulator registers that are then added
// together when the loop finishes.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `first`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `fold`

```
        add     x10,x2,x6,lsl #2            // compute output row 2
        add     v16.4s,v16.4s,v24.4s        // fold high results into low results
...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `four`

```
//
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `frame`

```
//
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `from`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## G

### `given`

```
// register tile is too small for processors with high out of order execution
// windows (such as the Apple M1). The dot product instructions for a gi...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## H

### `handled`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `has`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `have`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `here`

```
        // We are either about to go to ProcessNextColumnLoopM8
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `high`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `higher`

```
// packed matrix A. At the time of this implementation, using a wider 128-bit
// load did not affect performance for higher end cores.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## I

### `implementation`

```

    This implementation uses ARM v8.4 dot product instructions.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "AssembleDotProduct.h"
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `initialize`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `inits`

```

        // preloading mixed with accumulator inits
        ld1     {v0.16b},[x1],#16           // load packed B0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `instructions`

```

    This implementation uses ARM v8.4 dot product instructions.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `interleaved`

```
// With this scheme, alternating loads from the packed matrices can be
// interleaved with the dot product instructions.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `into`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `iter`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `iterate`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `iteration`

```
        SdotByElement 23, 1, 4, 3
        ldr     q4,[x0],#16                 // load packed A0 for next iteration
        SdotByElement 24, 0, 5, 0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## L

### `LGemmS8S8`

```

        .equ    .LGemmS8S8KernelFrame_SavedNeonRegisters, (2 * 8)
        .equ    .LGemmS8S8KernelFrame_SavedRegisters, .LGemmS8S8KernelFrame_SavedNe...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `LGemmS8S8KernelFrame_ColumnSumBuffer`

```
        .equ    .LGemmS8S8KernelFrame_SavedRegisters, .LGemmS8S8KernelFrame_SavedNeonRegisters
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer, ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `LGemmS8S8KernelFrame_SavedNeonRegisters`

```

        .equ    .LGemmS8S8KernelFrame_SavedNeonRegisters, (2 * 8)
        .equ    .LGemmS8S8KernelFrame_SavedRegisters, .LGemmS8S8KernelFrame_SavedNe...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `LGemmS8S8KernelFrame_SavedRegisters`

```
        .equ    .LGemmS8S8KernelFrame_SavedNeonRegisters, (2 * 8)
        .equ    .LGemmS8S8KernelFrame_SavedRegisters, .LGemmS8S8KernelFrame_SavedNeo...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `LGemmS8S8KernelFrame_ZeroMode`

```
        .equ    .LGemmS8S8KernelFrame_ZeroPointB, 8 + .LGemmS8S8KernelFrame_SavedRegisters
        .equ    .LGemmS8S8KernelFrame_ZeroMode, 16 + .LGemm...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `LGemmS8S8KernelFrame_ZeroPointB`

```
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer, 0 + .LGemmS8S8KernelFrame_SavedRegisters
        .equ    .LGemmS8S8KernelFrame_ZeroPointB, 8 + ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `layout`

```
//
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ld1`

```
        mov     x14,x0
        ld1     {v8.4s},[x7],#16            // load row sum 1 ~ 4
        mov     x15,x3
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ldc`

```

    ldc (x6) - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ldp`

```
        cbnz    x13,.LGemmS8S8.M8.SkipAccumulateOutput
        ldp     q0,q1,[x2]
        ldp     q2,q3,[x10]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ldr`

```
        stp     d8,d9,[sp,#-16]!
        ldr     x8,[sp,#.LGemmS8S8KernelFrame_ColumnSumBuffer]
        ldr     x9,[sp,#.LGemmS8S8KernelFrame_ZeroPoin...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ldrb`

```
        ldr     x9,[sp,#.LGemmS8S8KernelFrame_ZeroPointB]
        ldrb    w13,[sp,#.LGemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ldur`

```
        movi    v25.4s,#0
        ldur    d5,[x0,#-24]                // load packed A0.h
        movi    v26.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `load`

```
        mov     x14,x0
        ld1     {v8.4s},[x7],#16            // load row sum 1 ~ 4
        mov     x15,x3
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `loads`

```
// packed matrix A and a pair of eight quad vectors from packed matrix B.
// With this scheme, alternating loads from the packed matrices can be
// in...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `loop`

```

// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `low`

```
// cell are too close to each other to avoid dependencies. To workaround this,
// the below loop uses a pair of accumulator registers that are then ad...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `lsl`

```
        SdotByElement 19, 1, 4, 1
        add     x10,x2,x6,lsl #2            // compute output row 2
        add     x11,x10,x6,lsl #2           // c...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `MLAS_GEMM_S8S8_KERNEL_SDOT`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `MlasGemmQuantCopyPackA`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `MlasGemmQuantCopyPackB`

```
    B (x1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `MlasGemmS8S8KernelSDot`

```

        FUNCTION_ENTRY MlasGemmS8S8KernelSDot

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `matrices`

```
//
// Process 8 rows of the matrices.
// Row Sums: v8 ~ v9 
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `maximum`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `mixed`

```

        // preloading mixed with accumulator inits
        ld1     {v0.16b},[x1],#16           // load packed B0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `mov`

```
        ldrb    w13,[sp,#.LGemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
        ld1     {v8.4s},[x7],#16            // load row sum 1 ~ 4
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `movi`

```
        ldr     d4,[x0],#32                 // load packed A0.l
        movi    v24.4s,#0
        movi    v25.4s,#0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `mul`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `must`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `negative`

```
//
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order exe...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `next`

```
//
//  unroll for the next 4 in k dimension
//                            -----------------------------------------
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `not`

```
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `nullptr`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `number`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## O

### `One`

```
//
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order exe...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Optionally`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Otherwise`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `offset`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `offsets`

```
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `optimized`

```
//
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 12...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `order`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `other`

```
// windows (such as the Apple M1). The dot product instructions for a given
// cell are too close to each other to avoid dependencies. To workaround t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `out`

```
//
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `output`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `over`

```
    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `overwriting`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## P

### `PackedCountK`

```

    PackedCountK (x3) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Process`

```
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmS8S8.M1.ProcessLoop
        cmp     x4,#4                       // C...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ProcessLoop`

```
        cmp     x4,#1                       // CountM == 1?
        beq     .LGemmS8S8.M1.ProcessLoop
        cmp     x4,#4                       // C...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ProcessNextColumnLoop`

```
        cmp     x4,#8                       // CountM < 8?
        blo     .LGemmS8S8.M4.ProcessNextColumnLoop
        ld1     {v9.4s},[x7]           ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ProcessNextColumnLoopM8`

```
        // postfix, compute tail values and prepare to write results
        // We are either about to go to ProcessNextColumnLoopM8
        // where ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `packed`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `packing`

```
//
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `pair`

```
//
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `parameters`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `partial`

```
//
// Store the partial 1 to 7 columns either overwriting the output matrix or
// accumulating into the existing contents of the output matrix.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `per`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `performance`

```
// packed matrix A. At the time of this implementation, using a wider 128-bit
// load did not affect performance for higher end cores.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `point`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `pointers`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `postfix`

```
.LGemmS8S8.M8.ComputeBlockLoopFinish:
        // postfix, compute tail values and prepare to write results
        // We are either about to go to Pro...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `pre`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `preloading`

```

        // preloading mixed with accumulator inits
        ld1     {v0.16b},[x1],#16           // load packed B0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `prepare`

```
.LGemmS8S8.M8.ComputeBlockLoopFinish:
        // postfix, compute tail values and prepare to write results
        // We are either about to go to Pro...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `processed`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `processors`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `product`

```

    This implementation uses ARM v8.4 dot product instructions.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `QgemmS8S8KernelSdot`

```

    QgemmS8S8KernelSdot.S

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q16`

```
.LGemmS8S8.M8.SkipAccumulateOutput:
        stp     q16,q17,[x2],#32
        dup     v17.4s,v8.s[0]              // broadcast row sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q17`

```
.LGemmS8S8.M8.SkipAccumulateOutput:
        stp     q16,q17,[x2],#32
        dup     v17.4s,v8.s[0]              // broadcast row sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q18`

```
        dup     v17.4s,v8.s[0]              // broadcast row sums
        stp     q18,q19,[x10]
        dup     v19.4s,v8.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q19`

```
        dup     v17.4s,v8.s[0]              // broadcast row sums
        stp     q18,q19,[x10]
        dup     v19.4s,v8.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q20`

```
        dup     v19.4s,v8.s[1]
        stp     q20,q21,[x11]
        dup     v21.4s,v8.s[2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q21`

```
        dup     v19.4s,v8.s[1]
        stp     q20,q21,[x11]
        dup     v21.4s,v8.s[2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q22`

```
        dup     v21.4s,v8.s[2]
        stp     q22,q23,[x12]
        dup     v23.4s,v8.s[3]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q23`

```
        dup     v21.4s,v8.s[2]
        stp     q22,q23,[x12]
        dup     v23.4s,v8.s[3]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q24`

```
        dup     v23.4s,v8.s[3]
        stp     q24,q25,[x0]
        dup     v25.4s,v9.s[0]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q25`

```
        dup     v23.4s,v8.s[3]
        stp     q24,q25,[x0]
        dup     v25.4s,v9.s[0]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q26`

```
        dup     v25.4s,v9.s[0]
        stp     q26,q27,[x3]
        dup     v27.4s,v9.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q27`

```
        dup     v25.4s,v9.s[0]
        stp     q26,q27,[x3]
        dup     v27.4s,v9.s[1]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q28`

```
        dup     v27.4s,v9.s[1]
        stp     q28,q29,[x4]
        dup     v29.4s,v9.s[2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q29`

```
        dup     v27.4s,v9.s[1]
        stp     q28,q29,[x4]
        dup     v29.4s,v9.s[2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q30`

```
        dup     v29.4s,v9.s[2]
        stp     q30,q31,[x7]
        dup     v31.4s,v9.s[3]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `q31`

```
        dup     v29.4s,v9.s[2]
        stp     q30,q31,[x7]
        dup     v31.4s,v9.s[3]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `quad`

```
//
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `quantization`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Row`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `RowSumBuffer`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `register`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `registers`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `reload`

```
.LGemmS8S8.M8.ProcessNextColumnLoop:
        mov     x0,x14                      // reload matrix A
        ld1     {v3.4s},[x8],#16            // loa...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `remaining`

```
        add     x7,x4,x6,lsl #2             // compute output row 8
        subs    x5,x5,#8                    // adjust CountN remaining
        Sdo...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `restored`

```
        // We are either about to go to ProcessNextColumnLoopM8
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `results`

```
.LGemmS8S8.M8.ComputeBlockLoopFinish:
        // postfix, compute tail values and prepare to write results
        // We are either about to go to Pro...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ret`

```
.LGemmS8S8.M8.ExitKernel:
        mov     x0,#8                       // return number of rows handled
        ldp     d8,d9,[sp],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `return`

```
.LGemmS8S8.M8.ExitKernel:
        mov     x0,#8                       // return number of rows handled
        ldp     d8,d9,[sp],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## S

### `S8S8`

```

    QgemmS8S8KernelSdot.S

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `SdotByElement`

```
        ld1     {v3.16b},[x1],#16           // load packed B1_next4k
        SdotByElement 16, 0, 4, 0
        SdotByElement 18, 0, 4, 1
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `SkipAccumulateOutput`

```
        blo     .LGemmS8S8.M8.StoreOutputPartial
        cbnz    x13,.LGemmS8S8.M8.SkipAccumulateOutput
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `SkipScaleByZeroPointB`

```
        ld1     {v7.4s},[x8],#16            // load ColumnSumBuffer[4]
        cbz     x9,.LGemmS8S8.M8.SkipScaleByZeroPointB

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Stack`

```
//
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Starting`

```

// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Store`

```
        SdotByElement 31, 3, 7, 3
        blo     .LGemmS8S8.M8.StoreOutputPartial
        cbnz    x13,.LGemmS8S8.M8.SkipAccumulateOutput
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial`

```
        SdotByElement 31, 3, 7, 3
        blo     .LGemmS8S8.M8.StoreOutputPartial
        cbnz    x13,.LGemmS8S8.M8.SkipAccumulateOutput
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial1`

```
.LGemmS8S8.M8.StoreOutputPartial2ZeroMode:
        tbz     x5,#1,.LGemmS8S8.M8.StoreOutputPartial1ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial1AddMode`

```
.LGemmS8S8.M8.StoreOutputPartial2AddMode:
        tbz     x5,#1,.LGemmS8S8.M8.StoreOutputPartial1AddMode
        ld1     {v0.2s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial1ZeroMode`

```
.LGemmS8S8.M8.StoreOutputPartial2ZeroMode:
        tbz     x5,#1,.LGemmS8S8.M8.StoreOutputPartial1ZeroMode
        st1     {v16.2s},[x2],#8
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial2`

```
.LGemmS8S8.M8.StoreOutputPartialZeroMode:
        tbz     x5,#2,.LGemmS8S8.M8.StoreOutputPartial2ZeroMode
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial2AddMode`

```
.LGemmS8S8.M8.StoreOutputPartialAddMode:
        tbz     x5,#2,.LGemmS8S8.M8.StoreOutputPartial2AddMode
        ld1     {v0.4s},[x2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartial2ZeroMode`

```
.LGemmS8S8.M8.StoreOutputPartialZeroMode:
        tbz     x5,#2,.LGemmS8S8.M8.StoreOutputPartial2ZeroMode
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartialAddMode`

```
.LGemmS8S8.M8.StoreOutputPartial:
        cbz     x13,.LGemmS8S8.M8.StoreOutputPartialAddMode

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `StoreOutputPartialZeroMode`

```

.LGemmS8S8.M8.StoreOutputPartialZeroMode:
        tbz     x5,#2,.LGemmS8S8.M8.StoreOutputPartial2ZeroMode
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Sums`

```
// Process 8 rows of the matrices.
// Row Sums: v8 ~ v9 
//                                          B 4x8 block
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `Supplies`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `saving`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `scaled`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `scheme`

```
// packed matrix A and a pair of eight quad vectors from packed matrix B.
// With this scheme, alternating loads from the packed matrices can be
// in...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `setup`

```
//
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `shift`

```
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift remaining elements down
        st1     {v18.4s},[x10],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `small`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `spaces`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `st1`

```
        tbz     x5,#2,.LGemmS8S8.M8.StoreOutputPartial2ZeroMode
        st1     {v16.4s},[x2],#16
        mov     v16.16b,v17.16b             // shift...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `stack`

```
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `stp`

```

        stp     d8,d9,[sp,#-16]!
        ldr     x8,[sp,#.LGemmS8S8KernelFrame_ColumnSumBuffer]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `sub`

```
.LGemmS8S8.M8.ComputeBlockLoop:
        sub     x3,x3,#1
        ld1     {v3.16b},[x1],#16           // load packed B1_next4k
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `subs`

```
        add     x7,x4,x6,lsl #2             // compute output row 8
        subs    x5,x5,#8                    // adjust CountN remaining
        Sdo...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `such`

```
// register tile is too small for processors with high out of order execution
// windows (such as the Apple M1). The dot product instructions for a gi...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `sum`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `sums`

```
// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
        dup     v17.4s,v8.s[0]     ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## T

### `The`

```

    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `These`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `tail`

```
.LGemmS8S8.M8.ComputeBlockLoopFinish:
        // postfix, compute tail values and prepare to write results
        // We are either about to go to Pro...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `task`

```
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
        // so we can use x0 x3 x4 x7 as output row pointers
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `tbz`

```
.LGemmS8S8.M8.StoreOutputPartialZeroMode:
        tbz     x5,#2,.LGemmS8S8.M8.StoreOutputPartial2ZeroMode
        st1     {v16.4s},[x2],#16
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `tensor`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `that`

```

    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `their`

```
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
        // so we can use x0 x3 x4 x7 as output row pointers
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `then`

```
// cell are too close to each other to avoid dependencies. To workaround this,
// the below loop uses a pair of accumulator registers that are then ad...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `these`

```
        have been pre-scaled by the zero point offset of matrix B if the offset
        is per-tensor (ZeroPointB is nullptr). Otherwise, these values...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `this`

```
    CountM (x4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `tile`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `time`

```
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 128-b...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `together`

```
// the below loop uses a pair of accumulator registers that are then added
// together when the loop finishes.
//
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `too`

```
// One negative consequence of using four rows here is that the accumulator
// register tile is too small for processors with high out of order execut...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized, else
        false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `unroll`

```
//
//  unroll for the next 4 in k dimension
//                            -----------------------------------------
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `use`

```

    This implementation uses ARM v8.4 dot product instructions.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `used`

```
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `uses`

```

    This implementation uses ARM v8.4 dot product instructions.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `using`

```
    A (x0) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SDOT>.

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v16`

```
//   ---------------------    -----------------------------------------
//  |v4.b[0]  ... v4.b[3] |  |v16.s[0] .. v16.s[3] v17.s[0] .. v17.s[3]|
//  |...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v17`

```
//   ---------------------    -----------------------------------------
//  |v4.b[0]  ... v4.b[3] |  |v16.s[0] .. v16.s[3] v17.s[0] .. v17.s[3]|
//  |...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v18`

```
//  |v4.b[0]  ... v4.b[3] |  |v16.s[0] .. v16.s[3] v17.s[0] .. v17.s[3]|
//  |v4.b[4]  ... v4.b[7] |  |v18.s[0] .. v18.s[3] v19.s[0] .. v19.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v19`

```
//  |v4.b[0]  ... v4.b[3] |  |v16.s[0] .. v16.s[3] v17.s[0] .. v17.s[3]|
//  |v4.b[4]  ... v4.b[7] |  |v18.s[0] .. v18.s[3] v19.s[0] .. v19.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v20`

```
//  |v4.b[4]  ... v4.b[7] |  |v18.s[0] .. v18.s[3] v19.s[0] .. v19.s[3]|
//  |v4.b[8]  ... v4.b[11]|  |v20.s[0] .. v20.s[3] v21.s[0] .. v21.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v21`

```
//  |v4.b[4]  ... v4.b[7] |  |v18.s[0] .. v18.s[3] v19.s[0] .. v19.s[3]|
//  |v4.b[8]  ... v4.b[11]|  |v20.s[0] .. v20.s[3] v21.s[0] .. v21.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v22`

```
//  |v4.b[8]  ... v4.b[11]|  |v20.s[0] .. v20.s[3] v21.s[0] .. v21.s[3]|
//  |v4.b[12] ... v4.b[15]|  |v22.s[0] .. v22.s[3] v23.s[0] .. v23.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v23`

```
//  |v4.b[8]  ... v4.b[11]|  |v20.s[0] .. v20.s[3] v21.s[0] .. v21.s[3]|
//  |v4.b[12] ... v4.b[15]|  |v22.s[0] .. v22.s[3] v23.s[0] .. v23.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v24`

```
//  |v4.b[12] ... v4.b[15]|  |v22.s[0] .. v22.s[3] v23.s[0] .. v23.s[3]|
//  |v5.b[0]  ... v5.b[3] |  |v24.s[0] .. v24.s[3] v25.s[0] .. v25.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v25`

```
//  |v4.b[12] ... v4.b[15]|  |v22.s[0] .. v22.s[3] v23.s[0] .. v23.s[3]|
//  |v5.b[0]  ... v5.b[3] |  |v24.s[0] .. v24.s[3] v25.s[0] .. v25.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v26`

```
//  |v5.b[0]  ... v5.b[3] |  |v24.s[0] .. v24.s[3] v25.s[0] .. v25.s[3]|
//  |v5.b[4]  ... v5.b[7] |  |v26.s[0] .. v26.s[3] v27.s[0] .. v27.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v27`

```
//  |v5.b[0]  ... v5.b[3] |  |v24.s[0] .. v24.s[3] v25.s[0] .. v25.s[3]|
//  |v5.b[4]  ... v5.b[7] |  |v26.s[0] .. v26.s[3] v27.s[0] .. v27.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v28`

```
//  |v5.b[4]  ... v5.b[7] |  |v26.s[0] .. v26.s[3] v27.s[0] .. v27.s[3]|
//  |v5.b[8]  ... v5.b[11]|  |v28.s[0] .. v28.s[3] v29.s[0] .. v29.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v29`

```
//  |v5.b[4]  ... v5.b[7] |  |v26.s[0] .. v26.s[3] v27.s[0] .. v27.s[3]|
//  |v5.b[8]  ... v5.b[11]|  |v28.s[0] .. v28.s[3] v29.s[0] .. v29.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v30`

```
//  |v5.b[8]  ... v5.b[11]|  |v28.s[0] .. v28.s[3] v29.s[0] .. v29.s[3]|
//  |v5.b[12] ... v5.b[15]|  |v30.s[0] .. v30.s[3] v31.s[0] .. v31.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `v31`

```
//  |v5.b[8]  ... v5.b[11]|  |v28.s[0] .. v28.s[3] v29.s[0] .. v29.s[3]|
//  |v5.b[12] ... v5.b[15]|  |v30.s[0] .. v30.s[3] v31.s[0] .. v31.s[3]|
//  ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `values`

```

    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `vector`

```
// Stack frame layout for the S8S8 kernel.
// Defining spaces for saving 2 vector registers, and pointers to parameters
// on the stack
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `vectors`

```
//
// The packing layout is setup to have a pair of four quad vectors from
// packed matrix A and a pair of eight quad vectors from packed matrix B.
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## W

### `With`

```
// packed matrix A and a pair of eight quad vectors from packed matrix B.
// With this scheme, alternating loads from the packed matrices can be
// in...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `w13`

```
        ldr     x9,[sp,#.LGemmS8S8KernelFrame_ZeroPointB]
        ldrb    w13,[sp,#.LGemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `when`

```
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `where`

```
        // We are either about to go to ProcessNextColumnLoopM8
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `wider`

```
// A55-based cores are optimized for 64-bit loads, so use 64-bit loads for
// packed matrix A. At the time of this implementation, using a wider 128-b...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `will`

```
        // where x0 and x3 are about to be restored, or exit
        // when x0 and x3 will not be used.
        // x4 x7 has finished their task
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `windows`

```
// register tile is too small for processors with high out of order execution
// windows (such as the Apple M1). The dot product instructions for a gi...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `with`

```

// Starting the loop: initialize accumulators with scaled combination
//                    of row and column sums
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `workaround`

```
// windows (such as the Apple M1). The dot product instructions for a given
// cell are too close to each other to avoid dependencies. To workaround t...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `write`

```
.LGemmS8S8.M8.ComputeBlockLoopFinish:
        // postfix, compute tail values and prepare to write results
        // We are either about to go to Pro...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## X

### `x10`

```
        SdotByElement 19, 1, 4, 1
        add     x10,x2,x6,lsl #2            // compute output row 2
        add     x11,x10,x6,lsl #2           // c...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `x11`

```
        add     x10,x2,x6,lsl #2            // compute output row 2
        add     x11,x10,x6,lsl #2           // compute output row 3
        SdotBy...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `x12`

```
        SdotByElement 23, 1, 4, 3
        add     x12,x11,x6,lsl #2           // compute output row 4
        add     x0,x12,x6,lsl #2            // c...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `x13`

```
        blo     .LGemmS8S8.M8.StoreOutputPartial
        cbnz    x13,.LGemmS8S8.M8.SkipAccumulateOutput
        ldp     q0,q1,[x2]
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `x14`

```
        ldrb    w13,[sp,#.LGemmS8S8KernelFrame_ZeroMode]
        mov     x14,x0
        ld1     {v8.4s},[x7],#16            // load row sum 1 ~ 4
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `x15`

```
        ld1     {v8.4s},[x7],#16            // load row sum 1 ~ 4
        mov     x15,x3
        cmp     x4,#1                       // CountM == 1?
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


## Z

### `ZeroMode`

```
        .equ    .LGemmS8S8KernelFrame_ZeroPointB, 8 + .LGemmS8S8KernelFrame_SavedRegisters
        .equ    .LGemmS8S8KernelFrame_ZeroMode, 16 + .LGemm...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ZeroPointB`

```
        .equ    .LGemmS8S8KernelFrame_ColumnSumBuffer, 0 + .LGemmS8S8KernelFrame_SavedRegisters
        .equ    .LGemmS8S8KernelFrame_ZeroPointB, 8 + ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ZeroPointB0`

```
        cbz     x9,.LGemmS8S8.M1.SkipScaleByZeroPointB
        ld1     {v30.4s},[x9],#16           // load ZeroPointB0
        ld1     {v31.4s},[x9],#...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `ZeroPointB1`

```
        ld1     {v30.4s},[x9],#16           // load ZeroPointB0
        ld1     {v31.4s},[x9],#16           // load ZeroPointB1
        mul     v16.4s...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)

### `zero`

```
    RowSumBuffer (x7) - Supplies the sum of each row from matrix A. These values
        have been pre-scaled by the zero point offset of matrix B if ...
```

[↑ Back to docs](QgemmS8S8KernelSdot_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
