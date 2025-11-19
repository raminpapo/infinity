# Keywords Index: simdgroupsimple.h

**Source:** `third_party/fastpfor/headers/simdgroupsimple.h`
**Total Keywords:** 493

---


## A

### `ACM`

```
 * A general simd-based approach to accelerating compression algorithms.
 * ACM Trans. Inf. Syst., 33(3), 2015.
 * http://arxiv.org/abs/1502.01916
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `abs`

```
 * ACM Trans. Inf. Syst., 33(3), 2015.
 * http://arxiv.org/abs/1502.01916
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `accelerating`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `accordingly`

```
            // Iterate over the selectors obtained from the pattern selection algorithm
            // and compress the blocks accordingly. The last b...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `actual`

```
 * we reserve the worst-case number of bytes for the selectors area. This has
 * no impact on the amount of data that actually needs to be written dur...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `actually`

```
 * we reserve the worst-case number of bytes for the selectors area. This has
 * no impact on the amount of data that actually needs to be written dur...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `added`

```
 * be argued that the unused gap should not be counted (but it needs to be
 * added to nvalue). A second boolean template parameter, pessimisticGap, l...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `after`

```
 * size of the selectors area before it starts writing to the data area. So it
 * can start the data area directly after the selectors area. However, ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `algorithm`

```
/**
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `algorithms`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `alignment`

```
         * Utility function to calculate the number of padding bytes needed after the
         * selectors area in order to guarantee the 16-byte alig...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `all`

```
 * algorithm. Our experiments suggest that the variant with the ring buffer is
 * faster than the original algorithm for small bit widths.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `allowing`

```
            // Since we have to produce exactly one compressed vector anyway, we can
            // use the highest bit width allowing us to pack all ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `also`

```
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimizations mentioned in the p...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `always`

```
            // Iterate over the selectors obtained from the pattern selection algorithm
            // and compress the blocks accordingly. The last b...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `amount`

```
 * we reserve the worst-case number of bytes for the selectors area. This has
 * no impact on the amount of data that actually needs to be written dur...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `analyses`

```
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses).
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `and`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `any`

```
 *          (except for a small SIMD-padding). The reported compression rates
 *          will be correct. For the original variant, this does not cau...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `anyway`

```
                                                __m128i *&out) {
            // Since we have to produce exactly one compressed vector anyway, we can
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `approach`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `appropriate`

```
 * - One specialized (un)packing routine for each selector, whereby the
 *   appropriate routine is selected by a switch-case-statement.
 * However, o...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `are`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `area`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `areas`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `argued`

```
 * obtained with this approach might be considered misleading, since it could
 * be argued that the unused gap should not be counted (but it needs to ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `array`

```
 * The second variant is based on the original description, but uses a ring
 * buffer instead of an array for the (pseudo) quad max values to reduce t...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `arxiv`

```
 * ACM Trans. Inf. Syst., 33(3), 2015.
 * http://arxiv.org/abs/1502.01916
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `assume`

```
 * ===================
 * Finally, this implementation assumes that the number of 32-bit integers to
 * be compressed is a multiple of four, so it sho...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `assumes`

```
 * ===================
 * Finally, this implementation assumes that the number of 32-bit integers to
 * be compressed is a multiple of four, so it sho...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `assumptions`

```
 *
 * Further assumptions
 * ===================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## B

### `BlockSize`

```
        // which are multiples of four.
        static const uint32_t BlockSize = 4;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Both`

```
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments su...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `based`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `before`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `behind`

```
 *          overhead. For the variant with the ring buffer, this requires to
 *          copy the whole data area directly behind the selectors area, ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `benefit`

```
                    // Refilling the ring buffer only here (and once before the loop) does
                    // not seem to yield any benefit.
     ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `between`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `bit`

```
 * instance, we directly look up the mask used in the pattern selection
 * algorithm instead of calculating it from a looked up bit width.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `bits`

```
 *         worst case (each input quad contains at least one value of more than
 *         16 bits). This causes no run time overhead, neither for the...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `block`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `blocks`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `bool`

```
 * be argued that the unused gap should not be counted (but it needs to be
 * added to nvalue). A second boolean template parameter, pessimisticGap, l...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `boolean`

```
 * be argued that the unused gap should not be counted (but it needs to be
 * added to nvalue). A second boolean template parameter, pessimisticGap, l...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `break`

```
                    res = unrolledPacking_32_1(in);
                    break;
                case 16: // b = 2
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `buffer`

```
 *
 * The variant using a quad max ring buffer
 * ========================================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `but`

```
 * ========================================
 * The second variant is based on the original description, but uses a ring
 * buffer instead of an array ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `byte`

```
 * from overlapping, we need to leave a "pessimistic gap" between them, i.e.,
 * we reserve the worst-case number of bytes for the selectors area. Thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `bytes`

```
 * from overlapping, we need to leave a "pessimistic gap" between them, i.e.,
 * we reserve the worst-case number of bytes for the selectors area. Thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## C

### `CompositeCodec`

```
 * be compressed is a multiple of four, so it should be used with
 * CompositeCodec.
 */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Compress`

```
 *
 * Compressed data format
 * ======================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Compressed`

```
 *
 * Compressed data format
 * ======================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Compresses`

```
        /**
         * Compresses n quads, i.e. 4x n integers. Thereby, n must correspond to one
         * of the ten compression modes presented in ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Conference`

```
 * compression algorithms: An experimental survey (experiments and analyses).
 * In Proceedings of the 20th International Conference on Extending Data...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `calculate`

```
        /**
         * Utility function to calculate the number of padding bytes needed after the
         * selectors area in order to guarantee the ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `calculating`

```
 * instance, we directly look up the mask used in the pattern selection
 * algorithm instead of calculating it from a looked up bit width.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `calculation`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `called`

```
         * last input block, if that last block is not "full". Note that this
         * function is called at most once per array to compress. Hence,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `can`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `case`

```
 * - One specialized (un)packing routine for each selector, whereby the
 *   appropriate routine is selected by a switch-case-statement.
 * However, o...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `cause`

```
 *          (except for a small SIMD-padding). The reported compression rates
 *          will be correct. For the original variant, this does not cau...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `causes`

```
 *         worst case (each input quad contains at least one value of more than
 *         16 bits). This causes no run time overhead, neither for the...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `certain`

```
        /**
         * The following ten functions pack a certain amount of uncompressed data.
         * The function unrolledPacking_#n_#b packs #n ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `checkifdivisibleby`

```
                         size_t &nvalue) {
            checkifdivisibleby(len, BlockSize);

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `choose`

```
                                                  __m128i *&out) {
            // We choose the bit width consistent with comprIncompleteBlock().
    ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `class`

```
    template<bool useRingBuf, bool pessimisticGap>
    class SIMDGroupSimple : public IntegerCODEC {
    public:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `clear`

```
            while (pad8 < (uint8_t *) outDataArea128)
                *pad8++ = 0; // clear padding bytes

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `closely`

```
 * ====================
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimiza...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "util.h"
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `compress`

```
/**
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `compressed`

```
 * ======================
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `compresses`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `compression`

```
/**
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `conf`

```
 * Technology, EDBT 2017.
 * http://openproceedings.org/2017/conf/edbt/paper-146.pdf
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `consider`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `considered`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `consistent`

```
                                                  __m128i *&out) {
            // We choose the bit width consistent with comprIncompleteBlock().
    ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `consists`

```
 * ======================
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `const`

```
        // which are multiples of four.
        static const uint32_t BlockSize = 4;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `contains`

```
 *         compression rates will be misleading, unless we really have the
 *         worst case (each input quad contains at least one value of more ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `copy`

```
 *          overhead. For the variant with the ring buffer, this requires to
 *          copy the whole data area directly behind the selectors area, ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `copying`

```
            // packed with 32 bits each, which is the worst case). If specified so, we
            // remove this gap by copying the data area directl...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `correct`

```
 *          (except for a small SIMD-padding). The reported compression rates
 *          will be correct. For the original variant, this does not cau...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `correspond`

```
        /**
         * Compresses n quads, i.e. 4x n integers. Thereby, n must correspond to one
         * of the ten compression modes presented in ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `could`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `counted`

```
 * obtained with this approach might be considered misleading, since it could
 * be argued that the unused gap should not be counted (but it needs to ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `crucial`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `current`

```
            uint32_t quadMaxRb[rbMaxSize];
            // The current position and number of valid elements in the ring buffer.
            size_t rbP...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## D

### `Damme`

```
 *
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Database`

```
 * compression algorithms: An experimental survey (experiments and analyses).
 * In Proceedings of the 20th International Conference on Extending Data...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Decompresses`

```
        /**
         * Decompresses n quads, i.e. 4x n integers. Thereby, n must correspond to
         * one of the ten compression modes presented i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Depending`

```

            // Depending on whether we want to leave the "pessimistic gap" between the
            // selectors area and the data area, we either res...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Determine`

```

                // Step 2: Determine the next selector.
                pos = 0;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `damme`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `data`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `decide`

```
 * added to nvalue). A second boolean template parameter, pessimisticGap, lets
 * you decide how to handle this issue:
 * - false: There will be no ga...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `decompress`

```
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments su...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `decompression`

```
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments su...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `default`

```
                  case 255: return _mm_slli_epi32(comprBlock, 255);
                  default: return _mm_srli_epi32(comprBlock, 255);
              }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `define`

```
#ifndef SIMDGROUPSIMPLE_H_
#define SIMDGROUPSIMPLE_H_

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `defined`

```

#if (defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))) || (defined(_MSC_VER) && (defined(_M_IX86) || defined(_M_AMD64)))

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `delete`

```

            delete[] quadMaxArray;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `described`

```
 * ====================
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimiza...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `description`

```
 * ========================================
 * The second variant is based on the original description, but uses a ring
 * buffer instead of an array ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `details`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `determine`

```
 *
 * The template parameter useRingBuf determines which variant is used:
 * - false: original variant
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `determined`

```
            // worst case. In this implementation we immediately compress a block when
            // we have determined the selector. Hence, we do no...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `determines`

```
 *
 * The template parameter useRingBuf determines which variant is used:
 * - false: original variant
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `differs`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `directly`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `div_roundup`

```
            // Rounding the number of bytes to full 32-bit integers.
            nvalue = div_roundup(nbytes, sizeof(uint32_t));
        }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `does`

```
 * variant using the ring buffer compresses a block immediately when it
 * determines the selector. Thus, it does not know the size of the selectors
 ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `dresden`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `due`

```
            // start of the output. Note that the actual number of written bytes might
            // be slightly lower due to the inserted padding. H...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `during`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## E

### `EDBT`

```
 * In Proceedings of the 20th International Conference on Extending Database
 * Technology, EDBT 2017.
 * http://openproceedings.org/2017/conf/edbt/pa...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Extending`

```
 * compression algorithms: An experimental survey (experiments and analyses).
 * In Proceedings of the 20th International Conference on Extending Data...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Extracts`

```
        /**
         * Extracts the pos-th 4-bit selector from the selectors area, which starts
         * at inSelArea8. Note that, as described in t...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `each`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `edbt`

```
 * Technology, EDBT 2017.
 * http://openproceedings.org/2017/conf/edbt/paper-146.pdf
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `effect`

```
            // worst-case number of bytes for the selectors area. Note that this has no
            // effect on the amount of data that we actually h...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `efficiency`

```
         * function is called at most once per array to compress. Hence, top
         * efficiency is not that crucial here.
         */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `either`

```
 *         worst case (each input quad contains at least one value of more than
 *         16 bits). This causes no run time overhead, neither for the...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `elements`

```
            uint32_t quadMaxRb[rbMaxSize];
            // The current position and number of valid elements in the ring buffer.
            size_t rbP...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `elif`

```

#elif (defined(__GNUC__) && (defined(__aarch64__))) || (defined(_MSC_VER) && defined(_M_ARM64))
        inline static void comprIncompleteBlock(const...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `else`

```
                    *outSelArea8 = i;
                else
                    *outSelArea8++ |= (i << 4);
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `endIn128`

```
            const __m128i *in128 = reinterpret_cast<const __m128i *>(in);
            const __m128i *const endIn128 = in128 + countIn128;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `endif`

```
          }
#endif

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `even`

```
 * determines the selector. Thus, it does not know the size of the selectors
 * area before it starts writing to the data area. To prevent the two are...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `exactly`

```
                                                __m128i *&out) {
            // Since we have to produce exactly one compressed vector anyway, we can
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `except`

```
 * - false: There will be no gap between the selectors area and the data area
 *          (except for a small SIMD-padding). The reported compression ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `experimental`

```
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses).
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `experiments`

```
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses).
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `extract`

```
         */
        inline static uint8_t extractSel(const uint8_t *const &inSelArea8,
                                         const size_t &pos) {
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Finally`

```
 * ===================
 * Finally, this implementation assumes that the number of 32-bit integers to
 * be compressed is a multiple of four, so it sho...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `For`

```

namespace FastPForLib {

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Further`

```
 *
 * Further assumptions
 * ===================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `false`

```
 * The template parameter useRingBuf determines which variant is used:
 * - false: original variant
 * - true: the variant with the ring buffer
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `far`

```
            size_t pos = 0;
            // Whether we have an even number of selectors so far.
            bool even = true;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `faster`

```
 * algorithm. Our experiments suggest that the variant with the ring buffer is
 * faster than the original algorithm for small bit widths.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `finished`

```
            if (!even)
                // The last used byte in the selectors area was touched, but not finished.
                outSelArea8++;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `first`

```
 * ====================
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimiza...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `following`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `follows`

```
 * ====================
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimiza...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `for`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `format`

```
 *
 * Compressed data format
 * ======================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `found`

```
 * size of the temporary data during the compression. More details on this can
 * be found in Section 3.2.3 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `four`

```
 * Finally, this implementation assumes that the number of 32-bit integers to
 * be compressed is a multiple of four, so it should be used with
 * Com...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `from`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `full`

```
         * This function is used to compress the n quads, i.e. 4x n integers, in the
         * last input block, if that last block is not "full". No...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `function`

```
        /**
         * Utility function to calculate the number of padding bytes needed after the
         * selectors area in order to guarantee the ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `functions`

```
        /**
         * The following ten functions pack a certain amount of uncompressed data.
         * The function unrolledPacking_#n_#b packs #n ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## G

### `Generation`

```

            // Step 1: Generation of the quad max array
            // ========================================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `GroupSimple`

```
/**
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `gap`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `general`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `generates`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `generation`

```
            // The following loop interleaves all three steps of the original
            // algorithm: (1) the generation of the pseudo quad max valu...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `group`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `groups`

```

            // The number of input quads, i.e., groups of four integers. Note that we
            // assume the number of input integers to be a mult...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `guarantee`

```
         * Utility function to calculate the number of padding bytes needed after the
         * selectors area in order to guarantee the 16-byte alig...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## H

### `Habich`

```
 *
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Hence`

```
         * last input block, if that last block is not "full". Note that this
         * function is called at most once per array to compress. Hence,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Hildebrandt`

```
 *
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `However`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `handle`

```
 * added to nvalue). A second boolean template parameter, pessimisticGap, lets
 * you decide how to handle this issue:
 * - false: There will be no ga...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `happen`

```
                } else
                    // This can only happen for the last block/selector
                    comprIncompleteBlock(rbSize, in128,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `has`

```
 * from overlapping, we need to leave a "pessimistic gap" between them, i.e.,
 * we reserve the worst-case number of bytes for the selectors area. Thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `have`

```
 * - true: There will be a pessimistic gap between the two areas. The reported
 *         compression rates will be misleading, unless we really have ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `header`

```

        // The header consists of three 32-bit integers.
        static const uint32_t countHeader32 = 3;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `here`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `highest`

```
            // Since we have to produce exactly one compressed vector anyway, we can
            // use the highest bit width allowing us to pack all ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `how`

```
 * added to nvalue). A second boolean template parameter, pessimisticGap, lets
 * you decide how to handle this issue:
 * - false: There will be no ga...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `https`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## I

### `Implemented`

```
 *
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Inf`

```
 * A general simd-based approach to accelerating compression algorithms.
 * ACM Trans. Inf. Syst., 33(3), 2015.
 * http://arxiv.org/abs/1502.01916
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `IntegerCODEC`

```
    template<bool useRingBuf, bool pessimisticGap>
    class SIMDGroupSimple : public IntegerCODEC {
    public:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `International`

```
 * compression algorithms: An experimental survey (experiments and analyses).
 * In Proceedings of the 20th International Conference on Extending Data...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Iterate`

```
            // =========================================
            // Iterate over the selectors obtained from the pattern selection algorithm
     ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `ifndef`

```

#ifndef SIMDGROUPSIMPLE_H_
#define SIMDGROUPSIMPLE_H_
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `immediately`

```
 * can start the data area directly after the selectors area. However, the
 * variant using the ring buffer compresses a block immediately when it
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `impact`

```
 * we reserve the worst-case number of bytes for the selectors area. This has
 * no impact on the amount of data that actually needs to be written dur...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `implementation`

```
/**
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `implemented`

```
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimizations mentioned in the p...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `in128`

```

            const __m128i *in128 = reinterpret_cast<const __m128i *>(in);

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `in32`

```
                for (; rbSize < rbSizeToReach; rbSize++) {
                    const uint32_t *const in32 =
                            reinterpret_ca...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `inHeader32`

```
            // The start of the header.
            const uint32_t *const inHeader32 = in;
            nvalue = inHeader32[0];
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `inSelArea8`

```
         * Extracts the pos-th 4-bit selector from the selectors area, which starts
         * at inSelArea8. Note that, as described in the original ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `inf`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `initOutDataArea128`

```
                                                                  countSelArea8 + sizeof(uint8_t) + countPadBytes);
            const __m128i *const i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `initOutDataArea128_wGap`

```
                                                sizeof(uint8_t) + countPadBytes_wGap);
            __m128i *const initOutDataArea128_wGap = outDataAre...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `initOutSelArea8`

```
                    reinterpret_cast<uint8_t *>(outHeader32 + countHeader32);
            uint8_t *const initOutSelArea8 = outSelArea8;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `inline`

```
         */
        inline static uint8_t extractSel(const uint8_t *const &inSelArea8,
                                         const size_t &pos) {
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `input`

```
 *         compression rates will be misleading, unless we really have the
 *         worst case (each input quad contains at least one value of more ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `inserted`

```
            // start of the output. Note that the actual number of written bytes might
            // be slightly lower due to the inserted padding. H...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `instance`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `instead`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `instructions`

```
         * selectors area in order to guarantee the 16-byte alignment required for
         * SSE-store instructions in the data area.
         */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `int`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `integers`

```
 * ===================
 * Finally, this implementation assumes that the number of 32-bit integers to
 * be compressed is a multiple of four, so it sho...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `interleaves`

```

            // The following loop interleaves all three steps of the original
            // algorithm: (1) the generation of the pseudo quad max val...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `into`

```
        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
  ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `is`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `issue`

```
 * added to nvalue). A second boolean template parameter, pessimisticGap, lets
 * you decide how to handle this issue:
 * - false: There will be no ga...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## K

### `Key`

```

        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `know`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `knows`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## L

### `Lehner`

```
 *
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Lightweight`

```
 *
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Lookup`

```

        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `last`

```
         * This function is used to compress the n quads, i.e. 4x n integers, in the
         * last input block, if that last block is not "full". No...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `least`

```
 *         compression rates will be misleading, unless we really have the
 *         worst case (each input quad contains at least one value of more ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `leave`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `len`

```
        inline static void encodeArrayInternal_woRingBuf(const uint32_t *in,
                                                         const size_t len...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `lets`

```
 * be argued that the unused gap should not be counted (but it needs to be
 * added to nvalue). A second boolean template parameter, pessimisticGap, l...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `look`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `looked`

```
 * instance, we directly look up the mask used in the pattern selection
 * algorithm instead of calculating it from a looked up bit width.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `loop`

```

            // The following loop interleaves all three steps of the original
            // algorithm: (1) the generation of the pseudo quad max val...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `lower`

```
                                         const size_t &pos) {
            // We either need to extract the lower or the upper four bits of the
       ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## M

### `Maximum`

```

            // Maximum size of the quad max ring buffer. Note that to determine the
            // next selector, we need to consider at most 32 pseu...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `More`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `mask`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `max`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `maximum`

```
 *         nor for the variant using the ring buffer.
 * To sum up: For maximum performance use SIMDGroupSimple<false, false> or
 * SIMDGroupSimple<tr...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `means`

```
 *          copy the whole data area directly behind the selectors area, which
 *          means a runtime overhead.
 * - true: There will be a pessim...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `mentioned`

```
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimizations mentioned in the p...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `meta`

```

            // Write some meta data to the header.
            outHeader32[0] = len;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `might`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `min`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `minor`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `misleading`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `mm_slli_epi32_unrolled`

```
              comprBlock = _mm_or_si128(comprBlock,
                                        mm_slli_epi32_unrolled(_mm_load_si128(in++), k * b));
    ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `mm_srli_epi32_unrolled`

```
      _mm_store_si128(out++,
                      _mm_and_si128(mm_srli_epi32_unrolled(comprBlock, k * b), mask));
  }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `modes`

```
         * Compresses n quads, i.e. 4x n integers. Thereby, n must correspond to one
         * of the ten compression modes presented in the original...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `more`

```
 *         compression rates will be misleading, unless we really have the
 *         worst case (each input quad contains at least one value of more ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `most`

```
         * last input block, if that last block is not "full". Note that this
         * function is called at most once per array to compress. Hence,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `multiple`

```
 * Finally, this implementation assumes that the number of 32-bit integers to
 * be compressed is a multiple of four, so it should be used with
 * Com...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `multiples`

```
        // Tell CompositeCodec that this implementation can only handle input sizes
        // which are multiples of four.
        static const uint3...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `must`

```
        /**
         * Compresses n quads, i.e. 4x n integers. Thereby, n must correspond to one
         * of the ten compression modes presented in ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## N

### `Nie`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Note`

```
        // Lookup table. Key: a selector, value: the mask required in the pattern
        // selection algorithm. Note that unlike in the paper, we lo...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `nbytes`

```
            // significantly lower, if pessimisticGap is true.
            const size_t nbytes = countHeader32 * sizeof(uint32_t) +
                  ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `need`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `needed`

```
        /**
         * Utility function to calculate the number of padding bytes needed after the
         * selectors area in order to guarantee the ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `needs`

```
 * we reserve the worst-case number of bytes for the selectors area. This has
 * no impact on the amount of data that actually needs to be written dur...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `neither`

```
 *         worst case (each input quad contains at least one value of more than
 *         16 bits). This causes no run time overhead, neither for the...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `new`

```
            // ========================================
            uint32_t *quadMaxArray = new uint32_t[countIn128];
            for (size_t i = 0; ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `next`

```
            // Maximum size of the quad max ring buffer. Note that to determine the
            // next selector, we need to consider at most 32 pseud...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `non`

```

            // The number of quads in the last, possibly non-"full" block.
            const uint8_t countQuadsLastBlock = static_cast<uint8_t>(pos);
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `nor`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `not`

```
 * variant using the ring buffer compresses a block immediately when it
 * determines the selector. Thus, it does not know the size of the selectors
 ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `number`

```
 * from overlapping, we need to leave a "pessimistic gap" between them, i.e.,
 * we reserve the worst-case number of bytes for the selectors area. Thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `nvalue`

```
 * be argued that the unused gap should not be counted (but it needs to be
 * added to nvalue). A second boolean template parameter, pessimisticGap, l...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## O

### `One`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Our`

```
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments suggest that the variant with the ring buffer ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `obtained`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `offset`

```
        inline static size_t getCountPadBytes(const size_t &countSelArea8) {
            const size_t offset = (countHeader32 * sizeof(uint32_t) +
   ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `once`

```
         * last input block, if that last block is not "full". Note that this
         * function is called at most once per array to compress. Hence,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `one`

```
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimizations mentioned in the p...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `only`

```

        // Tell CompositeCodec that this implementation can only handle input sizes
        // which are multiples of four.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `openproceedings`

```
 * Technology, EDBT 2017.
 * http://openproceedings.org/2017/conf/edbt/paper-146.pdf
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `optimizations`

```
 * The first variant closely follows the original algorithm as described in the
 * paper. We also implemented the two optimizations mentioned in the p...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `order`

```
 * areas, whose separation is a crucial point of the algorithm: the selectors
 * area and the data area, which we store in this order. The original va...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `original`

```
 *
 * The original variant
 * ====================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `our`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `out`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `out128`

```

            __m128i *out128 = reinterpret_cast<__m128i *>(out);

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `outDataArea128_woGap`

```
                actualPaddingBytes = countPadBytes_woGap;
                __m128i *const outDataArea128_woGap =
                        reinterpret_ca...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `outHeader32`

```
            // The start of the header.
            uint32_t *const outHeader32 = out;
            // The start of the selectors area.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `output`

```

            // The position of the last byte written to the output relative to the
            // start of the output. Note that the actual number of...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `over`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `overhead`

```
 *          will be correct. For the original variant, this does not cause any
 *          overhead. For the variant with the ring buffer, this requir...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `overlap`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `overlapping`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## P

### `Packing`

```
         * The following ten functions pack a certain amount of uncompressed data.
         * The function unrolledPacking_#n_#b packs #n quads, i.e.,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Patrick`

```
 *
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Pattern`

```

            // Step 2: Pattern selection algorithm
            // ===================================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Proceedings`

```
 * compression algorithms: An experimental survey (experiments and analyses).
 * In Proceedings of the 20th International Conference on Extending Data...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pack`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `packed`

```

        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `packing`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `packs`

```
         * The following ten functions pack a certain amount of uncompressed data.
         * The function unrolledPacking_#n_#b packs #n quads, i.e.,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pad8`

```
            const __m128i *const initOutDataArea128 = outDataArea128;
            uint8_t *pad8 = (uint8_t *) outDataArea128 - countPadBytes;
        ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `padding`

```
 * - false: There will be no gap between the selectors area and the data area
 *          (except for a small SIMD-padding). The reported compression ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `paper`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `parameter`

```
 *
 * The template parameter useRingBuf determines which variant is used:
 * - false: original variant
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `part`

```
 *
 * We provide two variants of the compression part of the algorithm.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `patrick`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pattern`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pdf`

```
 * Technology, EDBT 2017.
 * http://openproceedings.org/2017/conf/edbt/paper-146.pdf
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `per`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `performance`

```
 *         nor for the variant using the ring buffer.
 * To sum up: For maximum performance use SIMDGroupSimple<false, false> or
 * SIMDGroupSimple<tr...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pessimistic`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `point`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `points`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pos`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `position`

```

            // The position of the last byte written to the output relative to the
            // start of the output. Note that the actual number of...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `possibly`

```

            // The number of quads in the last, possibly non-"full" block.
            const uint8_t countQuadsLastBlock = static_cast<uint8_t>(pos);
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `presented`

```
         * Compresses n quads, i.e. 4x n integers. Thereby, n must correspond to one
         * of the ten compression modes presented in the original...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `prevent`

```
 * determines the selector. Thus, it does not know the size of the selectors
 * area before it starts writing to the data area. To prevent the two are...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `produce`

```
 * To sum up: For maximum performance use SIMDGroupSimple<false, false> or
 * SIMDGroupSimple<true, true>; to verify that the two variants really prod...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `proposed`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `provide`

```
 *
 * We provide two variants of the compression part of the algorithm.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `pseudo`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `public`

```
    template<bool useRingBuf, bool pessimisticGap>
    class SIMDGroupSimple : public IntegerCODEC {
    public:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## Q

### `quad`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `quads`

```

        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## R

### `Refill`

```
            while (in128 < endIn128) {
                // Step 1: Refill the quad max ring buffer.
                const size_t countRemainingIn128 = ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Refilling`

```
                    rbSize -= n;
                    // Refilling the ring buffer only here (and once before the loop) does
                    // not...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Rounding`

```
                                  (outDataArea128 - initOutDataArea128) * sizeof(__m128i);
            // Rounding the number of bytes to full 32-bit ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `rates`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `read`

```
 * no impact on the amount of data that actually needs to be written during the
 * compression or read during the decompression. However, the compress...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `really`

```
 * - true: There will be a pessimistic gap between the two areas. The reported
 *         compression rates will be misleading, unless we really have ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `reduce`

```
 * The second variant is based on the original description, but uses a ring
 * buffer instead of an array for the (pseudo) quad max values to reduce t...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `reinterpret_cast`

```
            uint8_t *outSelArea8 =
                    reinterpret_cast<uint8_t *>(outHeader32 + countHeader32);
            uint8_t *const initOutSel...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `relative`

```

            // The position of the last byte written to the output relative to the
            // start of the output. Note that the actual number of...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `remove`

```
            // packed with 32 bits each, which is the worst case). If specified so, we
            // remove this gap by copying the data area directl...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `reported`

```
 * - false: There will be no gap between the selectors area and the data area
 *          (except for a small SIMD-padding). The reported compression ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `required`

```
        static const uint8_t tableNum[];
        // Lookup table. Key: a selector, value: the mask required in the pattern
        // selection algori...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `requires`

```
 *          will be correct. For the original variant, this does not cause any
 *          overhead. For the variant with the ring buffer, this requir...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `res`

```
/**
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `reserve`

```
 * from overlapping, we need to leave a "pessimistic gap" between them, i.e.,
 * we reserve the worst-case number of bytes for the selectors area. Thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `reserved`

```
            const int countSels = inHeader32[1];
            // The number of bytes reserved for the selectors area. This contains the
            // ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `respective`

```
            // We either need to extract the lower or the upper four bits of the
            // respective selector byte.
            return (pos & 1)
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `return`

```
            // respective selector byte.
            return (pos & 1)
                   ? ((inSelArea8[pos >> 1]) >> 4)
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `ring`

```
 *
 * The variant using a quad max ring buffer
 * ========================================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `routine`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `routines`

```
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments su...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `run`

```
 *          copy the whole data area directly behind the selectors area, which
 *          means a runtime overhead.
 * - true: There will be a pessim...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `runtime`

```
 *          copy the whole data area directly behind the selectors area, which
 *          means a runtime overhead.
 * - true: There will be a pessim...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## S

### `SIMD`

```

#ifndef SIMDGROUPSIMPLE_H_
#define SIMDGROUPSIMPLE_H_
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `SIMDGROUPSIMPLE_H_`

```

#ifndef SIMDGROUPSIMPLE_H_
#define SIMDGROUPSIMPLE_H_
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `SIMDGroupSimple`

```
 *         nor for the variant using the ring buffer.
 * To sum up: For maximum performance use SIMDGroupSimple<false, false> or
 * SIMDGroupSimple<tr...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `SIMDGroupSimple_RingBuf`

```
        virtual std::string name() const {
            return useRingBuf ? "SIMDGroupSimple_RingBuf" : "SIMDGroupSimple";
        }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `SSE`

```
         * selectors area in order to guarantee the 16-byte alignment required for
         * SSE-store instructions in the data area.
         */
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Section`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Shan`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Since`

```
                                                __m128i *&out) {
            // Since we have to produce exactly one compressed vector anyway, we can
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Step`

```

            // Step 1: Generation of the quad max array
            // ========================================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Store`

```
                j += pos;
                // Store the selector.
                if (even)
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Syst`

```
 * A general simd-based approach to accelerating compression algorithms.
 * ACM Trans. Inf. Syst., 33(3), 2015.
 * http://arxiv.org/abs/1502.01916
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `same`

```
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments su...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `second`

```
 * ========================================
 * The second variant is based on the original description, but uses a ring
 * buffer instead of an array ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `seem`

```
                    // Refilling the ring buffer only here (and once before the loop) does
                    // not seem to yield any benefit.
     ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `selected`

```
 * - One specialized (un)packing routine for each selector, whereby the
 *   appropriate routine is selected by a switch-case-statement.
 * However, o...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `selection`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `selector`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `selectors`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `separation`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `should`

```
 * obtained with this approach might be considered misleading, since it could
 * be argued that the unused gap should not be counted (but it needs to ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `significantly`

```
            // be slightly lower due to the inserted padding. However, it might even be
            // significantly lower, if pessimisticGap is true....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `simd`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `since`

```
 * compression or read during the decompression. However, the compression rates
 * obtained with this approach might be considered misleading, since i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `size`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `size_t`

```
        inline static uint8_t extractSel(const uint8_t *const &inSelArea8,
                                         const size_t &pos) {
            /...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `sizeof`

```
        inline static size_t getCountPadBytes(const size_t &countSelArea8) {
            const size_t offset = (countHeader32 * sizeof(uint32_t) +
   ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `sizes`

```

        // Tell CompositeCodec that this implementation can only handle input sizes
        // which are multiples of four.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `slightly`

```
            // start of the output. Note that the actual number of written bytes might
            // be slightly lower due to the inserted padding. H...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `small`

```
 * algorithm. Our experiments suggest that the variant with the ring buffer is
 * faster than the original algorithm for small bit widths.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `some`

```
 *   appropriate routine is selected by a switch-case-statement.
 * However, our implementation differs from the paper in some minor points, for
 * in...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `specialized`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `specially`

```
            // and compress the blocks accordingly. The last block is always treated
            // specially, since it might not be "full".
         ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `specified`

```
        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
  ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `start`

```
 * generates all selectors before it compresses the blocks. Thus, it knows the
 * size of the selectors area before it starts writing to the data area...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `starts`

```
 * generates all selectors before it compresses the blocks. Thus, it knows the
 * size of the selectors area before it starts writing to the data area...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `statement`

```
 * - One specialized (un)packing routine for each selector, whereby the
 *   appropriate routine is selected by a switch-case-statement.
 * However, o...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `static`

```
        // which are multiples of four.
        static const uint32_t BlockSize = 4;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `static_cast`

```
            const unsigned b = 32 / n;
            const __m128i mask = _mm_set1_epi32((static_cast<uint64_t>(1) << b) - 1);
            const __m128i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `std`

```
                    pos = 0;
                    const size_t maxPos = std::min(static_cast<size_t>(n), l);
                    while (pos < maxPos &&...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `steps`

```

            // The following loop interleaves all three steps of the original
            // algorithm: (1) the generation of the pseudo quad max val...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `store`

```
 * areas, whose separation is a crucial point of the algorithm: the selectors
 * area and the data area, which we store in this order. The original va...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `stored`

```
         * at inSelArea8. Note that, as described in the original paper, two
         * selectors are stored in each byte in the selectors area.
     ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `string`

```

        virtual std::string name() const {
            return useRingBuf ? "SIMDGroupSimple_RingBuf" : "SIMDGroupSimple";
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `such`

```
            // we have determined the selector. Hence, we do not know the total number
            // of selectors before we start the actual compress...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `suggest`

```
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments suggest that the variant with the ring buffer ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `sum`

```
 *         nor for the variant using the ring buffer.
 * To sum up: For maximum performance use SIMDGroupSimple<false, false> or
 * SIMDGroupSimple<tr...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `survey`

```
 * P. Damme, D. Habich, J. Hildebrandt, and W. Lehner. Lightweight data
 * compression algorithms: An experimental survey (experiments and analyses).
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `switch`

```
 * - One specialized (un)packing routine for each selector, whereby the
 *   appropriate routine is selected by a switch-case-statement.
 * However, o...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## T

### `Technology`

```
 * In Proceedings of the 20th International Conference on Extending Database
 * Technology, EDBT 2017.
 * http://openproceedings.org/2017/conf/edbt/pa...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Tell`

```

        // Tell CompositeCodec that this implementation can only handle input sizes
        // which are multiples of four.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `The`

```
 *
 * The original variant
 * ====================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `There`

```
 * you decide how to handle this issue:
 * - false: There will be no gap between the selectors area and the data area
 *          (except for a small ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Thereby`

```
        /**
         * Compresses n quads, i.e. 4x n integers. Thereby, n must correspond to one
         * of the ten compression modes presented in ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Thus`

```
 * area and the data area, which we store in this order. The original variant
 * generates all selectors before it compresses the blocks. Thus, it kno...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Trans`

```
 * A general simd-based approach to accelerating compression algorithms.
 * ACM Trans. Inf. Syst., 33(3), 2015.
 * http://arxiv.org/abs/1502.01916
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `table`

```

        // Lookup table. Key: a selector, value: the number of quads to be packed
        // into one compressed block with the specified selector.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `team`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `template`

```
 *
 * The template parameter useRingBuf determines which variant is used:
 * - false: original variant
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `temporary`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `ten`

```
 * compression algorithms: An experimental survey (experiments and analyses).
 * In Proceedings of the 20th International Conference on Extending Data...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `than`

```
 * algorithm. Our experiments suggest that the variant with the ring buffer is
 * faster than the original algorithm for small bit widths.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `that`

```
 * Both variants use the same packing routines and the same decompression
 * algorithm. Our experiments suggest that the variant with the ring buffer ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `them`

```
 * area before it starts writing to the data area. To prevent the two areas
 * from overlapping, we need to leave a "pessimistic gap" between them, i....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `this`

```
 * buffer instead of an array for the (pseudo) quad max values to reduce the
 * size of the temporary data during the compression. More details on thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `three`

```

        // The header consists of three 32-bit integers.
        static const uint32_t countHeader32 = 3;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `time`

```
 *          copy the whole data area directly behind the selectors area, which
 *          means a runtime overhead.
 * - true: There will be a pessim...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `to`

```
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
 * A...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `top`

```
         * last input block, if that last block is not "full". Note that this
         * function is called at most once per array to compress. Hence,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `total`

```
            const size_t countSelArea8Used = outSelArea8 - initOutSelArea8;
            // The total number of selectors.
            const int countS...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `touched`

```
            if (!even)
                // The last used byte in the selectors area was touched, but not finished.
                outSelArea8++;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `treated`

```
            // Iterate over the selectors obtained from the pattern selection algorithm
            // and compress the blocks accordingly. The last b...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `true`

```
 * - false: original variant
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `two`

```
 *
 * We provide two variants of the compression part of the algorithm.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## U

### `Unlike`

```
                    const uint8_t n = tableNum[i];
                    // Unlike the original pattern selection algorithm, we look up the mask
       ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Utility`

```
        /**
         * Utility function to calculate the number of padding bytes needed after the
         * selectors area in order to guarantee the ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `uint32_t`

```
        // which are multiples of four.
        static const uint32_t BlockSize = 4;

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `uint64_t`

```
            const unsigned b = 32 / n;
            const __m128i mask = _mm_set1_epi32((static_cast<uint64_t>(1) << b) - 1);
            const __m128i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `uint8_t`

```
        // into one compressed block with the specified selector.
        static const uint8_t tableNum[];
        // Lookup table. Key: a selector, v...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `uncompressed`

```
        /**
         * The following ten functions pack a certain amount of uncompressed data.
         * The function unrolledPacking_#n_#b packs #n ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unless`

```
 * - true: There will be a pessimistic gap between the two areas. The reported
 *         compression rates will be misleading, unless we really have ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unlike`

```
        // Lookup table. Key: a selector, value: the mask required in the pattern
        // selection algorithm. Note that unlike in the paper, we lo...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unpack`

```
        /**
         * The following ten functions unpack a certain amount of compressed data.
         * The function unrolledUnpacking_#n_#b unpacks...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unpacks`

```
         * The following ten functions unpack a certain amount of compressed data.
         * The function unrolledUnpacking_#n_#b unpacks #n quads, i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unrolledPacking_`

```
         * The following ten functions pack a certain amount of uncompressed data.
         * The function unrolledPacking_#n_#b packs #n quads, i.e.,...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unrolledUnpacking_`

```
         * The following ten functions unpack a certain amount of compressed data.
         * The function unrolledUnpacking_#n_#b unpacks #n quads, i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unsigned`

```
            // use the highest bit width allowing us to pack all n values.
            const unsigned b = 32 / n;
            __m128i comprBlock = _mm...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `unused`

```
 * obtained with this approach might be considered misleading, since it could
 * be argued that the unused gap should not be counted (but it needs to ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `upper`

```
                                         const size_t &pos) {
            // We either need to extract the lower or the upper four bits of the
       ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `use`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `used`

```
 * However, our implementation differs from the paper in some minor points, for
 * instance, we directly look up the mask used in the pattern selectio...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `uses`

```
 * ========================================
 * The second variant is based on the original description, but uses a ring
 * buffer instead of an array ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `using`

```
 *
 * The variant using a quad max ring buffer
 * ========================================
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `util`

```
#include "codecs.h"
#include "util.h"

```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `valid`

```
            uint32_t quadMaxRb[rbMaxSize];
            // The current position and number of valid elements in the ring buffer.
            size_t rbP...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `value`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `values`

```
 * paper. We also implemented the two optimizations mentioned in the paper:
 * - The calculation of pseudo quad max values instead of quad max values....
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `variant`

```
 *
 * We provide two variants of the compression part of the algorithm.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `variants`

```
 *
 * We provide two variants of the compression part of the algorithm.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `vector`

```
                                                __m128i *&out) {
            // Since we have to produce exactly one compressed vector anyway, we can
...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `verify`

```
 * To sum up: For maximum performance use SIMDGroupSimple<false, false> or
 * SIMDGroupSimple<true, true>; to verify that the two variants really prod...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `virtual`

```

        virtual std::string name() const {
            return useRingBuf ? "SIMDGroupSimple_RingBuf" : "SIMDGroupSimple";
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `void`

```

        inline static void comprIncompleteBlock(const uint8_t &n, const __m128i *&in,
                                                __m128i *&out) ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## W

### `Wen`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Whether`

```
            size_t pos = 0;
            // Whether we have an even number of selectors so far.
            bool even = true;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Write`

```

            // Write some meta data to the header.
            outHeader32[0] = len;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `want`

```

            // Depending on whether we want to leave the "pessimistic gap" between the
            // selectors area and the data area, we either res...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `was`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `well`

```
            // The number of bytes reserved for the selectors area. This contains the
            // bytes actually used for the selectors as well as ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `were`

```
            // Up to here, we have a gap between the last used byte of the selectors
            // area and the first byte of the data area (unless a...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `when`

```
 * can start the data area directly after the selectors area. However, the
 * variant using the ring buffer compresses a block immediately when it
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `whereby`

```
 * - The calculation of pseudo quad max values instead of quad max values.
 * - One specialized (un)packing routine for each selector, whereby the
 * ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `whether`

```

            // Depending on whether we want to leave the "pessimistic gap" between the
            // selectors area and the data area, we either res...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `which`

```
 * This is an implementation of the compression algorithm SIMD-GroupSimple,
 * which was proposed in Section 4 of the following paper:
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `while`

```
            bool even = true;
            while (l > 0) {
                uint8_t i;
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `whole`

```
 *          overhead. For the variant with the ring buffer, this requires to
 *          copy the whole data area directly behind the selectors area, ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `whose`

```
 * As described in the original paper, the compressed data consists of two
 * areas, whose separation is a crucial point of the algorithm: the selecto...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `width`

```
 * instance, we directly look up the mask used in the pattern selection
 * algorithm instead of calculating it from a looked up bit width.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `widths`

```
 * algorithm. Our experiments suggest that the variant with the ring buffer is
 * faster than the original algorithm for small bit widths.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `will`

```
 * you decide how to handle this issue:
 * - false: There will be no gap between the selectors area and the data area
 *          (except for a small ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `with`

```
 * - false: original variant
 * - true: the variant with the ring buffer
 * Both variants use the same packing routines and the same decompression
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `within`

```

            // The number of bytes actually used within the selectors area.
            const size_t countSelArea8Used = countSels / 2 + (countSels &...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `worst`

```
 * from overlapping, we need to leave a "pessimistic gap" between them, i.e.,
 * we reserve the worst-case number of bytes for the selectors area. Thi...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `write`

```
            // worst-case number of bytes for the selectors area. Note that this has no
            // effect on the amount of data that we actually h...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `writing`

```
 * generates all selectors before it compresses the blocks. Thus, it knows the
 * size of the selectors area before it starts writing to the data area...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `written`

```
 * we reserve the worst-case number of bytes for the selectors area. This has
 * no impact on the amount of data that actually needs to be written dur...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `wwwdb`

```
 * Implemented by Patrick Damme,
 * https://wwwdb.inf.tu-dresden.de/our-group/team/patrick-damme .
 *
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## Y

### `Yan`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `yield`

```
                    // Refilling the ring buffer only here (and once before the loop) does
                    // not seem to yield any benefit.
     ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `you`

```
 * added to nvalue). A second boolean template parameter, pessimisticGap, lets
 * you decide how to handle this issue:
 * - false: There will be no ga...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## Z

### `Zhang`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `Zhao`

```
 *
 * W. X. Zhao, X. Zhang, D. Lemire, D. Shan, J. Nie, H. Yan, and J. Wen.
 * A general simd-based approach to accelerating compression algorithms.
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


## _

### `__m128i`

```
            const size_t offset = (countHeader32 * sizeof(uint32_t) +
                                   countSelArea8 + sizeof(uint8_t)) % sizeof(__m...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_and_si128`

```
                _mm_storeu_si128(out++,
                                 _mm_and_si128(_mm_srli_epi32(comprBlock, k * b), mask));
        }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_load_si128`

```
            const unsigned b = 32 / n;
            __m128i comprBlock = _mm_load_si128(in++);
            for (size_t k = 1; k < n; k++)
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_loadu_si128`

```
            const unsigned b = 32 / n;
            __m128i comprBlock = _mm_loadu_si128(in++);
            for (size_t k = 1; k < n; k++)
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_or_si128`

```
            for (size_t k = 1; k < n; k++)
                comprBlock = _mm_or_si128(comprBlock,
                                          _mm_slli_ep...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_set1_epi32`

```
            const unsigned b = 32 / n;
            const __m128i mask = _mm_set1_epi32((static_cast<uint64_t>(1) << b) - 1);
            const __m128i...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_setzero_si128`

```
                                              __m128i *&out) {
            __m128i res = _mm_setzero_si128();

```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_slli_epi32`

```
                comprBlock = _mm_or_si128(comprBlock,
                                          _mm_slli_epi32(_mm_loadu_si128(in++), k * b));
       ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_srli_epi32`

```
                  case 255: return _mm_slli_epi32(comprBlock, 255);
                  default: return _mm_srli_epi32(comprBlock, 255);
              }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_store_si128`

```
                                        mm_slli_epi32_unrolled(_mm_load_si128(in++), k * b));
            _mm_store_si128(out++, comprBlock);
        ...
```

[↑ Back to docs](simdgroupsimple_h_docs.md)

### `_mm_storeu_si128`

```
                                          _mm_slli_epi32(_mm_loadu_si128(in++), k * b));
            _mm_storeu_si128(out++, comprBlock);
        }
```

[↑ Back to docs](simdgroupsimple_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
