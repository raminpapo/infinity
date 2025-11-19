# Keywords Index: vector_buffer.cppm

**Source:** `src/storage/column_vector/vector_buffer.cppm`
**Total Keywords:** 200

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Append`

```

    size_t AppendVarchar(const char *data, size_t len);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendArrayRaw`

```

    size_t AppendArrayRaw(const char *raw_data, size_t size) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendMultiVectorRaw`

```

    size_t AppendMultiVectorRaw(const char *raw_data, size_t size);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendSparse`

```

    size_t AppendSparseRaw(const char *raw_data, const char *raw_idx, size_t nnz, const SparseInfo *sparse_info);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendSparseRaw`

```

    size_t AppendSparseRaw(const char *raw_data, const char *raw_idx, size_t nnz, const SparseInfo *sparse_info);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendTensorArrayMeta`

```

    size_t AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendTensorRaw`

```

    size_t AppendTensorRaw(const char *raw_data, size_t size);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `AppendVarchar`

```

    size_t AppendVarchar(const char *data, size_t len);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `array_num`

```

    const char *GetTensorArrayMeta(size_t offset, size_t array_num) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `BufferHandle`

```
        } else {
            return static_cast<char *>(std::get<BufferHandle>(ptr_).GetDataMut());
        }
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
class BufferObj;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `BufferObj`

```
class BufferManager;
class BufferObj;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `bool`

```

    [[nodiscard]] bool GetCompactBit(size_t idx) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `buffer_handle`

```

import :buffer_handle;
import :var_buffer;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `buffer_obj`

```
    static std::shared_ptr<VectorBuffer>
    Make(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, size_t data_type_size, size_t capacity, Vector...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `buffer_type`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `buffer_type_`

```
public:
    VectorBufferType buffer_type_{VectorBufferType::kInvalid};

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `CompactBitIsSame`

```

    static bool CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs, size_t lhs_cnt, const std::shared_ptr<VectorBuffer> &rhs, size_t rhs_cnt);...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `CopyCompactBits`

```

    static void CopyCompactBits(u8 *dst, const u8 *src, size_t dst_start_id, size_t src_start_id, size_t count);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `capacity`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `capacity_`

```
    size_t data_size_{0};
    size_t capacity_{0};

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `char`

```
    kCompactBit,
    kVarBuffer, // new varchar
};
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `class`

```

class BufferManager;
class BufferObj;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `const`

```

    [[nodiscard]] const char *GetData() const {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `count`

```

    static void CopyCompactBits(u8 *dst, const u8 *src, size_t dst_start_id, size_t src_start_id, size_t count);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## D

### `DataSize`

```
    size_t indice_size = SparseInfo::IndiceSize<IdxType>(nnz);
    size_t data_size = SparseInfo::DataSize<DataType>(nnz);
    const char *raw_indice ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `DataType`

```

    size_t TotalSize(const DataType *data_type) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("VectorBuffer");
#endif
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `data`

```
import internal_types;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `data_`

```
import internal_types;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `data_size`

```

    size_t data_size_{0};
    size_t capacity_{0};
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `data_size_`

```

    size_t data_size_{0};
    size_t capacity_{0};
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `data_type_size`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `dst`

```

    static void RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `dst_ptr_u8`

```

    static void RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `dst_start_id`

```

    static void CopyCompactBits(u8 *dst, const u8 *src, size_t dst_start_id, size_t src_start_id, size_t count);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `else`

```
            return std::get<std::unique_ptr<char[]>>(ptr_).get();
        } else {
            return static_cast<char *>(std::get<BufferHandle>(ptr_)...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("VectorBuffer");
#endif
    }
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `enum`

```

export enum class VectorBufferType {
    kInvalid,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `explicit`

```
public:
    explicit VectorBuffer() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `export`

```

export module infinity_core:vector_buffer;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## F

### `false`

```
private:
    bool initialized_{false};

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `file_offset`

```
    size_t data_size = SparseInfo::DataSize<DataType>(sparse_vec.nnz_);
    size_t file_offset = var_buffer_mgr_->Append(reinterpret_cast<const char *...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## G

### `Get`

```

    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetArrayRaw`

```

    const char *GetArrayRaw(size_t offset, size_t size) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetCompactBit`

```

    [[nodiscard]] bool GetCompactBit(size_t idx) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetData`

```

    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetDataMut`

```

    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetMultiVectorRaw`

```

    const char *GetMultiVectorRaw(size_t offset, size_t size) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetSparse`

```

    std::pair<const char *, const char *> GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetSparseRaw`

```

    std::pair<const char *, const char *> GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetTensorArrayMeta`

```

    const char *GetTensorArrayMeta(size_t offset, size_t array_num) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetTensorRaw`

```

    const char *GetTensorRaw(size_t offset, size_t size) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GetVarchar`

```

    const char *GetVarchar(size_t offset, size_t len) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("VectorBuffer");
#endif
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `get`

```
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
            return std::get<std::unique_ptr<char[]>>(ptr_).get();
        } else ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `global_resource_usage`

```
import data_type;
import global_resource_usage;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## H

### `holds_alternative`

```
    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
            return std::get<std::unique_pt...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit VectorBuffer() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("VectorBuffer");
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `IdxType`

```

    template <typename DataType, typename IdxType>
    SparseVecRef<DataType, IdxType> GetSparse(size_t offset, size_t nnz) const;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("VectorBuffer");
#endif
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `IndiceSize`

```
    }
    size_t indice_size = SparseInfo::IndiceSize<IdxType>(nnz);
    size_t data_size = SparseInfo::DataSize<DataType>(nnz);
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Initialize`

```

    void Initialize(size_t type_size, size_t capacity);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `InitializeCompactBit`

```

    void InitializeCompactBit(size_t capacity);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `i32`

```
    }
    return {static_cast<i32>(nnz), reinterpret_cast<const IdxType *>(raw_indice), reinterpret_cast<const DataType *>(raw_data)};
}
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `idx`

```

    [[nodiscard]] bool GetCompactBit(size_t idx) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `ifdef`

```
    explicit VectorBuffer() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("VectorBuffer");
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `import`

```

import :buffer_handle;
import :var_buffer;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `indice_size`

```
    }
    size_t indice_size = SparseInfo::IndiceSize<IdxType>(nnz);
    size_t data_size = SparseInfo::DataSize<DataType>(nnz);
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `indices_`

```
    size_t data_size = SparseInfo::DataSize<DataType>(sparse_vec.nnz_);
    size_t file_offset = var_buffer_mgr_->Append(reinterpret_cast<const char *...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `infinity`

```

export module infinity_core:vector_buffer;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:vector_buffer;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `initialized_`

```
private:
    bool initialized_{false};

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `input`

```

    void Copy(char *input, size_t size);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import data_type;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `len`

```

    const char *GetVarchar(size_t offset, size_t len) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `lhs`

```

    static bool CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs, size_t lhs_cnt, const std::shared_ptr<VectorBuffer> &rhs, size_t rhs_cnt);...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `lhs_cnt`

```

    static bool CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs, size_t lhs_cnt, const std::shared_ptr<VectorBuffer> &rhs, size_t rhs_cnt);...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `module`

```

export module infinity_core:vector_buffer;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `new`

```
    kCompactBit,
    kVarBuffer, // new varchar
};
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `nnz`

```

    std::pair<const char *, const char *> GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `nnz_`

```
size_t VectorBuffer::AppendSparse(const SparseVecRef<DataType, IdxType> &sparse_vec) {
    size_t indice_size = SparseInfo::IndiceSize<IdxType>(sparse...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `nullptr`

```
public:
    void Reset() { var_buffer_mgr_ = nullptr; }

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `offset`

```

    const char *GetVarchar(size_t offset, size_t len) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `outline_buffer_obj`

```
    static std::shared_ptr<VectorBuffer>
    Make(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, size_t data_type_size, size_t capacity, Vector...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## P

### `pair`

```

    std::pair<const char *, const char *> GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `private`

```

private:
    bool initialized_{false};
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `ptr`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `ptr_`

```
    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
            return std::get<std::unique_pt...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `public`

```
export class VectorBuffer {
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## R

### `RawPointerGetCompactBit`

```

    [[nodiscard]] static bool RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `RawPointerSetCompactBit`

```

    static void RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `ReadAdv`

```

    void ReadAdv(const char *&ptr, const DataType *data_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Reset`

```

    void ResetToInit(VectorBufferType type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `ResetToInit`

```

    void ResetToInit(VectorBufferType type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `raw_data`

```

    size_t AppendSparseRaw(const char *raw_data, const char *raw_idx, size_t nnz, const SparseInfo *sparse_info);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `raw_idx`

```

    size_t AppendSparseRaw(const char *raw_data, const char *raw_idx, size_t nnz, const SparseInfo *sparse_info);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `raw_indice`

```
    size_t data_size = SparseInfo::DataSize<DataType>(nnz);
    const char *raw_indice = var_buffer_mgr_->Get(offset, indice_size);
    const char *ra...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `reinterpret_cast`

```
    }
    return {static_cast<i32>(nnz), reinterpret_cast<const IdxType *>(raw_indice), reinterpret_cast<const DataType *>(raw_data)};
}
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `return`

```
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
            return std::get<std::unique_ptr<char[]>>(ptr_).get();
        } else ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `rhs`

```

    static bool CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs, size_t lhs_cnt, const std::shared_ptr<VectorBuffer> &rhs, size_t rhs_cnt);...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `rhs_cnt`

```

    static bool CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs, size_t lhs_cnt, const std::shared_ptr<VectorBuffer> &rhs, size_t rhs_cnt);...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `SetCompactBit`

```

    void SetCompactBit(size_t idx, bool val);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `SetToCatalog`

```

    void SetToCatalog(BufferObj *buffer_obj, BufferObj *outline_buffer_obj);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `SparseInfo`

```

    std::pair<const char *, const char *> GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `SparseVecRef`

```
    template <typename DataType, typename IdxType>
    SparseVecRef<DataType, IdxType> GetSparse(size_t offset, size_t nnz) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `size`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `size_t`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `span`

```

    size_t AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `sparse_info`

```

import sparse_info;
import internal_types;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `sparse_util`

```
import :var_buffer;
import :sparse_util;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `sparse_vec`

```
    template <typename DataType, typename IdxType>
    size_t AppendSparse(const SparseVecRef<DataType, IdxType> &sparse_vec);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `src`

```

    [[nodiscard]] static bool RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `src_ptr_u8`

```

    [[nodiscard]] static bool RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `src_start_id`

```

    static void CopyCompactBits(u8 *dst, const u8 *src, size_t dst_start_id, size_t src_start_id, size_t count);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `static`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `static_cast`

```
        } else {
            return static_cast<char *>(std::get<BufferHandle>(ptr_).GetDataMut());
        }
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `std`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## T

### `TensorT`

```

    size_t AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `TotalSize`

```

    size_t TotalSize(const DataType *data_type) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `template`

```

    template <typename DataType, typename IdxType>
    SparseVecRef<DataType, IdxType> GetSparse(size_t offset, size_t nnz) const;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `tensor_metas`

```

    size_t AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `type`

```
import sparse_info;
import internal_types;
import data_type;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `type_size`

```
public:
    static std::shared_ptr<VectorBuffer> Make(size_t data_type_size, size_t capacity, VectorBufferType buffer_type);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `typename`

```

    template <typename DataType, typename IdxType>
    SparseVecRef<DataType, IdxType> GetSparse(size_t offset, size_t nnz) const;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `u8`

```

    [[nodiscard]] static bool RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `unique_ptr`

```
    [[nodiscard]] char *GetDataMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
            return std::get<std::unique_pt...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## V

### `VarBufferManager`

```

    VarBufferManager *var_buffer_mgr() const { return var_buffer_mgr_.get(); }

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `VectorBuffer`

```

export enum class VectorBufferType {
    kInvalid,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `VectorBufferType`

```

export enum class VectorBufferType {
    kInvalid,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `val`

```
export enum class VectorBufferType {
    kInvalid,
    kStandard,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `var_buffer`

```
import :buffer_handle;
import :var_buffer;
import :sparse_util;
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `var_buffer_mgr`

```
public:
    void Reset() { var_buffer_mgr_ = nullptr; }

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `var_buffer_mgr_`

```
public:
    void Reset() { var_buffer_mgr_ = nullptr; }

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `varchar`

```
    kCompactBit,
    kVarBuffer, // new varchar
};
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `variant`

```

    std::variant<std::unique_ptr<char[]>, BufferHandle> ptr_;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `vector_buffer`

```

export module infinity_core:vector_buffer;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `void`

```

    void Initialize(size_t type_size, size_t capacity);

```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&ptr, const DataType *data_type) const;

```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_buffer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
