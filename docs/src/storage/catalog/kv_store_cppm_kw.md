# Keywords Index: kv_store.cppm

**Source:** `src/storage/catalog/kv_store.cppm`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `BackupInfo`

```
    Status Flush();
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
    static Status Res...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `backup_info_list`

```
    Status Flush();
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
    static Status Res...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `backup_path`

```
    Status Flush();
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
    static Status Res...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `bool`

```
    void Seek(const std::string &key);
    bool Valid();
    void Next();
```

[↑ Back to docs](kv_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Commit`

```

    Status Commit();
    Status Rollback();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `CreateBackup`

```
    Status Flush();
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
    static Status Res...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `char`

```
    std::unique_ptr<KVIterator> GetIterator();
    // std::unique_ptr<KVIterator> GetIterator(const char *lower_bound_key, const char *upper_bound_key...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `class`

```

export class KVStore;
export class KVInstance;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `const`

```

    void Seek(const std::string &key);
    bool Valid();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_cppm_docs.md)


## D

### `Delete`

```
    Status Put(const std::string &key, const std::string &value);
    Status Delete(const std::string &key);
    Status Get(const std::string &key, st...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Destroy`

```
    // For UT
    static Status Destroy(const std::string &db_path);

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `db_path`

```

    Status Init(const std::string &db_path);
    Status Uninit();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `db_path_`

```
private:
    std::string db_path_{};
    rocksdb::TransactionDB *transaction_db_{}; // RocksDB transaction db
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `default`

```
public:
    KVInstance() = default;
    ~KVInstance();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `disable_wal`

```

    Status Put(const std::string &key, const std::string &value, bool disable_wal = true);
    Status Delete(const std::string &key, bool disable_wal...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `download_cnt_t`

```
    // using upload_cnt_t = size_t;
    // using download_cnt_t = size_t;
public:
```

[↑ Back to docs](kv_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `explicit`

```
public:
    explicit KVIterator(rocksdb::Iterator *iterator_);
    ~KVIterator();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `export`

```

export module infinity_core:kv_store;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)


## F

### `Flush`

```
    Status Uninit();
    Status Flush();
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `For`

```
    Status Get(const std::string &key, std::string &value);
    // Status GetForUpdate(const std::string &key, std::string &value);
    std::unique_pt...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `friend`

```

    friend class KVStore;

```

[↑ Back to docs](kv_store_cppm_docs.md)


## G

### `Get`

```
    Status Delete(const std::string &key);
    Status Get(const std::string &key, std::string &value);
    // Status GetForUpdate(const std::string &k...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `GetAllKeyValue`

```
    // std::unique_ptr<KVIterator> GetIterator(const char *lower_bound_key, const char *upper_bound_key);
    std::vector<std::pair<std::string, std::...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `GetForUpdate`

```
    Status Get(const std::string &key, std::string &value);
    // Status GetForUpdate(const std::string &key, std::string &value);
    std::unique_pt...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `GetInstance`

```

    std::unique_ptr<KVInstance> GetInstance();

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `GetIterator`

```
    // Status GetForUpdate(const std::string &key, std::string &value);
    std::unique_ptr<KVIterator> GetIterator();
    // std::unique_ptr<KVIterat...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Init`

```

    Status Init(const std::string &db_path);
    Status Uninit();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Iterator`

```

export class KVIterator {
public:
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:kv_store;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:kv_store;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `iterator_`

```
public:
    explicit KVIterator(rocksdb::Iterator *iterator_);
    ~KVIterator();
```

[↑ Back to docs](kv_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `KVInstance`

```
export class KVStore;
export class KVInstance;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `KVIterator`

```

export class KVIterator {
public:
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `KVStore`

```

export class KVStore;
export class KVInstance;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Key`

```
    void Next();
    rocksdb::Slice Key();
    rocksdb::Slice Value();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `KeyValueNum`

```
    std::string ToString() const;
    size_t KeyValueNum() const;
    std::vector<std::pair<std::string, std::string>> GetAllKeyValue();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `key`

```

    void Seek(const std::string &key);
    bool Valid();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `kv_`

```

export module infinity_core:kv_store;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `kv_store`

```

export module infinity_core:kv_store;

```

[↑ Back to docs](kv_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `lower_bound_key`

```
    std::unique_ptr<KVIterator> GetIterator();
    // std::unique_ptr<KVIterator> GetIterator(const char *lower_bound_key, const char *upper_bound_key...
```

[↑ Back to docs](kv_store_cppm_docs.md)


## M

### `Merge`

```
    Status Get(const std::string &key, std::string &value);
    Status Merge(const std::string &key, const std::string &value, bool disable_wal = true...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `module`

```

export module infinity_core:kv_store;

```

[↑ Back to docs](kv_store_cppm_docs.md)


## N

### `Next`

```
    bool Valid();
    void Next();
    rocksdb::Slice Key();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)


## O

### `Options`

```
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
};
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `options_`

```
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
};
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_cppm_docs.md)


## P

### `Put`

```

    Status Put(const std::string &key, const std::string &value);
    Status Delete(const std::string &key);
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `pair`

```
    // std::unique_ptr<KVIterator> GetIterator(const char *lower_bound_key, const char *upper_bound_key);
    std::vector<std::pair<std::string, std::...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `private`

```

private:
    rocksdb::Iterator *iterator_{};
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `public`

```
export class KVIterator {
public:
    explicit KVIterator(rocksdb::Iterator *iterator_);
```

[↑ Back to docs](kv_store_cppm_docs.md)


## R

### `ReadOptions`

```
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
};
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `RestoreFromBackup`

```
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
    static Status RestoreFromBackup(const...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `RocksDB`

```
    std::string db_path_{};
    rocksdb::TransactionDB *transaction_db_{}; // RocksDB transaction db
    rocksdb::Options options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Rollback`

```
    Status Commit();
    Status Rollback();

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `read_options_`

```
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
};
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `return`

```
    std::vector<std::pair<std::string, std::string>> GetAllKeyValue();
    rocksdb::TransactionDB *transaction_db() const { return transaction_db_; }

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `rocksdb`

```
public:
    explicit KVIterator(rocksdb::Iterator *iterator_);
    ~KVIterator();
```

[↑ Back to docs](kv_store_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Seek`

```

    void Seek(const std::string &key);
    bool Valid();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Slice`

```
    void Next();
    rocksdb::Slice Key();
    rocksdb::Slice Value();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Status`

```

    Status Put(const std::string &key, const std::string &value);
    Status Delete(const std::string &key);
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `size_t`

```
class KVStore {
    // using upload_cnt_t = size_t;
    // using download_cnt_t = size_t;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `static`

```
    Status CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list);
    static Status RestoreFromBackup(const...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `std`

```

    void Seek(const std::string &key);
    bool Valid();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `string`

```

    void Seek(const std::string &key);
    bool Valid();
```

[↑ Back to docs](kv_store_cppm_docs.md)


## T

### `ToString`

```
    std::vector<std::pair<std::string, std::string>> GetAllKeyValue();
    std::string ToString() const;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Transaction`

```
private:
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `TransactionDB`

```
    std::vector<std::pair<std::string, std::string>> GetAllKeyValue();
    rocksdb::TransactionDB *transaction_db() const { return transaction_db_; }

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `TransactionDBOptions`

```
    rocksdb::Options options_;
    rocksdb::TransactionDBOptions txn_db_options_;
    rocksdb::TransactionOptions txn_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `TransactionOptions`

```
    rocksdb::TransactionDBOptions txn_db_options_;
    rocksdb::TransactionOptions txn_options_;
    rocksdb::WriteOptions write_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `transaction`

```
private:
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `transaction_`

```
private:
    rocksdb::Transaction *transaction_{};
    rocksdb::ReadOptions read_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `transaction_db`

```
    std::vector<std::pair<std::string, std::string>> GetAllKeyValue();
    rocksdb::TransactionDB *transaction_db() const { return transaction_db_; }

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `transaction_db_`

```
    std::vector<std::pair<std::string, std::string>> GetAllKeyValue();
    rocksdb::TransactionDB *transaction_db() const { return transaction_db_; }

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `true`

```

    Status Put(const std::string &key, const std::string &value, bool disable_wal = true);
    Status Delete(const std::string &key, bool disable_wal...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `txn_db_options_`

```
    rocksdb::Options options_;
    rocksdb::TransactionDBOptions txn_db_options_;
    rocksdb::TransactionOptions txn_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `txn_options_`

```
    rocksdb::TransactionDBOptions txn_db_options_;
    rocksdb::TransactionOptions txn_options_;
    rocksdb::WriteOptions write_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)


## U

### `Uninit`

```
    Status Init(const std::string &db_path);
    Status Uninit();
    Status Flush();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `unique_ptr`

```
    // Status GetForUpdate(const std::string &key, std::string &value);
    std::unique_ptr<KVIterator> GetIterator();
    // std::unique_ptr<KVIterat...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `unordered_set`

```
    rocksdb::ReadOptions read_options_;
    // std::unordered_set<std::string, std::pair<upload_cnt_t, download_cnt_t>> kv_; // U D
};
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `upload_cnt_t`

```
class KVStore {
    // using upload_cnt_t = size_t;
    // using download_cnt_t = size_t;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `upper_bound_key`

```
    std::unique_ptr<KVIterator> GetIterator();
    // std::unique_ptr<KVIterator> GetIterator(const char *lower_bound_key, const char *upper_bound_key...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `using`

```
class KVStore {
    // using upload_cnt_t = size_t;
    // using download_cnt_t = size_t;
```

[↑ Back to docs](kv_store_cppm_docs.md)


## V

### `Valid`

```
    void Seek(const std::string &key);
    bool Valid();
    void Next();
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Value`

```
    rocksdb::Slice Key();
    rocksdb::Slice Value();

```

[↑ Back to docs](kv_store_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `value`

```

    Status Put(const std::string &key, const std::string &value);
    Status Delete(const std::string &key);
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `vector`

```
    // std::unique_ptr<KVIterator> GetIterator(const char *lower_bound_key, const char *upper_bound_key);
    std::vector<std::pair<std::string, std::...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `void`

```

    void Seek(const std::string &key);
    bool Valid();
```

[↑ Back to docs](kv_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `WriteOptions`

```
    rocksdb::TransactionOptions txn_options_;
    rocksdb::WriteOptions write_options_;
    rocksdb::ReadOptions read_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `write_options_`

```
    rocksdb::TransactionOptions txn_options_;
    rocksdb::WriteOptions write_options_;
    rocksdb::ReadOptions read_options_;
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
