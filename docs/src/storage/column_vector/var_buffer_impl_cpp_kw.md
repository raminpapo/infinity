# Keywords Index: var_buffer_impl.cpp

**Source:** `src/storage/column_vector/var_buffer_impl.cpp`
**Total Keywords:** 164

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `AddBufferSize`

```
    if (buffer_obj_ != nullptr) {
        free_success = buffer_obj_->AddBufferSize(size);
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Append`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `append`

```
    if (std::holds_alternative<const char *>(buffers_)) {
        UnrecoverableError("Cannot append to a const buffer");
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `auto`

```
    }
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `BufferObj`

```

VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `BufferType`

```
VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_o...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `back`

```
    std::unique_lock lock(mtx_);
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `begin`

```
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_size_prefix_sum_.begin(), buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `bool`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:var_buffer.impl;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer_handle_`

```
VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_o...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_exception;
import :buffer_manager;
import :var_file_worker;
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer_obj_`

```
    bool free_success = true;
    if (buffer_obj_ != nullptr) {
        free_success = buffer_obj_->AddBufferSize(size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer_size`

```
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
    buffer_size_prefix_sum_.push_back(offset + size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer_size_prefix_sum_`

```
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
    buffer_size_prefix_sum_.push_back(offset + size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffer_size_prefix_sum_size`

```
    if (row_cnt >= buffer_size_prefix_sum_.size()) {
        LOG_ERROR("row_cnt >= buffer_size_prefix_sum_size");
        return buffer_size_prefix_su...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffers`

```
size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_)) ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `buffers_`

```
size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_)) ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Cannot`

```
    if (std::holds_alternative<const char *>(buffers_)) {
        UnrecoverableError("Cannot append to a const buffer");
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `case`

```
    switch (type_) {
        case BufferType::kBuffer: {
            if (mem_buffer_.get() == nullptr) {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `catalog`

```
    if (type_ != BufferType::kBuffer) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `char`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `const`

```
size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_)) ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `convert`

```
    if (type_ != BufferType::kBuffer) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## D

### `data`

```

size_t VarBuffer::Append(const char *data, size_t size, bool *free_success) {
    auto buffer = std::make_unique<char[]>(size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `distance`

```
    }
    size_t i = std::distance(buffer_size_prefix_sum_.begin(), it) - 1;
    size_t offset_in_buffer = offset - buffer_size_prefix_sum_[i];
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `else`

```
        return buffer_size_prefix_sum_.back();
    } else {
        return buffer_size_prefix_sum_[row_cnt];
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `end`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `error_msg`

```
    if (it == buffer_size_prefix_sum_.end()) {
        std::string error_msg = fmt::format("offset {} is out of range {}", offset, buffer_size_prefix_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `find`

```
    std::shared_lock lock(mtx_);
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `fmt`

```
    if (it == buffer_size_prefix_sum_.end()) {
        std::string error_msg = fmt::format("offset {} is out of range {}", offset, buffer_size_prefix_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `format`

```
    if (it == buffer_size_prefix_sum_.end()) {
        std::string error_msg = fmt::format("offset {} is out of range {}", offset, buffer_size_prefix_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `free_success`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `free_success_p`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## G

### `Get`

```

const char *VarBuffer::Get(size_t offset, size_t size) const {
    if (size == 0) {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `GetData`

```
            }
            return static_cast<VarBuffer *>(buffer_handle_->GetDataMut());
        }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `GetDataMut`

```
            }
            return static_cast<VarBuffer *>(buffer_handle_->GetDataMut());
        }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `GetInnerMutNoLock`

```
    std::unique_lock<std::mutex> lock(mutex_);
    auto *buffer = GetInnerMutNoLock();
    size_t offset = buffer->Append(std::move(data), size, free_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `GetInnerNoLock`

```

const VarBuffer *VarBufferManager::GetInnerNoLock() {
    switch (type_) {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `GetSize`

```

size_t VarBuffer::GetSize(size_t row_cnt) const {
    std::shared_lock lock(mtx_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `get`

```
    }
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `got`

```
    if (it == buffer_size_prefix_sum_.begin()) {
        std::string error_msg = fmt::format("prefix_sum[0] should be 0, but got {}", *it);
        Un...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## H

### `has_value`

```
        case BufferType::kNewCatalog: {
            if (!buffer_handle_.has_value()) {
                buffer_handle_ = outline_buffer_obj_->Load();
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `holds_alternative`

```
size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_)) ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `import`

```

import :var_buffer;
import :infinity_exception;
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `index`

```
    std::shared_lock lock(mtx_);
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:var_buffer.impl;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `infinity_context`

```
import :var_file_worker;
import :infinity_context;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:var_buffer.impl;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `infinity_exception`

```
import :var_buffer;
import :infinity_exception;
import :buffer_manager;
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (row_cnt >= buffer_size_prefix_sum_.size()) {
        LOG_ERROR("row_cnt >= buffer_size_prefix_sum_size");
        return buffer_size_prefix_su...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Load`

```

    buffer_handle_ = outline_buffer_obj_->Load();
}
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `last`

```
    std::shared_lock lock(mtx_);
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `lock`

```
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::unique_lock lock(mtx_);
    buffers.push_back(std::move(buffer)...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## M

### `make_unique`

```
size_t VarBuffer::Append(const char *data, size_t size, bool *free_success) {
    auto buffer = std::make_unique<char[]>(size);
    std::memcpy(buffer...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `mem_buffer_`

```
    outline_buffer_obj_ = outline_buffer_obj;
    if (!mem_buffer_) {
        mem_buffer_ = std::make_unique<VarBuffer>();
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `memcpy`

```
    auto buffer = std::make_unique<char[]>(size);
    std::memcpy(buffer.get(), data, size);
    return Append(std::move(buffer), size, free_success);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `module`

```

module infinity_core:var_buffer.impl;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `move`

```
    std::unique_lock lock(mtx_);
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `mtx_`

```
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::unique_lock lock(mtx_);
    buffers.push_back(std::move(buffer)...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `mutex`

```
size_t VarBufferManager::Append(std::unique_ptr<char[]> data, size_t size, bool *free_success) {
    std::unique_lock<std::mutex> lock(mutex_);
    au...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `mutex_`

```
size_t VarBufferManager::Append(std::unique_ptr<char[]> data, size_t size, bool *free_success) {
    std::unique_lock<std::mutex> lock(mutex_);
    au...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `new`

```
    if (type_ != BufferType::kBuffer) {
        UnrecoverableError("Cannot convert to new catalog");
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `nullopt`

```
VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_o...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `nullptr`

```
    bool free_success = true;
    if (buffer_obj_ != nullptr) {
        free_success = buffer_obj_->AddBufferSize(size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `offset`

```
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
    buffer_size_prefix_sum_.push_back(offset + size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `offset_in_buffer`

```
    size_t i = std::distance(buffer_size_prefix_sum_.begin(), it) - 1;
    size_t offset_in_buffer = offset - buffer_size_prefix_sum_[i];
    if (offs...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `out`

```
    if (it == buffer_size_prefix_sum_.end()) {
        std::string error_msg = fmt::format("offset {} is out of range {}", offset, buffer_size_prefix_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `outline_buffer_obj`

```

VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `outline_buffer_obj_`

```
VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_o...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `prefix_sum`

```
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
    buffer_size_prefix_sum_.push_back(offset + size);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `ptr`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `push_back`

```
    std::unique_lock lock(mtx_);
    buffers.push_back(std::move(buffer));
    size_t offset = buffer_size_prefix_sum_.back();
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## R

### `range`

```
    if (it == buffer_size_prefix_sum_.end()) {
        std::string error_msg = fmt::format("offset {} is out of range {}", offset, buffer_size_prefix_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `release`

```
    }
    outline_buffer_obj_->SetData(mem_buffer_.release());

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `return`

```
    }
    return offset;
}
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `row_cnt`

```

size_t VarBuffer::GetSize(size_t row_cnt) const {
    std::shared_lock lock(mtx_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `SetData`

```
    }
    outline_buffer_obj_->SetData(mem_buffer_.release());

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `SetToCatalog`

```

void VarBufferManager::SetToCatalog(BufferObj *outline_buffer_obj) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `shared_lock`

```
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::shared_lock lock(mtx_);
    // find the last index i such that ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `should`

```
    if (it == buffer_size_prefix_sum_.begin()) {
        std::string error_msg = fmt::format("prefix_sum[0] should be 0, but got {}", *it);
        Un...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `size`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `size_t`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `start`

```
    std::shared_lock lock(mtx_);
    char *start = ptr;
    for (size_t i = 0; i < buffers.size(); ++i) {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `static_cast`

```
            }
            return static_cast<VarBuffer *>(buffer_handle_->GetDataMut());
        }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `string`

```
    if (it == buffer_size_prefix_sum_.end()) {
        std::string error_msg = fmt::format("offset {} is out of range {}", offset, buffer_size_prefix_...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `such`

```
    std::shared_lock lock(mtx_);
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `switch`

```
VarBuffer *VarBufferManager::GetInnerMutNoLock() {
    switch (type_) {
        case BufferType::kBuffer: {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## T

### `TotalSize`

```

size_t VarBuffer::TotalSize() const {
    std::shared_lock lock(mtx_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `that`

```
    std::shared_lock lock(mtx_);
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `true`

```

    bool free_success = true;
    if (buffer_obj_ != nullptr) {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `type_`

```
VarBufferManager::VarBufferManager(BufferObj *outline_buffer_obj)
    : type_(BufferType::kNewCatalog), buffer_handle_(std::nullopt), outline_buffer_o...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (std::holds_alternative<const char *>(buffers_)) {
        UnrecoverableError("Cannot append to a const buffer");
    }
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `unique_lock`

```
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::unique_lock lock(mtx_);
    buffers.push_back(std::move(buffer)...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `unique_ptr`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `upper_bound`

```
    // find the last index i such that buffer_size_prefix_sum_[i] <= offset
    auto it = std::upper_bound(buffer_size_prefix_sum_.begin(), buffer_siz...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## V

### `VarBuffer`

```

size_t VarBuffer::Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success_p) {
    if (std::holds_alternative<const char *>(buffers_))...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `VarBufferManager`

```

size_t VarBufferManager::Append(std::unique_ptr<char[]> data, size_t size, bool *free_success) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `var_buffer`

```

module infinity_core:var_buffer.impl;

```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `var_file_worker`

```
import :buffer_manager;
import :var_file_worker;
import :infinity_context;
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `vector`

```
    }
    auto &buffers = std::get<std::vector<std::unique_ptr<char[]>>>(buffers_);
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `void`

```

void VarBufferManager::SetToCatalog(BufferObj *outline_buffer_obj) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `Write`

```

size_t VarBuffer::Write(char *ptr) const {
    if (std::holds_alternative<const char *>(buffers_)) {
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `write`

```
    if (std::holds_alternative<const char *>(buffers_)) {
        UnrecoverableError("Cannot write to a const buffer");
        // const auto *buffer ...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
