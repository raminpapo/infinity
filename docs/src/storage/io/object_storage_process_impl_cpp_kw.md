# Keywords Index: object_storage_process_impl.cpp

**Source:** `src/storage/io/object_storage_process_impl.cpp`
**Total Keywords:** 168

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `auto`

```
    LOG_INFO("Object storage processor is stopping.");
    auto stop_task = std::make_shared<StopObjectStorageProcessTask>();
    task_queue_.Enqueue(...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `BaseObjectStorageTask`

```

void ObjectStorageProcess::Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task) {
    ++task_count_;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `blocking_queue`

```
import :logger;
import :blocking_queue;
import :infinity_exception;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `bool`

```
void ObjectStorageProcess::Process() {
    bool running{true};
    std::deque<std::shared_ptr<BaseObjectStorageTask>> tasks;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `break`

```
                    running = false;
                    break;
                }
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `bucket_`

```
                    assert(download_task != nullptr);
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_tas...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Complete`

```
            task_text_.clear();
            object_storage_task->Complete();
        }
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `CopyObject`

```
                    assert(copy_task != nullptr);
                    VirtualStore::s3_client_->CopyObject(VirtualStore::bucket_,
                    ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `CopyTask`

```
                    LOG_TRACE("Copy task");
                    auto *copy_task = static_cast<CopyTask *>(object_storage_task.get());
                ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `case`

```
            switch (object_storage_task->type_) {
                case ObjectStorageTaskType::kStopProcessor: {
                    LOG_INFO("Stop the...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `clear`

```
            }
            task_text_.clear();
            object_storage_task->Complete();
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `const`

```
        task_queue_.DequeueBulk(tasks);
        for (const auto &object_storage_task : tasks) {
            switch (object_storage_task->type_) {
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `copy_task`

```
                    LOG_TRACE("Copy task");
                    auto *copy_task = static_cast<CopyTask *>(object_storage_task.get());
                ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## D

### `DequeueBulk`

```
    while (running) {
        task_queue_.DequeueBulk(tasks);
        for (const auto &object_storage_task : tasks) {
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Download`

```
                }
                case ObjectStorageTaskType::kDownload: {
                    LOG_TRACE("Download task");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `DownloadObject`

```
                    assert(download_task != nullptr);
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_tas...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `DownloadTask`

```
                    LOG_TRACE("Download task");
                    auto *download_task = static_cast<DownloadTask *>(object_storage_task.get());
    ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError(fmt::format("Invalid object storage: {}", static_cast<u8>(object_s...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `deque`

```
    bool running{true};
    std::deque<std::shared_ptr<BaseObjectStorageTask>> tasks;
    while (running) {
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `done`

```
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_task->object_name, download_task->file_dir);
            ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `download_task`

```
                    LOG_TRACE("Download task");
                    auto *download_task = static_cast<DownloadTask *>(object_storage_task.get());
    ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `drop`

```
                case ObjectStorageTaskType::kLocalDrop: {
                    LOG_TRACE("Local drop task");
                    auto *local_drop_task ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `drop_path_`

```
                    auto *local_drop_task = static_cast<LocalDropTask *>(object_storage_task.get());
                    bool removed = fs::remove(loc...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `dst_object_name`

```
                                                         VirtualStore::bucket_,
                                                         copy_task->ds...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## E

### `Enqueue`

```
    auto stop_task = std::make_shared<StopObjectStorageProcessTask>();
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## F

### `failed`

```
                    if (!removed) {
                        LOG_WARN(fmt::format("ObjectStorageProcess::Process failed to remove file: {}", local_drop...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `false`

```
                    }
                    running = false;
                    break;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `file_dir`

```
                    assert(download_task != nullptr);
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_tas...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `fmt`

```
                    if (!removed) {
                        LOG_WARN(fmt::format("ObjectStorageProcess::Process failed to remove file: {}", local_drop...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `format`

```
                    if (!removed) {
                        LOG_WARN(fmt::format("ObjectStorageProcess::Process failed to remove file: {}", local_drop...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## G

### `get`

```
                    LOG_TRACE("Download task");
                    auto *download_task = static_cast<DownloadTask *>(object_storage_task.get());
    ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Invalid`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid object storage: {}", static_cast<u8>(object_storage_task->type_...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `import`

```

import :object_storage_process;
import :object_storage_task;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:object_storage_process.impl;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:object_storage_process.impl;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `infinity_exception`

```
import :blocking_queue;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    LOG_INFO("Object storage processor is stopped.");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `LOG_INFO`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Object storage processor is started.");
}
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `LOG_TRACE`

```
                case ObjectStorageTaskType::kDownload: {
                    LOG_TRACE("Download task");
                    auto *download_task = sta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `LOG_WARN`

```
                    if (!removed) {
                        LOG_WARN(fmt::format("ObjectStorageProcess::Process failed to remove file: {}", local_drop...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Local`

```
                }
                case ObjectStorageTaskType::kLocalDrop: {
                    LOG_TRACE("Local drop task");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `LocalDropTask`

```
                    LOG_TRACE("Local drop task");
                    auto *local_drop_task = static_cast<LocalDropTask *>(object_storage_task.get());...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `local_drop_task`

```
                    LOG_TRACE("Local drop task");
                    auto *local_drop_task = static_cast<LocalDropTask *>(object_storage_task.get());...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `locker`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = object_storage_ta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `logger`

```
import :object_storage_task;
import :logger;
import :blocking_queue;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## M

### `make_shared`

```
    LOG_INFO("Object storage processor is stopping.");
    auto stop_task = std::make_shared<StopObjectStorageProcessTask>();
    task_queue_.Enqueue(...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `move`

```
    ++task_count_;
    task_queue_.Enqueue(std::move(object_storage_task));
}
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `mutex`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = object_storage_ta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## N

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `nullptr`

```
                    auto *download_task = static_cast<DownloadTask *>(object_storage_task.get());
                    assert(download_task != nullptr)...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## O

### `Object`

```

void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `ObjectStorageProcess`

```

void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `ObjectStorageTaskType`

```
            switch (object_storage_task->type_) {
                case ObjectStorageTaskType::kStopProcessor: {
                    LOG_INFO("Stop the...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `object`

```

module infinity_core:object_storage_process.impl;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `object_name`

```
                    assert(download_task != nullptr);
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_tas...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `object_storage_process`

```

module infinity_core:object_storage_process.impl;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `object_storage_task`

```
import :object_storage_process;
import :object_storage_task;
import :logger;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## P

### `Process`

```

void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `processor`

```
void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Object storage processor is started.");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `processor_thread_`

```
void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Object storage processor is started.");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## R

### `Remove`

```
                }
                case ObjectStorageTaskType::kRemove: {
                    LOG_TRACE("Remove task");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `RemoveObject`

```
                    assert(remove_task != nullptr);
                    VirtualStore::s3_client_->RemoveObject(VirtualStore::bucket_, remove_task->obj...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `RemoveTask`

```
                    LOG_TRACE("Remove task");
                    auto *remove_task = static_cast<RemoveTask *>(object_storage_task.get());
          ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `remove`

```
                    LOG_TRACE("Remove task");
                    auto *remove_task = static_cast<RemoveTask *>(object_storage_task.get());
          ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `remove_task`

```
                    LOG_TRACE("Remove task");
                    auto *remove_task = static_cast<RemoveTask *>(object_storage_task.get());
          ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `removed`

```
                    auto *local_drop_task = static_cast<LocalDropTask *>(object_storage_task.get());
                    bool removed = fs::remove(loc...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `running`

```
void ObjectStorageProcess::Process() {
    bool running{true};
    std::deque<std::shared_ptr<BaseObjectStorageTask>> tasks;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Start`

```

void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Stop`

```

void ObjectStorageProcess::Stop() {
    LOG_INFO("Object storage processor is stopping.");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `StopObjectStorageProcessTask`

```
    LOG_INFO("Object storage processor is stopping.");
    auto stop_task = std::make_shared<StopObjectStorageProcessTask>();
    task_queue_.Enqueue(...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Submit`

```

void ObjectStorageProcess::Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task) {
    ++task_count_;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `s3_client_`

```
                    assert(download_task != nullptr);
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_tas...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `shared_ptr`

```

void ObjectStorageProcess::Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task) {
    ++task_count_;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `size`

```
        }
        task_count_ -= tasks.size();
        tasks.clear();
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `src_object_name`

```
                    VirtualStore::s3_client_->CopyObject(VirtualStore::bucket_,
                                                         copy_task->sr...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `started`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Object storage processor is started.");
}
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `static_cast`

```
                    LOG_TRACE("Download task");
                    auto *download_task = static_cast<DownloadTask *>(object_storage_task.get());
    ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Object storage processor is stopping.");
    auto stop_task = std::make_shared<StopObjectStorageProcessTask>();
    task_queue_.Enqueue(...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `stopped`

```
    processor_thread_.join();
    LOG_INFO("Object storage processor is stopped.");
}
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `stopping`

```
void ObjectStorageProcess::Stop() {
    LOG_INFO("Object storage processor is stopping.");
    auto stop_task = std::make_shared<StopObjectStorageProc...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `storage`

```

module infinity_core:object_storage_process.impl;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `switch`

```
        for (const auto &object_storage_task : tasks) {
            switch (object_storage_task->type_) {
                case ObjectStorageTaskType::...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## T

### `ToString`

```
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = object_storage_task->ToString();
      ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `task`

```
import :object_storage_process;
import :object_storage_task;
import :logger;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `task_count_`

```
void ObjectStorageProcess::Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task) {
    ++task_count_;
    task_queue_.Enqueue(std::move(o...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `task_mutex_`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = object_storage_ta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `task_queue_`

```
    auto stop_task = std::make_shared<StopObjectStorageProcessTask>();
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `task_text_`

```
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = object_storage_task->ToString();
      ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `tasks`

```
    bool running{true};
    std::deque<std::shared_ptr<BaseObjectStorageTask>> tasks;
    while (running) {
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `thread`

```
void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Object storage processor is started.");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `true`

```
void ObjectStorageProcess::Process() {
    bool running{true};
    std::deque<std::shared_ptr<BaseObjectStorageTask>> tasks;
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `type_`

```
        for (const auto &object_storage_task : tasks) {
            switch (object_storage_task->type_) {
                case ObjectStorageTaskType::...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `UnrecoverableError`

```
                default: {
                    UnrecoverableError(fmt::format("Invalid object storage: {}", static_cast<u8>(object_storage_task->type_...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Upload`

```
                }
                case ObjectStorageTaskType::kUpload: {
                    LOG_TRACE("Upload task");
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `UploadObject`

```
                    assert(upload_task != nullptr);
                    VirtualStore::s3_client_->UploadObject(VirtualStore::bucket_, upload_task->obj...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `UploadTask`

```
                    LOG_TRACE("Upload task");
                    auto *upload_task = static_cast<UploadTask *>(object_storage_task.get());
          ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `unique_lock`

```
                    {
                        std::unique_lock<std::mutex> locker(task_mutex_);
                        task_text_ = object_storage_ta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `upload_task`

```
                    LOG_TRACE("Upload task");
                    auto *upload_task = static_cast<UploadTask *>(object_storage_task.get());
          ...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `VirtualStore`

```
                    assert(download_task != nullptr);
                    VirtualStore::s3_client_->DownloadObject(VirtualStore::bucket_, download_tas...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;

```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `void`

```

void ObjectStorageProcess::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `Wait`

```
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `while`

```
    std::deque<std::shared_ptr<BaseObjectStorageTask>> tasks;
    while (running) {
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
