# Keywords Index: txn_allocator_impl.cpp

**Source:** `src/storage/new_txn/txn_allocator_impl.cpp`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Append`

```
                switch (txn_type) {
                    case TransactionType::kAppend: {
                        AppendTxnStore *txn_store = static_ca...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `AppendPrepareInfo`

```
                                              row_count));
                        std::shared_ptr<AppendPrepareInfo> append_info =
                  ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `AppendTxnStore`

```
                    case TransactionType::kAppend: {
                        AppendTxnStore *txn_store = static_cast<AppendTxnStore *>(base_txn_store)...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `allocator`

```

module infinity_core:txn_allocator.impl;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `append_info`

```
                        //                       row_count));
                        auto append_info_ptr = system_cache_->PrepareAppend(txn_store->d...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `append_info_ptr`

```
                        //                       row_count));
                        auto append_info_ptr = system_cache_->PrepareAppend(txn_store->d...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `auto`

```

        for (const auto &txn_allocator_task : tasks) {
            if (txn_allocator_task->IsStopTask()) {
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `BaseTxnStore`

```
                NewTxn *txn = txn_allocator_task->txn_ptr();
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
                Transa...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `base_txn_store`

```
import :storage;
import :base_txn_store;
import :txn_state;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `bool`

```
void TxnAllocator::Process() {
    bool running{true};
    std::deque<std::shared_ptr<TxnAllocatorTask>> tasks;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `break`

```
                        txn_store->row_ranges_ = append_info_ptr->ranges_;
                        break;
                    }
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Complete`

```
            }
            txn_allocator_task->Complete();
        }
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `case`

```
                switch (txn_type) {
                    case TransactionType::kAppend: {
                        AppendTxnStore *txn_store = static_ca...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `catalog_cache`

```
import :infinity_exception;
import :catalog_cache;
import :status;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `const`

```

        for (const auto &txn_allocator_task : tasks) {
            if (txn_allocator_task->IsStopTask()) {
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## D

### `DequeueBulk`

```
    while (running) {
        task_queue_.DequeueBulk(tasks);
        // LOG_INFO(fmt::format("Receive tasks: {}", tasks.size()));
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `data`

```
                        size_t row_count = txn_store->input_block_->row_count();
                        // LOG_TRACE(fmt::format("TxnAllocator: Appen...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `db_id_`

```
                        //                       txn_store->db_name_,
                        //                       txn_store->db_id_,
            ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `db_name_`

```
                        //                       txn->TxnID(),
                        //                       txn_store->db_name_,
                 ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `default`

```
TxnAllocator::TxnAllocator(Storage *storage) : storage_(storage) {}
TxnAllocator::~TxnAllocator() = default;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `deque`

```
    bool running{true};
    std::deque<std::shared_ptr<TxnAllocatorTask>> tasks;
    while (running) {
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## E

### `Enqueue`

```
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true);
    task_queue_.Enqueue(stop_task);
    stop_task...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `else`

```
                running = false;
            } else {
                NewTxn *txn = txn_allocator_task->txn_ptr();
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## F

### `false`

```
            if (txn_allocator_task->IsStopTask()) {
                running = false;
            } else {
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `fmt`

```
        task_queue_.DequeueBulk(tasks);
        // LOG_INFO(fmt::format("Receive tasks: {}", tasks.size()));

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `format`

```
        task_queue_.DequeueBulk(tasks);
        // LOG_INFO(fmt::format("Receive tasks: {}", tasks.size()));

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## G

### `GetTxnStore`

```
                NewTxn *txn = txn_allocator_task->txn_ptr();
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
                Transa...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `GetTxnText`

```
                }
                // LOG_INFO(*txn->GetTxnText());
            }
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `IsStopTask`

```
        for (const auto &txn_allocator_task : tasks) {
            if (txn_allocator_task->IsStopTask()) {
                running = false;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `import`

```

import :txn_allocator;
import :txn_allocator_task;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:txn_allocator.impl;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:txn_allocator.impl;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :catalog_cache;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `input_block_`

```
                        AppendTxnStore *txn_store = static_cast<AppendTxnStore *>(base_txn_store);
                        size_t row_count = txn_stor...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## J

### `join`

```
    stop_task->Wait();
    processor_thread_.join();
    system_cache_ = nullptr;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `LOG_INFO`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
}
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `LOG_TRACE`

```
                        size_t row_count = txn_store->input_block_->row_count();
                        // LOG_TRACE(fmt::format("TxnAllocator: Appen...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `logger`

```
import :new_txn;
import :logger;
import :storage;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## M

### `make_shared`

```
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `module`

```

module infinity_core:txn_allocator.impl;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `move`

```
    ++task_count_;
    task_queue_.Enqueue(std::move(task));
}
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## N

### `NewTxn`

```
            } else {
                NewTxn *txn = txn_allocator_task->txn_ptr();
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `new_txn`

```
import :txn_allocator_task;
import :new_txn;
import :logger;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `nullptr`

```
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## P

### `PrepareAppend`

```
                        //                       row_count));
                        auto append_info_ptr = system_cache_->PrepareAppend(txn_store->d...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Process`

```
void TxnAllocator::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `processor_thread_`

```
void TxnAllocator::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## R

### `Receive`

```
        task_queue_.DequeueBulk(tasks);
        // LOG_INFO(fmt::format("Receive tasks: {}", tasks.size()));

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `RowCount`

```
                        UpdateTxnStore *txn_store = static_cast<UpdateTxnStore *>(base_txn_store);
                        size_t row_count = txn_stor...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `ranges_`

```
                        auto append_info_ptr = system_cache_->PrepareAppend(txn_store->db_id_, txn_store->table_id_, row_count, txn->TxnID());
       ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `row_count`

```
                        AppendTxnStore *txn_store = static_cast<AppendTxnStore *>(base_txn_store);
                        size_t row_count = txn_stor...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `row_ranges_`

```
                        auto append_info_ptr = system_cache_->PrepareAppend(txn_store->db_id_, txn_store->table_id_, row_count, txn->TxnID());
       ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `running`

```
void TxnAllocator::Process() {
    bool running{true};
    std::deque<std::shared_ptr<TxnAllocatorTask>> tasks;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `SetSystemCache`

```

void TxnAllocator::SetSystemCache(SystemCache *system_cache) { system_cache_ = system_cache; }

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Start`

```

void TxnAllocator::Start() {
    processor_thread_ = std::thread([this] { Process(); });
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Stop`

```

void TxnAllocator::Stop() {
    LOG_INFO("Transaction allocator is stopping.");
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Storage`

```

TxnAllocator::TxnAllocator(Storage *storage) : storage_(storage) {}
TxnAllocator::~TxnAllocator() = default;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Submit`

```

void TxnAllocator::Submit(std::shared_ptr<TxnAllocatorTask> task) {
    ++task_count_;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `SystemCache`

```

void TxnAllocator::SetSystemCache(SystemCache *system_cache) { system_cache_ = system_cache; }

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `shared_ptr`

```
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `size`

```
        task_queue_.DequeueBulk(tasks);
        // LOG_INFO(fmt::format("Receive tasks: {}", tasks.size()));

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `size_t`

```
                        AppendTxnStore *txn_store = static_cast<AppendTxnStore *>(base_txn_store);
                        size_t row_count = txn_stor...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `started`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
}
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `static_cast`

```
                    case TransactionType::kAppend: {
                        AppendTxnStore *txn_store = static_cast<AppendTxnStore *>(base_txn_store)...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `status`

```
import :catalog_cache;
import :status;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `std`

```
void TxnAllocator::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `stop_task`

```
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `stopped`

```
    system_cache_ = nullptr;
    LOG_INFO("Transaction allocator is stopped.");
}
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `stopping`

```
void TxnAllocator::Stop() {
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<Txn...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `storage`

```
import :logger;
import :storage;
import :base_txn_store;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `storage_`

```

TxnAllocator::TxnAllocator(Storage *storage) : storage_(storage) {}
TxnAllocator::~TxnAllocator() = default;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `supported`

```
                    default: {
                        UnrecoverableError(fmt::format("Transaction type {} is not supported", TransactionType2Str(txn_...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `switch`

```
                TransactionType txn_type = base_txn_store->type_;
                switch (txn_type) {
                    case TransactionType::kAppen...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `system_cache`

```

void TxnAllocator::SetSystemCache(SystemCache *system_cache) { system_cache_ = system_cache; }

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `system_cache_`

```

void TxnAllocator::SetSystemCache(SystemCache *system_cache) { system_cache_ = system_cache; }

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## T

### `Transaction`

```
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
}
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `TransactionType`

```
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
                TransactionType txn_type = base_txn_store->type_;
                s...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `TransactionType2Str`

```
                    default: {
                        UnrecoverableError(fmt::format("Transaction type {} is not supported", TransactionType2Str(txn_...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `TxnAllocator`

```

TxnAllocator::TxnAllocator(Storage *storage) : storage_(storage) {}
TxnAllocator::~TxnAllocator() = default;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `TxnAllocatorTask`

```
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `TxnID`

```
                        // LOG_TRACE(fmt::format("TxnAllocator: Append txn {}: db: {}, {}, table: {}, {}, data size: {}",
                        //  ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `table`

```
                        size_t row_count = txn_store->input_block_->row_count();
                        // LOG_TRACE(fmt::format("TxnAllocator: Appen...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `table_id_`

```
                        //                       txn_store->table_name_,
                        //                       txn_store->table_id_,
      ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `table_name_`

```
                        //                       txn_store->db_id_,
                        //                       txn_store->table_name_,
         ...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `task`

```
import :txn_allocator;
import :txn_allocator_task;
import :new_txn;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `task_count_`

```
void TxnAllocator::Submit(std::shared_ptr<TxnAllocatorTask> task) {
    ++task_count_;
    task_queue_.Enqueue(std::move(task));
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `task_queue_`

```
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true);
    task_queue_.Enqueue(stop_task);
    stop_task...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `tasks`

```
    bool running{true};
    std::deque<std::shared_ptr<TxnAllocatorTask>> tasks;
    while (running) {
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `thread`

```
void TxnAllocator::Start() {
    processor_thread_ = std::thread([this] { Process(); });
    LOG_INFO("Transaction allocator is started.");
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `true`

```
    LOG_INFO("Transaction allocator is stopping.");
    std::shared_ptr<TxnAllocatorTask> stop_task = std::make_shared<TxnAllocatorTask>(nullptr, true...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn`

```

module infinity_core:txn_allocator.impl;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn_allocator`

```

module infinity_core:txn_allocator.impl;

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn_allocator_task`

```
import :txn_allocator;
import :txn_allocator_task;
import :new_txn;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn_ptr`

```
            } else {
                NewTxn *txn = txn_allocator_task->txn_ptr();
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn_state`

```
import :base_txn_store;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn_store`

```
import :storage;
import :base_txn_store;
import :txn_state;
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `txn_type`

```
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
                TransactionType txn_type = base_txn_store->type_;
                s...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `type`

```
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
                TransactionType txn_type = base_txn_store->type_;
                s...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `type_`

```
                BaseTxnStore *base_txn_store = txn->GetTxnStore();
                TransactionType txn_type = base_txn_store->type_;
                s...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `UnrecoverableError`

```
                    default: {
                        UnrecoverableError(fmt::format("Transaction type {} is not supported", TransactionType2Str(txn_...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Update`

```
                    }
                    case TransactionType::kUpdate: {
                        UpdateTxnStore *txn_store = static_cast<UpdateTxnSt...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `UpdateTxnStore`

```
                    case TransactionType::kUpdate: {
                        UpdateTxnStore *txn_store = static_cast<UpdateTxnStore *>(base_txn_store)...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `void`

```

void TxnAllocator::SetSystemCache(SystemCache *system_cache) { system_cache_ = system_cache; }

```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `Wait`

```
    task_queue_.Enqueue(stop_task);
    stop_task->Wait();
    processor_thread_.join();
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `while`

```
    std::deque<std::shared_ptr<TxnAllocatorTask>> tasks;
    while (running) {
        task_queue_.DequeueBulk(tasks);
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_allocator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
