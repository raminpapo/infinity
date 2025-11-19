# Keywords Index: bottom_executor_impl.cpp

**Source:** `src/storage/wal/bottom_executor_impl.cpp`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `auto`

```
        std::shared_ptr<BlockingQueue<NewTxn *>> queue = txn_queues_.back();
        auto executor = [&, queue] {
            std::deque<NewTxn *> txn...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `BlockingQueue`

```
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `BottomExecutor`

```

BottomExecutor::BottomExecutor() = default;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `back`

```
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `blocking_queue`

```
import :crc;
import :blocking_queue;
import :new_txn;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `bottom`

```

module infinity_core:bottom_executor.impl;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `bottom_executor`

```

module infinity_core:bottom_executor.impl;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `CRC32IEEE`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `CommitBottom`

```
                    if (txn_state == TxnState::kCommitting) {
                        txn->CommitBottom();
                    }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `char`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `checksum`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `clear`

```
                }
                txns.clear();
            }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `const`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `crc`

```
import :bottom_executor;
import :crc;
import :blocking_queue;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## D

### `DequeueBulk`

```
            while (true) {
                queue->DequeueBulk(txns);
                size_t txns_size = txns.size();
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `data`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `default`

```

BottomExecutor::BottomExecutor() = default;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `deque`

```
        auto executor = [&, queue] {
            std::deque<NewTxn *> txns;
            while (true) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## E

### `Enqueue`

```
    for (size_t i = 0; i < num_workers; ++i) {
        txn_queues_[i]->Enqueue(nullptr);
    }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `emplace_back`

```
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `executor`

```

module infinity_core:bottom_executor.impl;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `executor_size`

```

void BottomExecutor::Start(size_t executor_size) {
    for (size_t i = 0; i < executor_size; ++i) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `executors_`

```
        auto thr = std::thread(executor);
        executors_.emplace_back(std::move(thr));
    }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `fmt`

```
    for (size_t i = 0; i < executor_size; ++i) {
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_ba...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `format`

```
    for (size_t i = 0; i < executor_size; ++i) {
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_ba...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## G

### `GetTableIdStr`

```
void BottomExecutor::Submit(NewTxn *txn) {
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `GetTxnState`

```
                    }
                    TxnState txn_state = txn->GetTxnState();
                    if (txn_state == TxnState::kCommitting) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `idx`

```
                size_t txns_size = txns.size();
                for (size_t txn_idx = 0; txn_idx < txns_size; ++txn_idx) {
                    NewTxn ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `import`

```

import :bottom_executor;
import :crc;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bottom_executor.impl;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bottom_executor.impl;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## J

### `join`

```
    for (size_t i = 0; i < num_workers; ++i) {
        executors_[i].join();
    }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `LOG_INFO`

```
                        // Stop signal
                        LOG_INFO("Stop a bottom executor");
                        return;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `logger`

```
import :txn_state;
import :logger;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## M

### `make_shared`

```
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `module`

```

module infinity_core:bottom_executor.impl;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `move`

```
        auto thr = std::thread(executor);
        executors_.emplace_back(std::move(thr));
    }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## N

### `NewTxn`

```
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `new_txn`

```
import :blocking_queue;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `nullptr`

```
                    NewTxn *txn = txns[txn_idx];
                    if (txn == nullptr) {
                        // Stop signal
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `num_workers`

```
void BottomExecutor::Stop() {
    size_t num_workers = executors_.size();
    for (size_t i = 0; i < num_workers; ++i) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## Q

### `queue`

```
import :crc;
import :blocking_queue;
import :new_txn;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `return`

```
                        LOG_INFO("Stop a bottom executor");
                        return;
                    }
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `Start`

```

void BottomExecutor::Start(size_t executor_size) {
    for (size_t i = 0; i < executor_size; ++i) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `Stop`

```
                    if (txn == nullptr) {
                        // Stop signal
                        LOG_INFO("Stop a bottom executor");
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `Submit`

```

void BottomExecutor::Submit(NewTxn *txn) {
    std::string table_id_str = txn->GetTableIdStr();
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `shared_ptr`

```
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name));
        std::shared_ptr<BlockingQueue<NewTxn *>> queue = txn_queues...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `signal`

```
                    if (txn == nullptr) {
                        // Stop signal
                        LOG_INFO("Stop a bottom executor");
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `size`

```

void BottomExecutor::Start(size_t executor_size) {
    for (size_t i = 0; i < executor_size; ++i) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `size_t`

```

void BottomExecutor::Start(size_t executor_size) {
    for (size_t i = 0; i < executor_size; ++i) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `started`

```
    }
    LOG_INFO(fmt::format("BottomExecutor is started with {} workers.", executor_size));
}
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `std`

```
    for (size_t i = 0; i < executor_size; ++i) {
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_ba...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `stopped`

```
    }
    LOG_INFO("BottomExecutor is stopped.");
}
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `string`

```
    for (size_t i = 0; i < executor_size; ++i) {
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_ba...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## T

### `TxnState`

```
                    }
                    TxnState txn_state = txn->GetTxnState();
                    if (txn_state == TxnState::kCommitting) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `table_id_str`

```
void BottomExecutor::Submit(NewTxn *txn) {
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `thr`

```
        };
        auto thr = std::thread(executor);
        executors_.emplace_back(std::move(thr));
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `thread`

```
        };
        auto thr = std::thread(executor);
        executors_.emplace_back(std::move(thr));
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `true`

```
            std::deque<NewTxn *> txns;
            while (true) {
                queue->DequeueBulk(txns);
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `txn`

```
import :blocking_queue;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `txn_idx`

```
                size_t txns_size = txns.size();
                for (size_t txn_idx = 0; txn_idx < txns_size; ++txn_idx) {
                    NewTxn ...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `txn_queues_`

```
        std::string name = fmt::format("Start bottom executor {}", i);
        txn_queues_.emplace_back(std::make_shared<BlockingQueue<NewTxn *>>(name...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;
import :logger;
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `txns`

```
        auto executor = [&, queue] {
            std::deque<NewTxn *> txns;
            while (true) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `txns_size`

```
                queue->DequeueBulk(txns);
                size_t txns_size = txns.size();
                for (size_t txn_idx = 0; txn_idx < txns_size...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `u32`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `unsigned`

```
    std::string table_id_str = txn->GetTableIdStr();
    u32 checksum = CRC32IEEE::makeCRC((const unsigned char *)table_id_str.data(), table_id_str.si...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `void`

```

void BottomExecutor::Start(size_t executor_size) {
    for (size_t i = 0; i < executor_size; ++i) {
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `while`

```
            std::deque<NewTxn *> txns;
            while (true) {
                queue->DequeueBulk(txns);
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `workers`

```
    }
    LOG_INFO(fmt::format("BottomExecutor is started with {} workers.", executor_size));
}
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bottom_executor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
