# Keywords Index: q4_dq.cpp

**Source:** `third_party/mlas/lib/q4_dq.cpp`
**Total Keywords:** 475

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Array`

```
                // and unpacking. We can potentially make this qbits generic
                // by wraping the packing/unpacking code like cutlass::Ar...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `abs`

```
            size_t klen = std::min(size_t(T::BlkLen), K - k);
            float amax = 0.0f; // abs(max)
            float max = 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `achieve`

```
        // Must avoid multiple thread write to a single byte, which means the starting index
        // of a thread block must be even. To achieve tha...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `add`

```
struct BlockwiseQuantizer {
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `aligned`

```
        if (columns & 1) {
            QuantizeColumnWisePackUnaligned(src, scales, zero_points, dst, rows, columns, quant_block_size, thread_pool);
 ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `along`

```
/**
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated....
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `amax`

```
            size_t klen = std::min(size_t(T::BlkLen), K - k);
            float amax = 0.0f; // abs(max)
            float max = 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `and`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `any`

```

            // Handle any clamping
            uint8_t &zp = MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(dst_ptr);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `are`

```
struct BitsTraits {
    static_assert(qbits <= 8, "Only BitsTraits are for small number of bits!");

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `auto`

```
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_ptr = reinterpret_cast...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `avoid`

```
                                   MLAS_THREADPOOL *thread_pool) {
        // Must avoid multiple thread write to a single byte, which means the start...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## B

### `Based`

```
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated. Bas...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BitsTraits`

```
template <int qbits>
struct BitsTraits {
    static_assert(qbits <= 8, "Only BitsTraits are for small number of bits!");
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlkLen`

```
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
    return N * KBlocks * T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlkQ4BufSize`

```
template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlkQ4Sym`

```
    switch (QType) {
        case BlkQ4Sym:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK0>(N, K);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlkQ4Sym128`

```
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK2>(N, K);
        case BlkQ4Sym128:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK4>(N, K);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlkQ4Sym64`

```
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK0>(N, K);
        case BlkQ4Sym64:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK2>(N, K);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlobSize`

```
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
    return N * KBlocks * T::BlobSize;
}
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Blockwise`

```
/**
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlockwiseQDQQuantizer`

```
template <typename Tin, int qbits>
struct BlockwiseQDQQuantizer;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `BlockwiseQuantizer`

```
template <typename ElementT, int32_t block_size, int32_t qbits, bool Columnwise>
struct BlockwiseQuantizer {
    // To support other qbits, need to ad...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Both`

```
        // weight transpose thread block is [dst_bytes_per_quant_blk, 2] on dst_Transpose.
        // Map to src it is [quant_block_size, 1]. Both in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `based`

```
     * @brief Quantize a matrix shape [rows, columns] row-wise. Scales and zero points are calculated.
     *        Quantized data are packed row-wis...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `been`

```
    /**
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor a...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `bit`

```

template <int qbits>
struct BitsTraits {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `bits`

```

template <int qbits>
struct BitsTraits {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `block`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `block_idx`

```

        MlasTryBatchParallel(thread_pool, total_thrd_blks, [&](ptrdiff_t block_idx) {
            uint8_t zp_bytes[BitsTraits<qbits>::kPackSize];
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `block_size`

```
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quantized together
 * @tparam qbits          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `blocked`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `blocks`

```
     * @param[in]  weights       pointer to the quantized weights, column major: [columns, rows]
     * @param[in]  scales        pointer to the scale...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `bool`

```
 */
template <typename ElementT, int32_t block_size, int32_t qbits, bool Columnwise>
struct BlockwiseQuantizer {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `both`

```
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor and dst t...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `brief`

```
/**
 * @brief Rectify min/max from a set of weights, and convert to scale and zero point
 *        for quantization
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `buffer`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `buffer_col_size`

```
                    // per buffer column
                    auto buffer_col_size = std::min(buffer_size, columns - buffer_idx);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `buffer_idx`

```
                auto quant_row_size = std::min(quant_block_size, row_idx_end - row_idx);
                auto input_buffer_idx = input_idx;
          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `buffer_size`

```
            // !!warning!!: buffering the whole thread block
            constexpr int32_t buffer_size = 128;
            if (buffer_size != thread_bl...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `buffering`

```
        MlasTryBatchParallel(thread_pool, static_cast<ptrdiff_t>(num_thread_blk), [&](ptrdiff_t thread_blk_idx) {
            // !!warning!!: bufferin...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `buffers`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `but`

```
        if (zero_point_bytes) {
            // this works for qbits == 4 but may need to be updated for other qbits values
            *zero_point_byt...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `byte`

```

    // number of qbit elements to pack into whole bytes
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 :...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `bytes`

```

    // number of qbit elements to pack into whole bytes
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 :...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## C

### `Column_`

```
template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
          >
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Columns`

```
        if (columns % 2 != 0) {
            throw std::runtime_error("Columns must be multiple of 2.");
        }
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Columnwise`

```
 * @tparam qbits          number of bits in each quantized element
 * @tparam Columnwise     true:  elements in a block come from one single column
 *...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `CountK`

```
        for (size_t k = 0; k < K; k += T::BlkLen) {
            size_t CountK = std::min(K - k, T::BlkLen);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `c_blk_idx`

```
            const int32_t r_blk_idx = static_cast<int32_t>(block_idx / thrd_col_blks);
            const int32_t c_blk_idx = static_cast<int32_t>(bloc...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `c_end`

```
            const int32_t r_end = std::min(r + ThreadBlk::kRow, rows);
            const int32_t c_end = std::min(c + ThreadBlk::kColumn, columns);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `calculate`

```
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated. Bas...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `calculated`

```
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated. Bas...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `can`

```

                // scan a single block to extract range [min, max]
                float min = std::numeric_limits<float>::max();
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `case`

```
    switch (QType) {
        case BlkQ4Sym:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK0>(N, K);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `ceil`

```
     * @param scales            the scales of quantized blocks, row major layout with shape:
     *                          [rows * ceil(columns / qu...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `clamp`

```

            // Handle any clamping
            uint8_t &zp = MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(dst_ptr);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `clamping`

```

            // Handle any clamping
            uint8_t &zp = MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(dst_ptr);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `code`

```
struct BlockwiseQuantizer {
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `col_idx`

```
            const int32_t row_idx = row_thread_blk_idx * quant_block_size;
            const int32_t col_idx = col_thread_blk_idx * buffer_size;
     ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `col_size`

```
            const int32_t row_size = std::min(quant_block_size, rows - row_idx);
            const int32_t col_size = std::min(buffer_size, columns - ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `col_thread_blk_idx`

```
            const int32_t row_thread_blk_idx = static_cast<int32_t>(thread_blk_idx / num_col_thread_blk);
            const int32_t col_thread_blk_idx...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `column`

```
    for (size_t n = 0; n < N; n++) {
        const float *src = FpData; // starting from top of the column

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `columns`

```
template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
          >
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `columnwise`

```
template <typename T, int qbits>
void MlasBlockwiseQuantMetaShape(int block_size, bool columnwise, int rows, int columns, int &meta_rows, int &meta_co...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `come`

```
 * @tparam qbits          number of bits in each quantized element
 * @tparam Columnwise     true:  elements in a block come from one single column
 *...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `compress`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `compute`

```

            // compute scale and zero point
            for (int kpack = 0; kpack < BitsTraits<qbits>::kPackSize; kpack++) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `conditional_t`

```

    using QuantBlk = std::conditional_t<Columnwise, Shape2D<block_size, 1>, Shape2D<1, block_size>>;
    using ThreadBlk = Shape2D<QuantBlk::kRow * B...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `consecutive`

```
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated. Bas...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `consider`

```
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor and dst t...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `const`

```
template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `constexpr`

```
template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `contains`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `convert`

```
/**
 * @brief Rectify min/max from a set of weights, and convert to scale and zero point
 *        for quantization
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `cpp`

```

    q4_dq.cpp

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `cross`

```
                                                MLAS_THREADPOOL *thread_pool) {
        // Thread block is [quant_block_size * 2, columns], so the pac...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `customize`

```
        // Must avoid multiple thread write to a single byte, which means the starting index
        // of a thread block must be even. To achieve tha...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `cutlass`

```
                // and unpacking. We can potentially make this qbits generic
                // by wraping the packing/unpacking code like cutlass::Ar...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## D

### `Dequantize`

```
    /**
     * @brief Dequantize a column major quantized matrix, and store the result in a column major
     * matrix for use in GEMM
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `data`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `data_bytes`

```
    static MLAS_FORCEINLINE void
    quantizedBufferSizes(int rows, int columns, size_t &data_bytes, size_t &scale_num_elements, size_t *zero_point_by...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `default`

```
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK4>(N, K);
        default:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK1>(N, K);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dequantization`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dequantize`

```
     * matrix for use in GEMM
     * @param[out] dst           pointer to the dequantized matrix, column major: [columns, rows]
     * @param[in]  wei...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dequantized`

```
     * matrix for use in GEMM
     * @param[out] dst           pointer to the dequantized matrix, column major: [columns, rows]
     * @param[in]  wei...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dest`

```

            float *dest = FpData + ldb * k + n;
            const float scale = MlasQ4BlkScale<T>(src);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `distance`

```
     * @param columns
     * @param leadingDimension   stride of the source matrix, i.e. distance from one row to the next
     */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst`

```
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_ptr = reinterpret_cast...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst0`

```
    //  -->
    //  | dst0: low 4 bit | dst1: low 4 bit  |
    //  | dst0: high 4 bit| dst1: high 4 bit |
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst0_t`

```
            uint8_t src0_t, src1_t;
            uint8_t dst0_t, dst1_t;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst1`

```
    //  -->
    //  | dst0: low 4 bit | dst1: low 4 bit  |
    //  | dst0: high 4 bit| dst1: high 4 bit |
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst1_t`

```
            uint8_t src0_t, src1_t;
            uint8_t dst0_t, dst1_t;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_bytes_per_quant_blk`

```
        auto row_quant_blk_num = (rows + quant_block_size - 1) / quant_block_size;
        auto dst_bytes_per_quant_blk = (quant_block_size * 4 + 7) /...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_idx`

```
            auto dstT_col_idx = col_thread_blk_idx * 2;
            auto dst_idx = dstT_col_idx * dstT_num_row + dstT_row_idx;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_ptr`

```
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_ptr = reinterpret_cast...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_scales`

```
     *                          [columns, ceil(rows / quant_block_size), ceil(quant_block_size * qbits / 8)]
     * @param dst_scales        [columns,...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_weights`

```
     *                          [ceil(ceil(rows / quant_block_size) * columns * qbits / 8 )].
     * @param dst_weights       the transposed quantized...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_zero_points`

```
     * @param dst_scales        [columns, ceil(rows / quant_block_size)]
     * @param dst_zero_points   [columns, ceil(ceil(rows / quant_block_size) ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `dst_zp_row_num`

```
            // on dst_Transpose. Map to src it is [row_quant_blk_num, 1]. Both in uint8_t.
            auto dst_zp_row_num = (row_quant_blk_num + 1) /...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `due`

```
                // !! 4b specific code
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `during`

```
     *        Since both src tensor and dst tensor are packed, it's not needed to consider sign
     *        during the unpacking/packing in transpos...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## E

### `ElementT`

```
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quan...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `each`

```
 * @tparam block_size     number of elemenets quantized together
 * @tparam qbits          number of bits in each quantized element
 * @tparam Columnw...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `elemenets`

```
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quantized together
 * @tparam qbits          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `element`

```
    static int const kColumn = Column_;       ///< columns of a matrix
    static int const kCount = Row_ * Column_; ///< total number of elements in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `elements`

```
    static int const kColumn = Column_;       ///< columns of a matrix
    static int const kCount = Row_ * Column_; ///< total number of elements in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `else`

```
                zp = 0;
            } else if (zero_point_fp > 15.0f) {
                zp = 15;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `equal`

```
            if (buffer_size != thread_blk_size) {
                throw std::runtime_error("buffer size must be equal to thread block size.");
       ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `even`

```
        // Must avoid multiple thread write to a single byte, which means the starting index
        // of a thread block must be even. To achieve tha...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `exception`

```
#include "q4common.h"
#include <exception>

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `extract`

```

                // scan a single block to extract range [min, max]
                float min = std::numeric_limits<float>::max();
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## F

### `FpData`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `FpQ4GemmDispatch`

```
size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
        ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `fabsf`

```
                const float v = src[ldb * l];
                if (amax < fabsf(v)) {
                    amax = fabsf(v);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `fajin`

```
            for (int32_t j = 0, input_idx_t = input_idx; j < row_size; ++j, input_idx_t += columns) {
                // TODO(fajin): use SIMD
       ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `false`

```
 * @tparam Columnwise     true:  elements in a block come from one single column
 *                        false: elements in a block come from one si...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `fill_n`

```
            uint8_t zp_bytes[BitsTraits<qbits>::kPackSize];
            std::fill_n(zp_bytes, BitsTraits<qbits>::kPackSize, (uint8_t)8);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `float`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `floating`

```
 *        for quantization
 * @tparam ScaleT   type of scale, usually floating point of various bits
 * @tparam qbits  number of int bits used for zer...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `for`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `format`

```
/***************************************************************
 * The quantization format that pack data and quantization
 * parameters into separat...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `fp16`

```
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quan...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `fp32`

```
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quan...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `from`

```
    for (size_t n = 0; n < N; n++) {
        const float *src = FpData; // starting from top of the column

```

[↑ Back to docs](q4_dq_cpp_docs.md)


## G

### `GEMM`

```
     * @brief Dequantize a column major quantized matrix, and store the result in a column major
     * matrix for use in GEMM
     * @param[out] dst ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `GetElem`

```
struct BlockwiseQDQQuantizer<Tin, 4> {
    static MLAS_FORCEINLINE uint8_t GetElem(uint8_t val, int32_t idx) { return (val >> (idx << 2)) & 0xF; }

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `GetMlasPlatform`

```
size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
        ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `generic`

```
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We can potentially make this qbits generic...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## H

### `Handle`

```

            // Handle any clamping
            uint8_t &zp = MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(dst_ptr);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `has`

```
    /**
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor a...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `high`

```
    // If src is row major, then dst is column major. Transpose:
    //  | src0: low 4 bit | src0: high 4 bit |
    //  | src1: low 4 bit | src1: high...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## I

### `Input`

```
/**
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated....
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Int4`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `idx`

```

        MlasTryBatchParallel(thread_pool, total_thrd_blks, [&](ptrdiff_t block_idx) {
            uint8_t zp_bytes[BitsTraits<qbits>::kPackSize];
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `implementations`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `implemented`

```
        MLAS_UNREFERENCED_PARAMETER(thread_pool);
        throw std::runtime_error("BlockwiseQDQQuantizer::BlockwiseQDQQuantizer is not implemented");...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `include`

```

#include "q4common.h"
#include <exception>
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `index`

```
                                   MLAS_THREADPOOL *thread_pool) {
        // Must avoid multiple thread write to a single byte, which means the start...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `input`

```
 *        are stored in row major, so the output tensor reserves same shape, in terms of qbits type,
 *        as the input tensor.
 * @tparam Tin    ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `input_buffer_idx`

```
                auto quant_row_size = std::min(quant_block_size, row_idx_end - row_idx);
                auto input_buffer_idx = input_idx;
          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `input_idx`

```
            const int32_t col_size = std::min(buffer_size, columns - col_idx);
            // input_idx, scale_idx, col_size are aligned to 2
        ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `input_idx_t`

```
            // calculate min/max
            for (int32_t j = 0, input_idx_t = input_idx; j < row_size; ++j, input_idx_t += columns) {
               ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `input_idx_t_end`

```
                        auto input_idx_t_start = input_idx_t;
                        auto input_idx_t_end = input_idx_t + buffer_col_size;
          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `input_idx_t_start`

```
                    for (int32_t j = 0; j < quant_row_size; ++j, input_idx_t += columns) {
                        auto input_idx_t_start = input_idx_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `int`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `int32_t`

```
 */
template <typename ElementT, int32_t block_size, int32_t qbits, bool Columnwise>
struct BlockwiseQuantizer {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `int4`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `int8_t`

```
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_ptr = reinterpret_cast...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `into`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## K

### `KBlocks`

```
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
    return N * KBlocks * T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `kColumn`

```
    static int const kRow = Row_;             ///< rows of a matrix
    static int const kColumn = Column_;       ///< columns of a matrix
    static ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `kCount`

```
    static int const kColumn = Column_;       ///< columns of a matrix
    static int const kCount = Row_ * Column_; ///< total number of elements in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `kRow`

```
struct Shape2D {
    static int const kRow = Row_;             ///< rows of a matrix
    static int const kColumn = Column_;       ///< columns of a m...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `kklen`

```
            for (size_t kk = 0; kk < klen; kk += 32) {
                size_t kklen = std::min((size_t)32, klen - kk);
                for (size_t l =...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `klen`

```
        for (size_t k = 0; k < K; k += T::BlkLen) {
            size_t klen = std::min(size_t(T::BlkLen), K - k);
            float amax = 0.0f; // ab...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `kpack`

```
            // compute scale and zero point
            for (int kpack = 0; kpack < BitsTraits<qbits>::kPackSize; kpack++) {

```

[↑ Back to docs](q4_dq_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `language`

```
    Int4 block quantization is used to compress weight tensors of large
    language models.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `large`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `layout`

```
     * @param[in]  weights       pointer to the quantized weights, column major: [columns, rows]
     * @param[in]  scales        pointer to the scale...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `ldb`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `leading`

```
     * @param columns
     * @param leadingDimension   stride of the source matrix, i.e. distance from one row to the next
     */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `leading_dimension`

```
                           int columns,
                           int leading_dimension,
                           MLAS_THREADPOOL *thread_pool) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `like`

```
                // and unpacking. We can potentially make this qbits generic
                // by wraping the packing/unpacking code like cutlass::Ar...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `loop`

```
                // !! 4b specific code
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `low`

```
    // If src is row major, then dst is column major. Transpose:
    //  | src0: low 4 bit | src0: high 4 bit |
    //  | src1: low 4 bit | src1: high...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `lowest`

```
        const auto num_thread_blk = num_row_thread_blk * num_col_thread_blk;
        constexpr auto minf = std::numeric_limits<float>::lowest();
     ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLASCALL`

```

size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_BLK_QUANT_TYPE`

```

size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_FORCEINLINE`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_FP16`

```

template void MlasBlockwiseQuantMetaShape<MLAS_FP16, 4>(int block_size, bool columnwise, int rows, int columns, int &meta_rows, int &meta_cols);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_Q4TYPE_BLK0`

```
        case BlkQ4Sym:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK0>(N, K);
        case BlkQ4Sym64:
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_Q4TYPE_BLK1`

```
        default:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK1>(N, K);
    }
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_Q4TYPE_BLK2`

```
        case BlkQ4Sym64:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK2>(N, K);
        case BlkQ4Sym128:
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_Q4TYPE_BLK4`

```
        case BlkQ4Sym128:
            return BlkQ4BufSize<MLAS_Q4TYPE_BLK4>(N, K);
        default:
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_THREADPOOL`

```
                                     int32_t leadingDimension,
                                     MLAS_THREADPOOL *thread_pool) {
        // Thread ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
                                MLAS_THREADPOOL *thread_pool) {
        MLAS_UNREFERENCED_PARAMETER(src);
        MLAS_UNREFERENCED_PARAMETER(scales);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Map`

```
        // weight transpose thread block is [dst_bytes_per_quant_blk, 2] on dst_Transpose.
        // Map to src it is [quant_block_size, 1]. Both in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MatMulNbits`

```
    /**
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor a...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Matrix`

```
    /**
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transpos...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasBlockwiseQuantMetaShape`

```
template <typename T, int qbits>
void MlasBlockwiseQuantMetaShape(int block_size, bool columnwise, int rows, int columns, int &meta_rows, int &meta_co...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasBlockwiseQuantizedBufferSizes`

```

void MLASCALL MlasBlockwiseQuantizedBufferSizes(int qbits,
                                                int block_size,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasBlockwiseQuantizedShape`

```
template <typename T, int qbits>
void MlasBlockwiseQuantizedShape(int block_size, bool columnwise, int rows, int columns, int &q_rows, int &q_cols) {
...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasDequantizeBlockwise`

```
template <typename T, int qbits>
void MlasDequantizeBlockwise(T *dst,
                             const uint8_t *src,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasDivRoundup`

```
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
    return N * KBlocks * T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4BlkData`

```
            MlasQ4BlkScale<T>(dst_ptr) = scale;
            uint8_t *data = MlasQ4BlkData<T>(dst_ptr);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4BlkScale`

```
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
            MlasQ4BlkScale<T>(dst_ptr) = scale;
            uint8_t *data = Ml...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4BlkZeroPoint`

```
            // Handle any clamping
            uint8_t &zp = MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(dst_ptr);
            if (zero_point_fp < 0.0f) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4GemmPackB`

```

size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4GemmPackBImpl`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4GemmPackBSize`

```

size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4GemmUnPackB`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmUnPackBImpl(float *FpData, const void *PackedBuf, size_t N, size_t K, size_t ldb) {
    const au...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQ4GemmUnPackBImpl`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmUnPackBImpl(float *FpData, const void *PackedBuf, size_t N, size_t K, size_t ldb) {
    const au...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQDQQuantizeBlockwise`

```
template <typename Tin, int qbits>
void MlasQDQQuantizeBlockwise(const Tin *src,
                              Tin *scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQDQTransposeBlockwiseQuantized`

```
template <typename Tin, int qbits>
void MlasQDQTransposeBlockwiseQuantized(const uint8_t *src_weights,
                                        const T...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasQuantizeBlockwise`

```
template <typename T, int qbits>
void MlasQuantizeBlockwise(uint8_t *dst,
                           T *scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `MlasTryBatchParallel`

```

        MlasTryBatchParallel(thread_pool, total_thrd_blks, [&](ptrdiff_t block_idx) {
            uint8_t zp_bytes[BitsTraits<qbits>::kPackSize];
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Move`

```

            // Move to next block of values in this column
            dst_ptr += T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Must`

```
                                   MLAS_THREADPOOL *thread_pool) {
        // Must avoid multiple thread write to a single byte, which means the start...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `major`

```

        // quantized matrix is stored in column major, packed by column
        q_rows = (meta_rows * QuantBlk::kRow * qbits + 7) / 8;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `make`

```
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We can potentially make this qbits generic...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `matrix`

```

template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `max`

```
            size_t klen = std::min(size_t(T::BlkLen), K - k);
            float amax = 0.0f; // abs(max)
            float max = 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `maxf`

```
        constexpr auto minf = std::numeric_limits<float>::lowest();
        constexpr auto maxf = std::numeric_limits<float>::max();

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `may`

```
        if (zero_point_bytes) {
            // this works for qbits == 4 but may need to be updated for other qbits values
            *zero_point_byt...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `means`

```
 *        or row. Scales and zeros are calculated. Based on qbits, consecutive quantized elements
 *        in memory are packed together, which means...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `memory`

```
 *        or row. Scales and zeros are calculated. Based on qbits, consecutive quantized elements
 *        in memory are packed together, which means...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_c`

```

    static MLAS_FORCEINLINE void quantizeMetaShape(int rows, int columns, int &meta_rows, int &meta_cols) {
        meta_rows = (rows + QuantBlk::kRo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_col`

```

    static MLAS_FORCEINLINE void quantizeMetaShape(int rows, int columns, int &meta_rows, int &meta_cols) {
        meta_rows = (rows + QuantBlk::kRo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_cols`

```

    static MLAS_FORCEINLINE void quantizeMetaShape(int rows, int columns, int &meta_rows, int &meta_cols) {
        meta_rows = (rows + QuantBlk::kRo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_idx`

```
                if (row_start < row_end) {
                    const int32_t meta_idx = meta_col * row_blks + meta_row + kpack;
                    if...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_r`

```

    static MLAS_FORCEINLINE void quantizeMetaShape(int rows, int columns, int &meta_rows, int &meta_cols) {
        meta_rows = (rows + QuantBlk::kRo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_row`

```

    static MLAS_FORCEINLINE void quantizeMetaShape(int rows, int columns, int &meta_rows, int &meta_cols) {
        meta_rows = (rows + QuantBlk::kRo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `meta_rows`

```

    static MLAS_FORCEINLINE void quantizeMetaShape(int rows, int columns, int &meta_rows, int &meta_cols) {
        meta_rows = (rows + QuantBlk::kRo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `methods`

```
/**
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `mid_fp`

```
    constexpr int mid_v = BitsTraits<qbits>::kMid;
    constexpr float mid_fp = static_cast<float>(-mid_v);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `mid_v`

```
MLAS_FORCEINLINE void range2scale(float min, float max, ScaleT &scale) {
    constexpr int mid_v = BitsTraits<qbits>::kMid;
    constexpr float mid_fp...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `min`

```
        for (size_t k = 0; k < K; k += T::BlkLen) {
            size_t klen = std::min(size_t(T::BlkLen), K - k);
            float amax = 0.0f; // ab...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `minf`

```
        const auto num_thread_blk = num_row_thread_blk * num_col_thread_blk;
        constexpr auto minf = std::numeric_limits<float>::lowest();
     ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `models`

```
    Int4 block quantization is used to compress weight tensors of large
    language models.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `module`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `move`

```

        FpData++; // move to next column
    }
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `multiple`

```
                                   MLAS_THREADPOOL *thread_pool) {
        // Must avoid multiple thread write to a single byte, which means the start...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `must`

```
     * @param rows              number of rows in the source matrix
     * @param columns           number of columns in the source matrix, must satis...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `need`

```
struct BlockwiseQuantizer {
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `needed`

```
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor and dst t...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `next`

```

            // Move to next block of values in this column
            dst_ptr += T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `not`

```
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 : 0;
    static_assert(kPackSize != 0, "Packing to whole b...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `nullptr`

```
size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
        ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `num_col_thread_blk`

```
        const auto num_row_thread_blk = (rows + quant_block_size - 1) / quant_block_size;
        const auto num_col_thread_blk = (columns + thread_bl...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `num_row_thread_blk`

```
        constexpr int32_t thread_blk_size = 128;
        const auto num_row_thread_blk = (rows + quant_block_size - 1) / quant_block_size;
        con...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `num_thread_blk`

```
        const auto num_col_thread_blk = (columns + thread_blk_size - 1) / thread_blk_size;
        const auto num_thread_blk = num_row_thread_blk * nu...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `number`

```
    static int const kColumn = Column_;       ///< columns of a matrix
    static int const kCount = Row_ * Column_; ///< total number of elements in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `numbers`

```

            // !! 4b specific code as we need to pack 2 4b numbers into one byte
            if (zero_points != nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `numeric_limits`

```
            size_t klen = std::min(MLAS_Q4TYPE_BLK1::BlkLen, K - k);
            float min = std::numeric_limits<float>::max();
            float max ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## O

### `Only`

```
struct BitsTraits {
    static_assert(qbits <= 8, "Only BitsTraits are for small number of bits!");

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `one`

```
 * @tparam qbits          number of bits in each quantized element
 * @tparam Columnwise     true:  elements in a block come from one single column
 *...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `other`

```
struct BlockwiseQuantizer {
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `out`

```
 * @param[in]   max
 * @param[out]  scale
 * @param[out]  zp
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `output`

```
 *        in memory are packed together, which means the packing is along the row. Quantized data
 *        are stored in row major, so the output ten...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## P

### `Pack`

```

size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `PackedBuf`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Packing`

```
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 : 0;
    static_assert(kPackSize != 0, "Packing to whole b...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `pack`

```
/***************************************************************
 * The quantization format that pack data and quantization
 * parameters into separat...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `packed`

```

        // quantized matrix is stored in column major, packed by column
        q_rows = (meta_rows * QuantBlk::kRow * qbits + 7) / 8;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `packed_col_size`

```
        auto dstT_num_row = row_quant_blk_num * dst_bytes_per_quant_blk;
        auto packed_col_size = columns / 2;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `packing`

```
struct BlockwiseQuantizer {
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `parallel`

```
     * @param quant_block_size  number of elements quantized together.
     * @param thread_pool       thread pool for parallel processing
     */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `param`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `parameter`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `parameters`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `parity`

```
        // of a thread block must be even. To achieve that, we need to customize the thread
        // block size based on the parity of columns.
    ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `partitioning`

```
                                     MLAS_THREADPOOL *thread_pool) {
        // Thread partitioning
        const auto thrd_row_blks = (rows + ThreadB...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `per`

```
            for (; row_idx < row_idx_end; row_idx += quant_block_size) {
                // per quant block row
                auto quant_row_size = ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `point`

```
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
            float zero_point_fp = min;
            if (scale != 0.0f) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `pointer`

```
     *        and packed data are stored in column major (transposed)
     * @param[out] dst           pointer to the quantized weights, column major:...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `points`

```
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
    static_assert(qbits == 4, "Only 4b block qua...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `pool`

```
                                     int32_t leadingDimension,
                                     MLAS_THREADPOOL *thread_pool) {
        // Thread ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `position`

```

                // store scale and zero point at quant parameter matrix position
                if (row_start < row_end) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `potentially`

```
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We can potentially make this qbits generic...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `private`

```

private:
    static void QuantizeColumnWisePackAligned(const Tin *src,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `processing`

```
     * @param quant_block_size  number of elements quantized together.
     * @param thread_pool       thread pool for parallel processing
     */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `ptrdiff_t`

```

        MlasTryBatchParallel(thread_pool, total_thrd_blks, [&](ptrdiff_t block_idx) {
            uint8_t zp_bytes[BitsTraits<qbits>::kPackSize];
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## Q

### `QDQ`

```
/**
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated....
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QType`

```

size_t MLASCALL MlasQ4GemmPackBSize(MLAS_BLK_QUANT_TYPE QType, size_t N, size_t K) {
    if (GetMlasPlatform().FpQ4GemmDispatch == nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QuantBlk`

```

    using QuantBlk = std::conditional_t<Columnwise, Shape2D<block_size, 1>, Shape2D<1, block_size>>;
    using ThreadBlk = Shape2D<QuantBlk::kRow * B...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Quantize`

```
template <typename ElementT, int32_t block_size, int32_t qbits, bool Columnwise>
struct BlockwiseQuantizer {
    // To support other qbits, need to ad...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QuantizeColumnWise`

```
     */
    static void QuantizeColumnWise(const Tin *src,
                                   Tin *scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QuantizeColumnWisePackAligned`

```
        } else {
            QuantizeColumnWisePackAligned(src, scales, zero_points, dst, rows, columns, quant_block_size, thread_pool);
        }
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QuantizeColumnWisePackUnaligned`

```
        if (columns & 1) {
            QuantizeColumnWisePackUnaligned(src, scales, zero_points, dst, rows, columns, quant_block_size, thread_pool);
 ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QuantizeRowWise`

```
     */
    static void QuantizeRowWise(const Tin *src,
                                Tin *scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `QuantizeV`

```

    static MLAS_FORCEINLINE uint8_t QuantizeV(Tin src, float reciprocal_scale, uint8_t zero_point) {
        return static_cast<uint8_t>(
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Quantized`

```
    /**
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transpos...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q4_dq`

```

    q4_dq.cpp

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q4common`

```

#include "q4common.h"
#include <exception>
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q_cols`

```

    static MLAS_FORCEINLINE void quantizedShape(int rows, int columns, int &q_rows, int &q_cols) {
        int meta_rows;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q_data_size_in_bytes`

```
                                                int columns,
                                                size_t &q_data_size_in_bytes,
           ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q_rows`

```

    static MLAS_FORCEINLINE void quantizedShape(int rows, int columns, int &q_rows, int &q_cols) {
        int meta_rows;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q_scale_num_elements`

```
                                                size_t &q_data_size_in_bytes,
                                                size_t &q_scale_num_elem...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `q_zero_point_size_in_bytes`

```
                                                size_t &q_scale_num_elements,
                                                size_t *q_zero_point_siz...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `qbit`

```

template <int qbits>
struct BitsTraits {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `qbits`

```

template <int qbits>
struct BitsTraits {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `quant`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `quant_block_size`

```
     *        major, so the output tensor reserves the shape, in terms output type.
     *        Thread block is [1, quant_block_size * 2].
     * @p...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `quant_row_size`

```
                // per quant block row
                auto quant_row_size = std::min(quant_block_size, row_idx_end - row_idx);
                auto i...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `quantization`

```
    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `quantize`

```
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quantized together
 * @tparam qbits          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `quantized`

```
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quantized together
 * @tparam qbits          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## R

### `Rectify`

```
/**
 * @brief Rectify min/max from a set of weights, and convert to scale and zero point
 *        for quantization
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Row`

```

template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Row_`

```

template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `r_blk_idx`

```

            const int32_t r_blk_idx = static_cast<int32_t>(block_idx / thrd_col_blks);
            const int32_t c_blk_idx = static_cast<int32_t>(blo...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `r_end`

```

            const int32_t r_end = std::min(r + ThreadBlk::kRow, rows);
            const int32_t c_end = std::min(c + ThreadBlk::kColumn, columns);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `range`

```
template <typename ScaleT, int qbits>
MLAS_FORCEINLINE void range2scalezp(float min, float max, ScaleT &scale, uint8_t &zp) {
    constexpr int zp_max...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `range2scale`

```
template <typename ScaleT, int qbits>
MLAS_FORCEINLINE void range2scalezp(float min, float max, ScaleT &scale, uint8_t &zp) {
    constexpr int zp_max...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `range2scalezp`

```
template <typename ScaleT, int qbits>
MLAS_FORCEINLINE void range2scalezp(float min, float max, ScaleT &scale, uint8_t &zp) {
    constexpr int zp_max...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `reciprocal_scale`

```
            const float scale = max / (-8);
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
            MlasQ4BlkScale<T>(dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `reciprocal_scale1`

```
                    if (i + 1 < r_end) {
                        float reciprocal_scale1 = reciprocal_scale;
                        if constexpr (Qua...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `reciprocal_scale_t`

```
            }
            float reciprocal_scale_t[buffer_size];
            uint8_t zp_t[buffer_size];
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `reinterpret_cast`

```
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_ptr = reinterpret_cast...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `reserves`

```
 *        in memory are packed together, which means the packing is along the row. Quantized data
 *        are stored in row major, so the output ten...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `result`

```
    /**
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transpos...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `resulting`

```
    /**
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transpos...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `return`

```
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
    return N * KBlocks * T::BlobSize;
}
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `roundf`

```
            } else {
                zp = (uint8_t)roundf(zero_point_fp);
            }
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row`

```

template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_blks`

```
        // Thread partitioning
        const auto thrd_row_blks = (rows + ThreadBlk::kRow - 1) / ThreadBlk::kRow;
        const auto thrd_col_blks = (...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_end`

```
                const int row_start = r + kpack * QuantBlk::kRow;
                const int row_end = std::min(row_start + QuantBlk::kRow, r_end);
   ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_idx`

```
            const int32_t col_thread_blk_idx = static_cast<int32_t>(thread_blk_idx % num_col_thread_blk);
            const int32_t row_idx = row_thre...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_idx_end`

```
            int32_t row_idx = row_thread_blk_idx * row_thread_blk_size;
            int32_t row_idx_end = std::min(row_thread_blk_size + row_idx, rows...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_quant_blk_num`

```

        auto row_quant_blk_num = (rows + quant_block_size - 1) / quant_block_size;
        auto dst_bytes_per_quant_blk = (quant_block_size * 4 + 7) ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_size`

```
            const int32_t col_idx = col_thread_blk_idx * buffer_size;
            const int32_t row_size = std::min(quant_block_size, rows - row_idx);...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_start`

```
                float max = -min;
                const int row_start = r + kpack * QuantBlk::kRow;
                const int row_end = std::min(row_s...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_thread_blk_idx`

```

            const int32_t row_thread_blk_idx = static_cast<int32_t>(thread_blk_idx / num_col_thread_blk);
            const int32_t col_thread_blk_id...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `row_thread_blk_size`

```
        constexpr auto maxf = std::numeric_limits<float>::max();
        auto row_thread_blk_size = quant_block_size * 2;
        auto num_row_thread_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `rows`

```

template <int Row_,   ///< rows of a matrix
          int Column_ ///< columns of a matrix
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `runtime_error`

```
        MLAS_UNREFERENCED_PARAMETER(thread_pool);
        throw std::runtime_error("BlockwiseQDQQuantizer::BlockwiseQDQQuantizer is not implemented");...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## S

### `SIMD`

```
            for (int32_t j = 0, input_idx_t = input_idx; j < row_size; ++j, input_idx_t += columns) {
                // TODO(fajin): use SIMD
       ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Same`

```
     *                          [rows * ceil(columns / quant_block_size)]
     * @param zero_points       the zero points of quantized blocks, packed....
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `ScaleT`

```
 *        for quantization
 * @tparam ScaleT   type of scale, usually floating point of various bits
 * @tparam qbits  number of int bits used for zer...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Scales`

```
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated. Bas...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `SetElem`

```

    static MLAS_FORCEINLINE uint8_t SetElem(uint8_t val, int32_t idx, uint8_t dst) {
        auto shift = idx << 2;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Shape2D`

```
          >
struct Shape2D {
    static int const kRow = Row_;             ///< rows of a matrix
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Since`

```
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor and dst t...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `same`

```
     * @param[out] scale         pointer to the scales, column major: [columns/QuantBlk::kColumn, rows/QuantBlk::kRow]
     * @param[out] zero_points ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `satisfy`

```
     * @param rows              number of rows in the source matrix
     * @param columns           number of columns in the source matrix, must satis...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale`

```

            const float scale = max / (-8);
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale0`

```

                    const float scale0 = static_cast<float>(scales[meta_col * row_blks + meta_row]);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale0_tt`

```

            Tin scale0_tt, scale1_tt;
            uint8_t v0_tt, v1_tt;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale1`

```
                    if (i + 1 < r_end) {
                        float reciprocal_scale1 = reciprocal_scale;
                        if constexpr (Qua...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale1_tt`

```

            Tin scale0_tt, scale1_tt;
            uint8_t v0_tt, v1_tt;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale_buffer_idx`

```
                auto input_buffer_idx = input_idx;
                auto scale_buffer_idx = scale_idx;
                for (int32_t buffer_idx = 0; buf...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale_buffer_idx_end`

```
                    // calculate scale and zero point
                    auto scale_buffer_idx_end = scale_buffer_idx + buffer_col_size;
            ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale_f`

```

    float scale_f = (max - min) / zp_max;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale_idx`

```
            const int32_t col_size = std::min(buffer_size, columns - col_idx);
            // input_idx, scale_idx, col_size are aligned to 2
        ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scale_num_elements`

```
    static MLAS_FORCEINLINE void
    quantizedBufferSizes(int rows, int columns, size_t &data_bytes, size_t &scale_num_elements, size_t *zero_point_by...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scalef`

```

                float scalef0 = static_cast<float>(scale0_tt);
                reciprocal_scale_t[i] = scalef0 ? 1.0f / scalef0 : 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scalef0`

```

                float scalef0 = static_cast<float>(scale0_tt);
                reciprocal_scale_t[i] = scalef0 ? 1.0f / scalef0 : 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scalef1`

```

                float scalef1 = static_cast<float>(scale1_tt);
                reciprocal_scale_t[i + 1] = scalef1 ? 1.0f / scalef1 : 0.0f;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scales`

```
     * @param[out] dst           pointer to the quantized weights, column major: [columns, rows]
     * @param[out] scale         pointer to the scale...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `scan`

```

                // scan a single block to extract range [min, max]
                float min = std::numeric_limits<float>::max();
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `separate`

```
 * The quantization format that pack data and quantization
 * parameters into separate buffers.
 */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `set`

```
/**
 * @brief Rectify min/max from a set of weights, and convert to scale and zero point
 *        for quantization
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `shape`

```
    /**
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transpos...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `shift`

```
    static MLAS_FORCEINLINE uint8_t SetElem(uint8_t val, int32_t idx, uint8_t dst) {
        auto shift = idx << 2;
        return ((val & 0xF) << shi...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `sign`

```
     * @brief Transpose quantized tensors, which has been column-wise quantized, for use in MatMulNbits.
     *        Since both src tensor and dst t...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `single`

```
 * @tparam qbits          number of bits in each quantized element
 * @tparam Columnwise     true:  elements in a block come from one single column
 *...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `size`

```
template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `size_t`

```
template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
    const size_t KBlocks = MlasDivRoundup(K, T::BlkLen);
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `small`

```
struct BitsTraits {
    static_assert(qbits <= 8, "Only BitsTraits are for small number of bits!");

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `source`

```
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quan...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `specific`

```

            // !! 4b specific code as we need to pack 2 4b numbers into one byte
            if (zero_points != nullptr) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src`

```
    for (size_t n = 0; n < N; n++) {
        const float *src = FpData; // starting from top of the column

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src0`

```
    // If src is row major, then dst is column major. Transpose:
    //  | src0: low 4 bit | src0: high 4 bit |
    //  | src1: low 4 bit | src1: high...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src0_t`

```
        MlasTryBatchParallel(thread_pool, static_cast<ptrdiff_t>(num_thread_blk), [&](ptrdiff_t thread_blk_idx) {
            uint8_t src0_t, src1_t;
...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src1`

```
    //  | src0: low 4 bit | src0: high 4 bit |
    //  | src1: low 4 bit | src1: high 4 bit |
    //  -->
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src1_t`

```
        MlasTryBatchParallel(thread_pool, static_cast<ptrdiff_t>(num_thread_blk), [&](ptrdiff_t thread_blk_idx) {
            uint8_t src0_t, src1_t;
...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_col_idx`

```
            auto src_row_end_idx = std::min(src_row_idx + quant_block_size, rows);
            auto src_col_idx = col_thread_blk_idx;
            auto...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_end_idx`

```
            auto src_idx = src_row_idx * packed_col_size + src_col_idx;
            auto src_end_idx = src_row_end_idx * packed_col_size + src_col_idx...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_idx`

```
            auto src_col_idx = col_thread_blk_idx;
            auto src_idx = src_row_idx * packed_col_size + src_col_idx;
            auto src_end_id...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_row_end_idx`

```
            auto src_row_idx = row_thread_blk_idx * quant_block_size;
            auto src_row_end_idx = std::min(src_row_idx + quant_block_size, rows...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_row_idx`

```

            auto src_row_idx = row_thread_blk_idx * quant_block_size;
            auto src_row_end_idx = std::min(src_row_idx + quant_block_size, row...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_scales`

```
     *                          In uint8_t, size of [ceil(rows * columns * qbits / 8)].
     * @param src_scales        [ceil(rows / quant_block_size)...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_weights`

```
     *        during the unpacking/packing in transpose.
     * @param src_weights       The quantized weights, row major: [rows, columns] in qbits ty...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `src_zero_points`

```
     * @param src_scales        [ceil(rows / quant_block_size), columns]
     * @param src_zero_points   [ceil(rows / quant_block_size), columns] in q...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `starting`

```
    for (size_t n = 0; n < N; n++) {
        const float *src = FpData; // starting from top of the column

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `static`

```
struct Shape2D {
    static int const kRow = Row_;             ///< rows of a matrix
    static int const kColumn = Column_;       ///< columns of a m...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `static_assert`

```
struct BitsTraits {
    static_assert(qbits <= 8, "Only BitsTraits are for small number of bits!");

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `static_cast`

```
    static constexpr int kMid = 1 << (qbits - 1);
    static constexpr float kMaxFp = static_cast<float>(kMax);

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `std`

```
        for (size_t k = 0; k < K; k += T::BlkLen) {
            size_t klen = std::min(size_t(T::BlkLen), K - k);
            float amax = 0.0f; // ab...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `store`

```

        // quantized matrix is stored in column major, packed by column
        q_rows = (meta_rows * QuantBlk::kRow * qbits + 7) / 8;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `stored`

```

        // quantized matrix is stored in column major, packed by column
        q_rows = (meta_rows * QuantBlk::kRow * qbits + 7) / 8;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `storing`

```
    // To support other qbits, need to add bit packing code for
    // storing to dst and zero points
    static_assert(qbits == 4, "Only 4b block qua...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `stride`

```
     * @param columns
     * @param leadingDimension   stride of the source matrix, i.e. distance from one row to the next
     */
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `struct`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `structures`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `sub`

```
                // !! 4b specific code
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `support`

```
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 : 0;
    static_assert(kPackSize != 0, "Packing to whole b...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `supported`

```
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 : 0;
    static_assert(kPackSize != 0, "Packing to whole b...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `switch`

```

    switch (QType) {
        case BlkQ4Sym:
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## T

### `T`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `TODO`

```
            for (int32_t j = 0, input_idx_t = input_idx; j < row_size; ++j, input_idx_t += columns) {
                // TODO(fajin): use SIMD
       ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `The`

```
/***************************************************************
 * The quantization format that pack data and quantization
 * parameters into separat...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `This`

```

    This module contains the data structures and implementations
    for blocked int4 quantization and dequantization.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Thread`

```
    using QuantBlk = std::conditional_t<Columnwise, Shape2D<block_size, 1>, Shape2D<1, block_size>>;
    using ThreadBlk = Shape2D<QuantBlk::kRow * Bi...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `ThreadBlk`

```
    using QuantBlk = std::conditional_t<Columnwise, Shape2D<block_size, 1>, Shape2D<1, block_size>>;
    using ThreadBlk = Shape2D<QuantBlk::kRow * Bi...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Tin`

```
 *        as the input tensor.
 * @tparam Tin    source data type, e.g. fp32/fp16
 * @tparam qbits  number of bits in each quantized element
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `Transpose`

```
     */
    static void quantizeAndTranspose(uint8_t *dst,
                                     ElementT *scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `TransposeColumnWiseQuantized`

```
     */
    static void TransposeColumnWiseQuantized(const uint8_t *src_weights,
                                             const Tin *src_scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `TransposeColumnWiseQuantizedPackAligned`

```
        } else {
            TransposeColumnWiseQuantizedPackAligned(src_weights,
                                                    src_scales,
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `TransposeColumnWiseQuantizedPackUnaligned`

```
        if (columns & 1) {
            TransposeColumnWiseQuantizedPackUnaligned(src_weights,
                                                      sr...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `tailing`

```
                    }
                    // tailing unaligned elements
                    if (scale_buffer_idx < scale_buffer_idx_end) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `template`

```

template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `tensor`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `tensors`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `terms`

```
 *        in memory are packed together, which means the packing is along the row. Quantized data
 *        are stored in row major, so the output ten...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `that`

```
/***************************************************************
 * The quantization format that pack data and quantization
 * parameters into separat...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `then`

```

    // If src is row major, then dst is column major. Transpose:
    //  | src0: low 4 bit | src0: high 4 bit |
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `this`

```

            // Move to next block of values in this column
            dst_ptr += T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `thrd_col_blks`

```
        const auto thrd_row_blks = (rows + ThreadBlk::kRow - 1) / ThreadBlk::kRow;
        const auto thrd_col_blks = (columns + ThreadBlk::kColumn - ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `thrd_row_blks`

```
        // Thread partitioning
        const auto thrd_row_blks = (rows + ThreadBlk::kRow - 1) / ThreadBlk::kRow;
        const auto thrd_col_blks = (...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `thread`

```
                                     int32_t leadingDimension,
                                     MLAS_THREADPOOL *thread_pool) {
        // Thread ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `thread_blk_idx`

```

        MlasTryBatchParallel(thread_pool, static_cast<ptrdiff_t>(num_thread_blk), [&](ptrdiff_t thread_blk_idx) {
            // !!warning!!: bufferi...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `thread_blk_size`

```
        }
        // Thread block is [quant_block_size, thread_blk_size]. thread_blk_size % 2 == 0.
        constexpr int32_t thread_blk_size = 128;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `thread_pool`

```
                                     int32_t leadingDimension,
                                     MLAS_THREADPOOL *thread_pool) {
        // Thread ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `threads`

```
                                                MLAS_THREADPOOL *thread_pool) {
        // Thread block is [quant_block_size * 2, columns], so the pac...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `throw`

```
        MLAS_UNREFERENCED_PARAMETER(thread_pool);
        throw std::runtime_error("BlockwiseQDQQuantizer::BlockwiseQDQQuantizer is not implemented");...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `together`

```
 * @tparam ElementT       source data type, e.g. fp32/fp16
 * @tparam block_size     number of elemenets quantized together
 * @tparam qbits          ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `top`

```
    for (size_t n = 0; n < N; n++) {
        const float *src = FpData; // starting from top of the column

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `total`

```
    static int const kColumn = Column_;       ///< columns of a matrix
    static int const kCount = Row_ * Column_; ///< total number of elements in ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `total_thrd_blks`

```
        const auto thrd_col_blks = (columns + ThreadBlk::kColumn - 1) / ThreadBlk::kColumn;
        const auto total_thrd_blks = thrd_row_blks * thrd_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `tparam`

```
 *        for quantization
 * @tparam ScaleT   type of scale, usually floating point of various bits
 * @tparam qbits  number of int bits used for zer...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `transpose`

```
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transposed)
    ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `transposed`

```
     * @brief Quantized a Matrix shape [rows, columns], resulting quantized
     *        and packed data are stored in column major (transposed)
    ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `true`

```
 * @tparam qbits          number of bits in each quantized element
 * @tparam Columnwise     true:  elements in a block come from one single column
 *...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `type`

```

template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `typename`

```

template <typename T>
constexpr size_t BlkQ4BufSize(size_t N, size_t K) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## U

### `uint8_t`

```
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_ptr = reinterpret_cast...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `unailgned`

```
                    int32_t col_idx = 0;
                    // leading unailgned zero points
                    if (scale_buffer_idx & 1) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `unaligned`

```
                    }
                    // tailing unaligned elements
                    if (scale_buffer_idx < scale_buffer_idx_end) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `unpacking`

```
                // the whole loop is 4b specific due to sub 8 bit packing
                // and unpacking. We can potentially make this qbits generic...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `updated`

```
        if (zero_point_bytes) {
            // this works for qbits == 4 but may need to be updated for other qbits values
            *zero_point_byt...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `use`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `used`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `using`

```

    using QuantBlk = std::conditional_t<Columnwise, Shape2D<block_size, 1>, Shape2D<1, block_size>>;
    using ThreadBlk = Shape2D<QuantBlk::kRow * B...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `usually`

```
 *        for quantization
 * @tparam ScaleT   type of scale, usually floating point of various bits
 * @tparam qbits  number of int bits used for zer...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## V

### `v0_tt`

```
            Tin scale0_tt, scale1_tt;
            uint8_t v0_tt, v1_tt;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `v1_tt`

```
            Tin scale0_tt, scale1_tt;
            uint8_t v0_tt, v1_tt;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `val`

```

            // Move to next block of values in this column
            dst_ptr += T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `value`

```

            // Move to next block of values in this column
            dst_ptr += T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `values`

```

            // Move to next block of values in this column
            dst_ptr += T::BlobSize;
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `various`

```
 *        for quantization
 * @tparam ScaleT   type of scale, usually floating point of various bits
 * @tparam qbits  number of int bits used for zer...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `vi0`

```
                    const float v0 = l < kklen ? src[ldb * (kk + l)] * reciprocal_scale : 0;
                    const uint8_t vi0 = (uint8_t)std::min...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `vi1`

```
                    const float v1 = (l1 < kklen) ? src[ldb * (kk + l1)] * reciprocal_scale : 0;
                    const uint8_t vi1 = (uint8_t)std:...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `vmax_t`

```
            float vmin_t[buffer_size];
            float vmax_t[buffer_size];

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `vmin_t`

```
            uint8_t zp_t[buffer_size];
            float vmin_t[buffer_size];
            float vmax_t[buffer_size];
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `void`

```
template <typename T>
MLAS_FORCEINLINE void MlasQ4GemmPackBImpl(void *PackedBuf, const float *FpData, size_t N, size_t K, size_t ldb) {
    auto *dst_...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## W

### `warning`

```
        MlasTryBatchParallel(thread_pool, static_cast<ptrdiff_t>(num_thread_blk), [&](ptrdiff_t thread_blk_idx) {
            // !!warning!!: bufferin...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `weight`

```

    Int4 block quantization is used to compress weight tensors of large
    language models.
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `weights`

```
/**
 * @brief Rectify min/max from a set of weights, and convert to scale and zero point
 *        for quantization
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `which`

```
 *        or row. Scales and zeros are calculated. Based on qbits, consecutive quantized elements
 *        in memory are packed together, which means...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `whole`

```

    // number of qbit elements to pack into whole bytes
    static constexpr int kPackSize = (qbits == 8) ? 1 : (qbits == 4) ? 2 : (qbits == 2) ? 4 :...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `wise`

```
/**
 * @brief Blockwise quantization methods
 * @tparam ElementT       source data type, e.g. fp32/fp16
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `with`

```
     * @param src               the source matrix, row major: [rows * columns]
     * @param scales            the scales of quantized blocks, row maj...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `works`

```
        if (zero_point_bytes) {
            // this works for qbits == 4 but may need to be updated for other qbits values
            *zero_point_byt...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `wraping`

```
                // and unpacking. We can potentially make this qbits generic
                // by wraping the packing/unpacking code like cutlass::Ar...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `write`

```
                                   MLAS_THREADPOOL *thread_pool) {
        // Must avoid multiple thread write to a single byte, which means the start...
```

[↑ Back to docs](q4_dq_cpp_docs.md)


## Z

### `zero`

```
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
            float zero_point_fp = min;
            if (scale != 0.0f) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zero_point`

```
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
            float zero_point_fp = min;
            if (scale != 0.0f) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zero_point_bytes`

```
    static MLAS_FORCEINLINE void
    quantizedBufferSizes(int rows, int columns, size_t &data_bytes, size_t &scale_num_elements, size_t *zero_point_by...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zero_point_fp`

```
            const float reciprocal_scale = scale ? 1.0f / scale : 0.0f;
            float zero_point_fp = min;
            if (scale != 0.0f) {
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zero_points`

```
     * @param[out] scale         pointer to the scales, column major: [columns/QuantBlk::kColumn, rows/QuantBlk::kRow]
     * @param[out] zero_points ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zeros`

```
 * @brief Blockwise quantization methods for QDQ format. Input tensor is quantized along column
 *        or row. Scales and zeros are calculated. Bas...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp0`

```
                    const int zp_pair = (zero_points == nullptr) ? 0x88 : zero_points[meta_col * ((row_blks + 1) / 2) + meta_row / 2];
               ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp1`

```
                    const int8_t zp = zp_bytes[meta_r & 1];
                    const int8_t zp1 = zp_bytes[((i + 1) / QuantBlk::kRow) & 1];

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp_bytes`

```
        MlasTryBatchParallel(thread_pool, total_thrd_blks, [&](ptrdiff_t block_idx) {
            uint8_t zp_bytes[BitsTraits<qbits>::kPackSize];
    ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp_max`

```
MLAS_FORCEINLINE void range2scalezp(float min, float max, ScaleT &scale, uint8_t &zp) {
    constexpr int zp_max = BitsTraits<qbits>::kMax;
    conste...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp_max_fp`

```
    constexpr int zp_max = BitsTraits<qbits>::kMax;
    constexpr float zp_max_fp = BitsTraits<qbits>::kMaxFp;

```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp_pair`

```

                    const int zp_pair = (zero_points == nullptr) ? 0x88 : zero_points[meta_col * ((row_blks + 1) / 2) + meta_row / 2];
              ...
```

[↑ Back to docs](q4_dq_cpp_docs.md)

### `zp_t`

```
            float reciprocal_scale_t[buffer_size];
            uint8_t zp_t[buffer_size];
            float vmin_t[buffer_size];
```

[↑ Back to docs](q4_dq_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
