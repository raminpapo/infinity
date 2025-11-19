# Keywords Index: pgm_index.hpp

**Source:** `third_party/pgm/include/pgm/pgm_index.hpp`
**Total Keywords:** 317

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Add`

```
            if constexpr (EpsilonRecursive <= linear_search_threshold) {
                // Add bounds checking to prevent container overflow
        ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `ApproxPos`

```
 */
struct ApproxPos {
    size_t pos; ///< The approximate position of the key.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `accessing`

```
        auto it = segment_for_key(k);
        // Add bounds checking to prevent accessing beyond segments
        auto next_it = std::next(it);
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `according`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `algorithm`

```
#include "piecewise_linear_model.hpp"
#include <algorithm>
#include <cstddef>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `any`

```
 * If the key is not present, a @ref std::lower_bound search on the range finds a key that is greater or equal to the
 * sought key, if any.
 * In the...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `approximate`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `approximated`

```
     * Returns the approximate position of the specified key.
     * @param k the key whose position must be approximated
     * @return the approxima...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `around`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `auto`

```
                      std::vector<size_t> &levels_offsets) {
        auto n = (size_t) std::distance(first, last);
        if (n == 0)
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `avoid`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `BucketingPGMIndex`

```
    template<typename, size_t, size_t, uint8_t, typename>
    friend class BucketingPGMIndex;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Build`

```

        // Build first level
        auto in_fun = [&](auto i) { return K(first[i]); };
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `back`

```

        levels_offsets.push_back(0);
        segments.reserve(n / (epsilon * epsilon));
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `begin`

```
        if constexpr (EpsilonRecursive == 0) {
            return std::prev(std::upper_bound(segments.begin(), segments.begin() + segments_count(), ke...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `beyond`

```
        auto it = segment_for_key(k);
        // Add bounds checking to prevent accessing beyond segments
        auto next_it = std::next(it);
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `bool`

```

    friend inline bool operator<(const Segment &s, const K &k) { return s.key < k; }
    friend inline bool operator<(const K &k, const Segment &s) {...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `bound`

```
    size_t pos; ///< The approximate position of the key.
    size_t lo;  ///< The lower bound of the range.
    size_t hi;  ///< The upper bound of t...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `bounds`

```
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `build`

```
    template<typename RandomIt>
    static void build(RandomIt first, RandomIt last,
                      size_t epsilon, size_t epsilon_recursive,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `build_level`

```

        auto build_level = [&](auto epsilon, auto in_fun, auto out_fun, size_t last_n) {
            auto n_segments = internal::make_segmentation_pa...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `built`

```

    size_t n;                           ///< The number of elements this index was built on.
    K first_key;                        ///< The smalles...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `bytes`

```
    /**
     * Returns the size of the index in bytes.
     * @return the size of the index in bytes
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `CanonicalSegment`

```

    explicit Segment(const typename internal::OptimalPiecewiseLinearModel<K, size_t>::CanonicalSegment &cs)
        : key(cs.get_first_x()) {
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Change`

```
        if (cs_intercept > std::numeric_limits<decltype(intercept)>::max())
            throw std::overflow_error("Change the type of Segment::interce...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Constructs`

```
    /**
     * Constructs an empty index.
     */
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Copyright`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `can`

```
    /**
     * Returns the approximate position and the range where @p key can be found.
     * @param key the value of the element to search for
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `case`

```
 * sought key, if any.
 * In the case of repeated keys, the index finds the position of the first occurrence of a key.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `centered`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `checking`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `class`

```
template<typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
class PGMIndex {
protected:
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `com`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `composing`

```
    K first_key;                        ///< The smallest element.
    std::vector<Segment> segments;      ///< The segments composing the index.
    ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `const`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `constexpr`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `container`

```
            if constexpr (EpsilonRecursive <= linear_search_threshold) {
                // Add bounds checking to prevent container overflow
        ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `containing`

```
 *
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `continue`

```
                for (; lo + 1 < level_end && std::next(lo)->key <= key; ++lo)
                    continue;
                it = lo;
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `controls`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the s...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `cost`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `cs_intercept`

```
        : key(cs.get_first_x()) {
        auto[cs_slope, cs_intercept] = cs.get_floating_point_segment(key);
        if (cs_intercept > std::numeric_l...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `cs_slope`

```
        : key(cs.get_first_x()) {
        auto[cs_slope, cs_intercept] = cs.get_floating_point_segment(key);
        if (cs_intercept > std::numeric_l...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `cstddef`

```
#include <algorithm>
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>
#include <iterator>
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## D

### `data`

```
     * Constructs the index on the given sorted vector.
     * @param data the vector of keys to be indexed, must be sorted
     */
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `decltype`

```
        auto[cs_slope, cs_intercept] = cs.get_floating_point_segment(key);
        if (cs_intercept > std::numeric_limits<decltype(intercept)>::max())...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `default`

```
     */
    PGMIndex() = default;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `define`

```

#define PGM_SUB_EPS(x, epsilon) ((x) <= (epsilon) ? 0 : ((x) - (epsilon)))
#define PGM_ADD_EPS(x, epsilon, size) ((x) + (epsilon) + 2 >= (size) ? (si...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `desired`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `distance`

```
                      std::vector<size_t> &levels_offsets) {
        auto n = (size_t) std::distance(first, last);
        if (n == 0)
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `double`

```
        if constexpr (std::is_same_v<K, int64_t> || std::is_same_v<K, int32_t>)
            pos = size_t(slope * double(std::make_unsigned_t<K>(k) - k...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## E

### `EliasFanoPGMIndex`

```
    template<typename, size_t, typename>
    friend class EliasFanoPGMIndex;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Ensure`

```
                if (segments.back()(sentinel - 1) < last_n)
                    segments.emplace_back(*std::prev(last) + 1, 0, last_n); // Ensure keys...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Epsilon`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `EpsilonRecursive`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `each`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `efficient`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `element`

```

    size_t n;                           ///< The number of elements this index was built on.
    K first_key;                        ///< The smalles...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `elements`

```

    size_t n;                           ///< The number of elements this index was built on.
    K first_key;                        ///< The smalles...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `else`

```
                --n_segments;
            else {
                if (segments.back()(sentinel - 1) < last_n)
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `emplace_back`

```
                if (segments.back()(sentinel - 1) < last_n)
                    segments.emplace_back(*std::prev(last) + 1, 0, last_n); // Ensure keys...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `empty`

```
    /**
     * Constructs an empty index.
     */
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `enables`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `end`

```
    template<typename, size_t, size_t, uint8_t, typename>
    friend class BucketingPGMIndex;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `epsilon`

```

#define PGM_SUB_EPS(x, epsilon) ((x) <= (epsilon) ? 0 : ((x) - (epsilon)))
#define PGM_ADD_EPS(x, epsilon, size) ((x) + (epsilon) + 2 >= (size) ? (si...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `epsilon_recursive`

```
    static void build(RandomIt first, RandomIt last,
                      size_t epsilon, size_t epsilon_recursive,
                      std::vector...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `epsilon_value`

```

    static constexpr size_t epsilon_value = Epsilon;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `equal`

```
 * the bounds of a range where the sought key is guaranteed to be found if present.
 * If the key is not present, a @ref std::lower_bound search on th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `estimation`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `explicit`

```
     */
    explicit PGMIndex(const std::vector<K> &data) : PGMIndex(data.begin(), data.end()) {}

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## F

### `Floating`

```
 * @tparam EpsilonRecursive controls the size of the search range in the internal structure
 * @tparam Floating the floating-point type to use for slo...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `fast`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `file`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `finds`

```
 * the bounds of a range where the sought key is guaranteed to be found if present.
 * If the key is not present, a @ref std::lower_bound search on th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `first`

```
 * sought key, if any.
 * In the case of repeated keys, the index finds the position of the first occurrence of a key.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `first_key`

```
    size_t n;                           ///< The number of elements this index was built on.
    K first_key;                        ///< The smallest...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `float`

```
 * @tparam EpsilonRecursive controls the size of the search range in the internal structure
 * @tparam Floating the floating-point type to use for slo...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `floating`

```
 * @tparam EpsilonRecursive controls the size of the search range in the internal structure
 * @tparam Floating the floating-point type to use for slo...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `found`

```
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `friend`

```
    template<typename, size_t, size_t, uint8_t, typename>
    friend class BucketingPGMIndex;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `from`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## G

### `Giorgio`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `get_first_x`

```
    explicit Segment(const typename internal::OptimalPiecewiseLinearModel<K, size_t>::CanonicalSegment &cs)
        : key(cs.get_first_x()) {
        ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `get_floating_point_segment`

```
        : key(cs.get_first_x()) {
        auto[cs_slope, cs_intercept] = cs.get_floating_point_segment(key);
        if (cs_intercept > std::numeric_l...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `github`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `given`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `greater`

```
 * the bounds of a range where the sought key is guaranteed to be found if present.
 * If the key is not present, a @ref std::lower_bound search on th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `guaranteed`

```
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `gvinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## H

### `has_infinity`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `having`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `height`

```
        auto it = segments.begin() + *(levels_offsets.end() - 2);
        for (auto l = int(height()) - 2; l >= 0; --l) {
            auto level_begin...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `hpp`

```

#include "piecewise_linear_model.hpp"
#include <algorithm>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `http`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `https`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## I

### `Internally`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `in_fun`

```

        auto build_level = [&](auto epsilon, auto in_fun, auto out_fun, size_t last_n) {
            auto n_segments = internal::make_segmentation_pa...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `in_fun_rec`

```
            auto offset = levels_offsets[levels_offsets.size() - 2];
            auto in_fun_rec = [&](auto i) { return segments[offset + i].key; };
 ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `include`

```

#include "piecewise_linear_model.hpp"
#include <algorithm>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `increased`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `index`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `indexed`

```
 * This mapping is represented as a sequence of linear models (segments) which, if @p EpsilonRecursive is not zero, are
 * themselves recursively inde...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `indexes`

```
struct PGMIndex<K, Epsilon, EpsilonRecursive, Floating>::Segment {
    K key;              ///< The first key that the segment indexes.
    Floating s...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `infinity`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `inline`

```

    friend inline bool operator<(const Segment &s, const K &k) { return s.key < k; }
    friend inline bool operator<(const K &k, const Segment &s) {...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `int`

```
#include <cstddef>
#include <cstdint>
#include <iterator>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `int32_t`

```
    Floating slope;     ///< The slope of the segment.
    uint32_t intercept; ///< The intercept of the segment.

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `int64_t`

```
        size_t pos;
        if constexpr (std::is_same_v<K, int64_t> || std::is_same_v<K, int32_t>)
            pos = size_t(slope * double(std::make_...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `intercept`

```
            auto level_begin = segments.begin() + levels_offsets[l];
            auto pos = std::min<size_t>((*it)(key), std::next(it)->intercept);
  ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `internal`

```
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the size of the search range in the internal st...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `invalid_argument`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `is_same_v`

```
        size_t pos;
        if constexpr (std::is_same_v<K, int64_t> || std::is_same_v<K, int32_t>)
            pos = size_t(slope * double(std::make_...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `iterator`

```
#include <cstdint>
#include <iterator>
#include <limits>
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## K

### `K`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `key`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `keys`

```
 * sought key, if any.
 * In the case of repeated keys, the index finds the position of the first occurrence of a key.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `last`

```
    template<typename RandomIt>
    static void build(RandomIt first, RandomIt last,
                      size_t epsilon, size_t epsilon_recursive,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `last_n`

```

        auto build_level = [&](auto epsilon, auto in_fun, auto out_fun, size_t last_n) {
            auto n_segments = internal::make_segmentation_pa...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `level`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `level_begin`

```
        for (auto l = int(height()) - 2; l >= 0; --l) {
            auto level_begin = segments.begin() + levels_offsets[l];
            auto pos = st...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `level_end`

```
                // Add bounds checking to prevent container overflow
                auto level_end = segments.begin() + levels_offsets[l + 1] - 1;
  ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `level_size`

```
            } else {
                auto level_size = levels_offsets[l + 1] - levels_offsets[l] - 1;
                auto hi = level_begin + PGM_ADD_...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `levels`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `levels_offsets`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `limits`

```
#include <iterator>
#include <limits>
#include <stdexcept>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `linear`

```

#include "piecewise_linear_model.hpp"
#include <algorithm>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `linear_search_threshold`

```

            static constexpr size_t linear_search_threshold = 8 * 64 / sizeof(Segment);
            if constexpr (EpsilonRecursive <= linear_search_t...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `lower`

```
    size_t pos; ///< The approximate position of the key.
    size_t lo;  ///< The lower bound of the range.
    size_t hi;  ///< The upper bound of t...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `lower_bound`

```
 * the bounds of a range where the sought key is guaranteed to be found if present.
 * If the key is not present, a @ref std::lower_bound search on th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## M

### `make_segmentation_par`

```
        auto build_level = [&](auto epsilon, auto in_fun, auto out_fun, size_t last_n) {
            auto n_segments = internal::make_segmentation_par...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `make_unsigned_t`

```
        if constexpr (std::is_same_v<K, int64_t> || std::is_same_v<K, int32_t>)
            pos = size_t(slope * double(std::make_unsigned_t<K>(k) - k...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `makes`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `mapped`

```
                if (segments.back()(sentinel - 1) < last_n)
                    segments.emplace_back(*std::prev(last) + 1, 0, last_n); // Ensure keys...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `mapping`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `mappings`

```
 * This mapping is represented as a sequence of linear models (segments) which, if @p EpsilonRecursive is not zero, are
 * themselves recursively inde...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `max`

```
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infinity()
                                          ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `min`

```
            auto level_begin = segments.begin() + levels_offsets[l];
            auto pos = std::min<size_t>((*it)(key), std::next(it)->intercept);
  ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `models`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `more`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `must`

```
     * Constructs the index on the given sorted vector.
     * @param data the vector of keys to be indexed, must be sorted
     */
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## N

### `n_segments`

```
        auto build_level = [&](auto epsilon, auto in_fun, auto out_fun, size_t last_n) {
            auto n_segments = internal::make_segmentation_par...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `namespace`

```

namespace pgm {

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `next`

```
            auto level_begin = segments.begin() + levels_offsets[l];
            auto pos = std::min<size_t>((*it)(key), std::next(it)->intercept);
  ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `next_intercept`

```
        auto next_it = std::next(it);
        auto next_intercept = (next_it < segments.end()) ? next_it->intercept : n;
        auto pos = std::min<s...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `next_it`

```
        // Add bounds checking to prevent accessing beyond segments
        auto next_it = std::next(it);
        auto next_intercept = (next_it < seg...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `number`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `numbers`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `numeric_limits`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## O

### `OptimalPiecewiseLinearModel`

```

    explicit Segment(const typename internal::OptimalPiecewiseLinearModel<K, size_t>::CanonicalSegment &cs)
        : key(cs.get_first_x()) {
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `occurrence`

```
 * sought key, if any.
 * In the case of repeated keys, the index finds the position of the first occurrence of a key.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `off`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `offset`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `operations`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `operator`

```

    friend inline bool operator<(const Segment &s, const K &k) { return s.key < k; }
    friend inline bool operator<(const K &k, const Segment &s) {...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `order`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `org`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `other`

```
 * This mapping is represented as a sequence of linear models (segments) which, if @p EpsilonRecursive is not zero, are
 * themselves recursively inde...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `out_fun`

```

        auto build_level = [&](auto epsilon, auto in_fun, auto out_fun, size_t last_n) {
            auto n_segments = internal::make_segmentation_pa...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `overflow`

```
            if constexpr (EpsilonRecursive <= linear_search_threshold) {
                // Add bounds checking to prevent container overflow
        ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `overflow_error`

```
        if (cs_intercept > std::numeric_limits<decltype(intercept)>::max())
            throw std::overflow_error("Change the type of Segment::interce...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## P

### `PGM`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `PGMIndex`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `PGM_ADD_EPS`

```
#define PGM_SUB_EPS(x, epsilon) ((x) <= (epsilon) ? 0 : ((x) - (epsilon)))
#define PGM_ADD_EPS(x, epsilon, size) ((x) + (epsilon) + 2 >= (size) ? (siz...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `PGM_SUB_EPS`

```

#define PGM_SUB_EPS(x, epsilon) ((x) <= (epsilon) ? 0 : ((x) - (epsilon)))
#define PGM_ADD_EPS(x, epsilon, size) ((x) + (epsilon) + 2 >= (size) ? (si...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `pack`

```

#pragma pack(push, 1)

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `param`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `parameter`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `part`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `pgm`

```

namespace pgm {

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `piecewise`

```

#include "piecewise_linear_model.hpp"
#include <algorithm>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `piecewise_linear_model`

```

#include "piecewise_linear_model.hpp"
#include <algorithm>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `point`

```
 * @tparam EpsilonRecursive controls the size of the search range in the internal structure
 * @tparam Floating the floating-point type to use for slo...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `pop`

```

#pragma pack(pop)

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `pos`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `position`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `precise`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `present`

```
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `prev`

```

        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentin...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `prevent`

```
            if constexpr (EpsilonRecursive <= linear_search_threshold) {
                // Add bounds checking to prevent container overflow
        ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `protected`

```
class PGMIndex {
protected:
    template<typename, size_t, size_t, uint8_t, typename>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `public`

```

public:

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `push`

```

        levels_offsets.push_back(0);
        segments.reserve(n / (epsilon * epsilon));
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `push_back`

```

        levels_offsets.push_back(0);
        segments.reserve(n / (epsilon * epsilon));
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## Q

### `query`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## R

### `RandomIt`

```

    template<typename RandomIt>
    static void build(RandomIt first, RandomIt last,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Returns`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `range`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `recursively`

```
 * This mapping is represented as a sequence of linear models (segments) which, if @p EpsilonRecursive is not zero, are
 * themselves recursively inde...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `ref`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `repeated`

```
 * sought key, if any.
 * In the case of repeated keys, the index finds the position of the first occurrence of a key.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `represented`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `reserve`

```
        levels_offsets.push_back(0);
        segments.reserve(n / (epsilon * epsilon));

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `reserved`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `responsible`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `result`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `return`

```
 *
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `returned`

```
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the s...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `returns`

```
 *
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `reverse`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `rightmost`

```
    /**
     * Returns the segment responsible for a given key, that is, the rightmost segment having key <= the sought key.
     * @param key the val...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Segment`

```
    static_assert(Epsilon > 0);
    struct Segment;

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Sentinel`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `search`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `segment`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `segment_for_key`

```
     */
    auto segment_for_key(const K &key) const {
        if constexpr (EpsilonRecursive == 0) {
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `segments`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `segments_count`

```
        if constexpr (EpsilonRecursive == 0) {
            return std::prev(std::upper_bound(segments.begin(), segments.begin() + segments_count(), ke...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `sentinel`

```
    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::infi...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `sequence`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `set`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `should`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `size`

```
#define PGM_SUB_EPS(x, epsilon) ((x) <= (epsilon) ? 0 : ((x) - (epsilon)))
#define PGM_ADD_EPS(x, epsilon, size) ((x) + (epsilon) + 2 >= (size) ? (siz...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `size_in_bytes`

```
     */
    size_t size_in_bytes() const { return segments.size() * sizeof(Segment) + levels_offsets.size() * sizeof(size_t); }
};
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `size_t`

```
struct ApproxPos {
    size_t pos; ///< The approximate position of the key.
    size_t lo;  ///< The lower bound of the range.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `sizeof`

```

            static constexpr size_t linear_search_threshold = 8 * 64 / sizeof(Segment);
            if constexpr (EpsilonRecursive <= linear_search_t...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `slope`

```
 * @tparam EpsilonRecursive controls the size of the search range in the internal structure
 * @tparam Floating the floating-point type to use for slo...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `slopes`

```
 * @tparam EpsilonRecursive controls the size of the search range in the internal structure
 * @tparam Floating the floating-point type to use for slo...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `smaller`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `smallest`

```
    size_t n;                           ///< The number of elements this index was built on.
    K first_key;                        ///< The smallest...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `sorted`

```
/**
 * A space-efficient index that enables fast search operations on a sorted sequence of numbers.
 *
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `sought`

```
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @ref ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `space`

```

namespace pgm {

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `specified`

```
    /**
     * Returns the approximate position of the specified key.
     * @param k the key whose position must be approximated
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `starting`

```
    std::vector<Segment> segments;      ///< The segments composing the index.
    std::vector<size_t> levels_offsets; ///< The starting position of e...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `static`

```

    static_assert(Epsilon > 0);
    struct Segment;
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `static_assert`

```

    static_assert(Epsilon > 0);
    struct Segment;
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `std`

```
#include <algorithm>
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `stdexcept`

```
#include <limits>
#include <stdexcept>
#include <string>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `stores`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `string`

```
#include <stdexcept>
#include <string>
#include <type_traits>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `struct`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `structure`

```
 * @tparam Epsilon controls the size of the returned search range
 * @tparam EpsilonRecursive controls the size of the search range in the internal st...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `succinct`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## T

### `The`

```
struct ApproxPos {
    size_t pos; ///< The approximate position of the key.
    size_t lo;  ///< The lower bound of the range.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `This`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `template`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `that`

```
/**
 * A struct that stores the result of a query to a @ref PGMIndex, that is, a range [@ref lo, @ref hi)
 * centered around an approximate position @...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `their`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `themselves`

```
 * This mapping is represented as a sequence of linear models (segments) which, if @p EpsilonRecursive is not zero, are
 * themselves recursively inde...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `throw`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `time`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `to_string`

```
        if (*std::prev(last) == sentinel)
            throw std::invalid_argument("The value " + std::to_string(sentinel) + " is reserved as a sentine...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `tparam`

```
 *
 * @tparam K the type of the indexed keys
 * @tparam Epsilon controls the size of the returned search range
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `trade`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `type`

```
#include <string>
#include <type_traits>
#include <utility>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>
#include <utility>
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `typename`

```
 */
template<typename K, size_t Epsilon = 64, size_t EpsilonRecursive = 4, typename Floating = float>
class PGMIndex {
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## U

### `Unexpected`

```
        if (cs_intercept < 0)
            throw std::overflow_error("Unexpected intercept < 0");
        slope = cs_slope;
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `uint32_t`

```
    Floating slope;     ///< The slope of the segment.
    uint32_t intercept; ///< The intercept of the segment.

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `uint64`

```
        if (cs_intercept > std::numeric_limits<decltype(intercept)>::max())
            throw std::overflow_error("Change the type of Segment::interce...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `uint8_t`

```
protected:
    template<typename, size_t, size_t, uint8_t, typename>
    friend class BucketingPGMIndex;
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `upper`

```
    size_t lo;  ///< The lower bound of the range.
    size_t hi;  ///< The upper bound of the range.
};
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `upper_bound`

```
        if constexpr (EpsilonRecursive == 0) {
            return std::prev(std::upper_bound(segments.begin(), segments.begin() + segments_count(), ke...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `usage`

```
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more precise...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `uses`

```
 *
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `utility`

```
#include <type_traits>
#include <utility>
#include <vector>
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `Vinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2018 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `value`

```
 *
 * The @p Epsilon template parameter should be set according to the desired space-time trade-off. A smaller value
 * makes the estimation more prec...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `vector`

```
#include <utility>
#include <vector>

```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `void`

```

    /// Sentinel value to avoid bounds checking.
    static constexpr K sentinel = std::numeric_limits<K>::has_infinity ? std::numeric_limits<K>::inf...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `was`

```

    size_t n;                           ///< The number of elements this index was built on.
    K first_key;                        ///< The smalles...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `where`

```
 * A search returns a struct @ref ApproxPos containing an approximate position of the sought key in the sequence and
 * the bounds of a range where th...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `which`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `while`

```
        // Build upper levels
        while (epsilon_recursive && last_n > 1) {
            auto offset = levels_offsets[levels_offsets.size() - 2];
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `whose`

```
     * Returns the approximate position of the specified key.
     * @param k the key whose position must be approximated
     * @return the approxima...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_hpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


## Z

### `zero`

```
 * Internally the index uses a succinct piecewise linear mapping from keys to their position in the sorted order.
 * This mapping is represented as a ...
```

[↑ Back to docs](pgm_index_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
