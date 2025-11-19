# Keywords Index: loser_tree.cppm

**Source:** `src/storage/invertedindex/common/loser_tree.cppm`
**Total Keywords:** 101

---


## A

### `and`

```

    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](loser_tree_cppm_docs.md)


## B

### `blob`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `bool`

```
        // flag, true if is a virtual maximum sentinel
        bool sup;
        Source source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## C

### `Comparator`

```

export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `class`

```
export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
public:
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `cmp`

```

    Comparator cmp_;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `cmp_`

```

    Comparator cmp_;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `com`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `competition`

```

    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `compute`

```

    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `const`

```
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `constexpr`

```
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `container`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `current`

```

    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## D

### `Delete`

```

    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `DeleteTopInsert`

```
    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
        assert(sup == (keyp ==...
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## E

### `element`

```

    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `else`

```
                    losers_[i].key = *keyp;
                } else {
                    losers_[i].key = ValueType();
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `explicit`

```
public:
    explicit LoserTreeBase(const Source &k, const Comparator &cmp = Comparator())
        : ik_(k), k_(round_up_to_power_of_two(k)), losers_(2...
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `export`

```

export module infinity_core:loser_tree;

```

[↑ Back to docs](loser_tree_cppm_docs.md)


## F

### `false`

```
            }
            first_insert_ = false;
        } else {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `first_insert_`

```

    bool first_insert_;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `flag`

```
    struct Loser {
        // flag, true if is a virtual maximum sentinel
        bool sup;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `for`

```
        --n;
        for (size_t k = 1; k != 8 * sizeof(n); k <<= 1) {
            n |= n >> k;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## G

### `github`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `greater`

```

export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## H

### `hpp`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `https`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)


## I

### `Init`

```
    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
        if (root >= k_) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `InitWinner`

```
    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
        if (root >= k_) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `InsertStart`

```

    void InsertStart(const ValueType *keyp, const Source &source, bool sup) {
        Source pos = k_ + source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `ik_`

```
    // The number of nodes in the tree.
    const Source ik_;
    // The next greater power of two of ik_.
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `infinity`

```

export module infinity_core:loser_tree;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:loser_tree;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `inline`

```
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
        --n;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `insert`

```

    bool first_insert_;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `invalid_`

```
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## K

### `key`

```
        Source source;
        ValueType key;
    };
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `keyp`

```

    void InsertStart(const ValueType *keyp, const Source &source, bool sup) {
        Source pos = k_ + source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## L

### `Loser`

```
export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
public:
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `LoserTree`

```
export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
public:
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `LoserTreeBase`

```
export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
public:
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `left`

```
        }
        Source left = InitWinner(2 * root);
        Source right = InitWinner(2 * root + 1);
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `loser_tree`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `losers_`

```

    std::vector<Loser> losers_;

```

[↑ Back to docs](loser_tree_cppm_docs.md)


## M

### `master`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `maximum`

```
    struct Loser {
        // flag, true if is a virtual maximum sentinel
        bool sup;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `minimum`

```

    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](loser_tree_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `new`

```

    // Delete the current minimum and insert a new element.
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `next`

```
    const Source ik_;
    // The next greater power of two of ik_.
    const Source k_;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `nodes`

```

    // The number of nodes in the tree.
    const Source ik_;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `nothing`

```
            } else if (Super::losers_[pos].sup) {
                // do nothing
            } else if (Super::cmp_(Super::losers_[pos].key, key)) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `nullptr`

```
    void DeleteTopInsert(const ValueType *keyp, bool sup) {
        assert(sup == (keyp == nullptr));
        Source source = Super::losers_[0].source...
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `number`

```

    // The number of nodes in the tree.
    const Source ik_;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## P

### `player`

```

    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `pos`

```
    void InsertStart(const ValueType *keyp, const Source &source, bool sup) {
        Source pos = k_ + source;
        losers_[pos].source = source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `power`

```
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
        --n;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `protected`

```

protected:
    struct Loser {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `public`

```
class LoserTreeBase {
public:
    using Source = u32;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## R

### `Recursively`

```

    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `Refers`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `return`

```
        ++n;
        return n;
    }
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `right`

```
        Source left = InitWinner(2 * root);
        Source right = InitWinner(2 * root + 1);
        if (losers_[right].sup || (!losers_[left].sup && ...
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `root`

```

    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `round_up_to_power_of_two`

```
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
        --n;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## S

### `Source`

```
public:
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `Super`

```
public:
    using Super = LoserTreeBase<ValueType, Comparator>;
    using Source = typename Super::Source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `sentinel`

```
    struct Loser {
        // flag, true if is a virtual maximum sentinel
        bool sup;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `size_t`

```
        --n;
        for (size_t k = 1; k != 8 * sizeof(n); k <<= 1) {
            n |= n >> k;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `sizeof`

```
        --n;
        for (size_t k = 1; k != 8 * sizeof(n); k <<= 1) {
            n |= n >> k;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `source`

```
        bool sup;
        Source source;
        ValueType key;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `static`

```
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `struct`

```
protected:
    struct Loser {
        // flag, true if is a virtual maximum sentinel
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `sup`

```
        // flag, true if is a virtual maximum sentinel
        bool sup;
        Source source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `swap`

```
            if (sup) {
                std::swap(Super::losers_[pos].sup, sup);
                std::swap(Super::losers_[pos].source, source);
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## T

### `The`

```

    // The number of nodes in the tree.
    const Source ik_;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `TopKey`

```

    ValueType TopKey() { return losers_[0].key; }

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `TopSource`

```

    Source TopSource() { return losers_[0].source; }

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `template`

```

export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `the`

```

    // The number of nodes in the tree.
    const Source ik_;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `tlx`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `tree`

```
// Refers to
// https://github.com/tlx/tlx/blob/master/tlx/container/loser_tree.hpp

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `true`

```
    struct Loser {
        // flag, true if is a virtual maximum sentinel
        bool sup;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `two`

```
    static constexpr Source invalid_ = Source(-1);
    static inline Source round_up_to_power_of_two(Source n) {
        --n;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `typename`

```

export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## U

### `u32`

```
public:
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `using`

```
public:
    using Source = u32;
    static constexpr Source invalid_ = Source(-1);
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## V

### `ValueType`

```

export template <typename ValueType, typename Comparator = std::greater<ValueType>>
class LoserTreeBase {
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `vector`

```

    std::vector<Loser> losers_;

```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `virtual`

```
    struct Loser {
        // flag, true if is a virtual maximum sentinel
        bool sup;
```

[↑ Back to docs](loser_tree_cppm_docs.md)

### `void`

```

    void InsertStart(const ValueType *keyp, const Source &source, bool sup) {
        Source pos = k_ + source;
```

[↑ Back to docs](loser_tree_cppm_docs.md)


## W

### `winner`

```

    // Recursively compute the winner of the competition at player root.
    Source InitWinner(const Source &root) {
```

[↑ Back to docs](loser_tree_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
