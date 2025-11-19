# Keywords Index: pgm_index_variants.hpp

**Source:** `third_party/pgm/include/pgm/pgm_index_variants.hpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Allocate`

```

        // Allocate the top-level table
        auto log_segments = (size_t) BIT_WIDTH(segments.size());
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ApproxPos`

```
     */
    ApproxPos search(const K &key) const {
        auto k = std::max(first_key, key);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `access`

```
    std::vector<value_type> knn(const value_type &p, uint32_t k){
        // to access coordinate of point dynamically
        using swallow = int[];
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `accum`

```
    size_t size_in_bytes() const {
        size_t accum = 0;
        for (auto &l : levels)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `actual_top_level_size`

```
        // Compute the size of the partitioned universe
        size_t actual_top_level_size = TopLevelSize + 2;
        if constexpr (pow_two_top_lev...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `advance`

```

        void advance() {
            ++it;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `algorithm`

```
#include <sys/stat.h>
#include <algorithm>
#include <cerrno>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `allocated`

```
 * @tparam Epsilon controls the size of the returned search range
 * @tparam TopLevelSize the number of cells allocated for the top-level table
 * @tp...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `allows`

```
 * of size @p TopLevelSize stores the position of the first segment in each bucket. The @p TopLevelBitSize template
 * argument allows to specify the ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ans`

```

        // get 2k points around zp to make temporary answer
        auto zp = encode(p);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `answer`

```

        // get 2k points around zp to make temporary answer
        auto zp = encode(p);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `apply`

```
        std::for_each(first, last, [&](const auto &x) {
            std::apply([](auto &...x) {
                if (((BIT_WIDTH(x) >= morton::FieldBit...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `approximate`

```
    /**
     * Returns the approximate position and the range where @p key can be found.
     * @param key the value of the element to search for
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `approximated`

```
          intercept_offset(*first_intercept) {
        // If true, we need an extra segment to ensure that keys > *(last-1) are approximated to a posi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `argument`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `around`

```

        // get 2k points around zp to make temporary answer
        auto zp = encode(p);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `assigned`

```
 *
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `associated`

```
    /**
     * Loads @p pattern into the bits of @p target associated to the given @p dimension, starting at @p bit_position,
     * leaving the other...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `auto`

```
        // Build first level
        auto in_fun = [&](auto i) { return first[i]; };
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `avoid`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `BIT_WIDTH`

```
/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - __...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `BucketingPGMIndex`

```
template<typename K, size_t Epsilon, size_t TopLevelSize, uint8_t TopLevelBitSize = 32, typename Floating = float>
class BucketingPGMIndex {
protected...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Build`

```

        // Build first level
        auto in_fun = [&](auto i) { return first[i]; };
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `BuildSelector`

```
    using morton = mortonnd::MortonNDBmi<Dimensions, T>;
    static constexpr auto selector = mortonnd::BuildSelector<morton::FieldBits>(Dimensions);
...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `back`

```
        auto in_fun = [&](auto i) { return first[i]; };
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = inte...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `backed`

```
/**
 * A disk-backed container storing a sorted sequence of numbers and a @ref PGMIndex for fast search operations.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `backing`

```
    /**
     * Destructs the object and closes the file backing the container.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `base`

```
class MappedPGMIndex : public PGMIndex<K, Epsilon, EpsilonRecursive, Floating> {
    using base = PGMIndex<K, Epsilon, EpsilonRecursive, Floating>;
  ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `begin`

```
     */
    explicit CompressedPGMIndex(const std::vector<K> &data) : CompressedPGMIndex(data.begin(), data.end()) {}

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `below`

```
    int64_t root_intercept;               ///< The intercept of the root segment.
    size_t root_range;                    ///< The size of the level...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `between`

```

        // return euclidean distance between given point and query point p
        auto dist_from_p = [&]<std::size_t... indices>(value_type point, s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bigmin`

```
                    miss = 0;
                    auto bmin = bigmin(*it, zmin, zmax);
                    auto range = super->pgm.search(bmin);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `binary`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `binary_search`

```
        auto range = this->search(key);
        return std::binary_search(begin() + range.lo, begin() + range.hi, key);
    }
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bit`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bit_position`

```
    /**
     * Loads @p pattern into the bits of @p target associated to the given @p dimension, starting at @p bit_position,
     * leaving the other...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bit_size`

```
    inline size_t size_in_bytes() const {
        return keys.size() * sizeof(K) + slopes_map.bit_size() / 8 + sdsl::size_in_bytes(compressed_intercep...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bits`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bitvector`

```
    sdsl::int_vector<> slopes_map;             ///< The ith element is an index into slopes_table.
    int64_t intercept_offset;                  ///<...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bmin`

```
                    miss = 0;
                    auto bmin = bigmin(*it, zmin, zmax);
                    auto range = super->pgm.search(bmin);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bool`

```
    using Segment = typename PGMIndex<K, Epsilon, 0, Floating>::Segment;
    static constexpr bool pow_two_top_level = (TopLevelSize & (TopLevelSize -...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bounds`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `box_zcontains`

```
            while (it != super->data.end() && *it <= zmax) {
                if (box_zcontains(zmin, zmax, *it)) {
                    this->p = morto...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `box_zcontains_field`

```
    template<size_t ...I>
    constexpr static bool box_zcontains_field(const T &min, const T &max, const T &p, std::index_sequence<I...>) {
        r...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `break`

```
                    zmax = load(zmax, sdsl::bits::lo_set[bits - 1], bits, dim);
                    break;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bucket`

```
 *
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `buckets`

```
 *
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `build`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `build_top_level`

```

    void build_top_level() {
        // Compute the size of the partitioned universe
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `builder`

```
        auto intercepts_count = std::distance(first_intercept, last_intercept) + need_extra_segment + 1;
        sdsl::sd_vector_builder builder(max_i...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `builds`

```
/**
 * A variant of @ref OneLevelPGMIndex that builds a top-level succinct structure to speed up the search on the
 * segments.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `built`

```
/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - __...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `bytes`

```
    /**
     * Returns the size of the index in bytes.
     * @return the size of the index in bytes
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## C

### `C`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CEIL_INT_DIV`

```
/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (y...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CHAR_BIT`

```
        if constexpr (pow_two_top_level) {
            step = K(1) << (sizeof(K) * CHAR_BIT - BIT_WIDTH(TopLevelSize) + 1);
            actual_top_lev...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CPU`

```
     * The @p in_filename must be a binary file containing a sorted sequence numbers of type @p K with the same
     * endianness of the CPU.
     *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CanonicalSegment`

```
    using floating_pair = std::pair<Floating, Floating>;
    using canonical_segment = typename internal::OptimalPiecewiseLinearModel<K, size_t>::Cano...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Checks`

```
    /**
     * Checks if there is an element with key equivalent to @p key in the container.
     * @param key the value of the element to search for
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Cmp`

```

    template<typename T, typename Cmp>
    static std::vector<size_t> sort_indexes(const std::vector<T> &v, Cmp cmp) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Compress`

```
template<typename K, size_t Epsilon, size_t EpsilonRecursive = 4, typename Floating = float>
class CompressedPGMIndex {
    static_assert(Epsilon > 0)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CompressedLevel`

```
    static_assert(Epsilon > 0);
    struct CompressedLevel;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `CompressedPGMIndex`

```
template<typename K, size_t Epsilon, size_t EpsilonRecursive = 4, typename Floating = float>
class CompressedPGMIndex {
    static_assert(Epsilon > 0)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Compute`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Computes`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Constructs`

```
    /**
     * Constructs an empty index.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Copyright`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `c_str`

```
        struct stat fs;
        stat(in_filename.c_str(), &fs);
        auto in_bytes = fs.st_size;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `calc`

```

        // calc distance of k nearest point in tmp_ans, and get a range(hyperrectangle) that contains more than k points around p
        uint64_t k_...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `calling`

```
     *
     * Successive elements can be retrieved by calling @c operator++() on the returned iterator @c it until
     * @c it != end().
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `can`

```
    using floating_pair = std::pair<Floating, Floating>;
    using canonical_segment = typename internal::OptimalPiecewiseLinearModel<K, size_t>::Cano...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `canonical_segment`

```
    using floating_pair = std::pair<Floating, Floating>;
    using canonical_segment = typename internal::OptimalPiecewiseLinearModel<K, size_t>::Cano...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `case`

```
            switch (decision) {
                case 0b001:
                    bigmin = load(zmin, T(1) << (bits - 1), bits, dim);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cells`

```
 * of size @p TopLevelSize stores the position of the first segment in each bucket. The @p TopLevelBitSize template
 * argument allows to specify the ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cerr`

```
#include <algorithm>
#include <cerrno>
#include <climits>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cerrno`

```
#include <algorithm>
#include <cerrno>
#include <climits>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `char`

```
     */
    auto begin() const { return (K *) ((char *) data + header_bytes); }

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `checking`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `clamp`

```
        for (auto it = first_intercept + 1; it != last_intercept; ++it)
            builder.set(std::clamp<int64_t>(*it, *(it - 1) + 1, prev_level_siz...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `class`

```
template<typename K, size_t Epsilon, size_t EpsilonRecursive = 4, typename Floating = float>
class CompressedPGMIndex {
    static_assert(Epsilon > 0)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `climits`

```
#include <cerrno>
#include <climits>
#include <cmath>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `closes`

```
    /**
     * Destructs the object and closes the file backing the container.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cmath`

```
#include <climits>
#include <cmath>
#include <cstdint>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cmp`

```
    template<typename T, typename Cmp>
    static std::vector<size_t> sort_indexes(const std::vector<T> &v, Cmp cmp) {
        std::vector<size_t> idx...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `code`

```
    using size_type = size_t;
    using value_type = decltype(morton::Decode(0));

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `com`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `compare`

```
     * Returns an iterator pointing to the first element that is not less than (i.e. greater or equal to) @p key.
     * @param key value to compare t...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `composing`

```
    std::vector<Floating> slopes_table;   ///< The vector containing the slopes used by the segments in the index.
    std::vector<CompressedLevel> le...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `compressed`

```
    std::vector<Floating> slopes_table;   ///< The vector containing the slopes used by the segments in the index.
    std::vector<CompressedLevel> le...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `compressed_intercepts`

```
    int64_t intercept_offset;                  ///< An offset to make the intercepts start from 0 in the bitvector.
    sdsl::sd_vector<> compressed_i...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `compression`

```
/**
 * A variant of @ref PGMIndex that uses compression on the segments to reduce the space of the index.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `const`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `const_iterator`

```
        using multidimensional_pgm_type = MultidimensionalPGMIndex<Dimensions, T, Epsilon, EpsilonRecursive, Floating>;
        using internal_iterato...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `constexpr`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `container`

```
/**
 * A disk-backed container storing a sorted sequence of numbers and a @ref PGMIndex for fast search operations.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `containing`

```
    size_t root_range;                    ///< The size of the level below the root segment.
    std::vector<Floating> slopes_table;   ///< The vector...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `contains`

```
     */
    bool contains(const K &key) const {
        auto range = this->search(key);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `continue`

```
                for (; *std::next(lo) <= key; ++lo)
                    continue;
            } else {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `controls`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `coordinate`

```
    std::vector<value_type> knn(const value_type &p, uint32_t k){
        // to access coordinate of point dynamically
        using swallow = int[];
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `count`

```
     */
    size_t segments_count() const {
        return levels.back().size();
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cout`

```
        auto print_point = [&]<std::size_t... indices>(value_type point, std::index_sequence<indices...>){
            std::cout << "(";
            s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cstdint`

```
#include <cmath>
#include <cstdint>
#include <cstring>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `cstring`

```
#include <cstdint>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `current_max`

```
        auto sorted_indexes = sort_indexes(segments, cmp);
        auto[current_min, current_max] = segments[sorted_indexes[0]].get_slope_range();

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `current_min`

```
        auto sorted_indexes = sort_indexes(segments, cmp);
        auto[current_min, current_max] = segments[sorted_indexes[0]].get_slope_range();

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## D

### `Decode`

```
    using size_type = size_t;
    using value_type = decltype(morton::Decode(0));

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Destructs`

```
    /**
     * Destructs the object and closes the file backing the container.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Dimensions`

```
 *
 * @tparam Dimensions the number of fields/dimensions
 * @tparam T the type of the stored elements
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `data`

```

    size_t n;                             ///< The number of elements in the indexed data.
    K first_key;                          ///< The smalles...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `debug`

```

        // for debug
        auto print_point = [&]<std::size_t... indices>(value_type point, std::index_sequence<indices...>){
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `decision`

```
            auto dim = b % Dimensions;
            auto decision = uint8_t((((xd >> b) & 1) << 2) | (((zmin >> b) & 1) << 1) | ((zmax >> b) & 1));
   ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `decltype`

```

        ef = decltype(ef)(tmp.begin(), std::prev(tmp.end()));
    }
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `default`

```
     */
    CompressedPGMIndex() = default;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `define`

```
/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (y...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `defined`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `determined`

```
 * argument allows to specify the bit-size of the memory cells in the top-level table. If set to 0, the bit-size of the
 * cells will be determined dy...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `difference_type`

```
        using value_type = multidimensional_pgm_type::value_type;
        using difference_type = typename internal_iterator::difference_type;
       ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dim`

```
/**
 * A multidimensional container that uses a @ref PGMIndex for fast orthogonal range queries.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dimension`

```
/**
 * A multidimensional container that uses a @ref PGMIndex for fast orthogonal range queries.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dimensions`

```
 *
 * @tparam Dimensions the number of fields/dimensions
 * @tparam T the type of the stored elements
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `disk`

```
/**
 * A disk-backed container storing a sorted sequence of numbers and a @ref PGMIndex for fast search operations.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dist_from_p`

```
        // return euclidean distance between given point and query point p
        auto dist_from_p = [&]<std::size_t... indices>(value_type point, st...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dist_l`

```
        std::sort(tmp_ans.begin(), tmp_ans.end(), [&](auto const& lhs, auto const& rhs) {
            double dist_l = dist_from_p(lhs, sequence);
    ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dist_r`

```
            double dist_l = dist_from_p(lhs, sequence);
            double dist_r = dist_from_p(rhs, sequence);
            return dist_l < dist_r;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `distance`

```
    template<typename Iterator>
    CompressedPGMIndex(Iterator first, Iterator last) : n(std::distance(first, last)) {
        if (n == 0)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `does`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `double`

```
        std::sort(tmp_ans.begin(), tmp_ans.end(), [&](auto const& lhs, auto const& rhs) {
            double dist_l = dist_from_p(lhs, sequence);
    ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `duplicates`

```
        auto step = 1ull;
        while (it + step < end() && *(it + step) == key)  // exponential search to skip duplicates
            step *= 2;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `dynamically`

```
 * argument allows to specify the bit-size of the memory cells in the top-level table. If set to 0, the bit-size of the
 * cells will be determined dy...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## E

### `Elias`

```
template<typename K, size_t Epsilon = 64, typename Floating = float>
class EliasFanoPGMIndex {
protected:
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `EliasFanoPGMIndex`

```
template<typename K, size_t Epsilon = 64, typename Floating = float>
class EliasFanoPGMIndex {
protected:
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Encode`

```
    constexpr static T encode(const std::tuple<Head, Tail...> &t) {
        return apply([](const auto &head, const auto &... tail) { return morton::E...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Epsilon`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `EpsilonRecursive`

```
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the size of the search range in the internal st...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Equivalently`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `each`

```
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize sto...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `element`

```

    size_t n;                             ///< The number of elements in the indexed data.
    K first_key;                          ///< The smalles...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `elements`

```

    size_t n;                             ///< The number of elements in the indexed data.
    K first_key;                          ///< The smalles...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `else`

```
                    continue;
            } else {
                auto hi = level.keys.begin() + PGM_ADD_EPS(pos, EpsilonRecursive, level.size());
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `emplace_back`

```
        auto in_fun = [&](auto i) { return first[i]; };
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = inte...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `empty`

```
    /**
     * Constructs an empty index.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `encode`

```
                    auto tuple_str = ((std::to_string(x) + ",") + ...);
                    throw std::runtime_error("Type is too small to encode (" +...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `end`

```
     */
    explicit CompressedPGMIndex(const std::vector<K> &data) : CompressedPGMIndex(data.begin(), data.end()) {}

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `endianness`

```
     * The @p in_filename must be a binary file containing a sorted sequence numbers of type @p K with the same
     * endianness of the CPU.
     *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ensure`

```
          intercept_offset(*first_intercept) {
        // If true, we need an extra segment to ensure that keys > *(last-1) are approximated to a posi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `epsilon_value`

```

    static constexpr size_t epsilon_value = Epsilon;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `equal`

```
    /**
     * Returns an iterator pointing to the first element that is not less than (i.e. greater or equal to) @p key.
     * @param key value to c...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `equivalent`

```
    /**
     * Checks if there is an element with key equivalent to @p key in the container.
     * @param key the value of the element to search for
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `errno`

```
#include <algorithm>
#include <cerrno>
#include <climits>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `error`

```
        if (in_bytes % sizeof(K) != 0)
            throw std::runtime_error("Input file size must be a multiple of " + std::to_string(sizeof(K)) + " b...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `euclidean`

```

        // return euclidean distance between given point and query point p
        auto dist_from_p = [&]<std::size_t... indices>(value_type point, s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `execute`

```
        
        // execute range query and get k nearest points
        std::vector<value_type> ans;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `explicit`

```
     */
    explicit CompressedPGMIndex(const std::vector<K> &data) : CompressedPGMIndex(data.begin(), data.end()) {}

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `exponential`

```
        auto step = 1ull;
        while (it + step < end() && *(it + step) == key)  // exponential search to skip duplicates
            step *= 2;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `extra`

```
          intercept_offset(*first_intercept) {
        // If true, we need an extra segment to ensure that keys > *(last-1) are approximated to a posi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `extreme`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `extremes`

```
    /**
     * Returns @c true if and only if the given element @p p lies inside the hyperrectangle defined by the extremes
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## F

### `Fano`

```
template<typename K, size_t Epsilon = 64, typename Floating = float>
class EliasFanoPGMIndex {
protected:
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `FieldBits`

```
    using morton = mortonnd::MortonNDBmi<Dimensions, T>;
    static constexpr auto selector = mortonnd::BuildSelector<morton::FieldBits>(Dimensions);
...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Fill`

```

        // Fill the top-level table
        for (uint64_t i = 1, k = 1; i < actual_top_level_size - 1; ++i) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Floating`

```
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use for slopes
 */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `false`

```
     * @param key the value of the element to search for
     * @return @c true if there is such an element, otherwise @c false
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `fast`

```
/**
 * A disk-backed container storing a sorted sequence of numbers and a @ref PGMIndex for fast search operations.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `fcntl`

```

#include <fcntl.h>
#include <sys/mman.h>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `fields`

```
 *
 * @tparam Dimensions the number of fields/dimensions
 * @tparam T the type of the stored elements
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `file`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `file_bytes`

```
    K *data;
    size_t file_bytes;
    size_t header_bytes;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `file_size_in_bytes`

```
     */
    size_t file_size_in_bytes() const { return file_bytes; }

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `first`

```
    size_t n;                             ///< The number of elements in the indexed data.
    K first_key;                          ///< The smallest...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `first_intercept`

```
    CompressedLevel(IterK first_segment, IterK last_segment,
                    IterI first_intercept, IterI last_intercept,
                    Iter...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `first_key`

```
    size_t n;                             ///< The number of elements in the indexed data.
    K first_key;                          ///< The smallest...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `first_segment`

```
    template<typename IterK, typename IterI, typename IterM>
    CompressedLevel(IterK first_segment, IterK last_segment,
                    IterI fi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `first_slope`

```
                    IterI first_intercept, IterI last_intercept,
                    IterM first_slope, IterM last_slope,
                    const st...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `float`

```
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use for slopes
 */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `floating`

```
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use for slopes
 */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `floating_pair`

```
                                                                       : std::numeric_limits<K>::max();
    using floating_pair = std::pair<Floating, ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `floor`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `following`

```
    /**
     * Returns an iterator to the element following the last element of the container.
     * @return an iterator to the element following the...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `for_each`

```
        data.reserve(std::distance(first, last));
        std::for_each(first, last, [&](const auto &x) {
            std::apply([](auto &...x) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `forward_iterator_tag`

```
        using reference = const value_type &;
        using iterator_category = std::forward_iterator_tag;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `found`

```
    /**
     * Returns the approximate position and the range where @p key can be found.
     * @param key the value of the element to search for
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `friend`

```
    class RangeIterator;
    friend class RangeIterator;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `from`

```
    sdsl::int_vector<> slopes_map;             ///< The ith element is an index into slopes_table.
    int64_t intercept_offset;                  ///<...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `front`

```
        if constexpr (EpsilonRecursive == 0) {
            auto &level = levels.front();
            auto it = std::upper_bound(level.keys.begin(), le...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `fstream`

```
#include <cstring>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## G

### `Giorgio`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get`

```
            auto offset = levels_offsets[levels_offsets.size() - 2];
            auto in_fun_rec = [&](auto i) { return segments[offset + i].get_first...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get_first_x`

```
            auto offset = levels_offsets[levels_offsets.size() - 2];
            auto in_fun_rec = [&](auto i) { return segments[offset + i].get_first...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get_floating_point_segment`

```
            auto root = *std::prev(levels_offsets.end(), 2);
            std::tie(root_slope, root_intercept) = segments[root].get_floating_point_segm...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get_intercept`

```
            auto i = std::distance(level.keys.begin(), it) - 1;
            auto pos = std::min<size_t>(level(slopes_table, i, k), level.get_intercept...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get_intersection`

```
        for (size_t i = 0; i < segments.size(); ++i) {
            auto[i_x, i_y] = segments[i].get_intersection();
            auto slope = slopes_ta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get_slope`

```

        auto cmp = [&](auto i1, auto i2) { return segments[i1].get_slope_range() < segments[i2].get_slope_range(); };
        auto sorted_indexes = s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `get_slope_range`

```

        auto cmp = [&](auto i1, auto i2) { return segments[i1].get_slope_range() < segments[i2].get_slope_range(); };
        auto sorted_indexes = s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `github`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `given`

```
    /**
     * Constructs the compressed index on the given sorted vector.
     * @param data the vector of elements to be indexed, must be sorted
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `greater`

```
    /**
     * Returns an iterator pointing to the first element that is not less than (i.e. greater or equal to) @p key.
     * @param key value to c...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `gvinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## H

### `Head`

```

    template<typename Head, typename... Tail>
    constexpr static T encode(const std::tuple<Head, Tail...> &t) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `has_infinity`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `having`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `head`

```
    size_t file_bytes;
    size_t header_bytes;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `header_bytes`

```
    size_t file_bytes;
    size_t header_bytes;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `height`

```
     */
    size_t height() const {
        return levels.size() + 1;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `hermanntropf`

```
    static T bigmin(const T &xd, const T &min, const T &max) {
        // http://hermanntropf.de/media/multidimensionalrangequery.pdf
        T bigmin...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `hi_bit`

```
        T zmax = max;
        auto hi_bit = std::max(std::max(sdsl::bits::hi(xd), sdsl::bits::hi(zmin)), sdsl::bits::hi(zmax));

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `high`

```
            auto j = ef.low.size();
            return {j - 1, ef.low[j - 1] + ((ef.high_1_select(j) + 1 - j) << (ef.wl))};
        }
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `high_0_select`

```
        auto high_val = (i >> (ef.wl));
        auto sel_high = ef.high_0_select(high_val + 1);
        auto rank_hi = sel_high - high_val;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `high_1_select`

```
            auto j = ef.low.size();
            return {j - 1, ef.low[j - 1] + ((ef.high_1_select(j) + 1 - j) << (ef.wl))};
        }
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `high_val`

```

        auto high_val = (i >> (ef.wl));
        auto sel_high = ef.high_0_select(high_val + 1);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `hpp`

```

#include "morton_nd.hpp"
#include "piecewise_linear_model.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `http`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `https`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `hyperrectangle`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## I

### `Input`

```
        if (in_bytes % sizeof(K) != 0)
            throw std::runtime_error("Input file size must be a multiple of " + std::to_string(sizeof(K)) + " b...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `IterI`

```

    template<typename IterK, typename IterI, typename IterM>
    CompressedLevel(IterK first_segment, IterK last_segment,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `IterK`

```

    template<typename IterK, typename IterI, typename IterM>
    CompressedLevel(IterK first_segment, IterK last_segment,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `IterM`

```

    template<typename IterK, typename IterI, typename IterM>
    CompressedLevel(IterK first_segment, IterK last_segment,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Iterator`

```
     */
    template<typename Iterator>
    CompressedPGMIndex(Iterator first, Iterator last) : n(std::distance(first, last)) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `i_x`

```
        for (size_t i = 0; i < segments.size(); ++i) {
            auto[i_x, i_y] = segments[i].get_intersection();
            auto slope = slopes_ta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `i_y`

```
        for (size_t i = 0; i < segments.size(); ++i) {
            auto[i_x, i_y] = segments[i].get_intersection();
            auto slope = slopes_ta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `idx`

```
    static std::vector<size_t> sort_indexes(const std::vector<T> &v, Cmp cmp) {
        std::vector<size_t> idx(v.size());
        std::iota(idx.begin...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ifdef`

```

#ifdef MORTON_ND_BMI2_ENABLED

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `immintrin`

```

#include <immintrin.h>

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `in_bytes`

```
     */
    size_t size_in_bytes() const {
        size_t accum = 0;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `in_data`

```

        auto in_data = map_file(in_filename, in_bytes);
        this->n = in_bytes / sizeof(K);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `in_filename`

```
     *
     * The @p in_filename must be a binary file containing a sorted sequence numbers of type @p K with the same
     * endianness of the CPU.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `in_fun`

```
        // Build first level
        auto in_fun = [&](auto i) { return first[i]; };
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `in_fun_rec`

```
            auto offset = levels_offsets[levels_offsets.size() - 2];
            auto in_fun_rec = [&](auto i) { return segments[offset + i].get_first...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `include`

```

#include "morton_nd.hpp"
#include "piecewise_linear_model.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `index`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `index_sequence`

```
        using swallow = int[];
        auto sequence = std::make_index_sequence<Dimensions>{};

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `indexed`

```
 *
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `indices`

```
        // return euclidean distance between given point and query point p
        auto dist_from_p = [&]<std::size_t... indices>(value_type point, st...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `infinity`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `init_support`

```
        compressed_intercepts = sdsl::sd_vector<>(builder);
        sdsl::util::init_support(sel1, &compressed_intercepts);

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `inline`

```

    inline size_t operator()(const std::vector<Floating> &slopes, size_t i, K k) const {
        auto pos = int64_t(get_slope(slopes, i) * (k - keys[...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `input`

```
    /**
     * Constructs a new disk-backed container on the sorted keys from the given input file.
     *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `inside`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `int`

```
#include <cmath>
#include <cstdint>
#include <cstring>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `int32_t`

```

    static std::tuple<std::vector<Floating>, std::vector<uint32_t>, std::vector<int64_t>>
    merge_slopes(const std::vector<canonical_segment> &segm...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `int64_t`

```
    Floating root_slope;                  ///< The slope of the root segment.
    int64_t root_intercept;               ///< The intercept of the root...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `int_vector`

```
    std::vector<K> keys;                       ///< The keys of the segment in this level.
    sdsl::int_vector<> slopes_map;             ///< The ith...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `integer`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `integral`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `intercept`

```
    Floating root_slope;                  ///< The slope of the root segment.
    int64_t root_intercept;               ///< The intercept of the root...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `intercept_offset`

```
    sdsl::int_vector<> slopes_map;             ///< The ith element is an index into slopes_table.
    int64_t intercept_offset;                  ///<...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `intercepts`

```
        // Compress the slopes
        auto[tmp_table, map, intercepts] = merge_slopes(segments);
        slopes_table = tmp_table;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `intercepts_count`

```
        auto max_intercept = prev_level_size - intercept_offset + 2;
        auto intercepts_count = std::distance(first_intercept, last_intercept) + ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `internal`

```
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the size of the search range in the internal st...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `internal_iterator`

```
        using multidimensional_pgm_type = MultidimensionalPGMIndex<Dimensions, T, Epsilon, EpsilonRecursive, Floating>;
        using internal_iterato...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `into`

```
    std::vector<K> keys;                       ///< The keys of the segment in this level.
    sdsl::int_vector<> slopes_map;             ///< The ith...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `invalid_argument`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ios`

```
#include <fstream>
#include <iostream>
#include <iterator>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <iterator>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `iota`

```
        std::vector<size_t> idx(v.size());
        std::iota(idx.begin(), idx.end(), 0);
        std::sort(idx.begin(), idx.end(), cmp);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `istream`

```
    template<typename T>
    static void read_member(T &x, std::istream &in) {
        in.read((char *) &x, sizeof(T));
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `iterator`

```
#include <iostream>
#include <iterator>
#include <limits>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `iterator_category`

```
        using reference = const value_type &;
        using iterator_category = std::forward_iterator_tag;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ith`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## K

### `K`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `k_range_dist`

```
        // calc distance of k nearest point in tmp_ans, and get a range(hyperrectangle) that contains more than k points around p
        uint64_t k_r...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `k_range_end`

```
        // return end point of range query for knn query
        auto k_range_end = [&]<std::size_t... indices>(uint64_t dist, std::index_sequence<ind...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `k_range_first`

```
        // return first point of range query for knn query
        auto k_range_first = [&]<std::size_t... indices>(uint64_t dist, std::index_sequence...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `key`

```
 *
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `keys`

```
 *
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `knn`

```
     */
    std::vector<value_type> knn(const value_type &p, uint32_t k){
        // to access coordinate of point dynamically
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Loads`

```
    /**
     * Loads a disk-backed container from the given file.
     * @param in_filename the name of the input file
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `largest`

```
    K first_key;                                  ///< The smallest element.
    K last_key;                                   ///< The largest elemen...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `last`

```
    /**
     * Constructs the compressed index on the sorted elements in the range [first, last).
     * @param first, last the range containing the s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `last_intercept`

```
    CompressedLevel(IterK first_segment, IterK last_segment,
                    IterI first_intercept, IterI last_intercept,
                    Iter...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `last_key`

```
                    size_t prev_level_size,
                    K last_key)
        : keys(),
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `last_n`

```
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = internal::make_segmentation_par(n, Epsilon, in_fun, out_fun)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `last_segment`

```
    template<typename IterK, typename IterI, typename IterM>
    CompressedLevel(IterK first_segment, IterK last_segment,
                    IterI fi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `last_slope`

```
                    IterI first_intercept, IterI last_intercept,
                    IterM first_slope, IterM last_slope,
                    const st...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `leaving`

```
     * Loads @p pattern into the bits of @p target associated to the given @p dimension, starting at @p bit_position,
     * leaving the other bits un...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `length`

```
/**
 * A simple variant of @ref OneLevelPGMIndex that uses length reduction to speed up the search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `level`

```
    int64_t root_intercept;               ///< The intercept of the root segment.
    size_t root_range;                    ///< The size of the level...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `levels`

```
    std::vector<Floating> slopes_table;   ///< The vector containing the slopes used by the segments in the index.
    std::vector<CompressedLevel> le...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `levels_offsets`

```

        std::vector<size_t> levels_offsets({0});
        std::vector<canonical_segment> segments;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lhs`

```

        std::sort(tmp_ans.begin(), tmp_ans.end(), [&](auto const& lhs, auto const& rhs) {
            double dist_l = dist_from_p(lhs, sequence);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lies`

```
    /**
     * Returns @c true if and only if the given element @p p lies inside the hyperrectangle defined by the extremes
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `limits`

```
#include <cerrno>
#include <climits>
#include <cmath>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `linear_search_threshold`

```

            static constexpr size_t linear_search_threshold = 8 * 64 / sizeof(K);
            if constexpr (EpsilonRecursive <= linear_search_thresho...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lo_set`

```
        auto rank_lo = high_val == 0 ? 0 : ef.high_0_select(high_val) - high_val + 1;
        auto val_low = i & sdsl::bits::lo_set[ef.wl];
        au...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `load`

```
     */
    static T load(T target, T pattern, uint8_t bit_position, uint8_t dimension) {
        auto mask = ~_pdep_u64(sdsl::bits::lo_set[bit_positi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `log2`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `log_segments`

```
        // Allocate the top-level table
        auto log_segments = (size_t) BIT_WIDTH(segments.size());
        if constexpr (TopLevelBitSize == 0)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `low`

```
    int64_t root_intercept;               ///< The intercept of the root segment.
    size_t root_range;                    ///< The size of the level...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lower`

```
     */
    auto lower_bound(const K &key) const {
        auto range = this->search(key);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lower_bound`

```
     */
    auto lower_bound(const K &key) const {
        auto range = this->search(key);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lowest`

```
    /**
     * Computes the lowest morton code within the range [@p min, @p max] greater than @p x.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `lying`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## M

### `MAP_FAILED`

```
        auto data = (K *) mmap(nullptr, file_bytes, PROT_READ, MAP_SHARED, fd, 0);
        if (data == MAP_FAILED)
            throw std::runtime_erro...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `MAP_SHARED`

```

        auto data = (K *) mmap(nullptr, file_bytes, PROT_READ, MAP_SHARED, fd, 0);
        if (data == MAP_FAILED)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `MORTON_ND_BMI2_ENABLED`

```

#ifdef MORTON_ND_BMI2_ENABLED

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `MappedPGMIndex`

```
template<typename K, size_t Epsilon, size_t EpsilonRecursive = 4, typename Floating = float>
class MappedPGMIndex : public PGMIndex<K, Epsilon, Epsilo...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `MortonNDBmi`

```

    using morton = mortonnd::MortonNDBmi<Dimensions, T>;
    static constexpr auto selector = mortonnd::BuildSelector<morton::FieldBits>(Dimensions);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `MultidimensionalPGMIndex`

```
template<uint8_t Dimensions, typename T, size_t Epsilon, size_t EpsilonRecursive = 4, typename Floating = float>
class MultidimensionalPGMIndex {
    ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `make`

```
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = internal::make_segmentation_par(n, Epsilon, in_fun, out_fun)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `make_index_sequence`

```
        using swallow = int[];
        auto sequence = std::make_index_sequence<Dimensions>{};

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `make_segmentation`

```
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = internal::make_segmentation_par(n, Epsilon, in_fun, out_fun)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `make_segmentation_par`

```
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = internal::make_segmentation_par(n, Epsilon, in_fun, out_fun)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `map`

```
        // Compress the slopes
        auto[tmp_table, map, intercepts] = merge_slopes(segments);
        slopes_table = tmp_table;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `map_file`

```

        auto in_data = map_file(in_filename, in_bytes);
        this->n = in_bytes / sizeof(K);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `map_size`

```
        // Compress and store slopes_map
        auto map_size = std::distance(first_slope, last_slope) + need_extra_segment;
        slopes_map = sds...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `mapping`

```

        std::vector<uint32_t> mapping(segments.size());
        mapping[sorted_indexes[0]] = 0;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `mask`

```
    static T load(T target, T pattern, uint8_t bit_position, uint8_t dimension) {
        auto mask = ~_pdep_u64(sdsl::bits::lo_set[bit_position], sel...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `max`

```
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infinity()
                                          ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `max_intercept`

```
        // Compress and store intercepts
        auto max_intercept = prev_level_size - intercept_offset + 2;
        auto intercepts_count = std::dis...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `media`

```
    static T bigmin(const T &xd, const T &min, const T &max) {
        // http://hermanntropf.de/media/multidimensionalrangequery.pdf
        T bigmin...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `memory`

```
 * of size @p TopLevelSize stores the position of the first segment in each bucket. The @p TopLevelBitSize template
 * argument allows to specify the ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `merge_slopes`

```
        // Compress the slopes
        auto[tmp_table, map, intercepts] = merge_slopes(segments);
        slopes_table = tmp_table;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `mid`

```
            auto step = count / 2;
            auto mid = rank_lo + step;
            if (ef.low[mid] < val_low) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `min`

```
            auto i = std::distance(level.keys.begin(), it) - 1;
            auto pos = std::min<size_t>(level(slopes_table, i, k), level.get_intercept...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `miss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `miss_threshold`

```
    static constexpr auto selector = mortonnd::BuildSelector<morton::FieldBits>(Dimensions);
    static constexpr auto miss_threshold = 64;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `mman`

```
#include <fcntl.h>
#include <sys/mman.h>
#include <sys/stat.h>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `mmap`

```

        auto data = (K *) mmap(nullptr, file_bytes, PROT_READ, MAP_SHARED, fd, 0);
        if (data == MAP_FAILED)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `more`

```

        // calc distance of k nearest point in tmp_ans, and get a range(hyperrectangle) that contains more than k points around p
        uint64_t k_...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `morton`

```

#include "morton_nd.hpp"
#include "piecewise_linear_model.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `morton_nd`

```

#include "morton_nd.hpp"
#include "piecewise_linear_model.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `mortonnd`

```

    using morton = mortonnd::MortonNDBmi<Dimensions, T>;
    static constexpr auto selector = mortonnd::BuildSelector<morton::FieldBits>(Dimensions);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `multidimensional`

```
/**
 * A multidimensional container that uses a @ref PGMIndex for fast orthogonal range queries.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `multidimensional_pgm_type`

```
    class RangeIterator {
        using multidimensional_pgm_type = MultidimensionalPGMIndex<Dimensions, T, Epsilon, EpsilonRecursive, Floating>;
    ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `multidimensionalrangequery`

```
    static T bigmin(const T &xd, const T &min, const T &max) {
        // http://hermanntropf.de/media/multidimensionalrangequery.pdf
        T bigmin...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `multiple`

```
        if (in_bytes % sizeof(K) != 0)
            throw std::runtime_error("Input file size must be a multiple of " + std::to_string(sizeof(K)) + " b...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `munmap`

```
    static void unmap_file(K *data, size_t file_bytes) {
        if (data && munmap(data, file_bytes))
            std::cerr << "munmap error " << std...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `must`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## N

### `n_levels`

```
        // Build levels
        auto n_levels = levels_offsets.size() - 1;
        first_key = *first;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `name`

```

namespace pgm {

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `namespace`

```

namespace pgm {

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `nearest`

```
    /**
     * (approximate) k-nearest neighbor query.
     * Returns @p k nearest points from query point @p p.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `need`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `need_extra_segment`

```
        // If true, we need an extra segment to ensure that keys > *(last-1) are approximated to a position == n
        auto need_extra_segment = slo...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `needed`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `neighbor`

```
    /**
     * (approximate) k-nearest neighbor query.
     * Returns @p k nearest points from query point @p p.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `new`

```
    /**
     * Constructs a new disk-backed container on the sorted keys in the range [first, last).
     * @param first, last the range containing th...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `next`

```
            if constexpr (EpsilonRecursive <= linear_search_threshold) {
                for (; *std::next(lo) <= key; ++lo)
                    conti...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `nullptr`

```

        auto data = (K *) mmap(nullptr, file_bytes, PROT_READ, MAP_SHARED, fd, 0);
        if (data == MAP_FAILED)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `number`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `numbers`

```
/**
 * A disk-backed container storing a sorted sequence of numbers and a @ref PGMIndex for fast search operations.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `numeric`

```
#include <limits>
#include <numeric>
#include <stdexcept>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `numeric_limits`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## O

### `O_RDONLY`

```
    static K *map_file(const std::string &in_filename, size_t file_bytes) {
        auto fd = open(in_filename.c_str(), O_RDONLY);
        if (fd == -...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `OneLevelPGMIndex`

```
template<typename K, size_t Epsilon, typename Floating = float>
using OneLevelPGMIndex = PGMIndex<K, Epsilon, 0, Floating>;

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Open`

```
        if (fd == -1)
            throw std::runtime_error("Open file error" + std::string(strerror(errno)));

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `OptimalPiecewiseLinearModel`

```
    using floating_pair = std::pair<Floating, Floating>;
    using canonical_segment = typename internal::OptimalPiecewiseLinearModel<K, size_t>::Cano...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `object`

```
    /**
     * Destructs the object and closes the file backing the container.
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `offset`

```

        std::vector<size_t> levels_offsets({0});
        std::vector<canonical_segment> segments;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `offsets`

```

        std::vector<size_t> levels_offsets({0});
        std::vector<canonical_segment> segments;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `only`

```
    /**
     * Returns @c true if and only if the given element @p p lies inside the hyperrectangle defined by the extremes
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `open`

```
    static K *map_file(const std::string &in_filename, size_t file_bytes) {
        auto fd = open(in_filename.c_str(), O_RDONLY);
        if (fd == -...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `operations`

```
/**
 * A disk-backed container storing a sorted sequence of numbers and a @ref PGMIndex for fast search operations.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `operator`

```

    inline size_t operator()(const std::vector<Floating> &slopes, size_t i, K k) const {
        auto pos = int64_t(get_slope(slopes, i) * (k - keys[...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `org`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `origin`

```

        inline size_t operator()(const K &origin, const K &k) const {
            auto pos = int64_t(slope * (k - origin)) + intercept;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `orthogonal`

```
/**
 * A multidimensional container that uses a @ref PGMIndex for fast orthogonal range queries.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ostream`

```
#include <fstream>
#include <iostream>
#include <iterator>
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `other`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `otherwise`

```

/** Computes the number of bits needed to store x, that is, 0 if x is 0, 1 + floor(log2(x)) otherwise. */
#define BIT_WIDTH(x) ((x) == 0 ? 0 : 64 - _...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `out`

```
        auto in_fun = [&](auto i) { return first[i]; };
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = inte...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `out_filename`

```
     * @param first, last the range containing the sorted keys to copy
     * @param out_filename the name of the output file
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `out_fun`

```
        auto in_fun = [&](auto i) { return first[i]; };
        auto out_fun = [&](auto cs) { segments.emplace_back(cs); };
        auto last_n = inte...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `output`

```
     * @param first, last the range containing the sorted keys to copy
     * @param out_filename the name of the output file
     */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## P

### `PGM`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `PGMIndex`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `PGM_ADD_EPS`

```
            auto lo = PGM_SUB_EPS(pos, Epsilon);
            auto hi = PGM_ADD_EPS(pos, Epsilon, n);
            return {pos, lo, hi};
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `PGM_SUB_EPS`

```
            auto pos = std::min<size_t>(level(slopes_table, i, k), level.get_intercept(i + 1));
            auto lo = PGM_SUB_EPS(pos, Epsilon);
     ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `PROT_READ`

```

        auto data = (K *) mmap(nullptr, file_bytes, PROT_READ, MAP_SHARED, fd, 0);
        if (data == MAP_FAILED)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pair`

```
                                                                       : std::numeric_limits<K>::max();
    using floating_pair = std::pair<Floating, ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `param`

```
 *
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `parameter`

```
 * @tparam T the type of the stored elements
 * @tparam Epsilon the Epsilon parameter for the internal @ref PGMIndex
 * @tparam EpsilonRecursive the E...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `part`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `partitioned`

```
    void build_top_level() {
        // Compute the size of the partitioned universe
        size_t actual_top_level_size = TopLevelSize + 2;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pattern`

```
    /**
     * Loads @p pattern into the bits of @p target associated to the given @p dimension, starting at @p bit_position,
     * leaving the other...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pdep`

```
    static T load(T target, T pattern, uint8_t bit_position, uint8_t dimension) {
        auto mask = ~_pdep_u64(sdsl::bits::lo_set[bit_position], sel...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pdf`

```
    static T bigmin(const T &xd, const T &min, const T &max) {
        // http://hermanntropf.de/media/multidimensionalrangequery.pdf
        T bigmin...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pgm`

```
#include "piecewise_linear_model.hpp"
#include "pgm_index.hpp"
#include "sdsl.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pgm_index`

```
#include "piecewise_linear_model.hpp"
#include "pgm_index.hpp"
#include "sdsl.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `piecewise_linear_model`

```
#include "morton_nd.hpp"
#include "piecewise_linear_model.hpp"
#include "pgm_index.hpp"
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `point`

```
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use for slopes
 */
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pointer`

```
        using difference_type = typename internal_iterator::difference_type;
        using pointer = const value_type *;
        using reference = con...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pointing`

```
    /**
     * Returns an iterator pointing to the first element that is not less than (i.e. greater or equal to) @p key.
     * @param key value to c...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `points`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pos`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `position`

```
    /**
     * Returns the approximate position and the range where @p key can be found.
     * @param key the value of the element to search for
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `positive`

```

/** Computes the smallest integral value not less than x / y, where y must be a positive integer. */
#define CEIL_INT_DIV(x, y) ((x) / (y) + ((x) % (...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pow`

```
    using Segment = typename PGMIndex<K, Epsilon, 0, Floating>::Segment;
    static constexpr bool pow_two_top_level = (TopLevelSize & (TopLevelSize -...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pow_two_top_level`

```
    using Segment = typename PGMIndex<K, Epsilon, 0, Floating>::Segment;
    static constexpr bool pow_two_top_level = (TopLevelSize & (TopLevelSize -...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `pred`

```
        auto k = std::max(first_key, key);
        auto[r, origin] = pred(k - first_key);
        auto pos = std::min<size_t>(segments[r](origin + fir...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `prev`

```

        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentin...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `prev_level_size`

```
            auto r = levels_offsets[i];
            auto prev_level_size = i == 1 ? n : l - levels_offsets[i - 2];
            levels.emplace_back(seg...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `print_point`

```
        // for debug
        auto print_point = [&]<std::size_t... indices>(value_type point, std::index_sequence<indices...>){
            std::cout ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `private`

```

private:

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `protected`

```
class BucketingPGMIndex {
protected:
    static_assert(Epsilon > 0 && TopLevelSize > 0);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `public`

```

public:

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `push_back`

```
        auto last_n = internal::make_segmentation_par(n, Epsilon, in_fun, out_fun);
        levels_offsets.push_back(levels_offsets.back() + last_n);

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## Q

### `queries`

```
/**
 * A multidimensional container that uses a @ref PGMIndex for fast orthogonal range queries.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `query`

```
    /**
     * Returns an iterator pointing to an element satisfying an orthogonal range query.
     *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## R

### `RandomIt`

```
     */
    template<typename RandomIt>
    BucketingPGMIndex(RandomIt first, RandomIt last)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `RangeIterator`

```

    class RangeIterator;
    friend class RangeIterator;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Returns`

```
    /**
     * Returns the size of the index in bytes.
     * @return the size of the index in bytes
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `range`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the search range
 * @tparam Floating the floating-point type to use ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `rank_hi`

```
        auto sel_high = ef.high_0_select(high_val + 1);
        auto rank_hi = sel_high - high_val;
        if (0 == rank_hi)
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `rank_lo`

```

        auto rank_lo = high_val == 0 ? 0 : ef.high_0_select(high_val) - high_val + 1;
        auto val_low = i & sdsl::bits::lo_set[ef.wl];
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `read`

```
        auto in = std::fstream(in_filename, std::ios::in | std::ios::binary);
        read_member(header_bytes, in);
        read_member(this->n, in);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `read_container`

```
        read_member(this->first_key, in);
        read_container(this->levels_offsets, in);
        read_container(this->segments, in);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `read_member`

```
        auto in = std::fstream(in_filename, std::ios::in | std::ios::binary);
        read_member(header_bytes, in);
        read_member(this->n, in);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `recursive`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `reduce`

```
/**
 * A variant of @ref PGMIndex that uses compression on the segments to reduce the space of the index.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `reduction`

```
/**
 * A simple variant of @ref OneLevelPGMIndex that uses length reduction to speed up the search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `ref`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `reference`

```
        using pointer = const value_type *;
        using reference = const value_type &;
        using iterator_category = std::forward_iterator_tag;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `reserve`

```
        std::vector<canonical_segment> segments;
        segments.reserve(n / (Epsilon * Epsilon));

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `reserved`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `responsible`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `retrieved`

```
     *
     * Successive elements can be retrieved by calling @c operator++() on the returned iterator @c it until
     * @c it != end().
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `return`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `returned`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the s...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `returns`

```
     *
     * Equivalently, returns an iterator to an element lying inside the hyperrectangle defined by the extreme points
     * @p min and @p max.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `rhs`

```

        std::sort(tmp_ans.begin(), tmp_ans.end(), [&](auto const& lhs, auto const& rhs) {
            double dist_l = dist_from_p(lhs, sequence);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `rightmost`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `root`

```
    K first_key;                          ///< The smallest element in the data.
    Floating root_slope;                  ///< The slope of the root ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `root_intercept`

```
    Floating root_slope;                  ///< The slope of the root segment.
    int64_t root_intercept;               ///< The intercept of the root...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `root_range`

```
    int64_t root_intercept;               ///< The intercept of the root segment.
    size_t root_range;                    ///< The size of the level...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `root_slope`

```
    K first_key;                          ///< The smallest element in the data.
    Floating root_slope;                  ///< The slope of the root ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `round`

```
            auto slope = slopes_table[mapping[i]];
            auto intercept = (int64_t) std::round(i_y - (i_x - segments[i].get_first_x()) * slope);...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `runtime_error`

```
        if (in_bytes % sizeof(K) != 0)
            throw std::runtime_error("Input file size must be a multiple of " + std::to_string(sizeof(K)) + " b...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Segment`

```
    using floating_pair = std::pair<Floating, Floating>;
    using canonical_segment = typename internal::OptimalPiecewiseLinearModel<K, size_t>::Cano...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `SegmentData`

```

    struct SegmentData {
        Floating slope;    ///< The slope of the segment.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Segments`

```
 *
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Sentinel`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Store`

```

        // Store keys
        keys.reserve(std::distance(first_segment, last_segment) + need_extra_segment + 1);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Successive`

```
     *
     * Successive elements can be retrieved by calling @c operator++() on the returned iterator @c it until
     * @c it != end().
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `same`

```
     *
     * The @p in_filename must be a binary file containing a sorted sequence numbers of type @p K with the same
     * endianness of the CPU.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `satisfying`

```
    /**
     * Returns an iterator pointing to an element satisfying an orthogonal range query.
     *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `sd_vector`

```
    int64_t intercept_offset;                  ///< An offset to make the intercepts start from 0 in the bitvector.
    sdsl::sd_vector<> compressed_i...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `sd_vector_builder`

```
        auto intercepts_count = std::distance(first_intercept, last_intercept) + need_extra_segment + 1;
        sdsl::sd_vector_builder builder(max_i...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `sdsl`

```
#include "pgm_index.hpp"
#include "sdsl.hpp"

```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `search`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `second`

```
    template<typename T1, typename T2>
    constexpr static T encode(const std::pair<T1, T2> &t) { return encode(std::tuple<T1, T2>(t.first, t.second)...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `seekp`

```
        file_bytes = header_bytes + this->n * sizeof(K);
        out.seekp(0);
        write_member(header_bytes, out);
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `segment`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `segment_for_key`

```
     */
    auto segment_for_key(const K &key) const {
        size_t j;
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `segments`

```
/**
 * A variant of @ref PGMIndex that does not build a recursive structure but uses a binary search on the segments.
 *
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `segments_count`

```
     */
    size_t segments_count() const {
        return levels.back().size();
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `sel1`

```
    sdsl::sd_vector<> compressed_intercepts;   ///< The compressed bitvector storing the intercepts.
    sdsl::sd_vector<>::select_1_type sel1;     //...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## T

### `T`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Tail`

```

    template<typename Head, typename... Tail>
    constexpr static T encode(const std::tuple<Head, Tail...> &t) {
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `The`

```

    size_t n;                             ///< The number of elements in the indexed data.
    K first_key;                          ///< The smalles...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `This`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `TopLevelBitSize`

```
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize sto...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `TopLevelSize`

```
 *
 * Segments are assigned to a number of buckets specified with the @p TopLevelSize template argument. A top-level table
 * of size @p TopLevelSize ...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Type`

```
                    auto tuple_str = ((std::to_string(x) + ",") + ...);
                    throw std::runtime_error("Type is too small to encode (" +...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `Vinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2020 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


## _

### `_pdep_u64`

```
    static T load(T target, T pattern, uint8_t bit_position, uint8_t dimension) {
        auto mask = ~_pdep_u64(sdsl::bits::lo_set[bit_position], sel...
```

[↑ Back to docs](pgm_index_variants_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
