# Keywords Index: recycle_log_ut.cpp

**Source:** `src/unit_test/storage/wal/recycle_log_ut.cpp`
**Total Keywords:** 202

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `after`

```

TEST_P(RecycleLogTest, recycle_wal_after_delta_checkpoint) {
    {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `auto`

```
                    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
                    auto *txn = n...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `BGTaskProcessor`

```
        // TxnManager *txn_mgr = storage->txn_manager();
        // BGTaskProcessor *bg_processor = storage->bg_processor();

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class RecycleLogTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `BeginTxn`

```
                    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
                    auto *txn = n...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `background_process`

```
import :bg_task;
import :background_process;
import :default_values;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `bg_processor`

```
        // TxnManager *txn_mgr = storage->txn_manager();
        // BGTaskProcessor *bg_processor = storage->bg_processor();

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `bg_task`

```
import :config;
import :bg_task;
import :background_process;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `break`

```
                    if (wal_infos.size() > 0) {
                        break;
                    }
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Checkpoint`

```
            wal_manager_ = infinity::InfinityContext::instance().storage()->wal_manager();
            auto *txn = new_txn_mgr->BeginTxn(std::make_uni...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `CleanupDbDirs`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `CommitTxn`

```
                    EXPECT_TRUE(status.ok());
                    status = new_txn_mgr->CommitTxn(txn);
                    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Config`

```
        Storage *storage = infinity::InfinityContext::instance().storage();
        Config *config = storage->config();
        // TxnManager *txn_mgr...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `ConflictType`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
                    auto st...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `CreateDatabase`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
                    aut...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `cases`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `check`

```

TEST_P(RecycleLogTest, recycle_wal_after_delta_checkpoint) {
    {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `ckp_commit_ts`

```

        std::shared_ptr<TxnTimeStamp> ckp_commit_ts = std::make_shared<TxnTimeStamp>(0);
        {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `class`

```

class RecycleLogTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `compilation_config`

```
import global_resource_usage;
import compilation_config;
import extra_ddl_info;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `config`

```
import :log_file;
import :config;
import :bg_task;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `config_path`

```
#endif
        std::shared_ptr<std::string> config_path = RecycleLogTest::test_ckp_recycle_config();
        infinity::InfinityContext::instance().Ini...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `const`

```

        const std::string &wal_dir = config->WALDir();
        {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `create`

```
                }
                // create and drop db to fill wal log
                {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## D

### `Destroy`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `DropDatabase`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
                    auto st...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `db1`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
                    auto st...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `default_values`

```
import :background_process;
import :default_values;
import :status;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `delta`

```

TEST_P(RecycleLogTest, recycle_wal_after_delta_checkpoint) {
    {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `directory`

```
                }
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `dirty`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `drop`

```
                }
                // create and drop db to fill wal log
                {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
                    auto status = txn->DropDatabase("db1", ConflictType::kIgnore);
                    EXPECT_TRUE(status.ok());
                    s...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Earlier`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `empty`

```
                }
                { // put create after drop to prevent the merge delta result is empty
                    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
        std::shared_ptr<std::string> config_path = RecycleLogTest::test_ckp_recycle_config();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `extra_ddl_info`

```
import compilation_config;
import extra_ddl_info;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## F

### `false`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check point"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `fill`

```
                }
                // create and drop db to fill wal log
                {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `first`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## G

### `GetDatabaseInfo`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
            Status status = std::get<1...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `GetParam`

```
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                  ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `get`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn, ckp_commit_ts.get());
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import compilation_config;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## H

### `has`

```
        std::shared_ptr<std::string> config_path = RecycleLogTest::test_ckp_recycle_config();
        infinity::InfinityContext::instance().InitPhase1...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, RecycleLogTest, ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `InfinityContext`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Init`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `InitPhase1`

```
        std::shared_ptr<std::string> config_path = RecycleLogTest::test_ckp_recycle_config();
        infinity::InfinityContext::instance().InitPhase1...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `ifdef`

```
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.recycle_log;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `infinity_context`

```
import :storage;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.recycle_log;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;
import :log_file;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `instance`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `LastCheckpointTS`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check point"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `leave`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `log`

```

module infinity_core:ut.recycle_log;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `log_file`

```
import :infinity_exception;
import :log_file;
import :config;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :txn_state;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `loop`

```
                }
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## M

### `make_shared`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `make_unique`

```
                    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
                    auto *txn = n...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `merge`

```
                }
                { // put create after drop to prevent the merge delta result is empty
                    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                  ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `NewTxnManager`

```
                {
                    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
               ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :wal_manager;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `new_txn_mgr`

```
                {
                    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
               ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `non`

```
                }
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `now`

```
            while (true) {
                time_t now = time(nullptr);
                if (now - start > 20) {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `nullptr`

```
        {
            time_t start = time(nullptr);
            while (true) {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `override`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## P

### `ParseWalFilenames`

```
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `point`

```

TEST_P(RecycleLogTest, recycle_wal_after_delta_checkpoint) {
    {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `prevent`

```
                }
                { // put create after drop to prevent the merge delta result is empty
                    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `protected`

```
class RecycleLogTest : public BaseTestParamStr {
protected:
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `public`

```

class RecycleLogTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `put`

```
                }
                { // put create after drop to prevent the merge delta result is empty
                    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## R

### `RecycleLogTest`

```

class RecycleLogTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `recycle_log`

```

module infinity_core:ut.recycle_log;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `recycle_wal_after_delta_checkpoint`

```

TEST_P(RecycleLogTest, recycle_wal_after_delta_checkpoint) {
    {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `replay`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init(); // test replay
#endif
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `result`

```
                }
                { // put create after drop to prevent the merge delta result is empty
                    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `return`

```
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                  ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Status`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check point"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Storage`

```

        Storage *storage = infinity::InfinityContext::instance().storage();
        Config *config = storage->config();
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `size`

```
                    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(wal_dir);
                    if (wal_infos.size() > 0) {
           ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `start`

```
        {
            time_t start = time(nullptr);
            while (true) {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `static`

```
protected:
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `status`

```
import :default_values;
import :status;
import :logger;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `std`

```
protected:
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `storage`

```

import :storage;
import :infinity_context;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `string`

```
protected:
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(RecycleLogTest, recycle_wal_after_delta_checkpoint) {
    {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {}
};
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, RecycleLogTest, ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Timeout`

```
                if (now - start > 20) {
                    UnrecoverableError("Timeout");
                }
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `TransactionType`

```
                    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
                    auto *txn = n...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `TxnManager`

```
        Config *config = storage->config();
        // TxnManager *txn_mgr = storage->txn_manager();
        // BGTaskProcessor *bg_processor = storag...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `TxnTimeStamp`

```

        std::shared_ptr<TxnTimeStamp> ckp_commit_ts = std::make_shared<TxnTimeStamp>(0);
        {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `temp`

```
                }
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `temp_wal_info`

```
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `test_ckp_recycle_config`

```
protected:
    static std::shared_ptr<std::string> test_ckp_recycle_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `test_close_ckp`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `test_close_ckp_vfs_off`

```
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_ckp.toml")
                   : std::make_share...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `test_data_path`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `testing`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, RecycleLogTest, ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `time`

```
        {
            time_t start = time(nullptr);
            while (true) {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `time_t`

```
        {
            time_t start = time(nullptr);
            while (true) {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `toml`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `true`

```
            time_t start = time(nullptr);
            while (true) {
                time_t now = time(nullptr);
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `txn`

```
import :logger;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :wal_manager;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `txn_mgr`

```
        Config *config = storage->config();
        // TxnManager *txn_mgr = storage->txn_manager();
        // BGTaskProcessor *bg_processor = storag...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `txn_state`

```
import :logger;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## U

### `UnInit`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `UnrecoverableError`

```
                if (now - start > 20) {
                    UnrecoverableError("Timeout");
                }
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `until`

```
                }
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## V

### `Values`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams, RecycleLogTest, ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH));

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `void`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## W

### `WALDir`

```

        const std::string &wal_dir = config->WALDir();
        {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `WalFile`

```
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `WalManager`

```
            NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
            WalManager *wal_manager_{};
 ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `wal`

```
import :new_txn_manager;
import :wal_manager;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `wal_dir`

```

        const std::string &wal_dir = config->WALDir();
        {
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `wal_infos`

```
                { // loop until the wal directory has a non-temp wal
                    auto [temp_wal_info, wal_infos] = WalFile::ParseWalFilenames(...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `wal_manager`

```
import :new_txn_manager;
import :wal_manager;

```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `wal_manager_`

```
            NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
            WalManager *wal_manager_{};
 ...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `while`

```
            time_t start = time(nullptr);
            while (true) {
                time_t now = time(nullptr);
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](recycle_log_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
