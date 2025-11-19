# Keywords Index: binaryfusefilter.h

**Source:** `third_party/xor_singleheader/include/binaryfusefilter.h`
**Total Keywords:** 302

---


## A

### `Adapted`

```
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
  // Adapted from:
  //  https://stackoverflow.com/a/51587262
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `Add`

```
    uint32_t Qsize = 0;
    // Add sets with one key to the queue.
    for (uint32_t i = 0; i < capacity; i++) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `ArrayLength`

```
  uint32_t SegmentCountLength;
  uint32_t ArrayLength;
  uint8_t *Fingerprints;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `about`

```

  // low half (which we don't care about, but here it is)
  // (middle << 32) | (uint32_t) p00;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `accumulate`

```
  /*
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `adapted`

```

// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `addition`

```

    // End of key addition
    uint32_t Qsize = 0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `affect`

```
  // These parameters are very sensitive. Replacing 'floor' by 'round' can
  // substantially affect the construction time.
  if (arity == 3) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `after`

```
// The output will be reallocated, so the caller should call binary_fuse16_free(filter) before
// if the filter was already allocated. The caller need...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `algorithm`

```
// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
// The caller is respons...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `allocate`

```

// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `allocated`

```
// deserialize a filter from a buffer, returns true on success, false on failure.
// The output will be reallocated, so the caller should call binary_...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `alone`

```
  uint32_t capacity = filter->ArrayLength;
  uint32_t *alone = (uint32_t *)malloc(capacity * sizeof(uint32_t));
  uint8_t *t2count = (uint8_t *)calloc...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `already`

```
// The output will be reallocated, so the caller should call binary_fuse16_free(filter) before
// if the filter was already allocated. The caller need...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `also`

```
}
#elif defined(_M_IA64)  // also MSVC
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `alternative`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `always`

```
#define XOR_MAX_ITERATIONS                                                     \
  100 // probability of success should always be > 0.5 so 100 iterati...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `ans`

```
  uint64_t hi = binary_fuse_mulhi(hash, filter->SegmentCountLength);
  binary_hashes_t ans;
  ans.h0 = (uint32_t)hi;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `are`

```

  // low half (which we don't care about, but here it is)
  // (middle << 32) | (uint32_t) p00;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `arity`

```

static inline uint32_t binary_fuse_calculate_segment_length(uint32_t arity,
                                                             uint32_t siz...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## B

### `BINARYFUSEFILTER_H`

```
#ifndef BINARYFUSEFILTER_H
#define BINARYFUSEFILTER_H
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `before`

```
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For best performance, the caller should ensure that there are n...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `below`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `best`

```
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For best performance, the caller should ensure that there are n...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_allocate`

```
// size should be at least 2.
static inline bool binary_fuse16_allocate(uint32_t size,
                                         binary_fuse16_t *filte...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_contain`

```
// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse16_contain(uint64_t key,
                                 ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_deserialize`

```
// Native endianess only.
static inline bool binary_fuse16_deserialize(binary_fuse16_t * filter, const char *buffer) {
  memcpy(&filter->Seed, buffer,...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_fingerprint`

```

static inline uint64_t binary_fuse16_fingerprint(uint64_t hash) {
  return hash ^ (hash >> 32);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_free`

```
// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse16_free(filter)
// size should be a...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_hash`

```

static inline binary_hashes_t binary_fuse16_hash_batch(uint64_t hash,
                                        const binary_fuse16_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_hash_batch`

```

static inline binary_hashes_t binary_fuse16_hash_batch(uint64_t hash,
                                        const binary_fuse16_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_populate`

```
// many duplicated keys.
static inline bool binary_fuse16_populate(uint64_t *keys, uint32_t size,
                           binary_fuse16_t *filter) ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_s`

```

typedef struct binary_fuse16_s {
  uint64_t Seed;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_serialization_bytes`

```

static inline size_t binary_fuse16_serialization_bytes(binary_fuse16_t *filter) {
  return sizeof(filter->Seed) + sizeof(filter->SegmentLength) +
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_serialize`

```
// Native endianess only.
static inline void binary_fuse16_serialize(const binary_fuse16_t *filter, char *buffer) {
  memcpy(buffer, &filter->Seed, si...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_size_in_bytes`

```
// report memory usage
static inline size_t binary_fuse16_size_in_bytes(const binary_fuse16_t *filter) {
  return filter->ArrayLength * sizeof(uint16_...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse16_t`

```
  uint16_t *Fingerprints;
} binary_fuse16_t;

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_allocate`

```
// size should be at least 2.
static inline bool binary_fuse8_allocate(uint32_t size,
                                         binary_fuse8_t *filter)...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_contain`

```
// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse8_contain(uint64_t key,
                                  ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_deserialize`

```
// Native endianess only.
static inline bool binary_fuse8_deserialize(binary_fuse8_t * filter, const char *buffer) {
  memcpy(&filter->Seed, buffer, s...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_fingerprint`

```
}
static inline uint64_t binary_fuse8_fingerprint(uint64_t hash) {
  return hash ^ (hash >> 32);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_free`

```
// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
// size should be at...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_hash`

```

static inline binary_hashes_t binary_fuse8_hash_batch(uint64_t hash,
                                        const binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_hash_batch`

```

static inline binary_hashes_t binary_fuse8_hash_batch(uint64_t hash,
                                        const binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_populate`

```
// many duplicated keys.
static inline bool binary_fuse8_populate(uint64_t *keys, uint32_t size,
                           binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_s`

```

typedef struct binary_fuse8_s {
  uint64_t Seed;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_serialization_bytes`

```

static inline size_t binary_fuse8_serialization_bytes(const binary_fuse8_t *filter) {
  return sizeof(filter->Seed) + sizeof(filter->SegmentLength) +
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_serialize`

```
// Native endianess only.
static inline void binary_fuse8_serialize(const binary_fuse8_t *filter, char *buffer) {
  memcpy(buffer, &filter->Seed, size...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_size_in_bytes`

```
// report memory usage
static inline size_t binary_fuse8_size_in_bytes(const binary_fuse8_t *filter) {
  return filter->ArrayLength * sizeof(uint8_t) ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse8_t`

```
  uint8_t *Fingerprints;
} binary_fuse8_t;

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_calculate_segment_length`

```

static inline uint32_t binary_fuse_calculate_segment_length(uint32_t arity,
                                                             uint32_t siz...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_calculate_size_factor`

```

static inline double binary_fuse_calculate_size_factor(uint32_t arity,
                                                        uint32_t size) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_cmpfunc`

```

static int binary_fuse_cmpfunc(const void * a, const void * b) {
   return ( *(const uint64_t*)a - *(const uint64_t*)b );
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_max`

```

static inline double binary_fuse_max(double a, double b) {
  if (a < b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_mix_split`

```
}
static inline uint64_t binary_fuse_mix_split(uint64_t key, uint64_t seed) {
  return binary_fuse_murmur64(key + seed);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_mod3`

```

static inline uint8_t binary_fuse_mod3(uint8_t x) {
    return x > 2 ? x - 3 : x;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_mulhi`

```
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
  ret...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_murmur64`

```
 ***/
static inline uint64_t binary_fuse_murmur64(uint64_t h) {
  h ^= h >> 33;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_reduce`

```
}
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reduct...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_rng_splitmix64`

```
// returns random number, modifies the seed
static inline uint64_t binary_fuse_rng_splitmix64(uint64_t *seed) {
  uint64_t z = (*seed += UINT64_C(0x9E...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_rotl64`

```
}
static inline uint64_t binary_fuse_rotl64(uint64_t n, unsigned int c) {
  return (n << (c & 63)) | (n >> ((-c) & 63));
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_fuse_sort_and_remove_dup`

```

static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_hashes_s`

```

typedef struct binary_hashes_s {
  uint32_t h0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `binary_hashes_t`

```
  uint32_t h2;
} binary_hashes_t;

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `bit`

```

  // 64-bit product + two 32-bit values
  const uint64_t middle = p10 + (p00 >> 32) + (uint32_t) p01;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `bits`

```
    h += index * filter->SegmentLength;
    // keep the lower 36 bits
    uint64_t hh = hash & ((1UL << 36) - 1);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `block`

```

  uint32_t blockBits = 1;
  while (((uint32_t)1 << blockBits) < filter->SegmentCount) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `blog`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `bool`

```
#include <math.h>
#include <stdbool.h>
#include <stddef.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `break`

```
      size = stacksize;
      break;
    } else if(duplicates > 0) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `buffer`

```

// serialize a filter to a buffer, the buffer should have a capacity of at least
// binary_fuse16_serialization_bytes(filter) bytes.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `but`

```

  // low half (which we don't care about, but here it is)
  // (middle << 32) | (uint32_t) p00;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `bytes`

```
// report memory usage
static inline size_t binary_fuse8_size_in_bytes(const binary_fuse8_t *filter) {
  return filter->ArrayLength * sizeof(uint8_t) ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## C

### `Construct`

```

// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `call`

```
// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
// size should be at...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `caller`

```
// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
// size should be at...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `calling`

```
// The algorithm fails when there is insufficient memory.
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For b...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `calloc`

```
  filter->Seed = binary_fuse_rng_splitmix64(&rng_counter);
  uint64_t *reverseOrder = (uint64_t *)calloc((size + 1), sizeof(uint64_t));
  uint32_t cap...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `can`

```
  /*
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `cannot`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `capacity`

```

// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `care`

```

  // low half (which we don't care about, but here it is)
  // (middle << 32) | (uint32_t) p00;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `cases`

```
      // important : i * size would overflow as a 32-bit number in some
      // cases.
      startPos[i] = ((uint64_t)i * size) >> blockBits;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `char`

```
// Native endianess only.
static inline void binary_fuse16_serialize(const binary_fuse16_t *filter, char *buffer) {
  memcpy(buffer, &filter->Seed, si...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `clang`

```
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
static inline uint64_t binary_f...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `com`

```
// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `compilers`

```
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
static inline uint64_t binary_f...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `const`

```

static int binary_fuse_cmpfunc(const void * a, const void * b) {
   return ( *(const uint64_t*)a - *(const uint64_t*)b );
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `construction`

```
  // These parameters are very sensitive. Replacing 'floor' by 'round' can
  // substantially affect the construction time.
  if (arity == 3) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `containing`

```

// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `continue`

```
      filter->Seed = binary_fuse_rng_splitmix64(&rng_counter);
      continue;
    }
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `corrupts`

```
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cosmic ray corrupts your system)
      memse...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `cosmic`

```
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cosmic ray corrupts your system)
      memse...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## D

### `decent`

```
/**
 * We need a decent random number generator.
 **/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `define`

```
#ifndef BINARYFUSEFILTER_H
#define BINARYFUSEFILTER_H
#include <math.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `defined`

```
}
#elif defined(_M_X64) || defined(_MARM64)   // MSVC
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `deserialize`

```

// deserialize a filter from a buffer, returns true on success, false on failure.
// The output will be reallocated, so the caller should call binary...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `don`

```

  // low half (which we don't care about, but here it is)
  // (middle << 32) | (uint32_t) p00;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `double`

```
  if (arity == 3) {
    return ((uint32_t)1) << (int)(floor(log((double)(size)) / log(3.33) + 2.25));
  } else if (arity == 4) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `duplicated`

```
// before. For best performance, the caller should ensure that there are not too
// many duplicated keys.
static inline bool binary_fuse8_populate(uin...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `duplicates`

```
    int error = 0;
    uint32_t duplicates = 0;
    for (uint32_t i = 0; i < size; i++) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## E

### `End`

```

    // End of key addition
    uint32_t Qsize = 0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `elements`

```

// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `elif`

```
}
#elif defined(_M_X64) || defined(_MARM64)   // MSVC
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `else`

```
}
#else  // portable implementation using uint64_t
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `endianess`

```
// binary_fuse16_serialization_bytes(filter) bytes.
// Native endianess only.
static inline void binary_fuse16_serialize(const binary_fuse16_t *filter...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `endif`

```
      // highly unlikely
#endif

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `enough`

```

// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `ensure`

```
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For best performance, the caller should ensure that there are n...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `error`

```
    }
    int error = 0;
    uint32_t duplicates = 0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## F

### `Fingerprints`

```
  uint32_t ArrayLength;
  uint8_t *Fingerprints;
} binary_fuse8_t;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `For`

```
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For best performance, the caller should ensure that there are n...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `fails`

```
// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
// The caller is respons...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `failure`

```

// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `false`

```

// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse8_contain(uint64_t key,
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `fast`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `few`

```
/**
 * We start with a few utilities.
 ***/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `filter`

```
static inline binary_hashes_t binary_fuse8_hash_batch(uint64_t hash,
                                        const binary_fuse8_t *filter) {
  uint64_...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `floor`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `for`

```
  size_t j = 1;
  for(size_t i = 1; i < length; i++) {
    if(keys[i] != keys[i-1]) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `found`

```
        h012[4] = h012[1];
        uint8_t found = t2count[index] & 3;
        reverseH[stacksize] = found;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `free`

```
// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
// size should be at...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `from`

```

// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `fuse16`

```
//////////////////
// fuse16
//////////////////
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## G

### `gcc`

```
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
static inline uint64_t binary_f...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `generator`

```
/**
 * We need a decent random number generator.
 **/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## H

### `HIGH`

```
             01
        + 11 11        HIGH PART
        -------------
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `h012`

```
  uint32_t *startPos = (uint32_t *)malloc((1 << blockBits) * sizeof(uint32_t));
  uint32_t h012[5];

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `half`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `happening`

```
    if (loop + 1 > XOR_MAX_ITERATIONS) {
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cos...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `hash`

```
}
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reduct...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `hashes`

```

typedef struct binary_hashes_s {
  uint32_t h0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `have`

```

// serialize a filter to a buffer, the buffer should have a capacity of at least
// binary_fuse16_serialization_bytes(filter) bytes.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `here`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `high`

```
  100 // probability of success should always be > 0.5 so 100 iterations is
      // highly unlikely
#endif
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `highly`

```
  100 // probability of success should always be > 0.5 so 100 iterations is
      // highly unlikely
#endif
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `http`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `https`

```
// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## I

### `ifdef`

```

// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `ifdefs`

```

// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `ifndef`

```
#ifndef BINARYFUSEFILTER_H
#define BINARYFUSEFILTER_H
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `implementation`

```
}
#else  // portable implementation using uint64_t
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `implementing`

```
  /*
        This is implementing schoolbook multiplication:

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `important`

```
    for (uint32_t i = 0; i < block; i++) {
      // important : i * size would overflow as a 32-bit number in some
      // cases.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `include`

```
#define BINARYFUSEFILTER_H
#include <math.h>
#include <stdbool.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `index`

```

static inline uint32_t binary_fuse8_hash(int index, uint64_t hash,
                                        const binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `inline`

```
 ***/
static inline uint64_t binary_fuse_murmur64(uint64_t h) {
  h ^= h >> 33;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `input`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `insert`

```
  for (uint32_t i = size - 1; i < size; i--) {
    // the hash of the key we insert next
    uint64_t hash = reverseOrder[i];
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `insufficient`

```
// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
// The caller is respons...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `int`

```
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `iterations`

```
#define XOR_MAX_ITERATIONS                                                     \
  100 // probability of success should always be > 0.5 so 100 iterati...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## K

### `keep`

```
    h += index * filter->SegmentLength;
    // keep the lower 36 bits
    uint64_t hh = hash & ((1UL << 36) - 1);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `key`

```

static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `keys`

```

static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## L

### `LOW`

```
        -------------
                   00  LOW PART
        -------------
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `least`

```
// caller is responsible to call binary_fuse8_free(filter)
// size should be at least 2.
static inline bool binary_fuse8_allocate(uint32_t size,
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `lemire`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `length`

```

static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `log`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `loop`

```
  reverseOrder[size] = 1;
  for (int loop = 0; true; ++loop) {
    if (loop + 1 > XOR_MAX_ITERATIONS) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `low`

```
// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `lower`

```
    h += index * filter->SegmentLength;
    // keep the lower 36 bits
    uint64_t hh = hash & ((1UL << 36) - 1);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## M

### `MIDDLE`

```
                00
             10 10     MIDDLE PART
        +       01
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `MSVC`

```
}
#elif defined(_M_X64) || defined(_MARM64)   // MSVC
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `Max`

```

    Max 32-bit value is 2^32 - 1.
    PSum = (2^32-1) * (2^32-1) + (2^32-1) + (2^32-1)
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `malloc`

```
  filter->SegmentCountLength = filter->SegmentCount * filter->SegmentLength;
  filter->Fingerprints = (uint8_t*)malloc(filter->ArrayLength);
  return ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `many`

```
// before. For best performance, the caller should ensure that there are not too
// many duplicated keys.
static inline bool binary_fuse8_populate(uin...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `maskblock`

```

    uint64_t maskblock = block - 1;
    for (uint32_t i = 0; i < size; i++) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `math`

```
#define BINARYFUSEFILTER_H
#include <math.h>
#include <stdbool.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `memcpy`

```
static inline void binary_fuse16_serialize(const binary_fuse16_t *filter, char *buffer) {
  memcpy(buffer, &filter->Seed, sizeof(filter->Seed));
  buf...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `memory`

```

// report memory usage
static inline size_t binary_fuse8_size_in_bytes(const binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `memset`

```
      // the cosmic-ray probability (i.e., a cosmic ray corrupts your system)
      memset(filter->Fingerprints, ~0, filter->ArrayLength);
      free(...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `middle`

```
  // 64-bit product + two 32-bit values
  const uint64_t middle = p10 + (p00 >> 32) + (uint32_t) p01;

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `modifies`

```

// returns random number, modifies the seed
static inline uint64_t binary_fuse_rng_splitmix64(uint64_t *seed) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `modulo`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `more`

```
  /*
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `multiplication`

```
  /*
        This is implementing schoolbook multiplication:

```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## N

### `NULL`

```
  filter->Fingerprints = (uint8_t*)malloc(filter->ArrayLength);
  return filter->Fingerprints != NULL;
}
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `Native`

```
// binary_fuse16_serialization_bytes(filter) bytes.
// Native endianess only.
static inline void binary_fuse16_serialize(const binary_fuse16_t *filter...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `need`

```
/**
 * We need a decent random number generator.
 **/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `needs`

```
// The output will be reallocated, so the caller should call binary_fuse16_free(filter) before
// if the filter was already allocated. The caller need...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `next`

```
  for (uint32_t i = size - 1; i < size; i--) {
    // the hash of the key we insert next
    uint64_t hash = reverseOrder[i];
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `not`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `number`

```
/**
 * We need a decent random number generator.
 **/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## O

### `one`

```
  uint32_t capacity = filter->ArrayLength;
  uint32_t *alone = (uint32_t *)malloc(capacity * sizeof(uint32_t));
  uint8_t *t2count = (uint8_t *)calloc...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `only`

```
// binary_fuse16_serialization_bytes(filter) bytes.
// Native endianess only.
static inline void binary_fuse16_serialize(const binary_fuse16_t *filter...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `other_index1`

```
        stacksize++;
        uint32_t other_index1 = h012[found + 1];
        alone[Qsize] = other_index1;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `other_index2`

```

        uint32_t other_index2 = h012[found + 2];
        alone[Qsize] = other_index2;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `output`

```
// deserialize a filter from a buffer, returns true on success, false on failure.
// The output will be reallocated, so the caller should call binary_...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `overflow`

```
// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `overflowing`

```
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:

```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## P

### `PART`

```
        -------------
                   00  LOW PART
        -------------
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `PSum`

```
    Max 32-bit value is 2^32 - 1.
    PSum = (2^32-1) * (2^32-1) + (2^32-1) + (2^32-1)
         = 2^64 - 2^32 - 2^32 + 1 + 2^32 - 1 + 2^32 - 1
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `Proof`

```
  /*
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `p00`

```
  const uint64_t p10 = a1 * b0;
  const uint64_t p00 = a0 * b0;

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `p01`

```
  const uint64_t p11 = a1 * b1;
  const uint64_t p01 = a0 * b1;
  const uint64_t p10 = a1 * b0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `p10`

```
  const uint64_t p01 = a0 * b1;
  const uint64_t p10 = a1 * b0;
  const uint64_t p00 = a0 * b0;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `p11`

```
  const uint64_t b1 = b >> 32;
  const uint64_t p11 = a1 * b1;
  const uint64_t p01 = a0 * b1;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `parameters`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `performance`

```
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For best performance, the caller should ensure that there are n...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `portable`

```
}
#else  // portable implementation using uint64_t
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `positive`

```

// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse8_contain(uint64_t key,
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `probability`

```
#define XOR_MAX_ITERATIONS                                                     \
  100 // probability of success should always be > 0.5 so 100 iterati...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `product`

```

  // 64-bit product + two 32-bit values
  const uint64_t middle = p10 + (p00 >> 32) + (uint32_t) p01;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `products`

```
  /*
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## Q

### `Qsize`

```
    // End of key addition
    uint32_t Qsize = 0;
    // Add sets with one key to the queue.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `qsort`

```
static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
  size_t ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `queue`

```
    uint32_t Qsize = 0;
    // Add sets with one key to the queue.
    for (uint32_t i = 0; i < capacity; i++) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## R

### `Replacing`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `Report`

```

// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse8_contain(uint64_t key,
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `random`

```
/**
 * We need a decent random number generator.
 **/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `rate`

```

// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse8_contain(uint64_t key,
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `ray`

```
  uint32_t SegmentCountLength;
  uint32_t ArrayLength;
  uint8_t *Fingerprints;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `read`

```
// The output will be reallocated, so the caller should call binary_fuse16_free(filter) before
// if the filter was already allocated. The caller need...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `reallocated`

```
// deserialize a filter from a buffer, returns true on success, false on failure.
// The output will be reallocated, so the caller should call binary_...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `reduction`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `regardless`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `release`

```

// release memory
static inline void binary_fuse8_free(binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `report`

```

// report memory usage
static inline size_t binary_fuse8_size_in_bytes(const binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `responsable`

```
// The algorithm fails when there is insufficient memory.
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For b...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `responsible`

```
// allocate enough capacity for a set containing up to 'size' elements
// caller is responsible to call binary_fuse8_free(filter)
// size should be at...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `return`

```
static int binary_fuse_cmpfunc(const void * a, const void * b) {
   return ( *(const uint64_t*)a - *(const uint64_t*)b );
}
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `returns`

```

// returns random number, modifies the seed
static inline uint64_t binary_fuse_rng_splitmix64(uint64_t *seed) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `right`

```
    uint64_t hh = hash & ((1UL << 36) - 1);
    // index 0: right shift by 36; index 1: right shift by 18; index 2: no shift
    h ^= (size_t)((hh >> ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `rng_counter`

```
                           binary_fuse8_t *filter) {
  uint64_t rng_counter = 0x726b2b9d438b9d4d;
  filter->Seed = binary_fuse_rng_splitmix64(&rng_cou...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `round`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## S

### `Seed`

```
typedef struct binary_fuse8_s {
  uint64_t Seed;
  uint32_t SegmentLength;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `SegmentCount`

```
  uint32_t SegmentLengthMask;
  uint32_t SegmentCount;
  uint32_t SegmentCountLength;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `SegmentCountLength`

```
  uint32_t SegmentCount;
  uint32_t SegmentCountLength;
  uint32_t ArrayLength;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `SegmentLength`

```
  uint64_t Seed;
  uint32_t SegmentLength;
  uint32_t SegmentLengthMask;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `SegmentLengthMask`

```
  uint32_t SegmentLength;
  uint32_t SegmentLengthMask;
  uint32_t SegmentCount;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `schoolbook`

```
  /*
        This is implementing schoolbook multiplication:

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `seed`

```
}
static inline uint64_t binary_fuse_mix_split(uint64_t key, uint64_t seed) {
  return binary_fuse_murmur64(key + seed);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `segment_index`

```
      uint64_t hash = binary_fuse_murmur64(keys[i] + filter->Seed);
      uint64_t segment_index = hash >> (64 - blockBits);
      while (reverseOrder...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `sensitive`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `serialize`

```

// serialize a filter to a buffer, the buffer should have a capacity of at least
// binary_fuse16_serialization_bytes(filter) bytes.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `set`

```

// Report if the key is in the set, with false positive rate.
static inline bool binary_fuse8_contain(uint64_t key,
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `sets`

```
    uint32_t Qsize = 0;
    // Add sets with one key to the queue.
    for (uint32_t i = 0; i < capacity; i++) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `shift`

```
    uint64_t hh = hash & ((1UL << 36) - 1);
    // index 0: right shift by 36; index 1: right shift by 18; index 2: no shift
    h ^= (size_t)((hh >> ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `should`

```
#define XOR_MAX_ITERATIONS                                                     \
  100 // probability of success should always be > 0.5 so 100 iterati...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `size`

```

static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `size_t`

```

static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `sizeof`

```
static size_t binary_fuse_sort_and_remove_dup(uint64_t* keys, size_t length) {
  qsort(keys, length, sizeof(uint64_t), binary_fuse_cmpfunc);
  size_t ...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `some`

```
    for (uint32_t i = 0; i < block; i++) {
      // important : i * size would overflow as a 32-bit number in some
      // cases.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stackoverflow`

```
// #ifdefs adapted from:
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stacksize`

```
    }
    uint32_t stacksize = 0;
    while (Qsize > 0) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `start`

```
/**
 * We start with a few utilities.
 ***/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `static`

```

static int binary_fuse_cmpfunc(const void * a, const void * b) {
   return ( *(const uint64_t*)a - *(const uint64_t*)b );
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stdbool`

```
#include <math.h>
#include <stdbool.h>
#include <stddef.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stddef`

```
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stdint`

```
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stdio`

```
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `stdlib`

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `string`

```
#include <stdlib.h>
#include <string.h>
#ifndef XOR_MAX_ITERATIONS
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `struct`

```

typedef struct binary_fuse8_s {
  uint64_t Seed;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `substantially`

```
  // These parameters are very sensitive. Replacing 'floor' by 'round' can
  // substantially affect the construction time.
  if (arity == 3) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `success`

```
#define XOR_MAX_ITERATIONS                                                     \
  100 // probability of success should always be > 0.5 so 100 iterati...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `supporting`

```
//  https://stackoverflow.com/a/50958815
#ifdef __SIZEOF_INT128__  // compilers supporting __uint128, e.g., gcc, clang
static inline uint64_t binary_f...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `system`

```
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cosmic ray corrupts your system)
      memse...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## T

### `The`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `Therefore`

```
         = 2^64 - 1
    Therefore the high half below cannot overflow regardless of input.
  */
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `These`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `This`

```
  /*
        This is implementing schoolbook multiplication:

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `t2count`

```
  uint32_t *alone = (uint32_t *)malloc(capacity * sizeof(uint32_t));
  uint8_t *t2count = (uint8_t *)calloc(capacity, sizeof(uint8_t));
  uint8_t *rev...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `t2hash`

```
  uint8_t *reverseH = (uint8_t *)malloc(size * sizeof(uint8_t));
  uint64_t *t2hash = (uint64_t *)calloc(capacity, sizeof(uint64_t));

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `than`

```
    if (loop + 1 > XOR_MAX_ITERATIONS) {
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cos...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `that`

```
  /*
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `the`

```
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reductio...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `there`

```
// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
// The caller is respons...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `this`

```
    if (loop + 1 > XOR_MAX_ITERATIONS) {
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cos...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `time`

```
  // These parameters are very sensitive. Replacing 'floor' by 'round' can
  // substantially affect the construction time.
  if (arity == 3) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `too`

```
// The caller is responsable for calling binary_fuse8_allocate(size,filter)
// before. For best performance, the caller should ensure that there are n...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `true`

```

// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `two`

```

  // 64-bit product + two 32-bit values
  const uint64_t middle = p10 + (p00 >> 32) + (uint32_t) p01;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `typedef`

```

typedef struct binary_fuse8_s {
  uint64_t Seed;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## U

### `UINT64_C`

```
  h ^= h >> 33;
  h *= UINT64_C(0xff51afd7ed558ccd);
  h ^= h >> 33;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `uint16_t`

```
  uint32_t ArrayLength;
  uint16_t *Fingerprints;
} binary_fuse16_t;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `uint32_t`

```
}
static inline uint32_t binary_fuse_reduce(uint32_t hash, uint32_t n) {
  // http://lemire.me/blog/2016/06/27/a-fast-alternative-to-the-modulo-reduct...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `uint64_t`

```
static int binary_fuse_cmpfunc(const void * a, const void * b) {
   return ( *(const uint64_t*)a - *(const uint64_t*)b );
}
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `uint8_t`

```
  uint32_t ArrayLength;
  uint8_t *Fingerprints;
} binary_fuse8_t;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `unlikely`

```
  100 // probability of success should always be > 0.5 so 100 iterations is
      // highly unlikely
#endif
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `unsigned`

```
}
static inline uint64_t binary_fuse_rotl64(uint64_t n, unsigned int c) {
  return (n << (c & 63)) | (n >> ((-c) & 63));
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `usage`

```

// report memory usage
static inline size_t binary_fuse8_size_in_bytes(const binary_fuse8_t *filter) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `using`

```
}
#else  // portable implementation using uint64_t
static inline uint64_t binary_fuse_mulhi(uint64_t a, uint64_t b) {
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `utilities`

```
/**
 * We start with a few utilities.
 ***/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## V

### `value`

```

  // 64-bit product + two 32-bit values
  const uint64_t middle = p10 + (p00 >> 32) + (uint32_t) p01;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `values`

```

  // 64-bit product + two 32-bit values
  const uint64_t middle = p10 + (p00 >> 32) + (uint32_t) p01;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `very`

```
                                                             uint32_t size) {
  // These parameters are very sensitive. Replacing 'floor' by 'round' c...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `void`

```

static int binary_fuse_cmpfunc(const void * a, const void * b) {
   return ( *(const uint64_t*)a - *(const uint64_t*)b );
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## W

### `was`

```
// The output will be reallocated, so the caller should call binary_fuse16_free(filter) before
// if the filter was already allocated. The caller need...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `when`

```
// Construct the filter, returns true on success, false on failure.
// The algorithm fails when there is insufficient memory.
// The caller is respons...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `which`

```

  // low half (which we don't care about, but here it is)
  // (middle << 32) | (uint32_t) p00;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `while`

```
  uint32_t blockBits = 1;
  while (((uint32_t)1 << blockBits) < filter->SegmentCount) {
    blockBits += 1;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `will`

```
// deserialize a filter from a buffer, returns true on success, false on failure.
// The output will be reallocated, so the caller should call binary_...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `with`

```
/**
 * We start with a few utilities.
 ***/
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `without`

```
    Proof that 64-bit products can accumulate two more 32-bit values
    without overflowing:

```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `would`

```
    for (uint32_t i = 0; i < block; i++) {
      // important : i * size would overflow as a 32-bit number in some
      // cases.
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## X

### `XOR_MAX_ITERATIONS`

```
#include <string.h>
#ifndef XOR_MAX_ITERATIONS
#define XOR_MAX_ITERATIONS                                                     \
```

[↑ Back to docs](binaryfusefilter_h_docs.md)

### `xor2`

```
    uint64_t hash = reverseOrder[i];
    uint8_t xor2 = binary_fuse8_fingerprint(hash);
    uint8_t found = reverseH[i];
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## Y

### `your`

```
      // The probability of this happening is lower than the
      // the cosmic-ray probability (i.e., a cosmic ray corrupts your system)
      memse...
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


## _

### `_umul128`

```
  unsigned __int64 hi;
  (void) _umul128(a, b, &hi);
  return hi;
```

[↑ Back to docs](binaryfusefilter_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
