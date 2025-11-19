# Keywords Index: skiplist.cppm

**Source:** `src/storage/invertedindex/common/skiplist.cppm`
**Total Keywords:** 230

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `AddKey`

```
        auto nodeOffset = arena_->AddNode(h);
        auto keyOffset = arena_->AddKey(key);
        auto val = EncodeValue(arena_->AddVal(value), GetT...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `AddNode`

```
    Node *NewNode(KeyType key, ValueType value, i32 h) {
        auto nodeOffset = arena_->AddNode(h);
        auto keyOffset = arena_->AddKey(key);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `AddVal`

```

                auto valueoffset = arena_->AddVal(value);
                auto encVal = EncodeValue(valueoffset, GetTargetLen(value));
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Allocate`

```

    u32 Allocate(u32 sz) {
        n_.fetch_add(sz);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Arena`

```
export template <typename KeyType, typename ValueType>
class Arena;
class Iterator;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `ArenaSize`

```

    i64 ArenaSize() const { return static_cast<i64>(n_.load()); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `all`

```
        u32 next[MAX_LEVEL + 1] = {0};
        // update all level's prev and next
        prev[curh] = head_offset_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `arena`

```

    const ValueType GetValue(Arena<KeyType, ValueType> *arena) {
        auto [valOffset, valSize] = GetValueOffset();
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `arena_`

```
    SkipList(Comparator cmp, u32 sz = 1 << 30) : comparator_(cmp), height_(1), buf_size_(sz) {
        arena_ = new Arena<KeyType, ValueType>(buf_size...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `atomic`

```

    void SetValue(u64 valueoffset) { atomic_store(&value_, valueoffset); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `atomic_compare_exchange_strong`

```

    bool CasNextOffset(i32 h, u32 old, u32 val) { return atomic_compare_exchange_strong(&next_[h], &old, val); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `atomic_store`

```

    void SetValue(u64 valueoffset) { atomic_store(&value_, valueoffset); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `auto`

```
std::pair<u32, u32> DecodeVal(u64 value) {
    auto valOffset = u32(value);
    auto valSize = u32(value >> 32);
```

[↑ Back to docs](skiplist_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Begin`

```

    Iterator Begin() { return Iterator((GetNext(GetHead(), 0)), this); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Buf`

```

    char Buf(i32 idx) {
        if (i64(idx) > buf_.size()) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `before`

```

    std::pair<u32, u32> FindSpliceForLevel(const KeyType &k, u32 before, i32 level) {
        while (1) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `bool`

```

    bool CasNextOffset(i32 h, u32 old, u32 val) { return atomic_compare_exchange_strong(&next_[h], &old, val); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `break`

```
            if (height_.compare_exchange_strong(curh, h)) {
                break;
            }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `buf`

```
public:
    SkipList(Comparator cmp, u32 sz = 1 << 30) : comparator_(cmp), height_(1), buf_size_(sz) {
        arena_ = new Arena<KeyType, ValueType>(...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `buf_`

```
public:
    SkipList(Comparator cmp, u32 sz = 1 << 30) : comparator_(cmp), height_(1), buf_size_(sz) {
        arena_ = new Arena<KeyType, ValueType>(...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `buf_size_`

```
public:
    SkipList(Comparator cmp, u32 sz = 1 << 30) : comparator_(cmp), height_(1), buf_size_(sz) {
        arena_ = new Arena<KeyType, ValueType>(...
```

[↑ Back to docs](skiplist_cppm_docs.md)


## C

### `CAS`

```

        // try update skiplist height_ (CAS)
        curh = GetHeight();
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `CasNextOffset`

```

    bool CasNextOffset(i32 h, u32 old, u32 val) { return atomic_compare_exchange_strong(&next_[h], &old, val); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Clear`

```
    ~SkipList() {
        arena_->Clear();
        delete arena_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Comparator`

```

export class KeyComparator {
public:
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `cas`

```

                // cas failed
                auto ret = FindSpliceForLevel(key, prev[i], i);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `char`

```
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `class`

```
export template <typename KeyType, typename ValueType>
class Arena;
class Iterator;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `cmp`

```
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `comparator_`

```
public:
    SkipList(Comparator cmp, u32 sz = 1 << 30) : comparator_(cmp), height_(1), buf_size_(sz) {
        arena_ = new Arena<KeyType, ValueType>(...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `compare_exchange_strong`

```

    bool CasNextOffset(i32 h, u32 old, u32 val) { return atomic_compare_exchange_strong(&next_[h], &old, val); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `const`

```
namespace infinity {
constexpr i32 MAX_NUM = 2147483647;
constexpr i32 MAX_LEVEL = 20;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `constexpr`

```
namespace infinity {
constexpr i32 MAX_NUM = 2147483647;
constexpr i32 MAX_LEVEL = 20;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `continue`

```
                    level--;
                    continue;
                }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `create`

```
        }
        // create new node
        auto h = RandomLevel();
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `cur_height`

```

    // cur_height
    std::atomic<i32> height_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `curh`

```
    bool Insert(const KeyType &key, const ValueType &value) {
        i32 curh = GetHeight();
        u32 prev[MAX_LEVEL + 1] = {0};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `current_`

```
    public:
        Iterator(SkipListNode<KeyType, ValueType> *node, SkipList<KeyType, ValueType, Comparator> *s) : s_(s), current_(node) {}

```

[↑ Back to docs](skiplist_cppm_docs.md)


## D

### `DecodeVal`

```
u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
    auto valOff...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `data`

```
            auto nextkey = arena_->GetKeyForString(n->key_offset_, n->key_size_);
            cmp = comparator_(key.data(), nextkey);
        } else {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `delete`

```
        arena_->Clear();
        delete arena_;
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_cppm_docs.md)


## E

### `Empty`

```

    bool Empty() { return FindLast() == nullptr; }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `EncodeValue`

```

u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `End`

```
        if (!p.second)
            return End();
        return Iterator(p.first, this);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `else`

```
            cmp = comparator_(key.data(), nextkey);
        } else {
            auto nextkey = arena_->GetKey(n->key_offset_, n->key_size_);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `explicit`

```
public:
    explicit Arena(size_t n) : n_(1) { buf_.resize(n); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `export`

```

export module infinity_core:skiplist;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)


## F

### `Find`

```
        for (i32 i = i32(curh) - 1; i >= 0; i--) {
            auto ret = FindSpliceForLevel(key, prev[i + 1], i);
            prev[i] = ret.first;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `FindForPrev`

```

    Iterator FindForPrev(const KeyType &key) { return Iterator(FindNear(key, true, true).first, this); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `FindLast`

```

    bool Empty() { return FindLast() == nullptr; }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `FindNear`

```
    bool Search(const KeyType &key, ValueType &value) {
        auto [n, b] = FindNear(key, false, true);
        if (!n) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `FindSpliceForLevel`

```
        for (i32 i = i32(curh) - 1; i >= 0; i--) {
            auto ret = FindSpliceForLevel(key, prev[i + 1], i);
            prev[i] = ret.first;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `failed`

```

                // cas failed
                auto ret = FindSpliceForLevel(key, prev[i], i);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `false`

```
    bool Search(const KeyType &key, ValueType &value) {
        auto [n, b] = FindNear(key, false, true);
        if (!n) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `fetch_add`

```
    u32 Allocate(u32 sz) {
        n_.fetch_add(sz);

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `first`

```
            auto ret = FindSpliceForLevel(key, prev[i + 1], i);
            prev[i] = ret.first;
            next[i] = ret.second;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)


## G

### `GetHead`

```

    Iterator Begin() { return Iterator((GetNext(GetHead(), 0)), this); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetHeight`

```
    bool Insert(const KeyType &key, const ValueType &value) {
        i32 curh = GetHeight();
        u32 prev[MAX_LEVEL + 1] = {0};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetKey`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetKeyForString`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetNext`

```

    u32 GetNextOffset(i32 h) { return next_[h].load(std::memory_order_relaxed); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetNextOffset`

```

    u32 GetNextOffset(i32 h) { return next_[h].load(std::memory_order_relaxed); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetNode`

```
        auto head = NewNode(KeyType(), ValueType(), MAX_LEVEL);
        head_offset_ = arena_->GetNodeOffset(head);
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetNodeOffset`

```
        auto head = NewNode(KeyType(), ValueType(), MAX_LEVEL);
        head_offset_ = arena_->GetNodeOffset(head);
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetTargetLen`

```
                auto valueoffset = arena_->AddVal(value);
                auto encVal = EncodeValue(valueoffset, GetTargetLen(value));
               ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetVal`

```
public:
    std::pair<u32, u32> GetValueOffset() {
        u64 v = value_.load(std::memory_order_relaxed);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetValue`

```
public:
    std::pair<u32, u32> GetValueOffset() {
        u64 v = value_.load(std::memory_order_relaxed);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `GetValueOffset`

```
public:
    std::pair<u32, u32> GetValueOffset() {
        u64 v = value_.load(std::memory_order_relaxed);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `gen`

```
std::random_device rd;
std::mt19937 gen(rd());
std::uniform_real_distribution<> dis(0, MAX_NUM);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `grow`

```
        if (buf_.size() - n_ < MAX_NODE_SIZE) {
            u32 grow = buf_.size();
            if (grow > (1 << 30)) {
```

[↑ Back to docs](skiplist_cppm_docs.md)


## H

### `head`

```
        arena_ = new Arena<KeyType, ValueType>(buf_size_);
        auto head = NewNode(KeyType(), ValueType(), MAX_LEVEL);
        head_offset_ = aren...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `head_offset_`

```
        auto head = NewNode(KeyType(), ValueType(), MAX_LEVEL);
        head_offset_ = arena_->GetNodeOffset(head);
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `height`

```
    u16 key_size_;
    std::atomic<u16> height_;
    std::atomic<u32> next_[MAX_LEVEL];
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `height_`

```
    u16 key_size_;
    std::atomic<u16> height_;
    std::atomic<u32> next_[MAX_LEVEL];
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Insert`

```

    bool Insert(const KeyType &key, const ValueType &value) {
        i32 curh = GetHeight();
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Iterator`

```
class Arena;
class Iterator;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `i32`

```
namespace infinity {
constexpr i32 MAX_NUM = 2147483647;
constexpr i32 MAX_LEVEL = 20;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `i64`

```

    i64 ArenaSize() const { return static_cast<i64>(n_.load()); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `idx`

```

    char Buf(i32 idx) {
        if (i64(idx) > buf_.size()) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `infinity`

```

export module infinity_core:skiplist;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:skiplist;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `insert`

```

        // insert and update skiplist
        for (i32 i = 0; i < h; i++) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `is_same_v`

```
        i32 cmp = 0;
        if constexpr (std::is_same_v<KeyType, std::string>) {
            auto nextkey = arena_->GetKeyForString(n->key_offset_, ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `iterator`

```

    // skiplist iterator
    class Iterator {
```

[↑ Back to docs](skiplist_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Key`

```

export template <typename KeyType, typename ValueType>
class Arena;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `KeyComparator`

```

export class KeyComparator {
public:
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `KeyForString`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `KeyType`

```

export template <typename KeyType, typename ValueType>
class Arena;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `key`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `key_offset_`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `key_size_`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `len`

```
    u32 AddNode(i32 height) {
        size_t len = MAX_NODE_SIZE - ((MAX_LEVEL - height) * OFFSET_SIZE) + NODE_ALIGN;
        u32 n = Allocate(len);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `level`

```
        u32 next[MAX_LEVEL + 1] = {0};
        // update all level's prev and next
        prev[curh] = head_offset_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `lhs`

```
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `load`

```
    std::pair<u32, u32> GetValueOffset() {
        u64 v = value_.load(std::memory_order_relaxed);
        return DecodeVal(v);
```

[↑ Back to docs](skiplist_cppm_docs.md)


## M

### `MAX_LEVEL`

```
constexpr i32 MAX_NUM = 2147483647;
constexpr i32 MAX_LEVEL = 20;
std::random_device rd;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `MAX_NODE_SIZE`

```
    typedef SkipListNode<KeyType, ValueType> Node;
    static constexpr u32 MAX_NODE_SIZE = sizeof(Node);

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `MAX_NUM`

```
namespace infinity {
constexpr i32 MAX_NUM = 2147483647;
constexpr i32 MAX_LEVEL = 20;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `memcpy`

```
            offset = Allocate(l + 1);
            std::memcpy(&buf_[offset], v.data(), l);
            buf_[offset + l + 1] = '\0';
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `memory_order_relaxed`

```
    std::pair<u32, u32> GetValueOffset() {
        u64 v = value_.load(std::memory_order_relaxed);
        return DecodeVal(v);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `module`

```

export module infinity_core:skiplist;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `mt19937`

```
std::random_device rd;
std::mt19937 gen(rd());
std::uniform_real_distribution<> dis(0, MAX_NUM);
```

[↑ Back to docs](skiplist_cppm_docs.md)


## N

### `NODE_ALIGN`

```
static constexpr u32 OFFSET_SIZE = sizeof(u32(0));
static constexpr u32 NODE_ALIGN = sizeof(u64(0)) - 1;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `NewNode`

```
        arena_ = new Arena<KeyType, ValueType>(buf_size_);
        auto head = NewNode(KeyType(), ValueType(), MAX_LEVEL);
        head_offset_ = aren...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Node`

```
export template <typename KeyType, typename ValueType>
class SkipListNode {
public:
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `namespace`

```

namespace infinity {
constexpr i32 MAX_NUM = 2147483647;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `new`

```
    SkipList(Comparator cmp, u32 sz = 1 << 30) : comparator_(cmp), height_(1), buf_size_(sz) {
        arena_ = new Arena<KeyType, ValueType>(buf_size...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `new_level`

```
    i32 RandomLevel() {
        i32 new_level = 1;
        while (dis(gen) < MAX_NUM / 3 && new_level < MAX_LEVEL) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `next`

```

    u32 GetNextOffset(i32 h) { return next_[h].load(std::memory_order_relaxed); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `next_`

```

    u32 GetNextOffset(i32 h) { return next_[h].load(std::memory_order_relaxed); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `nextkey`

```
        if constexpr (std::is_same_v<KeyType, std::string>) {
            auto nextkey = arena_->GetKeyForString(n->key_offset_, n->key_size_);
      ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `node`

```
        }
        // create new node
        auto h = RandomLevel();
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `nullptr`

```
            while (1) {
                if (arena_->GetNode(prev[i]) == nullptr) {

```

[↑ Back to docs](skiplist_cppm_docs.md)


## O

### `OFFSET_SIZE`

```

static constexpr u32 OFFSET_SIZE = sizeof(u32(0));
static constexpr u32 NODE_ALIGN = sizeof(u64(0)) - 1;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `offset`

```

    void SetValue(u64 valueoffset) { atomic_store(&value_, valueoffset); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `old`

```

    bool CasNextOffset(i32 h, u32 old, u32 val) { return atomic_compare_exchange_strong(&next_[h], &old, val); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `operator`

```
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `other`

```

        bool operator!=(const Iterator &other) const { return current_ != other.current_; }

```

[↑ Back to docs](skiplist_cppm_docs.md)


## P

### `Prev`

```

    Iterator Prev() {
        auto key = Key(arena_);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `pair`

```
u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
    auto valOff...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `pnode`

```
                x->next_[i] = next[i];
                auto pnode = arena_->GetNode(prev[i]);
                if (pnode->CasNextOffset(i, next[i], are...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `prev`

```
        i32 curh = GetHeight();
        u32 prev[MAX_LEVEL + 1] = {0};
        u32 next[MAX_LEVEL + 1] = {0};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `private`

```

    private:
        SkipList *s_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `protected`

```

protected:
    Arena<KeyType, ValueType> *arena_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `public`

```
export class KeyComparator {
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
```

[↑ Back to docs](skiplist_cppm_docs.md)


## R

### `RandomLevel`

```
        // create new node
        auto h = RandomLevel();
        auto x = NewNode(key, value, h);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `random_device`

```
constexpr i32 MAX_LEVEL = 20;
std::random_device rd;
std::mt19937 gen(rd());
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `reinterpret_cast`

```
        }
        return reinterpret_cast<Node *>(&buf_[offset]);
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `reisze`

```

        // TODO: not support reisze buf
        if (buf_.size() - n_ < MAX_NODE_SIZE) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `resize`

```
public:
    explicit Arena(size_t n) : n_(1) { buf_.resize(n); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `ret`

```

u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `return`

```

u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `rhs`

```
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_cppm_docs.md)


## S

### `Search`

```

    bool Search(const KeyType &key, ValueType &value) {
        auto [n, b] = FindNear(key, false, true);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `SetValue`

```

    void SetValue(u64 valueoffset) { atomic_store(&value_, valueoffset); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `SkipList`

```
export template <typename KeyType, typename ValueType>
class SkipListNode {
public:
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `SkipListNode`

```
export template <typename KeyType, typename ValueType>
class SkipListNode {
public:
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `second`

```
            prev[i] = ret.first;
            next[i] = ret.second;
            if (prev[i] == next[i]) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `size`

```

    const char *KeyForString(Arena<KeyType, ValueType> *arena) { return arena->GetKeyForString(key_offset_, key_size_); }
    KeyType Key(Arena<KeyTy...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `size_t`

```
public:
    explicit Arena(size_t n) : n_(1) { buf_.resize(n); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `sizeof`

```
        } else {
            node->key_size_ = u16(sizeof(key));
        }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `skiplist`

```

export module infinity_core:skiplist;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `static`

```

static constexpr u32 OFFSET_SIZE = sizeof(u32(0));
static constexpr u32 NODE_ALIGN = sizeof(u64(0)) - 1;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `static_cast`

```
        }
        return static_cast<u32>(reinterpret_cast<uintptr_t>(node) - reinterpret_cast<uintptr_t>(&buf_[0]));
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `std`

```
constexpr i32 MAX_LEVEL = 20;
std::random_device rd;
std::mt19937 gen(rd());
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `strcmp`

```
public:
    i32 operator()(const char *lhs, const char *rhs) const { return std::strcmp(lhs, rhs); }
};
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `string`

```
        i32 cmp = 0;
        if constexpr (std::is_same_v<KeyType, std::string>) {
            auto nextkey = arena_->GetKeyForString(n->key_offset_, ...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `support`

```

        // TODO: not support reisze buf
        if (buf_.size() - n_ < MAX_NODE_SIZE) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `swap`

```
        n_ = 0;
        std::vector<char>().swap(buf_);
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)


## T

### `TODO`

```

        // TODO: not support reisze buf
        if (buf_.size() - n_ < MAX_NODE_SIZE) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `template`

```

export template <typename KeyType, typename ValueType>
class Arena;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `true`

```
                preNode->SetValue(encVal);
                return true;
            }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `try`

```

        // try update skiplist height_ (CAS)
        curh = GetHeight();
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `typedef`

```
class SkipList {
    typedef SkipListNode<KeyType, ValueType> Node;

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `typename`

```

export template <typename KeyType, typename ValueType>
class Arena;
```

[↑ Back to docs](skiplist_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `u16`

```
    u32 key_offset_;
    u16 key_size_;
    std::atomic<u16> height_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `u32`

```

u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `u64`

```

u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `uintptr_t`

```
        }
        return static_cast<u32>(reinterpret_cast<uintptr_t>(node) - reinterpret_cast<uintptr_t>(&buf_[0]));
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `uniform_real_distribution`

```
std::mt19937 gen(rd());
std::uniform_real_distribution<> dis(0, MAX_NUM);

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `update`

```
        u32 next[MAX_LEVEL + 1] = {0};
        // update all level's prev and next
        prev[curh] = head_offset_;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)


## V

### `Valid`

```
        }
        bool Valid() { return current_ != nullptr; }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Value`

```

export template <typename KeyType, typename ValueType>
class Arena;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `ValueType`

```

export template <typename KeyType, typename ValueType>
class Arena;
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `val`

```

u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `value`

```
u64 EncodeValue(u32 valOffset, u32 valSize) { return u64(valSize) << 32 | u64(valOffset); }
std::pair<u32, u32> DecodeVal(u64 value) {
    auto valOff...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `value_`

```
    std::pair<u32, u32> GetValueOffset() {
        u64 v = value_.load(std::memory_order_relaxed);
        return DecodeVal(v);
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `valueoffset`

```

    void SetValue(u64 valueoffset) { atomic_store(&value_, valueoffset); }

```

[↑ Back to docs](skiplist_cppm_docs.md)

### `vector`

```
        n_ = 0;
        std::vector<char>().swap(buf_);
    }
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `void`

```

    void SetValue(u64 valueoffset) { atomic_store(&value_, valueoffset); }

```

[↑ Back to docs](skiplist_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `while`

```
        curh = GetHeight();
        while (h > i32(curh)) {
            if (height_.compare_exchange_strong(curh, h)) {
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
