# Keywords Index: secondary_index_data_impl.cpp

**Source:** `src/storage/secondary_index/secondary_index_data_impl.cpp`
**Total Keywords:** 319

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Append`

```
    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType))...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `add`

```

            // Create Bitmap and add all offsets
            Bitmap bitmap(chunk_row_count_);
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `after`

```
        // pgm_index_ remains nullptr
        // key_ptr_ and offset_ptr_ will be set up after data insertion
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `all`

```
public:
    SecondaryIndexDataT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<HighCardinalityTag>(chunk_row_count) {
      ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `allocate`

```
public:
    SecondaryIndexDataT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<HighCardinalityTag>(chunk_row_count) {
      ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `auto`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return new SecondaryIndexDataT<BigIntT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Bitmap`

```

// Low cardinality implementation (uses unique keys with RoaringBitmap for offsets)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `BufferHandle`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    BufferHandle handle_;
    u32 row_count_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `BufferObj`

```
    const SegmentOffset *offset_ptr_ = nullptr;
    SecondaryIndexChunkDataReader(BufferObj *buffer_obj, u32 row_count) {
        handle_ = buffer_obj...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Build`

```
        }
        pgm_index_->BuildIndex(chunk_row_count_, key_.get());
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `BuildIndex`

```
        }
        pgm_index_->BuildIndex(chunk_row_count_, key_.get());
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `base`

```
import :default_values;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `begin`

```
    const Bitmap *GetOffsetsForKey(const OrderedKeyType &key) const {
        auto it = std::lower_bound(unique_keys_.begin(), unique_keys_.end(), key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `bitmap`

```
    std::vector<OrderedKeyType> unique_keys_;
    std::vector<Bitmap> offset_bitmaps_;
    u32 unique_key_count_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `bitmap_data`

```

                std::vector<char> bitmap_data(bitmap_size);
                char *ptr = bitmap_data.data();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `bitmap_ptr`

```
                const char *ptr = bitmap_data.data();
                auto bitmap_ptr = Bitmap::ReadAdv(ptr, bitmap_size);
                offset_bitm...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `bitmap_size`

```
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
                i32 bitmap_size = const_cast<Bitmap &>(bi...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `bitmaps`

```
    std::vector<OrderedKeyType> unique_keys_;
    std::vector<Bitmap> offset_bitmaps_;
    u32 unique_key_count_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `bool`

```
    }
    bool GetNextDataPair(OrderedKeyType &key, u32 &offset) {
        if (next_offset_ >= row_count_) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `buffer_handle`

```
import :logger;
import :buffer_handle;
import :buffer_obj;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `buffer_obj`

```
import :buffer_handle;
import :buffer_obj;
import :table_index_meta;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `buffer_objs`

```
        pq_;
    explicit SecondaryIndexChunkMerger(const std::vector<std::pair<u32, BufferObj *>> &buffer_objs) {
        readers_.reserve(buffer_obj...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `build`

```
    if (!(data_type->CanBuildSecondaryIndex())) {
        UnrecoverableError(fmt::format("Cannot build secondary index on data type: {}", data_type->T...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `CanBuildSecondaryIndex`

```
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, const u32 chunk_row_count, const bool allocate) {
    if (!(data_type->CanBuildSecon...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Cannot`

```
    if (!(data_type->CanBuildSecondaryIndex())) {
        UnrecoverableError(fmt::format("Cannot build secondary index on data type: {}", data_type->T...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Code`

```
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOffsetsForKey...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Convert`

```
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    BufferHandle handle_;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `ConvertToOrderedType`

```
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    BufferHandle handle_;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Create`

```

            // Create Bitmap and add all offsets
            Bitmap bitmap(chunk_row_count_);
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `call`

```
            for (const auto &bitmap : offset_bitmaps_) {
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `cannot`

```
        }
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOff...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `cardinality`

```

// High cardinality implementation (current implementation)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `case`

```
    switch (data_type->type()) {
        case LogicalType::kTinyInt: {
            return new SecondaryIndexDataT<TinyIntT>(chunk_row_count, allocate)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `char`

```
        }
        std::memcpy(&key, static_cast<const char *>(key_ptr_) + next_offset_ * sizeof(OrderedKeyType), sizeof(key));
        std::memcpy(&of...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `chunk_row_count`

```
public:
    SecondaryIndexDataT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<HighCardinalityTag>(chunk_row_count) {
      ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `chunk_row_count_`

```
        pgm_index_ = GenerateSecondaryPGMIndex<OrderedKeyType>();
        key_ = std::make_unique<OrderedKeyType[]>(chunk_row_count_);
        offset_...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `class`

```
template <typename RawValueType>
class SecondaryIndexDataT final : public SecondaryIndexDataBase<HighCardinalityTag> {
    using OrderedKeyType = Conv...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `clear`

```
            // Read RoaringBitmaps
            offset_bitmaps_.clear();
            offset_bitmaps_.reserve(unique_key_count_);
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `code`

```
    void SetupCompatibilityPointers() {
        // For compatibility with existing code that expects key_ptr_ and offset_ptr_
        // We'll set key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `compatibility`

```

            // Set up key_ptr_ and offset_ptr_ for compatibility
            SetupCompatibilityPointers();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `const`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `const_cast`

```
            for (const auto &bitmap : offset_bitmaps_) {
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `corresponding`

```

        // Build unique keys and corresponding bitmaps
        std::map<OrderedKeyType, std::vector<u32>> key_to_offsets;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `count`

```
    BufferHandle handle_;
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `current`

```

// High cardinality implementation (current implementation)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## D

### `DataType`

```
SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, const u32 chunk_row_count, const bool a...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `DateT`

```
        case LogicalType::kDate: {
            return new SecondaryIndexDataT<DateT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `DateTimeT`

```
        case LogicalType::kDateTime: {
            return new SecondaryIndexDataT<DateTimeT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Default`

```
    if (!table_index_meta) {
        // Default to HighCardinality if no Meta provided
        return static_cast<void *>(GetSecondaryIndexData(data_t...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return new SecondaryIndexDataT<DoubleT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `data`

```

module infinity_core:secondary_index_data.impl;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `default`

```
import :secondary_index_data;
import :default_values;
import :index_base;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `default_values`

```
import :secondary_index_data;
import :default_values;
import :index_base;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `deserialize`

```

                // Use static ReadAdv method to deserialize
                const char *ptr = bitmap_data.data();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `determine`

```
    if (!status.ok()) {
        // Default to HighCardinality if unable to determine
        cardinality = SecondaryIndexCardinality::kHighCardinality...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `directly`

```
        }
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOff...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `else`

```
        return static_cast<void *>(GetSecondaryIndexDataWithCardinality<HighCardinalityTag>(data_type, chunk_row_count, allocate));
    } else {
     ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `emplace`

```
        for (const auto &[row_count, buffer_obj] : buffer_objs) {
            readers_.emplace_back(buffer_obj, row_count);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `emplace_back`

```
        for (const auto &[row_count, buffer_obj] : buffer_objs) {
            readers_.emplace_back(buffer_obj, row_count);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `empty`

```
    bool GetNextDataPair(OrderedKeyType &out_key, u32 &out_offset) {
        if (pq_.empty()) {
            return false;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `end`

```
    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType))...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `error`

```
        if (!map_ptr) {
            UnrecoverableError("InsertData(): error: map_ptr type error.");
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `existing`

```
    void SetupCompatibilityPointers() {
        // For compatibility with existing code that expects key_ptr_ and offset_ptr_
        // We'll set key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `expects`

```
    void SetupCompatibilityPointers() {
        // For compatibility with existing code that expects key_ptr_ and offset_ptr_
        // We'll set key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `explicit`

```
        pq_;
    explicit SecondaryIndexChunkMerger(const std::vector<std::pair<u32, BufferObj *>> &buffer_objs) {
        readers_.reserve(buffer_obj...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## F

### `FloatT`

```
        case LogicalType::kFloat: {
            return new SecondaryIndexDataT<FloatT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `For`

```
    void SetupCompatibilityPointers() {
        // For compatibility with existing code that expects key_ptr_ and offset_ptr_
        // We'll set key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `false`

```
        if (next_offset_ >= row_count_) {
            return false;
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `file_handle`

```
import :index_base;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `final`

```
template <typename RawValueType>
class SecondaryIndexDataT final : public SecondaryIndexDataBase<HighCardinalityTag> {
    using OrderedKeyType = Conv...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `fmt`

```
        if (map_ptr->size() != chunk_row_count_) {
            UnrecoverableError(fmt::format("InsertData(): error: map size: {} != chunk_row_count_: ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `format`

```
        if (map_ptr->size() != chunk_row_count_) {
            UnrecoverableError(fmt::format("InsertData(): error: map size: {} != chunk_row_count_: ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `from`

```

        // Build unique keys and corresponding bitmaps from merged data
        std::map<OrderedKeyType, std::vector<u32>> key_to_offsets;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## G

### `GenerateSecondaryPGMIndex`

```
    SecondaryIndexDataT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<HighCardinalityTag>(chunk_row_count) {
        pgm_in...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetChunkRowCount`

```
        std::tie(key_ptr_, offset_ptr_) = index->GetKeyOffsetPointer();
        assert(index->GetChunkRowCount() == row_count_);
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetData`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetKeyOffsetPointer`

```
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std::tie(key_ptr_, offset_ptr_) = in...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetNextDataPair`

```
    }
    bool GetNextDataPair(OrderedKeyType &key, u32 &offset) {
        if (next_offset_ >= row_count_) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetOffsetsForKey`

```
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOffsetsForKey...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetOffsetsForKeyPtr`

```

    const void *GetOffsetsForKeyPtr(const void *key_ptr) const override {
        const OrderedKeyType *typed_key = static_cast<const OrderedKeyType ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetSecondaryIndexCardinality`

```

    auto [cardinality, status] = table_index_meta->GetSecondaryIndexCardinality();
    if (!status.ok()) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetSecondaryIndexData`

```
SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, const u32 chunk_row_count, const bool a...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetSecondaryIndexDataWithCardinality`

```
SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexDataWithCardinality<HighCardinalityTag>(const std::shared_ptr<DataType> &data_type, cons...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetSecondaryIndexDataWithMeta`

```

void *GetSecondaryIndexDataWithMeta(const std::shared_ptr<DataType> &data_type,
                                    const u32 chunk_row_count,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetSizeInBytes`

```
            for (const auto &bitmap : offset_bitmaps_) {
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetUniqueKeyCount`

```

    u32 GetUniqueKeyCount() const override { return unique_key_count_; }

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetUniqueKeys`

```

    const std::vector<OrderedKeyType> &GetUniqueKeys() const { return unique_keys_; }

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `GetUniqueKeysPtr`

```
    // Virtual method implementations for base class interface
    const void *GetUniqueKeysPtr() const override { return static_cast<const void *>(un...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `get`

```
        offset_ = std::make_unique<SegmentOffset[]>(chunk_row_count_);
        key_ptr_ = key_.get();
        offset_ptr_ = offset_.get();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `greater`

```
                        std::vector<std::tuple<OrderedKeyType, u32, u32>>,
                        std::greater<std::tuple<OrderedKeyType, u32, u32>>>...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## H

### `High`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `HighCardinality`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `HighCardinalityTag`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `handle_`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    BufferHandle handle_;
    u32 row_count_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `InsertData`

```

    void InsertData(const void *ptr) override {
        auto map_ptr = static_cast<const std::multimap<OrderedKeyType, u32> *>(ptr);
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `InsertMergeData`

```

    void InsertMergeData(const std::vector<std::pair<u32, BufferObj *>> &old_chunks) override {
        SecondaryIndexChunkMerger<RawValueType> merge...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return new SecondaryIndexDataT<IntegerT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `i32`

```
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
                i32 bitmap_size = const_cast<Bitmap &>(bi...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `implementation`

```

// High cardinality implementation (current implementation)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `implementations`

```

    // Virtual method implementations for base class interface
    const void *GetUniqueKeysPtr() const override { return static_cast<const void *>(u...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `import`

```

import :secondary_index_data;
import :default_values;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `index`

```

module infinity_core:secondary_index_data.impl;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `index_base`

```
import :default_values;
import :index_base;
import :local_file_handle;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `indexes`

```
public:
    // New method to get offsets for a specific key (for low cardinality indexes)
    const Bitmap *GetOffsetsForKey(const OrderedKeyType &key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:secondary_index_data.impl;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:secondary_index_data.impl;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;
import :secondary_index_pgm;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `insertion`

```
        // pgm_index_ remains nullptr
        // key_ptr_ and offset_ptr_ will be set up after data insertion
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `interface`

```

    // Virtual method implementations for base class interface
    const void *GetUniqueKeysPtr() const override { return static_cast<const void *>(u...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `key`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `key_`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `key_ptr`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `key_ptr_`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `key_to_offsets`

```
        // Build unique keys and corresponding bitmaps
        std::map<OrderedKeyType, std::vector<u32>> key_to_offsets;
        for (const auto &[ke...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `key_val`

```

        for (const auto &[key_val, offsets] : key_to_offsets) {
            unique_keys_.push_back(key_val);
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `keys`

```

// Low cardinality implementation (uses unique keys with RoaringBitmap for offsets)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Load`

```
    SecondaryIndexChunkDataReader(BufferObj *buffer_obj, u32 row_count) {
        handle_ = buffer_obj->Load();
        row_count_ = row_count;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `LoadIndex`

```
        file_handle.Read(offset_ptr_, chunk_row_count_ * sizeof(SegmentOffset));
        pgm_index_->LoadIndex(file_handle);
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `LocalFileHandle`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `LogicalType`

```
    switch (data_type->type()) {
        case LogicalType::kTinyInt: {
            return new SecondaryIndexDataT<TinyIntT>(chunk_row_count, allocate)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Low`

```

// Low cardinality implementation (uses unique keys with RoaringBitmap for offsets)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `LowCardinalityTag`

```
template <typename RawValueType>
class SecondaryIndexDataLowCardinalityT final : public SecondaryIndexDataBase<LowCardinalityTag> {
    using OrderedK...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `local_file_handle`

```
import :index_base;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `logger`

```
import :secondary_index_pgm;
import :logger;
import :buffer_handle;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `low`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `lower_bound`

```
    const Bitmap *GetOffsetsForKey(const OrderedKeyType &key) const {
        auto it = std::lower_bound(unique_keys_.begin(), unique_keys_.end(), key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## M

### `Meta`

```

void *GetSecondaryIndexDataWithMeta(const std::shared_ptr<DataType> &data_type,
                                    const u32 chunk_row_count,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `make_unique`

```
        pgm_index_ = GenerateSecondaryPGMIndex<OrderedKeyType>();
        key_ = std::make_unique<OrderedKeyType[]>(chunk_row_count_);
        offset_...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `map`

```
    void InsertData(const void *ptr) override {
        auto map_ptr = static_cast<const std::multimap<OrderedKeyType, u32> *>(ptr);
        if (!map_...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `map_ptr`

```
    void InsertData(const void *ptr) override {
        auto map_ptr = static_cast<const std::multimap<OrderedKeyType, u32> *>(ptr);
        if (!map_...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `memcpy`

```
        }
        std::memcpy(&key, static_cast<const char *>(key_ptr_) + next_offset_ * sizeof(OrderedKeyType), sizeof(key));
        std::memcpy(&of...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `merged`

```

        // Build unique keys and corresponding bitmaps from merged data
        std::map<OrderedKeyType, std::vector<u32>> key_to_offsets;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `merger`

```
    void InsertMergeData(const std::vector<std::pair<u32, BufferObj *>> &old_chunks) override {
        SecondaryIndexChunkMerger<RawValueType> merger...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `method`

```

                // Use static ReadAdv method to deserialize
                const char *ptr = bitmap_data.data();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `move`

```
            }
            offset_bitmaps_.emplace_back(std::move(bitmap));
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `multimap`

```
    void InsertData(const void *ptr) override {
        auto map_ptr = static_cast<const std::multimap<OrderedKeyType, u32> *>(ptr);
        if (!map_...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## N

### `Need`

```
        default: {
            UnrecoverableError(fmt::format("Need to add secondary index support for data type: {}", data_type->ToString()));
      ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `New`

```
public:
    // New method to get offsets for a specific key (for low cardinality indexes)
    const Bitmap *GetOffsetsForKey(const OrderedKeyType &key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Note`

```
        }
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOff...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `needed`

```
    SecondaryIndexDataLowCardinalityT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<LowCardinalityTag>(chunk_row_count) {
 ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `needs`

```
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOffsetsForKey...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `new`

```
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOffsetsForKey...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `next_key`

```
        pq_.pop();
        OrderedKeyType next_key = {};
        u32 next_offset = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `next_offset`

```
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `next_offset_`

```
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `non`

```
            for (const auto &bitmap : offset_bitmaps_) {
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `nullptr`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## O

### `OrderedKeyType`

```
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    BufferHandle handle_;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `offset`

```
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `offset_`

```
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `offset_bitmaps_`

```
    std::vector<OrderedKeyType> unique_keys_;
    std::vector<Bitmap> offset_bitmaps_;
    u32 unique_key_count_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `offset_ptr_`

```
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
    SecondaryIndexChunkDataReader(BufferObj *buffer_obj, u32 row_c...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `offset_val`

```
            Bitmap bitmap(chunk_row_count_);
            for (u32 offset_val : offsets) {
                bitmap.SetTrue(offset_val);
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `offsets`

```

// Low cardinality implementation (uses unique keys with RoaringBitmap for offsets)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `old_chunks`

```

    void InsertMergeData(const std::vector<std::pair<u32, BufferObj *>> &old_chunks) override {
        SecondaryIndexChunkMerger<RawValueType> merge...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `optimization`

```
            for (const auto &bitmap : offset_bitmaps_) {
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `out_key`

```
    }
    bool GetNextDataPair(OrderedKeyType &out_key, u32 &out_offset) {
        if (pq_.empty()) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `out_offset`

```
    }
    bool GetNextDataPair(OrderedKeyType &out_key, u32 &out_offset) {
        if (pq_.empty()) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `override`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## P

### `PGM`

```
    SecondaryIndexDataT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<HighCardinalityTag>(chunk_row_count) {
        pgm_in...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `pair`

```
        pq_;
    explicit SecondaryIndexChunkMerger(const std::vector<std::pair<u32, BufferObj *>> &buffer_objs) {
        readers_.reserve(buffer_obj...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `pgm_index_`

```
    SecondaryIndexDataT(const u32 chunk_row_count, const bool allocate) : SecondaryIndexDataBase<HighCardinalityTag>(chunk_row_count) {
        pgm_in...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `point`

```

        // Set up compatibility pointers
        SetupCompatibilityPointers();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `pointers`

```

        // Set up compatibility pointers
        SetupCompatibilityPointers();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `pop`

```
        out_offset = offset;
        pq_.pop();
        OrderedKeyType next_key = {};
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `pq_`

```
                        std::greater<std::tuple<OrderedKeyType, u32, u32>>>
        pq_;
    explicit SecondaryIndexChunkMerger(const std::vector<std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `priority_queue`

```
    std::vector<SecondaryIndexChunkDataReader<RawValueType>> readers_;
    std::priority_queue<std::tuple<OrderedKeyType, u32, u32>,
                 ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `private`

```

private:
    void SetupCompatibilityPointers() {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `provided`

```
    if (!table_index_meta) {
        // Default to HighCardinality if no Meta provided
        return static_cast<void *>(GetSecondaryIndexData(data_t...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `ptr`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `public`

```
template <typename RawValueType>
class SecondaryIndexDataT final : public SecondaryIndexDataBase<HighCardinalityTag> {
    using OrderedKeyType = Conv...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `push_back`

```
        for (const auto &[key, offset] : *map_ptr) {
            key_to_offsets[key].push_back(offset);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## R

### `RawValueType`

```

template <typename RawValueType>
struct SecondaryIndexChunkDataReader {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Read`

```
template <typename RawValueType>
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `ReadAdv`

```

                // Use static ReadAdv method to deserialize
                const char *ptr = bitmap_data.data();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `ReadIndexInner`

```

    void ReadIndexInner(LocalFileHandle &file_handle) override {
        file_handle.Read(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType));
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `RoaringBitmap`

```

// Low cardinality implementation (uses unique keys with RoaringBitmap for offsets)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `RoaringBitmaps`

```

            // Save RoaringBitmaps
            for (const auto &bitmap : offset_bitmaps_) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `reader_id`

```
        }
        const auto [key, offset, reader_id] = pq_.top();
        out_key = key;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `readers_`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    std::vector<SecondaryIndexChunkDataReader<RawValueType>> readers_;
    std::priorit...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `remains`

```
        // No PGM index needed for low cardinality
        // pgm_index_ remains nullptr
        // key_ptr_ and offset_ptr_ will be set up after data...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `resize`

```
            // Read unique keys
            unique_keys_.resize(unique_key_count_);
            file_handle.Read(unique_keys_.data(), unique_key_count...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `return`

```
        if (next_offset_ >= row_count_) {
            return false;
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `row_count`

```
    BufferHandle handle_;
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `row_count_`

```
    BufferHandle handle_;
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## S

### `Save`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SaveIndex`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SaveIndexInner`

```

    void SaveIndexInner(LocalFileHandle &file_handle) const override {
        file_handle.Append(key_ptr_, chunk_row_count_ * sizeof(OrderedKeyType)...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SecondaryIndexCardinality`

```

    auto [cardinality, status] = table_index_meta->GetSecondaryIndexCardinality();
    if (!status.ok()) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SecondaryIndexChunkDataReader`

```
template <typename RawValueType>
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SecondaryIndexChunkMerger`

```
template <typename RawValueType>
struct SecondaryIndexChunkMerger {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SecondaryIndexDataBase`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SecondaryIndexDataLowCardinalityT`

```
template <typename RawValueType>
class SecondaryIndexDataLowCardinalityT final : public SecondaryIndexDataBase<LowCardinalityTag> {
    using OrderedK...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SecondaryIndexDataT`

```
template <typename RawValueType>
class SecondaryIndexDataT final : public SecondaryIndexDataBase<HighCardinalityTag> {
    using OrderedKeyType = Conv...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SegmentOffset`

```
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
    SecondaryIndexChunkDataReader(BufferObj *buffer_obj, u32 row_c...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Set`

```

            // Set up key_ptr_ and offset_ptr_ for compatibility
            SetupCompatibilityPointers();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SetTrue`

```
            for (u32 offset : offsets) {
                bitmap.SetTrue(offset);
            }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SetupCompatibilityPointers`

```
            // Set up key_ptr_ and offset_ptr_ for compatibility
            SetupCompatibilityPointers();
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return new SecondaryIndexDataT<SmallIntT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `secondary`

```

module infinity_core:secondary_index_data.impl;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `secondary_index_data`

```

module infinity_core:secondary_index_data.impl;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `secondary_index_pgm`

```
import :infinity_exception;
import :secondary_index_pgm;
import :logger;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `set`

```
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `shared_ptr`

```
SecondaryIndexDataBase<HighCardinalityTag> *
GetSecondaryIndexData(const std::shared_ptr<DataType> &data_type, const u32 chunk_row_count, const bool a...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `should`

```
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOffsetsForKey...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `since`

```
        }
        // Note: offset_ptr_ cannot be directly set since we use RoaringBitmaps
        // Code that needs offsets should use the new GetOff...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `size`

```
        }
        std::memcpy(&key, static_cast<const char *>(key_ptr_) + next_offset_ * sizeof(OrderedKeyType), sizeof(key));
        std::memcpy(&of...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `size_t`

```
        if (it != unique_keys_.end() && *it == key) {
            size_t index = it - unique_keys_.begin();
            return &offset_bitmaps_[index]...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `sizeof`

```
        }
        std::memcpy(&key, static_cast<const char *>(key_ptr_) + next_offset_ * sizeof(OrderedKeyType), sizeof(key));
        std::memcpy(&of...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `specialization`

```

// Template specialization for HighCardinalityTag
template <>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `static`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `static_cast`

```
        row_count_ = row_count;
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std:...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `status`

```

    auto [cardinality, status] = table_index_meta->GetSecondaryIndexCardinality();
    if (!status.ok()) {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `struct`

```
template <typename RawValueType>
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `support`

```
        default: {
            UnrecoverableError(fmt::format("Need to add secondary index support for data type: {}", data_type->ToString()));
      ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `switch`

```
    }
    switch (data_type->type()) {
        case LogicalType::kTinyInt: {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```
                                    const bool allocate,
                                    TableIndexMeta *table_index_meta) {
    if (!table_index_...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Template`

```

// Template specialization for HighCardinalityTag
template <>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `TimeT`

```
        case LogicalType::kTime: {
            return new SecondaryIndexDataT<TimeT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `TimestampT`

```
        case LogicalType::kTimestamp: {
            return new SecondaryIndexDataT<TimestampT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return new SecondaryIndexDataT<TinyIntT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `ToString`

```
    if (!(data_type->CanBuildSecondaryIndex())) {
        UnrecoverableError(fmt::format("Cannot build secondary index on data type: {}", data_type->T...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `table_index_meta`

```
import :buffer_obj;
import :table_index_meta;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `template`

```

template <typename RawValueType>
struct SecondaryIndexChunkDataReader {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `that`

```
    void SetupCompatibilityPointers() {
        // For compatibility with existing code that expects key_ptr_ and offset_ptr_
        // We'll set key...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `tie`

```
        auto *index = static_cast<const SecondaryIndexDataBase<HighCardinalityTag> *>(handle_.GetData());
        std::tie(key_ptr_, offset_ptr_) = in...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `top`

```
        }
        const auto [key, offset, reader_id] = pq_.top();
        out_key = key;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `total_count`

```
        u32 offset = 0;
        u32 total_count = 0;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `true`

```
        ++next_offset_;
        return true;
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `tuple`

```
    std::vector<SecondaryIndexChunkDataReader<RawValueType>> readers_;
    std::priority_queue<std::tuple<OrderedKeyType, u32, u32>,
                 ...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `typed_key`

```
    const void *GetOffsetsForKeyPtr(const void *key_ptr) const override {
        const OrderedKeyType *typed_key = static_cast<const OrderedKeyType *...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `typename`

```

template <typename RawValueType>
struct SecondaryIndexChunkDataReader {
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!map_ptr) {
            UnrecoverableError("InsertData(): error: map_ptr type error.");
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Use`

```
            for (const auto &bitmap : offset_bitmaps_) {
                // Use const_cast to call non-const GetSizeInBytes (needed for optimization)
...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `u32`

```
    BufferHandle handle_;
    u32 row_count_ = 0;
    u32 next_offset_ = 0;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `unable`

```
    if (!status.ok()) {
        // Default to HighCardinality if unable to determine
        cardinality = SecondaryIndexCardinality::kHighCardinality...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `unique`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    std::unique_ptr<OrderedKeyType[]> key_;
    std::unique_ptr<SegmentOffset[]> offset...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `unique_key_count_`

```
    std::vector<Bitmap> offset_bitmaps_;
    u32 unique_key_count_ = 0;

```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `unique_keys_`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    std::vector<OrderedKeyType> unique_keys_;
    std::vector<Bitmap> offset_bitmaps_;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `unique_ptr`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    std::unique_ptr<OrderedKeyType[]> key_;
    std::unique_ptr<SegmentOffset[]> offset...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `uses`

```

// Low cardinality implementation (uses unique keys with RoaringBitmap for offsets)
template <typename RawValueType>
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `using`

```
struct SecondaryIndexChunkDataReader {
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    BufferHandle handle_;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## V

### `VarcharT`

```
        case LogicalType::kVarchar: {
            return new SecondaryIndexDataT<VarcharT>(chunk_row_count, allocate);
        }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `Virtual`

```

    // Virtual method implementations for base class interface
    const void *GetUniqueKeysPtr() const override { return static_cast<const void *>(u...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `vector`

```
    using OrderedKeyType = ConvertToOrderedType<RawValueType>;
    std::vector<SecondaryIndexChunkDataReader<RawValueType>> readers_;
    std::priorit...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `vectors`

```

        // Convert to vectors
        unique_key_count_ = key_to_offsets.size();
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `void`

```
    u32 next_offset_ = 0;
    const void *key_ptr_ = nullptr;
    const SegmentOffset *offset_ptr_ = nullptr;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `WriteAdv`

```
                char *ptr = bitmap_data.data();
                bitmap.WriteAdv(ptr);
                file_handle.Append(bitmap_data.data(), bitmap_si...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `while`

```
        u32 i = 0;
        while (merger.GetNextDataPair(key, offset)) {
            key_[i] = key;
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `will`

```
        // pgm_index_ remains nullptr
        // key_ptr_ and offset_ptr_ will be set up after data insertion
    }
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
