# Keywords Index: heap_twin_operation.cppm

**Source:** `src/storage/knn_index/knn_ivf/heap_twin_operation.cppm`
**Total Keywords:** 130

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `add`

```
    }
    void add(u64 q_id, DistType d, ID i) {
        u32 &size = sizes[q_id];
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `assume`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `been`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `begin`

```
    void reinitialize() {
        std::fill(sizes.begin(), sizes.end(), 0);
        std::fill_n(distance_ptr, nq * top_k, Compare::InitialValue());
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `break`

```
            if (!Compare::Compare(distance[sub], tmp_d)) {
                break;
            }
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `Compare`

```
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Compare>
class heap_twin_multiple {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `capacity`

```
    u32 size{};
    u32 capacity{};
    void down(u32 index) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `class`

```
export template <typename Compare>
class heap_twin_multiple {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `construct_heap`

```
    }
    void construct_heap() {
        for (u32 index = size / 2; index > 0; --index) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## D

### `DistType`

```
class heap_twin_multiple {
    using DistType = typename Compare::DistanceType;
    using ID = typename Compare::IDType;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `DistanceType`

```
class heap_twin_multiple {
    using DistType = typename Compare::DistanceType;
    using ID = typename Compare::IDType;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `default`

```
        : nq{nq}, top_k{top_k}, distance_ptr{distance_ptr}, id_ptr{id_ptr}, sizes(nq) {}
    ~heap_twin_multiple() = default;
    void initialize() { ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `distance`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `distance_ptr`

```
    u32 top_k{};
    DistType *distance_ptr = nullptr;
    ID *id_ptr = nullptr;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `distances`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `down`

```
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `element`

```
// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Co...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `else`

```
            }
        } else {
            ++size;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `end`

```
    void reinitialize() {
        std::fill(sizes.begin(), sizes.end(), 0);
        std::fill_n(distance_ptr, nq * top_k, Compare::InitialValue());
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `explicit`

```
public:
    explicit heap_twin_multiple(u64 nq, u32 top_k, DistType *distance_ptr, ID *id_ptr)
        : nq{nq}, top_k{top_k}, distance_ptr{distance_p...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `export`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `fill`

```
    ~heap_twin_multiple() = default;
    void initialize() { std::fill_n(distance_ptr, nq * top_k, Compare::InitialValue()); }
    void reinitialize()...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `fill_n`

```
    ~heap_twin_multiple() = default;
    void initialize() { std::fill_n(distance_ptr, nq * top_k, Compare::InitialValue()); }
    void reinitialize()...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `from`

```
// assume that distances have been initialized to std::numeric_limits<DistType>::max() / lowest()
// index should start from 1
// the 1st element may ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `full`

```
// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Co...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## H

### `have`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `heap`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `heap_twin`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `heap_twin_multiple`

```
export template <typename Compare>
class heap_twin_multiple {
    using DistType = typename Compare::DistanceType;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `heap_twin_operation`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## I

### `IDType`

```
    using DistType = typename Compare::DistanceType;
    using ID = typename Compare::IDType;
    u64 nq{};
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `InitialValue`

```
    ~heap_twin_multiple() = default;
    void initialize() { std::fill_n(distance_ptr, nq * top_k, Compare::InitialValue()); }
    void reinitialize()...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `id_ptr`

```
    DistType *distance_ptr = nullptr;
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `index`

```
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `infinity`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `initialize`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `initialized`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `largest`

```
// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Co...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `lowest`

```

// assume that distances have been initialized to std::numeric_limits<DistType>::max() / lowest()
// index should start from 1
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## M

### `max`

```

// assume that distances have been initialized to std::numeric_limits<DistType>::max() / lowest()
// index should start from 1
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `module`

```

export module infinity_core:heap_twin_operation;

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `nullptr`

```
    u32 top_k{};
    DistType *distance_ptr = nullptr;
    ID *id_ptr = nullptr;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `numeric_limits`

```

// assume that distances have been initialized to std::numeric_limits<DistType>::max() / lowest()
// index should start from 1
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `pop`

```
    }
    void pop() {
        if (size > 1) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `public`

```

public:
    explicit heap_twin_multiple(u64 nq, u32 top_k, DistType *distance_ptr, ID *id_ptr)
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## Q

### `q_id`

```
    }
    void add(u64 q_id, DistType d, ID i) {
        u32 &size = sizes[q_id];
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## R

### `reinitialize`

```
    void initialize() { std::fill_n(distance_ptr, nq * top_k, Compare::InitialValue()); }
    void reinitialize() {
        std::fill(sizes.begin(), s...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `return`

```
        if (index == 0 || (index << 1) > size) {
            return;
        }
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `should`

```
// assume that distances have been initialized to std::numeric_limits<DistType>::max() / lowest()
// index should start from 1
// the 1st element may ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `size`

```
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `sizes`

```
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `smallest`

```
// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Co...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `sort`

```
    }
    void sort(u64 q_id) {
        u32 &size = sizes[q_id];
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `start`

```
// assume that distances have been initialized to std::numeric_limits<DistType>::max() / lowest()
// index should start from 1
// the 1st element may ...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `static`

```
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `std`

```
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `sub`

```
        ID tmp_i = id[index];
        for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
            if (sub + 1 <= size && Compare::Compare(d...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `swap`

```
        while (size > 1) {
            std::swap(distance[size], distance[1]);
            std::swap(id[size], id[1]);
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## T

### `template`

```
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Compare>
class heap_twin_multiple {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `that`

```

// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `tmp_d`

```
        }
        DistType tmp_d = distance[index];
        ID tmp_i = id[index];
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `tmp_i`

```
        DistType tmp_d = distance[index];
        ID tmp_i = id[index];
        for (u32 sub; (sub = (index << 1)) <= size; index = sub) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `top_k`

```
    u64 nq{};
    u32 top_k{};
    DistType *distance_ptr = nullptr;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `typename`

```
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Compare>
class heap_twin_multiple {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `u32`

```
    u64 nq{};
    u32 top_k{};
    DistType *distance_ptr = nullptr;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `u64`

```
    using ID = typename Compare::IDType;
    u64 nq{};
    u32 top_k{};
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `using`

```
class heap_twin_multiple {
    using DistType = typename Compare::DistanceType;
    using ID = typename Compare::IDType;
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `vector`

```
    ID *id_ptr = nullptr;
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `void`

```
    std::vector<u32> sizes;
    static void down(DistType *distance, ID *id, u32 size, u32 index) {
        if (index == 0 || (index << 1) > size) {
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `when`

```
// assume that distances have been initialized
// the 1st element may not be the largest / smallest when heap is not full
export template <typename Co...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `while`

```
        }
        while (size > 1) {
            std::swap(distance[size], distance[1]);
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](heap_twin_operation_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
