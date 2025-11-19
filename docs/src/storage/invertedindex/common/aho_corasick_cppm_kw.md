# Keywords Index: aho_corasick.cppm

**Source:** `src/storage/invertedindex/common/aho_corasick.cppm`
**Total Keywords:** 69

---


## A

### `Aho`

```

// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `AhoCorasick`

```
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, void, int, void> {
public:
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `aho_corasick`

```
export module infinity_core:aho_corasick;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `array`

```

// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## B

### `Build`

```

    int Build(const std::vector<std::string> &patterns);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `BuildFailureLinks`

```

    int BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `based`

```

// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `buf`

```

    std::size_t FindFailureLinks(std::size_t *buf, std::size_t parent_node_pos, const char *key, std::size_t key_pos) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## C

### `Clear`

```
    AhoCorasick() = default;
    ~AhoCorasick() { Clear(); }

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `char`

```

    int BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `class`

```
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, void, int, void> {
public:
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `clear`

```
    void Clear() {
        DoubleArrayImpl<void, void, int, void>::clear();

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `com`

```

import std.compat;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `const`

```

    int Build(const std::vector<std::string> &patterns);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `corasick`

```
export module infinity_core:aho_corasick;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## D

### `DoubleArrayImpl`

```
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, void, int, void> {
public:
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `darts`

```

import :darts;
import :infinity_type;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `default`

```
public:
    AhoCorasick() = default;
    ~AhoCorasick() { Clear(); }
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `delete`

```
        if (failure_ != nullptr) {
            delete[] failure_;
            failure_ = nullptr;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `depth_`

```

        if (depth_ != nullptr) {
            delete[] depth_;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `double`

```

// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## E

### `export`

```
export module infinity_core:aho_corasick;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## F

### `Find`

```

    u32 Find(const std::string &text, ResultType *results, u32 max_num_results) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `FindFailureLinks`

```

    std::size_t FindFailureLinks(std::size_t *buf, std::size_t parent_node_pos, const char *key, std::size_t key_pos) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `failure_`

```

        if (failure_ != nullptr) {
            delete[] failure_;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `from`

```
// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, vo...
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## G

### `github`

```
// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, vo...
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## H

### `https`

```
// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, vo...
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## I

### `import`

```

import :darts;
import :infinity_type;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `infinity`

```
export module infinity_core:aho_corasick;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:aho_corasick;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `infinity_type`

```
import :darts;
import :infinity_type;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `int`

```
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, void, int, void> {
public:
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## J

### `jeongukjae`

```
// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, vo...
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## K

### `key`

```

    int BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `key_pos`

```

    std::size_t FindFailureLinks(std::size_t *buf, std::size_t parent_node_pos, const char *key, std::size_t key_pos) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `keys`

```

    int BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## L

### `length`

```
        value_type value;
        size_t length;
        size_t position;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `lengths`

```

    int BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## M

### `Modified`

```
// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, vo...
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `max_num_results`

```

    u32 Find(const std::string &text, ResultType *results, u32 max_num_results) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `module`

```
export module infinity_core:aho_corasick;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `nullptr`

```

        if (failure_ != nullptr) {
            delete[] failure_;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `num_keys`

```

    int BuildFailureLinks(std::size_t num_keys, const char *const *keys, const std::size_t *lengths);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## P

### `parent_node_pos`

```

    std::size_t FindFailureLinks(std::size_t *buf, std::size_t parent_node_pos, const char *key, std::size_t key_pos) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `patterns`

```

    int Build(const std::vector<std::string> &patterns);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `position`

```
        size_t length;
        size_t position;
    };
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `private`

```

private:
    const std::size_t *failure_ = nullptr;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `public`

```
export class AhoCorasick : DoubleArrayImpl<void, void, int, void> {
public:
    AhoCorasick() = default;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## R

### `ResultType`

```

    struct ResultType {
        value_type value;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `result`

```

    typedef value_type result_type;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `result_type`

```

    typedef value_type result_type;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `results`

```

    u32 Find(const std::string &text, ResultType *results, u32 max_num_results) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## S

### `SetResult`

```

    void SetResult(ResultType *result, value_type value, std::size_t length, std::size_t position) const {
        result->value = value;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `size_t`

```
        value_type value;
        size_t length;
        size_t position;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `string`

```

    int Build(const std::vector<std::string> &patterns);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `struct`

```

    struct ResultType {
        value_type value;
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## T

### `text`

```

    u32 Find(const std::string &text, ResultType *results, u32 max_num_results) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `trie`

```

// Aho-corasick based on double array trie
// Modified from https://github.com/jeongukjae/darts-ac
```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `typedef`

```

    typedef int value_type;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## U

### `u32`

```

    u32 Find(const std::string &text, ResultType *results, u32 max_num_results) const;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `unsigned`

```
    const std::size_t *failure_ = nullptr;
    const unsigned int *depth_ = nullptr;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)


## V

### `value`

```

    typedef int value_type;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `value_type`

```

    typedef int value_type;

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `vector`

```

    int Build(const std::vector<std::string> &patterns);

```

[↑ Back to docs](aho_corasick_cppm_docs.md)

### `void`

```
// Modified from https://github.com/jeongukjae/darts-ac
export class AhoCorasick : DoubleArrayImpl<void, void, int, void> {
public:
```

[↑ Back to docs](aho_corasick_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
