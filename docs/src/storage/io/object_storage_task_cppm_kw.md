# Keywords Index: object_storage_task.cppm

**Source:** `src/storage/io/object_storage_task.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `BaseObjectStorageTask`

```

export struct BaseObjectStorageTask {
    BaseObjectStorageTask(ObjectStorageTaskType type) : type_(type) {}
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `bool`

```

    bool complete_{false};
    std::mutex mutex_{};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Complete`

```

    void Complete() {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `CopyTask`

```

export struct CopyTask final : public BaseObjectStorageTask {
    CopyTask(const std::string &_src_object_name, const std::string &_dst_object_name)
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `class`

```

export enum class ObjectStorageTaskType {
    kInvalid,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `complete_`

```

    bool complete_{false};
    std::mutex mutex_{};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `condition_variable`

```
    std::mutex mutex_{};
    std::condition_variable cv_{};

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `const`

```

    virtual std::string ToString() const = 0;
};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `cv_`

```
    std::mutex mutex_{};
    std::condition_variable cv_{};

```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## D

### `Download`

```
    kInvalid,
    kDownload,
    kUpload,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `DownloadTask`

```

export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Drop`

```
    kStopProcessor,
    kLocalDrop,
};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `default`

```

    virtual ~BaseObjectStorageTask() = default;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `drop_path`

```
export struct LocalDropTask final : public BaseObjectStorageTask {
    LocalDropTask(std::string drop_path) : BaseObjectStorageTask(ObjectStorageTaskT...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `drop_path_`

```
export struct LocalDropTask final : public BaseObjectStorageTask {
    LocalDropTask(std::string drop_path) : BaseObjectStorageTask(ObjectStorageTaskT...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `dst_object_name`

```
export struct CopyTask final : public BaseObjectStorageTask {
    CopyTask(const std::string &_src_object_name, const std::string &_dst_object_name)
 ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `enum`

```

export enum class ObjectStorageTaskType {
    kInvalid,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `export`

```

export module infinity_core:object_storage_task;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## F

### `false`

```

    bool complete_{false};
    std::mutex mutex_{};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `file_dir`

```
export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
    ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `final`

```

export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `import`

```

import std;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `infinity`

```

export module infinity_core:object_storage_task;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:object_storage_task;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Local`

```
    kStopProcessor,
    kLocalDrop,
};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `LocalDropTask`

```

export struct LocalDropTask final : public BaseObjectStorageTask {
    LocalDropTask(std::string drop_path) : BaseObjectStorageTask(ObjectStorageTask...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `locker`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `module`

```

export module infinity_core:object_storage_task;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `mutex`

```
    bool complete_{false};
    std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `mutex_`

```
    bool complete_{false};
    std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `notify_one`

```
        complete_ = true;
        cv_.notify_one();
    }
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## O

### `ObjectStorageTaskType`

```

export enum class ObjectStorageTaskType {
    kInvalid,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `object_name`

```
export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
    ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `object_storage_task`

```

export module infinity_core:object_storage_task;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `processor`

```

    std::string ToString() const final { return "Stop processor"; }
};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `public`

```

export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## R

### `Remove`

```
    kCopy,
    kRemove,
    kStopProcessor,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `RemoveTask`

```

export struct RemoveTask final : public BaseObjectStorageTask {
    RemoveTask(const std::string &_object_name) : BaseObjectStorageTask(ObjectStorage...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `return`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Stop`

```
    kRemove,
    kStopProcessor,
    kLocalDrop,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `StopObjectStorageProcessTask`

```

export struct StopObjectStorageProcessTask final : public BaseObjectStorageTask {
    StopObjectStorageProcessTask() : BaseObjectStorageTask(ObjectSt...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `src_object_name`

```
export struct CopyTask final : public BaseObjectStorageTask {
    CopyTask(const std::string &_src_object_name, const std::string &_dst_object_name)
 ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `string`

```

    virtual std::string ToString() const = 0;
};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `struct`

```

export struct BaseObjectStorageTask {
    BaseObjectStorageTask(ObjectStorageTaskType type) : type_(type) {}
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## T

### `Task`

```

export enum class ObjectStorageTaskType {
    kInvalid,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `ToString`

```

    virtual std::string ToString() const = 0;
};
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `true`

```
        std::unique_lock<std::mutex> locker(mutex_);
        complete_ = true;
        cv_.notify_one();
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `type`

```
export struct BaseObjectStorageTask {
    BaseObjectStorageTask(ObjectStorageTaskType type) : type_(type) {}

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `type_`

```
export struct BaseObjectStorageTask {
    BaseObjectStorageTask(ObjectStorageTaskType type) : type_(type) {}

```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `UploadTask`

```

export struct UploadTask final : public BaseObjectStorageTask {
    UploadTask(const std::string &_file_dir, const std::string &_object_name)
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `unique_lock`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `virtual`

```

    virtual ~BaseObjectStorageTask() = default;

```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `void`

```

    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `Wait`

```

    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `wait`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


## _

### `_dst_object_name`

```
export struct CopyTask final : public BaseObjectStorageTask {
    CopyTask(const std::string &_src_object_name, const std::string &_dst_object_name)
 ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `_file_dir`

```
export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
    ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `_object_name`

```
export struct DownloadTask final : public BaseObjectStorageTask {
    DownloadTask(const std::string &_file_dir, const std::string &_object_name)
    ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)

### `_src_object_name`

```
export struct CopyTask final : public BaseObjectStorageTask {
    CopyTask(const std::string &_src_object_name, const std::string &_dst_object_name)
 ...
```

[↑ Back to docs](object_storage_task_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
