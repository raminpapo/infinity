# Keywords Index: selection.cppm

**Source:** `src/storage/column_vector/selection.cppm`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](selection_cppm_docs.md)

### `Append`

```

    inline void Append(size_t row_idx) {
        Set(latest_selection_idx_, row_idx);
```

[↑ Back to docs](selection_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](selection_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)

### `Capacity`

```

    inline size_t Capacity() const {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `capacity`

```
struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `capacity_`

```
struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `class`

```

export class Selection {
public:
```

[↑ Back to docs](selection_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `const`

```

    inline size_t Get(size_t idx) const {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `container`

```
        if (selection_vector == nullptr) {
            UnrecoverableError("Selection container isn't initialized");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `count`

```
struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
```

[↑ Back to docs](selection_cppm_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    void Initialize(size_t count = DEFAULT_VECTOR_SIZE) {
        storage_ = std::make_shared<SelectionData>(count);
```

[↑ Back to docs](selection_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("SelectionData");
#endif
```

[↑ Back to docs](selection_cppm_docs.md)

### `data`

```
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("Too large size for selection data.");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `data_`

```
        }
        data_ = std::make_unique<u16[]>(count);
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](selection_cppm_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](selection_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](selection_cppm_docs.md)


## E

### `Exceed`

```
        if (selection_idx >= storage_->capacity_) {
            UnrecoverableError("Exceed the selection vector capacity.");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("SelectionData");
#endif
    }
```

[↑ Back to docs](selection_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `explicit`

```
struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `export`

```

export module infinity_core:selection;

```

[↑ Back to docs](selection_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)


## G

### `Get`

```

    inline size_t Get(size_t idx) const {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("SelectionData");
#endif
```

[↑ Back to docs](selection_cppm_docs.md)

### `get`

```
        storage_ = std::make_shared<SelectionData>(count);
        selection_vector = storage_->data_.get();
    }
```

[↑ Back to docs](selection_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](selection_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](selection_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        data_ = std::make_unique<u16[]>(count);
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("SelectionData");
```

[↑ Back to docs](selection_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("SelectionData");
#endif
```

[↑ Back to docs](selection_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `Initialize`

```

    void Initialize(size_t count = DEFAULT_VECTOR_SIZE) {
        storage_ = std::make_shared<SelectionData>(count);
```

[↑ Back to docs](selection_cppm_docs.md)

### `idx`

```

    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `ifdef`

```
        data_ = std::make_unique<u16[]>(count);
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("SelectionData");
```

[↑ Back to docs](selection_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :default_values;
```

[↑ Back to docs](selection_cppm_docs.md)

### `infinity`

```

export module infinity_core:selection;

```

[↑ Back to docs](selection_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:selection;

```

[↑ Back to docs](selection_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :default_values;
```

[↑ Back to docs](selection_cppm_docs.md)

### `initialized`

```
        if (selection_vector == nullptr) {
            UnrecoverableError("Selection container isn't initialized");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `inline`

```

    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `isn`

```
        if (selection_vector == nullptr) {
            UnrecoverableError("Selection container isn't initialized");
        }
```

[↑ Back to docs](selection_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](selection_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](selection_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)

### `large`

```
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("Too large size for selection data.");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `last`

```
        if (idx >= latest_selection_idx_) {
            UnrecoverableError("Exceed the last row of the selection vector.");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `latest_selection_idx_`

```
    inline void Append(size_t row_idx) {
        Set(latest_selection_idx_, row_idx);
        ++latest_selection_idx_;
```

[↑ Back to docs](selection_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](selection_cppm_docs.md)


## M

### `make_shared`

```
    void Initialize(size_t count = DEFAULT_VECTOR_SIZE) {
        storage_ = std::make_shared<SelectionData>(count);
        selection_vector = storag...
```

[↑ Back to docs](selection_cppm_docs.md)

### `make_unique`

```
        }
        data_ = std::make_unique<u16[]>(count);
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](selection_cppm_docs.md)

### `max`

```
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("T...
```

[↑ Back to docs](selection_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `module`

```

export module infinity_core:selection;

```

[↑ Back to docs](selection_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](selection_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `nullptr`

```
    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
            UnrecoverableError("Selection conta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `numeric_limits`

```
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("T...
```

[↑ Back to docs](selection_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `operator`

```

    inline u16 &operator[](size_t idx) const {
        if (idx >= latest_selection_idx_) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](selection_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)

### `private`

```

private:
    size_t latest_selection_idx_{};
```

[↑ Back to docs](selection_cppm_docs.md)

### `public`

```
export class Selection {
public:
    Selection() {
```

[↑ Back to docs](selection_cppm_docs.md)


## R

### `Reset`

```

    void Reset() {
        storage_.reset();
```

[↑ Back to docs](selection_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `reset`

```
    void Reset() {
        storage_.reset();
        latest_selection_idx_ = 0;
```

[↑ Back to docs](selection_cppm_docs.md)

### `return`

```
        if (selection_vector == nullptr) {
            return idx;
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `row`

```

    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `row_idx`

```

    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)

### `Selection`

```

struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `SelectionData`

```

struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `Set`

```

    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `Size`

```

    inline size_t Size() const {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `selection`

```

export module infinity_core:selection;

```

[↑ Back to docs](selection_cppm_docs.md)

### `selection_idx`

```

    inline void Set(size_t selection_idx, size_t row_idx) {
        if (selection_vector == nullptr) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `selection_vector`

```
        storage_ = std::make_shared<SelectionData>(count);
        selection_vector = storage_->data_.get();
    }
```

[↑ Back to docs](selection_cppm_docs.md)

### `shared_ptr`

```
    u16 *selection_vector{};
    std::shared_ptr<SelectionData> storage_{};
};
```

[↑ Back to docs](selection_cppm_docs.md)

### `size`

```
struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `size_t`

```
struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
```

[↑ Back to docs](selection_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](selection_cppm_docs.md)

### `std`

```
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("T...
```

[↑ Back to docs](selection_cppm_docs.md)

### `storage_`

```
    void Initialize(size_t count = DEFAULT_VECTOR_SIZE) {
        storage_ = std::make_shared<SelectionData>(count);
        selection_vector = storag...
```

[↑ Back to docs](selection_cppm_docs.md)

### `struct`

```

struct SelectionData {
    explicit SelectionData(size_t count) : capacity_(count) {
```

[↑ Back to docs](selection_cppm_docs.md)


## T

### `Too`

```
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("Too large size for selection data.");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](selection_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)

### `UnrecoverableError`

```
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("Too large size for selection data.");
        }
```

[↑ Back to docs](selection_cppm_docs.md)

### `u16`

```
    explicit SelectionData(size_t count) : capacity_(count) {
        if (count > std::numeric_limits<u16>::max()) {
            UnrecoverableError("T...
```

[↑ Back to docs](selection_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](selection_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<u16[]> data_{};
    size_t capacity_{};
```

[↑ Back to docs](selection_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](selection_cppm_docs.md)

### `vector`

```
        storage_ = std::make_shared<SelectionData>(count);
        selection_vector = storage_->data_.get();
    }
```

[↑ Back to docs](selection_cppm_docs.md)

### `void`

```

    void Initialize(size_t count = DEFAULT_VECTOR_SIZE) {
        storage_ = std::make_shared<SelectionData>(count);
```

[↑ Back to docs](selection_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](selection_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](selection_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](selection_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](selection_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](selection_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
