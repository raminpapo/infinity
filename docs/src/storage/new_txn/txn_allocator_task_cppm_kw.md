# Keywords Index: txn_allocator_task.cppm

**Source:** `src/storage/new_txn/txn_allocator_task.cppm`
**Total Keywords:** 95

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `bool`

```
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `Complete`

```

    void Complete() {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `complete_`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `condition_variable`

```
    std::mutex mutex_{};
    std::condition_variable cv_{};
};
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `const`

```

    bool IsStopTask() const { return stop_task_; }
    NewTxn *txn_ptr() const { return new_txn_; }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `cv_`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `export`

```

export module infinity_core:txn_allocator_task;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## F

### `false`

```
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `IsStopTask`

```

    bool IsStopTask() const { return stop_task_; }
    NewTxn *txn_ptr() const { return new_txn_; }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `import`

```

import :status;
import :new_txn;
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `infinity`

```

export module infinity_core:txn_allocator_task;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:txn_allocator_task;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `locker`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `module`

```

export module infinity_core:txn_allocator_task;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `mutex`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `mutex_`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## N

### `NewTxn`

```
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `new_txn`

```
import :status;
import :new_txn;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `new_txn_`

```
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `notify_one`

```
        complete_ = true;
        cv_.notify_one();
    }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `private`

```

private:
    NewTxn *new_txn_{};
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `public`

```
export struct TxnAllocatorTask {
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `return`

```

    bool IsStopTask() const { return stop_task_; }
    NewTxn *txn_ptr() const { return new_txn_; }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `Status`

```

    Status status_{};

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `status`

```

import :status;
import :new_txn;
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `status_`

```

    Status status_{};

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `std`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `stop_task`

```
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `stop_task_`

```
public:
    TxnAllocatorTask(NewTxn *txn, bool stop_task = false) : new_txn_(txn), stop_task_(stop_task) {}

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `struct`

```

export struct TxnAllocatorTask {
public:
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## T

### `TxnAllocatorTask`

```

export struct TxnAllocatorTask {
public:
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `true`

```
        std::unique_lock<std::mutex> locker(mutex_);
        complete_ = true;
        cv_.notify_one();
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `txn`

```

export module infinity_core:txn_allocator_task;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `txn_allocator_task`

```

export module infinity_core:txn_allocator_task;

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `txn_ptr`

```
    bool IsStopTask() const { return stop_task_; }
    NewTxn *txn_ptr() const { return new_txn_; }

```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `unique_lock`

```
    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `void`

```

    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `Wait`

```

    void Wait() {
        std::unique_lock<std::mutex> locker(mutex_);
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `wait`

```
        std::unique_lock<std::mutex> locker(mutex_);
        cv_.wait(locker, [this] { return complete_; });
    }
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_task_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
