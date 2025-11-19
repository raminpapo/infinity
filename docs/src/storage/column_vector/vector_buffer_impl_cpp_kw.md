# Keywords Index: vector_buffer_impl.cpp

**Source:** `src/storage/column_vector/vector_buffer_impl.cpp`
**Total Keywords:** 272

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Append`

```
            const auto heap_len = ReadBufAdv<i32>(ptr);
            [[maybe_unused]] size_t offset = this->AppendVarchar(ptr, heap_len);
            p...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `AppendArrayRaw`

```

size_t VectorBuffer::AppendArrayRaw(const char *raw_data, size_t size) const { return var_buffer_mgr_->Append(raw_data, size); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `AppendMultiVectorRaw`

```

size_t VectorBuffer::AppendMultiVectorRaw(const char *raw_data, size_t size) { return var_buffer_mgr_->Append(raw_data, size); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `AppendSparseRaw`

```

size_t VectorBuffer::AppendSparseRaw(const char *raw_data, const char *raw_idx, size_t nnz, const SparseInfo *sparse_info) {
    size_t indice_size =...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `AppendTensorArrayMeta`

```

size_t VectorBuffer::AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const {
    size_t tensor_meta_size = tensor_metas.size() * sizeof(...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `AppendTensorRaw`

```

size_t VectorBuffer::AppendTensorRaw(const char *raw_data, size_t size) { return var_buffer_mgr_->Append(raw_data, size); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `AppendVarchar`

```
            const auto heap_len = ReadBufAdv<i32>(ptr);
            [[maybe_unused]] size_t offset = this->AppendVarchar(ptr, heap_len);
            p...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Attempt`

```
    if (data_size_ < size) {
        UnrecoverableError("Attempt to copy an amount of data that cannot currently be accommodated");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `accommodated`

```
    if (data_size_ < size) {
        UnrecoverableError("Attempt to copy an amount of data that cannot currently be accommodated");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `aligned`

```
        if (start_offset == 0) {
            // Copy by byte when the start index is aligned.
            std::memcpy(dst_ptr_u8 + dest_start_idx / 8,...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `already`

```
    if (initialized_) {
        UnrecoverableError("std::vector buffer is already initialized.");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `amount`

```
    if (data_size_ < size) {
        UnrecoverableError("Attempt to copy an amount of data that cannot currently be accommodated");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `array_num`

```

const char *VectorBuffer::GetTensorArrayMeta(size_t offset, size_t array_num) const {
    size_t bytes = array_num * sizeof(TensorT);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `auto`

```
    size_t last_byte_cnt = lhs_cnt % 8;
    auto lhs_data = reinterpret_cast<const u8 *>(lhs->GetData());
    auto rhs_data = reinterpret_cast<const u...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Buffer`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `BufferObj`

```
std::shared_ptr<VectorBuffer>
VectorBuffer::Make(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, size_t data_type_size, size_t capacity, VectorB...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `bit_idx`

```
    size_t byte_idx = idx / 8;
    size_t bit_idx = idx % 8;
    return (src_ptr_u8[byte_idx] & (u8(1) << bit_idx)) != 0;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `bits`

```
            std::memcpy(dst_ptr_u8 + dest_start_idx / 8, src_ptr_u8 + source_start_idx / 8, count / 8);
            // Copy the last bits.
           ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `bool`

```

bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `break`

```
            buffer_ptr->InitializeCompactBit(capacity);
            break;
        }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:vector_buffer.impl;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_manager;
import :buffer_handle;
import :infinity_exception;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer_manager`

```
import :buffer_obj;
import :buffer_manager;
import :buffer_handle;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer_obj`

```
import :vector_buffer;
import :buffer_obj;
import :buffer_manager;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer_ptr`

```
std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_p...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer_type`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `buffer_type_`

```
    std::shared_ptr<VectorBuffer> buffer_ptr = std::make_shared<VectorBuffer>();
    buffer_ptr->buffer_type_ = buffer_type;
    switch (buffer_type) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `by`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `byte`

```
bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
    size_t bit_idx = idx % 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `byte_count`

```
        }
        size_t byte_count = count / 8;
        size_t dst_byte_start_idx = dest_start_idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `byte_idx`

```
bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
    size_t bit_idx = idx % 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `bytes`

```
        for (size_t i = 0; i < byte_count; ++i) {
            // dst should get 2 parts from 2 different src bytes.
            u8 src_1 = src_ptr_u8[...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Cannot`

```
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `CompactBitIsSame`

```

bool VectorBuffer::CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs,
                                    size_t lhs_cnt,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `CopyCompactBits`

```
// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t sou...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `cannot`

```
    if (data_size_ < size) {
        UnrecoverableError("Attempt to copy an amount of data that cannot currently be accommodated");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `capacity`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `capacity_`

```
    data_size_ = data_size;
    capacity_ = capacity;
}
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `case`

```
    switch (buffer_type) {
        case VectorBufferType::kCompactBit: {
            buffer_ptr->InitializeCompactBit(capacity);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `catalog`

```
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `char`

```
    if (data_size > 0) {
        ptr_ = std::make_unique_for_overwrite<char[]>(data_size);
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `convert`

```
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `count`

```
// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t sou...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `currently`

```
    if (data_size_ < size) {
        UnrecoverableError("Attempt to copy an amount of data that cannot currently be accommodated");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## D

### `DataSize`

```
    size_t indice_size = sparse_info->IndiceSize(nnz);
    size_t data_size = sparse_info->DataSize(nnz);
    const char *raw_indice_ptr = var_buffer_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `DataType`

```

size_t VectorBuffer::TotalSize(const DataType *data_type) const {
    size_t size = 0;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `data`

```
import sparse_info;
import data_type;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `data_`

```
import sparse_info;
import data_type;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `data_size`

```
    }
    size_t data_size = (capacity + 7) / 8;
    if (data_size > 0) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `data_size_`

```
    initialized_ = true;
    data_size_ = data_size;
    capacity_ = capacity;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `data_type`

```
import sparse_info;
import data_type;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `data_type_size`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `default`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `dest_start_idx`

```
// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t sou...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `different`

```
        for (size_t i = 0; i < byte_count; ++i) {
            // dst should get 2 parts from 2 different src bytes.
            u8 src_1 = src_ptr_u8[...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `dst`

```

void VectorBuffer::RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `dst_1`

```
            u8 src_1 = src_ptr_u8[source_start_idx / 8];
            u8 &dst_1 = dst_ptr_u8[dest_start_idx / 8];
            if (count <= start_todo) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `dst_byte_start_idx`

```
        size_t byte_count = count / 8;
        size_t dst_byte_start_idx = dest_start_idx / 8;
        size_t source_byte_start_idx = source_start_idx...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `dst_ptr_u8`

```

void VectorBuffer::RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `else`

```
        dst_ptr_u8[byte_idx] |= (u8(1) << bit_idx);
    } else {
        dst_ptr_u8[byte_idx] &= ~(u8(1) << bit_idx);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `equal`

```
    if (buffer_obj->GetBufferSize() != data_size) {
        UnrecoverableError("Buffer object size is not equal to data size.");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `extra`

```
        size_t start_todo = 8 - start_offset;
        size_t extra;
        if (start_offset == 0) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `extra_mask`

```
            u8 &dst = dst_ptr_u8[(dest_start_idx + count) / 8];
            u8 extra_mask = ~(u8(0xff) << extra);
            dst = (dst & (~extra_mas...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## F

### `Failed`

```
            if (const auto write_n = var_buffer_mgr_->Write(ptr); write_n != heap_len) {
                UnrecoverableError("Failed to write var buffe...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `false`

```
    if (lhs_cnt != rhs_cnt) {
        return false;
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `file_offset`

```
    size_t data_size = sparse_info->DataSize(nnz);
    size_t file_offset = var_buffer_mgr_->Append(raw_idx, indice_size);
    if (raw_data != nullptr...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `from`

```
        for (size_t i = 0; i < byte_count; ++i) {
            // dst should get 2 parts from 2 different src bytes.
            u8 src_1 = src_ptr_u8[...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `full_byte_cnt`

```
    }
    size_t full_byte_cnt = lhs_cnt / 8;
    size_t last_byte_cnt = lhs_cnt % 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `function`

```

// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t so...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## G

### `Get`

```
    }
    if (buffer_obj->GetBufferSize() != data_size) {
        UnrecoverableError("Buffer object size is not equal to data size.");
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetArrayRaw`

```

const char *VectorBuffer::GetArrayRaw(size_t offset, size_t size) const { return var_buffer_mgr_->Get(offset, size); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetBufferSize`

```
    }
    if (buffer_obj->GetBufferSize() != data_size) {
        UnrecoverableError("Buffer object size is not equal to data size.");
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetCompactBit`

```

bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetData`

```
    // std::memcpy(data_.get(), input, size);
    std::memcpy(GetDataMut(), input, size);
}
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetDataMut`

```
    // std::memcpy(data_.get(), input, size);
    std::memcpy(GetDataMut(), input, size);
}
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetMultiVectorRaw`

```

const char *VectorBuffer::GetMultiVectorRaw(size_t offset, size_t size) const { return var_buffer_mgr_->Get(offset, size); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetSparseRaw`

```

std::pair<const char *, const char *> VectorBuffer::GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const {
    if (nnz == 0) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetTensorArrayMeta`

```

const char *VectorBuffer::GetTensorArrayMeta(size_t offset, size_t array_num) const {
    size_t bytes = array_num * sizeof(TensorT);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetTensorRaw`

```

const char *VectorBuffer::GetTensorRaw(size_t offset, size_t size) const { return var_buffer_mgr_->Get(offset, size); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `GetVarchar`

```

const char *VectorBuffer::GetVarchar(size_t offset, size_t len) const { return var_buffer_mgr_->Get(offset, len); }

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `get`

```

    void *src_ptr = std::get<std::unique_ptr<char[]>>(ptr_).release();
    buffer_obj->SetData(src_ptr);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## H

### `head`

```
        if (size_t start_offset = dest_start_idx % 8; start_offset != 0) {
            // head part
            size_t start_todo = std::min(count, 8 ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `heap`

```
        if (var_buffer_mgr_.get() != nullptr) {
            UnrecoverableError("std::vector heap should be null.");
        }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `heap_len`

```
        case LogicalType::kTensorArray: {
            const auto heap_len = var_buffer_mgr_->TotalSize();
            WriteBufAdv<i32>(ptr, heap_len);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `holds_alternative`

```
void VectorBuffer::SetToCatalog(BufferObj *buffer_obj, BufferObj *outline_buffer_obj) {
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_)...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Index`

```
    if (idx >= capacity_) {
        UnrecoverableError("Index out of range.");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `IndiceSize`

```
    }
    size_t indice_size = sparse_info->IndiceSize(nnz);
    size_t data_size = sparse_info->DataSize(nnz);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Initialize`

```
        case VectorBufferType::kCompactBit: {
            buffer_ptr->InitializeCompactBit(capacity);
            break;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `InitializeCompactBit`

```
        case VectorBufferType::kCompactBit: {
            buffer_ptr->InitializeCompactBit(capacity);
            break;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `i32`

```
        case LogicalType::kTensorArray: {
            size += sizeof(i32) + var_buffer_mgr_->TotalSize();
            break;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `idx`

```

bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `import`

```

import :vector_buffer;
import :buffer_obj;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `index`

```
        if (start_offset == 0) {
            // Copy by byte when the start index is aligned.
            std::memcpy(dst_ptr_u8 + dest_start_idx / 8,...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `indice_size`

```
    }
    size_t indice_size = sparse_info->IndiceSize(nnz);
    size_t data_size = sparse_info->DataSize(nnz);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:vector_buffer.impl;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:vector_buffer.impl;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `infinity_exception`

```
import :buffer_handle;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `initialized`

```
void VectorBuffer::InitializeCompactBit(size_t capacity) {
    if (initialized_) {
        UnrecoverableError("std::vector buffer is already initializ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `initialized_`

```
void VectorBuffer::InitializeCompactBit(size_t capacity) {
    if (initialized_) {
        UnrecoverableError("std::vector buffer is already initializ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `input`

```

void VectorBuffer::Copy(char *input, size_t size) {
    if (data_size_ < size) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `internal_types`

```
import serialize;
import internal_types;
import logical_type;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Load`

```
    }
    ptr_ = buffer_obj->Load();
    initialized_ = true;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `LogicalType`

```
    switch (data_type->type()) {
        case LogicalType::kArray:
        case LogicalType::kVarchar:
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `las_byte_cnt`

```
    if (last_byte_cnt > 0) {
        // las_byte_cnt is in [1, 7]
        u8 mask = (1 << last_byte_cnt) - 1;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `last`

```
    size_t full_byte_cnt = lhs_cnt / 8;
    size_t last_byte_cnt = lhs_cnt % 8;
    auto lhs_data = reinterpret_cast<const u8 *>(lhs->GetData());
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `last_byte_cnt`

```
    size_t full_byte_cnt = lhs_cnt / 8;
    size_t last_byte_cnt = lhs_cnt % 8;
    auto lhs_data = reinterpret_cast<const u8 *>(lhs->GetData());
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `len`

```
        case LogicalType::kTensorArray: {
            const auto heap_len = var_buffer_mgr_->TotalSize();
            WriteBufAdv<i32>(ptr, heap_len);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `lhs`

```

bool VectorBuffer::CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs,
                                    size_t lhs_cnt,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `lhs_cnt`

```
bool VectorBuffer::CompactBitIsSame(const std::shared_ptr<VectorBuffer> &lhs,
                                    size_t lhs_cnt,
                    ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `lhs_data`

```
    size_t last_byte_cnt = lhs_cnt % 8;
    auto lhs_data = reinterpret_cast<const u8 *>(lhs->GetData());
    auto rhs_data = reinterpret_cast<const u...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import sparse_info;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_p...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `make_unique`

```
    if (data_size > 0) {
        ptr_ = std::make_unique_for_overwrite<char[]>(data_size);
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
    if (data_size > 0) {
        ptr_ = std::make_unique_for_overwrite<char[]>(data_size);
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `mask`

```
        // las_byte_cnt is in [1, 7]
        u8 mask = (1 << last_byte_cnt) - 1;
        if ((lhs_data[full_byte_cnt] & mask) != (rhs_data[full_byte_c...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `mask_1`

```
        size_t source_bit_start_idx = source_start_idx % 8;
        u8 mask_1 = u8(0xff) << source_bit_start_idx;
        u8 mask_2 = ~mask_1;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `mask_2`

```
        u8 mask_1 = u8(0xff) << source_bit_start_idx;
        u8 mask_2 = ~mask_1;
        for (size_t i = 0; i < byte_count; ++i) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `maybe_unused`

```
            const auto heap_len = ReadBufAdv<i32>(ptr);
            [[maybe_unused]] size_t offset = this->AppendVarchar(ptr, heap_len);
            p...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `memcpy`

```
    }
    // std::memcpy(data_.get(), input, size);
    std::memcpy(GetDataMut(), input, size);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `min`

```
            // head part
            size_t start_todo = std::min(count, 8 - start_offset);
            for (size_t i = 0; i < start_todo; ++i) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `module`

```

module infinity_core:vector_buffer.impl;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `new`

```
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `nnz`

```

std::pair<const char *, const char *> VectorBuffer::GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const {
    if (nnz == 0) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `null`

```
    size_t data_size = (capacity + 7) / 8;
    if (buffer_obj == nullptr) {
        UnrecoverableError("Buffer object is nullptr.");
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `nullptr`

```
    size_t data_size = (capacity + 7) / 8;
    if (buffer_obj == nullptr) {
        UnrecoverableError("Buffer object is nullptr.");
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## O

### `object`

```
    if (buffer_obj == nullptr) {
        UnrecoverableError("Buffer object is nullptr.");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `offset`

```
    if ((source_start_idx % 8) == (dest_start_idx % 8)) {
        size_t start_offset = source_start_idx % 8;
        size_t start_todo = 8 - start_of...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `out`

```
std::shared_ptr<VectorBuffer>
VectorBuffer::Make(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, size_t data_type_size, size_t capacity, VectorB...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `outline_buffer_obj`

```
std::shared_ptr<VectorBuffer>
VectorBuffer::Make(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, size_t data_type_size, size_t capacity, VectorB...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## P

### `pair`

```

std::pair<const char *, const char *> VectorBuffer::GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const {
    if (nnz == 0) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `part`

```

import third_party;
import serialize;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `parts`

```
        for (size_t i = 0; i < byte_count; ++i) {
            // dst should get 2 parts from 2 different src bytes.
            u8 src_1 = src_ptr_u8[...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `ptr`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `ptr_`

```
    if (data_size > 0) {
        ptr_ = std::make_unique_for_overwrite<char[]>(data_size);
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## R

### `RawPointerGetCompactBit`

```

bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `RawPointerSetCompactBit`

```

void VectorBuffer::RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `ReadAdv`

```

void VectorBuffer::ReadAdv(const char *&ptr, const DataType *data_type) {
    switch (data_type->type()) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `ReadBufAdv`

```
        case LogicalType::kTensorArray: {
            const auto heap_len = ReadBufAdv<i32>(ptr);
            [[maybe_unused]] size_t offset = this->A...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `ResetToInit`

```

void VectorBuffer::ResetToInit(VectorBufferType type) {
    if (type == VectorBufferType::kVarBuffer) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `range`

```
    if (idx >= capacity_) {
        UnrecoverableError("Index out of range.");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `raw_data`

```
    const char *raw_indice_ptr = var_buffer_mgr_->Get(offset, indice_size);
    const char *raw_data_ptr = nullptr;
    if (data_size > 0) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `raw_data_ptr`

```
    const char *raw_indice_ptr = var_buffer_mgr_->Get(offset, indice_size);
    const char *raw_data_ptr = nullptr;
    if (data_size > 0) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `raw_idx`

```

size_t VectorBuffer::AppendSparseRaw(const char *raw_data, const char *raw_idx, size_t nnz, const SparseInfo *sparse_info) {
    size_t indice_size =...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `raw_indice_ptr`

```
    size_t data_size = sparse_info->DataSize(nnz);
    const char *raw_indice_ptr = var_buffer_mgr_->Get(offset, indice_size);
    const char *raw_dat...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `reinterpret_cast`

```
    }
    return VectorBuffer::RawPointerGetCompactBit(reinterpret_cast<const u8 *>(GetData()), idx);
}
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `release`

```

    void *src_ptr = std::get<std::unique_ptr<char[]>>(ptr_).release();
    buffer_obj->SetData(src_ptr);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `return`

```
    }
    return buffer_ptr;
}
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `rhs`

```
                                    size_t lhs_cnt,
                                    const std::shared_ptr<VectorBuffer> &rhs,
                    ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `rhs_cnt`

```
                                    const std::shared_ptr<VectorBuffer> &rhs,
                                    size_t rhs_cnt) {
    if (lhs_cnt !=...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `rhs_data`

```
    auto lhs_data = reinterpret_cast<const u8 *>(lhs->GetData());
    auto rhs_data = reinterpret_cast<const u8 *>(rhs->GetData());
    for (size_t id...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `SetCompactBit`

```

void VectorBuffer::RawPointerSetCompactBit(u8 *dst_ptr_u8, size_t idx, bool val) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `SetData`

```
    void *src_ptr = std::get<std::unique_ptr<char[]>>(ptr_).release();
    buffer_obj->SetData(src_ptr);

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `SetToCatalog`

```

void VectorBuffer::SetToCatalog(BufferObj *buffer_obj, BufferObj *outline_buffer_obj) {
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `SparseInfo`

```

std::pair<const char *, const char *> VectorBuffer::GetSparseRaw(size_t offset, size_t nnz, const SparseInfo *sparse_info) const {
    if (nnz == 0) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `serialize`

```
import third_party;
import serialize;
import internal_types;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `should`

```
        if (var_buffer_mgr_.get() != nullptr) {
            UnrecoverableError("std::vector heap should be null.");
        }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `size`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `size_t`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `sizeof`

```
        case LogicalType::kTensorArray: {
            size += sizeof(i32) + var_buffer_mgr_->TotalSize();
            break;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `source_bit_start_idx`

```
        size_t source_byte_start_idx = source_start_idx / 8;
        size_t source_bit_start_idx = source_start_idx % 8;
        u8 mask_1 = u8(0xff) ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `source_byte_start_idx`

```
        size_t dst_byte_start_idx = dest_start_idx / 8;
        size_t source_byte_start_idx = source_start_idx / 8;
        size_t source_bit_start_i...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `source_mask`

```
            if (count <= start_todo) {
                u8 source_mask = (u8(0xff) << start_offset) & (~(u8(0xff) << (start_offset + count)));
        ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `source_start_idx`

```
// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t sou...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `span`

```

size_t VectorBuffer::AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const {
    size_t tensor_meta_size = tensor_metas.size() * sizeof(...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `sparse_info`

```
import logical_type;
import sparse_info;
import data_type;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `src`

```

    void *src_ptr = std::get<std::unique_ptr<char[]>>(ptr_).release();
    buffer_obj->SetData(src_ptr);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `src_1`

```
        } else {
            u8 src_1 = src_ptr_u8[source_start_idx / 8];
            u8 &dst_1 = dst_ptr_u8[dest_start_idx / 8];
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `src_2`

```
            u8 src_1 = src_ptr_u8[source_byte_start_idx + i];
            u8 src_2 = src_ptr_u8[source_byte_start_idx + i + 1];
            dst_ptr_u8...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `src_ptr`

```

    void *src_ptr = std::get<std::unique_ptr<char[]>>(ptr_).release();
    buffer_obj->SetData(src_ptr);
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `src_ptr_u8`

```

bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `start`

```
// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t sou...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `start_offset`

```
    if ((source_start_idx % 8) == (dest_start_idx % 8)) {
        size_t start_offset = source_start_idx % 8;
        size_t start_todo = 8 - start_of...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `start_todo`

```
        size_t start_offset = source_start_idx % 8;
        size_t start_todo = 8 - start_offset;
        size_t extra;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `switch`

```
    buffer_ptr->buffer_type_ = buffer_type;
    switch (buffer_type) {
        case VectorBufferType::kCompactBit: {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t so...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `TensorT`

```
const char *VectorBuffer::GetTensorArrayMeta(size_t offset, size_t array_num) const {
    size_t bytes = array_num * sizeof(TensorT);
    return var_b...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `TotalSize`

```

size_t VectorBuffer::TotalSize(const DataType *data_type) const {
    size_t size = 0;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tail`

```
        }
        // tail part
        if (size_t tail_count = count % 8; tail_count) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tail_count`

```
        // tail part
        if (size_t tail_count = count % 8; tail_count) {
            u8 src_1 = src_ptr_u8[source_byte_start_idx + byte_count];
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tail_full`

```
            u8 src_2 = src_ptr_u8[source_byte_start_idx + byte_count + 1];
            u8 tail_full = (src_1 & mask_1) | (src_2 & mask_2);
           ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tail_keep`

```
            u8 tail_full = (src_1 & mask_1) | (src_2 & mask_2);
            u8 tail_keep = u8(0xff) << tail_count;
            u8 tail_set = ~tail_kee...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tail_set`

```
            u8 tail_keep = u8(0xff) << tail_count;
            u8 tail_set = ~tail_keep;
            u8 &dst = dst_ptr_u8[dst_byte_start_idx + byte_co...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tensor_meta_size`

```
size_t VectorBuffer::AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const {
    size_t tensor_meta_size = tensor_metas.size() * sizeof(T...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `tensor_metas`

```

size_t VectorBuffer::AppendTensorArrayMeta(std::span<const TensorT> tensor_metas) const {
    size_t tensor_meta_size = tensor_metas.size() * sizeof(...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `that`

```
    if (data_size_ < size) {
        UnrecoverableError("Attempt to copy an amount of data that cannot currently be accommodated");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `third_party`

```

import third_party;
import serialize;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `true`

```
    }
    initialized_ = true;
    data_size_ = data_size;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `type`

```
import serialize;
import internal_types;
import logical_type;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `type_size`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (initialized_) {
        UnrecoverableError("std::vector buffer is already initialized.");
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `u8`

```

bool VectorBuffer::RawPointerGetCompactBit(const u8 *src_ptr_u8, size_t idx) {
    size_t byte_idx = idx / 8;
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `unique_ptr`

```
void VectorBuffer::SetToCatalog(BufferObj *buffer_obj, BufferObj *outline_buffer_obj) {
    if (!std::holds_alternative<std::unique_ptr<char[]>>(ptr_)...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `unittests`

```

// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t so...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## V

### `VarBufferManager`

```
    if (buffer_type_ == VectorBufferType::kVarBuffer) {
        var_buffer_mgr_ = std::make_unique<VarBufferManager>();
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `VectorBuffer`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `VectorBufferType`

```

std::shared_ptr<VectorBuffer> VectorBuffer::Make(const size_t data_type_size, const size_t capacity, VectorBufferType buffer_type) {
    std::shared_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Verify`

```

// TODO: Verify this function by unittests.
void VectorBuffer::CopyCompactBits(u8 *dst_ptr_u8, const u8 *src_ptr_u8, size_t dest_start_idx, size_t so...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `val`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `var`

```
    if (buffer_type_ == VectorBufferType::kVarBuffer) {
        var_buffer_mgr_ = std::make_unique<VarBufferManager>();
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `var_buffer_mgr_`

```
    if (buffer_type_ == VectorBufferType::kVarBuffer) {
        var_buffer_mgr_ = std::make_unique<VarBufferManager>();
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `vector`

```

module infinity_core:vector_buffer.impl;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `vector_buffer`

```

module infinity_core:vector_buffer.impl;

```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `void`

```

void VectorBuffer::InitializeCompactBit(size_t capacity) {
    if (initialized_) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `Write`

```

void VectorBuffer::WriteAdv(char *&ptr, const DataType *data_type) const {
    switch (data_type->type()) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `WriteAdv`

```

void VectorBuffer::WriteAdv(char *&ptr, const DataType *data_type) const {
    switch (data_type->type()) {
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `WriteBufAdv`

```
            const auto heap_len = var_buffer_mgr_->TotalSize();
            WriteBufAdv<i32>(ptr, heap_len);
            if (const auto write_n = var_...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `when`

```
        if (start_offset == 0) {
            // Copy by byte when the start index is aligned.
            std::memcpy(dst_ptr_u8 + dest_start_idx / 8,...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `write`

```
    if (data_size > 0) {
        ptr_ = std::make_unique_for_overwrite<char[]>(data_size);
    }
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `write_n`

```
            WriteBufAdv<i32>(ptr, heap_len);
            if (const auto write_n = var_buffer_mgr_->Write(ptr); write_n != heap_len) {
                ...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_buffer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
