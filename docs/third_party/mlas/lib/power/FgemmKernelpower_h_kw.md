# Keywords Index: FgemmKernelpower.h

**Source:** `third_party/mlas/lib/power/FgemmKernelpower.h`
**Total Keywords:** 130

---


## A

### `ABroadcast`

```
    Iteration(
        MLAS_FLOATTYPE ABroadcast[RowCount],
        const MLAS_GEMMTYPE* A,
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `AElements`

```

struct MlasFgemmLoadAElements
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Accumulators`

```

struct MlasFgemmZeroAccumulators
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `AlphaBroadcast`

```
        MLAS_FLOATTYPE Accumulators[4],
        MLAS_FLOATTYPE AlphaBroadcast
        )
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Arguments`

```
    Step(
        IterationArgs&&... Arguments
        )
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `action`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `any`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## B

### `BElements`

```
        MLAS_FLOATTYPE ABroadcast[RowCount],
        MLAS_FLOATTYPE BElements[4]
        )
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `bool`

```
        MLAS_FLOATTYPE AlphaBroadcast,
        bool ZeroMode
        )
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `bottom`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Count`

```

template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `const`

```
        MLAS_FLOATTYPE AElements[RowCount],
        const MLAS_GEMMTYPE* A,
        size_t lda
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `define`

```
#include "mlasi.h"
#if defined(SINGLE)
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `defined`

```
#include "mlasi.h"
#if defined(SINGLE)
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `double`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `down`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## E

### `elements`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `else`

```
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat32x4
#else
#define MLAS_FLOATTYPE MLAS_FLOAT64X2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `endif`

```
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat64x2
#endif
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `ensure`

```
//
// Templates to ensure that a loop is unrolled.
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## F

### `FgemmKernelPower`

```

    FgemmKernelPower.h

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `float`

```
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
#define MLAS_GEMMTYPE float 
#define MLAS_LOAD_FLOAT MlasLoadFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `for`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `further`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## I

### `Index`

```

template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Iteration`

```
{
    template<typename IterationType, typename... IterationArgs>
    MLAS_FORCEINLINE
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `IterationArgs`

```
{
    template<typename IterationType, typename... IterationArgs>
    MLAS_FORCEINLINE
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `IterationType`

```
{
    template<typename IterationType, typename... IterationArgs>
    MLAS_FORCEINLINE
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `IteratorType`

```

template<size_t Count, typename IteratorType>
struct MlasLoopUnroll
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `implements`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `include`

```

#include "mlasi.h"
#if defined(SINGLE)
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## K

### `kernels`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## L

### `Lane`

```
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `lda`

```
        const MLAS_GEMMTYPE* A,
        size_t lda
        )
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `ldc`

```
        MLAS_GEMMTYPE* C,
        size_t ldc,
        MLAS_FLOATTYPE AlphaBroadcast,
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `loop`

```
//
// Templates to ensure that a loop is unrolled.
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_BROADCAST_FLOAT`

```
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat32x4
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat32x4
#else
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_EXTRACT_FLOAT`

```
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_FLOAT32X4`

```
#if defined(SINGLE)
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
#define MLAS_GEMMTYPE float 
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_FLOAT64X2`

```
#else
#define MLAS_FLOATTYPE MLAS_FLOAT64X2
#define MLAS_GEMMTYPE double
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_FLOATTYPE`

```
#if defined(SINGLE)
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
#define MLAS_GEMMTYPE float 
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_FORCEINLINE`

```
    template<typename IterationType, typename... IterationArgs>
    MLAS_FORCEINLINE
    static
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_GEMMTYPE`

```
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
#define MLAS_GEMMTYPE float 
#define MLAS_LOAD_FLOAT MlasLoadFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_LOAD_FLOAT`

```
#define MLAS_GEMMTYPE float 
#define MLAS_LOAD_FLOAT MlasLoadFloat32x4
#define MLAS_ZERO_FLOAT MlasZeroFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_MULADD_FLOAT`

```
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat32x4
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_MUL_FLOAT`

```
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_STORE_FLOAT`

```
#define MLAS_ZERO_FLOAT MlasZeroFloat32x4
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MLAS_ZERO_FLOAT`

```
#define MLAS_LOAD_FLOAT MlasLoadFloat32x4
#define MLAS_ZERO_FLOAT MlasZeroFloat32x4
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasBroadcastFloat32x4`

```
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat32x4
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat32x4
#else
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasBroadcastFloat64x2`

```
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat64x2
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat64x2
#endif
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasExtractLaneFloat32x4`

```
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasExtractLaneFloat64x2`

```
#define MLAS_STORE_FLOAT MlasStoreFloat64x2
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat64x2
#define MLAS_MUL_FLOAT MlasMultiplyFloat64x2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmBroadcastAElements`

```

struct MlasFgemmBroadcastAElements
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmComputeBlock`

```
void
MlasFgemmComputeBlock(
    MLAS_FLOATTYPE Accumulators[RowCount][4],
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmLoadAElements`

```

struct MlasFgemmLoadAElements
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmMultiplyAddRow`

```

struct MlasFgemmMultiplyAddRow
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmMultiplyAlphaAddRow`

```

struct MlasFgemmMultiplyAlphaAddRow
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmMultiplyAlphaRow`

```

struct MlasFgemmMultiplyAlphaRow
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmMultiplyAlphaTrailing`

```

struct MlasFgemmMultiplyAlphaTrailing
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmSplatAElements`

```
template<unsigned Lane>
struct MlasFgemmSplatAElements
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmStoreRow`

```

struct MlasFgemmStoreRow
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmStoreScalar`

```
template<unsigned Lane>
struct MlasFgemmStoreScalar
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmStoreVector`

```
template<size_t VectorCount>
struct MlasFgemmStoreVector
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasFgemmZeroAccumulators`

```

struct MlasFgemmZeroAccumulators
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasLoadFloat32x4`

```
#define MLAS_GEMMTYPE float 
#define MLAS_LOAD_FLOAT MlasLoadFloat32x4
#define MLAS_ZERO_FLOAT MlasZeroFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasLoadFloat64x2`

```
#define MLAS_GEMMTYPE double
#define MLAS_LOAD_FLOAT MlasLoadFloat64x2
#define MLAS_ZERO_FLOAT MlasZeroFloat64x2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasLoopUnroll`

```
template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasLoopUnrollStep`

```
template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasMultiplyAddFloat32x4`

```
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat32x4
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasMultiplyAddFloat64x2`

```
#define MLAS_MUL_FLOAT MlasMultiplyFloat64x2
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat64x2
#define MLAS_BROADCAST_FLOAT MlasBroadcastFloat64x2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasMultiplyFloat32x4`

```
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
#define MLAS_MUL_FLOAT MlasMultiplyFloat32x4
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasMultiplyFloat64x2`

```
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat64x2
#define MLAS_MUL_FLOAT MlasMultiplyFloat64x2
#define MLAS_MULADD_FLOAT MlasMultiplyAddFloat64x2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasStoreFloat32x4`

```
#define MLAS_ZERO_FLOAT MlasZeroFloat32x4
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasStoreFloat64x2`

```
#define MLAS_ZERO_FLOAT MlasZeroFloat64x2
#define MLAS_STORE_FLOAT MlasStoreFloat64x2
#define MLAS_EXTRACT_FLOAT MlasExtractLaneFloat64x2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasZeroFloat32x4`

```
#define MLAS_LOAD_FLOAT MlasLoadFloat32x4
#define MLAS_ZERO_FLOAT MlasZeroFloat32x4
#define MLAS_STORE_FLOAT MlasStoreFloat32x4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `MlasZeroFloat64x2`

```
#define MLAS_LOAD_FLOAT MlasLoadFloat64x2
#define MLAS_ZERO_FLOAT MlasZeroFloat64x2
#define MLAS_STORE_FLOAT MlasStoreFloat64x2
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `matrix`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `mlasi`

```

#include "mlasi.h"
#if defined(SINGLE)
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `module`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `multiply`

```
    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## O

### `one`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `operation`

```
    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `operator`

```
    void
    operator()(
        IterationArgs&&... Arguments
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `output`

```
// Templates used with loop unrolling to perform an action on one row of the
// output.
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## P

### `perform`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `precision`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `processing`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## R

### `Row`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `RowCount`

```
{
    template<size_t RowCount, size_t Row>
    MLAS_FORCEINLINE
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `row`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `SINGLE`

```
#include "mlasi.h"
#if defined(SINGLE)
#define MLAS_FLOATTYPE MLAS_FLOAT32X4
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Shift`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Step`

```
template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `single`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `size_t`

```

template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `static`

```
    MLAS_FORCEINLINE
    static
    void
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `struct`

```
template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
{
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## T

### `Templates`

```
//
// Templates to ensure that a loop is unrolled.
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `Terminate`

```
    {
        // Terminate the loop.
    }
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `This`

```

    This module implements the kernels for the single/double precision matrix/matrix
    multiply operation (DGEMM/SGEMM).
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `template`

```

template<size_t Count, size_t Index>
struct MlasLoopUnrollStep
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `that`

```
//
// Templates to ensure that a loop is unrolled.
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `typename`

```
{
    template<typename IterationType, typename... IterationArgs>
    MLAS_FORCEINLINE
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## U

### `unaligned`

```
        //
        // Shift down any unaligned elements to the bottom for further processing.
        //
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `unrolled`

```
//
// Templates to ensure that a loop is unrolled.
//
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `unrolling`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `unsigned`

```

template<unsigned Lane>
struct MlasFgemmSplatAElements
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `used`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## V

### `Value`

```
        MLAS_GEMMTYPE* c = C + Row * ldc + Lane;
        MLAS_GEMMTYPE Value = MLAS_EXTRACT_FLOAT<Lane>(Accumulators[Row][0]);

```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `VectorCount`

```

template<size_t VectorCount>
struct MlasFgemmStoreVector
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `vec_splat`

```
    {
        ABroadcast[Row] = vec_splat(AElements[Row], Lane);
    }
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)

### `void`

```
    static
    void
    Step(
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## W

### `with`

```
//
// Templates used with loop unrolling to perform an action on one row of the
// output.
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


## Z

### `ZeroMode`

```
        MLAS_FLOATTYPE AlphaBroadcast,
        bool ZeroMode
        )
```

[↑ Back to docs](FgemmKernelpower_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
