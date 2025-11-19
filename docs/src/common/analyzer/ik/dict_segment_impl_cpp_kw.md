# Keywords Index: dict_segment_impl.cpp

**Source:** `src/common/analyzer/ik/dict_segment_impl.cpp`
**Total Keywords:** 66

---


## A

### `ARRAY_LENGTH_LIMIT`

```

    if (store_size_ <= ARRAY_LENGTH_LIMIT) {
        std::vector<std::unique_ptr<DictSegment>> &children_array_ = GetChildrenArray();
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `auto`

```
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
        auto it = std::lower_bound(
            children_a...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## B

### `begin`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `begin_char`

```
void DictSegment::FillSegment(const std::vector<wchar_t> &char_array, int begin, int length, int enabled) {
    wchar_t begin_char = char_array[begin]...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## C

### `char_array`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `char_map_`

```

std::unordered_map<wchar_t, wchar_t> DictSegment::char_map_;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `character_util`

```
import :hit;
import :character_util;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `children_array_`

```

    if (!children_array_.empty()) {
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `children_map_`

```
        }
    } else if (!children_map_.empty()) {
        auto it = children_map_.find(key_char);
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `clear`

```
                store_size_++;
                children_array_.clear();
            }
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `const`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `create`

```

DictSegment *DictSegment::LookforSegment(wchar_t key_char, int create) {
    DictSegment *ds = nullptr;
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## D

### `DictSegment`

```

std::unordered_map<wchar_t, wchar_t> DictSegment::char_map_;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `ds_ptr`

```
        if (ds == nullptr && create == 1) {
            std::unique_ptr<DictSegment> ds_ptr = std::make_unique<DictSegment>(key_char);
            ds ...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## E

### `else`

```
        search_hit->SetBegin(begin);
    } else {
        search_hit->SetUnmatch();
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `empty`

```

    if (!children_array_.empty()) {
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `enabled`

```

void DictSegment::FillSegment(const std::vector<wchar_t> &char_array, int begin, int length, int enabled) {
    wchar_t begin_char = char_array[begin...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `end`

```
        auto it = children_map_.find(key_char);
        if (it != children_map_.end())
            ds = it->second.get();
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## F

### `FillSegment`

```

void DictSegment::FillSegment(const std::vector<wchar_t> &char_array, int begin, int length, int enabled) {
    wchar_t begin_char = char_array[begin...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `find`

```
    } else if (!children_map_.empty()) {
        auto it = children_map_.find(key_char);
        if (it != children_map_.end())
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `for`

```
    }
    DictSegment *ds = LookforSegment(key_char, enabled);
    if (ds != nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## G

### `GetChildrenArray`

```
    if (store_size_ <= ARRAY_LENGTH_LIMIT) {
        std::vector<std::unique_ptr<DictSegment>> &children_array_ = GetChildrenArray();
        std::uni...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `get`

```
        if (it != children_array_.begin() + store_size_ && (*it)->node_char_ == key_char) {
            ds = (*it).get();
        }
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## H

### `HasNextNode`

```
            }
            if (ds->HasNextNode()) {
                search_hit->SetPrefix();
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `Hit`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `hit`

```
import :ik_dict_segment;
import :hit;
import :character_util;
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## I

### `ik_dict_segment`

```

module infinity_core:ik_dict_segment.impl;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `impl`

```

module infinity_core:ik_dict_segment.impl;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `import`

```

import :ik_dict_segment;
import :hit;
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ik_dict_segment.impl;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ik_dict_segment.impl;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `int`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `iterator`

```
    wchar_t key_char;
    std::unordered_map<wchar_t, wchar_t>::iterator it = char_map_.find(begin_char);
    if (it == char_map_.end()) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## K

### `key_char`

```

    wchar_t key_char = char_array[begin];
    DictSegment *ds = nullptr;
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `key_segment`

```
    if (!children_array_.empty()) {
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
        auto it = std:...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## L

### `LookforSegment`

```
    }
    DictSegment *ds = LookforSegment(key_char, enabled);
    if (ds != nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `length`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `lower_bound`

```
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
        auto it = std::lower_bound(
            children_a...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## M

### `Match`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `make_unique`

```
    if (!children_array_.empty()) {
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
        auto it = std:...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `move`

```
            if (store_size_ < ARRAY_LENGTH_LIMIT) {
                children_array_[store_size_] = std::move(ds_ptr);
                store_size_++;
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `new`

```
    if (search_hit == nullptr) {
        search_hit = new Hit();
        search_hit->SetBegin(begin);
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `node_char`

```

DictSegment::DictSegment(wchar_t node_char) : node_char_(node_char) {}

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `node_char_`

```

DictSegment::DictSegment(wchar_t node_char) : node_char_(node_char) {}

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `node_state_`

```
        } else if (length == 1) {
            if (ds->node_state_ == 1) {
                search_hit->SetMatch();
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `nullptr`

```
Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
        sea...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## R

### `return`

```
            key_segment,
            [](const std::unique_ptr<DictSegment> &a, const std::unique_ptr<DictSegment> &b) { return a->node_char_ < b->node...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## S

### `SetBegin`

```
        search_hit = new Hit();
        search_hit->SetBegin(begin);
    } else {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `SetEnd`

```
    }
    search_hit->SetEnd(begin);

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `SetMatch`

```
            if (ds->node_state_ == 1) {
                search_hit->SetMatch();
            }
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `SetMatchedDictSegment`

```
                search_hit->SetPrefix();
                search_hit->SetMatchedDictSegment(ds);
            }
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `SetPrefix`

```
            if (ds->HasNextNode()) {
                search_hit->SetPrefix();
                search_hit->SetMatchedDictSegment(ds);
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `SetUnmatch`

```
    } else {
        search_hit->SetUnmatch();
    }
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `search_hit`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `second`

```
        if (it != children_map_.end())
            ds = it->second.get();
    }
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `segment`

```

module infinity_core:ik_dict_segment.impl;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `sort`

```
                store_size_++;
                std::sort(children_array_.begin(),
                          children_array_.begin() + store_size_,
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `store_size_`

```
            children_array_.begin(),
            children_array_.begin() + store_size_,
            key_segment,
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## U

### `unique_ptr`

```
    if (!children_array_.empty()) {
        std::unique_ptr<DictSegment> key_segment = std::make_unique<DictSegment>(key_char);
        auto it = std:...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `unordered_map`

```

std::unordered_map<wchar_t, wchar_t> DictSegment::char_map_;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## V

### `vector`

```

Hit *DictSegment::Match(const std::vector<wchar_t> &char_array, int begin, int length, Hit *search_hit) {
    if (search_hit == nullptr) {
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)

### `void`

```

void DictSegment::FillSegment(const std::vector<wchar_t> &char_array, int begin, int length, int enabled) {
    wchar_t begin_char = char_array[begin...
```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


## W

### `wchar_t`

```

std::unordered_map<wchar_t, wchar_t> DictSegment::char_map_;

```

[↑ Back to docs](dict_segment_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
