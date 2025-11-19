# Keywords Index: dict_segment.cppm

**Source:** `src/common/analyzer/ik/dict_segment.cppm`
**Total Keywords:** 51

---


## A

### `ARRAY_LENGTH_LIMIT`

```

    static const int ARRAY_LENGTH_LIMIT = 3;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## B

### `begin`

```

    Hit *Match(const std::vector<wchar_t> &char_array, int begin, int length) { return Match(char_array, begin, length, nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `bool`

```

    bool HasNextNode() const { return store_size_ > 0; }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## C

### `char_array`

```

    Hit *Match(const std::vector<wchar_t> &char_array) { return Match(char_array, 0, char_array.size(), nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `char_map_`

```
public:
    static std::unordered_map<wchar_t, wchar_t> char_map_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `children_array_`

```

    std::vector<std::unique_ptr<DictSegment>> children_array_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `children_map_`

```
private:
    std::unordered_map<wchar_t, std::unique_ptr<DictSegment>> children_map_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `class`

```

export class DictSegment {
public:
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `const`

```

    static const int ARRAY_LENGTH_LIMIT = 3;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `create`

```

    DictSegment *LookforSegment(wchar_t key_char, int create);

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## D

### `DictSegment`

```

export class DictSegment {
public:
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `DisableSegment`

```

    void DisableSegment(const std::vector<wchar_t> &char_array) { FillSegment(char_array, 0, char_array.size(), 0); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## E

### `empty`

```
    std::vector<std::unique_ptr<DictSegment>> &GetChildrenArray() {
        if (children_array_.empty()) {
            children_array_.resize(ARRAY_LE...
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `enabled`

```

    void FillSegment(const std::vector<wchar_t> &char_array, int begin, int length, int enabled);

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `export`

```
export module infinity_core:ik_dict_segment;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## F

### `FillSegment`

```

    void FillSegment(const std::vector<wchar_t> &char_array) { FillSegment(char_array, 0, char_array.size(), 1); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## G

### `GetChildrenArray`

```

    std::vector<std::unique_ptr<DictSegment>> &GetChildrenArray() {
        if (children_array_.empty()) {
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `GetChildrenMap`

```

    std::unordered_map<wchar_t, std::unique_ptr<DictSegment>> &GetChildrenMap() {
        if (children_map_.empty()) {
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `GetNodeChar`

```

    wchar_t GetNodeChar() const { return node_char_; }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## H

### `HasNextNode`

```

    bool HasNextNode() const { return store_size_ > 0; }

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `Hit`

```

    Hit *Match(const std::vector<wchar_t> &char_array) { return Match(char_array, 0, char_array.size(), nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `hit`

```

import :hit;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## I

### `ik_dict_segment`

```
export module infinity_core:ik_dict_segment;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `import`

```

import :hit;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `infinity`

```
export module infinity_core:ik_dict_segment;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:ik_dict_segment;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `int`

```

    static const int ARRAY_LENGTH_LIMIT = 3;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## K

### `key_char`

```

    DictSegment *LookforSegment(wchar_t key_char, int create);

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## L

### `LookforSegment`

```

    DictSegment *LookforSegment(wchar_t key_char, int create);

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `length`

```

    Hit *Match(const std::vector<wchar_t> &char_array, int begin, int length) { return Match(char_array, begin, length, nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## M

### `Match`

```

    Hit *Match(const std::vector<wchar_t> &char_array) { return Match(char_array, 0, char_array.size(), nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `module`

```
export module infinity_core:ik_dict_segment;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `node_char_`

```

    wchar_t node_char_;
    int store_size_ = 0;
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `node_state_`

```
    int store_size_ = 0;
    int node_state_ = 0;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `nullptr`

```

    Hit *Match(const std::vector<wchar_t> &char_array) { return Match(char_array, 0, char_array.size(), nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## P

### `private`

```

private:
    std::unordered_map<wchar_t, std::unique_ptr<DictSegment>> children_map_;
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `public`

```
export class DictSegment {
public:
    static std::unordered_map<wchar_t, wchar_t> char_map_;
```

[↑ Back to docs](dict_segment_cppm_docs.md)


## R

### `reserve`

```
        if (children_map_.empty()) {
            children_map_.reserve(ARRAY_LENGTH_LIMIT * 2);
        }
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `resize`

```
        if (children_array_.empty()) {
            children_array_.resize(ARRAY_LENGTH_LIMIT);
        }
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `return`

```

    wchar_t GetNodeChar() const { return node_char_; }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## S

### `search_hit`

```

    Hit *Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit);

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `size`

```
    wchar_t node_char_;
    int store_size_ = 0;
    int node_state_ = 0;
```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `static`

```
public:
    static std::unordered_map<wchar_t, wchar_t> char_map_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `store_size_`

```
    wchar_t node_char_;
    int store_size_ = 0;
    int node_state_ = 0;
```

[↑ Back to docs](dict_segment_cppm_docs.md)


## U

### `unique_ptr`

```
private:
    std::unordered_map<wchar_t, std::unique_ptr<DictSegment>> children_map_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `unordered_map`

```
public:
    static std::unordered_map<wchar_t, wchar_t> char_map_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## V

### `vector`

```

    Hit *Match(const std::vector<wchar_t> &char_array) { return Match(char_array, 0, char_array.size(), nullptr); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)

### `void`

```

    void FillSegment(const std::vector<wchar_t> &char_array) { FillSegment(char_array, 0, char_array.size(), 1); }

```

[↑ Back to docs](dict_segment_cppm_docs.md)


## W

### `wchar_t`

```
public:
    static std::unordered_map<wchar_t, wchar_t> char_map_;

```

[↑ Back to docs](dict_segment_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
