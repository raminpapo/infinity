# Keywords Index: streamvbyte.c

**Source:** `third_party/fastpfor/src/streamvbyte.c`
**Total Keywords:** 319

---


## A

### `ABC`

```
  Add = _mm_slli_si128(Vec, 4);                     // [- - A AB BC CD DE EF]
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG E...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ABCD`

```
  Add = _mm_slli_si128(Vec, 4);                     // [- - A AB BC CD DE EF]
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG E...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ALIGNED`

```
#if defined(_MSC_VER)
#define ALIGNED(x) __declspec(align(x))
#else
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ARM`

```
    #include <intrin.h>
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Add`

```
  // vec == [A B C D E F G H] (16 bit values)
  xmm_t Add = _mm_slli_si128(Vec, 2);               // [- A B C D E F G]
  Prev = _mm_shuffle_epi32(Prev...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Appears`

```

  // Appears feasible to have custom delta per key without slowdown
  //    Data = _mm_add_epi32(Data, ExtraDelta[key]);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `abort`

```
  printf("Unknown delta (%d) type (%d) combination.\n", delta, type);
  abort();
}
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `additional`

```

  // make space for additional keys?
  if (count >= keyLen * 4) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `after`

```

  return dataPtr; // pointer to first unused byte after end
}
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `align`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `aligned`

```
#if defined(__GNUC__)
#define ALIGNED(x) __attribute__((aligned(x)))
#endif
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `alignment`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `all`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `already`

```
static inline xmm_t _write_avx_d1(uint32_t *out, xmm_t Vec, xmm_t Prev) {
  xmm_t Add = _mm_slli_si128(Vec, 4); // Cycle 1: [- A B C] (already done)
 ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `altivec`

```
    /* XLC or GCC-compatible compiler, targeting PowerPC with VMX/VSX */
    #include <altivec.h>
#elif defined(__GNUC__) && defined(__SPE__)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `and`

```
      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
      int gap = _encoded_length(n...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `any`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `append`

```

uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `are`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `assert`

```
#include <stdlib.h>
#include <assert.h>
#include <string.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `assumed`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)


## B

### `BCDE`

```
  Add = _mm_slli_si128(Vec, 4);                     // [- - A AB BC CD DE EF]
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG E...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `BroadcastLastXMM`

```

#define BroadcastLastXMM 0xFF // bits 0-7 all set to choose highest element

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Byte`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `bit`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `bits`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `byte`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `bytes`

```
//   (out)   | (key)->              | (data)->           |
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit...
```

[↑ Back to docs](streamvbyte_c_docs.md)


## C

### `CDEF`

```
  Add = _mm_slli_si128(Vec, 4);                     // [- - A AB BC CD DE EF]
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG E...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Cycle`

```
static inline xmm_t _write_avx_d1(uint32_t *out, xmm_t Vec, xmm_t Prev) {
  xmm_t Add = _mm_slli_si128(Vec, 4); // Cycle 1: [- A B C] (already done)
 ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `carry_bits`

```
      key = (mask_hi << 2) | mask_lo;
      uint32_t carry_bits, prev_carry_bits = (key & (3 << 8)) >> 8;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `case`

```
  // alignment
  // requirements unlike _mm_storeu_si128. In any case, other codecs do not use
  // _mm_stream_si128
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `char`

```

// static char HighTo32[16] = {8, 9, -1, -1, 10, 11, -1, -1, 12, 13, -1, -1, 14,
// 15, -1, -1};
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `check`

```
        _scan_16bit_avx_d1(Data, &PrevHi, &PrevLow);
        // check 8 ints
        if (key <= (uint32_t)_mm_extract_epi32(PrevHi, 3)) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `choose`

```

#define BroadcastLastXMM 0xFF // bits 0-7 all set to choose highest element

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `code`

```

static inline uint8_t _encoded_length(uint32_t val) {
  if (val < (1 << 8)) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `codecs`

```
  // alignment
  // requirements unlike _mm_storeu_si128. In any case, other codecs do not use
  // _mm_stream_si128
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `combination`

```

  printf("Unknown delta (%d) type (%d) combination.\n", delta, type);
  abort();
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `come`

```
  *(uint32_t *)out = count;          // first 4 bytes is number of ints
  uint8_t *keyPtr = out + 4;         // keys come immediately after 32-bit cou...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `comparisons`

```
  // _mm_stream_si128
  // so any gain specific to _mm_stream_si128 would make comparisons difficult.
  // If the gains
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `compatible`

```
#if defined(_MSC_VER)
    /* Microsoft C/C++-compatible compiler */
    #if (defined(_M_IX86) || defined(_M_AMD64))
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `compiler`

```
#if defined(_MSC_VER)
    /* Microsoft C/C++-compatible compiler */
    #if (defined(_M_IX86) || defined(_M_AMD64))
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `const`

```

uint8_t *svb_encode_scalar_d1_init(const uint32_t *in,
                                   uint8_t *__restrict__ keyPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `consumedkeys`

```
  }
  uint64_t consumedkeys = keybytes - (keybytes & 7);
  return svb_decode_scalar_d1_init(out, keyPtr + consumedkeys, dataPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `continue`

```
        dataPtr += 32;
        continue;
      }
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `conversion`

```
  __m128i key4 = _mm_set1_epi32(key - 2147483648U);
  __m128i conversion = _mm_set1_epi32(2147483648U);
  __m128i tmp = _mm_sub_epi32(*PrevLow, conver...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `count`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `current`

```

    uint8_t current_key_code = (key >> shift) & 0x3;
    uint32_t current_key = prev + _decode_data(&dataPtr, current_key_code);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `current_key`

```

    uint8_t current_key_code = (key >> shift) & 0x3;
    uint32_t current_key = prev + _decode_data(&dataPtr, current_key_code);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `current_key_code`

```

    uint8_t current_key_code = (key >> shift) & 0x3;
    uint32_t current_key = prev + _decode_data(&dataPtr, current_key_code);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `custom`

```

  // Appears feasible to have custom delta per key without slowdown
  //    Data = _mm_add_epi32(Data, ExtraDelta[key]);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `cycles`

```

  uint8_t shift = 0; // cycles 0, 2, 4, 6, 0, 2, 4, 6, ...
  uint8_t key = 0;
```

[↑ Back to docs](streamvbyte_c_docs.md)


## D

### `DEFG`

```
  Add = _mm_slli_si128(Vec, 4);                     // [- - A AB BC CD DE EF]
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG E...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Daniel`

```
  //
  // Daniel: It is not "fair" to use _mm_stream_si128: _mm_stream_si128 has
  // alignment
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Data`

```
  uint8_t len = lengthTable[key];
  xmm_t Data = _mm_loadu_si128((xmm_t *)*dataPtrPtr);
  xmm_t Shuf = *(xmm_t *)&shuffleTable[key];
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `data`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `define`

```

#if defined(_MSC_VER)
    /* Microsoft C/C++-compatible compiler */
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `defined`

```

#if defined(_MSC_VER)
    /* Microsoft C/C++-compatible compiler */
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `delta`

```
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta) {
  uin...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `difficult`

```
  // _mm_stream_si128
  // so any gain specific to _mm_stream_si128 would make comparisons difficult.
  // If the gains
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `done`

```
static inline xmm_t _write_avx_d1(uint32_t *out, xmm_t Vec, xmm_t Prev) {
  xmm_t Add = _mm_slli_si128(Vec, 4); // Cycle 1: [- A B C] (already done)
 ...
```

[↑ Back to docs](streamvbyte_c_docs.md)


## E

### `EFGH`

```
  Add = _mm_slli_si128(Vec, 4);                     // [- - A AB BC CD DE EF]
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG E...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ExtraDelta`

```

// static xmm_t ExtraDelta[256] = { {0x0000000000000000, 0x0000000000000000} };

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `each`

```
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular align...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `element`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `elements`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `elif`

```
    #include <intrin.h>
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `else`

```
#define ALIGNED(x) __declspec(align(x))
#else
#if defined(__GNUC__)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `emulate`

```

/* should emulate std:lower_bound*/
static int lower_bound(uint32_t *A, uint32_t key, int imin, int imax) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `end`

```
    #include <simde/x86/sse4.1.h>
    #endif

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `endif`

```
    #include <simde/x86/sse4.1.h>
    #endif

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `exit`

```
  if (count == 0)
    return dataPtr; // exit immediately if no data

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `extract`

```

static inline uint32_t _extract_from_xmm(xmm_t *PrevHi, xmm_t *PrevLow, int i) {
  static const int indices[] = {0, 0, 0, 0, 1, 1, 1, 1};
```

[↑ Back to docs](streamvbyte_c_docs.md)


## F

### `fair`

```
  //
  // Daniel: It is not "fair" to use _mm_stream_si128: _mm_stream_si128 has
  // alignment
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `far`

```
      }
      // extract the highest integer which was stored so far;
      // it will be the "prev" value for the remaining data
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `faster`

```
      nextkeys = keyPtr64[Offset + 1];
      // faster 16-bit delta since we only have 8-bit values
      if (!keys) { // 32 1-byte ints in a row
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `feasible`

```

  // Appears feasible to have custom delta per key without slowdown
  //    Data = _mm_add_epi32(Data, ExtraDelta[key]);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `find_lower_bound`

```

static inline int find_lower_bound(__m128i *PrevHi, __m128i *PrevLow,
                                   uint32_t key, uint32_t *presult) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `first`

```
  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
}
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `for`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `format`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `found`

```
  __m128i *out = PrevLow;
  // not found in PrevLow? then try PrevHi
  if (mask == 15) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `four`

```
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular align...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `full`

```
                              size_t sizebytes, size_t count, uint32_t delta) {
  uint32_t keyLen = (uint32_t)(count + 3) / 4; // 2-bits rounded to fu...
```

[↑ Back to docs](streamvbyte_c_docs.md)


## G

### `GCC`

```
#elif defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
    /* GCC-compatible compiler, targeting x86/x86-64 */
    #include <x86intrin....
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `gain`

```
  // _mm_stream_si128
  // so any gain specific to _mm_stream_si128 would make comparisons difficult.
  // If the gains
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `gains`

```
  // so any gain specific to _mm_stream_si128 would make comparisons difficult.
  // If the gains
  // are really substantial, then that is are result...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `gap`

```
      // and the updated delta of the next key
      int gap = _encoded_length(new_key - prev) +
                _encoded_length(current_key - new_key...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `guaranteed`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)


## H

### `High16To32`

```
#if !defined(_MSC_VER) || defined(__clang__) || (defined(_MSC_VER) && defined(_M_ARM64))
static const xmm_t High16To32 = { (long long)0xFFFF0B0AFFFF09...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `HighTo32`

```

// static char HighTo32[16] = {8, 9, -1, -1, 10, 11, -1, -1, 12, 13, -1, -1, 14,
// 15, -1, -1};
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `has`

```
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular align...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `have`

```

  // Appears feasible to have custom delta per key without slowdown
  //    Data = _mm_add_epi32(Data, ExtraDelta[key]);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `highest`

```

#define BroadcastLastXMM 0xFF // bits 0-7 all set to choose highest element

```

[↑ Back to docs](streamvbyte_c_docs.md)


## I

### `IACA`

```

#ifdef IACA
#include </opt/intel/iaca/include/iacaMarks.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `IACA_END`

```
#define IACA_START
#undef IACA_END
#define IACA_END
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `IACA_START`

```
#else // not IACA
#undef IACA_START
#define IACA_START
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `iaca`

```
#ifdef IACA
#include </opt/intel/iaca/include/iacaMarks.h>
#else // not IACA
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ifdef`

```

#ifdef __AVX2__
typedef __m256i ymm_t;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `imax`

```
/* should emulate std:lower_bound*/
static int lower_bound(uint32_t *A, uint32_t key, int imin, int imax) {
  int imid;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `imid`

```
static int lower_bound(uint32_t *A, uint32_t key, int imin, int imax) {
  int imid;
  imax--;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `imin`

```
/* should emulate std:lower_bound*/
static int lower_bound(uint32_t *A, uint32_t key, int imin, int imax) {
  int imid;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `immediately`

```
  if (count == 0)
    return dataPtr; // exit immediately if no data

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `include`

```
    #if (defined(_M_IX86) || defined(_M_AMD64))
    #include <intrin.h>
    #elif defined(_M_ARM64)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `increment`

```

  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `indices`

```
static inline uint32_t _extract_from_xmm(xmm_t *PrevHi, xmm_t *PrevLow, int i) {
  static const int indices[] = {0, 0, 0, 0, 1, 1, 1, 1};
  xmm_t *pre...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `inline`

```
#if defined(_MSC_VER) && !defined(__clang__)
static inline int __builtin_ctz(uint32_t x) {
  unsigned long ret;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `insert`

```

uint8_t *svb_insert_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                   size_t dataSize, uint32_t count,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `insertion`

```
    if (current_key >= new_key) {
      // rewind to the insertion position
      dataPtr = dataPtrPrev;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `int`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `int64_t`

```
uint8_t *svb_decode_avx_d1_init(uint32_t *out, uint8_t *__restrict__ keyPtr,
                                uint8_t *__restrict__ dataPtr, uint64_t c...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `int8_t`

```

static inline uint8_t _encoded_length(uint32_t val) {
  if (val < (1 << 8)) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `integer`

```
      }
      // extract the highest integer which was stored so far;
      // it will be the "prev" value for the remaining data
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `intel`

```
#ifdef IACA
#include </opt/intel/iaca/include/iacaMarks.h>
#else // not IACA
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `intrin`

```
    #if (defined(_M_IX86) || defined(_M_AMD64))
    #include <intrin.h>
    #elif defined(_M_ARM64)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ints`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `iso646`

```

    #include <iso646.h>
    #include <stdint.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)


## K

### `key`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `key4`

```
  uint32_t mask;
  __m128i key4 = _mm_set1_epi32(key - 2147483648U);
  __m128i conversion = _mm_set1_epi32(2147483648U);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `keybytes`

```
                                uint32_t prev) {
  uint64_t keybytes = count / 4; // number of key bytes
  if (keybytes >= 8) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `keys`

```

  // make space for additional keys?
  if (count >= keyLen * 4) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `keysleft`

```
  }
  uint32_t keysleft = count & 31;
  if (keysleft > 0) {
```

[↑ Back to docs](streamvbyte_c_docs.md)


## L

### `last`

```

  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `least`

```

  // make sure that the loop is run at least once
  for (int c = 0; c <= slot; c++) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `len`

```
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular align...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `lengths`

```
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular align...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `list`

```

  uint8_t *keyPtr = in + 4;            // full list of keys is next
  uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `long`

```
static inline int __builtin_ctz(uint32_t x) {
  unsigned long ret;
  _BitScanForward(&ret, x);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `loop`

```

  // make sure that the loop is run at least once
  for (int c = 0; c <= slot; c++) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `lower_bound`

```

/* should emulate std:lower_bound*/
static int lower_bound(uint32_t *A, uint32_t key, int imin, int imax) {
```

[↑ Back to docs](streamvbyte_c_docs.md)


## M

### `MUST`

```
  }
  // there MUST be a result!
  assert(mask != 15);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Microsoft`

```
#if defined(_MSC_VER)
    /* Microsoft C/C++-compatible compiler */
    #if (defined(_M_IX86) || defined(_M_AMD64))
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `make`

```

  // make space for additional keys?
  if (count >= keyLen * 4) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `mask`

```
      // shift keys 2 bits "to the right"
      uint32_t mask_hi = key & (~0u << shift);
      uint32_t mask_lo = key & ((1 << shift) - 1);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `mask_hi`

```
      // shift keys 2 bits "to the right"
      uint32_t mask_hi = key & (~0u << shift);
      uint32_t mask_lo = key & ((1 << shift) - 1);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `mask_lo`

```
      uint32_t mask_hi = key & (~0u << shift);
      uint32_t mask_lo = key & ((1 << shift) - 1);
      key = (mask_hi << 2) | mask_lo;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `max`

```
//   (out)   | (key)->              | (data)->           |
//   4 bytes | (count+3)/4 bytes    | max of count * 4B  |
// each 8-bit key has four 2-bit...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `memmove`

```
  if (count >= keyLen * 4) {
    memmove(dataPtr + 1, dataPtr, sizebytes - keyLen);
    *dataPtr = 0;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `mmintrin`

```
    /* GCC-compatible compiler, targeting ARM with WMMX */
    #include <mmintrin.h>
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__...
```

[↑ Back to docs](streamvbyte_c_docs.md)


## N

### `NEON`

```
#elif defined(__aarch64__)
    /* GCC-compatible compiler, targeting ARM with NEON */
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `needed`

```

  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `new`

```
                                   size_t dataSize, uint32_t count,
                                   uint32_t prev, uint32_t new_key,
              ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `new_key`

```
                                   size_t dataSize, uint32_t count,
                                   uint32_t prev, uint32_t new_key,
              ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `next`

```
      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
      int gap = _encoded_length(n...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `nextkeys`

```
    const uint64_t *keyPtr64 = (const uint64_t *)keyPtr - Offset;
    uint64_t nextkeys = keyPtr64[Offset];
    for (; Offset != 0; ++Offset) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `not`

```
#include </opt/intel/iaca/include/iacaMarks.h>
#else // not IACA
#undef IACA_START
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `number`

```
                                uint32_t prev) {
  uint64_t keybytes = count / 4; // number of key bytes
  if (keybytes >= 8) {
```

[↑ Back to docs](streamvbyte_c_docs.md)


## O

### `Offset`

```

    int64_t Offset = -(int64_t)keybytes / 8 + 1;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Order`

```
// 15, -1, -1};
// Byte Order: {0x0706050403020100, 0x0F0E0D0C0B0A0908}
#if !defined(_MSC_VER) || defined(__clang__) || (defined(_MSC_VER) && defined(...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `offset`

```
                                   uint32_t key, uint32_t *presult) {
  int offset = 0;
  int s;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `once`

```

  // make sure that the loop is run at least once
  for (int c = 0; c <= slot; c++) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `only`

```
      nextkeys = keyPtr64[Offset + 1];
      // faster 16-bit delta since we only have 8-bit values
      if (!keys) { // 32 1-byte ints in a row
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `opt`

```
#ifdef IACA
#include </opt/intel/iaca/include/iacaMarks.h>
#else // not IACA
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `other`

```
  // alignment
  // requirements unlike _mm_storeu_si128. In any case, other codecs do not use
  // _mm_stream_si128
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `out`

```
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
//   4 bytes | (count+3)/4 bytes...
```

[↑ Back to docs](streamvbyte_c_docs.md)


## P

### `PAB`

```
  xmm_t V1 = _mm_cvtepu16_epi32(Vec); // [A AB ABC ABCD] (32-bit)
  V1 = _mm_add_epi32(V1, Prev);       // [PA PAB PABC PABCD] (32-bit)
  xmm_t V2 =
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PABC`

```
  xmm_t V1 = _mm_cvtepu16_epi32(Vec); // [A AB ABC ABCD] (32-bit)
  V1 = _mm_add_epi32(V1, Prev);       // [PA PAB PABC PABCD] (32-bit)
  xmm_t V2 =
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PABCD`

```
  xmm_t V1 = _mm_cvtepu16_epi32(Vec); // [A AB ABC ABCD] (32-bit)
  V1 = _mm_add_epi32(V1, Prev);       // [PA PAB PABC PABCD] (32-bit)
  xmm_t V2 =
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PABCDE`

```
      _mm_shuffle_epi8(Vec, High16To32); // [BCDE CDEF DEFG EFGH] (32-bit)
  V2 = _mm_add_epi32(V1, V2); // [PABCDE PABCDEF PABCDEFG PABCDEFGH] (32-bi...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PABCDEF`

```
      _mm_shuffle_epi8(Vec, High16To32); // [BCDE CDEF DEFG EFGH] (32-bit)
  V2 = _mm_add_epi32(V1, V2); // [PABCDE PABCDEF PABCDEFG PABCDEFGH] (32-bi...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PABCDEFG`

```
      _mm_shuffle_epi8(Vec, High16To32); // [BCDE CDEF DEFG EFGH] (32-bit)
  V2 = _mm_add_epi32(V1, V2); // [PABCDE PABCDEF PABCDEFG PABCDEFGH] (32-bi...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PABCDEFGH`

```
      _mm_shuffle_epi8(Vec, High16To32); // [BCDE CDEF DEFG EFGH] (32-bit)
  V2 = _mm_add_epi32(V1, V2); // [PABCDE PABCDEF PABCDEFG PABCDEFGH] (32-bi...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PBC`

```
  Add = _mm_slli_si128(Vec, 8);                     // Cycle 3: [- - A AB]
  Vec = _mm_add_epi32(Vec, Prev);                   // Cycle 3: [PA PAB PBC...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PCD`

```
  Add = _mm_slli_si128(Vec, 8);                     // Cycle 3: [- - A AB]
  Vec = _mm_add_epi32(Vec, Prev);                   // Cycle 3: [PA PAB PBC...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PowerPC`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Prev`

```
  for (uint32_t c = 0; c < count; c++) {
    uint8_t *dataPtrPrev = dataPtr;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PrevHi`

```

static inline int find_lower_bound(__m128i *PrevHi, __m128i *PrevLow,
                                   uint32_t key, uint32_t *presult) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `PrevLow`

```

static inline int find_lower_bound(__m128i *PrevHi, __m128i *PrevLow,
                                   uint32_t key, uint32_t *presult) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `particular`

```
// each 8-bit key has four 2-bit lengths: 00=1B, 01=2B, 10=3B, 11=4B
// no particular alignment is assumed or guaranteed for any elements

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `per`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `pointer`

```
  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
}
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `position`

```
                                   uint32_t prev, uint32_t new_key,
                                   uint32_t *position) {
  if (count == 0) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `presult`

```
static inline int find_lower_bound(__m128i *PrevHi, __m128i *PrevLow,
                                   uint32_t key, uint32_t *presult) {
  int offs...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `prev`

```
                                   uint8_t *__restrict__ dataPtr,
                                   uint32_t count, uint32_t prev) {
  if (count == 0...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `prev_carry_bits`

```
      key = (mask_hi << 2) | mask_lo;
      uint32_t carry_bits, prev_carry_bits = (key & (3 << 8)) >> 8;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `prevs`

```
  static const int indices[] = {0, 0, 0, 0, 1, 1, 1, 1};
  xmm_t *prevs[2] = {PrevLow, PrevHi};
  return _mm_cvtsi128_si32(
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `printf`

```

  printf("Unknown delta (%d) type (%d) combination.\n", delta, type);
  abort();
```

[↑ Back to docs](streamvbyte_c_docs.md)


## R

### `reads`

```
  if (count == 0)
    return dataPtr; // no reads or writes if no data

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `really`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `remaining`

```
      // extract the highest integer which was stored so far;
      // it will be the "prev" value for the remaining data
      prev = (uint32_t)_mm_e...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `requirements`

```
  // alignment
  // requirements unlike _mm_storeu_si128. In any case, other codecs do not use
  // _mm_stream_si128
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `result`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ret`

```
static inline int __builtin_ctz(uint32_t x) {
  unsigned long ret;
  _BitScanForward(&ret, x);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `return`

```
  _BitScanForward(&ret, x);
  return (int)ret;
}
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `rewind`

```
    if (current_key >= new_key) {
      // rewind to the insertion position
      dataPtr = dataPtrPrev;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `right`

```

      // shift keys 2 bits "to the right"
      uint32_t mask_hi = key & (~0u << shift);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `rounded`

```
                              size_t sizebytes, size_t count, uint32_t delta) {
  uint32_t keyLen = (uint32_t)(count + 3) / 4; // 2-bits rounded to fu...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `row`

```
      // faster 16-bit delta since we only have 8-bit values
      if (!keys) { // 32 1-byte ints in a row

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `run`

```

  // make sure that the loop is run at least once
  for (int c = 0; c <= slot; c++) {
```

[↑ Back to docs](streamvbyte_c_docs.md)


## S

### `SPE`

```
    #include <altivec.h>
#elif defined(__GNUC__) && defined(__SPE__)
    /* GCC-compatible compiler, targeting PowerPC with SPE */
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Shuf`

```
  xmm_t Data = _mm_loadu_si128((xmm_t *)*dataPtrPtr);
  xmm_t Shuf = *(xmm_t *)&shuffleTable[key];

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `StreamVByte`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `scalar`

```

uint8_t *svb_encode_scalar_d1_init(const uint32_t *in,
                                   uint8_t *__restrict__ keyPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `searchkey`

```
int svb_find_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr, uint64_t count,
                            uint32_t prev, uint32_t searchkey,
        ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `separately`

```
  // are really substantial, then that is are result that should be studied
  // separately.
  ///////////////////
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `set`

```

#define BroadcastLastXMM 0xFF // bits 0-7 all set to choose highest element

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `shift`

```

  uint8_t shift = 0; // cycles 0, 2, 4, 6, 0, 2, 4, 6, ...
  uint8_t key = 0;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `should`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `shuffle_mask`

```

static ALIGNED(16) int8_t shuffle_mask_bytes[16 * 16] = {
    0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10, 11, 12, 13, 14, 15, 0,  1,  2,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `shuffle_mask_bytes`

```

static ALIGNED(16) int8_t shuffle_mask_bytes[16 * 16] = {
    0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10, 11, 12, 13, 14, 15, 0,  1,  2,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `simde`

```
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
    #endif
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `since`

```
      nextkeys = keyPtr64[Offset + 1];
      // faster 16-bit delta since we only have 8-bit values
      if (!keys) { // 32 1-byte ints in a row
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `size_t`

```
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta) {
  uin...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `sizebytes`

```
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta) {
  uin...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `slot`

```
uint32_t svb_select_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                   uint64_t count, uint32_t prev, int slot) {
  ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `slowdown`

```

  // Appears feasible to have custom delta per key without slowdown
  //    Data = _mm_add_epi32(Data, ExtraDelta[key]);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `space`

```

  // make space for additional keys?
  if (count >= keyLen * 4) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `spe`

```
    /* GCC-compatible compiler, targeting PowerPC with SPE */
    #include <spe.h>
#endif
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `specific`

```
  // _mm_stream_si128
  // so any gain specific to _mm_stream_si128 would make comparisons difficult.
  // If the gains
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `sse4`

```
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
    #endif
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `starts`

```
  uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
  uint8_t *dataPtr = keyPtr + keyLen;  // data starts at end of keys

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `static`

```
#if defined(_MSC_VER) && !defined(__clang__)
static inline int __builtin_ctz(uint32_t x) {
  unsigned long ret;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `std`

```
    #include <iso646.h>
    #include <stdint.h>
    #define __restrict__ __restrict
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `stdint`

```
    #include <iso646.h>
    #include <stdint.h>
    #define __restrict__ __restrict
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `stdio`

```
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <assert.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `stored`

```
      }
      // extract the highest integer which was stored so far;
      // it will be the "prev" value for the remaining data
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `streamvbyte_shuffle_mask`

```

static const __m128i *streamvbyte_shuffle_mask = (__m128i *)shuffle_mask_bytes;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `streamvbyte_shuffle_mask_bytes`

```
ALIGNED(16)
int8_t streamvbyte_shuffle_mask_bytes[256] = {
    0, 1, 2, 3, 0,  0,  0,  0,  0, 0, 0, 0, 0,  0,  0, 0, 4, 5, 6, 7, 0, 0,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `string`

```
#include <assert.h>
#include <string.h>

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `studied`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `substantial`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `sure`

```

  // make sure that the loop is run at least once
  for (int c = 0; c <= slot; c++) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_append_scalar_d1`

```

uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode`

```

uint8_t *svb_decode_scalar_d1_init(uint32_t *outPtr, const uint8_t *keyPtr,
                                   uint8_t *dataPtr, uint32_t count,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode_avx_d1_init`

```

uint8_t *svb_decode_avx_d1_init(uint32_t *out, uint8_t *__restrict__ keyPtr,
                                uint8_t *__restrict__ dataPtr, uint64_t ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode_avx_d1_simple`

```

uint8_t *svb_decode_avx_d1_simple(uint32_t *out, uint8_t *__restrict__ keyPtr,
                                  uint8_t *__restrict__ dataPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode_avx_simple`

```

uint8_t *svb_decode_avx_simple(uint32_t *out, uint8_t *__restrict__ keyPtr,
                               uint8_t *__restrict__ dataPtr, uint64_t co...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode_scalar`

```

uint8_t *svb_decode_scalar_d1_init(uint32_t *outPtr, const uint8_t *keyPtr,
                                   uint8_t *dataPtr, uint32_t count,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode_scalar_d1`

```

uint8_t *svb_decode_scalar_d1_init(uint32_t *outPtr, const uint8_t *keyPtr,
                                   uint8_t *dataPtr, uint32_t count,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_decode_scalar_d1_init`

```

uint8_t *svb_decode_scalar_d1_init(uint32_t *outPtr, const uint8_t *keyPtr,
                                   uint8_t *dataPtr, uint32_t count,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_encode`

```

uint8_t *svb_encode_scalar_d1_init(const uint32_t *in,
                                   uint8_t *__restrict__ keyPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_encode_scalar`

```

uint8_t *svb_encode_scalar_d1_init(const uint32_t *in,
                                   uint8_t *__restrict__ keyPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_encode_scalar_d1`

```

uint8_t *svb_encode_scalar_d1_init(const uint32_t *in,
                                   uint8_t *__restrict__ keyPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_encode_scalar_d1_init`

```

uint8_t *svb_encode_scalar_d1_init(const uint32_t *in,
                                   uint8_t *__restrict__ keyPtr,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_find_avx_d1_init`

```

int svb_find_avx_d1_init(uint8_t *keyPtr, uint8_t *dataPtr, uint64_t count,
                         uint32_t prev, uint32_t key, uint32_t *presult) ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_find_scalar_d1_init`

```

int svb_find_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr, uint64_t count,
                            uint32_t prev, uint32_t searchkey,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_insert_scalar_d1_init`

```

uint8_t *svb_insert_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                   size_t dataSize, uint32_t count,
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_select_avx_d1_init`

```

uint32_t svb_select_avx_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                uint64_t count, uint32_t prev, int slot) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `svb_select_scalar_d1_init`

```

uint32_t svb_select_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                   uint64_t count, uint32_t prev, int slot) {
```

[↑ Back to docs](streamvbyte_c_docs.md)


## T

### `targeting`

```
#elif defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
    /* GCC-compatible compiler, targeting x86/x86-64 */
    #include <x86intrin....
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `that`

```
  // If the gains
  // are really substantial, then that is are result that should be studied
  // separately.
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `the`

```
    if (current_key >= new_key) {
      // rewind to the insertion position
      dataPtr = dataPtrPrev;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `then`

```

      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `there`

```
  }
  // there MUST be a result!
  assert(mask != 15);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `tmp`

```
  __m128i conversion = _mm_set1_epi32(2147483648U);
  __m128i tmp = _mm_sub_epi32(*PrevLow, conversion);
  mask = _mm_movemask_ps(_mm_castsi128_ps(_mm...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `try`

```
  __m128i *out = PrevLow;
  // not found in PrevLow? then try PrevHi
  if (mask == 15) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `type`

```

typedef __m128i xmm_t;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `typedef`

```

typedef __m128i xmm_t;

```

[↑ Back to docs](streamvbyte_c_docs.md)


## U

### `Unknown`

```

  printf("Unknown delta (%d) type (%d) combination.\n", delta, type);
  abort();
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `uint16_t`

```
  } else if (val < (1 << 16)) { // 2 bytes
    *(uint16_t *)dataPtr = (uint16_t)(val);
    *dataPtrPtr += 2;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `uint32_t`

```
#if defined(_MSC_VER) && !defined(__clang__)
static inline int __builtin_ctz(uint32_t x) {
  unsigned long ret;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `uint64_t`

```
uint8_t *svb_decode_avx_d1_init(uint32_t *out, uint8_t *__restrict__ keyPtr,
                                uint8_t *__restrict__ dataPtr, uint64_t c...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `uint8_t`

```

static inline uint8_t _encoded_length(uint32_t val) {
  if (val < (1 << 8)) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `undef`

```
#else // not IACA
#undef IACA_START
#define IACA_START
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `unlike`

```
  // alignment
  // requirements unlike _mm_storeu_si128. In any case, other codecs do not use
  // _mm_stream_si128
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `unsigned`

```
static inline int __builtin_ctz(uint32_t x) {
  unsigned long ret;
  _BitScanForward(&ret, x);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `unused`

```
  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
}
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `update`

```
      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
      int gap = _encoded_length(n...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `updated`

```
      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
      int gap = _encoded_length(n...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `use`

```
  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
}
```

[↑ Back to docs](streamvbyte_c_docs.md)


## V

### `VMX`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `VSX`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `Vec`

```

static inline void _write_avx(uint32_t *out, xmm_t Vec) {
  ///////////////////
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `val`

```

static inline uint8_t _encoded_length(uint32_t val) {
  if (val < (1 << 8)) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `value`

```

      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `values`

```

      // shift values n bytes "to the right", then insert the new key
      // and the updated delta of the next key
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `variable`

```
  uint32_t keyLen = (count + 3) / 4; // 2-bits rounded to full byte
  uint8_t *dataPtr = keyPtr + keyLen; // variable byte data after all keys

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `vbyte`

```
// StreamVByte data format:
//   [count] [count * 2-bits per key] [count * vbyte ints]
//   (out)   | (key)->              | (data)->           |
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `vec`

```
    /* XLC or GCC-compatible compiler, targeting PowerPC with VMX/VSX */
    #include <altivec.h>
#elif defined(__GNUC__) && defined(__SPE__)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `void`

```

static inline void _write_avx(uint32_t *out, xmm_t Vec) {
  ///////////////////
```

[↑ Back to docs](streamvbyte_c_docs.md)


## W

### `WMMX`

```
    #include <simde/x86/sse4.1.h>
#elif defined(__GNUC__) && defined(__IWMMXT__)
    /* GCC-compatible compiler, targeting ARM with WMMX */
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `was`

```
  ///////////////////
  // was:
  //
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `which`

```
      }
      // extract the highest integer which was stored so far;
      // it will be the "prev" value for the remaining data
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `while`

```
  imax--;
  while (imin + 1 < imax) {
    imid = imin + ((imax - imin) / 2);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `will`

```
      // extract the highest integer which was stored so far;
      // it will be the "prev" value for the remaining data
      prev = (uint32_t)_mm_e...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `with`

```
#elif defined(__aarch64__)
    /* GCC-compatible compiler, targeting ARM with NEON */
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `without`

```

  // Appears feasible to have custom delta per key without slowdown
  //    Data = _mm_add_epi32(Data, ExtraDelta[key]);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `would`

```
  // _mm_stream_si128
  // so any gain specific to _mm_stream_si128 would make comparisons difficult.
  // If the gains
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `write`

```

  *keyPtr = key;  // write last key (no increment needed)
  return dataPtr; // pointer to first unused data byte
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `writes`

```
  if (count == 0)
    return dataPtr; // no reads or writes if no data

```

[↑ Back to docs](streamvbyte_c_docs.md)


## X

### `XLC`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `XMM`

```
#define YMM(x) _mm256_castsi128_si256(x)
#define XMM(y) _mm256_castsi256_si128(y)
#endif // __AVX2__
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `x86`

```
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
    #endif
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `x86intrin`

```
    /* GCC-compatible compiler, targeting x86/x86-64 */
    #include <x86intrin.h>
#elif defined(__aarch64__)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `xmm_t`

```

typedef __m128i xmm_t;

```

[↑ Back to docs](streamvbyte_c_docs.md)


## Y

### `YMM`

```
typedef __m256i ymm_t;
#define YMM(x) _mm256_castsi128_si256(x)
#define XMM(y) _mm256_castsi256_si128(y)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `ymm_t`

```
#ifdef __AVX2__
typedef __m256i ymm_t;
#define YMM(x) _mm256_castsi128_si256(x)
```

[↑ Back to docs](streamvbyte_c_docs.md)


## _

### `__m128i`

```

typedef __m128i xmm_t;

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_decode_avx`

```

static inline xmm_t _decode_avx(uint32_t key,
                                uint8_t *__restrict__ *dataPtrPtr) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_decode_data`

```

static inline uint32_t _decode_data(uint8_t **dataPtrPtr, uint8_t code) {
  uint8_t *dataPtr = *dataPtrPtr;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_encode_data`

```

static inline uint8_t _encode_data(uint32_t val,
                                   uint8_t *__restrict__ *dataPtrPtr) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_encoded_length`

```

static inline uint8_t _encoded_length(uint32_t val) {
  if (val < (1 << 8)) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_extract_from_xmm`

```

static inline uint32_t _extract_from_xmm(xmm_t *PrevHi, xmm_t *PrevLow, int i) {
  static const int indices[] = {0, 0, 0, 0, 1, 1, 1, 1};
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm256_castsi128_si256`

```
typedef __m256i ymm_t;
#define YMM(x) _mm256_castsi128_si256(x)
#define XMM(y) _mm256_castsi256_si128(y)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm256_castsi256_si128`

```
#define YMM(x) _mm256_castsi128_si256(x)
#define XMM(y) _mm256_castsi256_si128(y)
#endif // __AVX2__
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_add_epi32`

```
  Prev = _mm_shuffle_epi32(Prev, BroadcastLastXMM); // [P P P P] (32-bit)
  Vec = _mm_add_epi32(Vec, Add);                    // [A AB BC CD DE FG GH]...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_castsi128_ps`

```
  __m128i tmp = _mm_sub_epi32(*PrevLow, conversion);
  mask = _mm_movemask_ps(_mm_castsi128_ps(_mm_cmplt_epi32(tmp, key4)));
  __m128i *out = PrevLow;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_cmplt_epi32`

```
  __m128i tmp = _mm_sub_epi32(*PrevLow, conversion);
  mask = _mm_movemask_ps(_mm_castsi128_ps(_mm_cmplt_epi32(tmp, key4)));
  __m128i *out = PrevLow;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_cvtepu16_epi32`

```
  Vec = _mm_add_epi32(Vec, Add);      // [A AB ABC ABCD BCDE CDEF DEFG EFGH]
  xmm_t V1 = _mm_cvtepu16_epi32(Vec); // [A AB ABC ABCD] (32-bit)
  V1 = ...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_cvtepu8_epi16`

```

        Data = _mm_cvtepu8_epi16(_mm_lddqu_si128((xmm_t *)(dataPtr)));
        Prev = _write_16bit_avx_d1(out, Data, Prev);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_cvtsi128_si32`

```
  s = __builtin_ctz(mask ^ 15);
  *presult = _mm_cvtsi128_si32(p);

```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_extract_epi32`

```
        // check 8 ints
        if (key <= (uint32_t)_mm_extract_epi32(PrevHi, 3)) {
          int s = find_lower_bound(&PrevHi, &PrevLow, key, presul...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_lddqu_si128`

```

        Data = _mm_cvtepu8_epi16(_mm_lddqu_si128((xmm_t *)(dataPtr)));
        Prev = _write_16bit_avx_d1(out, Data, Prev);
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_loadl_epi64`

```
        Prev = _write_16bit_avx_d1(out + 16, Data, Prev);
        Data = _mm_cvtepu8_epi16(_mm_loadl_epi64((xmm_t *)(dataPtr + 24)));
        _write_1...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_loadu_si128`

```
  uint8_t len = lengthTable[key];
  xmm_t Data = _mm_loadu_si128((xmm_t *)*dataPtrPtr);
  xmm_t Shuf = *(xmm_t *)&shuffleTable[key];
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_movemask_ps`

```
  __m128i tmp = _mm_sub_epi32(*PrevLow, conversion);
  mask = _mm_movemask_ps(_mm_castsi128_ps(_mm_cmplt_epi32(tmp, key4)));
  __m128i *out = PrevLow;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_set1_epi32`

```
  if (keybytes >= 8) {
    xmm_t Prev = _mm_set1_epi32(prev);
    xmm_t Data;
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_shuffle_epi32`

```
  xmm_t Add = _mm_slli_si128(Vec, 2);               // [- A B C D E F G]
  Prev = _mm_shuffle_epi32(Prev, BroadcastLastXMM); // [P P P P] (32-bit)
  V...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_shuffle_epi8`

```
  xmm_t V2 =
      _mm_shuffle_epi8(Vec, High16To32); // [BCDE CDEF DEFG EFGH] (32-bit)
  V2 = _mm_add_epi32(V1, V2); // [PABCDE PABCDEF PABCDEFG PABC...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_slli_si128`

```
  // vec == [A B C D E F G H] (16 bit values)
  xmm_t Add = _mm_slli_si128(Vec, 2);               // [- A B C D E F G]
  Prev = _mm_shuffle_epi32(Prev...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_storeu_si128`

```
  // alignment
  // requirements unlike _mm_storeu_si128. In any case, other codecs do not use
  // _mm_stream_si128
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_stream_si128`

```
  //
  //_mm_stream_si128((xmm_t *)out, Vec);
  //
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_mm_sub_epi32`

```
  __m128i conversion = _mm_set1_epi32(2147483648U);
  __m128i tmp = _mm_sub_epi32(*PrevLow, conversion);
  mask = _mm_movemask_ps(_mm_castsi128_ps(_mm...
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_scan_16bit_avx_d1`

```

static inline void _scan_16bit_avx_d1(xmm_t Vec, xmm_t *PrevHi,
                                      xmm_t *PrevLow) {
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_scan_avx_d1`

```

static inline xmm_t _scan_avx_d1(xmm_t Vec, xmm_t Prev) {
  xmm_t Add = _mm_slli_si128(Vec, 4); // Cycle 1: [- A B C] (already done)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_write_16bit_avx_d1`

```

static inline xmm_t _write_16bit_avx_d1(uint32_t *out, xmm_t Vec, xmm_t Prev) {
  // vec == [A B C D E F G H] (16 bit values)
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_write_avx`

```

static inline void _write_avx(uint32_t *out, xmm_t Vec) {
  ///////////////////
```

[↑ Back to docs](streamvbyte_c_docs.md)

### `_write_avx_d1`

```

static inline xmm_t _write_avx_d1(uint32_t *out, xmm_t Vec, xmm_t Prev) {
  xmm_t Add = _mm_slli_si128(Vec, 4); // Cycle 1: [- A B C] (already done)
```

[↑ Back to docs](streamvbyte_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
