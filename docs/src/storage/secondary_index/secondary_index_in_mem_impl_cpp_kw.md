# Keywords Index: secondary_index_in_mem_impl.cpp

**Source:** `src/storage/secondary_index/secondary_index_in_mem_impl.cpp`
**Total Keywords:** 232

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `anymore`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `auto`

```
        MemIndexInserterIter1<RawValueType> iter(block_offset, col, offset, row_count);
        const auto inserted_rows = InsertInner(iter);
        ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return std::make_shared<SecondaryIndexInMemT<BigIntT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Bitmask`

```
    }
    std::pair<u32, Bitmask> RangeQuery(const void *input) const override {
        const auto &[segment_row_count, b, e] = *static_cast<const st...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `BlockOffset`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `BufferHandle`

```
    void Dump(BufferObj *buffer_obj) const override {
        BufferHandle handle = buffer_obj->Load();
        auto data_ptr = static_cast<SecondaryI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `BufferObj`

```

    void Dump(BufferObj *buffer_obj) const override {
        BufferHandle handle = buffer_obj->Load();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `base_memindex`

```
import :logger;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `begin_row_id`

```
    using KeyType = ConvertToOrderedType<RawValueType>;
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for bett...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `begin_row_id_`

```
    using KeyType = ConvertToOrderedType<RawValueType>;
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for bett...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `better`

```
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for better concurrent performance
    RcuMultiMap<KeyType, u32> ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `block_column_iter`

```
import :buffer_manager;
import :block_column_iter;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `block_offset`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `break`

```
            if (!opt.has_value()) {
                break;
            }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `buffer_handle`

```
import :secondary_index_data;
import :buffer_handle;
import :logger;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `buffer_manager`

```
import :default_values;
import :buffer_manager;
import :block_column_iter;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `buffer_obj`

```
import :column_vector;
import :buffer_obj;
import :rcu_multimap;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `build`

```
    if (!column_def->type()->CanBuildSecondaryIndex()) {
        UnrecoverableError("Column type can't build secondary index");
    }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `CanBuildSecondaryIndex`

```
std::shared_ptr<SecondaryIndexInMem> SecondaryIndexInMem::NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
 ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo SecondaryIndexInMem::GetChunkIndexMetaInfo() const { return ChunkIndexMetaInfo{"", GetBeginRowID(), GetRowCount(), 0, 0}; }

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Column`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `ColumnDef`

```

std::shared_ptr<SecondaryIndexInMem> SecondaryIndexInMem::NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `ColumnVector`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `ConvertToOrderedKeyValue`

```
                std::span<const char> data = column_vector->GetVarcharInner(*v_ptr);
                const KeyType key = ConvertToOrderedKeyValue(std:...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `ConvertToOrderedType`

```
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType>;
    const RowID begin_row_id_;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `can`

```
    if (!column_def->type()->CanBuildSecondaryIndex()) {
        UnrecoverableError("Column type can't build secondary index");
    }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `case`

```
    switch (column_def->type()->type()) {
        case LogicalType::kTinyInt: {
            return std::make_shared<SecondaryIndexInMemT<TinyIntT>>(be...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `char`

```
            const auto &[v_ptr, offset] = opt.value();
            if constexpr (std::is_same_v<RawValueType, VarcharT>) {
                auto column...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `class`

```
template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `col`

```
import :buffer_manager;
import :block_column_iter;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `column_vector`

```
import :memindex_tracer;
import :column_vector;
import :buffer_obj;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `concurrency`

```
        u32 inserted_count = 0;
        // No lock needed - RcuMultiMap handles concurrency internally
        while (true) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `concurrent`

```
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for better concurrent performance
    RcuMultiMap<KeyType, u32> ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `const`

```

constexpr u32 map_memory_bloat_factor = 3;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `const_cast`

```
        std::multimap<KeyType, u32> temp_map;
        const_cast<RcuMultiMap<KeyType, u32> &>(in_mem_secondary_index_).GetMergedMultiMap(temp_map);

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `constexpr`

```

constexpr u32 map_memory_bloat_factor = 3;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## D

### `DateT`

```
        case LogicalType::kDate: {
            return std::make_shared<SecondaryIndexInMemT<DateT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `DateTimeT`

```
        case LogicalType::kDateTime: {
            return std::make_shared<SecondaryIndexInMemT<DateTimeT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `DecreaseMemoryUsageBase`

```
    explicit SecondaryIndexInMemT(const RowID begin_row_id) : begin_row_id_(begin_row_id) { IncreaseMemoryUsageBase(MemoryCostOfThis()); }
    ~Second...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return std::make_shared<SecondaryIndexInMemT<DoubleT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Dump`

```

    void Dump(BufferObj *buffer_obj) const override {
        BufferHandle handle = buffer_obj->Load();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `data`

```
import :infinity_exception;
import :secondary_index_data;
import :buffer_handle;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `data_ptr`

```
        BufferHandle handle = buffer_obj->Load();
        auto data_ptr = static_cast<SecondaryIndexData *>(handle.GetDataMut());

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `default`

```
import :secondary_index_in_mem;
import :default_values;
import :buffer_manager;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `default_values`

```
import :secondary_index_in_mem;
import :default_values;
import :buffer_manager;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `directly`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `else`

```
                in_mem_secondary_index_.Insert(key, offset);
            } else {
                const KeyType key = ConvertToOrderedKeyValue(*v_ptr)...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `explicit`

```
public:
    explicit SecondaryIndexInMemT(const RowID begin_row_id) : begin_row_id_(begin_row_id) { IncreaseMemoryUsageBase(MemoryCostOfThis()); }
   ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## F

### `FloatT`

```
        case LogicalType::kFloat: {
            return std::make_shared<SecondaryIndexInMemT<FloatT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `final`

```
template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## G

### `GetBeginRowID`

```
    ~SecondaryIndexInMemT() override { DecreaseMemoryUsageBase(MemoryCostOfThis() + GetRowCount() * MemoryCostOfEachRow()); }
    virtual RowID GetBeg...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetChunkIndexMetaInfo`

```

const ChunkIndexMetaInfo SecondaryIndexInMem::GetChunkIndexMetaInfo() const { return ChunkIndexMetaInfo{"", GetBeginRowID(), GetRowCount(), 0, 0}; }

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetDataMut`

```
        BufferHandle handle = buffer_obj->Load();
        auto data_ptr = static_cast<SecondaryIndexData *>(handle.GetDataMut());

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetInfo`

```

MemIndexTracerInfo SecondaryIndexInMem::GetInfo() const {
    const auto row_cnt = GetRowCount();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetMergedMultiMap`

```
        std::multimap<KeyType, u32> temp_map;
        const_cast<RcuMultiMap<KeyType, u32> &>(in_mem_secondary_index_).GetMergedMultiMap(temp_map);

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetRowCount`

```
protected:
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetRowCountNoLock`

```
protected:
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `GetVarcharInner`

```
                auto column_vector = iter.column_vector();
                std::span<const char> data = column_vector->GetVarcharInner(*v_ptr);
      ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## H

### `handle`

```
import :secondary_index_data;
import :buffer_handle;
import :logger;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `handles`

```
        u32 inserted_count = 0;
        // No lock needed - RcuMultiMap handles concurrency internally
        while (true) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `has_value`

```
            auto opt = iter.Next();
            if (!opt.has_value()) {
                break;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `IncreaseMemoryUsageBase`

```
public:
    explicit SecondaryIndexInMemT(const RowID begin_row_id) : begin_row_id_(begin_row_id) { IncreaseMemoryUsageBase(MemoryCostOfThis()); }
   ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Insert`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `InsertBlockData`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `InsertData`

```

        data_ptr->InsertData(&temp_map);
    }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `InsertInner`

```
        MemIndexInserterIter1<RawValueType> iter(block_offset, col, offset, row_count);
        const auto inserted_rows = InsertInner(iter);
        ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return std::make_shared<SecondaryIndexInMemT<IntegerT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `import`

```

import :secondary_index_in_mem;
import :default_values;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `in_mem_secondary_index_`

```
    // Replaced std::multimap + mutex with RcuMultiMap for better concurrent performance
    RcuMultiMap<KeyType, u32> in_mem_secondary_index_;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `index`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_column_iter;
import :infinity_exception;
import :secondary_index_data;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `input`

```
    }
    std::pair<u32, Bitmask> RangeQuery(const void *input) const override {
        const auto &[segment_row_count, b, e] = *static_cast<const st...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `inserted_count`

```
    u32 InsertInner(auto &iter) {
        u32 inserted_count = 0;
        // No lock needed - RcuMultiMap handles concurrency internally
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `inserted_rows`

```
        MemIndexInserterIter1<RawValueType> iter(block_offset, col, offset, row_count);
        const auto inserted_rows = InsertInner(iter);
        ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `internally`

```
        u32 inserted_count = 0;
        // No lock needed - RcuMultiMap handles concurrency internally
        while (true) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `is_same_v`

```
            const auto &[v_ptr, offset] = opt.value();
            if constexpr (std::is_same_v<RawValueType, VarcharT>) {
                auto column...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `iter`

```
import :buffer_manager;
import :block_column_iter;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `KeyType`

```
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType>;
    const RowID begin_row_id_;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `key`

```
                std::span<const char> data = column_vector->GetVarcharInner(*v_ptr);
                const KeyType key = ConvertToOrderedKeyValue(std:...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Load`

```
    void Dump(BufferObj *buffer_obj) const override {
        BufferHandle handle = buffer_obj->Load();
        auto data_ptr = static_cast<SecondaryI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `LogicalType`

```
    switch (column_def->type()->type()) {
        case LogicalType::kTinyInt: {
            return std::make_shared<SecondaryIndexInMemT<TinyIntT>>(be...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `lock`

```
import :buffer_manager;
import :block_column_iter;
import :infinity_exception;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `logger`

```
import :buffer_handle;
import :logger;
import :base_memindex;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## M

### `MemIndexInserterIter1`

```
    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexIn...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `MemIndexTracerInfo`

```

MemIndexTracerInfo SecondaryIndexInMem::GetInfo() const {
    const auto row_cnt = GetRowCount();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `MemoryCostOfEachRow`

```
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return map_memory...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `MemoryCostOfThis`

```
    u32 MemoryCostOfEachRow() const override { return map_memory_bloat_factor * (sizeof(KeyType) + sizeof(u32)); }
    u32 MemoryCostOfThis() const ov...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `make_shared`

```
        case LogicalType::kTinyInt: {
            return std::make_shared<SecondaryIndexInMemT<TinyIntT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `map_memory_bloat_factor`

```

constexpr u32 map_memory_bloat_factor = 3;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `mem`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :column_vector;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `multimap`

```
import :buffer_obj;
import :rcu_multimap;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `mutex`

```
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for better concurrent performance
    RcuMultiMap<KeyType, u32> ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## N

### `NewSecondaryIndexInMem`

```

std::shared_ptr<SecondaryIndexInMem> SecondaryIndexInMem::NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Next`

```
        while (true) {
            auto opt = iter.Next();
            if (!opt.has_value()) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `needed`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `now`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `nullptr`

```
    const auto mem = MemoryCostOfThis() + row_cnt * MemoryCostOfEachRow();
    return MemIndexTracerInfo(nullptr, nullptr, nullptr, mem, row_cnt);
}
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `offset`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `opt`

```
        while (true) {
            auto opt = iter.Next();
            if (!opt.has_value()) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `override`

```
protected:
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## P

### `POD`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `pair`

```
    }
    std::pair<u32, Bitmask> RangeQuery(const void *input) const override {
        const auto &[segment_row_count, b, e] = *static_cast<const st...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `performance`

```
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for better concurrent performance
    RcuMultiMap<KeyType, u32> ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `private`

```

private:
    u32 InsertInner(auto &iter) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `protected`

```

protected:
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `public`

```
template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## R

### `RangeQuery`

```
    }
    std::pair<u32, Bitmask> RangeQuery(const void *input) const override {
        const auto &[segment_row_count, b, e] = *static_cast<const st...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `RangeQueryInner`

```
        const auto &[segment_row_count, b, e] = *static_cast<const std::tuple<u32, KeyType, KeyType> *>(input);
        return RangeQueryInner(segment...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `RawValueType`

```

template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `RcuMultiMap`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Replaced`

```
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for better concurrent performance
    RcuMultiMap<KeyType, u32> ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `RowID`

```
    using KeyType = ConvertToOrderedType<RawValueType>;
    const RowID begin_row_id_;
    // Replaced std::multimap + mutex with RcuMultiMap for bett...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `RunOptimize`

```

        result_var.second.RunOptimize();
        return result_var;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `range`

```
        std::vector<u32> result;
        const u32 result_size = in_mem_secondary_index_.range(b, e, result);
        std::pair<u32, Bitmask> result_v...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `rcu_multimap`

```
import :buffer_obj;
import :rcu_multimap;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `result`

```
    std::pair<u32, Bitmask> RangeQueryInner(const u32 segment_row_count, const KeyType b, const KeyType e) const {
        std::vector<u32> result;
  ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `result_size`

```
        std::vector<u32> result;
        const u32 result_size = in_mem_secondary_index_.range(b, e, result);
        std::pair<u32, Bitmask> result_v...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `result_var`

```
        const u32 result_size = in_mem_secondary_index_.range(b, e, result);
        std::pair<u32, Bitmask> result_var(result_size, Bitmask(segment_r...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `return`

```
protected:
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `row_cnt`

```
MemIndexTracerInfo SecondaryIndexInMem::GetInfo() const {
    const auto row_cnt = GetRowCount();
    const auto mem = MemoryCostOfThis() + row_cnt * ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `row_count`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## S

### `SecondaryIndexData`

```
        BufferHandle handle = buffer_obj->Load();
        auto data_ptr = static_cast<SecondaryIndexData *>(handle.GetDataMut());

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `SecondaryIndexInMem`

```
template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `SecondaryIndexInMemT`

```
template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `SegmentOffset`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `SetAllFalse`

```
        std::pair<u32, Bitmask> result_var(result_size, Bitmask(segment_row_count));
        result_var.second.SetAllFalse();

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `SetTrue`

```
            if (offset < segment_row_count) {
                result_var.second.SetTrue(offset);
            }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return std::make_shared<SecondaryIndexInMemT<SmallIntT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `safe`

```
    u32 GetRowCount() const override {
        // RcuMultiMap is thread-safe, no lock needed
        return in_mem_secondary_index_.size();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `second`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `secondary`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `secondary_index_data`

```
import :infinity_exception;
import :secondary_index_data;
import :buffer_handle;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `secondary_index_in_mem`

```

module infinity_core:secondary_index_in_mem.impl;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `segment_row_count`

```
    std::pair<u32, Bitmask> RangeQuery(const void *input) const override {
        const auto &[segment_row_count, b, e] = *static_cast<const std::tup...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<SecondaryIndexInMem> SecondaryIndexInMem::NewSecondaryIndexInMem(const std::shared_ptr<ColumnDef> &column_def, RowID begin_row_id) {
...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `size`

```
protected:
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `sizeof`

```
    u32 GetRowCountNoLock() const override { return in_mem_secondary_index_.size(); }
    u32 MemoryCostOfEachRow() const override { return map_memory...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `span`

```
                auto column_vector = iter.column_vector();
                std::span<const char> data = column_vector->GetVarcharInner(*v_ptr);
      ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `static_cast`

```
        BufferHandle handle = buffer_obj->Load();
        auto data_ptr = static_cast<SecondaryIndexData *>(handle.GetDataMut());

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `string_view`

```
                std::span<const char> data = column_vector->GetVarcharInner(*v_ptr);
                const KeyType key = ConvertToOrderedKeyValue(std:...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `switch`

```
    }
    switch (column_def->type()->type()) {
        case LogicalType::kTinyInt: {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## T

### `TimeT`

```
        case LogicalType::kTime: {
            return std::make_shared<SecondaryIndexInMemT<TimeT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `TimestampT`

```
        case LogicalType::kTimestamp: {
            return std::make_shared<SecondaryIndexInMemT<TimestampT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return std::make_shared<SecondaryIndexInMemT<TinyIntT>>(begin_row_id);
        }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `temp_map`

```

        std::multimap<KeyType, u32> temp_map;
        const_cast<RcuMultiMap<KeyType, u32> &>(in_mem_secondary_index_).GetMergedMultiMap(temp_map);
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `template`

```

template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `thread`

```
    u32 GetRowCount() const override {
        // RcuMultiMap is thread-safe, no lock needed
        return in_mem_secondary_index_.size();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `true`

```
        // No lock needed - RcuMultiMap handles concurrency internally
        while (true) {
            auto opt = iter.Next();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `tuple`

```
    std::pair<u32, Bitmask> RangeQuery(const void *input) const override {
        const auto &[segment_row_count, b, e] = *static_cast<const std::tup...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `typename`

```

template <typename RawValueType>
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!column_def->type()->CanBuildSecondaryIndex()) {
        UnrecoverableError("Column type can't build secondary index");
    }
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `u32`

```

constexpr u32 map_memory_bloat_factor = 3;

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `using`

```
class SecondaryIndexInMemT final : public SecondaryIndexInMem {
    using KeyType = ConvertToOrderedType<RawValueType>;
    const RowID begin_row_id_;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## V

### `VarcharT`

```
            const auto &[v_ptr, offset] = opt.value();
            if constexpr (std::is_same_v<RawValueType, VarcharT>) {
                auto column...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `v_ptr`

```
            }
            const auto &[v_ptr, offset] = opt.value();
            if constexpr (std::is_same_v<RawValueType, VarcharT>) {
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `value`

```
import :secondary_index_in_mem;
import :default_values;
import :buffer_manager;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `vector`

```
import :memindex_tracer;
import :column_vector;
import :buffer_obj;
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `virtual`

```
    ~SecondaryIndexInMemT() override { DecreaseMemoryUsageBase(MemoryCostOfThis() + GetRowCount() * MemoryCostOfEachRow()); }
    virtual RowID GetBeg...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `void`

```

    void InsertBlockData(SegmentOffset block_offset, const ColumnVector &col, BlockOffset offset, BlockOffset row_count) override {
        MemIndexI...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `while`

```
        // No lock needed - RcuMultiMap handles concurrency internally
        while (true) {
            auto opt = iter.Next();
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `works`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `wrapper`

```

// No wrapper needed anymore - RcuMultiMap now works with POD types directly

```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](secondary_index_in_mem_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
