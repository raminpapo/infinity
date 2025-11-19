# Keywords Index: data_block.cppm

**Source:** `src/storage/data_block.cppm`
**Total Keywords:** 183

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_cppm_docs.md)

### `AppendColumns`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `AppendValue`

```

    void AppendValue(size_t column_index, const Value &value);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `AppendValueByPtr`

```

    void AppendValueByPtr(size_t column_index, const char *value_ptr);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `AppendWith`

```

    void AppendWith(const std::shared_ptr<DataBlock> &other);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `allocated`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `allowed`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `available_capacity`

```
    [[nodiscard]] size_t capacity() const { return capacity_; }
    [[nodiscard]] size_t available_capacity() const { return capacity_ - row_count_; }...
```

[↑ Back to docs](data_block_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `between`

```

// Intermediate data structure transferred between operator.
export struct DataBlock {
```

[↑ Back to docs](data_block_cppm_docs.md)

### `block_id`

```

    void FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `bool`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `buffer`

```
    i32 GetSizeInBytes() const;
    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `bytes`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `Clone`

```

    std::unique_ptr<DataBlock> Clone() const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `ColumnVector`

```

    void Init(const std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `capacity`

```

    void Init(const std::vector<std::shared_ptr<DataType>> &types, size_t capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `capacity_`

```

    [[nodiscard]] size_t capacity() const { return capacity_; }
    [[nodiscard]] size_t available_capacity() const { return capacity_ - row_count_; ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `cause`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `char`

```

    void AppendValueByPtr(size_t column_index, const char *value_ptr);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `colum_idx`

```
        types.reserve(column_count());
        for (size_t colum_idx = 0; colum_idx < column_vectors.size(); ++colum_idx) {
            types.push_bac...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `column_count`

```
public:
    [[nodiscard]] size_t column_count() const { return column_count_; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `column_count_`

```
public:
    [[nodiscard]] size_t column_count() const { return column_count_; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `column_idxes`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `column_index`

```

    [[nodiscard]] Value GetValue(size_t column_index, size_t row_index) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `column_vector`

```
import :selection;
import :column_vector;
import :value;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `column_vectors`

```

    void Init(const std::vector<std::shared_ptr<ColumnVector>> &column_vectors);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `const`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `count`

```

    void AppendWith(const DataBlock *other, size_t from, size_t count);

```

[↑ Back to docs](data_block_cppm_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```

    void Init(const std::vector<std::shared_ptr<DataType>> &types, size_t capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `DataBlock`

```
// Intermediate data structure transferred between operator.
export struct DataBlock {

```

[↑ Back to docs](data_block_cppm_docs.md)

### `DataType`

```

    void Init(const std::vector<std::shared_ptr<DataType>> &types, size_t capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `data`

```

export module infinity_core:data_block;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `data_block`

```

export module infinity_core:data_block;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `default`

```

import :default_values;
import :selection;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `default_values`

```

import :default_values;
import :selection;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_block_cppm_docs.md)


## E

### `Estimated`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `ensured`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `error`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `export`

```

export module infinity_core:data_block;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)


## F

### `FillRowIDVector`

```

    void FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Finalize`

```

    void Finalize();

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Finalized`

```

    [[nodiscard]] bool Finalized() const { return finalized; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `false`

```
    size_t capacity_{0};
    bool initialized = false;
    bool finalized = false;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `finalized`

```

    [[nodiscard]] bool Finalized() const { return finalized; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `from`

```

    void AppendWith(const DataBlock *other, size_t from, size_t count);

```

[↑ Back to docs](data_block_cppm_docs.md)


## G

### `GetSizeInBytes`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
    // Write to ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `GetValue`

```

    [[nodiscard]] Value GetValue(size_t column_index, size_t row_index) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `Init`

```

    void Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Initialized`

```

    [[nodiscard]] bool Initialized() const { return initialized; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `InsertVector`

```

    void InsertVector(const std::shared_ptr<ColumnVector> &vector, size_t index);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Intermediate`

```

// Intermediate data structure transferred between operator.
export struct DataBlock {
```

[↑ Back to docs](data_block_cppm_docs.md)

### `i32`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
    // Write to ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `import`

```

import :default_values;
import :selection;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `index`

```

    [[nodiscard]] Value GetValue(size_t column_index, size_t row_index) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `infinity`

```

export module infinity_core:data_block;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:data_block;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `infinity_exception`

```
import :value;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `initialized`

```

    [[nodiscard]] bool Initialized() const { return initialized; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `inline`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `input`

```

    void Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `input_select`

```

    void Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](data_block_cppm_docs.md)


## J

### `just`

```

    // Reset to just initialized state.
    void Reset();
```

[↑ Back to docs](data_block_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `larger`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_block_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](data_block_cppm_docs.md)


## M

### `Make`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `MakeUniquePtr`

```
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> MakeUniqueP...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `May`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `MoveFrom`

```

    static std::shared_ptr<DataBlock> MoveFrom(std::shared_ptr<DataBlock> &input);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `make_shared`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `make_unique`

```
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> MakeUniqueP...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `maxbytes`

```
    // Read from a serialized version
    static std::shared_ptr<DataBlock> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `module`

```

export module infinity_core:data_block;

```

[↑ Back to docs](data_block_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_block_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] bool Initialized() const { return initialized; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `operator`

```

// Intermediate data structure transferred between operator.
export struct DataBlock {
```

[↑ Back to docs](data_block_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `originally`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `other`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `private`

```

private:
    u16 row_count_{0};
```

[↑ Back to docs](data_block_cppm_docs.md)

### `ptr`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `public`

```

public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
```

[↑ Back to docs](data_block_cppm_docs.md)

### `push_back`

```
        for (size_t colum_idx = 0; colum_idx < column_vectors.size(); ++colum_idx) {
            types.push_back(column_vectors[colum_idx]->data_type(...
```

[↑ Back to docs](data_block_cppm_docs.md)


## R

### `Read`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<DataBlock> ReadAdv(const char *&ptr, i32 maxbyte...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `ReadAdv`

```
    // Read from a serialized version
    static std::shared_ptr<DataBlock> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Reset`

```

    // Reset to just initialized state.
    void Reset();
```

[↑ Back to docs](data_block_cppm_docs.md)

### `RowID`

```

    void FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `requires`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `return`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `row_count`

```

    [[nodiscard]] u16 row_count() const { return row_count_; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `row_count_`

```

    [[nodiscard]] u16 row_count() const { return row_count_; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `row_ids`

```

    void FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `row_index`

```

    [[nodiscard]] Value GetValue(size_t column_index, size_t row_index) const;

```

[↑ Back to docs](data_block_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `Selection`

```

    void Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `SetValue`

```

    void SetValue(size_t column_index, size_t row_index, const Value &val);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `selection`

```
import :default_values;
import :selection;
import :column_vector;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `serialized`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `shared_ptr`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `size`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `size_t`

```

    bool AppendColumns(const DataBlock &other, const std::vector<size_t> &column_idxes);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `state`

```

    // Reset to just initialized state.
    void Reset();
```

[↑ Back to docs](data_block_cppm_docs.md)

### `static`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `std`

```
public:
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> Mak...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `struct`

```

// Intermediate data structure transferred between operator.
export struct DataBlock {
```

[↑ Back to docs](data_block_cppm_docs.md)

### `structure`

```

// Intermediate data structure transferred between operator.
export struct DataBlock {
```

[↑ Back to docs](data_block_cppm_docs.md)


## T

### `TODO`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `ToBriefString`

```

    [[nodiscard]] std::string ToBriefString() const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `than`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `transferred`

```

// Intermediate data structure transferred between operator.
export struct DataBlock {
```

[↑ Back to docs](data_block_cppm_docs.md)

### `types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](data_block_cppm_docs.md)


## U

### `UnInit`

```

    // void UnInit();

```

[↑ Back to docs](data_block_cppm_docs.md)

### `UnionWith`

```

    void UnionWith(const std::shared_ptr<DataBlock> &other);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `u16`

```

    [[nodiscard]] u16 row_count() const { return row_count_; }

```

[↑ Back to docs](data_block_cppm_docs.md)

### `u32`

```

    void FillRowIDVector(std::shared_ptr<std::vector<RowID>> &row_ids, u32 block_id) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_cppm_docs.md)

### `unique_ptr`

```
    static inline std::shared_ptr<DataBlock> Make() { return std::make_shared<DataBlock>(); }
    static inline std::unique_ptr<DataBlock> MakeUniqueP...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)


## V

### `Value`

```

    [[nodiscard]] Value GetValue(size_t column_index, size_t row_index) const;

```

[↑ Back to docs](data_block_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_block_cppm_docs.md)

### `val`

```

import :default_values;
import :selection;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `value`

```

import :default_values;
import :selection;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `value_ptr`

```

    void AppendValueByPtr(size_t column_index, const char *value_ptr);

```

[↑ Back to docs](data_block_cppm_docs.md)

### `vector`

```
import :selection;
import :column_vector;
import :value;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `version`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<DataBlock> ReadAdv(const char *&ptr, i32 maxbyte...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `void`

```

    void Init(const DataBlock *input, const std::shared_ptr<Selection> &input_select);

```

[↑ Back to docs](data_block_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `Write`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](data_block_cppm_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
```

[↑ Back to docs](data_block_cppm_docs.md)

### `when`

```

    // TODO: May cause error when capacity is larger than the originally allocated size
    void Reset(size_t capacity);
```

[↑ Back to docs](data_block_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_block_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_block_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_block_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_block_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
