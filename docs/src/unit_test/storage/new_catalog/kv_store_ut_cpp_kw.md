# Keywords Index: kv_store_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/kv_store_ut.cpp`
**Total Keywords:** 215

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `abc`

```

    status = kv_instance1->Get("abc", value);
    EXPECT_FALSE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `after`

```
    status = kv_instance4->Put("abc", "xxx");
    EXPECT_FALSE(status.ok()); // transaction conflict after commit

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `auto`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `avoid_flush_during_shutdown`

```
        options.manual_wal_flush = true;
        options.avoid_flush_during_shutdown = true;
        TransactionDB *txn_db;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Backup`

```
    const auto rocksdb_backup_path = fmt::format("{}/rocksdb_example_backup", GetFullTmpDir());
    // Backup
    {
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `BackupInfo`

```

        std::vector<rocksdb::BackupInfo> backup_info_list;
        status = kv_store->CreateBackup(rocksdb_backup_path, backup_info_list);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `BaseTest`

```

class TestTxnKVStoreTest : public BaseTest {};

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `BeginTransaction`

```

        Transaction *txn1 = txn_db->BeginTransaction(write_options, txn_options);
        EXPECT_TRUE(txn1 != nullptr);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `backup_info`

```

        std::vector<rocksdb::BackupInfo> backup_info_list;
        status = kv_store->CreateBackup(rocksdb_backup_path, backup_info_list);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `backup_info_list`

```

        std::vector<rocksdb::BackupInfo> backup_info_list;
        status = kv_store->CreateBackup(rocksdb_backup_path, backup_info_list);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `bar1`

```
    EXPECT_TRUE(status.ok());
    kv_store->Put("foo1", "bar1");
    kv_store->Put("foo2", "bar2", false);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `bar2`

```
    kv_store->Put("foo1", "bar1");
    kv_store->Put("foo2", "bar2", false);
    kv_store->Uninit();
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `before`

```
    status = kv_instance2->Put("abc", "def");
    EXPECT_FALSE(status.ok()); // transaction conflict before commit

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Cleanup`

```

        // Cleanup
        delete txn_db;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Commit`

```

    status = kv_instance1->Commit();
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `CreateBackup`

```
        std::vector<rocksdb::BackupInfo> backup_info_list;
        status = kv_store->CreateBackup(rocksdb_backup_path, backup_info_list);
        EXP...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `c_str`

```
    EXPECT_TRUE(status.ok());
    EXPECT_STREQ(value.c_str(), "zzz");

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `class`

```

class TestTxnKVStoreTest : public BaseTest {};

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `commit`

```
    status = kv_instance2->Put("abc", "def");
    EXPECT_FALSE(status.ok()); // transaction conflict before commit

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `conflict`

```
    status = kv_instance2->Put("abc", "def");
    EXPECT_FALSE(status.ok()); // transaction conflict before commit

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `const`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `cout`

```
                EXPECT_STREQ(iter2->Value().ToString().c_str(), "10");
                //            std::cout << iter2->key().ToString() << ": " << i...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `create_if_missing`

```
        TransactionDBOptions txn_db_options;
        options.create_if_missing = true;
        options.manual_wal_flush = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## D

### `DISABLED_SLOW_kv_store1`

```

TEST_F(TestTxnKVStoreTest, DISABLED_SLOW_kv_store1) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Delete`

```

    status = kv_store->Delete("key1");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Destroy`

```

    status = kv_store->Destroy(rocksdb_tmp_path);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `DestroyDB`

```

    //    using rocksdb::DestroyDB;
    using rocksdb::FlushOptions;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `db1`

```

            status = kv_instance1->Put("db|db1|10", "10");
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `def`

```

    status = kv_instance1->Put("abc", "def");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `delete`

```
        EXPECT_TRUE(s.ok());
        delete txn1;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `disable`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    // Test disable WAL
    {
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    EXPECT_TRUE(status.ok());
    EXPECT_EQ(value, "1");

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    status = kv_store->Get("key1", value);
    EXPECT_FALSE(status.ok());

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    EXPECT_TRUE(status.ok());
    EXPECT_STREQ(value.c_str(), "zzz");

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    Status status = kv_store->Init(rocksdb_tmp_path);
    EXPECT_TRUE(status.ok());

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `endl`

```
                EXPECT_STREQ(iter2->Value().ToString().c_str(), "10");
                //            std::cout << iter2->key().ToString() << ": " << i...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## F

### `Flush`

```

    // Test disable WAL with Flush
    {
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `FlushOptions`

```
    //    using rocksdb::DestroyDB;
    using rocksdb::FlushOptions;
    using rocksdb::Options;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `false`

```
    kv_store->Put("foo1", "bar1");
    kv_store->Put("foo2", "bar2", false);
    kv_store->Uninit();
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `fmt`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `foo`

```
        EXPECT_TRUE(status.ok());
        status = kv_instance1->Put("foo", "value5");
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `foo1`

```
    EXPECT_TRUE(status.ok());
    kv_store->Put("foo1", "bar1");
    kv_store->Put("foo2", "bar2", false);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `foo2`

```
    kv_store->Put("foo1", "bar1");
    kv_store->Put("foo2", "bar2", false);
    kv_store->Uninit();
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `format`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## G

### `Get`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `GetFullTmpDir`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `GetInstance`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVInstance> kv_instance1 = kv_store->GetInstance();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `GetIterator`

```
            const std::string prefix = "db|db1|";
            auto iter2 = kv_instance2->GetIterator();
            iter2->Seek(prefix);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `GetSnapshot`

```
        txn2->SetSnapshot();
        const Snapshot *snapshot = txn2->GetSnapshot();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Init`

```
    std::unique_ptr<KVStore> kv_store = std::make_unique<KVStore>();
    Status status = kv_store->Init(rocksdb_tmp_path);
    EXPECT_TRUE(status.ok()...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import third_party;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.kv_store;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.kv_store;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `iter2`

```
            const std::string prefix = "db|db1|";
            auto iter2 = kv_instance2->GetIterator();
            iter2->Seek(prefix);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `iterate_lower_bound`

```
        read_options.snapshot = snapshot;
        read_options.iterate_lower_bound = new Slice("key1");
        read_options.iterate_upper_bound = new...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `iterate_upper_bound`

```
        read_options.iterate_lower_bound = new Slice("key1");
        read_options.iterate_upper_bound = new Slice("key4");
        auto iter2 = txn2-...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `KVInstance`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVInstance> kv_instance1 = kv_store->GetInstance();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `KVStore`

```

class TestTxnKVStoreTest : public BaseTest {};

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Key`

```
            iter2->Seek(prefix);
            while (iter2->Valid() && iter2->Key().starts_with(prefix)) {
                EXPECT_STREQ(iter2->Key().To...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `key`

```
    std::string value;
    status = kv_store->Get("key1", value);
    EXPECT_FALSE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `key1`

```
    std::string value;
    status = kv_store->Get("key1", value);
    EXPECT_FALSE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `key2`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key2", "value2");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `key3`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key3", "value3");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `key4`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key4", "value4");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `key5`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key5", "value5");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_instance1`

```
    EXPECT_TRUE(status.ok());
    std::unique_ptr<KVInstance> kv_instance1 = kv_store->GetInstance();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_instance2`

```

    std::unique_ptr<KVInstance> kv_instance2 = kv_store->GetInstance();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_instance3`

```

    std::unique_ptr<KVInstance> kv_instance3 = kv_store->GetInstance();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_instance4`

```

    std::unique_ptr<KVInstance> kv_instance4 = kv_store->GetInstance();

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store`

```

module infinity_core:ut.kv_store;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store0`

```

TEST_F(TestTxnKVStoreTest, kv_store0) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store2`

```

TEST_F(TestTxnKVStoreTest, kv_store2) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store3`

```

TEST_F(TestTxnKVStoreTest, kv_store3) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store4`

```

TEST_F(TestTxnKVStoreTest, kv_store4) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store5`

```

TEST_F(TestTxnKVStoreTest, kv_store5) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `kv_store6`

```

TEST_F(TestTxnKVStoreTest, kv_store6) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `loop`

```
        EXPECT_TRUE(status.ok());
        status = kv_instance1->Put("loop", "value5");
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## M

### `Merge`

```

    status = kv_store->Merge("key1", "2");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `make_unique`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KVStore> kv_store = std::make_un...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `manual_wal_flush`

```
        options.create_if_missing = true;
        options.manual_wal_flush = true;
        options.avoid_flush_during_shutdown = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `multi`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    // Test multi-version
    std::unique_ptr<KVStor...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## N

### `Next`

```
                //            std::cout << iter2->key().ToString() << ": " << iter2->value().ToString() << std::endl;
                iter2->Next();
 ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `new`

```
        read_options.snapshot = snapshot;
        read_options.iterate_lower_bound = new Slice("key1");
        read_options.iterate_upper_bound = new...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `nullptr`

```
        Transaction *txn1 = txn_db->BeginTransaction(write_options, txn_options);
        EXPECT_TRUE(txn1 != nullptr);

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `number_files`

```
        for (const auto &backup_info : backup_info_list) {
            std::cout << backup_info.number_files << std::endl;
        }
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## O

### `Open`

```

        Status s = TransactionDB::Open(options, txn_db_options, rocksdb_tmp_path, &txn_db);
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Options`

```
    //    using rocksdb::DestroyDB;
    using rocksdb::FlushOptions;
    using rocksdb::Options;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `open`

```
    {
        // open DB
        Options options;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `options`

```
        // open DB
        Options options;
        TransactionDBOptions txn_db_options;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## P

### `Put`

```

    status = kv_store->Put("key1", "1");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `prefix`

```

            const std::string prefix = "db|db1|";
            auto iter2 = kv_instance2->GetIterator();
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `public`

```

class TestTxnKVStoreTest : public BaseTest {};

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## R

### `ReadOptions`

```
    using rocksdb::Options;
    using rocksdb::ReadOptions;
    using rocksdb::Slice;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `RestoreFromBackup`

```
    {
        Status status = KVStore::RestoreFromBackup(rocksdb_backup_path, rocksdb_tmp_path);
        std::unique_ptr<KVStore> kv_store = std::make...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Rollback`

```

    status = kv_instance4->Rollback();
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `read_options`

```
        write_options.disableWAL = true;
        ReadOptions read_options;
        std::string value;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `reset`

```

    kv_instance1.reset();
    kv_instance2.reset();
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb_backup_path`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    const auto rocksdb_backup_path = fmt::format("{}...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb_example_backup`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    const auto rocksdb_backup_path = fmt::format("{}...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb_tmp_path`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb_transaction_example`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb_two_phases_transaction`

```

    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_two_phases_transaction", GetFullTmpDir());

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `rocksdb_wal`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_wal", GetFullTmpDir());
    std::unique_ptr<KVStore> kv_store ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Seek`

```
            auto iter2 = kv_instance2->GetIterator();
            iter2->Seek(prefix);
            while (iter2->Valid() && iter2->Key().starts_with(p...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `SetSnapshot`

```
        EXPECT_TRUE(txn2 != nullptr);
        txn2->SetSnapshot();
        const Snapshot *snapshot = txn2->GetSnapshot();
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Slice`

```
    using rocksdb::ReadOptions;
    using rocksdb::Slice;
    using rocksdb::Snapshot;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Snapshot`

```
    using rocksdb::Slice;
    using rocksdb::Snapshot;
    using rocksdb::Status;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Status`

```
    std::unique_ptr<KVStore> kv_store = std::make_unique<KVStore>();
    Status status = kv_store->Init(rocksdb_tmp_path);
    EXPECT_TRUE(status.ok()...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `set_snapshot`

```
        TransactionOptions txn_options;
        txn_options.set_snapshot = true;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `snapshot`

```
        TransactionOptions txn_options;
        txn_options.set_snapshot = true;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `starts_with`

```
            iter2->Seek(prefix);
            while (iter2->Valid() && iter2->Key().starts_with(prefix)) {
                EXPECT_STREQ(iter2->Key().To...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :kv_store;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `std`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KVStore> kv_store = std::make_un...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `string`

```

    std::string value;
    status = kv_store->Get("key1", value);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(TestTxnKVStoreTest, kv_store0) {
    using namespace infinity;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Test`

```

class TestTxnKVStoreTest : public BaseTest {};

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `TestTxnKVStoreTest`

```

class TestTxnKVStoreTest : public BaseTest {};

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `ToString`

```
            while (iter2->Valid() && iter2->Key().starts_with(prefix)) {
                EXPECT_STREQ(iter2->Key().ToString().c_str(), "db|db1|10");
 ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Transaction`

```
    using rocksdb::Status;
    using rocksdb::Transaction;
    using rocksdb::TransactionDB;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `TransactionDB`

```
    using rocksdb::Transaction;
    using rocksdb::TransactionDB;
    using rocksdb::TransactionDBOptions;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `TransactionDBOptions`

```
    using rocksdb::TransactionDB;
    using rocksdb::TransactionDBOptions;
    using rocksdb::TransactionOptions;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `TransactionOptions`

```
    using rocksdb::TransactionDBOptions;
    using rocksdb::TransactionOptions;
    using rocksdb::WriteOptions;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `third_party`

```
import :ut.base_test;
import third_party;
import :status;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `tmp`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `transaction`

```
    using namespace infinity;
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KV...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `true`

```
        TransactionDBOptions txn_db_options;
        options.create_if_missing = true;
        options.manual_wal_flush = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `txn1`

```

        Transaction *txn1 = txn_db->BeginTransaction(write_options, txn_options);
        EXPECT_TRUE(txn1 != nullptr);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `txn2`

```

        Transaction *txn2 = txn_db->BeginTransaction(write_options, txn_options);
        EXPECT_TRUE(txn2 != nullptr);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `txn_db`

```
        Options options;
        TransactionDBOptions txn_db_options;
        options.create_if_missing = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `txn_db_options`

```
        Options options;
        TransactionDBOptions txn_db_options;
        options.create_if_missing = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `txn_options`

```
        TransactionDB *txn_db;
        TransactionOptions txn_options;
        txn_options.set_snapshot = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## U

### `Uninit`

```

    status = kv_store->Uninit();
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `unique_ptr`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    std::unique_ptr<KVStore> kv_store = std::make_un...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## V

### `Valid`

```
            iter2->Seek(prefix);
            while (iter2->Valid() && iter2->Key().starts_with(prefix)) {
                EXPECT_STREQ(iter2->Key().To...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Value`

```
                EXPECT_STREQ(iter2->Key().ToString().c_str(), "db|db1|10");
                EXPECT_STREQ(iter2->Value().ToString().c_str(), "10");
   ...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `val`

```

    std::string value;
    status = kv_store->Get("key1", value);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `value`

```

    std::string value;
    status = kv_store->Get("key1", value);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `value1`

```

        s = txn1->Put("key1", "value1");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `value2`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key2", "value2");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `value3`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key3", "value3");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `value4`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key4", "value4");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `value5`

```
        EXPECT_TRUE(s.ok());
        s = txn1->Put("key5", "value5");
        EXPECT_TRUE(s.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `vector`

```

        std::vector<rocksdb::BackupInfo> backup_info_list;
        status = kv_store->CreateBackup(rocksdb_backup_path, backup_info_list);
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `version`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    // Test multi-version
    std::unique_ptr<KVStor...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## W

### `WAL`

```
    const auto rocksdb_tmp_path = fmt::format("{}/rocksdb_transaction_example", GetFullTmpDir());
    // Test disable WAL
    {
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `WriteOptions`

```
    using rocksdb::TransactionOptions;
    using rocksdb::WriteOptions;

```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `wal`

```
        options.create_if_missing = true;
        options.manual_wal_flush = true;
        options.avoid_flush_during_shutdown = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `while`

```
            iter2->Seek(prefix);
            while (iter2->Valid() && iter2->Key().starts_with(prefix)) {
                EXPECT_STREQ(iter2->Key().To...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `write_options`

```

        WriteOptions write_options;
        write_options.disableWAL = true;
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## X

### `xxx`

```

    status = kv_instance4->Put("abc", "xxx");
    EXPECT_FALSE(status.ok()); // transaction conflict after commit
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `xyz`

```

    status = kv_instance2->Put("xyz", "zzz");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


## Z

### `zzz`

```

    status = kv_instance2->Put("xyz", "zzz");
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](kv_store_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
