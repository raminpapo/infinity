# Keywords Index: block_version_impl.cpp

**Source:** `src/storage/catalog/meta/block_version_impl.cpp`
**Total Keywords:** 209

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Append`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `AppendByPtr`

```
        }
        res.AppendByPtr(reinterpret_cast<const char *>(&iter->create_ts_));
        if (iter->row_count_ == (i64)(i + offset)) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `all`

```
void BlockVersion::RestoreFromSnapshot(TxnTimeStamp commit_ts) {
    // set all the create timestamp to commit_ts
    auto row_count = created_.back()...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `auto`

```
    CreateField create_field;
    auto [size1, status1] = file_handle->Read(&create_field.create_ts_, sizeof(create_field.create_ts_));
    if (!statu...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `BeginTS`

```
                    return Status::UnexpectedError(
                        fmt::format("BeginTS is invalid: {}, create_ts: {}, delete_ts: {}", begin_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `BlockOffset`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `BlockVersion`

```

bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `back`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    i64 row_count = created_.empty() ? 0 : created_.back().row_count_;
    return row_count;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `begin`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    auto iter = std::lower_bound(created_.begin(), created_.end(), commit_ts, [](const Create...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `begin_ts`

```

i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `binary`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `block`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `block_version`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `bool`

```

bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `break`

```
        if (iter == created_.end()) {
            break;
        }
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Can`

```
                if (begin_ts < created_range.create_ts_) {
                    // Can't see the record
                    ;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `CheckDelete`

```

bool BlockVersion::CheckDelete(i32 offset, TxnTimeStamp check_ts) const {
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `ColumnVector`

```

void BlockVersion::GetCreateTS(size_t offset, size_t size, ColumnVector &res) const {
    // find the first create_field that has row_count_ >= offse...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `CommitAppend`

```

void BlockVersion::CommitAppend(TxnTimeStamp save_ts, TxnTimeStamp commit_ts) {
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `CreateField`

```

void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_))...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `capacity`

```

    BlockOffset capacity = deleted_.size();
    file_handle.Append(&capacity, sizeof(capacity));
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `char`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `check_ts`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `checkpoint_ts`

```

bool BlockVersion::SaveToFile(TxnTimeStamp checkpoint_ts, LocalFileHandle &file_handle) const {
    bool is_modified = false;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `ckp`

```

bool BlockVersion::SaveToFile(TxnTimeStamp checkpoint_ts, LocalFileHandle &file_handle) const {
    bool is_modified = false;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `clear`

```
    auto row_count = created_.back().row_count_;
    created_.clear();
    created_.emplace_back(commit_ts, row_count);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `column_vector`

```
import :default_values;
import :column_vector;
import :local_file_handle;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `commit_ts`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `const`

```

void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_))...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `create`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `create_field`

```
CreateField CreateField::LoadFromFile(LocalFileHandle *file_handle) {
    CreateField create_field;
    auto [size1, status1] = file_handle->Read(&cre...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `create_size`

```
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
    BlockOffset create_size = created_.size();
    while (create_size > 0 && created_[create_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `create_ts`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `create_ts_`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `created`

```
bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `created_`

```
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_.size() != rhs.created_.size() || this->deleted_.size() != rhs....
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `created_range`

```
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    for (const auto &created_range : created_) {
        if (offset < row_count + cre...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## D

### `Delete`

```

void BlockVersion::GetDeleteTS(size_t offset, size_t size, ColumnVector &res) const {
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `data`

```
    }
    status = file_handle->Append(deleted_.data(), capacity * sizeof(TxnTimeStamp));
    if (!status.ok()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `default_values`

```
import :logger;
import :default_values;
import :column_vector;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `delete`

```
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_.size() != rhs.created_.size() || this->deleted_.size() != rhs....
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `delete_ts`

```
                    return Status::UnexpectedError(
                        fmt::format("BeginTS is invalid: {}, create_ts: {}, delete_ts: {}", begin_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `deleted`

```
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_.size() != rhs.created_.size() || this->deleted_.size() != rhs....
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `deleted_`

```
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_.size() != rhs.created_.size() || this->deleted_.size() != rhs....
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `deleted_row_count`

```
    TxnTimeStamp dump_ts = 0;
    u32 deleted_row_count = 0;
    for (const auto &ts : deleted_) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `dump_ts`

```
    file_handle.Append(&capacity, sizeof(capacity));
    TxnTimeStamp dump_ts = 0;
    u32 deleted_row_count = 0;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `else`

```
            file_handle.Append(&ts, sizeof(ts));
        } else {
            is_modified = true;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `emplace_back`

```
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
    created_.emplace_back(commit_ts, row_count);
    latest_change_ts_ = commit_ts;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `empty`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    i64 row_count = created_.empty() ? 0 : created_.back().row_count_;
    return row_count;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `empty_ts`

```
    }
    TxnTimeStamp empty_ts = MAX_TIMESTAMP;
    for (; i < size; ++i) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `end`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## F

### `FIXME`

```
    deleted_[offset] = 0;
} // FIXME latest_change_ts_ ?

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Flush`

```

    LOG_TRACE(fmt::format("Flush block version, ckp ts: {}, write create: {}, delete {}, is_modified: {}",
                          checkpoint_ts,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `false`

```
    if (this->created_.size() != rhs.created_.size() || this->deleted_.size() != rhs.deleted_.size())
        return false;
    for (size_t i = 0; i <...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `field`

```
CreateField CreateField::LoadFromFile(LocalFileHandle *file_handle) {
    CreateField create_field;
    auto [size1, status1] = file_handle->Read(&cre...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `file_handle`

```
import :column_vector;
import :local_file_handle;
import :status;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `find`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `first`

```
void BlockVersion::GetCreateTS(size_t offset, size_t size, ColumnVector &res) const {
    // find the first create_field that has row_count_ >= offset...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `fmt`

```

    LOG_TRACE(fmt::format("Flush block version, ckp ts: {}, write create: {}, delete {}, is_modified: {}",
                          checkpoint_ts,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `format`

```

    LOG_TRACE(fmt::format("Flush block version, ckp ts: {}, write create: {}, delete {}, is_modified: {}",
                          checkpoint_ts,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## G

### `GetCommitRowCount`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `GetCreateTS`

```

void BlockVersion::GetCreateTS(size_t offset, size_t size, ColumnVector &res) const {
    // find the first create_field that has row_count_ >= offse...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `GetDeleteTS`

```

void BlockVersion::GetDeleteTS(size_t offset, size_t size, ColumnVector &res) const {
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `GetRowCount`

```

i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## H

### `has`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `i32`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `i64`

```
    }
    i64 total_cnt = iter->row_count_;
    if (iter == created_.begin()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `ignore_invisible`

```

Status BlockVersion::Print(TxnTimeStamp begin_ts, i32 offset, bool ignore_invisible) {
    i32 row_count = 0;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `import`

```

import :block_version;
import :infinity_exception;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_version;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `invalid`

```
                    return Status::UnexpectedError(
                        fmt::format("BeginTS is invalid: {}, create_ts: {}, delete_ts: {}", begin_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `is_modified`

```
bool BlockVersion::SaveToFile(TxnTimeStamp checkpoint_ts, LocalFileHandle &file_handle) const {
    bool is_modified = false;
    std::unique_lock<std...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `iter`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    auto iter = std::lower_bound(created_.begin(), created_.end(), commit_ts, [](const Create...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `LOG_INFO`

```
                } else if (begin_ts >= created_range.create_ts_ && (begin_ts < deleted_[offset] or deleted_[offset] == 0)) {
                    LOG_I...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `LOG_TRACE`

```

    LOG_TRACE(fmt::format("Flush block version, ckp ts: {}, write create: {}, delete {}, is_modified: {}",
                          checkpoint_ts,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `LoadFromFile`

```

CreateField CreateField::LoadFromFile(LocalFileHandle *file_handle) {
    CreateField create_field;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `LocalFileHandle`

```

void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_))...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `last`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `latest_change_ts_`

```
    created_.emplace_back(commit_ts, row_count);
    latest_change_ts_ = commit_ts;
}
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `local_file_handle`

```
import :column_vector;
import :local_file_handle;
import :status;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `lock`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `lock_created`

```
bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :default_values;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `lower_bound`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    auto iter = std::lower_bound(created_.begin(), created_.end(), commit_ts, [](const Create...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
        return {};
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `make_unique`

```
std::unique_ptr<BlockVersion> BlockVersion::LoadFromFile(LocalFileHandle *file_handle) {
    auto block_version = std::make_unique<BlockVersion>();

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `module`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## O

### `Offset`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `offset`

```

void BlockVersion::GetCreateTS(size_t offset, size_t size, ColumnVector &res) const {
    // find the first create_field that has row_count_ >= offse...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `offset_cp`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    auto iter = std::lower_bound(created_.begin(), created_.end(), static_cast<i64>(offset), ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `old_ts`

```
    if (deleted_[offset] != 0) {
        return Status::TxnWWConflict(fmt::format("Delete twice at offset: {}, commit_ts: {}, old_ts: {}", offset, com...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `operator`

```

bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `out`

```
    }
    return Status::UnexpectedError(fmt::format("Offset {} out of range", offset));
}
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## P

### `Print`

```

Status BlockVersion::Print(TxnTimeStamp begin_ts, i32 offset, bool ignore_invisible) {
    i32 row_count = 0;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `pair`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `push_back`

```
    for (BlockOffset i = 0; i < create_size; i++) {
        block_version->created_.push_back(CreateField::LoadFromFile(file_handle));
    }
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## R

### `Read`

```
    CreateField create_field;
    auto [size1, status1] = file_handle->Read(&create_field.create_ts_, sizeof(create_field.create_ts_));
    if (!statu...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `RestoreFromSnapshot`

```

void BlockVersion::RestoreFromSnapshot(TxnTimeStamp commit_ts) {
    // set all the create timestamp to commit_ts
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `RollbackDelete`

```

void BlockVersion::RollbackDelete(i32 offset) {
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Row`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `range`

```
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    for (const auto &created_range : created_) {
        if (offset < row_count + cre...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `record`

```
                if (begin_ts < created_range.create_ts_) {
                    // Can't see the record
                    ;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `reinterpret_cast`

```
        }
        res.AppendByPtr(reinterpret_cast<const char *>(&iter->create_ts_));
        if (iter->row_count_ == (i64)(i + offset)) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `resize`

```
    file_handle->Read(&capacity, sizeof(capacity));
    block_version->deleted_.resize(capacity);
    for (BlockOffset i = 0; i < capacity; i++) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `return`

```
    }
    return create_field;
}
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `rhs`

```

bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `row_count`

```
    }
    status = file_handle->Append((char *)(&row_count_), sizeof(row_count_));
    if (!status.ok()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `row_count_`

```
    }
    status = file_handle->Append((char *)(&row_count_), sizeof(row_count_));
    if (!status.ok()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `rw_mutex_`

```
bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## S

### `SaveToFile`

```

void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_))...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `SpillToFile`

```

void BlockVersion::SpillToFile(LocalFileHandle *file_handle) const {
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Status`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `save_ts`

```

void BlockVersion::CommitAppend(TxnTimeStamp save_ts, TxnTimeStamp commit_ts) {
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `search`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `see`

```
                if (begin_ts < created_range.create_ts_) {
                    // Can't see the record
                    ;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `set`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `shared_lock`

```
bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `shared_mutex`

```
bool BlockVersion::operator==(const BlockVersion &rhs) const {
    std::shared_lock<std::shared_mutex> lock_created(rw_mutex_);
    if (this->created_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `size`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `size1`

```
    CreateField create_field;
    auto [size1, status1] = file_handle->Read(&create_field.create_ts_, sizeof(create_field.create_ts_));
    if (!statu...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `size2`

```
    }
    auto [size2, status2] = file_handle->Read(&create_field.row_count_, sizeof(create_field.row_count_));
    if (!status2.ok()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `size_t`

```
        return false;
    for (size_t i = 0; i < this->created_.size(); i++) {
        if (this->created_[i] != rhs.created_[i])
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `sizeof`

```
void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_));...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `static_cast`

```
    std::shared_lock<std::shared_mutex> lock(rw_mutex_);
    auto iter = std::lower_bound(created_.begin(), created_.end(), static_cast<i64>(offset), ...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `status`

```
import :local_file_handle;
import :status;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `status1`

```
    CreateField create_field;
    auto [size1, status1] = file_handle->Read(&create_field.create_ts_, sizeof(create_field.create_ts_));
    if (!statu...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `status2`

```
    }
    auto [size2, status2] = file_handle->Read(&create_field.row_count_, sizeof(create_field.row_count_));
    if (!status2.ok()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```

std::pair<BlockOffset, i32> BlockVersion::GetCommitRowCount(TxnTimeStamp commit_ts) const {
    if (commit_ts == MAX_TIMESTAMP) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `TxnWWConflict`

```
    if (deleted_[offset] != 0) {
        return Status::TxnWWConflict(fmt::format("Delete twice at offset: {}, commit_ts: {}, old_ts: {}", offset, com...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `that`

```
i32 BlockVersion::GetRowCount(TxnTimeStamp begin_ts) const {
    // use binary search find the last create_field that has create_ts_ <= check_ts
    s...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `timestamp`

```
void BlockVersion::RestoreFromSnapshot(TxnTimeStamp commit_ts) {
    // set all the create timestamp to commit_ts
    auto row_count = created_.back()...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `total_cnt`

```
    }
    i64 total_cnt = iter->row_count_;
    if (iter == created_.begin()) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `twice`

```
    if (deleted_[offset] != 0) {
        return Status::TxnWWConflict(fmt::format("Delete twice at offset: {}, commit_ts: {}, old_ts: {}", offset, com...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## U

### `UnexpectedError`

```
                } else {
                    return Status::UnexpectedError(
                        fmt::format("BeginTS is invalid: {}, create_ts: {...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `u32`

```
    TxnTimeStamp dump_ts = 0;
    u32 deleted_row_count = 0;
    for (const auto &ts : deleted_) {
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `unique_lock`

```
    bool is_modified = false;
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
    BlockOffset create_size = created_.size();
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<BlockVersion> BlockVersion::LoadFromFile(LocalFileHandle *file_handle) {
    auto block_version = std::make_unique<BlockVersion>();
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `upper_bound`

```
    auto iter =
        std::upper_bound(created_.begin(), created_.end(), begin_ts, [](TxnTimeStamp ts, const CreateField &field) { return ts < field...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `version`

```

module infinity_core:block_version.impl;

```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `void`

```

void CreateField::SaveToFile(LocalFileHandle *file_handle) const {
    Status status = file_handle->Append((char *)(&create_ts_), sizeof(create_ts_))...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `while`

```
    BlockOffset create_size = created_.size();
    while (create_size > 0 && created_[create_size - 1].create_ts_ > checkpoint_ts) {
        --create_...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `write`

```

    LOG_TRACE(fmt::format("Flush block version, ckp ts: {}, write create: {}, delete {}, is_modified: {}",
                          checkpoint_ts,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
