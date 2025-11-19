# Keywords Index: hash_table.cppm

**Source:** `src/executor/hash_table.cppm`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Append`

```
public:
    void Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `array`

```
public:
    // Key -> (block id -> row array)
    std::unordered_map<std::string, std::unordered_map<size_t, std::vector<size_t>>> hash_table_{};
```

[↑ Back to docs](hash_table_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `block`

```
public:
    void Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `block_id`

```
public:
    void Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `block_row_id`

```

    bool GetOrInsert(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::pair<size_t, size_t> &block_row_id);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `bool`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Clear`

```

    void Clear() { hash_table_.clear(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `ColumnVector`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `class`

```

class HashTableBase {
public:
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `clear`

```

    void Clear() { hash_table_.clear(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `column_vector`

```

import :column_vector;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `columns`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `const`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hash_table_cppm_docs.md)


## D

### `DataType`

```

    void Init(std::vector<std::shared_ptr<DataType>> types);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `default`

```
public:
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hash_table_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `empty`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `export`

```

export module infinity_core:hash_table;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)


## G

### `GetHashKey`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `GetOrInsert`

```

    bool GetOrInsert(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::pair<size_t, size_t> &block_row_id);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)


## H

### `HashTable`

```

class HashTableBase {
public:
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `HashTableBase`

```

class HashTableBase {
public:
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `hash_key`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `hash_table`

```

export module infinity_core:hash_table;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `hash_table_`

```

    void Clear() { hash_table_.clear(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Init`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Initialized`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `import`

```

import :column_vector;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `infinity`

```

export module infinity_core:hash_table;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hash_table;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](hash_table_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Key`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `key_size_`

```
    std::vector<std::shared_ptr<DataType>> types_{};
    size_t key_size_{};
};
```

[↑ Back to docs](hash_table_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hash_table_cppm_docs.md)


## M

### `MergeHashTable`

```

export class MergeHashTable : public HashTableBase {
public:
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `module`

```

export module infinity_core:hash_table;

```

[↑ Back to docs](hash_table_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_cppm_docs.md)


## P

### `pair`

```

    bool GetOrInsert(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::pair<size_t, size_t> &block_row_id);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `public`

```
class HashTableBase {
public:
    virtual ~HashTableBase() = default;
```

[↑ Back to docs](hash_table_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `return`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `row`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `row_count`

```
public:
    void Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `row_id`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `shared_ptr`

```

    void Init(std::vector<std::shared_ptr<DataType>> types);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `size_t`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `std`

```

    void Init(std::vector<std::shared_ptr<DataType>> types);

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `string`

```

    void GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const;

```

[↑ Back to docs](hash_table_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `types_`

```
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }

```

[↑ Back to docs](hash_table_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `unordered_map`

```
    // Key -> (block id -> row array)
    std::unordered_map<std::string, std::unordered_map<size_t, std::vector<size_t>>> hash_table_{};
};
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `vector`

```

import :column_vector;

```

[↑ Back to docs](hash_table_cppm_docs.md)

### `virtual`

```
public:
    virtual ~HashTableBase() = default;
    bool Initialized() const { return !types_.empty(); }
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `void`

```

    void Init(std::vector<std::shared_ptr<DataType>> types);

```

[↑ Back to docs](hash_table_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hash_table_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
