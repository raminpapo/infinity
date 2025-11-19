# Keywords Index: object_storage_process.cppm

**Source:** `src/storage/io/object_storage_process.cppm`
**Total Keywords:** 99

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `atomic`

```

    std::atomic<u64> task_count_{};

```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `BaseObjectStorageTask`

```
public:
    void Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task);

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `BlockingQueue`

```
private:
    BlockingQueue<std::shared_ptr<BaseObjectStorageTask>> task_queue_{"ObjectStorageProcess"};

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `blocking_queue`

```

import :blocking_queue;
import :object_storage_task;
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `class`

```

export class ObjectStorageProcess {
public:
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `const`

```
    void Stop();
    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("ObjectStorageProcess");
#endif
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("ObjectStorageProcess");
#endif
    }
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `explicit`

```
public:
    explicit ObjectStorageProcess() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `export`

```

export module infinity_core:object_storage_process;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ObjectStorageProcess");
#endif
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit ObjectStorageProcess() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ObjectStorageProcess");
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ObjectStorageProcess");
#endif
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `ifdef`

```
    explicit ObjectStorageProcess() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ObjectStorageProcess");
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `import`

```

import :blocking_queue;
import :object_storage_task;
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `infinity`

```

export module infinity_core:object_storage_process;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:object_storage_process;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `module`

```

export module infinity_core:object_storage_process;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `mutable`

```

    mutable std::mutex task_mutex_;
    std::string task_text_;
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `mutex`

```

    mutable std::mutex task_mutex_;
    std::string task_text_;
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## O

### `ObjectStorageProcess`

```

export class ObjectStorageProcess {
public:
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `object_storage_process`

```

export module infinity_core:object_storage_process;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `object_storage_task`

```
import :blocking_queue;
import :object_storage_task;

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## P

### `Process`

```

export class ObjectStorageProcess {
public:
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `private`

```

private:
    void Process();
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `processor_thread_`

```

    std::thread processor_thread_{};

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `public`

```
export class ObjectStorageProcess {
public:
    explicit ObjectStorageProcess() {
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## R

### `RunningTaskCount`

```
    void Stop();
    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `return`

```
    void Stop();
    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Start`

```

    void Start();
    void Stop();
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Stop`

```
    void Start();
    void Stop();
    u64 RunningTaskCount() const { return task_count_; }
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `Submit`

```
public:
    void Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task);

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `shared_ptr`

```
public:
    void Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task);

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `std`

```
public:
    void Submit(std::shared_ptr<BaseObjectStorageTask> object_storage_task);

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `string`

```
    mutable std::mutex task_mutex_;
    std::string task_text_;
};
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## T

### `task_count_`

```
    void Stop();
    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `task_mutex_`

```

    mutable std::mutex task_mutex_;
    std::string task_text_;
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `task_queue_`

```
private:
    BlockingQueue<std::shared_ptr<BaseObjectStorageTask>> task_queue_{"ObjectStorageProcess"};

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `task_text_`

```
    mutable std::mutex task_mutex_;
    std::string task_text_;
};
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `thread`

```

    std::thread processor_thread_{};

```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `u64`

```
    void Stop();
    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `void`

```

    void Start();
    void Stop();
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](object_storage_process_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](object_storage_process_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
