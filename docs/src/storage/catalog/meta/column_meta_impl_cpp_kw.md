# Keywords Index: column_meta_impl.cpp

**Source:** `src/storage/catalog/meta/column_meta_impl.cpp`
**Total Keywords:** 196

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `AddObjRc`

```
        }
        column_buffer_->AddObjRc();
    }
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `AllocateBufferObject`

```
                                                            buffer_mgr->persistence_manager());
        column_buffer_ = buffer_mgr->AllocateBufferObj...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `auto`

```
std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColumn...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `BlockColumnSnapshotInfo`

```

std::tuple<std::shared_ptr<BlockColumnSnapshotInfo>, Status> ColumnMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<BlockColumnSnapshotInfo> block...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `BlockMeta`

```

ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `BufferManager`

```
    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `BufferManagerError`

```
        if (!column_buffer_) {
            return Status::BufferManagerError(fmt::format("Get buffer object failed: {}", file_worker->GetFilePath()));...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `BufferObj`

```
                                                            buffer_mgr->persistence_manager());
        column_buffer_ = buffer_mgr->AllocateBufferObj...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `block_capacity`

```
        if (col_def->type()->type() == LogicalType::kBoolean) {
            total_data_size = (block_meta_.block_capacity() + 7) / 8;
        } else {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `block_column_snapshot_info`

```
std::tuple<std::shared_ptr<BlockColumnSnapshotInfo>, Status> ColumnMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<BlockColumnSnapshotInfo> block_...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `block_dir_ptr`

```

    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->bu...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `block_meta`

```
import :kv_code;
import :block_meta;
import :segment_meta;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `block_meta_`

```
ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(co...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `buffer`

```
import :infinity_context;
import :buffer_manager;
import :data_file_worker;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_context;
import :buffer_manager;
import :data_file_worker;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `buffer_mgr`

```
    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `buffer_obj`

```
                                                            buffer_mgr->persistence_manager());
        auto *buffer_obj = buffer_mgr->GetBufferObject...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `buffer_size`

```
                                                                   filename,
                                                                   0, /*b...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `buffer_type`

```
    }
    VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
    if (buffer_type == VectorBufferType::kVarBuffer) {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `ColumnDef`

```

std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `ColumnID`

```
    Status status;
    ColumnID column_id = col_def->id();

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `ColumnMeta`

```

ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `ColumnVector`

```
    }
    VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
    if (buffer_type == VectorBufferType::kVarBuffer) {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `check`

```

        // check if 0 is the right buffer size
        // follow loadset
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `chunk_offset`

```

        size_t chunk_offset = 0;
        auto outline_file_worker = std::make_unique<VarFileWorker>(std::make_shared<std::string>(InfinityContext::in...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `col`

```

module infinity_core:column_meta.impl;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `col_`

```

Status ColumnMeta::InitSet(const std::shared_ptr<ColumnDef> &col_def) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `col_def`

```

Status ColumnMeta::InitSet(const std::shared_ptr<ColumnDef> &col_def) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `col_filename`

```

    std::string col_filename = std::to_string(column_id) + ".col";
    paths.push_back(*block_meta_.GetBlockDir() + "/" + col_filename);
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `col_filepath`

```
        std::string col_filename = std::to_string(column_id) + ".col";
        std::string col_filepath = InfinityContext::instance().config()->DataDi...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column`

```

module infinity_core:column_meta.impl;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_buffer`

```
                                                            buffer_mgr->persistence_manager());
        column_buffer_ = buffer_mgr->AllocateBufferObj...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_buffer_`

```
                                                            buffer_mgr->persistence_manager());
        column_buffer_ = buffer_mgr->AllocateBufferObj...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_defs`

```
std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColumn...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_defs_ptr`

```
std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColumn...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_file_paths`

```
    block_column_snapshot_info->column_id_ = column_idx_;
    std::vector<std::string> column_file_paths;
    auto status = FilePaths(column_file_path...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_id`

```

ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_id_`

```
    std::shared_ptr<BlockColumnSnapshotInfo> block_column_snapshot_info = std::make_shared<BlockColumnSnapshotInfo>();
    block_column_snapshot_info-...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_idx`

```

ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_idx_`

```
ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(co...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_meta`

```

module infinity_core:column_meta.impl;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `column_vector`

```
import :vector_buffer;
import :column_vector;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `config`

```
        }
        auto file_worker = std::make_unique<DataFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),
...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## D

### `DataDir`

```
        }
        auto file_worker = std::make_unique<DataFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),
...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `DataFileWorker`

```
        }
        auto file_worker = std::make_unique<DataFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),
...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `data_file_worker`

```
import :buffer_manager;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `else`

```
            total_data_size = (block_meta_.block_capacity() + 7) / 8;
        } else {
            total_data_size = block_meta_.block_capacity() * co...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## F

### `FilePaths`

```

Status ColumnMeta::FilePaths(std::vector<std::string> &paths) {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `failed`

```
        if (!column_buffer_) {
            return Status::BufferManagerError(fmt::format("Get buffer object failed: {}", file_worker->GetFilePath()));...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `file_worker`

```
import :buffer_manager;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `filename`

```
    {
        auto filename = std::make_shared<std::string>(fmt::format("{}.col", column_id));
        size_t total_data_size = 0;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `filepath_`

```
    }
    block_column_snapshot_info->filepath_ = column_file_paths[0];

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `fmt`

```
    {
        auto filename = std::make_shared<std::string>(fmt::format("{}.col", column_id));
        size_t total_data_size = 0;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `follow`

```
        // check if 0 is the right buffer size
        // follow loadset
        auto outline_file_worker = std::make_unique<VarFileWorker>(std::make_...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `format`

```
    {
        auto filename = std::make_shared<std::string>(fmt::format("{}.col", column_id));
        size_t total_data_size = 0;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## G

### `Get`

```
std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColumn...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetBlockDir`

```

    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->bu...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetBufferObject`

```
                                                            buffer_mgr->persistence_manager());
        column_buffer_ = buffer_mgr->GetBufferObject(s...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetColumnBuffer`

```

Status ColumnMeta::GetColumnBuffer(BufferObj *&column_buffer, BufferObj *&outline_buffer) {
    return GetColumnBuffer(column_buffer, outline_buffer,...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetColumnDefs`

```
std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColumn...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetColumnSize`

```

std::tuple<size_t, Status> ColumnMeta::GetColumnSize(size_t row_cnt, const std::shared_ptr<ColumnDef> &col_def) const {

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetFilePath`

```
        if (!column_buffer_) {
            return Status::BufferManagerError(fmt::format("Get buffer object failed: {}", file_worker->GetFilePath()));...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `GetVectorBufferType`

```
    }
    VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
    if (buffer_type == VectorBufferType::kVarBuffer) {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `get`

```

std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `get_column_def`

```

std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `InfinityContext`

```
    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `InitSet`

```

Status ColumnMeta::InitSet(const std::shared_ptr<ColumnDef> &col_def) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `import`

```

import :column_meta;
import :kv_store;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_meta.impl;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `infinity_context`

```
import :table_meta;
import :infinity_context;
import :buffer_manager;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_meta.impl;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `instance`

```
ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(co...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `kv_code`

```
import :kv_store;
import :kv_code;
import :block_meta;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `kv_instance`

```
ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(co...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `kv_instance_`

```
ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(co...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `kv_store`

```
import :column_meta;
import :kv_store;
import :kv_code;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `LoadColumnBuffer`

```
    if (!column_buffer_) {
        Status status = LoadColumnBuffer(column_def);
        if (!status.ok()) {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `LoadSet`

```

Status ColumnMeta::LoadSet() {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `LogicalType`

```
        size_t total_data_size = 0;
        if (col_def->type()->type() == LogicalType::kBoolean) {
            total_data_size = (block_meta_.block_c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `loadset`

```
        // check if 0 is the right buffer size
        // follow loadset
        auto outline_file_worker = std::make_unique<VarFileWorker>(std::make_...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<BlockColumnSnapshotInfo>, Status> ColumnMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<BlockColumnSnapshotInfo> block...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `make_shared`

```
    {
        auto filename = std::make_shared<std::string>(fmt::format("{}.col", column_id));
        size_t total_data_size = 0;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `make_unique`

```
        }
        auto file_worker = std::make_unique<DataFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),
...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `move`

```
                                                            buffer_mgr->persistence_manager());
        column_buffer_ = buffer_mgr->AllocateBufferObj...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `nullptr`

```
        auto *buffer_obj = buffer_mgr->GetBufferObject(file_worker->GetFilePath());
        if (buffer_obj == nullptr) {
            column_buffer_ = ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## O

### `OutlineSnapshotInfo`

```

    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots;
    // start at the second column file path
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `object`

```
        if (!column_buffer_) {
            return Status::BufferManagerError(fmt::format("Get buffer object failed: {}", file_worker->GetFilePath()));...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline`

```
        auto filename = std::make_shared<std::string>(fmt::format("col_{}_out", column_id));
        auto outline_file_worker = std::make_unique<VarFi...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_buffer`

```
                                                                   buffer_mgr->persistence_manager());
        outline_buffer_ = buffer_mgr->AllocateB...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_buffer_`

```
                                                                   buffer_mgr->persistence_manager());
        outline_buffer_ = buffer_mgr->AllocateB...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_file_worker`

```
        auto filename = std::make_shared<std::string>(fmt::format("col_{}_out", column_id));
        auto outline_file_worker = std::make_unique<VarFi...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_filename`

```
        if (buffer_type == VectorBufferType::kVarBuffer) {
            std::string outline_filename = fmt::format("col_{}_out", column_id);
          ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_filepath`

```
        std::string outline_filename = fmt::format("col_{}_out", column_id);
        std::string outline_filepath = InfinityContext::instance().config...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_snapshot_info`

```
        const std::string &outline_filename = column_file_paths[i];
        std::shared_ptr<OutlineSnapshotInfo> outline_snapshot_info = std::make_sha...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_snapshots`

```

    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots;
    // start at the second column file path
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `outline_snapshots_`

```
    }
    block_column_snapshot_info->outline_snapshots_ = outline_snapshots;
    return {block_column_snapshot_info, Status::OK()};
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## P

### `PickForCleanup`

```
        }
        column_buffer_->PickForCleanup();
        if (outline_buffer_) {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `path`

```

Status ColumnMeta::FilePaths(std::vector<std::string> &paths) {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `paths`

```

Status ColumnMeta::FilePaths(std::vector<std::string> &paths) {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `persistence_manager`

```
                                                            total_data_size,
                                                            buffer_mgr->p...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `push_back`

```
    std::string col_filename = std::to_string(column_id) + ".col";
    paths.push_back(*block_meta_.GetBlockDir() + "/" + col_filename);

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## R

### `RestoreFromSnapshot`

```

Status ColumnMeta::RestoreFromSnapshot(ColumnID column_id) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `RestoreSet`

```

Status ColumnMeta::RestoreSet(const ColumnDef *column_def) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `return`

```
    std::shared_ptr<ColumnDef> &column_def = column_defs_ptr->at(column_idx_);
    return column_def;
}
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `row_cnt`

```

std::tuple<size_t, Status> ColumnMeta::GetColumnSize(size_t row_cnt, const std::shared_ptr<ColumnDef> &col_def) const {

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Size`

```
        } else {
            total_data_size = block_meta_.block_capacity() * col_def->type()->Size();
        }
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Status`

```

Status ColumnMeta::InitSet(const std::shared_ptr<ColumnDef> &col_def) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `second`

```
    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots;
    // start at the second column file path
    for (size_t i = 1; i < column...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `segment_meta`

```
import :block_meta;
import :segment_meta;
import :table_meta;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColum...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `size`

```

ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `size_t`

```

ColumnMeta::ColumnMeta(size_t column_idx, BlockMeta &block_meta)
    : kv_instance_(block_meta.kv_instance()), block_meta_(block_meta), column_idx_(c...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `start`

```
    std::vector<std::shared_ptr<OutlineSnapshotInfo>> outline_snapshots;
    // start at the second column file path
    for (size_t i = 1; i < column...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `status`

```
std::shared_ptr<ColumnDef> ColumnMeta::get_column_def() const {
    auto [column_defs_ptr, status] = block_meta_.segment_meta().table_meta().GetColumn...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `storage`

```
    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->buf...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> block_dir_ptr = block_meta_.GetBlockDir();
    BufferManager *buffer_mgr = InfinityContext::instance().storage()->bu...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## T

### `TempDir`

```
        auto file_worker = std::make_unique<DataFileWorker>(std::make_shared<std::string>(InfinityContext::instance().config()->DataDir()),
          ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `table_meta`

```
import :segment_meta;
import :table_meta;
import :infinity_context;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `tie`

```
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = block_meta_.segment_meta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `to_string`

```

    std::string col_filename = std::to_string(column_id) + ".col";
    paths.push_back(*block_meta_.GetBlockDir() + "/" + col_filename);
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `total_data_size`

```
        auto filename = std::make_shared<std::string>(fmt::format("{}.col", column_id));
        size_t total_data_size = 0;
        if (col_def->type...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<size_t, Status> ColumnMeta::GetColumnSize(size_t row_cnt, const std::shared_ptr<ColumnDef> &col_def) const {

```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `type`

```

import logical_type;
import column_def;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## U

### `UninitSet`

```

Status ColumnMeta::UninitSet(const ColumnDef *column_def, UsageFlag usage_flag) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status ColumnMeta::UninitSet(const ColumnDef *column_def, UsageFlag usage_flag) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status ColumnMeta::UninitSet(const ColumnDef *column_def, UsageFlag usage_flag) {
    Status status;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## V

### `VarFileWorker`

```
        auto filename = std::make_shared<std::string>(fmt::format("col_{}_out", column_id));
        auto outline_file_worker = std::make_unique<VarFi...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `VectorBufferType`

```
    }
    VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
    if (buffer_type == VectorBufferType::kVarBuffer) {
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `var_file_worker`

```
import :data_file_worker;
import :var_file_worker;
import :vector_buffer;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `vector`

```
import :var_file_worker;
import :vector_buffer;
import :column_vector;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `vector_buffer`

```
import :var_file_worker;
import :vector_buffer;
import :column_vector;
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


## _

### `_out`

```
    if (buffer_type == VectorBufferType::kVarBuffer) {
        auto filename = std::make_shared<std::string>(fmt::format("col_{}_out", column_id));
  ...
```

[↑ Back to docs](column_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
