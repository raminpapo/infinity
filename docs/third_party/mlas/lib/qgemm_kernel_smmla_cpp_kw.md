# Keywords Index: qgemm_kernel_smmla.cpp

**Source:** `third_party/mlas/lib/qgemm_kernel_smmla.cpp`
**Total Keywords:** 277

---


## A

### `AIsSigned`

```
    int32_t* RowSumBuffer,
    bool AIsSigned)
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Amazon`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `above`

```

        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `affiliates`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `aligned`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `and`

```
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `are`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `assembly`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## B

### `BIsSigned`

```
MLAS_FORCEINLINE int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_S8S8_KERNEL_SMMLA>(int32_t ZeroPointB, bool BIsSigned)
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `BytesRow`

```
void
MlasGemmS8S8CopyPackBProcessSmmla(int8_t* D, int8x8_t BytesRow[8], int32x4_t ColumnSums[2])
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy0`

```
        while (k > 0) {
            const int8_t* bcopy0 = &b[ldb * 0];
            const int8_t* bcopy1 = &b[ldb * 1];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy1`

```
            const int8_t* bcopy0 = &b[ldb * 0];
            const int8_t* bcopy1 = &b[ldb * 1];
            const int8_t* bcopy2 = &b[ldb * 2];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy2`

```
            const int8_t* bcopy1 = &b[ldb * 1];
            const int8_t* bcopy2 = &b[ldb * 2];
            const int8_t* bcopy3 = &b[ldb * 3];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy3`

```
            const int8_t* bcopy2 = &b[ldb * 2];
            const int8_t* bcopy3 = &b[ldb * 3];
            const int8_t* bcopy4 = &b[ldb * 4];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy4`

```
            const int8_t* bcopy3 = &b[ldb * 3];
            const int8_t* bcopy4 = &b[ldb * 4];
            const int8_t* bcopy5 = &b[ldb * 5];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy5`

```
            const int8_t* bcopy4 = &b[ldb * 4];
            const int8_t* bcopy5 = &b[ldb * 5];
            const int8_t* bcopy6 = &b[ldb * 6];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy6`

```
            const int8_t* bcopy5 = &b[ldb * 5];
            const int8_t* bcopy6 = &b[ldb * 6];
            const int8_t* bcopy7 = &b[ldb * 7];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bcopy7`

```
            const int8_t* bcopy6 = &b[ldb * 6];
            const int8_t* bcopy7 = &b[ldb * 7];

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `block`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `blocks`

```
    //
    // Copy data from matrix B into the destination buffer 8x2 blocks at a
    // time.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bool`

```
MLAS_FORCEINLINE int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_S8S8_KERNEL_SMMLA>(int32_t ZeroPointB, bool BIsSigned)
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `buffer`

```
    //
    // The buffer is packed as a series of 32 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bundles`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `byte`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `bytes`

```
            //
            // Copy the remaining bytes with zero padding.
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## C

### `ColSums0H`

```

    int32x4_t ColSums0H_pada = vmovq_n_s32(0);
    ColSums0H_pada = vpadalq_s16(ColSums0H_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd3.val[1])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0H_add`

```
    int32x4_t ColSums0H_ext = vextq_s32(ColSums0H_pada, ColSums0H_pada, 1);
    int32x4_t ColSums0H_add = vaddq_s32(ColSums0H_pada, ColSums0H_ext);
  ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0H_ext`

```
    ColSums0H_pada = vpadalq_s16(ColSums0H_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd3.val[1])));
    int32x4_t ColSums0H_ext = vextq_s32(ColSums0H_pada...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0H_pada`

```

    int32x4_t ColSums0H_pada = vmovq_n_s32(0);
    ColSums0H_pada = vpadalq_s16(ColSums0H_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd3.val[1])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0L`

```

    int32x4_t ColSums0L_pada = vmovq_n_s32(0);
    ColSums0L_pada = vpadalq_s16(ColSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd3.val[0])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0L_add`

```
    int32x4_t ColSums0L_ext = vextq_s32(ColSums0L_pada, ColSums0L_pada, 1);
    int32x4_t ColSums0L_add = vaddq_s32(ColSums0L_pada, ColSums0L_ext);
  ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0L_ext`

```
    ColSums0L_pada = vpadalq_s16(ColSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd3.val[0])));
    int32x4_t ColSums0L_ext = vextq_s32(ColSums0L_pada...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums0L_pada`

```

    int32x4_t ColSums0L_pada = vmovq_n_s32(0);
    ColSums0L_pada = vpadalq_s16(ColSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd3.val[0])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1H`

```

    int32x4_t ColSums1H_pada = vmovq_n_s32(0);
    ColSums1H_pada = vpadalq_s16(ColSums1H_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd4.val[1])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1H_add`

```
    int32x4_t ColSums1H_ext = vextq_s32(ColSums1H_pada, ColSums1H_pada, 1);
    int32x4_t ColSums1H_add = vaddq_s32(ColSums1H_pada, ColSums1H_ext);
  ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1H_ext`

```
    ColSums1H_pada = vpadalq_s16(ColSums1H_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd4.val[1])));
    int32x4_t ColSums1H_ext = vextq_s32(ColSums1H_pada...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1H_pada`

```

    int32x4_t ColSums1H_pada = vmovq_n_s32(0);
    ColSums1H_pada = vpadalq_s16(ColSums1H_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd4.val[1])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1L`

```

    int32x4_t ColSums1L_pada = vmovq_n_s32(0);
    ColSums1L_pada = vpadalq_s16(ColSums1L_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd4.val[0])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1L_add`

```
    int32x4_t ColSums1L_ext = vextq_s32(ColSums1L_pada, ColSums1L_pada, 1);
    int32x4_t ColSums1L_add = vaddq_s32(ColSums1L_pada, ColSums1L_ext);
  ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1L_ext`

```
    ColSums1L_pada = vpadalq_s16(ColSums1L_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd4.val[0])));
    int32x4_t ColSums1L_ext = vextq_s32(ColSums1L_pada...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColSums1L_pada`

```

    int32x4_t ColSums1L_pada = vmovq_n_s32(0);
    ColSums1L_pada = vpadalq_s16(ColSums1L_pada, vpaddlq_s8(vreinterpretq_s8_s32(zd4.val[0])));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColumnSumBuffer`

```
                                                    size_t CountK,
                                                    int32_t* ColumnSumBuffer,
     ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColumnSumVector`

```
                            const int32_t* RowSumVector,
                            const int32_t* ColumnSumVector,
                            const...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ColumnSums`

```
void
MlasGemmS8S8CopyPackBProcessSmmla(int8_t* D, int8x8_t BytesRow[8], int32x4_t ColumnSums[2])
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Copy`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `CountK`

```
                            int32_t* C,
                            size_t PackedCountK,
                            size_t CountM,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `CountM`

```
                            size_t PackedCountK,
                            size_t CountM,
                            size_t CountN,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `CountN`

```
                            size_t CountM,
                            size_t CountN,
                            size_t ldc,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `care`

```
    if (CountM > 0) {
        // No need to pad the rows to 2, the .S takes care of zero pdding
        const int8_t* a = reinterpret_cast<const int8_...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `columns`

```
            //
            // zero pad the remaining columns to 8
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `com`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `const`

```
size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
                            const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{24, 128, 256};
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `cpp`

```

    qgemm_kernel_smmla.cpp

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## D

### `D_uint8_t`

```
MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>(
    MLAS_GEMM_S8S8_KERNEL_SMMLA::PackedAType* D_uint8_t,
    const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Define`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Dst`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SMMLA>(MLAS_GEMM_S8S8_KERNEL_SMMLA::PackedBType* Dst,
                                              ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `data`

```
    //
    // Copy data from matrix B into the destination buffer 8x2 blocks at a
    // time.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `destination`

```
    //
    // Copy data from matrix B into the destination buffer 8x2 blocks at a
    // time.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## E

### `eight`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `elements`

```
            //
            // Zero pad the remaining elements to make 8 columns.
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `else`

```

            } else {
                vst1q_s8(&PaddedMatrixBData[0], ZeroVector);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## F

### `following`

```
    // a series of 64 byte vectors where eight rows are interleaved with the
    // following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `for`

```

            for (size_t kk = 0; kk < k; kk++) {
                PaddedMatrixAData[kk] = a[kk];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `four`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `from`

```
    //
    // Copy data from matrix B into the destination buffer 8x2 blocks at a
    // time.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## I

### `Inc`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Interleave`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `implements`

```

    This module implements smmla QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `include`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int16x8x2_t`

```
    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int32_t`

```
                            const uint8_t* B,
                            int32_t* C,
                            size_t PackedCountK,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int32x2_t`

```
            int32x4_t RowSums0L_add = vaddq_s32(RowSums0L_pada, RowSums0L_ext);
            int32x2_t RowSums0L = {vdups_laneq_s32(RowSums0L_add, 0),
...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int32x4_t`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int32x4x2_t`

```

    int32x4x2_t zd3 =
        vzipq_s32(vreinterpretq_s32_s16(zd1.val[0]), vreinterpretq_s32_s16(zd2.val[0]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int64_t`

```
        while (k >= 16) {
            int64x2_t v0 = vld1q_s64(reinterpret_cast<const int64_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int64x1_t`

```
        while (k >= 8) {
            int64x1_t v0 = *reinterpret_cast<const int64x1_t*>(a0);
            a0 += 8;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int64x2_t`

```
        while (k >= 16) {
            int64x2_t v0 = vld1q_s64(reinterpret_cast<const int64_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int8_t`

```
size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
                            const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int8x16_t`

```

            int8x16_t PackedVector = vld1q_s8(PaddedMatrixAData);
            vst1q_s8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int8x16x2_t`

```

    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `int8x8_t`

```
void
MlasGemmS8S8CopyPackBProcessSmmla(int8_t* D, int8x8_t BytesRow[8], int32x4_t ColumnSums[2])
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `interleaved`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `intermediate`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `into`

```
    //
    // Copy data from matrix B into the destination buffer 8x2 blocks at a
    // time.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `its`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## K

### `kernel`

```

    qgemm_kernel_smmla.cpp

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `kernels`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `lda`

```
    const uint8_t* A,
    size_t lda,
    size_t CountM,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ldb`

```
                                                    const uint8_t* B,
                                                    size_t ldb,
                ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ldc`

```
                            size_t CountN,
                            size_t ldc,
                            const int32_t* RowSumVector,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `load`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MLASCALL`

```

size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <>
MLAS_FORCEINLINE int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_S8S8_KERNEL_SMMLA>(int32_t ZeroPointB, bool BIsSigned)
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MLAS_GEMM_QUANT_DISPATCH`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSmmla = {
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SMMLA>,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MLAS_GEMM_QUANT_STRIDES`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{24, 128, 256};
    static constexpr MLAS_GEMM_QUANT_STRI...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MLAS_GEMM_S8S8_KERNEL_SMMLA`

```

struct MLAS_GEMM_S8S8_KERNEL_SMMLA {
    typedef uint8_t PackedAType;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
{
    MLAS_UNREFERENCED_PARAMETER(BIsSigned);
    return ZeroPointB;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MMLA`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmQuantCopyPackA`

```
void
MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>(
    MLAS_GEMM_S8S8_KERNEL_SMMLA::PackedAType* D_uint8_t,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmQuantCopyPackB`

```
void
MlasGemmQuantCopyPackB<MLAS_GEMM_S8S8_KERNEL_SMMLA>(MLAS_GEMM_S8S8_KERNEL_SMMLA::PackedBType* Dst,
                                              ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmQuantFixupZeroPointB`

```
MLAS_FORCEINLINE int32_t
MlasGemmQuantFixupZeroPointB<MLAS_GEMM_S8S8_KERNEL_SMMLA>(int32_t ZeroPointB, bool BIsSigned)
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmQuantKernel`

```
MLAS_FORCEINLINE size_t
MlasGemmQuantKernel<MLAS_GEMM_S8S8_KERNEL_SMMLA>(const MLAS_GEMM_S8S8_KERNEL_SMMLA::PackedAType* A,
                          ...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmQuantOperation`

```
const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSmmla = {
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SMMLA>,
    MlasGemmQuantPackedOperation...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmQuantPackedOperation`

```
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SMMLA>,
    MlasGemmQuantPackedOperation<MLAS_GEMM_S8S8_KERNEL_SMMLA>,
    MlasGemmQuantCopyPackB<MLA...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmS8S8CopyPackBProcessSmmla`

```
void
MlasGemmS8S8CopyPackBProcessSmmla(int8_t* D, int8x8_t BytesRow[8], int32x4_t ColumnSums[2])
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmS8S8DispatchSmmla`

```

const MLAS_GEMM_QUANT_DISPATCH MlasGemmS8S8DispatchSmmla = {
    MlasGemmQuantOperation<MLAS_GEMM_S8S8_KERNEL_SMMLA>,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmS8S8KernelSmmlaAdd`

```
size_t MLASCALL
MlasGemmS8S8KernelSmmlaAdd(const uint8_t* A,
                           const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `MlasGemmS8S8KernelSmmlaZero`

```
size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
                            const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `make`

```
            //
            // Zero pad the remaining elements to make 8 columns.
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `matrix`

```
    //
    // Process 8 rows of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"
#include "qgemm.h"
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `module`

```

    This module implements smmla QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `multiple`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## N

### `NEON`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Name`

```

Module Name:

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `need`

```
    if (CountM > 0) {
        // No need to pad the rows to 2, the .S takes care of zero pdding
        const int8_t* a = reinterpret_cast<const int8_...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `not`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `number`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## O

### `OffsetAType`

```
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
    typedef int8_t OffsetBType;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `OffsetBType`

```
    typedef int8_t OffsetAType;
    typedef int8_t OffsetBType;

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `odd`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `one`

```
    //
    // Process one row of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `output`

```

        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## P

### `PackedAType`

```
struct MLAS_GEMM_S8S8_KERNEL_SMMLA {
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PackedBType`

```
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
    typedef int8_t OffsetAType;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PackedCountK`

```
                            int32_t* C,
                            size_t PackedCountK,
                            size_t CountM,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PackedK`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{24, 128, 256};
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PackedStrides`

```
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{24, 128, 256};
    static constexpr MLAS_GEMM_QUANT_STRIDES PackedStrides{24, 128, 384};
};
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PackedVector`

```

            int8x16_t PackedVector = vld1q_s8(PaddedMatrixAData);
            vst1q_s8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Pad`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    int8_t PaddedMatrixAData[64];

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PaddedMatrixAData`

```
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
    int8_t PaddedMatrixAData[64];

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `PaddedMatrixBData`

```
        size_t k = CountK;
        int8_t PaddedMatrixBData[64];
        int32x4_t ColumnSums[2];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Process`

```
    //
    // Process 8 rows of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `packed`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `pad`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `padded`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `padded_end`

```
            int8_t* padded = PaddedMatrixBData;
            int8_t* padded_end = padded + CountN;
            do {
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `padding`

```
            //
            // Copy the remaining bytes with zero padding.
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `pattern`

```
    // a series of 64 byte vectors where eight rows are interleaved with the
    // following pattern:
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `pdding`

```
    if (CountM > 0) {
        // No need to pad the rows to 2, the .S takes care of zero pdding
        const int8_t* a = reinterpret_cast<const int8_...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `processed`

```
        // Zero pad the output buffer to a multiple of PackedK if the above
        // processed an odd number of four row bundles.
        //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `prototypes`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## Q

### `QGEMM`

```

    This module implements smmla QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `qgemm`

```

    qgemm_kernel_smmla.cpp

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `qgemm_kernel_smmla`

```

    qgemm_kernel_smmla.cpp

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## R

### `Reserved`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Rights`

```
Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumBuffer`

```
    size_t CountK,
    int32_t* RowSumBuffer,
    bool AIsSigned)
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumVector`

```
                            size_t ldc,
                            const int32_t* RowSumVector,
                            const int32_t* ColumnSumV...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0H`

```

            int32x4_t RowSums0H_pada = vmovq_n_s32(0);
            RowSums0H_pada = vpadalq_s16(RowSums0H_pada, vpaddlq_s8(vreinterpretq_s8_s64(z2)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0H_add`

```
            int32x4_t RowSums0H_ext = vextq_s32(RowSums0H_pada, RowSums0H_pada, 1);
            int32x4_t RowSums0H_add = vaddq_s32(RowSums0H_pada, Ro...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0H_ext`

```

            int32x4_t RowSums0H_ext = vextq_s32(RowSums0H_pada, RowSums0H_pada, 1);
            int32x4_t RowSums0H_add = vaddq_s32(RowSums0H_pada, R...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0H_pada`

```

            int32x4_t RowSums0H_pada = vmovq_n_s32(0);
            RowSums0H_pada = vpadalq_s16(RowSums0H_pada, vpaddlq_s8(vreinterpretq_s8_s64(z2)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0L`

```

            int32x4_t RowSums0L_pada = vmovq_n_s32(0);
            RowSums0L_pada = vpadalq_s16(RowSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s64(z0)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0L_add`

```
            int32x4_t RowSums0L_ext = vextq_s32(RowSums0L_pada, RowSums0L_pada, 1);
            int32x4_t RowSums0L_add = vaddq_s32(RowSums0L_pada, Ro...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0L_ext`

```

            int32x4_t RowSums0L_ext = vextq_s32(RowSums0L_pada, RowSums0L_pada, 1);
            int32x4_t RowSums0L_add = vaddq_s32(RowSums0L_pada, R...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums0L_pada`

```

            int32x4_t RowSums0L_pada = vmovq_n_s32(0);
            RowSums0L_pada = vpadalq_s16(RowSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s64(z0)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1`

```
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1H`

```

            int32x4_t RowSums1H_pada = vmovq_n_s32(0);
            RowSums1H_pada = vpadalq_s16(RowSums1H_pada, vpaddlq_s8(vreinterpretq_s8_s64(z6)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1H_add`

```
            int32x4_t RowSums1H_ext = vextq_s32(RowSums1H_pada, RowSums1H_pada, 1);
            int32x4_t RowSums1H_add = vaddq_s32(RowSums1H_pada, Ro...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1H_ext`

```

            int32x4_t RowSums1H_ext = vextq_s32(RowSums1H_pada, RowSums1H_pada, 1);
            int32x4_t RowSums1H_add = vaddq_s32(RowSums1H_pada, R...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1H_pada`

```

            int32x4_t RowSums1H_pada = vmovq_n_s32(0);
            RowSums1H_pada = vpadalq_s16(RowSums1H_pada, vpaddlq_s8(vreinterpretq_s8_s64(z6)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1L`

```

            int32x4_t RowSums1L_pada = vmovq_n_s32(0);
            RowSums1L_pada = vpadalq_s16(RowSums1L_pada, vpaddlq_s8(vreinterpretq_s8_s64(z4)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1L_add`

```
            int32x4_t RowSums1L_ext = vextq_s32(RowSums1L_pada, RowSums1L_pada, 1);
            int32x4_t RowSums1L_add = vaddq_s32(RowSums1L_pada, Ro...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1L_ext`

```

            int32x4_t RowSums1L_ext = vextq_s32(RowSums1L_pada, RowSums1L_pada, 1);
            int32x4_t RowSums1L_add = vaddq_s32(RowSums1L_pada, R...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSums1L_pada`

```

            int32x4_t RowSums1L_pada = vmovq_n_s32(0);
            RowSums1L_pada = vpadalq_s16(RowSums1L_pada, vpaddlq_s8(vreinterpretq_s8_s64(z4)))...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsH`

```

            int32x4_t RowSumsH_pada = vmovq_n_s32(0);
            RowSumsH_pada = vpadalq_s16(RowSumsH_pada, vpaddlq_s8(vreinterpretq_s8_s64(z2)));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsH_add`

```
            int32x4_t RowSumsH_ext = vextq_s32(RowSumsH_pada, RowSumsH_pada, 1);
            int32x4_t RowSumsH_add = vaddq_s32(RowSumsH_pada, RowSums...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsH_ext`

```

            int32x4_t RowSumsH_ext = vextq_s32(RowSumsH_pada, RowSumsH_pada, 1);
            int32x4_t RowSumsH_add = vaddq_s32(RowSumsH_pada, RowSum...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsH_pada`

```

            int32x4_t RowSumsH_pada = vmovq_n_s32(0);
            RowSumsH_pada = vpadalq_s16(RowSumsH_pada, vpaddlq_s8(vreinterpretq_s8_s64(z2)));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsL`

```

            int32x4_t RowSumsL_pada = vmovq_n_s32(0);
            RowSumsL_pada = vpadalq_s16(RowSumsL_pada, vpaddlq_s8(vreinterpretq_s8_s64(z0)));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsL_add`

```
            int32x4_t RowSumsL_ext = vextq_s32(RowSumsL_pada, RowSumsL_pada, 1);
            int32x4_t RowSumsL_add = vaddq_s32(RowSumsL_pada, RowSums...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsL_ext`

```

            int32x4_t RowSumsL_ext = vextq_s32(RowSumsL_pada, RowSumsL_pada, 1);
            int32x4_t RowSumsL_add = vaddq_s32(RowSumsL_pada, RowSum...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowSumsL_pada`

```

            int32x4_t RowSumsL_pada = vmovq_n_s32(0);
            RowSumsL_pada = vpadalq_s16(RowSumsL_pada, vpaddlq_s8(vreinterpretq_s8_s64(z0)));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `RowsHandled`

```
{
    size_t RowsHandled;

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `registers`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `reinterpret_cast`

```
{
    int8_t* D = reinterpret_cast<int8_t*>(D_uint8_t);
    MLAS_UNREFERENCED_PARAMETER(AIsSigned);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `remaining`

```
            //
            // zero pad the remaining columns to 8
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `repeated`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `return`

```
    MLAS_UNREFERENCED_PARAMETER(BIsSigned);
    return ZeroPointB;
}
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.
Copyright 2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `routines`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `row`

```
    //
    // Process 8 rows of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `rows`

```
    //
    // Process 8 rows of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## S

### `SMMLA`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `Strides`

```
    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{24, 128, 256};
    static constexpr MLAS_GEMM_QUANT_STRI...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `series`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `size_t`

```

size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `smmla`

```

    qgemm_kernel_smmla.cpp

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `stack`

```
            //
            // Copy the remaining bytes to the zero padded stack buffer.
            //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `static`

```

    static constexpr size_t PackedK = 8;
    static constexpr MLAS_GEMM_QUANT_STRIDES Strides{24, 128, 256};
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `struct`

```

struct MLAS_GEMM_S8S8_KERNEL_SMMLA {
    typedef uint8_t PackedAType;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## T

### `The`

```
    //
    // The buffer is packed as a series of 32 byte vectors where four rows are
    // interleaved with the following pattern:
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `This`

```

    This module implements smmla QGEMM kernel.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `takes`

```
    if (CountM > 0) {
        // No need to pad the rows to 2, the .S takes care of zero pdding
        const int8_t* a = reinterpret_cast<const int8_...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `template`

```

template <>
MLAS_FORCEINLINE int32_t
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `then`

```
    //
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `time`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `times`

```
    //
    // This pattern is repeated (CountK / 8) times.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `two`

```
    //
    // Process two rows of matrix A.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `typedef`

```
struct MLAS_GEMM_S8S8_KERNEL_SMMLA {
    typedef uint8_t PackedAType;
    typedef uint8_t PackedBType;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## U

### `uint8_t`

```
size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
                            const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `using`

```
        //
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## V

### `v02`

```
{
    int8x16_t v02 = vcombine_s8(BytesRow[0], BytesRow[2]);
    int8x16_t v13 = vcombine_s8(BytesRow[1], BytesRow[3]);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `v13`

```
    int8x16_t v02 = vcombine_s8(BytesRow[0], BytesRow[2]);
    int8x16_t v13 = vcombine_s8(BytesRow[1], BytesRow[3]);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `v46`

```

    int8x16_t v46 = vcombine_s8(BytesRow[4], BytesRow[6]);
    int8x16_t v57 = vcombine_s8(BytesRow[5], BytesRow[7]);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `v57`

```
    int8x16_t v46 = vcombine_s8(BytesRow[4], BytesRow[6]);
    int8x16_t v57 = vcombine_s8(BytesRow[5], BytesRow[7]);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vadd_s32`

```

            RowSums = vadd_s32(RowSums, RowSumsL);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vaddq_s32`

```
            int32x4_t RowSums0L_ext = vextq_s32(RowSums0L_pada, RowSums0L_pada, 1);
            int32x4_t RowSums0L_add = vaddq_s32(RowSums0L_pada, Ro...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vaddvq_s32`

```

        *RowSumBuffer = int32_t(vaddvq_s32(RowSums));
    }
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `val`

```
    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vcombine_s32`

```

            RowSums0 = vaddq_s32(RowSums0, vcombine_s32(RowSums0L, RowSums0H));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vcombine_s64`

```

            int64x2_t z01 = vcombine_s64(v0, v1);
            int64x2_t z23 = vcombine_s64(v2, v3);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vcombine_s8`

```
{
    int8x16_t v02 = vcombine_s8(BytesRow[0], BytesRow[2]);
    int8x16_t v13 = vcombine_s8(BytesRow[1], BytesRow[3]);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vdups_laneq_s32`

```
            int32x4_t RowSums0L_add = vaddq_s32(RowSums0L_pada, RowSums0L_ext);
            int32x2_t RowSums0L = {vdups_laneq_s32(RowSums0L_add, 0),
...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vector`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vectors`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vextq_s32`

```

            int32x4_t RowSums0L_ext = vextq_s32(RowSums0L_pada, RowSums0L_pada, 1);
            int32x4_t RowSums0L_add = vaddq_s32(RowSums0L_pada, R...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vget_low_s8`

```
            BytesRow[0] = vld1_s8(&b[ldb * 0]);
            BytesRow[1] = (k >= 2) ? vld1_s8(&b[ldb * 1]) : vget_low_s8(ZeroVector);
            Bytes...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vld1_s8`

```
        while (k >= 8) {
            BytesRow[0] = vld1_s8(&b[ldb * 0]);
            BytesRow[1] = vld1_s8(&b[ldb * 1]);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vld1q_s64`

```
        while (k >= 16) {
            int64x2_t v0 = vld1q_s64(reinterpret_cast<const int64_t*>(a0));
            a0 += 16;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vld1q_s8`

```

            int8x16_t PackedVector = vld1q_s8(PaddedMatrixAData);
            vst1q_s8(D, PackedVector);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vmov_n_s32`

```
        size_t k = CountK;
        int32x2_t RowSums = vmov_n_s32(0);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vmovq_n_s32`

```
        size_t k = CountK;
        int32x4_t RowSums0 = vmovq_n_s32(0);
        int32x4_t RowSums1 = vmovq_n_s32(0);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vmovq_n_s8`

```

            vst1q_s8(d, vmovq_n_s8(0));
            vst1q_s8(&d[16], vmovq_n_s8(0));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `void`

```
template <>
void
MlasGemmQuantCopyPackA<MLAS_GEMM_S8S8_KERNEL_SMMLA>(
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vpadalq_s16`

```
            int32x4_t RowSums0L_pada = vmovq_n_s32(0);
            RowSums0L_pada = vpadalq_s16(RowSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s64(z0)));...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vpaddlq_s8`

```
            int32x4_t RowSums0L_pada = vmovq_n_s32(0);
            RowSums0L_pada = vpadalq_s16(RowSums0L_pada, vpaddlq_s8(vreinterpretq_s8_s64(z0)));...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vreinterpretq_s16_s8`

```
    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vreinterpretq_s32_s16`

```
    int32x4x2_t zd3 =
        vzipq_s32(vreinterpretq_s32_s16(zd1.val[0]), vreinterpretq_s32_s16(zd2.val[0]));
    int32x4x2_t zd4 =
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vreinterpretq_s8_s32`

```

    vst1q_s8(&D[0], vreinterpretq_s8_s32(zd3.val[0]));
    vst1q_s8(&D[16], vreinterpretq_s8_s32(zd3.val[1]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vreinterpretq_s8_s64`

```

            vst1q_s8(&D[0], vreinterpretq_s8_s64(z0));
            vst1q_s8(&D[16], vreinterpretq_s8_s64(z2));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vst1_s32`

```

        vst1_s32(RowSumBuffer, RowSums);
        RowSumBuffer += 2;
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vst1q_s32`

```

        vst1q_s32(RowSumBuffer, RowSums0);
        vst1q_s32(&RowSumBuffer[4], RowSums1);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vst1q_s8`

```

            vst1q_s8(&D[0], vreinterpretq_s8_s64(z0));
            vst1q_s8(&D[16], vreinterpretq_s8_s64(z2));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vzip1q_s64`

```

            int64x2_t z0 = vzip1q_s64(v0, v1);
            int64x2_t z1 = vzip2q_s64(v0, v1);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vzip2q_s64`

```
            int64x2_t z0 = vzip1q_s64(v0, v1);
            int64x2_t z1 = vzip2q_s64(v0, v1);
            int64x2_t z2 = vzip1q_s64(v2, v3);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vzipq_s16`

```
    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vzipq_s32`

```
    int32x4x2_t zd3 =
        vzipq_s32(vreinterpretq_s32_s16(zd1.val[0]), vreinterpretq_s32_s16(zd2.val[0]));
    int32x4x2_t zd4 =
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `vzipq_s8`

```

    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## W

### `where`

```
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are interleaved...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `while`

```

    while (CountM >= 8) {
        const int8_t* a0 = reinterpret_cast<const int8_t*>(A);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `with`

```
    //
    // MMLA kernels load 8x8 block of A with four vector registers. So A is packed
    // a series of 64 byte vectors where eight rows are inte...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `write`

```
        // Interleave rows of matrix B using an intermediate zero padded stack
        // buffer and write to the packed buffer.
        //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `written`

```
//
// Define the prototypes of the NEON SMMLA routines written in assembly.
//
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


## Z

### `Zero`

```
size_t MLASCALL
MlasGemmS8S8KernelSmmlaZero(const uint8_t* A,
                            const uint8_t* B,
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ZeroMode`

```
                                                 const int32_t* ZeroPointB,
                                                 bool ZeroMode)
{
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ZeroPointB`

```
                            const int32_t* ColumnSumVector,
                            const int32_t* ZeroPointB);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `ZeroVector`

```
    int8_t* D = reinterpret_cast<int8_t*>(Dst);
    const int8x16_t ZeroVector = vmovq_n_s8(0);
    int8x8_t BytesRow[8];
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `z01`

```

            int64x2_t z01 = vcombine_s64(v0, v1);
            int64x2_t z23 = vcombine_s64(v2, v3);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `z23`

```
            int64x2_t z01 = vcombine_s64(v0, v1);
            int64x2_t z23 = vcombine_s64(v2, v3);
            int64x2_t z45 = vcombine_s64(v4, v5);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `z45`

```
            int64x2_t z23 = vcombine_s64(v2, v3);
            int64x2_t z45 = vcombine_s64(v4, v5);
            int64x2_t z67 = vcombine_s64(v6, v7);
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `z67`

```
            int64x2_t z45 = vcombine_s64(v4, v5);
            int64x2_t z67 = vcombine_s64(v6, v7);

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zd1`

```
    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zd2`

```
    int8x16x2_t zw2 = vzipq_s8(v46, v57);
    int16x8x2_t zd2 = vzipq_s16(vreinterpretq_s16_s8(zw2.val[0]), vreinterpretq_s16_s8(zw2.val[1]));

```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zd3`

```

    int32x4x2_t zd3 =
        vzipq_s32(vreinterpretq_s32_s16(zd1.val[0]), vreinterpretq_s32_s16(zd2.val[0]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zd4`

```
        vzipq_s32(vreinterpretq_s32_s16(zd1.val[0]), vreinterpretq_s32_s16(zd2.val[0]));
    int32x4x2_t zd4 =
        vzipq_s32(vreinterpretq_s32_s16...
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zero`

```
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zeroes`

```
    // If CountK is not aligned to a multiple of eight, then the vector is padded
    // with zeroes.
    //
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zw1`

```

    int8x16x2_t zw1 = vzipq_s8(v02, v13);
    int16x8x2_t zd1 = vzipq_s16(vreinterpretq_s16_s8(zw1.val[0]), vreinterpretq_s16_s8(zw1.val[1]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)

### `zw2`

```

    int8x16x2_t zw2 = vzipq_s8(v46, v57);
    int16x8x2_t zd2 = vzipq_s16(vreinterpretq_s16_s8(zw2.val[0]), vreinterpretq_s16_s8(zw2.val[1]));
```

[↑ Back to docs](qgemm_kernel_smmla_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
