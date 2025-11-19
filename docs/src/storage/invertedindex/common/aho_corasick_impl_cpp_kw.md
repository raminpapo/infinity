# Keywords Index: aho_corasick_impl.cpp

**Source:** `src/storage/invertedindex/common/aho_corasick_impl.cpp`
**Total Keywords:** 125

---


## A

### `AhoCorasick`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `Allocate`

```
int AhoCorasick::BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths) {
    // Allocate memory for the failure...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `again`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `aho_corasick`

```
module infinity_core:aho_corasick.impl;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `already`

```
            if (buf[node_pos] != 0) {
                // The failure link is already set. Skip.
                continue;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `and`

```
int AhoCorasick::BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths) {
    // Allocate memory for the failure...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `array`

```

    const DoubleArrayUnit *array = static_cast<const DoubleArrayUnit *>(this->array());

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `auto`

```
    std::size_t num_keys = patterns.size();
    for (auto &pattern : patterns) {
        keys.push_back(pattern.c_str());
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## B

### `Build`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `BuildFailureLinks`

```
    // Build a failure function.
    return BuildFailureLinks(num_keys, keys.data(), lengths.data());
}
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `because`

```

        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `before`

```
        // links again without knowning there's a match or not. So we can improve
        // this by checking the failure links before traversing.
   ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `bit`

```

        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `break`

```
                unit = next_unit;
                break;
            }
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `buf`

```
    // Set depth_.
    auto *buf = new unsigned int[this->size()]();
    for (std::size_t i = 0; i < num_keys; ++i) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `build`

```
    }
    int ret = this->build(num_keys, keys.data(), lengths.data(), nullptr, nullptr);
    if (ret != 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## C

### `c_str`

```
    for (auto &pattern : patterns) {
        keys.push_back(pattern.c_str());
        lengths.push_back(pattern.size());
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `can`

```

            // root node cannot follow the failure link.
            if (node_pos == 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `cannot`

```

            // root node cannot follow the failure link.
            if (node_pos == 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `char`

```
int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `checking`

```
        // links again without knowning there's a match or not. So we can improve
        // this by checking the failure links before traversing.
   ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `const`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `continue`

```
                // The key is too short. Skip.
                continue;
            }
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## D

### `DoubleArrayUnit`

```

    const DoubleArrayUnit *array = static_cast<const DoubleArrayUnit *>(this->array());

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `darts`

```
import :aho_corasick;
import :darts;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `data`

```
    }
    int ret = this->build(num_keys, keys.data(), lengths.data(), nullptr, nullptr);
    if (ret != 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `delete`

```
                if (val == -2) {
                    delete[] buf;
                    return -1;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `depth_`

```
    }
    // Set depth_.
    auto *buf = new unsigned int[this->size()]();
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## E

### `each`

```
    for (std::size_t i = 0; i < max_length; ++i) {
        // Find a failure link for each node.
        for (std::size_t key_index = 0; key_index < n...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `expected`

```
                auto val = this->traverse(key, parent_node_pos, key_pos, i);
                // when the key is not found in the trie. this is not exp...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## F

### `Find`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `FindFailureLinks`

```
            // Find a failure link.
            const auto failure_node_pos = FindFailureLinks(buf, parent_node_pos, key, i);
            buf[node_pos...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `failure`

```

    // Build a failure function.
    return BuildFailureLinks(num_keys, keys.data(), lengths.data());
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `failure_`

```

            node_pos = this->failure_[node_pos];
            unit = array[node_pos];
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `failure_node_pos`

```
            // Find a failure link.
            const auto failure_node_pos = FindFailureLinks(buf, parent_node_pos, key, i);
            buf[node_pos...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `fill`

```
int AhoCorasick::BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths) {
    // Allocate memory for the failure...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `follow`

```

            // root node cannot follow the failure link.
            if (node_pos == 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `for`

```
    std::size_t num_keys = patterns.size();
    for (auto &pattern : patterns) {
        keys.push_back(pattern.c_str());
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `found`

```
                auto val = this->traverse(key, parent_node_pos, key_pos, i);
                // when the key is not found in the trie. this is not exp...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `from`

```
    u32 num_results = 0;
    std::size_t node_pos = 0; // starts from the root node.

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `function`

```

    // Build a failure function.
    return BuildFailureLinks(num_keys, keys.data(), lengths.data());
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## H

### `happen`

```
                // when the key is not found in the trie. this is not expected to
                // happen.
                if (val == -2) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `has_leaf`

```

        if (unit.has_leaf()) {
            if (num_results < max_num_results) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:aho_corasick.impl;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `import`

```

import :aho_corasick;
import :darts;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `improve`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `inefficient`

```

        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:aho_corasick.impl;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:aho_corasick.impl;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `int`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## K

### `key`

```
int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `key_index`

```
        // Find a failure link for each node.
        for (std::size_t key_index = 0; key_index < num_keys; ++key_index) {
            const char *con...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `key_pos`

```
        for (std::size_t j = 0; j < lengths[i]; ++j) {
            std::size_t mutable_key_pos = j;
            if (this->traverse(keys[i], node_pos, ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `keys`

```
int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `knowning`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## L

### `label`

```

            if (next_unit.label() == static_cast<unsigned char>(key[i])) {
                node_pos = next_node_pos;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `length`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::size_t num_keys = patterns.size();
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `lengths`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::size_t num_keys = patterns.size();
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `link`

```

            // root node cannot follow the failure link.
            if (node_pos == 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `links`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `little`

```

        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## M

### `match`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `max_length`

```

    std::size_t max_length = 0;
    for (std::size_t i = 0; i < num_keys; ++i) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `max_num_results`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `memory`

```
int AhoCorasick::BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths) {
    // Allocate memory for the failure...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `module`

```
module infinity_core:aho_corasick.impl;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `mutable_key_pos`

```
        for (std::size_t j = 0; j < lengths[i]; ++j) {
            std::size_t mutable_key_pos = j;
            if (this->traverse(keys[i], node_pos, ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `mutable_node_pos`

```
        std::size_t mutable_key_pos = 0;
        std::size_t mutable_node_pos = failure_node_pos;
        auto ret = this->traverse(key + key_pos, mut...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `new`

```
    // Set depth_.
    auto *buf = new unsigned int[this->size()]();
    for (std::size_t i = 0; i < num_keys; ++i) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `next_node_pos`

```
        while (true) {
            auto next_node_pos = node_pos ^ unit.offset() ^ static_cast<unsigned char>(key[i]);
            auto next_unit = ar...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `next_unit`

```
            auto next_node_pos = node_pos ^ unit.offset() ^ static_cast<unsigned char>(key[i]);
            auto next_unit = array[next_node_pos];

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `node`

```
    for (std::size_t i = 0; i < num_keys; ++i) {
        std::size_t node_pos = 0;
        for (std::size_t j = 0; j < lengths[i]; ++j) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `node_pos`

```
    for (std::size_t i = 0; i < num_keys; ++i) {
        std::size_t node_pos = 0;
        for (std::size_t j = 0; j < lengths[i]; ++j) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `node_pos_for_output`

```
        // this by checking the failure links before traversing.
        auto node_pos_for_output = failure_[node_pos];
        while (node_pos_for_ou...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `not`

```

            // root node cannot follow the failure link.
            if (node_pos == 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `nullptr`

```
    }
    int ret = this->build(num_keys, keys.data(), lengths.data(), nullptr, nullptr);
    if (ret != 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `num_keys`

```
    std::vector<std::size_t> lengths;
    std::size_t num_keys = patterns.size();
    for (auto &pattern : patterns) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `num_results`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## O

### `offset`

```
        while (true) {
            auto next_node_pos = node_pos ^ unit.offset() ^ static_cast<unsigned char>(key[i]);
            auto next_unit = ar...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## P

### `parent_node_pos`

```

            std::size_t parent_node_pos = 0;
            std::size_t key_pos = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `pattern`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `patterns`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `push_back`

```
    for (auto &pattern : patterns) {
        keys.push_back(pattern.c_str());
        lengths.push_back(pattern.size());
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## R

### `ResultType`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `results`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `ret`

```
    }
    int ret = this->build(num_keys, keys.data(), lengths.data(), nullptr, nullptr);
    if (ret != 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `return`

```
    if (ret != 0) {
        return ret;
    }
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `root`

```
    u32 num_results = 0;
    std::size_t node_pos = 0; // starts from the root node.

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## S

### `Set`

```
    }
    // Set depth_.
    auto *buf = new unsigned int[this->size()]();
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `SetResult`

```
            if (num_results < max_num_results) {
                SetResult(&results[num_results],
                          static_cast<value_type>(ar...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `Skip`

```
            if (length <= i) {
                // The key is too short. Skip.
                continue;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `set`

```
        while (true) {
            auto next_node_pos = node_pos ^ unit.offset() ^ static_cast<unsigned char>(key[i]);
            auto next_unit = ar...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `short`

```
            if (length <= i) {
                // The key is too short. Skip.
                continue;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `size`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::size_t num_keys = patterns.size();
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `size_t`

```
    std::vector<const char *> keys;
    std::vector<std::size_t> lengths;
    std::size_t num_keys = patterns.size();
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `skip`

```
std::size_t AhoCorasick::FindFailureLinks(std::size_t *buf, std::size_t parent_node_pos, const char *key, std::size_t key_pos) const {
    if (parent_...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `starts`

```
    u32 num_results = 0;
    std::size_t node_pos = 0; // starts from the root node.

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `static_cast`

```

    const DoubleArrayUnit *array = static_cast<const DoubleArrayUnit *>(this->array());

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `string`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## T

### `TODO`

```

        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `The`

```
            if (length <= i) {
                // The key is too short. Skip.
                continue;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `text`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `the`

```
    u32 num_results = 0;
    std::size_t node_pos = 0; // starts from the root node.

```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `there`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `this`

```
    }
    int ret = this->build(num_keys, keys.data(), lengths.data(), nullptr, nullptr);
    if (ret != 0) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `too`

```
            if (length <= i) {
                // The key is too short. Skip.
                continue;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `traverse`

```
            std::size_t mutable_key_pos = j;
            if (this->traverse(keys[i], node_pos, mutable_key_pos, j + 1) == -2) {
                return...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `traversing`

```
        // links again without knowning there's a match or not. So we can improve
        // this by checking the failure links before traversing.
   ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `trie`

```
                auto val = this->traverse(key, parent_node_pos, key_pos, i);
                // when the key is not found in the trie. this is not exp...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `true`

```
    for (std::size_t i = 0; i < length; ++i) {
        while (true) {
            auto next_node_pos = node_pos ^ unit.offset() ^ static_cast<unsigned...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## U

### `u32`

```

u32 AhoCorasick::Find(const std::string &text, ResultType *results, u32 max_num_results) const {
    u32 num_results = 0;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `unit`

```
    std::size_t length = text.size();
    DoubleArrayUnit unit = array[node_pos];
    for (std::size_t i = 0; i < length; ++i) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `unit_for_output`

```
        while (node_pos_for_output != 0) {
            auto unit_for_output = array[node_pos_for_output];
            if (unit_for_output.has_leaf()) ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `unsigned`

```
    // Set depth_.
    auto *buf = new unsigned int[this->size()]();
    for (std::size_t i = 0; i < num_keys; ++i) {
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## V

### `val`

```
                SetResult(&results[num_results],
                          static_cast<value_type>(array[node_pos ^ unit.offset()].value()),
         ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `value`

```
                SetResult(&results[num_results],
                          static_cast<value_type>(array[node_pos ^ unit.offset()].value()),
         ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `value_type`

```
                SetResult(&results[num_results],
                          static_cast<value_type>(array[node_pos ^ unit.offset()].value()),
         ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `vector`

```

int AhoCorasick::Build(const std::vector<std::string> &patterns) {
    std::vector<const char *> keys;
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## W

### `when`

```
                auto val = this->traverse(key, parent_node_pos, key_pos, i);
                // when the key is not found in the trie. this is not exp...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `while`

```
    for (std::size_t i = 0; i < length; ++i) {
        while (true) {
            auto next_node_pos = node_pos ^ unit.offset() ^ static_cast<unsigned...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)

### `without`

```
        // TODO: this is little bit inefficient because we traverse the failure
        // links again without knowning there's a match or not. So we ...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


## Z

### `zeros`

```
int AhoCorasick::BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths) {
    // Allocate memory for the failure...
```

[↑ Back to docs](aho_corasick_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
