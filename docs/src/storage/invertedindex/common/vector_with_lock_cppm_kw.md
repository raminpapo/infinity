# Keywords Index: vector_with_lock.cppm

**Source:** `src/storage/invertedindex/common/vector_with_lock.cppm`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `begin_idx`

```

    void SetBatch(size_t begin_idx, const std::vector<ValueType> &values) {
        size_t required_size = begin_idx + values.size();
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Clear`

```

    void Clear() {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `class`

```
export template <typename ValueType>
class VectorWithLock {
private:
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `clear`

```
        std::unique_lock<std::shared_mutex> lock(mutex_);
        vec_.clear();
    }
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `const`

```
    VectorWithLock(size_t count) : vec_(count) {}
    VectorWithLock(size_t count, const ValueType &value) : vec_(count, value) {}

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `count`

```
    VectorWithLock() = default;
    VectorWithLock(size_t count) : vec_(count) {}
    VectorWithLock(size_t count, const ValueType &value) : vec_(coun...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## D

### `default`

```
public:
    VectorWithLock() = default;
    VectorWithLock(size_t count) : vec_(count) {}
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `export`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## G

### `Get`

```

    ValueType Get(size_t i) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `import`

```

import std.compat;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `infinity`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `lock`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## M

### `max`

```
        if (i >= vec_.size())
            return std::numeric_limits<ValueType>::max();
        return vec_[i];
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `module`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `mutex_`

```
private:
    std::shared_mutex mutex_;
    std::vector<ValueType> vec_;
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `new_size`

```

    void Resize(size_t new_size) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `numeric_limits`

```
        if (i >= vec_.size())
            return std::numeric_limits<ValueType>::max();
        return vec_[i];
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `private`

```
class VectorWithLock {
private:
    std::shared_mutex mutex_;
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `public`

```

public:
    VectorWithLock() = default;
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## R

### `Resize`

```

    void Resize(size_t new_size) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `required_size`

```
    void SetBatch(size_t begin_idx, const std::vector<ValueType> &values) {
        size_t required_size = begin_idx + values.size();
        std::uni...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `resize`

```
        std::unique_lock<std::shared_mutex> lock(mutex_);
        vec_.resize(new_size);
    }
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `return`

```
        if (i >= vec_.size())
            return std::numeric_limits<ValueType>::max();
        return vec_[i];
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Set`

```

    void Set(size_t i, const ValueType &value) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `SetBatch`

```

    void SetBatch(size_t begin_idx, const std::vector<ValueType> &values) {
        size_t required_size = begin_idx + values.size();
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Sum`

```

    ValueType Sum() {
        ValueType sum = 0;
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `shared_lock`

```
    ValueType Get(size_t i) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
        if (i >= vec_.size())
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `shared_mutex`

```
private:
    std::shared_mutex mutex_;
    std::vector<ValueType> vec_;
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `size`

```
    VectorWithLock() = default;
    VectorWithLock(size_t count) : vec_(count) {}
    VectorWithLock(size_t count, const ValueType &value) : vec_(coun...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `size_t`

```
    VectorWithLock() = default;
    VectorWithLock(size_t count) : vec_(count) {}
    VectorWithLock(size_t count, const ValueType &value) : vec_(coun...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `sum`

```
    ValueType Sum() {
        ValueType sum = 0;
        std::shared_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## T

### `template`

```

export template <typename ValueType>
class VectorWithLock {
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `typename`

```

export template <typename ValueType>
class VectorWithLock {
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `UnsafeVec`

```

    std::vector<ValueType> &UnsafeVec() { return vec_; }

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `unique_lock`

```
    void Resize(size_t new_size) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
        vec_.resize(new_size);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## V

### `ValueType`

```

export template <typename ValueType>
class VectorWithLock {
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `VectorWithLock`

```
export template <typename ValueType>
class VectorWithLock {
private:
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `value`

```
    VectorWithLock(size_t count) : vec_(count) {}
    VectorWithLock(size_t count, const ValueType &value) : vec_(count, value) {}

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `values`

```

    void SetBatch(size_t begin_idx, const std::vector<ValueType> &values) {
        size_t required_size = begin_idx + values.size();
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `vec_`

```
    std::shared_mutex mutex_;
    std::vector<ValueType> vec_;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `vector`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `vector_with_lock`

```

export module infinity_core:vector_with_lock;

```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `void`

```

    void Resize(size_t new_size) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_with_lock_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
