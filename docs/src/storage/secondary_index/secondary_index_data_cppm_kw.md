# Keywords Index: secondary_index_data.cppm

**Source:** `src/storage/secondary_index/secondary_index_data.cppm`
**Total Keywords:** 208

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `access`

```

    // Virtual methods for low cardinality access (default implementations for high cardinality)
    virtual u32 GetUniqueKeyCount() const { return 0...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `aliases`

```

// Type aliases for backward compatibility
export using SecondaryIndexData = SecondaryIndexDataBase<HighCardinalityTag>;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `allocate`

```
export SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool alloca...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `auto`

```

    [[nodiscard]] inline auto SearchPGM(const void *val_ptr) const {
        if (!pgm_index_) {
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `BigIntT`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `BufferObj`

```

class BufferObj;
class TableIndexMeta;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `backward`

```

// Type aliases for backward compatibility
export using SecondaryIndexData = SecondaryIndexDataBase<HighCardinalityTag>;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `base`

```

// Template base class for SecondaryIndexData with cardinality parameter
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `bool`

```
export SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool alloca...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `both`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `buffer_handle`

```
import :secondary_index_pgm;
import :buffer_handle;
import :logger;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Cardinality`

```

// Cardinality tag types for template specialization
export struct HighCardinalityTag {};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `CardinalityTag`

```
// Cardinality tag types for template specialization
export struct HighCardinalityTag {};
export struct LowCardinalityTag {};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ConvertToHashU64`

```
template <typename T>
concept ConvertToHashU64 = IsAnyOf<T, VarcharT, std::string_view>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ConvertToOrdered`

```
template <typename T>
concept ConvertToOrderedI32 = IsAnyOf<T, DateT, TimeT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ConvertToOrderedI32`

```
template <typename T>
concept ConvertToOrderedI32 = IsAnyOf<T, DateT, TimeT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ConvertToOrderedI64`

```
template <typename T>
concept ConvertToOrderedI64 = IsAnyOf<T, DateTimeT, TimestampT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ConvertToOrderedKeyValue`

```
export template <typename RawValueType>
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    static_assert(false, "ty...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ConvertToOrderedType`

```
    requires KeepOrderedSelf<T> or ConvertToOrderedI32<T> or ConvertToOrderedI64<T> or ConvertToHashU64<T>
using ConvertToOrderedType = typename Conve...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `can`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `cardinality`

```

// Template base class for SecondaryIndexData with cardinality parameter
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `chunk_row_count`

```
protected:
    u32 chunk_row_count_ = 0;
    // pgm index
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `chunk_row_count_`

```
protected:
    u32 chunk_row_count_ = 0;
    // pgm index
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `class`

```

class BufferObj;
class TableIndexMeta;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :secondary_index_pgm;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `compatibility`

```

// Type aliases for backward compatibility
export using SecondaryIndexData = SecondaryIndexDataBase<HighCardinalityTag>;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `concept`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `const`

```
export template <typename T>
constexpr LogicalType GetLogicalType = LogicalType::kInvalid;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `constexpr`

```
export template <typename T>
constexpr LogicalType GetLogicalType = LogicalType::kInvalid;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `create`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## D

### `DataType`

```
export SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool alloca...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `DateT`

```
template <typename T>
concept ConvertToOrderedI32 = IsAnyOf<T, DateT, TimeT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `DateTimeT`

```
template <typename T>
concept ConvertToOrderedI64 = IsAnyOf<T, DateTimeT, TimestampT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `DoubleT`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `data`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `default`

```

import :default_values;
import :local_file_handle;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `default_values`

```

import :default_values;
import :local_file_handle;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `determines`

```

// Factory function that determines cardinality from TableIndexMeta
export void *
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `explicit`

```
public:
    explicit SecondaryIndexDataBase(u32 chunk_row_count) : chunk_row_count_(chunk_row_count) {}

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `export`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## F

### `Factory`

```

// Factory function that determines cardinality from TableIndexMeta
export void *
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `FloatT`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `factory`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `false`

```
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    static_assert(false, "type not supported");
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `file_handle`

```
import :default_values;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `from`

```

// Factory function that determines cardinality from TableIndexMeta
export void *
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `function`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## G

### `GetChunkRowCount`

```

    [[nodiscard]] inline u32 GetChunkRowCount() const { return chunk_row_count_; }

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetEpochTime`

```
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    return value.GetEpochTime();
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetKeyOffsetPointer`

```

    [[nodiscard]] std::pair<const void *, const SegmentOffset *> GetKeyOffsetPointer() const { return {key_ptr_, offset_ptr_}; }

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetLogicalType`

```
export template <typename T>
constexpr LogicalType GetLogicalType = LogicalType::kInvalid;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetOffsetsForKeyPtr`

```
    virtual const void *GetUniqueKeysPtr() const { return nullptr; }
    virtual const void *GetOffsetsForKeyPtr(const void *key_ptr) const { return n...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetSecondaryIndexData`

```
export SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool alloca...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetSecondaryIndexDataWithCardinality`

```
SecondaryIndexDataBase<CardinalityTag> *
GetSecondaryIndexDataWithCardinality(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool al...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetSecondaryIndexDataWithMeta`

```
export void *
GetSecondaryIndexDataWithMeta(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool allocate, TableIndexMeta *table_inde...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetUniqueKeyCount`

```
    // Virtual methods for low cardinality access (default implementations for high cardinality)
    virtual u32 GetUniqueKeyCount() const { return 0;...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetUniqueKeysPtr`

```
    virtual u32 GetUniqueKeyCount() const { return 0; }
    virtual const void *GetUniqueKeysPtr() const { return nullptr; }
    virtual const void *G...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `GetValue`

```
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    return value.GetValue();
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## H

### `HighCardinalityTag`

```
// Cardinality tag types for template specialization
export struct HighCardinalityTag {};
export struct LowCardinalityTag {};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `hash`

```
ConvertToOrderedType<std::string_view> ConvertToOrderedKeyValue(std::string_view value) {
    return std::hash<std::string_view>{}(value);
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `high`

```

    // Virtual methods for low cardinality access (default implementations for high cardinality)
    virtual u32 GetUniqueKeyCount() const { return 0...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `InsertData`

```

    virtual void InsertData(const void *ptr) = 0;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `InsertMergeData`

```

    virtual void InsertMergeData(const std::vector<std::pair<u32, BufferObj *>> &old_chunks) = 0;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `IntegerT`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `IsAnyOf`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `i32`

```
struct ConvertToOrdered<T> {
    using type = i32;
};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `i64`

```
struct ConvertToOrdered<T> {
    using type = i64;
};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `implementations`

```

    // Virtual methods for low cardinality access (default implementations for high cardinality)
    virtual u32 GetUniqueKeyCount() const { return 0...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `import`

```

import :default_values;
import :local_file_handle;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `index`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `initialized`

```
        if (!pgm_index_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline auto SearchPGM(const void *val_ptr) const {
        if (!pgm_index_) {
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `KeepOrderedSelf`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `key_ptr`

```
    // k-v data
    void *key_ptr_ = nullptr;
    SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `key_ptr_`

```
    // k-v data
    void *key_ptr_ = nullptr;
    SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `LocalFileHandle`

```

    virtual void SaveIndexInner(LocalFileHandle &file_handle) const = 0;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `LogicalType`

```
export template <typename T>
constexpr LogicalType GetLogicalType = LogicalType::kInvalid;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `LowCardinalityTag`

```
export struct HighCardinalityTag {};
export struct LowCardinalityTag {};

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `local_file_handle`

```
import :default_values;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `logger`

```
import :buffer_handle;
import :logger;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `low`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `methods`

```

    // Virtual methods for low cardinality access (default implementations for high cardinality)
    virtual u32 GetUniqueKeyCount() const { return 0...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `module`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## N

### `New`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Not`

```
        if (!pgm_index_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::pair<const void *, const SegmentOffset *> GetKeyOffsetPointer() const { return {key_ptr_, offset_ptr_}; }

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `nullptr`

```
    // k-v data
    void *key_ptr_ = nullptr;
    SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `offset_ptr_`

```
    void *key_ptr_ = nullptr;
    SegmentOffset *offset_ptr_ = nullptr;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `old_chunks`

```

    virtual void InsertMergeData(const std::vector<std::pair<u32, BufferObj *>> &old_chunks) = 0;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## P

### `pair`

```

    [[nodiscard]] std::pair<const void *, const SegmentOffset *> GetKeyOffsetPointer() const { return {key_ptr_, offset_ptr_}; }

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `parameter`

```

// Template base class for SecondaryIndexData with cardinality parameter
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `pgm`

```
import :column_vector;
import :secondary_index_pgm;
import :buffer_handle;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `pgm_index_`

```
    // pgm index
    std::unique_ptr<SecondaryPGMIndex> pgm_index_;
    // k-v data
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `protected`

```
class SecondaryIndexDataBase {
protected:
    u32 chunk_row_count_ = 0;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ptr`

```
    // pgm index
    std::unique_ptr<SecondaryPGMIndex> pgm_index_;
    // k-v data
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `public`

```

public:
    explicit SecondaryIndexDataBase(u32 chunk_row_count) : chunk_row_count_(chunk_row_count) {}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## R

### `RawValueType`

```

export template <typename RawValueType>
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `ReadIndexInner`

```

    virtual void ReadIndexInner(LocalFileHandle &file_handle) = 0;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `requires`

```
export template <typename T>
    requires KeepOrderedSelf<T> or ConvertToOrderedI32<T> or ConvertToOrderedI64<T> or ConvertToHashU64<T>
using ConvertT...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `return`

```
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    return value;
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## S

### `SaveIndexInner`

```

    virtual void SaveIndexInner(LocalFileHandle &file_handle) const = 0;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SearchIndex`

```
        }
        return pgm_index_->SearchIndex(val_ptr);
    }
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SearchPGM`

```

    [[nodiscard]] inline auto SearchPGM(const void *val_ptr) const {
        if (!pgm_index_) {
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SecondaryIndexData`

```

// Template base class for SecondaryIndexData with cardinality parameter
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SecondaryIndexDataBase`

```
export template <typename CardinalityTag>
class SecondaryIndexDataBase {
protected:
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SecondaryPGMIndex`

```
    // pgm index
    std::unique_ptr<SecondaryPGMIndex> pgm_index_;
    // k-v data
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SegmentOffset`

```
    void *key_ptr_ = nullptr;
    SegmentOffset *offset_ptr_ = nullptr;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `SmallIntT`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `secondary_index_data`

```

export module infinity_core:secondary_index_data;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `secondary_index_pgm`

```
import :column_vector;
import :secondary_index_pgm;
import :buffer_handle;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `shared_ptr`

```
export SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool alloca...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `specialization`

```

// Cardinality tag types for template specialization
export struct HighCardinalityTag {};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `static_assert`

```
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    static_assert(false, "type not supported");
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `std`

```
template <typename T>
concept ConvertToHashU64 = IsAnyOf<T, VarcharT, std::string_view>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `string_view`

```
template <typename T>
concept ConvertToHashU64 = IsAnyOf<T, VarcharT, std::string_view>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `struct`

```
template <typename ValueT>
struct ConvertToOrdered;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `supported`

```
ConvertToOrderedType<RawValueType> ConvertToOrderedKeyValue(RawValueType value) {
    static_assert(false, "type not supported");
}
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## T

### `TableIndexMeta`

```
class BufferObj;
class TableIndexMeta;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Template`

```

// Template base class for SecondaryIndexData with cardinality parameter
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `TimeT`

```
template <typename T>
concept ConvertToOrderedI32 = IsAnyOf<T, DateT, TimeT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `TimestampT`

```
template <typename T>
concept ConvertToOrderedI64 = IsAnyOf<T, DateTimeT, TimestampT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `TinyIntT`

```
template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Type`

```
    requires KeepOrderedSelf<T> or ConvertToOrderedI32<T> or ConvertToOrderedI64<T> or ConvertToHashU64<T>
using ConvertToOrderedType = typename Conve...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `table_index_meta`

```
export void *
GetSecondaryIndexDataWithMeta(const std::shared_ptr<DataType> &data_type, u32 chunk_row_count, bool allocate, TableIndexMeta *table_inde...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `tag`

```

// Cardinality tag types for template specialization
export struct HighCardinalityTag {};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `template`

```

template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `that`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `typename`

```

template <typename T>
concept KeepOrderedSelf = IsAnyOf<T, TinyIntT, SmallIntT, IntegerT, BigIntT, FloatT, DoubleT>;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `UnrecoverableError`

```
        if (!pgm_index_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `u32`

```
protected:
    u32 chunk_row_count_ = 0;
    // pgm index
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `u64`

```
struct ConvertToOrdered<T> {
    using type = u64;
};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `unique_ptr`

```
    // pgm index
    std::unique_ptr<SecondaryPGMIndex> pgm_index_;
    // k-v data
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `using`

```
struct ConvertToOrdered<T> {
    using type = T;
};
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## V

### `ValueT`

```

template <typename ValueT>
struct ConvertToOrdered;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `VarcharT`

```
template <typename T>
concept ConvertToHashU64 = IsAnyOf<T, VarcharT, std::string_view>;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `Virtual`

```

    // Virtual methods for low cardinality access (default implementations for high cardinality)
    virtual u32 GetUniqueKeyCount() const { return 0...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `val_ptr`

```

    [[nodiscard]] inline auto SearchPGM(const void *val_ptr) const {
        if (!pgm_index_) {
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `value`

```

import :default_values;
import :local_file_handle;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `variants`

```

// New factory function that can create both cardinality variants
export template <typename CardinalityTag>
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `vector`

```
import :infinity_exception;
import :column_vector;
import :secondary_index_pgm;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `virtual`

```

    virtual ~SecondaryIndexDataBase() = default;

```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `void`

```
    // k-v data
    void *key_ptr_ = nullptr;
    SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `yet`

```
        if (!pgm_index_) {
            UnrecoverableError("Not initialized yet.");
        }
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
