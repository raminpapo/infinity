# Keywords Index: varintdecode.c

**Source:** `third_party/fastpfor/src/varintdecode.c`
**Total Keywords:** 220

---


## A

### `ARM`

```
    #include <intrin.h>
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](varintdecode_c_docs.md)

### `Apache`

```
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
 */
```

[↑ Back to docs](varintdecode_c_docs.md)

### `about`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `ahead`

```
      }
    } while (count + 112 < length); // 112 == 48 + 48 ahead for scanning + up to
                                    // 16 remaining in sig
```

[↑ Back to docs](varintdecode_c_docs.md)

### `align`

```
#if defined(_MSC_VER)
#define DECLARE_ALIGNED(n,t,v) __declspec(align(n)) t v
#elif defined(__GNUC__)
```

[↑ Back to docs](varintdecode_c_docs.md)

### `aligned`

```
#elif defined(__GNUC__)
#define DECLARE_ALIGNED(n,t,v) t __attribute__ ((aligned (n))) v
#endif
```

[↑ Back to docs](varintdecode_c_docs.md)

### `altivec`

```
    /* XLC or GCC-compatible compiler, targeting PowerPC with VMX/VSX */
    #include <altivec.h>
#elif defined(__GNUC__) && defined(__SPE__)
```

[↑ Back to docs](varintdecode_c_docs.md)

### `altmasked_vbyte_read_loop`

```
// len_signed : number of ints we want to decode
size_t altmasked_vbyte_read_loop(const uint8_t *in, uint32_t *out,
                                 i...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `altmasked_vbyte_read_loop_fromcompressedsize`

```
// returns the number of written ints
size_t altmasked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                         ...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `and`

```
/**
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `approach`

```

// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `assumes`

```

// this assumes that there is a value to be read
static int read_int(const uint8_t *in, uint32_t *out) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `availablebytes`

```
  uint64_t sig = 0;
  int availablebytes = 0;
  if (96 < length) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `avoid`

```

    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
```

[↑ Back to docs](varintdecode_c_docs.md)


## B

### `Broken`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `better`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `break`

```
      } else {
        break;
      }
```

[↑ Back to docs](varintdecode_c_docs.md)

### `bytes`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `bytes_consumed`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `bytes_to_decode`

```
    *ints_read = 6;
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _m...
```

[↑ Back to docs](varintdecode_c_docs.md)


## C

### `check`

```
  __m128i shuffle_vector = vectors_sse3[index];
  //	__m128i shuffle_vector = {0, 0};  // speed check: 20% faster at large,
  //less at small
```

[↑ Back to docs](varintdecode_c_docs.md)

### `clearer`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `com`

```
/**
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `combine`

```

static DECLARE_ALIGNED(0x1000, index_bytes_consumed, combined_lookup[])= {
    {0, 6},    {32, 7},   {16, 7},   {118, 6},  {8, 7},    {48, 8},   {82,...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `combined`

```

static DECLARE_ALIGNED(0x1000, index_bytes_consumed, combined_lookup[])= {
    {0, 6},    {32, 7},   {16, 7},   {118, 6},  {8, 7},    {48, 8},   {82,...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `combined_lookup`

```

static DECLARE_ALIGNED(0x1000, index_bytes_consumed, combined_lookup[])= {
    {0, 6},    {32, 7},   {16, 7},   {118, 6},  {8, 7},    {48, 8},   {82,...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `compatible`

```
#if defined(_MSC_VER)
     /* Microsoft C/C++-compatible compiler */
    #if (defined(_M_IX86) || defined(_M_AMD64))
```

[↑ Back to docs](varintdecode_c_docs.md)

### `compiler`

```
#if defined(_MSC_VER)
     /* Microsoft C/C++-compatible compiler */
    #if (defined(_M_IX86) || defined(_M_AMD64))
```

[↑ Back to docs](varintdecode_c_docs.md)

### `const`

```

static DECLARE_ALIGNED(0x1000, const int8_t, vectors[]) = {
    0,  -1, 4,  -1, 1,  -1, 5,  -1, 2,  -1, -1, -1, 3,  -1, -1, -1, // 0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `consumed`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `conversions`

```

    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
```

[↑ Back to docs](varintdecode_c_docs.md)

### `count`

```
  size_t consumed = 0;
  int count;
  for (count = 0; count + 15 < length;) {
```

[↑ Back to docs](varintdecode_c_docs.md)


## D

### `DEBUG`

```

#if DEBUG
#include <stdio.h>
```

[↑ Back to docs](varintdecode_c_docs.md)

### `DECLARE_ALIGNED`

```
#if defined(_MSC_VER)
#define DECLARE_ALIGNED(n,t,v) __declspec(align(n)) t v
#elif defined(__GNUC__)
```

[↑ Back to docs](varintdecode_c_docs.md)

### `data_bits`

```

  __m128i data_bits = _mm_and_si128(initial, _mm_set1_epi8(0x7F));
  __m128i bytes_to_decode = _mm_shuffle_epi8(data_bits, shuffle_vector);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `decode`

```
    *ints_read = 6;
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `define`

```

#if defined(_MSC_VER)
     /* Microsoft C/C++-compatible compiler */
```

[↑ Back to docs](varintdecode_c_docs.md)

### `defined`

```

#if defined(_MSC_VER)
     /* Microsoft C/C++-compatible compiler */
```

[↑ Back to docs](varintdecode_c_docs.md)


## E

### `earliest`

```
        if (sig == 0xFFFFFFFFFFFFFFFF)
          return 0; // fake check to force earliest evaluation

```

[↑ Back to docs](varintdecode_c_docs.md)

### `eaten`

```

    uint64_t eaten =
        masked_vbyte_read_group(in + consumed, out + count, sig, &ints_read);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `elif`

```
    #include <intrin.h>
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](varintdecode_c_docs.md)

### `else`

```
      printf("1");
    else
      printf("0");
```

[↑ Back to docs](varintdecode_c_docs.md)

### `endif`

```
    #include <simde/x86/sse4.1.h>
    #endif
#elif defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
```

[↑ Back to docs](varintdecode_c_docs.md)

### `evaluation`

```
        if (sig == 0xFFFFFFFFFFFFFFFF)
          return 0; // fake check to force earliest evaluation

```

[↑ Back to docs](varintdecode_c_docs.md)

### `excess`

```

    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
```

[↑ Back to docs](varintdecode_c_docs.md)

### `extension`

```

    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
```

[↑ Back to docs](varintdecode_c_docs.md)


## F

### `fake`

```
        if (sig == 0xFFFFFFFFFFFFFFFF)
          return 0; // fake check to force earliest evaluation

```

[↑ Back to docs](varintdecode_c_docs.md)

### `far`

```
  size_t consumed = 0;                    // number of bytes read
  uint64_t count = 0; // how many integers we have read so far

```

[↑ Back to docs](varintdecode_c_docs.md)

### `faster`

```
  __m128i shuffle_vector = vectors_sse3[index];
  //	__m128i shuffle_vector = {0, 0};  // speed check: 20% faster at large,
  //less at small
```

[↑ Back to docs](varintdecode_c_docs.md)

### `for`

```
  int count;
  for (count = 0; count + 15 < length;) {
    int ints_read;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `force`

```

        // seems like this might force the compiler to prioritize shifting sig
        // >>= bytes
```

[↑ Back to docs](varintdecode_c_docs.md)


## G

### `GCC`

```
#elif defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
    /* GCC-compatible compiler, targeting x86/x86-64 */
    #include <x86intrin....
```

[↑ Back to docs](varintdecode_c_docs.md)


## H

### `happening`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `have`

```
  size_t consumed = 0;                    // number of bytes read
  uint64_t count = 0; // how many integers we have read so far

```

[↑ Back to docs](varintdecode_c_docs.md)

### `high`

```
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F));
    __m128i high_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `high_bytes`

```
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F));
    __m128i high_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `high_bytes_shifted`

```
    __m128i high_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x7F00));
    __m128i high_bytes_shifted = _mm_srli_epi16(high_bytes, 1);
    _...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `how`

```
  size_t consumed = 0;                    // number of bytes read
  uint64_t count = 0; // how many integers we have read so far

```

[↑ Back to docs](varintdecode_c_docs.md)


## I

### `Indeed`

```
/**
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `ifdef`

```

#ifdef __AVX2__

```

[↑ Back to docs](varintdecode_c_docs.md)

### `include`

```
    #if (defined(_M_IX86) || defined(_M_AMD64))
    #include <intrin.h>
    #elif defined(_M_ARM64)
```

[↑ Back to docs](varintdecode_c_docs.md)

### `index`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `index_bytes_consumed`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `individually`

```

  // Slightly slower to use combined than to lookup individually?
  // uint64_t consumed = bytes_consumed[low_12_bits];
```

[↑ Back to docs](varintdecode_c_docs.md)

### `initial`

```

  __m128i initial = _mm_lddqu_si128((const __m128i *)in);
  __m128i *const mout = (__m128i *)out;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `initout`

```
  size_t consumed = 0; // number of bytes read
  uint32_t *initout = out;

```

[↑ Back to docs](varintdecode_c_docs.md)

### `input`

```

// inputsize : number of input bytes we want to decode
// returns the number of written ints
```

[↑ Back to docs](varintdecode_c_docs.md)

### `inputsize`

```

// inputsize : number of input bytes we want to decode
// returns the number of written ints
```

[↑ Back to docs](varintdecode_c_docs.md)

### `int`

```
    #if (defined(_M_IX86) || defined(_M_AMD64))
    #include <intrin.h>
    #elif defined(_M_ARM64)
```

[↑ Back to docs](varintdecode_c_docs.md)

### `int8_t`

```
typedef struct index_bytes_consumed {
  uint8_t index;
  uint8_t bytes_consumed;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `integers`

```
  size_t consumed = 0;                    // number of bytes read
  uint64_t count = 0; // how many integers we have read so far

```

[↑ Back to docs](varintdecode_c_docs.md)

### `into`

```
  uint32_t low_12_bits = mask & 0xFFF;
  // combine index and bytes consumed into a single lookup
  index_bytes_consumed combined = combined_lookup[lo...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `intrin`

```
    #if (defined(_M_IX86) || defined(_M_AMD64))
    #include <intrin.h>
    #elif defined(_M_ARM64)
```

[↑ Back to docs](varintdecode_c_docs.md)

### `ints`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)

### `ints_read`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)


## J

### `Jeff`

```

// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {
```

[↑ Back to docs](varintdecode_c_docs.md)


## K

### `Kurz`

```
/**
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
```

[↑ Back to docs](varintdecode_c_docs.md)


## L

### `License`

```
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
 */
```

[↑ Back to docs](varintdecode_c_docs.md)

### `large`

```
  __m128i shuffle_vector = vectors_sse3[index];
  //	__m128i shuffle_vector = {0, 0};  // speed check: 20% faster at large,
  //less at small
```

[↑ Back to docs](varintdecode_c_docs.md)

### `len_signed`

```

// len_signed : number of ints we want to decode
size_t masked_vbyte_read_loop(const uint8_t *in, uint32_t *out,
```

[↑ Back to docs](varintdecode_c_docs.md)

### `length`

```
#ifdef __AVX2__
size_t read_intsAVX2(const uint8_t *in, uint32_t *out, int length) {
  size_t consumed = 0;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `less`

```
  //	__m128i shuffle_vector = {0, 0};  // speed check: 20% faster at large,
  //less at small

```

[↑ Back to docs](varintdecode_c_docs.md)

### `like`

```

        // seems like this might force the compiler to prioritize shifting sig
        // >>= bytes
```

[↑ Back to docs](varintdecode_c_docs.md)

### `llu`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `long`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `lookup`

```

static DECLARE_ALIGNED(0x1000, index_bytes_consumed, combined_lookup[])= {
    {0, 6},    {32, 7},   {16, 7},   {118, 6},  {8, 7},    {48, 8},   {82,...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low`

```
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F)...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low1`

```
#else
    __m128i low1 = _mm_loadu_si128((__m128i *)(in + scanned));
    uint32_t lowSig1 = _mm_movemask_epi8(low1);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low2`

```
    uint32_t lowSig1 = _mm_movemask_epi8(low1);
    __m128i low2 = _mm_loadu_si128((__m128i *)(in + scanned + 16));
    uint32_t lowSig2 = _mm_movemas...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low_12_bits`

```

  uint32_t low_12_bits = mask & 0xFFF;
  // combine index and bytes consumed into a single lookup
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low_byte`

```
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F)...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low_bytes`

```
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F)...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `low_middle`

```
    __m128i high_bytes_shifted = _mm_srli_epi32(high_bytes, 2);
    __m128i low_middle = _mm_or_si128(low_bytes, middle_bytes_shifted);
    __m128i re...
```

[↑ Back to docs](varintdecode_c_docs.md)


## M

### `Microsoft`

```
#if defined(_MSC_VER)
     /* Microsoft C/C++-compatible compiler */
    #if (defined(_M_IX86) || defined(_M_AMD64))
```

[↑ Back to docs](varintdecode_c_docs.md)

### `make`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `many`

```
  size_t consumed = 0;                    // number of bytes read
  uint64_t count = 0; // how many integers we have read so far

```

[↑ Back to docs](varintdecode_c_docs.md)

### `mask`

```

  int mask = _mm_movemask_epi8(initial);
  if (mask == 0) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `mask2`

```
  }
  int mask2 = mask & 0xFFF;
  index_bytes_consumed combined = combined_lookup[mask2];
```

[↑ Back to docs](varintdecode_c_docs.md)

### `masked_vbyte_read_group`

```
// Nate's approach
static uint64_t masked_vbyte_read_group(const uint8_t *in, uint32_t *out,
                                        uint64_t mask, ui...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `masked_vbyte_read_loop`

```
// len_signed : number of ints we want to decode
size_t masked_vbyte_read_loop(const uint8_t *in, uint32_t *out,
                              int len...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `masked_vbyte_read_loop_fromcompressedsize`

```
// returns the number of written ints
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                            ...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `maybe`

```
    _mm_storeu_si128(mout + 1,
                     unpacked_result_b); // maybe faster to write 16 bytes?
    return consumed;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `middle_bytes`

```
        _mm_and_si128(bytes_to_decode, _mm_set1_epi32(0x0000007F));
    __m128i middle_bytes =
        _mm_and_si128(bytes_to_decode, _mm_set1_epi32(0...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `middle_bytes_shifted`

```
        _mm_and_si128(bytes_to_decode, _mm_set1_epi32(0x007F0000));
    __m128i middle_bytes_shifted = _mm_srli_epi32(middle_bytes, 1);
    __m128i hi...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `might`

```

        // seems like this might force the compiler to prioritize shifting sig
        // >>= bytes
```

[↑ Back to docs](varintdecode_c_docs.md)

### `mmintrin`

```
    /* GCC-compatible compiler, targeting ARM with WMMX */
    #include <mmintrin.h>
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `mout`

```
  __m128i initial = _mm_lddqu_si128((const __m128i *)in);
  __m128i *const mout = (__m128i *)out;

```

[↑ Back to docs](varintdecode_c_docs.md)


## N

### `NEON`

```
#elif defined(__aarch64__)
    /* GCC-compatible compiler, targeting ARM with NEON */
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](varintdecode_c_docs.md)

### `Nate`

```

// Nate's approach
static uint64_t masked_vbyte_read_group(const uint8_t *in, uint32_t *out,
```

[↑ Back to docs](varintdecode_c_docs.md)

### `Nathan`

```
/**
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `need`

```

      // need to reload when less than 16 scanned bytes remain in sig
      while (consumed < reload) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `newsig`

```
#ifdef __AVX2__
        uint64_t newsigavx = (uint32_t)_mm256_movemask_epi8(
            _mm256_loadu_si256((__m256i *)(in + availablebytes + consumed...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `newsig2`

```
            _mm_lddqu_si128((const __m128i *)(in + availablebytes + consumed)));
        uint64_t newsig2 = _mm_movemask_epi8(_mm_lddqu_si128(
       ...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `newsigavx`

```
#ifdef __AVX2__
        uint64_t newsigavx = (uint32_t)_mm256_movemask_epi8(
            _mm256_loadu_si256((__m256i *)(in + availablebytes + consumed...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `num`

```
#include <stdio.h>
void print_binary(uint64_t num, uint64_t remaining) {
  if (remaining > 64) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `number`

```

// len_signed : number of ints we want to decode
size_t masked_vbyte_read_loop(const uint8_t *in, uint32_t *out,
```

[↑ Back to docs](varintdecode_c_docs.md)


## O

### `original`

```

// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `out`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)


## P

### `PowerPC`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `packed_result`

```
    __m128i high_bytes_shifted = _mm_srli_epi16(high_bytes, 1);
    __m128i packed_result = _mm_or_si128(low_bytes, high_bytes_shifted);
    __m128i u...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `print_binary`

```
#include <stdio.h>
void print_binary(uint64_t num, uint64_t remaining) {
  if (remaining > 64) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `printf`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `prioritize`

```

        // seems like this might force the compiler to prioritize shifting sig
        // >>= bytes
```

[↑ Back to docs](varintdecode_c_docs.md)

### `problems`

```

    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
```

[↑ Back to docs](varintdecode_c_docs.md)


## R

### `read`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)

### `read_int`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)

### `read_int_group`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)

### `read_ints`

```
#ifdef __AVX2__
size_t read_intsAVX2(const uint8_t *in, uint32_t *out, int length) {
  size_t consumed = 0;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `read_ints_single`

```

size_t read_ints_single(const uint8_t *in, uint32_t *out, int length) {
  size_t consumed = 0;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `recombined`

```
  __m128i shifted_split_bytes = _mm_slli_epi64(split_bytes, 8);
  __m128i recombined = _mm_or_si128(split_bytes, shifted_split_bytes);
  __m128i low_b...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `reload`

```

      uint64_t reload = scanned - 16;
      scanned += 48;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `remain`

```
#include <stdio.h>
void print_binary(uint64_t num, uint64_t remaining) {
  if (remaining > 64) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `remaining`

```
#include <stdio.h>
void print_binary(uint64_t num, uint64_t remaining) {
  if (remaining > 64) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `result`

```
  if (mask == 0) {
    __m128i result;
    result = _mm_cvtepi8_epi32(initial);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `result_evens`

```
  __m128i low_byte = _mm_srli_epi64(bytes_to_decode, 56);
  __m128i result_evens = _mm_or_si128(recombined, low_byte);
  __m128i result = _mm_shuffle_...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `return`

```
    *ints_read = 16;
    return 16;
  }
```

[↑ Back to docs](varintdecode_c_docs.md)

### `returns`

```
// inputsize : number of input bytes we want to decode
// returns the number of written ints
size_t masked_vbyte_read_loop_fromcompressedsize(const ui...
```

[↑ Back to docs](varintdecode_c_docs.md)


## S

### `SPE`

```
    #include <altivec.h>
#elif defined(__GNUC__) && defined(__SPE__)
    /* GCC-compatible compiler, targeting PowerPC with SPE */
```

[↑ Back to docs](varintdecode_c_docs.md)

### `Slightly`

```

  // Slightly slower to use combined than to lookup individually?
  // uint64_t consumed = bytes_consumed[low_12_bits];
```

[↑ Back to docs](varintdecode_c_docs.md)

### `scanned`

```
  if (96 < length) {
    size_t scanned = 0;

```

[↑ Back to docs](varintdecode_c_docs.md)

### `scanning`

```
      }
    } while (count + 112 < length); // 112 == 48 + 48 ahead for scanning + up to
                                    // 16 remaining in sig
```

[↑ Back to docs](varintdecode_c_docs.md)

### `seems`

```

        // seems like this might force the compiler to prioritize shifting sig
        // >>= bytes
```

[↑ Back to docs](varintdecode_c_docs.md)

### `shift`

```
    __m128i high_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x7F00));
    __m128i high_bytes_shifted = _mm_srli_epi16(high_bytes, 1);
    _...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `shifted_split_bytes`

```
      bytes_to_decode, _mm_setr_epi16(128, 64, 32, 16, 128, 64, 32, 16));
  __m128i shifted_split_bytes = _mm_slli_epi64(split_bytes, 8);
  __m128i re...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `shifting`

```

        // seems like this might force the compiler to prioritize shifting sig
        // >>= bytes
```

[↑ Back to docs](varintdecode_c_docs.md)

### `shuffle_vector`

```

  __m128i shuffle_vector = vectors_sse3[index];
  int consumed = combined.bytes_consumed;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `sig`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `sign`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `simde`

```
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
    #endif
```

[↑ Back to docs](varintdecode_c_docs.md)

### `single`

```

size_t read_ints_single(const uint8_t *in, uint32_t *out, int length) {
  size_t consumed = 0;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `size_t`

```
#ifdef __AVX2__
size_t read_intsAVX2(const uint8_t *in, uint32_t *out, int length) {
  size_t consumed = 0;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `slower`

```

  // Slightly slower to use combined than to lookup individually?
  // uint64_t consumed = bytes_consumed[low_12_bits];
```

[↑ Back to docs](varintdecode_c_docs.md)

### `small`

```
  //	__m128i shuffle_vector = {0, 0};  // speed check: 20% faster at large,
  //less at small

```

[↑ Back to docs](varintdecode_c_docs.md)

### `spe`

```
    /* GCC-compatible compiler, targeting PowerPC with SPE */
    #include <spe.h>
#endif
```

[↑ Back to docs](varintdecode_c_docs.md)

### `speed`

```
  __m128i shuffle_vector = vectors_sse3[index];
  //	__m128i shuffle_vector = {0, 0};  // speed check: 20% faster at large,
  //less at small
```

[↑ Back to docs](varintdecode_c_docs.md)

### `split_bytes`

```
  __m128i bytes_to_decode = _mm_shuffle_epi8(data_bits, shuffle_vector);
  __m128i split_bytes = _mm_mullo_epi16(
      bytes_to_decode, _mm_setr_epi1...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `sse4`

```
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
    #endif
```

[↑ Back to docs](varintdecode_c_docs.md)

### `static`

```

static DECLARE_ALIGNED(0x1000, index_bytes_consumed, combined_lookup[])= {
    {0, 6},    {32, 7},   {16, 7},   {118, 6},  {8, 7},    {48, 8},   {82,...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `stdint`

```
#endif
#include <stdint.h>

```

[↑ Back to docs](varintdecode_c_docs.md)

### `stdio`

```
#if DEBUG
#include <stdio.h>
void print_binary(uint64_t num, uint64_t remaining) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `struct`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)


## T

### `targeting`

```
#elif defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
    /* GCC-compatible compiler, targeting x86/x86-64 */
    #include <x86intrin....
```

[↑ Back to docs](varintdecode_c_docs.md)

### `than`

```
/**
 * (c) Indeed.com and Nathan Kurz
 * Apache License 2.0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `that`

```

// this assumes that there is a value to be read
static int read_int(const uint8_t *in, uint32_t *out) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `the`

```

// this assumes that there is a value to be read
static int read_int(const uint8_t *in, uint32_t *out) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `there`

```

// this assumes that there is a value to be read
static int read_int(const uint8_t *in, uint32_t *out) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `think`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `this`

```

// this assumes that there is a value to be read
static int read_int(const uint8_t *in, uint32_t *out) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `typedef`

```

typedef struct index_bytes_consumed {
  uint8_t index;
```

[↑ Back to docs](varintdecode_c_docs.md)


## U

### `uint32_t`

```
// Jeff's original approach
static int read_int_group(const uint8_t *in, uint32_t *out, int *ints_read) {

```

[↑ Back to docs](varintdecode_c_docs.md)

### `uint64_t`

```
// Nate's approach
static uint64_t masked_vbyte_read_group(const uint8_t *in, uint32_t *out,
                                        uint64_t mask, ui...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `uint8_t`

```
typedef struct index_bytes_consumed {
  uint8_t index;
  uint8_t bytes_consumed;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `unpacked_result_a`

```
    __m128i packed_result = _mm_or_si128(low_bytes, high_bytes_shifted);
    __m128i unpacked_result_a =
        _mm_and_si128(packed_result, _mm_set1...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `unpacked_result_b`

```
    _mm_storeu_si128(mout, unpacked_result_a);
    __m128i unpacked_result_b = _mm_srli_epi32(packed_result, 16);
    _mm_storel_epi64(mout + 1, unpac...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `unsigned`

```
  if (remaining > 64) {
    printf(" (Broken remaining: %llu) ", (unsigned long long)remaining);
    remaining = 64;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `use`

```

  // Slightly slower to use combined than to lookup individually?
  // uint64_t consumed = bytes_consumed[low_12_bits];
```

[↑ Back to docs](varintdecode_c_docs.md)


## V

### `VMX`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `VSX`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `value`

```

// this assumes that there is a value to be read
static int read_int(const uint8_t *in, uint32_t *out) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `vec_lookup`

```
  // uint64_t consumed = bytes_consumed[low_12_bits];
  // uint8_t index = vec_lookup[low_12_bits];

```

[↑ Back to docs](varintdecode_c_docs.md)

### `vectors`

```

static DECLARE_ALIGNED(0x1000, const int8_t, vectors[]) = {
    0,  -1, 4,  -1, 1,  -1, 5,  -1, 2,  -1, -1, -1, 3,  -1, -1, -1, // 0
```

[↑ Back to docs](varintdecode_c_docs.md)

### `vectors_sse3`

```

static const __m128i *vectors_sse3 = (const __m128i *)vectors;

```

[↑ Back to docs](varintdecode_c_docs.md)

### `verbosity`

```

    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
```

[↑ Back to docs](varintdecode_c_docs.md)

### `void`

```
#include <stdio.h>
void print_binary(uint64_t num, uint64_t remaining) {
  if (remaining > 64) {
```

[↑ Back to docs](varintdecode_c_docs.md)


## W

### `WMMX`

```
    #include <simde/x86/sse4.1.h>
#elif defined(__GNUC__) && defined(__IWMMXT__)
    /* GCC-compatible compiler, targeting ARM with WMMX */
```

[↑ Back to docs](varintdecode_c_docs.md)

### `want`

```

// len_signed : number of ints we want to decode
size_t masked_vbyte_read_loop(const uint8_t *in, uint32_t *out,
```

[↑ Back to docs](varintdecode_c_docs.md)

### `what`

```
    // excess verbosity to avoid problems with sign extension on conversions
    // better to think about what's happening and make it clearer
    __m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `when`

```

      // need to reload when less than 16 scanned bytes remain in sig
      while (consumed < reload) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `while`

```
      // need to reload when less than 16 scanned bytes remain in sig
      while (consumed < reload) {
        uint64_t ints_read;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `with`

```
#elif defined(__aarch64__)
    /* GCC-compatible compiler, targeting ARM with NEON */
    #include <simde/x86/sse4.1.h>
```

[↑ Back to docs](varintdecode_c_docs.md)

### `write`

```
    _mm_storeu_si128(mout + 1,
                     unpacked_result_b); // maybe faster to write 16 bytes?
    return consumed;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `written`

```
// inputsize : number of input bytes we want to decode
// returns the number of written ints
size_t masked_vbyte_read_loop_fromcompressedsize(const ui...
```

[↑ Back to docs](varintdecode_c_docs.md)


## X

### `XLC`

```
#elif (defined(__GNUC__) || defined(__xlC__)) && (defined(__VEC__) || defined(__ALTIVEC__))
    /* XLC or GCC-compatible compiler, targeting PowerPC w...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `x86`

```
    #elif defined(_M_ARM64)
    #include <simde/x86/sse4.1.h>
    #endif
```

[↑ Back to docs](varintdecode_c_docs.md)

### `x86intrin`

```
    /* GCC-compatible compiler, targeting x86/x86-64 */
    #include <x86intrin.h>

```

[↑ Back to docs](varintdecode_c_docs.md)


## _

### `__m128i`

```

static const __m128i *vectors_sse3 = (const __m128i *)vectors;

```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm256_cvtepi8_epi32`

```
    __m256i result;
    result = _mm256_cvtepi8_epi32(initial);
    initial = _mm_srli_si128(initial, 8);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm256_loadu_si256`

```
#ifdef __AVX2__
    __m256i low = _mm256_loadu_si256((__m256i *)(in + scanned));
    uint32_t lowSig = _mm256_movemask_epi8(low);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm256_movemask_epi8`

```
    __m256i low = _mm256_loadu_si256((__m256i *)(in + scanned));
    uint32_t lowSig = _mm256_movemask_epi8(low);
#else
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm256_storeu_si256`

```
    initial = _mm_srli_si128(initial, 8);
    _mm256_storeu_si256((__m256i *)mout, result);
    result = _mm256_cvtepi8_epi32(initial);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_and_si128`

```
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F)...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_cvtepi8_epi32`

```
    __m128i result;
    result = _mm_cvtepi8_epi32(initial);
    initial = _mm_srli_si128(initial, 4);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_lddqu_si128`

```

  __m128i initial = _mm_lddqu_si128((const __m128i *)in);
  __m128i *const mout = (__m128i *)out;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_loadu_si128`

```
#else
    __m128i low1 = _mm_loadu_si128((__m128i *)(in + scanned));
    uint32_t lowSig1 = _mm_movemask_epi8(low1);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_movemask_epi8`

```

  int mask = _mm_movemask_epi8(initial);
  if (mask == 0) {
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_mullo_epi16`

```
  __m128i bytes_to_decode = _mm_shuffle_epi8(data_bits, shuffle_vector);
  __m128i split_bytes = _mm_mullo_epi16(
      bytes_to_decode, _mm_setr_epi1...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_or_si128`

```
    __m128i high_bytes_shifted = _mm_srli_epi16(high_bytes, 1);
    __m128i packed_result = _mm_or_si128(low_bytes, high_bytes_shifted);
    __m128i u...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_set1_epi16`

```
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x007F)...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_set1_epi32`

```
    __m128i unpacked_result_a =
        _mm_and_si128(packed_result, _mm_set1_epi32(0x0000FFFF));
    _mm_storeu_si128(mout, unpacked_result_a);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_set1_epi8`

```

  __m128i data_bits = _mm_and_si128(initial, _mm_set1_epi8(0x7F));
  __m128i bytes_to_decode = _mm_shuffle_epi8(data_bits, shuffle_vector);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_setr_epi16`

```
  __m128i split_bytes = _mm_mullo_epi16(
      bytes_to_decode, _mm_setr_epi16(128, 64, 32, 16, 128, 64, 32, 16));
  __m128i shifted_split_bytes = _mm...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_setr_epi8`

```
      result_evens,
      _mm_setr_epi8(0, 2, 4, 6, 8, 10, 12, 14, -1, -1, -1, -1, -1, -1, -1, -1));

```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_shuffle_epi8`

```
    *ints_read = 6;
    __m128i bytes_to_decode = _mm_shuffle_epi8(initial, shuffle_vector);
    __m128i low_bytes = _mm_and_si128(bytes_to_decode, _m...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_slli_epi64`

```
      bytes_to_decode, _mm_setr_epi16(128, 64, 32, 16, 128, 64, 32, 16));
  __m128i shifted_split_bytes = _mm_slli_epi64(split_bytes, 8);
  __m128i re...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_srli_epi16`

```
    __m128i high_bytes = _mm_and_si128(bytes_to_decode, _mm_set1_epi16(0x7F00));
    __m128i high_bytes_shifted = _mm_srli_epi16(high_bytes, 1);
    _...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_srli_epi32`

```
    _mm_storeu_si128(mout, unpacked_result_a);
    __m128i unpacked_result_b = _mm_srli_epi32(packed_result, 16);
    _mm_storel_epi64(mout + 1, unpac...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_srli_epi64`

```
  __m128i recombined = _mm_or_si128(split_bytes, shifted_split_bytes);
  __m128i low_byte = _mm_srli_epi64(bytes_to_decode, 56);
  __m128i result_even...
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_srli_si128`

```
    result = _mm_cvtepi8_epi32(initial);
    initial = _mm_srli_si128(initial, 4);
    _mm_storeu_si128(mout, result);
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_storel_epi64`

```
    __m128i unpacked_result_b = _mm_srli_epi32(packed_result, 16);
    _mm_storel_epi64(mout + 1, unpacked_result_b);
    return consumed;
```

[↑ Back to docs](varintdecode_c_docs.md)

### `_mm_storeu_si128`

```
    initial = _mm_srli_si128(initial, 4);
    _mm_storeu_si128(mout, result);
    result = _mm_cvtepi8_epi32(initial);
```

[↑ Back to docs](varintdecode_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
