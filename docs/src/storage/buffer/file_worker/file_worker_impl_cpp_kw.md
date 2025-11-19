# Keywords Index: file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/file_worker_impl.cpp`
**Total Keywords:** 281

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Append`

```

            Status write_status = write_handle->Append(buffer.get(), file_size);
            if (!write_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `absolute`

```
      persistence_manager_(persistence_manager) {
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("F...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `all_save`

```
        bool prepare_success = false;
        bool all_save = WriteSnapshotFileImpl(row_cnt, data_size, prepare_success, ctx);
        if (prepare_suc...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `already`

```
        // if (fs.Exists(dest_path)) {
        //     UnrecoverableError(fmt::format("File {} was already been created before.", dest_path));
        ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `auto`

```
    if (use_memory) {
        auto [file_handle, status] = VirtualStore::Open(write_path, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `been`

```
        // if (fs.Exists(dest_path)) {
        //     UnrecoverableError(fmt::format("File {} was already been created before.", dest_path));
        ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `before`

```
        // if (fs.Exists(dest_path)) {
        //     UnrecoverableError(fmt::format("File {} was already been created before.", dest_path));
        ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `bool`

```

bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `buffer`

```
            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status]...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ChooseFileDir`

```
    } else {
        std::string write_dir = ChooseFileDir(to_spill);
        if (!VirtualStore::Exists(write_dir)) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Clean`

```

Status FileWorker::CleanupFile() const {
    if (persistence_manager_ != nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Cleanup`

```

Status FileWorker::CleanupFile() const {
    if (persistence_manager_ != nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `CleanupFile`

```

Status FileWorker::CleanupFile() const {
    if (persistence_manager_ != nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `CleanupTempFile`

```

void FileWorker::CleanupTempFile() const {
    std::string path = fmt::format("{}/{}", ChooseFileDir(true), *file_name_);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `cerrno`

```

#include <cerrno>

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `char`

```
            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status]...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `config`

```
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir(...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `const`

```

bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `created`

```
        // if (fs.Exists(dest_path)) {
        //     UnrecoverableError(fmt::format("File {} was already been created before.", dest_path));
        ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ctx`

```
                                   bool use_memory,
                                   const FileWorkerSaveCtx &ctx,
                                 ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## D

### `Data`

```

void FileWorker::SetData(void *data) {
    if (data_ != nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("FileWorker");
#endif
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `DeferFn`

```
        file_handle_ = std::move(file_handle);
        DeferFn defer_fn([&]() { file_handle_ = nullptr; });

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Delete`

```
        PersistWriteResult result = persistence_manager_->Cleanup(path);
        handler.HandleWriteResult(result); // Delete files
        return Sta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `DeleteFile`

```

    return VirtualStore::DeleteFile(path_str);
}
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `data`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `data_`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `data_dir`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `data_dir_`

```
                       PersistenceManager *persistence_manager)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), file_dir_(std::m...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `data_size`

```
                                   size_t row_cnt,
                                   size_t data_size) {
    std::string snapshot_name = table_snapsh...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `defer_fn`

```
        file_handle_ = std::move(file_handle);
        DeferFn defer_fn([&]() { file_handle_ = nullptr; });

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `defer_fn2`

```
    file_handle_ = std::move(file_handle);
    DeferFn defer_fn2([&]() { file_handle_ = nullptr; });
    ReadFromFileImpl(file_size, from_spill);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `defer_op`

```
import :local_file_handle;
import :defer_op;
import :status;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `deletion`

```
    } else {
        UnrecoverableError(fmt::format("Cleanup: File {} not found for deletion", path));
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `dest_dir`

```
    std::string src_path = fmt::format("{}/{}", ChooseFileDir(true), *file_name_);
    std::string dest_dir = ChooseFileDir(false);
    std::string de...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `dest_path`

```
    std::string dest_dir = ChooseFileDir(false);
    std::string dest_path = fmt::format("{}/{}", dest_dir, *file_name_);
    if (persistence_manager_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `directory`

```
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("File directory {} is an absolute path.", *file_dir_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## E

### `Exists`

```

    if (!VirtualStore::Exists(write_dir)) {
        VirtualStore::MakeDirectory(write_dir);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `else`

```
        return all_save;
    } else {
        PersistenceManager *persistence_manager = InfinityContext::instance().persistence_manager();
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `emplace`

```
        PersistReadResult result = persistence_manager_->GetObjCache(read_path);
        defer_fn.emplace(([=, this]() {
            if (use_object_ca...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("FileWorker");
#endif
}
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `errno`

```

#include <cerrno>

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `error`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Read path: {}, error: {}", read_path, status.message()));
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## F

### `Failed`

```
            if (!obj_addr.Valid()) {
                LOG_INFO(fmt::format("Failed to find object for local path {}", src_path));
                retur...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `File`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FileAccessMode`

```
    if (use_memory) {
        auto [file_handle, status] = VirtualStore::Open(write_path, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FileDescriptor`

```
        if (to_spill) {
            LOG_TRACE(fmt::format("Open spill file: {}, fd: {}", write_path, file_handle_->FileDescriptor()));
        }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FileNotFound`

```
        if (!VirtualStore::Exists(src_path)) {
            Status status = Status::FileNotFound(src_path);
            RecoverableError(status);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FileSize`

```
    } else {
        file_size = file_handle->FileSize();
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FileWorker`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```
                                   bool use_memory,
                                   const FileWorkerSaveCtx &ctx,
                                 ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `FreeFromMmapImpl`

```
    }
    this->FreeFromMmapImpl();
    auto [defer_fn, read_path] = GetFilePathInner(false);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `failed`

```
        if (ret < 0) {
            UnrecoverableError(fmt::format("Mmap file {} failed. {}", read_path, strerror(errno)));
        }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `false`

```

        bool prepare_success = false;
        bool all_save = WriteSnapshotFileImpl(row_cnt, data_size, prepare_success, ctx);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_dir`

```
                       std::shared_ptr<std::string> temp_dir,
                       std::shared_ptr<std::string> file_dir,
                       std...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_dir_`

```
                       PersistenceManager *persistence_manager)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), file_dir_(std::m...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_handle`

```
import :infinity_exception;
import :local_file_handle;
import :defer_op;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_handle_`

```
        }
        file_handle_ = std::move(file_handle);
        DeferFn defer_fn([&]() { file_handle_ = nullptr; });
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_name`

```
                       std::shared_ptr<std::string> file_dir,
                       std::shared_ptr<std::string> file_name,
                       Pe...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_name_`

```
                       PersistenceManager *persistence_manager)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), file_dir_(std::m...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_size`

```

            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `file_worker`

```

module infinity_core:file_worker.impl;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `files`

```
      persistence_manager_(persistence_manager) {
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("F...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `filesystem`

```
      persistence_manager_(persistence_manager) {
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("F...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `find`

```
            if (!obj_addr.Valid()) {
                LOG_INFO(fmt::format("Failed to find object for local path {}", src_path));
                retur...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `finished`

```
            if (to_spill) {
                LOG_TRACE(fmt::format("Write to spill file {} finished. success {}", write_path, prepare_success));
      ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `fmt`

```
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("File directory {} is an absolute path.", *file_dir_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `format`

```
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("File directory {} is an absolute path.", *file_dir_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `found`

```
    } else {
        UnrecoverableError(fmt::format("Cleanup: File {} not found for deletion", path));
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `from`

```
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_path...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `from_spill`

```

void FileWorker::ReadFromFile(bool from_spill) {
    auto [defer_fn, read_path] = GetFilePathInner(from_spill);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `function`

```

std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> FileWorker::GetFilePathInner(bool from_spill) {
    bool use_object_cache = !fr...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## G

### `Get`

```
    std::string write_path = fmt::format("{}/{}", write_dir, *file_name_);
    std::string src_path = this->GetFilePath();

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `GetFilePath`

```
    std::string write_path = fmt::format("{}/{}", write_dir, *file_name_);
    std::string src_path = this->GetFilePath();

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `GetFilePathInner`

```
void FileWorker::ReadFromFile(bool from_spill) {
    auto [defer_fn, read_path] = GetFilePathInner(from_spill);
    bool use_object_cache = !from_spil...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `GetFileSize`

```
    } else {
        size_t file_size = VirtualStore::GetFileSize(read_path);
        int ret = VirtualStore::MmapFile(read_path, mmap_addr_, file_siz...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `GetObjCache`

```
            PersistResultHandler pm_handler(persistence_manager);
            PersistReadResult result = persistence_manager->GetObjCache(src_path);
 ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `GetObjPath`

```

            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_pat...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FileWorker");
#endif
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `get`

```
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status] = read_handle->Read(buffer.get(), file_size);

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## H

### `HandleReadResult`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `HandleWriteResult`

```
                auto res = persistence_manager->PutObjCache(src_path);
                pm_handler.HandleWriteResult(res);
            });
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `handle`

```
import :infinity_exception;
import :local_file_handle;
import :defer_op;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `handler`

```
import :logger;
import :persist_result_handler;
import :kv_code;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `has`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data has been set.");
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    }
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FileWorker");
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FileWorker");
#endif
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `InfinityContext`

```
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir(...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ifdef`

```
    }
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("FileWorker");
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `implemented`

```

void FileWorker::SetDataSize(size_t size) { UnrecoverableError("Not implemented"); }

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `import`

```

import :file_worker;
import :utility;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `include`

```

#include <cerrno>

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:file_worker.impl;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `infinity_context`

```
import :persistence_manager;
import :infinity_context;
import :logger;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:file_worker.impl;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :utility;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `instance`

```
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir(...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `int`

```
    if (use_object_cache) {
        int ret = VirtualStore::MmapFilePart(read_path, obj_addr_.part_offset_, obj_addr_.part_size_, mmap_addr_);
       ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `is_absolute`

```
      persistence_manager_(persistence_manager) {
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("F...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `key`

```

            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_pat...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `kv_code`

```
import :persist_result_handler;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `LOG_INFO`

```
            if (!obj_addr.Valid()) {
                LOG_INFO(fmt::format("Failed to find object for local path {}", src_path));
                retur...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `LOG_TRACE`

```
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_path...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `local`

```
import :infinity_exception;
import :local_file_handle;
import :defer_op;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;
import :defer_op;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `logger`

```
import :infinity_context;
import :logger;
import :persist_result_handler;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## M

### `MakeDirectory`

```
    if (!VirtualStore::Exists(write_dir)) {
        VirtualStore::MakeDirectory(write_dir);
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Mmap`

```

void FileWorker::Mmap() {
    if (mmap_addr_ != nullptr || mmap_data_ != nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `MmapFile`

```
    if (use_object_cache) {
        int ret = VirtualStore::MmapFilePart(read_path, obj_addr_.part_offset_, obj_addr_.part_size_, mmap_addr_);
       ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `MmapFilePart`

```
    if (use_object_cache) {
        int ret = VirtualStore::MmapFilePart(read_path, obj_addr_.part_offset_, obj_addr_.part_size_, mmap_addr_);
       ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `MmapNotNeed`

```

void FileWorker::MmapNotNeed() {}

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `MoveFile`

```

void FileWorker::MoveFile() {
    std::string src_path = fmt::format("{}/{}", ChooseFileDir(true), *file_name_);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Munmap`

```
    if (mmap_addr_ != nullptr || mmap_data_ != nullptr) {
        this->Munmap();
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `MunmapFile`

```
    if (use_object_cache) {
        VirtualStore::MunmapFilePart(mmap_addr_, obj_addr_.part_offset_, obj_addr_.part_size_);
    } else {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `MunmapFilePart`

```
    if (use_object_cache) {
        VirtualStore::MunmapFilePart(mmap_addr_, obj_addr_.part_offset_, obj_addr_.part_size_);
    } else {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `make_unique`

```
            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status]...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `maybe_unused`

```

bool FileWorker::ReadFromMmapImpl([[maybe_unused]] const void *ptr, [[maybe_unused]] size_t size) {
    UnrecoverableError("Not implemented");
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `mmap_addr_`

```
void FileWorker::Mmap() {
    if (mmap_addr_ != nullptr || mmap_data_ != nullptr) {
        this->Munmap();
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `mmap_data_`

```
void FileWorker::Mmap() {
    if (mmap_addr_ != nullptr || mmap_data_ != nullptr) {
        this->Munmap();
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `move`

```
                       PersistenceManager *persistence_manager)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), file_dir_(std::m...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## N

### `Not`

```
        if (!VirtualStore::Exists(src_path)) {
            Status status = Status::FileNotFound(src_path);
            RecoverableError(status);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `nread`

```
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status] = read_handle->Read(buffer.get(), file_size);

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `nullptr`

```
        file_handle_ = std::move(file_handle);
        DeferFn defer_fn([&]() { file_handle_ = nullptr; });

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## O

### `ObjAddr`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Open`

```
    if (use_memory) {
        auto [file_handle, status] = VirtualStore::Open(write_path, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `obj_addr`

```

            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `obj_addr_`

```

        obj_addr_ = persist_result.obj_addr_;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `obj_key_`

```

            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_pat...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `object`

```
            if (!obj_addr.Valid()) {
                LOG_INFO(fmt::format("Failed to find object for local path {}", src_path));
                retur...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `optional`

```

std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> FileWorker::GetFilePathInner(bool from_spill) {
    bool use_object_cache = !fr...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## P

### `Persist`

```
                       std::shared_ptr<std::string> file_name,
                       PersistenceManager *persistence_manager)
    : data_dir_(std::mo...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `PersistReadResult`

```
            PersistResultHandler pm_handler(persistence_manager);
            PersistReadResult result = persistence_manager->GetObjCache(src_path);
 ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `PersistResultHandler`

```
        if (persistence_manager != nullptr) {
            PersistResultHandler pm_handler(persistence_manager);
            PersistReadResult result =...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `PersistWriteResult`

```
        PersistResultHandler handler(persistence_manager_);
        PersistWriteResult persist_result = persistence_manager_->Persist(write_path, tmp_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `PersistenceManager`

```
                       std::shared_ptr<std::string> file_name,
                       PersistenceManager *persistence_manager)
    : data_dir_(std::mo...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `PutObjCache`

```
            DeferFn defer_fn([&]() {
                auto res = persistence_manager->PutObjCache(src_path);
                pm_handler.HandleWriteResu...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `pair`

```

std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> FileWorker::GetFilePathInner(bool from_spill) {
    bool use_object_cache = !fr...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `part_offset_`

```

            auto seek_status = read_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `part_size_`

```

            auto file_size = obj_addr.part_size_;
            auto buffer = std::make_unique<char[]>(file_size);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `path`

```
      persistence_manager_(persistence_manager) {
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("F...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `path_str`

```

    std::string path_str = fmt::format("{}/{}", ChooseFileDir(false), *file_name_);

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `persist_result`

```
import :logger;
import :persist_result_handler;
import :kv_code;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `persist_result_handler`

```
import :logger;
import :persist_result_handler;
import :kv_code;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :virtual_store;
import :persistence_manager;
import :infinity_context;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `persistence_manager_`

```
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), file_dir_(std::move(file_dir)), file_name_(std::move(file_name)),
      persiste...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `pm_handler`

```
        if (persistence_manager != nullptr) {
            PersistResultHandler pm_handler(persistence_manager);
            PersistReadResult result =...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `prepare_success`

```

        bool prepare_success = false;
        bool all_save = WriteSnapshotFileImpl(row_cnt, data_size, prepare_success, ctx);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ptr`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## R

### `READ`

```
            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_path...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Read`

```
            PersistResultHandler pm_handler(persistence_manager);
            PersistReadResult result = persistence_manager->GetObjCache(src_path);
 ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ReadFromFile`

```

void FileWorker::ReadFromFile(bool from_spill) {
    auto [defer_fn, read_path] = GetFilePathInner(from_spill);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ReadFromFileImpl`

```
    DeferFn defer_fn2([&]() { file_handle_ = nullptr; });
    ReadFromFileImpl(file_size, from_spill);
}
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ReadFromMmapImpl`

```
        }
        this->ReadFromMmapImpl(mmap_addr_, obj_addr_.part_size_);
    } else {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `RecoverableError`

```
            Status status = Status::FileNotFound(src_path);
            RecoverableError(status);
        }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Rename`

```
        // }
        VirtualStore::Rename(src_path, dest_path);
    } else {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `read_handle`

```

            auto [read_handle, read_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
            if (!read_open_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `read_open_status`

```

            auto [read_handle, read_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
            if (!read_open_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `read_path`

```

            std::string read_path = persistence_manager->GetObjPath(obj_addr.obj_key_);
            LOG_TRACE(fmt::format("READ: {} from {}", src_pat...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `read_status`

```
            auto buffer = std::make_unique<char[]>(file_size);
            auto [nread, read_status] = read_handle->Read(buffer.get(), file_size);

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `result`

```
import :logger;
import :persist_result_handler;
import :kv_code;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `ret`

```

        return all_save;
    } else {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `return`

```

        return all_save;
    } else {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `row_cnt`

```
                                   const FileWorkerSaveCtx &ctx,
                                   size_t row_cnt,
                                  ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Seek`

```

            auto seek_status = read_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `SetData`

```

void FileWorker::SetData(void *data) {
    if (data_ != nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `SetDataSize`

```

void FileWorker::SetDataSize(size_t size) { UnrecoverableError("Not implemented"); }

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `SnapshotDir`

```
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir(...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Status`

```

            Status write_status = write_handle->Append(buffer.get(), file_size);
            if (!write_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `StringTransform`

```
        std::string write_path = std::filesystem::path(*data_dir_) / write_dir / *file_name_;
        std::string tmp_write_path = std::filesystem::pa...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Sync`

```
        if (prepare_success) {
            file_handle_->Sync();
        }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `seek_status`

```

            auto seek_status = read_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `set`

```

            auto seek_status = read_handle->Seek(obj_addr.part_offset_);
            if (!seek_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `size`

```
                                   const FileWorkerSaveCtx &ctx,
                                   size_t row_cnt,
                                  ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `size_t`

```
                                   const FileWorkerSaveCtx &ctx,
                                   size_t row_cnt,
                                  ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `snapshot_dir`

```
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir(...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `snapshot_name`

```
                                   size_t data_size) {
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_d...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `snapshot_name_`

```
                                   size_t data_size) {
    std::string snapshot_name = table_snapshot_info->snapshot_name_;
    std::string snapshot_d...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `spill`

```

bool FileWorker::WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `src_path`

```
    std::string write_path = fmt::format("{}/{}", write_dir, *file_name_);
    std::string src_path = this->GetFilePath();

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `starts_with`

```

    bool tmpfile = data_dir_->starts_with(*temp_dir_ + "/import");
    if (persistence_manager_ != nullptr && !to_spill && !tmpfile) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `status`

```
import :defer_op;
import :status;
import :virtual_store;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `strerror`

```
        if (ret < 0) {
            UnrecoverableError(fmt::format("Mmap file {} failed. {}", read_path, strerror(errno)));
        }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `string`

```

FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `success`

```

        bool prepare_success = false;
        bool all_save = WriteSnapshotFileImpl(row_cnt, data_size, prepare_success, ctx);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## T

### `TableSnapshotInfo`

```

bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `table_snapshot_info`

```

bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `temp`

```
FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
                       std...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `temp_dir`

```
FileWorker::FileWorker(std::shared_ptr<std::string> data_dir,
                       std::shared_ptr<std::string> temp_dir,
                       std...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `temp_dir_`

```
                       PersistenceManager *persistence_manager)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), file_dir_(std::m...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `tmp_write_path`

```
        std::string write_path = std::filesystem::path(*data_dir_) / write_dir / *file_name_;
        std::string tmp_write_path = std::filesystem::pa...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `tmpfile`

```

    bool tmpfile = data_dir_->starts_with(*temp_dir_ + "/import");
    if (persistence_manager_ != nullptr && !to_spill && !tmpfile) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool FileWorker::WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `true`

```

        return true;
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (std::filesystem::path(*file_dir_).is_absolute()) {
        UnrecoverableError(fmt::format("File directory {} is an absolute path.", *file_dir_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `use_memory`

```
bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `use_object_cache`

```
    auto [defer_fn, read_path] = GetFilePathInner(from_spill);
    bool use_object_cache = !from_spill && persistence_manager_ != nullptr;
    size_t ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `utility`

```
import :file_worker;
import :utility;
import :infinity_exception;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## V

### `Valid`

```
            const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
            if (!obj_addr.Valid()) {
                LOG_INFO(fmt::format("...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `VirtualStore`

```

    if (!VirtualStore::Exists(write_dir)) {
        VirtualStore::MakeDirectory(write_dir);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `virtual_store`

```
import :status;
import :virtual_store;
import :persistence_manager;
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `void`

```

void FileWorker::ReadFromFile(bool from_spill) {
    auto [defer_fn, read_path] = GetFilePathInner(from_spill);
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `Write`

```

bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `WriteSnapshotFile`

```

bool FileWorker::WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                                   bool use_memory,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `WriteSnapshotFileImpl`

```
        bool prepare_success = false;
        bool all_save = WriteSnapshotFileImpl(row_cnt, data_size, prepare_success, ctx);
        if (prepare_suc...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `WriteToFile`

```

bool FileWorker::WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

        bool all_save = WriteToFileImpl(to_spill, prepare_success, ctx);
        if (prepare_success) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `was`

```
        // if (fs.Exists(dest_path)) {
        //     UnrecoverableError(fmt::format("File {} was already been created before.", dest_path));
        ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `will`

```
    if (data_ == nullptr) {
        UnrecoverableError("No data will be written.");
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `write_dir`

```
    std::string snapshot_dir = InfinityContext::instance().config()->SnapshotDir();
    std::string write_dir = std::filesystem::path(snapshot_dir) / ...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `write_handle`

```

            auto [write_handle, write_open_status] = VirtualStore::Open(write_path, FileAccessMode::kWrite);
            if (!write_open_status.ok())...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `write_open_status`

```

            auto [write_handle, write_open_status] = VirtualStore::Open(write_path, FileAccessMode::kWrite);
            if (!write_open_status.ok())...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `write_path`

```
    std::string write_dir = std::filesystem::path(snapshot_dir) / snapshot_name / *file_dir_;
    std::string write_path = fmt::format("{}/{}", write_...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `write_status`

```

            Status write_status = write_handle->Append(buffer.get(), file_size);
            if (!write_status.ok()) {
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `written`

```
    if (data_ == nullptr) {
        UnrecoverableError("No data will be written.");
    }
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
