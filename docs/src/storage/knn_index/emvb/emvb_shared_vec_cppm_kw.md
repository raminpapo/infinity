# Keywords Index: emvb_shared_vec.cppm

**Source:** `src/storage/knn_index/emvb/emvb_shared_vec.cppm`
**Total Keywords:** 124

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `affect`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `append`

```

// append only
// reallocation will not affect the existing shared pointers for reading old data
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `append_size`

```
        std::unique_lock lock(rw_mutex_);
        const u32 append_size = std::distance(IterBegin, IterEnd);
        const u32 new_size = size_ + appe...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `auto`

```
    }
    void PushBack(auto &&val) {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `capacity_`

```
    std::shared_ptr<T[]> data_;
    u32 capacity_ = 0;
    u32 size_ = 0;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `class`

```
export template <typename T>
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `const`

```
        }
        const u32 new_capacity = new_size + (new_size / 2);
        ReserveUnderLock(new_capacity);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `copy_n`

```
        ReserveUnderLockForNewSize(new_size);
        std::copy_n(IterBegin, append_size, data_.get() + size_);
        size_ = new_size;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## D

### `data`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `data_`

```
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
    u32 capacity_ = 0;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `decltype`

```
        ReserveUnderLockForNewSize(size_ + 1);
        data_[size_++] = std::forward<decltype(val)>(val);
    }
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `distance`

```
        std::unique_lock lock(rw_mutex_);
        const u32 append_size = std::distance(IterBegin, IterEnd);
        const u32 new_size = size_ + appe...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## E

### `EMVBSharedVec`

```
export template <typename T>
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `emvb_shared_vec`

```

export module infinity_core:emvb_shared_vec;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `existing`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_shared_vec;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `forward`

```
        ReserveUnderLockForNewSize(size_ + 1);
        data_[size_++] = std::forward<decltype(val)>(val);
    }
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## G

### `GetData`

```

    [[nodiscard]] std::pair<std::shared_ptr<T[]>, u32> GetData() const {
        std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `get`

```
        ReserveUnderLockForNewSize(new_size);
        std::copy_n(IterBegin, append_size, data_.get() + size_);
        size_ = new_size;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `IterBegin`

```
    }
    void PushBack(auto IterBegin, auto IterEnd) {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `IterEnd`

```
    }
    void PushBack(auto IterBegin, auto IterEnd) {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_shared_vec;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_shared_vec;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `lock`

```
        if (this != &other) {
            std::scoped_lock lock(rw_mutex_, other.rw_mutex_);
            data_ = std::move(other.data_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `module`

```

export module infinity_core:emvb_shared_vec;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `move`

```
            std::scoped_lock lock(rw_mutex_, other.rw_mutex_);
            data_ = std::move(other.data_);
            capacity_ = other.capacity_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `mutable`

```
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `mutex`

```
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `new_capacity`

```

    void ReserveUnderLock(u32 new_capacity);
    void ReserveUnderLockForNewSize(u32 new_size) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `new_size`

```
    void ReserveUnderLock(u32 new_capacity);
    void ReserveUnderLockForNewSize(u32 new_size) {
        if (new_size <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::pair<std::shared_ptr<T[]>, u32> GetData() const {
        std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `noexcept`

```
public:
    EMVBSharedVec &operator=(EMVBSharedVec &&other) noexcept {
        if (this != &other) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `old`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `only`

```

// append only
// reallocation will not affect the existing shared pointers for reading old data
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `operations`

```
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `operator`

```
public:
    EMVBSharedVec &operator=(EMVBSharedVec &&other) noexcept {
        if (this != &other) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `other`

```
public:
    EMVBSharedVec &operator=(EMVBSharedVec &&other) noexcept {
        if (this != &other) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## P

### `PushBack`

```
    }
    void PushBack(auto &&val) {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `PushBackIfDifferentFromLast`

```
    }
    void PushBackIfDifferentFromLast(auto &&val) {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `pair`

```

    [[nodiscard]] std::pair<std::shared_ptr<T[]>, u32> GetData() const {
        std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `pointers`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `public`

```

public:
    EMVBSharedVec &operator=(EMVBSharedVec &&other) noexcept {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## R

### `Reserve`

```

    void ReserveUnderLock(u32 new_capacity);
    void ReserveUnderLockForNewSize(u32 new_size) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `ReserveUnderLock`

```

    void ReserveUnderLock(u32 new_capacity);
    void ReserveUnderLockForNewSize(u32 new_size) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `ReserveUnderLockForNewSize`

```
    void ReserveUnderLock(u32 new_capacity);
    void ReserveUnderLockForNewSize(u32 new_size) {
        if (new_size <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `read`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `reading`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `reallocation`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `reset`

```
            size_ = other.size_;
            other.data_.reset();
            other.capacity_ = 0;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `return`

```
        if (new_size <= capacity_) {
            return;
        }
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `rw_mutex_`

```
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `scoped_lock`

```
        if (this != &other) {
            std::scoped_lock lock(rw_mutex_, other.rw_mutex_);
            data_ = std::move(other.data_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `shared`

```

export module infinity_core:emvb_shared_vec;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `shared_lock`

```
    [[nodiscard]] std::pair<std::shared_ptr<T[]>, u32> GetData() const {
        std::shared_lock lock(rw_mutex_);
        return {data_, size_};
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `shared_mutex`

```
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `shared_ptr`

```
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
    u32 capacity_ = 0;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `size_`

```
    u32 capacity_ = 0;
    u32 size_ = 0;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## T

### `template`

```
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
class EMVBSharedVec {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `typename`

```
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
class EMVBSharedVec {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `u32`

```
    std::shared_ptr<T[]> data_;
    u32 capacity_ = 0;
    u32 size_ = 0;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `unique_lock`

```
    void Reserve(u32 new_capacity) {
        std::unique_lock lock(rw_mutex_);
        ReserveUnderLock(new_capacity);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `val`

```
    }
    void PushBack(auto &&val) {
        std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `void`

```

    void ReserveUnderLock(u32 new_capacity);
    void ReserveUnderLockForNewSize(u32 new_size) {
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `will`

```
// append only
// reallocation will not affect the existing shared pointers for reading old data
export template <typename T>
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `write`

```
class EMVBSharedVec {
    mutable std::shared_mutex rw_mutex_; // mutex for read-write operations
    std::shared_ptr<T[]> data_;
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
