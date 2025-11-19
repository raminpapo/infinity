# Keywords Index: secondary_index_pgm.cppm

**Source:** `src/storage/secondary_index/secondary_index_pgm.cppm`
**Total Keywords:** 186

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Already`

```
        if (initialized_) {
            UnrecoverableError("Already initialized.");
        }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Append`

```
            u32 save_n = this->n;
            file_handle.Append(&save_n, sizeof(save_n));
        }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `approximate`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `auto`

```
        }
        auto typed_data_ptr = static_cast<const IndexValueType *>(data_ptr);
        pgm_index_ = std::make_unique<PGMWithExtraFunction<Inde...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `BuildIndex`

```

    virtual void BuildIndex(size_t data_cnt, const void *data_ptr) = 0;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `bool`

```
    std::unique_ptr<PGMWithExtraFunction<IndexValueType>> pgm_index_;
    bool initialized_{false};

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `bound`

```
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound of the range.
    size_t upper_bo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `built`

```
// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;               ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `call`

```

    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `class`

```
template <typename IndexValueType>
class PGMWithExtraFunction final : public PGMIndexType<IndexValueType> {
public:
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `composing`

```
// K first_key;                        ///< The smallest element. K is the type of key.
// std::vector<Segment> segments;      ///< The segments compo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `const`

```

    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `constructor`

```

    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## D

### `data`

```
    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
    template <typename RandomIt>
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `data_cnt`

```

    virtual void BuildIndex(size_t data_cnt, const void *data_ptr) = 0;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `data_ptr`

```

    virtual void BuildIndex(size_t data_cnt, const void *data_ptr) = 0;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `decltype`

```
            this->segments.resize(save_size);
            file_handle.Read(this->segments.data(), save_size * sizeof(typename decltype(this->segments)...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `default`

```
public:
    PGMWithExtraFunction() = default;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `double`

```
template <typename T>
    requires std::is_same_v<T, double>
struct PGMT<T> {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## E

### `each`

```
// std::vector<Segment> segments;      ///< The segments composing the index.
// std::vector<size_t> levels_offsets; ///< The starting position of eac...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `element`

```
// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;               ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `elements`

```
// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;               ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `export`

```

export module infinity_core:secondary_index_pgm;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## F

### `Floating`

```
// K key;             ///< The first key that the segment indexes.
// Floating slope;    ///< The slope of the segment.
// int32_t intercept; ///< The...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `false`

```
    std::unique_ptr<PGMWithExtraFunction<IndexValueType>> pgm_index_;
    bool initialized_{false};

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `final`

```
template <typename IndexValueType>
class PGMWithExtraFunction final : public PGMIndexType<IndexValueType> {
public:
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `first`

```
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;                        ///< The smallest e...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `first_key`

```
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;                        ///< The smallest e...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `float`

```
template <typename T>
    requires std::is_integral_v<T> || std::is_same_v<T, float>
struct PGMT<T> {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## G

### `GenerateSecondaryPGMIndex`

```
export template <typename IndexValueType>
inline std::unique_ptr<SecondaryPGMIndex> GenerateSecondaryPGMIndex() {
    return std::make_unique<Secondar...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `IndexValueType`

```

template <typename IndexValueType>
using PGMIndexType = PGMT<IndexValueType>::type;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `index`

```

export module infinity_core:secondary_index_pgm;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `indexes`

```
// Segment member objects:
// K key;             ///< The first key that the segment indexes.
// Floating slope;    ///< The slope of the segment.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `infinity`

```

export module infinity_core:secondary_index_pgm;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:secondary_index_pgm;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `initialized`

```
    std::unique_ptr<PGMWithExtraFunction<IndexValueType>> pgm_index_;
    bool initialized_{false};

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `initialized_`

```
    std::unique_ptr<PGMWithExtraFunction<IndexValueType>> pgm_index_;
    bool initialized_{false};

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `inline`

```

    inline void Load(LocalFileHandle &file_handle) {
        {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `input`

```
    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
    template <typename RandomIt>
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `int32_t`

```
// Floating slope;    ///< The slope of the segment.
// int32_t intercept; ///< The intercept of the segment.

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `intercept`

```
// Floating slope;    ///< The slope of the segment.
// int32_t intercept; ///< The intercept of the segment.

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `is_integral_v`

```
template <typename T>
    requires std::is_integral_v<T> || std::is_same_v<T, float>
struct PGMT<T> {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `is_same_v`

```
template <typename T>
    requires std::is_integral_v<T> || std::is_same_v<T, float>
struct PGMT<T> {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `key`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Load`

```

    inline void Load(LocalFileHandle &file_handle) {
        {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `LoadIndex`

```

    virtual void LoadIndex(LocalFileHandle &file_handle) = 0;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `LocalFileHandle`

```

    inline void Load(LocalFileHandle &file_handle) {
        {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `last`

```
    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
    template <typename RandomIt>
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `level`

```
// std::vector<Segment> segments;      ///< The segments composing the index.
// std::vector<size_t> levels_offsets; ///< The starting position of eac...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `levels_offsets`

```
// std::vector<Segment> segments;      ///< The segments composing the index.
// std::vector<size_t> levels_offsets; ///< The starting position of eac...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `load`

```
        {
            // load n
            u32 save_n;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `lower`

```
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound of the range.
    size_t upper_bo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `lower_bound_`

```
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound of the range.
    size_t upper_bo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## M

### `make_unique`

```
        }
        pgm_index_ = std::make_unique<PGMWithExtraFunction<IndexValueType>>();
        pgm_index_->Load(file_handle);
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `member`

```

// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `module`

```

export module infinity_core:secondary_index_pgm;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## N

### `Not`

```
        if (!initialized_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `need`

```
    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
    template <typename RandomIt>
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `number`

```
// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;               ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## O

### `objects`

```

// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `order`

```
// std::vector<Segment> segments;      ///< The segments composing the index.
// std::vector<size_t> levels_offsets; ///< The starting position of eac...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `override`

```

    ~SecondaryPGMIndexTemplate() override = default;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## P

### `PGMIndex`

```
struct PGMT<T> {
    using type = PGMIndex<T, 64, 4, float>;
};
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `PGMIndexType`

```
template <typename IndexValueType>
using PGMIndexType = PGMT<IndexValueType>::type;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `PGMT`

```
template <typename T>
struct PGMT;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `PGMWithExtraFunction`

```
template <typename IndexValueType>
class PGMWithExtraFunction final : public PGMIndexType<IndexValueType> {
public:
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `pgm_index_`

```
class SecondaryPGMIndexTemplate final : public SecondaryPGMIndex {
    std::unique_ptr<PGMWithExtraFunction<IndexValueType>> pgm_index_;
    bool init...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `pos`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `pos_`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `position`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `public`

```
template <typename IndexValueType>
class PGMWithExtraFunction final : public PGMIndexType<IndexValueType> {
public:
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## R

### `RandomIt`

```
    // input data in range (first, last) need to be sorted
    template <typename RandomIt>
    PGMWithExtraFunction(RandomIt first, RandomIt last) : ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Read`

```
            u32 save_n;
            file_handle.Read(&save_n, sizeof(save_n));
            this->n = save_n;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `range`

```
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound of the range.
    size_t upper_bo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `requires`

```
template <typename T>
    requires std::is_integral_v<T> || std::is_same_v<T, float>
struct PGMT<T> {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `resize`

```
            file_handle.Read(&save_size, sizeof(save_size));
            this->segments.resize(save_size);
            file_handle.Read(this->segments...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `return`

```
        auto [pos, lo, hi] = pgm_index_->search(val);
        return {pos, lo, hi};
    }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `reverse`

```
// std::vector<Segment> segments;      ///< The segments composing the index.
// std::vector<size_t> levels_offsets; ///< The starting position of eac...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## S

### `Save`

```

    inline void Save(LocalFileHandle &file_handle) const {
        {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `SaveIndex`

```

    virtual void SaveIndex(LocalFileHandle &file_handle) const = 0;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `SearchIndex`

```

    virtual SecondaryIndexApproxPos SearchIndex(const void *val_ptr) const = 0;
};
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `SecondaryIndexApproxPos`

```

struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `SecondaryPGMIndex`

```

export class SecondaryPGMIndex {
public:
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `SecondaryPGMIndexTemplate`

```
template <typename IndexValueType>
class SecondaryPGMIndexTemplate final : public SecondaryPGMIndex {
    std::unique_ptr<PGMWithExtraFunction<IndexVa...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `Segment`

```
// K first_key;                        ///< The smallest element. K is the type of key.
// std::vector<Segment> segments;      ///< The segments compo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `save`

```
            // load n
            u32 save_n;
            file_handle.Read(&save_n, sizeof(save_n));
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `save_first_key`

```
            // load first_key
            IndexValueType save_first_key;
            file_handle.Read(&save_first_key, sizeof(save_first_key));
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `save_levels_offsets_size`

```
            // load std::vector<size_t> levels_offsets
            u32 save_levels_offsets_size;
            file_handle.Read(&save_levels_offsets_siz...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `save_n`

```
            // load n
            u32 save_n;
            file_handle.Read(&save_n, sizeof(save_n));
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `save_size`

```
            // load std::vector<Segment> segments
            u32 save_size;
            file_handle.Read(&save_size, sizeof(save_size));
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `search`

```
        auto val = *(static_cast<const IndexValueType *>(val_ptr));
        auto [pos, lo, hi] = pgm_index_->search(val);
        return {pos, lo, hi}...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `secondary_index_pgm`

```

export module infinity_core:secondary_index_pgm;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `segment`

```
// K first_key;                        ///< The smallest element. K is the type of key.
// std::vector<Segment> segments;      ///< The segments compo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `segments`

```
// K first_key;                        ///< The smallest element. K is the type of key.
// std::vector<Segment> segments;      ///< The segments compo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `size`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `size_t`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `sizeof`

```
            u32 save_n;
            file_handle.Read(&save_n, sizeof(save_n));
            this->n = save_n;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `slope`

```
// K key;             ///< The first key that the segment indexes.
// Floating slope;    ///< The slope of the segment.
// int32_t intercept; ///< The...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `smallest`

```
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;                        ///< The smallest e...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `sorted`

```
    // call PGMIndexType constructor
    // input data in range (first, last) need to be sorted
    template <typename RandomIt>
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `starting`

```
// std::vector<Segment> segments;      ///< The segments composing the index.
// std::vector<size_t> levels_offsets; ///< The starting position of eac...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `static_cast`

```
        }
        auto typed_data_ptr = static_cast<const IndexValueType *>(data_ptr);
        pgm_index_ = std::make_unique<PGMWithExtraFunction<Inde...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `std`

```
template <typename T>
    requires std::is_integral_v<T> || std::is_same_v<T, float>
struct PGMT<T> {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `struct`

```

struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## T

### `The`

```
struct SecondaryIndexApproxPos {
    size_t pos_{};         ///< The approximate position of the key.
    size_t lower_bound_{}; ///< The lower bound ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `template`

```

template <typename T>
struct PGMT;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `that`

```
// Segment member objects:
// K key;             ///< The first key that the segment indexes.
// Floating slope;    ///< The slope of the segment.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `true`

```
        pgm_index_->Load(file_handle);
        initialized_ = true;
    }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `type`

```

template <typename T>
struct PGMT;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `typed_data_ptr`

```
        }
        auto typed_data_ptr = static_cast<const IndexValueType *>(data_ptr);
        pgm_index_ = std::make_unique<PGMWithExtraFunction<Inde...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `typename`

```

template <typename T>
struct PGMT;
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `UnrecoverableError`

```
        if (!initialized_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `u32`

```
            // load n
            u32 save_n;
            file_handle.Read(&save_n, sizeof(save_n));
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `unique_ptr`

```
class SecondaryPGMIndexTemplate final : public SecondaryPGMIndex {
    std::unique_ptr<PGMWithExtraFunction<IndexValueType>> pgm_index_;
    bool init...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `upper`

```
    size_t lower_bound_{}; ///< The lower bound of the range.
    size_t upper_bound_{}; ///< The upper bound of the range.
};
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `upper_bound_`

```
    size_t lower_bound_{}; ///< The lower bound of the range.
    size_t upper_bound_{}; ///< The upper bound of the range.
};
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `using`

```
struct PGMT<T> {
    using type = PGMIndex<T, 64, 4, float>;
};
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `val`

```
            this->segments.resize(save_size);
            file_handle.Read(this->segments.data(), save_size * sizeof(typename decltype(this->segments)...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `val_ptr`

```

    virtual SecondaryIndexApproxPos SearchIndex(const void *val_ptr) const = 0;
};
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `value_type`

```
            this->segments.resize(save_size);
            file_handle.Read(this->segments.data(), save_size * sizeof(typename decltype(this->segments)...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `vector`

```
// K first_key;                        ///< The smallest element. K is the type of key.
// std::vector<Segment> segments;      ///< The segments compo...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `virtual`

```
public:
    virtual ~SecondaryPGMIndex() = default;

```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `void`

```

    inline void Load(LocalFileHandle &file_handle) {
        {
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `was`

```
// PGMIndex member objects:
// size_t n;                           ///< The number of elements this index was built on.
// K first_key;               ...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `yet`

```
        if (!initialized_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_pgm_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
