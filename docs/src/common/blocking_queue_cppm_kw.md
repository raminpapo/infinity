# Keywords Index: blocking_queue.cppm

**Source:** `src/common/blocking_queue.cppm`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `allow_enqueue_`

```

    void NotAllowEnqueue() { allow_enqueue_ = false; }

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `atomic_bool`

```
protected:
    std::atomic_bool allow_enqueue_{true};
    mutable std::mutex queue_mutex_{};
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `BlockingQueue`

```
export template <typename T>
class BlockingQueue {
public:
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `begin`

```
            full_cv_.wait(lock, [&] { return queue_.size() + input_array.size() < capacity_; });
            queue_.insert(queue_.end(), input_array.b...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `blocking_queue`

```

export module infinity_core:blocking_queue;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `bool`

```

    bool Enqueue(const T &task) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `capacity`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `capacity_`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `chrono`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            bool ok = empty_cv_.wait_for(lock, std::chrono::milliseconds(wait_ms), [this]...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `class`

```
export template <typename T>
class BlockingQueue {
public:
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `clear`

```
            output_array.insert(output_array.end(), queue_.begin(), queue_.end());
            queue_.clear();
        }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `condition_variable`

```
    mutable std::mutex queue_mutex_{};
    std::condition_variable full_cv_{};
    std::condition_variable empty_cv_{};
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `const`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## D

### `DEFAULT_BLOCKING_QUEUE_SIZE`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Dequeue`

```

    void Dequeue(T &task) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `DequeueBulk`

```

    void DequeueBulk(std::list<T> &output_queue) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `DequeueReturn`

```

    T DequeueReturn() {
        std::unique_lock<std::mutex> lock(queue_mutex_);
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `default_values`

```

import :default_values;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `deque`

```

    void DequeueBulk(std::deque<T> &output_array) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## E

### `Empty`

```

    [[nodiscard]] bool Empty() const {
        std::lock_guard<std::mutex> lock(queue_mutex_);
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Enqueue`

```

    void NotAllowEnqueue() { allow_enqueue_ = false; }

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `EnqueueBulk`

```

    void EnqueueBulk(std::vector<T> &input_array) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `empty`

```
        }
        empty_cv_.notify_one();
        return true;
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `empty_cv_`

```
        }
        empty_cv_.notify_one();
        return true;
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `end`

```
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
    }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
    }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `explicit`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `export`

```

export module infinity_core:blocking_queue;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## F

### `false`

```

    void NotAllowEnqueue() { allow_enqueue_ = false; }

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `fmt`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `format`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `forward`

```
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
            queue_.push_back(std::forward<T>(task));
        }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `front`

```
            empty_cv_.wait(lock, [this] { return !queue_.empty(); });
            task = queue_.front();
            queue_.pop_front();
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `full_cv_`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
          ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        name_ = name;
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
#endif
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `ifdef`

```
        name_ = name;
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount(fmt::format("BlockingQueue: {}", name_));
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `import`

```

import :default_values;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `infinity`

```

export module infinity_core:blocking_queue;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:blocking_queue;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `input_array`

```

    void EnqueueBulk(std::vector<T> &input_array) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `input_queue`

```

    void EnqueueBulk(std::list<T> &input_queue) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `insert`

```
            full_cv_.wait(lock, [&] { return queue_.size() + input_array.size() < capacity_; });
            queue_.insert(queue_.end(), input_array.b...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `list`

```

    void EnqueueBulk(std::list<T> &input_queue) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `lock`

```

export module infinity_core:blocking_queue;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `lock_guard`

```
    [[nodiscard]] size_t Size() const {
        std::lock_guard<std::mutex> lock(queue_mutex_);
        return queue_.size();
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `milliseconds`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            bool ok = empty_cv_.wait_for(lock, std::chrono::milliseconds(wait_ms), [this]...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `module`

```

export module infinity_core:blocking_queue;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `move`

```
        empty_cv_.wait(lock, [this] { return !queue_.empty(); });
        T res = std::move(queue_.front());
        queue_.pop_front();
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `mutable`

```
    std::atomic_bool allow_enqueue_{true};
    mutable std::mutex queue_mutex_{};
    std::condition_variable full_cv_{};
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `mutex`

```

            std::unique_lock<std::mutex> lock(queue_mutex_);
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## N

### `NotAllowEnqueue`

```

    void NotAllowEnqueue() { allow_enqueue_ = false; }

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `name_`

```
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = name;
#ifde...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] size_t Size() const {
        std::lock_guard<std::mutex> lock(queue_mutex_);
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `notify_one`

```
        }
        empty_cv_.notify_one();
        return true;
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `output_array`

```

    void DequeueBulk(std::vector<T> &output_array) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `output_queue`

```

    void DequeueBulk(std::list<T> &output_queue) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `pop_front`

```
            task = queue_.front();
            queue_.pop_front();
        }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `protected`

```

protected:
    std::atomic_bool allow_enqueue_{true};
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `public`

```
class BlockingQueue {
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity)...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `push_back`

```
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
            queue_.push_back(task);
        }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## Q

### `queue_`

```

    void NotAllowEnqueue() { allow_enqueue_ = false; }

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `queue_mutex_`

```

            std::unique_lock<std::mutex> lock(queue_mutex_);
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `return`

```
            if (!allow_enqueue_) {
                return false;
            }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `Size`

```

    [[nodiscard]] size_t Size() const {
        std::lock_guard<std::mutex> lock(queue_mutex_);
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `size`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `size_t`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `splice`

```
            full_cv_.wait(lock, [&] { return queue_.size() + input_queue.size() < capacity_; });
            queue_.splice(queue_.end(), input_queue);...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `string`

```
public:
    explicit BlockingQueue(const std::string &name, size_t capacity = DEFAULT_BLOCKING_QUEUE_SIZE) : capacity_(capacity) {
        name_ = nam...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `swap`

```
            empty_cv_.wait(lock, [this] { return !queue_.empty(); });
            output_array.swap(queue_);
            //            output_array.in...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `TryDequeue`

```

    bool TryDequeue(T &task) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `TryDequeueBulk`

```

    bool TryDequeueBulk(std::vector<T> &output_array) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `TryDequeueBulkWait`

```

    bool TryDequeueBulkWait(std::vector<T> &output_array, size_t wait_ms) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `TryEnqueue`

```

    bool TryEnqueue(T &&task) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `task`

```

    bool Enqueue(const T &task) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `template`

```

export template <typename T>
class BlockingQueue {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `true`

```
        empty_cv_.notify_one();
        return true;
    }
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `typename`

```

export template <typename T>
class BlockingQueue {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `unique_lock`

```

            std::unique_lock<std::mutex> lock(queue_mutex_);
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `vector`

```

    void EnqueueBulk(std::vector<T> &input_array) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `void`

```

    void NotAllowEnqueue() { allow_enqueue_ = false; }

```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `wait`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            full_cv_.wait(lock, [this] { return queue_.size() < capacity_; });
          ...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `wait_for`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            bool ok = empty_cv_.wait_for(lock, std::chrono::milliseconds(wait_ms), [this]...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `wait_ms`

```

    bool TryDequeueBulkWait(std::vector<T> &output_array, size_t wait_ms) {
        {
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blocking_queue_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blocking_queue_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
