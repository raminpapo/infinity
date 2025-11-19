# Keywords Index: bottom_executor.cppm

**Source:** `src/storage/wal/bottom_executor.cppm`
**Total Keywords:** 101

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `atomic`

```
private:
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `BlockingQueue`

```
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
    std::vector<std::thread> executors_...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `BottomExecutor`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `blocking_queue`

```

import :blocking_queue;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `bool`

```
private:
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `bottom_executor`

```

export module infinity_core:bottom_executor;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `class`

```

class NewTxn;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `cnt_`

```

    size_t cnt_{0};
    std::mutex mutex_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `condition_variable`

```
    std::mutex mutex_{};
    std::condition_variable cv_{};
};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `cv_`

```
    std::mutex mutex_{};
    std::condition_variable cv_{};
};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `executes`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `executor_size`

```

    void Start(size_t executor_size);
    void Stop();
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `executors_`

```
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
    std::vector<std::thread> executors_{};

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `export`

```

export module infinity_core:bottom_executor;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## H

### `has`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `import`

```

import :blocking_queue;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `infinity`

```

export module infinity_core:bottom_executor;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bottom_executor;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `module`

```

export module infinity_core:bottom_executor;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `mutex`

```
    size_t cnt_{0};
    std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `mutex_`

```
    size_t cnt_{0};
    std::mutex mutex_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## N

### `NewTxn`

```

class NewTxn;

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `orderly`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## P

### `Process`

```
private:
    void Process();

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `pool`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `private`

```

private:
    void Process();
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `public`

```
export class BottomExecutor {
public:
    BottomExecutor();
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `running_`

```
private:
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `Start`

```

    void Start(size_t executor_size);
    void Stop();
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `Stop`

```
    void Start(size_t executor_size);
    void Stop();

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `Submit`

```

    void Submit(NewTxn *txn);

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `same`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `shared_ptr`

```
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
    std::vector<std::thread> executors_...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `size_t`

```

    void Start(size_t executor_size);
    void Stop();
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `std`

```
private:
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## T

### `table`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `thread`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `threads`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `transactions`

```

// BottomExecutor has a pool of threads, and executes transactions of a same table with the same thread orderly.
export class BottomExecutor {
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `true`

```
private:
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `txn`

```

    void Submit(NewTxn *txn);

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `txn_queues_`

```
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
    std::vector<std::thread> executors_...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `vector`

```
    std::atomic<bool> running_{true};
    std::vector<std::shared_ptr<BlockingQueue<NewTxn *>>> txn_queues_{};
    std::vector<std::thread> executors_...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `virtual`

```
    BottomExecutor();
    virtual ~BottomExecutor();

```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `void`

```

    void Start(size_t executor_size);
    void Stop();
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bottom_executor_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
