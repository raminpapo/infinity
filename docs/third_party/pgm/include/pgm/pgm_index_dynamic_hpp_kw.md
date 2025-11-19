# Keywords Index: pgm_index_dynamic.hpp

**Source:** `third_party/pgm/include/pgm/pgm_index_dynamic.hpp`
**Total Keywords:** 439

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `adapted`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `advance`

```

    void advance() {
        if (unconsumed_count == 0) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `algo2`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `algorithm`

```
#include <cstdint>
#include <algorithm>
#include <cassert>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `allow`

```
     * Returns the number of elements with key that compares equal to the specified argument key, which is either 1
     * or 0 since this container d...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `already`

```
    /**
     * Inserts an element into the container if @p key does not exists in the container. If @p key already exists, the
     * corresponding va...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `alternate`

```
        // Insert new_item in sorted order in the first level
        auto alternate = true;
        auto it = std::move(level(min_level).begin(), ins...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `argument`

```
        if (base < 2 || (base & (base - 1u)) != 0)
            throw std::invalid_argument("base must be a power of two");

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `array`

```
    uint8_t used_levels;           ///< Equal to 1 + last level whose size is greater than 0, or = min_level if no data.
    std::vector<Level> levels...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `assert`

```
#include <algorithm>
#include <cassert>
#include <iterator>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `associative`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `auto`

```
        // Insert new_item in sorted order in the first level
        auto alternate = true;
        auto it = std::move(level(min_level).begin(), ins...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Bingmann`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Boost`

```
 * Johannes Singler's http://algo2.iti.uni-karlsruhe.de/singler/mcstl. These three libraries are distributed under the
 * Boost Software License 1.0. ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `back`

```
            ++used_levels;
            levels.emplace_back();
            if (i - min_index_level >= int(pgms.size()))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `base`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `been`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `begin`

```
        auto alternate = true;
        auto it = std::move(level(min_level).begin(), insertion_point, tmp_a.begin());
        *it++ = new_item;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `beginning`

```
    /**
     * Returns an iterator to the beginning.
     * @return an iterator to the beginning
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `being`

```

    const dynamic_pgm_type *super;  ///< Pointer to the container that is being iterated.
    Cursor current;                 ///< Pair (level number...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `between`

```
    /**
     * Returns a copy of the elements with key between and including @p lo and @p hi.
     * @param lo lower endpoint of the range query
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `bool`

```
    PGMType &pgm(uint8_t level) { return pgms[level - min_index_level]; }
    bool has_pgm(uint8_t level) const { return level >= min_index_level; }
 ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `break`

```
            if (slots_required <= slots_left_in_level)
                break;
            slots_required += level(i).size();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `buffer_level`

```
     * @param base determines the size of the ith level as base^i
     * @param buffer_level determines the size of level 0, equal to the sum of base^...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `buffer_max_size`

```
    const uint8_t min_index_level; ///< Minimum level on which an index is constructed.
    size_t buffer_max_size;        ///< Size of the combined u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `build`

```

        // Rebuild index, if needed
        if (has_pgm(target))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `bytes`

```
    /**
     * Returns the size of the container (data + index structure) in bytes.
     * @return the size of the container in bytes
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Called`

```

    /** Called recursively to build the initial tree. */
    Source init_winner(const Source &root) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Checks`

```
    /**
     * Checks if the container has no elements, i.e. whether begin() == end().
     * @return true if the container is empty, false otherwise
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Constructs`

```
    /**
     * Constructs an empty container.
     * @param base determines the size of the ith level as base^i
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Copy`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Copyright`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Cursor`

```

    struct Cursor {
        uint8_t level_number;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `can_delete_permanently`

```

            auto can_delete_permanently = i == used_levels - 1;
            if (can_delete_permanently)
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `cannot`

```
        if (second == tombstone)
            throw std::invalid_argument("The specified value is reserved and cannot be used.");
    }
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `cassert`

```
#include <algorithm>
#include <cassert>
#include <iterator>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `ceil_log2`

```
    bool has_pgm(uint8_t level) const { return level >= min_index_level; }
    size_t max_size(uint8_t level) const { return size_t(1) << (level * cei...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `ceil_log_base`

```
    uint8_t max_fully_allocated_level() const { return min_level + 2; }
    uint8_t ceil_log_base(size_t n) const { return (ceil_log2(n) + ceil_log2(b...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `class`

```
template<typename K, typename V, typename PGMType = PGMIndex<K, 16>>
class DynamicPGMIndex {
    class ItemA;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `clear`

```
            // Empty this level and the corresponding index
            level(i).clear();
            if (i >= max_fully_allocated_level())
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `com`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `combined`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `compare`

```
     * Returns an iterator pointing to the first element that is not less than (i.e. greater or equal to) @p key.
     * @param key key value to compa...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `compares`

```
    /**
     * Returns the number of elements with key that compares equal to the specified argument key, which is either 1
     * or 0 since this con...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `conditional_t`

```

    using Item = std::conditional_t<std::is_pointer_v<V> || std::is_arithmetic_v<V>, ItemA, ItemB>;
    using Level = std::vector<Item>;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `const`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `const_iterator`

```
    iterator lower_bound(const K &key) const {
        typename Level::const_iterator lb;
        auto lb_set = false;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `constexpr`

```
    uint8_t ceil_log_base(size_t n) const { return (ceil_log2(n) + ceil_log2(base) - 1) / ceil_log2(base); }
    constexpr static uint8_t ceil_log2(si...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `constructed`

```
    const uint8_t min_level;       ///< Levels 0..min_level are combined into one large level.
    const uint8_t min_index_level; ///< Minimum level o...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `container`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `containing`

```
     * @tparam Iterator
     * @param first, last the range containing the sorted elements to be indexed
     * @param base determines the size of the...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `contains`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `continue`

```
            if (level(i).empty())
                continue;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `corresponding`

```

            // Empty this level and the corresponding index
            level(i).clear();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `could`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `count`

```
     * or 0 since this container does not allow duplicates.
     * @param key key value of the elements to count
     * @return number of elements wit...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `create`

```

        // For each level create and position an iterator to the first key > current
        iterators.reserve(super->used_levels - super->min_level)...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `cstddef`

```
#include "pgm_index.hpp"
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>
#include <algorithm>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `current`

```
    struct Loser {
        T key;         ///< Copy of the current key in the sequence.
        Source source; ///< Index of the sequence.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## D

### `Deletes`

```

    /** Deletes the smallest element and insert a new element in its place. */
    void delete_min_insert(const T *key_ptr) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `DynamicPGMIndex`

```
template<typename K, typename V, typename PGMType = PGMIndex<K, 16>>
class DynamicPGMIndex {
    class ItemA;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `data`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `decltype`

```
            auto out_begin = (alternate ? tmp_b : tmp_a).begin();
            decltype(out_begin) out_end;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `default`

```

    LoserTree() = default;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `delete_min_insert`

```
    /** Deletes the smallest element and insert a new element in its place. */
    void delete_min_insert(const T *key_ptr) {
        auto source = lo...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `deleted`

```
            if (it != level(i).end() && it->first == key)
                return it->deleted() ? end() : iterator(this, i, it);
        }
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `determines`

```
     * Constructs an empty container.
     * @param base determines the size of the ith level as base^i
     * @param buffer_level determines the size...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `difference_type`

```

    using difference_type = typename decltype(levels)::difference_type;
    using value_type = const Item;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `distance`

```
        it = std::move(insertion_point, level(min_level).end(), it);
        auto tmp_size = std::distance(tmp_a.begin(), it);

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `does`

```
    /**
     * Inserts an element into the container if @p key does not exists in the container. If @p key already exists, the
     * corresponding va...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `duplicates`

```
     * Returns the number of elements with key that compares equal to the specified argument key, which is either 1
     * or 0 since this container d...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `dynamic_pgm_type`

```
    using level_iterator = typename Level::const_iterator;
    using dynamic_pgm_type = DynamicPGMIndex<K, V, PGMType>;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## E

### `Empty`

```

            // Empty this level and the corresponding index
            level(i).clear();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Equal`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `each`

```

        // Copy only the first of each group of pairs with same key value
        auto &target = level(used_levels - 1);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `efficient`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `element`

```
    uint8_t used_levels;           ///< Equal to 1 + last level whose size is greater than 0, or = min_level if no data.
    std::vector<Level> levels...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `elements`

```
     * @tparam Iterator
     * @param first, last the range containing the sorted elements to be indexed
     * @param base determines the size of the...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `else`

```
                out_end = merge<true, true>(tmp_begin, tmp_end, level(i).begin(), level(i).end(), out_begin);
            else
                out_end...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `emplace`

```
            ++used_levels;
            levels.emplace_back();
            if (i - min_index_level >= int(pgms.size()))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `emplace_back`

```
            ++used_levels;
            levels.emplace_back();
            if (i - min_index_level >= int(pgms.size()))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `empty`

```
        // Merge subsequent levels
        uint8_t merge_limit = level(target).empty() ? target - 1 : target;
        for (uint8_t i = 1 + min_level; ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `enable_if_t`

```

    template<typename T = V, std::enable_if_t<std::is_pointer_v<T>, int> = 0>
    static V get_tombstone() { return new std::remove_pointer_t<V>(); }
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `encountered`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `end`

```
        *it++ = new_item;
        it = std::move(insertion_point, level(min_level).end(), it);
        auto tmp_size = std::distance(tmp_a.begin(), it...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `endpoint`

```
     * Returns a copy of the elements with key between and including @p lo and @p hi.
     * @param lo lower endpoint of the range query
     * @param...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `equal`

```
     * @param base determines the size of the ith level as base^i
     * @param buffer_level determines the size of level 0, equal to the sum of base^...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `equivalent`

```
    /**
     * Finds an element with key equivalent to @p key.
     * @param key key value of the element to search for
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `erase`

```
     */
    void erase(const K &key) { insert(Item(key)); }

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `exists`

```
    /**
     * Inserts an element into the container if @p key does not exists in the container. If @p key already exists, the
     * corresponding va...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `explicit`

```

    explicit LoserTree(const Source &ik) : k(next_pow2(ik)), losers(2 * k) {
        for (auto i = ik - 1u; i < k; ++i) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## F

### `Finds`

```
    /**
     * Finds an element with key equivalent to @p key.
     * @param key key value of the element to search for
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `For`

```

        // For each level create and position an iterator to the first key > current
        iterators.reserve(super->used_levels - super->min_level)...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `false`

```
            else
                out_end = merge<false, true>(tmp_begin, tmp_end, level(i).begin(), level(i).end(), out_begin);
            tmp_size =...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `file`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `find`

```
     */
    iterator find(const K &key) const {
        for (auto i = min_level; i < used_levels; ++i) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `first`

```

        // Insert new_item in sorted order in the first level
        auto alternate = true;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `first1`

```
    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 fi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `first2`

```
    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 fi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `flag`

```
class DynamicPGMIndex<K, V, PGMType>::ItemB {
    bool flag;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `forward_iterator_tag`

```
    using reference = const Item &;
    using iterator_category = std::forward_iterator_tag;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `found`

```
     * @param key key value of the element to search for
     * @return an iterator to an element with key equivalent to @p key. If no such element is...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `friend`

```
class DynamicPGMIndex<K, V, PGMType>::Iterator {
    friend class DynamicPGMIndex;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `from`

```
    /**
     * Removes the specified element from the container.
     * @param key key value of the element to remove
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## G

### `Giorgio`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `get_tombstone`

```
    template<typename T = V, std::enable_if_t<std::is_pointer_v<T>, int> = 0>
    static V get_tombstone() { return new std::remove_pointer_t<V>(); }

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `github`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `given`

```
     * @param key key value of the elements to count
     * @return number of elements with the given key, which is either 1 or 0.
     */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `greater`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `group`

```

        // Copy only the first of each group of pairs with same key value
        auto &target = level(used_levels - 1);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `gvinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## H

### `half`

```
        while (n > 1) {
            auto half = n / 2;
            __builtin_prefetch(&*(first + half / 2), 0, 0);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `has`

```
    PGMType &pgm(uint8_t level) { return pgms[level - min_index_level]; }
    bool has_pgm(uint8_t level) const { return level >= min_index_level; }
 ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `has_pgm`

```
    PGMType &pgm(uint8_t level) { return pgms[level - min_index_level]; }
    bool has_pgm(uint8_t level) const { return level >= min_index_level; }
 ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `hash`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `have`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `hi_first`

```
            auto lo_last = level(i).end();
            auto hi_first = level(i).begin();
            auto hi_last = level(i).end();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `hi_last`

```
            auto hi_first = level(i).begin();
            auto hi_last = level(i).end();
            if (has_pgm(i)) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `hpp`

```

#include "pgm_index.hpp"
#include <cstddef>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `http`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `https`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## I

### `In1`

```

    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 f...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `In2`

```

    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 f...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Index`

```
 * @tparam V the type of a value
 * @tparam PGMType the type of @ref PGMIndex to use in the container
 */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Initializes`

```

    /** Initializes the tree. */
    void init() { losers[0] = losers[init_winner(1)]; }
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Insert`

```

        // Insert new_item in sorted order in the first level
        auto alternate = true;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Inserts`

```
    /**
     * Inserts an element into the container if @p key does not exists in the container. If @p key already exists, the
     * corresponding va...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Item`

```
class DynamicPGMIndex {
    class ItemA;
    class ItemB;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `ItemA`

```
class DynamicPGMIndex {
    class ItemA;
    class ItemB;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `ItemB`

```
    class ItemA;
    class ItemB;
    class Iterator;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Iterator`

```
    class ItemB;
    class Iterator;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `iff`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `implementation`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `include`

```

#include "pgm_index.hpp"
#include <cstddef>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `including`

```
    /**
     * Returns a copy of the elements with key between and including @p lo and @p hi.
     * @param lo lower endpoint of the range query
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `index`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `index_level`

```
    const uint8_t min_level;       ///< Levels 0..min_level are combined into one large level.
    const uint8_t min_index_level; ///< Minimum level o...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `index_size_in_bytes`

```
            bytes += l.size() * sizeof(Item);
        return index_size_in_bytes() + bytes;
    }
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `indexed`

```
     * @tparam Iterator
     * @param first, last the range containing the sorted elements to be indexed
     * @param base determines the size of the...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `init`

```

    /** Called recursively to build the initial tree. */
    Source init_winner(const Source &root) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `init_winner`

```
    /** Called recursively to build the initial tree. */
    Source init_winner(const Source &root) {
        if (root >= k)
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `initial`

```

    /** Called recursively to build the initial tree. */
    Source init_winner(const Source &root) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `initialize`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `initialized`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `insert`

```
                        size_t size_hint,
                        typename Level::iterator insertion_point) {
        Level tmp_a(size_hint + level(ta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `insert_or_assign`

```
     */
    void insert_or_assign(const K &key, const V &value) { insert(Item(key, value)); }

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `insert_start`

```
    /** Inserts the initial element of the sequence source. */
    void insert_start(const T *key_ptr, const Source &source) {
        Source pos = k ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `insertion_point`

```
                        size_t size_hint,
                        typename Level::iterator insertion_point) {
        Level tmp_a(size_hint + level(ta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `int`

```
#include <cstddef>
#include <cstdint>
#include <algorithm>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `internal`

```

namespace internal {

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `into`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `invalid_argument`

```
        if (base < 2 || (base & (base - 1u)) != 0)
            throw std::invalid_argument("base must be a power of two");

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `is_arithmetic_v`

```

    using Item = std::conditional_t<std::is_pointer_v<V> || std::is_arithmetic_v<V>, ItemA, ItemB>;
    using Level = std::vector<Item>;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `is_pointer_v`

```

    using Item = std::conditional_t<std::is_pointer_v<V> || std::is_arithmetic_v<V>, ItemA, ItemB>;
    using Level = std::vector<Item>;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `it_hi`

```
            auto it_lo = lower_bound_bl(lo_first, lo_last, lo);
            auto it_hi = std::upper_bound(std::max(it_lo, hi_first), hi_last, hi);
   ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `it_lo`

```

            auto it_lo = lower_bound_bl(lo_first, lo_last, lo);
            auto it_hi = std::upper_bound(std::max(it_lo, hi_first), hi_last, hi);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `it_min`

```
        auto step = [&] {
            auto &it_min = iterators[tree.min_source()];
            auto level_number = it_min.level_number;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `iterated`

```

    const dynamic_pgm_type *super;  ///< Pointer to the container that is being iterated.
    Cursor current;                 ///< Pair (level number...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `iterator`

```
#include <cassert>
#include <iterator>
#include <limits>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `iterator_category`

```
    using reference = const Item &;
    using iterator_category = std::forward_iterator_tag;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `iterators`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `ith`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `iti`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `its`

```
#include <iterator>
#include <limits>
#include <memory>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## J

### `Johannes`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## K

### `K`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `karlsruhe`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `key`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `key_ptr`

```
    /** Inserts the initial element of the sequence source. */
    void insert_start(const T *key_ptr, const Source &source) {
        Source pos = k ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `key_type`

```

    using key_type = K;
    using mapped_type = V;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `keys`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Level`

```
    using Item = std::conditional_t<std::is_pointer_v<V> || std::is_arithmetic_v<V>, ItemA, ItemB>;
    using Level = std::vector<Item>;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Levels`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Loser`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `LoserTree`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `large`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `last`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `last1`

```
    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 fi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `last2`

```
    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 fi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lazy_initialize`

```

    void lazy_initialize() {
        if (initialized)
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lb_level`

```
        auto lb_set = false;
        uint8_t lb_level;
        std::set<K> deleted;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lb_set`

```
        typename Level::const_iterator lb;
        auto lb_set = false;
        uint8_t lb_level;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `leaf`

```
    uint8_t unconsumed_count;       ///< Number of iterators that have not yet reached the end.
    internal::LoserTree<K> tree;    ///< Tournament tr...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `left`

```
        for (i = min_level + 1; i < used_levels; ++i) {
            auto slots_left_in_level = max_size(i) - level(i).size();
            if (slots_re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `level`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `level_iterator`

```

    using level_iterator = typename Level::const_iterator;
    using dynamic_pgm_type = DynamicPGMIndex<K, V, PGMType>;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `level_number`

```
    struct Cursor {
        uint8_t level_number;
        level_iterator iterator;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `levels`

```
    const uint8_t min_index_level; ///< Minimum level on which an index is constructed.
    size_t buffer_max_size;        ///< Size of the combined u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `libraries`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `limits`

```
#include <iterator>
#include <limits>
#include <memory>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lo_first`

```

            auto lo_first = level(i).begin();
            auto lo_last = level(i).end();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lo_last`

```
            auto lo_first = level(i).begin();
            auto lo_last = level(i).end();
            auto hi_first = level(i).begin();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `long`

```
    uint8_t ceil_log_base(size_t n) const { return (ceil_log2(n) + ceil_log2(base) - 1) / ceil_log2(base); }
    constexpr static uint8_t ceil_log2(si...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `loser`

```
    Source k;                  ///< Smallest power of 2 greater than the number of nodes.
    std::vector<Loser> losers; ///< Vector of size 2k contai...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `losers`

```
    Source k;                  ///< Smallest power of 2 greater than the number of nodes.
    std::vector<Loser> losers; ///< Vector of size 2k contai...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lower`

```
    void insert(const Item &new_item) {
        auto insertion_point = lower_bound_bl(level(min_level).begin(), level(min_level).end(), new_item);
   ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lower_bound`

```
    void insert(const Item &new_item) {
        auto insertion_point = lower_bound_bl(level(min_level).begin(), level(min_level).end(), new_item);
   ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `lower_bound_bl`

```
    void insert(const Item &new_item) {
        auto insertion_point = lower_bound_bl(level(min_level).begin(), level(min_level).end(), new_item);
   ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## M

### `Merge`

```

        // Merge subsequent levels
        uint8_t merge_limit = level(target).empty() ? target - 1 : target;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Minimum`

```
    const uint8_t min_level;       ///< Levels 0..min_level are combined into one large level.
    const uint8_t min_index_level; ///< Minimum level o...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Move`

```

    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 f...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `mapped_type`

```
    using key_type = K;
    using mapped_type = V;
    using value_type = Item;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `max`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `max_fully_allocated_level`

```
    size_t max_size(uint8_t level) const { return size_t(1) << (level * ceil_log2(base)); }
    uint8_t max_fully_allocated_level() const { return min...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `max_size`

```
    const uint8_t min_index_level; ///< Minimum level on which an index is constructed.
    size_t buffer_max_size;        ///< Size of the combined u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `maximum`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `mcstl`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `members`

```
    Cursor current;                 ///< Pair (level number, iterator to the current element).
    bool initialized;               ///< true iff the m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `memory`

```
#include <limits>
#include <memory>
#include <new>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `merge`

```

    void pairwise_merge(const Item &new_item,
                        uint8_t target,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `merge_limit`

```
        // Merge subsequent levels
        uint8_t merge_limit = level(target).empty() ? target - 1 : target;
        for (uint8_t i = 1 + min_level; ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `min`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `min_index_level`

```
    const uint8_t min_level;       ///< Levels 0..min_level are combined into one large level.
    const uint8_t min_index_level; ///< Minimum level o...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `min_level`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `min_source`

```
    /** Returns the index of the sequence with the smallest element. */
    Source min_source() const {
        assert(losers[0].source != std::numeri...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `minimum`

```
     * @param buffer_level determines the size of level 0, equal to the sum of base^i for i = 0, ..., buffer_level
     * @param index_level the minim...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `more`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `move`

```
        auto alternate = true;
        auto it = std::move(level(min_level).begin(), insertion_point, tmp_a.begin());
        *it++ = new_item;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `must`

```
        if (base < 2 || (base & (base - 1u)) != 0)
            throw std::invalid_argument("base must be a power of two");

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## N

### `Number`

```
    bool initialized;               ///< true iff the members tree and iterators have been initialized.
    uint8_t unconsumed_count;       ///< Numbe...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `namespace`

```

namespace pgm {

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `need_new_level`

```

        auto need_new_level = i == used_levels;
        if (need_new_level) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `needed`

```

        // Rebuild index, if needed
        if (has_pgm(target))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `new`

```
#include <memory>
#include <new>
#include <set>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `new_item`

```

    void pairwise_merge(const Item &new_item,
                        uint8_t target,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `next_pow2`

```

    static uint64_t next_pow2(uint64_t x) {
        return x == 1 ? 1 : uint64_t(1) << (sizeof(unsigned long long) * 8 - __builtin_clzll(x - 1));
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `nodes`

```

    Source k;                  ///< Smallest power of 2 greater than the number of nodes.
    std::vector<Loser> losers; ///< Vector of size 2k conta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `nullptr`

```
            if (it_min.iterator == super->level(level_number).end()) {
                tree.delete_min_insert(nullptr);
                --unconsumed_c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `number`

```
    /**
     * Returns the number of elements with key that compares equal to the specified argument key, which is either 1
     * or 0 since this con...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `numeric_limits`

```
     */
    iterator begin() const { return lower_bound(std::numeric_limits<K>::min()); }

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## O

### `OutIterator`

```

    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 f...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `one`

```
    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are c...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `only`

```

        // Copy only the first of each group of pairs with same key value
        auto &target = level(used_levels - 1);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `operator`

```

    Iterator &operator++() {
        lazy_initialize();
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `order`

```

        // Insert new_item in sorted order in the first level
        auto alternate = true;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `org`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `otherwise`

```
     * Checks if the container has no elements, i.e. whether begin() == end().
     * @return true if the container is empty, false otherwise
     */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `out`

```
            auto tmp_end = tmp_begin + tmp_size;
            auto out_begin = (alternate ? tmp_b : tmp_a).begin();
            decltype(out_begin) out...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `out_begin`

```
            auto tmp_end = tmp_begin + tmp_size;
            auto out_begin = (alternate ? tmp_b : tmp_a).begin();
            decltype(out_begin) out...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `out_end`

```
            auto out_begin = (alternate ? tmp_b : tmp_a).begin();
            decltype(out_begin) out_end;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `out_it`

```
            auto tmp_it = (alternate ? tmp_a : tmp_b).begin();
            auto out_it = (alternate ? tmp_b : tmp_a).begin();
            tmp_size = s...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## P

### `PGM`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `PGMIndex`

```
 * @tparam V the type of a value
 * @tparam PGMType the type of @ref PGMIndex to use in the container
 */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `PGMType`

```
 * @tparam V the type of a value
 * @tparam PGMType the type of @ref PGMIndex to use in the container
 */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Pair`

```
    const dynamic_pgm_type *super;  ///< Pointer to the container that is being iterated.
    Cursor current;                 ///< Pair (level number,...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Pointer`

```

    const dynamic_pgm_type *super;  ///< Pointer to the container that is being iterated.
    Cursor current;                 ///< Pair (level number...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pack`

```

#pragma pack(push, 1)

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pair`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pairs`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pairwise_merge`

```

    void pairwise_merge(const Item &new_item,
                        uint8_t target,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `param`

```
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
 * @tparam V the type of a value
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `part`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pgm`

```

#include "pgm_index.hpp"
#include <cstddef>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pgm_index`

```

#include "pgm_index.hpp"
#include <cstddef>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pgms`

```
    std::vector<Level> levels;     ///< (i-min_level)th element is the data array at the ith level.
    std::vector<PGMType> pgms;     ///< (i-min_ind...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `place`

```
            ++used_levels;
            levels.emplace_back();
            if (i - min_index_level >= int(pgms.size()))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pointer`

```

    using Item = std::conditional_t<std::is_pointer_v<V> || std::is_arithmetic_v<V>, ItemA, ItemB>;
    using Level = std::vector<Item>;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pointing`

```
    /**
     * Returns an iterator pointing to the first element that is not less than (i.e. greater or equal to) @p key.
     * @param key key value ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pop`

```

#pragma pack(pop)

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pos`

```
    void insert_start(const T *key_ptr, const Source &source) {
        Source pos = k + source;
        assert(pos < losers.size());
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `position`

```

        // For each level create and position an iterator to the first key > current
        iterators.reserve(super->used_levels - super->min_level)...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `power`

```
        if (base < 2 || (base & (base - 1u)) != 0)
            throw std::invalid_argument("base must be a power of two");

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `prev`

```
        while (++first != last) {
            if (first->first < std::prev(out)->first)
                throw std::invalid_argument("Range is not sort...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `private`

```

private:

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `public`

```

public:

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `push`

```

#pragma pack(push, 1)

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## Q

### `query`

```
     * Returns a copy of the elements with key between and including @p lo and @p hi.
     * @param lo lower endpoint of the range query
     * @param...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## R

### `RandomIt`

```

    template<class RandomIt>
    static RandomIt lower_bound_bl(RandomIt first, RandomIt last, const K &x) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Range`

```
            if (first->first < std::prev(out)->first)
                throw std::invalid_argument("Range is not sorted");
            if (first->first...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Rebuild`

```

        // Rebuild index, if needed
        if (has_pgm(target))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Removes`

```
    /**
     * Removes the specified element from the container.
     * @param key key value of the element to remove
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Returns`

```
    /**
     * Returns a copy of the elements with key between and including @p lo and @p hi.
     * @param lo lower endpoint of the range query
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `range`

```
    /**
     * Constructs the container on the sorted data in the range [first, last).
     * @tparam Iterator
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `range_size`

```
            auto it_hi = std::upper_bound(std::max(it_lo, hi_first), hi_last, hi);
            auto range_size = std::distance(it_lo, it_hi);
        ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `reached`

```
    bool initialized;               ///< true iff the members tree and iterators have been initialized.
    uint8_t unconsumed_count;       ///< Numbe...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `recursively`

```

    /** Called recursively to build the initial tree. */
    Source init_winner(const Source &root) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `ref`

```
 * @tparam V the type of a value
 * @tparam PGMType the type of @ref PGMIndex to use in the container
 */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `reference`

```
    using pointer = const Item *;
    using reference = const Item &;
    using iterator_category = std::forward_iterator_tag;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `remove`

```
     * Removes the specified element from the container.
     * @param key key value of the element to remove
     */
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `remove_pointer_t`

```
    template<typename T = V, std::enable_if_t<std::is_pointer_v<T>, int> = 0>
    static V get_tombstone() { return new std::remove_pointer_t<V>(); }

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `reserve`

```
        levels.resize(32 - used_levels);
        level(min_level).reserve(buffer_max_size);
        for (uint8_t i = min_level + 1; i < max_fully_allo...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `reserved`

```
        if (second == tombstone)
            throw std::invalid_argument("The specified value is reserved and cannot be used.");
    }
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `resize`

```
        level(target) = std::move(alternate ? tmp_a : tmp_b);
        level(target).resize(tmp_size);

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `result`

```

        std::vector<std::pair<K, V>> result;
        result.reserve((alternate ? tmp_a : tmp_b).size());
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `return`

```

    const Level &level(uint8_t level) const { return levels[level - min_level]; }
    const PGMType &pgm(uint8_t level) const { return pgms[level - m...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `returned`

```
     * @param key key value of the element to search for
     * @return an iterator to an element with key equivalent to @p key. If no such element is...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `rhs`

```

    bool operator==(const Iterator &rhs) const {
        return current.level_number == rhs.current.level_number && current.iterator == rhs.current.i...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `right`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `root`

```
    /** Called recursively to build the initial tree. */
    Source init_winner(const Source &root) {
        if (root >= k)
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Singler`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Size`

```
    const uint8_t min_index_level; ///< Minimum level on which an index is constructed.
    size_t buffer_max_size;        ///< Size of the combined u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `SkipDeleted`

```

    template<bool SkipDeleted, bool Move, typename In1, typename In2, typename OutIterator>
    static OutIterator merge(In1 first1, In1 last1, In2 f...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Smallest`

```

    Source k;                  ///< Smallest power of 2 greater than the number of nodes.
    std::vector<Loser> losers; ///< Vector of size 2k conta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Software`

```
 * Johannes Singler's http://algo2.iti.uni-karlsruhe.de/singler/mcstl. These three libraries are distributed under the
 * Boost Software License 1.0. ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Source`

```
class LoserTree {
    using Source = uint8_t;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `same`

```

        // Copy only the first of each group of pairs with same key value
        auto &target = level(used_levels - 1);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `satisfying`

```
     * @param hi upper endpoint of the range query, must be greater than or equal to @p lo
     * @return a vector of key-value pairs satisfying the r...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `scanning`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `search`

```
     * @param buffer_level determines the size of level 0, equal to the sum of base^i for i = 0, ..., buffer_level
     * @param index_level the minim...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `searches`

```
     * @param buffer_level determines the size of level 0, equal to the sum of base^i for i = 0, ..., buffer_level
     * @param index_level the minim...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `second`

```
        auto out = target.begin();
        *out++ = Item(first->first, first->second);
        while (++first != last) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `sequence`

```
    struct Loser {
        T key;         ///< Copy of the current key in the sequence.
        Source source; ///< Index of the sequence.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `set`

```
#include <new>
#include <set>
#include <stdexcept>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `shrink_to_fit`

```
            if (i >= max_fully_allocated_level())
                level(i).shrink_to_fit();
            if (has_pgm(i))
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `since`

```
     * Returns the number of elements with key that compares equal to the specified argument key, which is either 1
     * or 0 since this container d...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `singler`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `size`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `size_hint`

```
                        uint8_t target,
                        size_t size_hint,
                        typename Level::iterator insertion_point) {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `size_in_bytes`

```
     */
    size_t size_in_bytes() const {
        size_t bytes = levels.size() * sizeof(Level);
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `size_t`

```
    const uint8_t min_index_level; ///< Minimum level on which an index is constructed.
    size_t buffer_max_size;        ///< Size of the combined u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `size_type`

```
    using value_type = Item;
    using size_type = size_t;
    using iterator = Iterator;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `sizeof`

```
    uint8_t ceil_log_base(size_t n) const { return (ceil_log2(n) + ceil_log2(base) - 1) / ceil_log2(base); }
    constexpr static uint8_t ceil_log2(si...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `slots_left_in_level`

```
        for (i = min_level + 1; i < used_levels; ++i) {
            auto slots_left_in_level = max_size(i) - level(i).size();
            if (slots_re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `slots_required`

```

        size_t slots_required = buffer_max_size + 1;
        uint8_t i;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `smallest`

```

    /** Returns the index of the sequence with the smallest element. */
    Source min_source() const {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `sorted`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `source`

```
        T key;         ///< Copy of the current key in the sequence.
        Source source; ///< Index of the sequence.
    };
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `specified`

```
    /**
     * Removes the specified element from the container.
     * @param key key value of the element to remove
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `speed`

```
     * @param buffer_level determines the size of level 0, equal to the sum of base^i for i = 0, ..., buffer_level
     * @param index_level the minim...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `static`

```
    uint8_t ceil_log_base(size_t n) const { return (ceil_log2(n) + ceil_log2(base) - 1) / ceil_log2(base); }
    constexpr static uint8_t ceil_log2(si...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `std`

```
#include "pgm_index.hpp"
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `stdexcept`

```
#include <set>
#include <stdexcept>
#include <type_traits>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `step`

```

        auto step = [&] {
            auto &it_min = iterators[tree.min_source()];
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `struct`

```
    const uint8_t min_level;       ///< Levels 0..min_level are combined into one large level.
    const uint8_t min_index_level; ///< Minimum level o...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `structure`

```
    /**
     * Returns the size of the container (data + index structure) in bytes.
     * @return the size of the container in bytes
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `stxxl`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `subsequent`

```

        // Merge subsequent levels
        uint8_t merge_limit = level(target).empty() ? target - 1 : target;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `such`

```
     * @param key key value of the element to search for
     * @return an iterator to an element with key equivalent to @p key. If no such element is...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `sum`

```
     * @param base determines the size of the ith level as base^i
     * @param buffer_level determines the size of level 0, equal to the sum of base^...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `super`

```

    const dynamic_pgm_type *super;  ///< Pointer to the container that is being iterated.
    Cursor current;                 ///< Pair (level number...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `swap`

```
            if (losers[pos].key < key || (key >= losers[pos].key && losers[pos].source < source)) {
                std::swap(losers[pos].source, sour...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## T

### `T`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `TODO`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `The`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `These`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `This`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Timo`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Tournament`

```
    uint8_t unconsumed_count;       ///< Number of iterators that have not yet reached the end.
    internal::LoserTree<K> tree;    ///< Tournament tr...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `table`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `target`

```
    void pairwise_merge(const Item &new_item,
                        uint8_t target,
                        size_t size_hint,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `template`

```
 */
template<typename K, typename V, typename PGMType = PGMIndex<K, 16>>
class DynamicPGMIndex {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `than`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `that`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `three`

```
/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti.u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `throw`

```
        if (base < 2 || (base & (base - 1u)) != 0)
            throw std::invalid_argument("base must be a power of two");

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `time`

```
    size_t size() const {
        // TODO: scanning the levels and using a hash table for the encountered keys could be more time efficient
        re...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tlx`

```

/* LoserTree implementation adapted from Timo Bingmann's https://tlx.github.io and http://stxxl.org, and from
 * Johannes Singler's http://algo2.iti....
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp`

```
                        typename Level::iterator insertion_point) {
        Level tmp_a(size_hint + level(target).size());
        Level tmp_b(size_hi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp_a`

```
                        typename Level::iterator insertion_point) {
        Level tmp_a(size_hint + level(target).size());
        Level tmp_b(size_hi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp_b`

```
        Level tmp_a(size_hint + level(target).size());
        Level tmp_b(size_hint + level(target).size());

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp_begin`

```
        for (uint8_t i = 1 + min_level; i <= merge_limit; ++i, alternate = !alternate) {
            auto tmp_begin = (alternate ? tmp_a : tmp_b).begi...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp_end`

```
            auto tmp_begin = (alternate ? tmp_a : tmp_b).begin();
            auto tmp_end = tmp_begin + tmp_size;
            auto out_begin = (alter...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp_it`

```
            (alternate ? tmp_b : tmp_a).resize(tmp_size + range_size);
            auto tmp_it = (alternate ? tmp_a : tmp_b).begin();
            auto...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tmp_size`

```
        it = std::move(insertion_point, level(min_level).end(), it);
        auto tmp_size = std::distance(tmp_a.begin(), it);

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tombstone`

```
class DynamicPGMIndex<K, V, PGMType>::ItemA {
    const static V tombstone;

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tparam`

```
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
 * @tparam V the type of a value
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `tree`

```
    Source k;                  ///< Smallest power of 2 greater than the number of nodes.
    std::vector<Loser> losers; ///< Vector of size 2k contai...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `true`

```
        // Insert new_item in sorted order in the first level
        auto alternate = true;
        auto it = std::move(level(min_level).begin(), ins...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `two`

```
        if (base < 2 || (base & (base - 1u)) != 0)
            throw std::invalid_argument("base must be a power of two");

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `type`

```
#include <stdexcept>
#include <type_traits>
#include <utility>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `type_traits`

```
#include <stdexcept>
#include <type_traits>
#include <utility>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `typename`

```
 */
template<typename K, typename V, typename PGMType = PGMIndex<K, 16>>
class DynamicPGMIndex {
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `uint64_t`

```

    static uint64_t next_pow2(uint64_t x) {
        return x == 1 ? 1 : uint64_t(1) << (sizeof(unsigned long long) * 8 - __builtin_clzll(x - 1));
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `uint8_t`

```

    const uint8_t base;            ///< base^i is the maximum size of the ith level.
    const uint8_t min_level;       ///< Levels 0..min_level are ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `unconsumed_count`

```
    bool initialized;               ///< true iff the members tree and iterators have been initialized.
    uint8_t unconsumed_count;       ///< Numbe...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `uni`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `unique`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `unsigned`

```
    static uint64_t next_pow2(uint64_t x) {
        return x == 1 ? 1 : uint64_t(1) << (sizeof(unsigned long long) * 8 - __builtin_clzll(x - 1));
    ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `update`

```
     * Inserts an element into the container if @p key does not exists in the container. If @p key already exists, the
     * corresponding value is u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `updated`

```
     * Inserts an element into the container if @p key does not exists in the container. If @p key already exists, the
     * corresponding value is u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `upper`

```
    const uint8_t min_index_level; ///< Minimum level on which an index is constructed.
    size_t buffer_max_size;        ///< Size of the combined u...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `upper_bound`

```
            auto it_lo = lower_bound_bl(lo_first, lo_last, lo);
            auto it_hi = std::upper_bound(std::max(it_lo, hi_first), hi_last, hi);
   ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `used`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `used_levels`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `using`

```

    using Item = std::conditional_t<std::is_pointer_v<V> || std::is_arithmetic_v<V>, ItemA, ItemB>;
    using Level = std::vector<Item>;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `utility`

```
#include <type_traits>
#include <utility>
#include <vector>
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## V

### `V`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Vector`

```
    Source k;                  ///< Smallest power of 2 greater than the number of nodes.
    std::vector<Loser> losers; ///< Vector of size 2k contai...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `Vinciguerra`

```
// This file is part of PGM-index <https://github.com/gvinciguerra/PGM-index>.
// Copyright (c) 2019 Giorgio Vinciguerra.
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `value`

```
/**
 * A sorted associative container that contains key-value pairs with unique keys.
 * @tparam K the type of a key
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `value_type`

```
    using mapped_type = V;
    using value_type = Item;
    using size_type = size_t;
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `vector`

```
#include <utility>
#include <vector>

```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `void`

```

    void pairwise_merge(const Item &new_item,
                        uint8_t target,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `whether`

```
    /**
     * Checks if the container has no elements, i.e. whether begin() == end().
     * @return true if the container is empty, false otherwise
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `which`

```
    const uint8_t min_level;       ///< Levels 0..min_level are combined into one large level.
    const uint8_t min_index_level; ///< Minimum level o...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `while`

```
        *out++ = Item(first->first, first->second);
        while (++first != last) {
            if (first->first < std::prev(out)->first)
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `whose`

```
    size_t buffer_max_size;        ///< Size of the combined upper levels, i.e. max_size(0) + ... + max_size(min_level).
    uint8_t used_levels;     ...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `yet`

```
    bool initialized;               ///< true iff the members tree and iterators have been initialized.
    uint8_t unconsumed_count;       ///< Numbe...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pgm_index_dynamic_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
