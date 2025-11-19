# Keywords Index: compaction_process.cppm

**Source:** `src/storage/bg_task/compaction_process.cppm`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Add`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `AddTestCommand`

```

    void AddTestCommand(BGTaskType type, const std::string &command) { test_commander_.Add(type, command); }

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `atomic`

```

    std::atomic<u64> task_count_{};

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `auto`

```
        std::lock_guard<std::mutex> lock(mtx_);
        auto iter = test_commands_.find(type);
        if (iter != test_commands_.end()) {
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `BGTask`

```
class NewTxn;
class BGTask;
class TableMeta;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `BGTaskType`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `BlockingQueue`

```
private:
    BlockingQueue<std::shared_ptr<BGTask>> task_queue_{"CompactionProcessor"};

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `bg_task`

```

import :bg_task_type;
import :blocking_queue;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `bg_task_type`

```

import :bg_task_type;
import :blocking_queue;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `blocking_queue`

```
import :bg_task_type;
import :blocking_queue;
import :status;
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Check`

```

    std::optional<std::string> Check(BGTaskType type) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `CompactionProcessor`

```

export class CompactionProcessor {
public:
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `class`

```

class NewTxn;
class BGTask;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `command`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `compaction_process`

```

export module infinity_core:compaction_process;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `const`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## D

### `db_name`

```

    Status NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `end`

```
        auto iter = test_commands_.find(type);
        if (iter != test_commands_.end()) {
            std::string res = iter->second;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `erase`

```
            std::string res = iter->second;
            test_commands_.erase(iter);
            return res;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `export`

```

export module infinity_core:compaction_process;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `find`

```
        std::lock_guard<std::mutex> lock(mtx_);
        auto iter = test_commands_.find(type);
        if (iter != test_commands_.end()) {
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## G

### `GetCompactableSegments`

```

    std::vector<SegmentID> GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `import`

```

import :bg_task_type;
import :blocking_queue;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `infinity`

```

export module infinity_core:compaction_process;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:compaction_process;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `iter`

```
        std::lock_guard<std::mutex> lock(mtx_);
        auto iter = test_commands_.find(type);
        if (iter != test_commands_.end()) {
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `lock`

```
import :bg_task_type;
import :blocking_queue;
import :status;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `lock_guard`

```
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
        test_commands_[type] = command;
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `module`

```

export module infinity_core:compaction_process;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `mtx_`

```
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
        test_commands_[type] = command;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `mutex`

```
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
        test_commands_[type] = command;
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## N

### `NewManualCompact`

```

    Status NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `NewNotifyCompact`

```
private:
    void NewNotifyCompact();

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `NewTxn`

```

class NewTxn;
class BGTask;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `new_txn`

```

    Status NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `nullopt`

```
        }
        return std::nullopt;
    }
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `optional`

```

    std::optional<std::string> Check(BGTaskType type) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## P

### `Process`

```

export class CompactionProcessor {
public:
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `private`

```

private:
    std::unordered_map<BGTaskType, std::string> test_commands_;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `processor_thread_`

```

    std::thread processor_thread_{};

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `public`

```
class TestCommander {
public:
    void Add(BGTaskType type, const std::string &command) {
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## R

### `RunningTaskCount`

```

    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `return`

```
            test_commands_.erase(iter);
            return res;
        }
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `SegmentID`

```

    std::vector<SegmentID> GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Start`

```

    void Start();

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Status`

```

    Status NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Stop`

```

    void Stop();

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `Submit`

```

    void Submit(const std::shared_ptr<BGTask> &bg_task);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `second`

```
        if (iter != test_commands_.end()) {
            std::string res = iter->second;
            test_commands_.erase(iter);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `segment_ids`

```

    std::vector<SegmentID> GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `shared_ptr`

```

    void Submit(const std::shared_ptr<BGTask> &bg_task);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `status`

```
import :blocking_queue;
import :status;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `std`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `string`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## T

### `TableMeta`

```
class BGTask;
class TableMeta;

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `TestCommander`

```

class TestCommander {
public:
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `table_meta`

```

    std::vector<SegmentID> GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `table_name`

```

    Status NewManualCompact(NewTxn *new_txn, const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `task_count_`

```

    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `task_queue_`

```
private:
    BlockingQueue<std::shared_ptr<BGTask>> task_queue_{"CompactionProcessor"};

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `test_commander_`

```

    void AddTestCommand(BGTaskType type, const std::string &command) { test_commander_.Add(type, command); }

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `test_commands_`

```
        std::lock_guard<std::mutex> lock(mtx_);
        test_commands_[type] = command;
    }
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `thread`

```

    std::thread processor_thread_{};

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `type`

```

import :bg_task_type;
import :blocking_queue;
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `u64`

```

    u64 RunningTaskCount() const { return task_count_; }

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `unordered_map`

```
private:
    std::unordered_map<BGTaskType, std::string> test_commands_;
    std::mutex mtx_;
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `vector`

```

    std::vector<SegmentID> GetCompactableSegments(TableMeta &table_meta, const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `void`

```
public:
    void Add(BGTaskType type, const std::string &command) {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compaction_process_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compaction_process_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
