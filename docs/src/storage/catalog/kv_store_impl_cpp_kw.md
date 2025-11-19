# Keywords Index: kv_store_impl.cpp

**Source:** `src/storage/catalog/kv_store_impl.cpp`
**Total Keywords:** 261

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `absolute_file_path`

```
    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
       ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `auto`

```
    for (; iter->Valid(); iter->Next()) {
        auto key = iter->key().ToString();
        auto value = iter->value().ToString();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `avoid_flush_during_shutdown`

```
    options_.merge_operator = String2UInt64AddOperator::Create();
    options_.avoid_flush_during_shutdown = true;
    options_.manual_wal_flush = tru...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `BackupEngine`

```
Status KVStore::CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list) {
    rocksdb::BackupEngine *backup_e...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `BackupEngineOptions`

```
    rocksdb::BackupEngine *backup_engine;
    rocksdb::Status s = rocksdb::BackupEngine::Open(rocksdb::Env::Default(), rocksdb::BackupEngineOptions(ba...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `BackupEngineReadOnly`

```
Status KVStore::RestoreFromBackup(const std::string &backup_path, const std::string &db_path) {
    rocksdb::BackupEngineReadOnly *backup_engine_ro{};...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `BackupInfo`

```

Status KVStore::CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list) {
    rocksdb::BackupEngine *backup_...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `BeginTransaction`

```
    std::unique_ptr<KVInstance> kv_instance = std::make_unique<KVInstance>();
    kv_instance->transaction_ = transaction_db_->BeginTransaction(write_...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `back`

```
    for (; iter->Valid(); iter->Next()) {
        result.push_back({iter->key().ToString(), iter->value().ToString()});
    }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `backup_engine`

```
Status KVStore::CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list) {
    rocksdb::BackupEngine *backup_e...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `backup_engine_ro`

```
Status KVStore::RestoreFromBackup(const std::string &backup_path, const std::string &db_path) {
    rocksdb::BackupEngineReadOnly *backup_engine_ro{};...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `backup_info_list`

```

Status KVStore::CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list) {
    rocksdb::BackupEngine *backup_...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `backup_path`

```

Status KVStore::CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list) {
    rocksdb::BackupEngine *backup_...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `bool`

```

bool KVIterator::Valid() { return iterator_->Valid(); }
void KVIterator::Next() { iterator_->Next(); }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `CatalogDir`

```
        auto *config = infinity::InfinityContext::instance().config();
        const auto &catalog_path = config->CatalogDir();

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Code`

```
        switch (s.code()) {
            case rocksdb::Status::Code::kNotFound: {
                return Status::NotFound(fmt::format("Key not found: {...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Commit`

```

Status KVInstance::Commit() {
    rocksdb::Status s = transaction_->Commit();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `CompactListener`

```

class CompactListener : public rocksdb::EventListener {
public:
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `CompactionJobInfo`

```

    void OnCompactionCompleted(rocksdb::DB *db, const rocksdb::CompactionJobInfo &info) final {
        // sst
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Create`

```
    options_.create_if_missing = true;
    options_.merge_operator = String2UInt64AddOperator::Create();
    options_.avoid_flush_during_shutdown = tr...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `CreateBackup`

```

Status KVStore::CreateBackup(const std::string &backup_path, std::vector<rocksdb::BackupInfo> &backup_info_list) {
    rocksdb::BackupEngine *backup_...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `CreateNewBackup`

```

    rocksdb::IOStatus io_status = backup_engine->CreateNewBackup(transaction_db_);
    if (!io_status.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `case`

```
        switch (s.code()) {
            case rocksdb::Status::Code::kNotFound: {
                return Status::NotFound(fmt::format("Key not found: {...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `catalog_path`

```
        auto *config = infinity::InfinityContext::instance().config();
        const auto &catalog_path = config->CatalogDir();

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `char`

```

// std::unique_ptr<KVIterator> KVInstance::GetIterator(const char *lower_bound_key, const char *upper_bound_key) {
//     if (lower_bound_key != null...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `class`

```

class FlushListener : public rocksdb::EventListener {
public:
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `cnt`

```
size_t KVStore::KeyValueNum() const {
    size_t cnt = 0;
    rocksdb::ReadOptions read_option;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `code`

```
    if (!s.ok()) {
        switch (s.code()) {
            case rocksdb::Status::Code::kNotFound: {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `config`

```
        auto &file = v.back();
        auto *config = infinity::InfinityContext::instance().config();
        const auto &catalog_path = config->Catal...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `const`

```

void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `create_if_missing`

```
    db_path_ = db_path;
    options_.create_if_missing = true;
    options_.merge_operator = String2UInt64AddOperator::Create();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## D

### `Default`

```
    rocksdb::BackupEngine *backup_engine;
    rocksdb::Status s = rocksdb::BackupEngine::Open(rocksdb::Env::Default(), rocksdb::BackupEngineOptions(ba...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Delete`

```

Status KVInstance::Delete(const std::string &key) {
    //    LOG_TRACE(fmt::format("To delete key: {}", key));
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Destroy`

```

Status KVStore::Destroy(const std::string &db_path) {
    rocksdb::Options options;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `DestroyDB`

```

    if (auto s = rocksdb::DestroyDB(db_path, options); !s.ok()) {
        return Status::RocksDBError(std::move(s), fmt::format("rocksdb::DestroyDB: ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `db_path`

```

Status KVStore::Init(const std::string &db_path) {
    db_path_ = db_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `db_path_`

```
Status KVStore::Init(const std::string &db_path) {
    db_path_ = db_path;
    options_.create_if_missing = true;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `default`

```
import :infinity_context;
import :default_values;
import :utility;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `default_values`

```
import :infinity_context;
import :default_values;
import :utility;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `delete`

```

KVIterator::~KVIterator() { delete iterator_; }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `disable_wal`

```

Status KVStore::Put(const std::string &key, const std::string &value, bool disable_wal) {
    rocksdb::WriteOptions write_options;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## E

### `Env`

```
    rocksdb::BackupEngine *backup_engine;
    rocksdb::Status s = rocksdb::BackupEngine::Open(rocksdb::Env::Default(), rocksdb::BackupEngineOptions(ba...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `EventListener`

```

class FlushListener : public rocksdb::EventListener {
public:
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `else`

```
        iterator_->SeekToFirst();
    } else {
        iterator_->Seek(key);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `emplace_back`

```
    if (config != nullptr && config->StorageType() == StorageType::kMinio) {
        options_.listeners.emplace_back(std::make_shared<FlushListener>()...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `empty`

```
void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
        iterator_->SeekToFirst();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `exists`

```
        auto local_file_path = fmt::format("{}/{}", catalog_path, file);
        // if (!std::filesystem::exists(local_file_path)) {
        //     re...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## F

### `Flush`

```

class FlushListener : public rocksdb::EventListener {
public:
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `FlushJobInfo`

```

    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `FlushListener`

```

class FlushListener : public rocksdb::EventListener {
public:
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `FlushOptions`

```
Status KVStore::Flush() {
    rocksdb::FlushOptions flush_opts;
    rocksdb::Status s = transaction_db_->Flush(flush_opts);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `FlushWAL`

```
    if (!disable_wal) {
        transaction_db_->FlushWAL(false);
    }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `false`

```
        uint64_t manifest_file_size{};
        db->GetLiveFiles(local_live_files, &manifest_file_size, false);
        std::flat_set<std::string> loca...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `fast_rough_filter`

```
        auto value = iter->value().ToString();
        if (key.find("fast_rough_filter") == std::string::npos) {
            ss << key << " : " << val...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `file1`

```
            auto v = infinity::Partition(file, '/');
            auto &file1 = v.back();
            remote_file_path = fmt::format("{}/{}", S3_META_P...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `file_name`

```

bool IsSstFile(const std::string &file_name) { return file_name.find(".sst") != std::string::npos; }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `file_path`

```
    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
       ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `filesystem`

```
        auto local_file_path = fmt::format("{}/{}", catalog_path, file);
        // if (!std::filesystem::exists(local_file_path)) {
        //     re...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `filter`

```
        auto value = iter->value().ToString();
        if (key.find("fast_rough_filter") == std::string::npos) {
            ss << key << " : " << val...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `final`

```

    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `find`

```
        auto value = iter->value().ToString();
        if (key.find("fast_rough_filter") == std::string::npos) {
            ss << key << " : " << val...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `flat_set`

```
        db->GetLiveFiles(local_live_files, &manifest_file_size);
        std::flat_set<std::string> local_live_files_set{local_live_files};

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `flush_opts`

```
Status KVStore::Flush() {
    rocksdb::FlushOptions flush_opts;
    rocksdb::Status s = transaction_db_->Flush(flush_opts);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `fmt`

```
Status KVInstance::Put(const std::string &key, const std::string &value) {
    //    LOG_TRACE(fmt::format("To put key: {}, value: {}", key, value));
...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `format`

```
Status KVInstance::Put(const std::string &key, const std::string &value) {
    //    LOG_TRACE(fmt::format("To put key: {}, value: {}", key, value));
...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `found`

```
            case rocksdb::Status::Code::kNotFound: {
                return Status::NotFound(fmt::format("Key not found: {}", key));
            }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## G

### `Get`

```

Status KVInstance::Get(const std::string &key, std::string &value) {
    rocksdb::Status s = transaction_->Get(read_options_, key, &value);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetAllKeyValue`

```

std::vector<std::pair<std::string, std::string>> KVInstance::GetAllKeyValue() {
    std::vector<std::pair<std::string, std::string>> result;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetBackupInfo`

```

    backup_engine->GetBackupInfo(&backup_info_list, true);

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetForUpdate`

```

// Status KVInstance::GetForUpdate(const std::string &key, std::string &value) {
//     rocksdb::Status s = transaction_->GetForUpdate(read_options_,...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetInstance`

```

std::unique_ptr<KVInstance> KVStore::GetInstance() {
    std::unique_ptr<KVInstance> kv_instance = std::make_unique<KVInstance>();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetIterator`

```

std::unique_ptr<KVIterator> KVInstance::GetIterator() { return std::make_unique<KVIterator>(transaction_->GetIterator(read_options_)); }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetLiveFiles`

```
        uint64_t manifest_file_size{};
        db->GetLiveFiles(local_live_files, &manifest_file_size);
        std::flat_set<std::string> local_live_...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `GetSnapshot`

```
    kv_instance->transaction_ = transaction_db_->BeginTransaction(write_options_, txn_options_);
    kv_instance->read_options_.snapshot = kv_instance...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## I

### `IOStatus`

```

    rocksdb::IOStatus io_status = backup_engine->CreateNewBackup(transaction_db_);
    if (!io_status.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `InfinityContext`

```
        auto &file = v.back();
        auto *config = infinity::InfinityContext::instance().config();
        const auto &catalog_path = config->Catal...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Init`

```

Status KVStore::Init(const std::string &db_path) {
    db_path_ = db_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `IsSstFile`

```

bool IsSstFile(const std::string &file_name) { return file_name.find(".sst") != std::string::npos; }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Iterator`

```

KVIterator::KVIterator(rocksdb::Iterator *iterator_) : iterator_(iterator_) {}

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `import`

```

import :kv_store;
import :status;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:kv_store.impl;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `infinity_context`

```
import :storage;
import :infinity_context;
import :default_values;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:kv_store.impl;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `info`

```

    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `input_files`

```
        const auto &output_files = info.output_files;
        const auto &input_files = info.input_files;
        auto *config = infinity::InfinityCon...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `instance`

```
        auto &file = v.back();
        auto *config = infinity::InfinityContext::instance().config();
        const auto &catalog_path = config->Catal...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `io_status`

```

    rocksdb::IOStatus io_status = backup_engine->CreateNewBackup(transaction_db_);
    if (!io_status.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `iter`

```

KVIterator::KVIterator(rocksdb::Iterator *iterator_) : iterator_(iterator_) {}

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `iterate_lower_bound`

```
KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
        delete read_options_.iterate_lower_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `iterate_upper_bound`

```
    }
    if (read_options_.iterate_upper_bound != nullptr) {
        delete read_options_.iterate_upper_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `iterator_`

```

KVIterator::KVIterator(rocksdb::Iterator *iterator_) : iterator_(iterator_) {}

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `KVInstance`

```

KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `KVIterator`

```

KVIterator::KVIterator(rocksdb::Iterator *iterator_) : iterator_(iterator_) {}

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `KVStore`

```

Status KVStore::Init(const std::string &db_path) {
    db_path_ = db_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Key`

```
void KVIterator::Next() { iterator_->Next(); }
rocksdb::Slice KVIterator::Key() { return iterator_->key(); }
rocksdb::Slice KVIterator::Value() { retu...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `KeyValueNum`

```

size_t KVStore::KeyValueNum() const {
    size_t cnt = 0;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `key`

```

void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `kv_instance`

```
std::unique_ptr<KVInstance> KVStore::GetInstance() {
    std::unique_ptr<KVInstance> kv_instance = std::make_unique<KVInstance>();
    kv_instance->tr...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `kv_store`

```

module infinity_core:kv_store.impl;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        std::string msg = fmt::format("rocksdb::Transaction::Put key: {}, value: {}", key, value);
        LOG_DEBUG(msg);
        return Status::Rock...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `LOG_INFO`

```
    }
    LOG_INFO("KV store is stopped.");
    return Status::OK();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `LOG_TRACE`

```
Status KVInstance::Put(const std::string &key, const std::string &value) {
    //    LOG_TRACE(fmt::format("To put key: {}, value: {}", key, value));
...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `ListObjects`

```
        std::vector<std::string> remote_live_files;
        VirtualStore::ListObjects(S3_DEFAULT_BUCKET, S3_META_PREFIX, remote_live_files);
        s...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `listeners`

```
    if (config != nullptr && config->StorageType() == StorageType::kMinio) {
        options_.listeners.emplace_back(std::make_shared<FlushListener>()...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `local_file_path`

```
        auto remote_file_path = fmt::format("{}/{}", S3_META_SST_PREFIX, file);
        auto local_file_path = fmt::format("{}/{}", catalog_path, file...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `local_live_files`

```
        VirtualStore::UploadObject(local_file_path, remote_file_path);
        std::vector<std::string> local_live_files;
        uint64_t manifest_fi...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `local_live_files_set`

```
        db->GetLiveFiles(local_live_files, &manifest_file_size);
        std::flat_set<std::string> local_live_files_set{local_live_files};

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `logger`

```
import :rocksdb_merge_operator;
import :logger;
import :virtual_store;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `lower_bound_key`

```

// std::unique_ptr<KVIterator> KVInstance::GetIterator(const char *lower_bound_key, const char *upper_bound_key) {
//     if (lower_bound_key != null...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## M

### `Merge`

```

Status KVStore::Merge(const std::string &key, const std::string &value, bool disable_wal) {
    rocksdb::WriteOptions write_options;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `make_shared`

```
    if (config != nullptr && config->StorageType() == StorageType::kMinio) {
        options_.listeners.emplace_back(std::make_shared<FlushListener>()...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `make_unique`

```

std::unique_ptr<KVIterator> KVInstance::GetIterator() { return std::make_unique<KVIterator>(transaction_->GetIterator(read_options_)); }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `manifest_file_size`

```
        std::vector<std::string> local_live_files;
        uint64_t manifest_file_size{};
        db->GetLiveFiles(local_live_files, &manifest_file_si...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `manual_wal_flush`

```
    options_.avoid_flush_during_shutdown = true;
    options_.manual_wal_flush = true;
    write_options_.disableWAL = true;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `merge_operator`

```
import :status;
import :rocksdb_merge_operator;
import :logger;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `module`

```

module infinity_core:kv_store.impl;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `move`

```
        LOG_DEBUG(msg);
        return Status::RocksDBError(std::move(s), msg);
    }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `msg`

```
    if (!s.ok()) {
        std::string msg = fmt::format("rocksdb::Transaction::Put key: {}, value: {}", key, value);
        LOG_DEBUG(msg);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## N

### `NewIterator`

```
    rocksdb::ReadOptions read_option;
    std::unique_ptr<rocksdb::Iterator> iter{transaction_db_->NewIterator(read_option)};
    iter->SeekToFirst();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Next`

```
bool KVIterator::Valid() { return iterator_->Valid(); }
void KVIterator::Next() { iterator_->Next(); }
rocksdb::Slice KVIterator::Key() { return itera...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `NotFound`

```
        switch (s.code()) {
            case rocksdb::Status::Code::kNotFound: {
                return Status::NotFound(fmt::format("Key not found: {...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `new`

```
//     if (lower_bound_key != nullptr) {
//         read_options_.iterate_lower_bound = new rocksdb::Slice(lower_bound_key);
//     }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `not_fn`

```

        for (auto &file : local_live_files | std::views::filter(std::not_fn(IsSstFile))) {
            // upload to s3
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `npos`

```
        auto value = iter->value().ToString();
        if (key.find("fast_rough_filter") == std::string::npos) {
            ss << key << " : " << val...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `nullptr`

```
KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
        delete read_options_.iterate_lower_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## O

### `OnCompactionCompleted`

```

    void OnCompactionCompleted(rocksdb::DB *db, const rocksdb::CompactionJobInfo &info) final {
        // sst
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `OnFlushCompleted`

```

    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Open`

```

    rocksdb::Status s = rocksdb::TransactionDB::Open(options_, txn_db_options_, db_path_, &transaction_db_);
    if (!s.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Options`

```
    std::vector<std::pair<std::string, std::string>> result;
    rocksdb::ReadOptions read_option;
    std::unique_ptr<rocksdb::Iterator> iter{transac...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `options`

```
KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
        delete read_options_.iterate_lower_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `options_`

```
KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
        delete read_options_.iterate_lower_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `output_files`

```
        // sst
        const auto &output_files = info.output_files;
        const auto &input_files = info.input_files;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `override`

```
public:
    ~FlushListener() override = default;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## P

### `Partition`

```
        const auto &absolute_file_path = info.file_path;
        auto v = infinity::Partition(absolute_file_path, '/');
        auto &file = v.back();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Put`

```

Status KVInstance::Put(const std::string &key, const std::string &value) {
    //    LOG_TRACE(fmt::format("To put key: {}, value: {}", key, value));
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `pair`

```

std::vector<std::pair<std::string, std::string>> KVInstance::GetAllKeyValue() {
    std::vector<std::pair<std::string, std::string>> result;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `path`

```
    void OnFlushCompleted(rocksdb::DB *db, const rocksdb::FlushJobInfo &info) final {
        const auto &absolute_file_path = info.file_path;
       ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `public`

```

class FlushListener : public rocksdb::EventListener {
public:
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `push_back`

```
    for (; iter->Valid(); iter->Next()) {
        result.push_back({iter->key().ToString(), iter->value().ToString()});
    }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `put`

```
Status KVInstance::Put(const std::string &key, const std::string &value) {
    //    LOG_TRACE(fmt::format("To put key: {}, value: {}", key, value));
...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## R

### `ReadOptions`

```
    std::vector<std::pair<std::string, std::string>> result;
    rocksdb::ReadOptions read_option;
    std::unique_ptr<rocksdb::Iterator> iter{transac...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `RemoveObject`

```
            auto remote_file_path = fmt::format("{}/{}", S3_META_SST_PREFIX, file);
            VirtualStore::RemoveObject(remote_file_path);
        ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `RestoreDBFromLatestBackup`

```
    }
    s = backup_engine_ro->RestoreDBFromLatestBackup(db_path, db_path);
    if (!s.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `RestoreFromBackup`

```

Status KVStore::RestoreFromBackup(const std::string &backup_path, const std::string &db_path) {
    rocksdb::BackupEngineReadOnly *backup_engine_ro{}...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `RocksDBError`

```
        LOG_DEBUG(msg);
        return Status::RocksDBError(std::move(s), msg);
    }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Rollback`

```
}
Status KVInstance::Rollback() {
    rocksdb::Status s = transaction_->Rollback();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `read_option`

```
KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
        delete read_options_.iterate_lower_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `read_options_`

```
KVInstance::~KVInstance() {
    if (read_options_.iterate_lower_bound != nullptr) {
        delete read_options_.iterate_lower_bound;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `remote_file_path`

```
        // sst
        auto remote_file_path = fmt::format("{}/{}", S3_META_SST_PREFIX, file);
        auto local_file_path = fmt::format("{}/{}", cat...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `remote_live_files`

```

        std::vector<std::string> remote_live_files;
        VirtualStore::ListObjects(S3_DEFAULT_BUCKET, S3_META_PREFIX, remote_live_files);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `remote_live_files_set`

```
        VirtualStore::ListObjects(S3_DEFAULT_BUCKET, S3_META_PREFIX, remote_live_files);
        std::flat_set<std::string> remote_live_files_set{remo...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `result`

```
std::vector<std::pair<std::string, std::string>> KVInstance::GetAllKeyValue() {
    std::vector<std::pair<std::string, std::string>> result;
    rocks...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `return`

```

bool KVIterator::Valid() { return iterator_->Valid(); }
void KVIterator::Next() { iterator_->Next(); }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `rocksdb`

```
import :status;
import :rocksdb_merge_operator;
import :logger;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `rocksdb_merge_operator`

```
import :status;
import :rocksdb_merge_operator;
import :logger;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## S

### `S3_DEFAULT_BUCKET`

```
        std::vector<std::string> remote_live_files;
        VirtualStore::ListObjects(S3_DEFAULT_BUCKET, S3_META_PREFIX, remote_live_files);
        s...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `S3_META_PREFIX`

```
            auto &file1 = v.back();
            remote_file_path = fmt::format("{}/{}", S3_META_PREFIX, file1);
            local_file_path = fmt::for...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `S3_META_SST_PREFIX`

```
        // sst
        auto remote_file_path = fmt::format("{}/{}", S3_META_SST_PREFIX, file);
        auto local_file_path = fmt::format("{}/{}", cat...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Seek`

```

void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `SeekToFirst`

```
    if (key.empty()) {
        iterator_->SeekToFirst();
    } else {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Slice`

```
void KVIterator::Next() { iterator_->Next(); }
rocksdb::Slice KVIterator::Key() { return iterator_->key(); }
rocksdb::Slice KVIterator::Value() { retu...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Status`

```

Status KVInstance::Put(const std::string &key, const std::string &value) {
    //    LOG_TRACE(fmt::format("To put key: {}, value: {}", key, value));
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `StorageType`

```
    auto *config = infinity::InfinityContext::instance().config();
    if (config != nullptr && config->StorageType() == StorageType::kMinio) {
      ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `String2UInt64AddOperator`

```
    options_.create_if_missing = true;
    options_.merge_operator = String2UInt64AddOperator::Create();
    options_.avoid_flush_during_shutdown = tr...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `set_snapshot`

```

    txn_options_.set_snapshot = true;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `size_t`

```

size_t KVStore::KeyValueNum() const {
    size_t cnt = 0;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `snapshot`

```

    txn_options_.set_snapshot = true;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `sst`

```

bool IsSstFile(const std::string &file_name) { return file_name.find(".sst") != std::string::npos; }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `status`

```
import :kv_store;
import :status;
import :rocksdb_merge_operator;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `std`

```

void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `stopped`

```
    }
    LOG_INFO("KV store is stopped.");
    return Status::OK();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `storage`

```
import :virtual_store;
import :storage;
import :infinity_context;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `store`

```

module infinity_core:kv_store.impl;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `string`

```

void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `stringstream`

```
std::string KVInstance::ToString() const {
    std::stringstream ss;
    rocksdb::ReadOptions read_option;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `switch`

```
    if (!s.ok()) {
        switch (s.code()) {
            case rocksdb::Status::Code::kNotFound: {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## T

### `ToString`

```
    for (; iter->Valid(); iter->Next()) {
        result.push_back({iter->key().ToString(), iter->value().ToString()});
    }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Transaction`

```
    if (!s.ok()) {
        std::string msg = fmt::format("rocksdb::Transaction::Put key: {}, value: {}", key, value);
        LOG_DEBUG(msg);
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `TransactionDB`

```

    rocksdb::Status s = rocksdb::TransactionDB::Open(options_, txn_db_options_, db_path_, &transaction_db_);
    if (!s.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `transaction_`

```
    }
    if (transaction_) {
        delete transaction_;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `transaction_db_`

```

    rocksdb::Status s = rocksdb::TransactionDB::Open(options_, txn_db_options_, db_path_, &transaction_db_);
    if (!s.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `true`

```
    db_path_ = db_path;
    options_.create_if_missing = true;
    options_.merge_operator = String2UInt64AddOperator::Create();
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `txn_db_options_`

```

    rocksdb::Status s = rocksdb::TransactionDB::Open(options_, txn_db_options_, db_path_, &transaction_db_);
    if (!s.ok()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `txn_options_`

```

    txn_options_.set_snapshot = true;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## U

### `Uninit`

```

Status KVStore::Uninit() {
    if (transaction_db_) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `UploadObject`

```
        // }
        VirtualStore::UploadObject(local_file_path, remote_file_path);
        std::vector<std::string> local_live_files;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `uint64_t`

```
        std::vector<std::string> local_live_files;
        uint64_t manifest_file_size{};
        db->GetLiveFiles(local_live_files, &manifest_file_si...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<KVIterator> KVInstance::GetIterator() { return std::make_unique<KVIterator>(transaction_->GetIterator(read_options_)); }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `upload`

```
        for (auto &file : local_live_files | std::views::filter(std::not_fn(IsSstFile))) {
            // upload to s3
            auto v = infinity::...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `upper_bound_key`

```

// std::unique_ptr<KVIterator> KVInstance::GetIterator(const char *lower_bound_key, const char *upper_bound_key) {
//     if (lower_bound_key != null...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `utility`

```
import :default_values;
import :utility;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## V

### `Valid`

```

bool KVIterator::Valid() { return iterator_->Valid(); }
void KVIterator::Next() { iterator_->Next(); }
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Value`

```
rocksdb::Slice KVIterator::Key() { return iterator_->key(); }
rocksdb::Slice KVIterator::Value() { return iterator_->value(); }

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `VirtualStore`

```
        // }
        VirtualStore::UploadObject(local_file_path, remote_file_path);
        std::vector<std::string> local_live_files;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `value`

```
import :infinity_context;
import :default_values;
import :utility;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `vector`

```

std::vector<std::pair<std::string, std::string>> KVInstance::GetAllKeyValue() {
    std::vector<std::pair<std::string, std::string>> result;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `views`

```

        for (auto &file : local_live_files | std::views::filter(std::not_fn(IsSstFile))) {
            // upload to s3
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `virtual_store`

```
import :logger;
import :virtual_store;
import :storage;
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `void`

```

void KVIterator::Seek(const std::string &key) {
    if (key.empty()) {
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `WriteOptions`

```
Status KVStore::Put(const std::string &key, const std::string &value, bool disable_wal) {
    rocksdb::WriteOptions write_options;
    write_options.d...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `write_options`

```
    options_.manual_wal_flush = true;
    write_options_.disableWAL = true;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `write_options_`

```
    options_.manual_wal_flush = true;
    write_options_.disableWAL = true;

```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_store_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
