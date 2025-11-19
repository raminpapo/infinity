# Keywords Index: db_meta_impl.cpp

**Source:** `src/storage/catalog/meta/db_meta_impl.cpp`
**Total Keywords:** 243

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `AddCacheInfo`

```
        if (db_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
            txn_->AddCacheInfo(std::make_shared<DBCacheCommentInfo>(db...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `AddMetaCache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        txn_->AddMetaCache(
            std::make_shared<MetaTableCache>(db_id, table_name, std::stoul...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `all`

```
Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `auto`

```

    auto iter = kv_instance_->GetIterator();
    iter->Seek(db_table_prefix);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `BeginTS`

```
    }
    txn_begin_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `CatalogDbTablePrefix`

```

    std::string db_table_prefix = KeyEncode::CatalogDbTablePrefix(db_id_str_);

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `CatalogDbTagKey`

```

std::string DBMeta::GetDBTag(const std::string &tag) const { return KeyEncode::CatalogDbTagKey(db_id_str_, tag); }

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `CatalogTablePrefix`

```

    std::string table_key_prefix = KeyEncode::CatalogTablePrefix(db_id_str_, table_name);
    auto iter2 = kv_instance_->GetIterator();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Create`

```

    // Create next table id;
    SetNextTableID("0");
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `cache`

```
import :new_txn_manager;
import :meta_cache;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `called`

```
Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `cause`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Fail to get next table id from kv store, key: {}, cause: {}", next_table_id_key, statu...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `clean`

```
Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `cleanup`

```
Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `code`

```
import :db_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `comment`

```

Status DBMeta::InitSet(const std::string *comment) {
    if (comment) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `comment_`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `comment_str`

```

        std::string comment_str;
        std::string db_comment_key = GetDBTag("comment");
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `commit_ts`

```
            table_key = table_cache->table_key();
            create_table_ts = table_cache->commit_ts();
            LOG_TRACE(fmt::format("Get table...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `commit_ts_str`

```
        for (size_t i = 0; i < table_kv.size(); ++i) {
            std::string commit_ts_str = GetLastPartOfKey(table_kv[i].first, '|');
            T...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `const`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `create_table_ts`

```

Status DBMeta::GetTableID(const std::string &table_name, std::string &table_key, std::string &table_id_str, TxnTimeStamp &create_table_ts) {

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## D

### `DBCacheCommentInfo`

```
        if (db_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
            txn_->AddCacheInfo(std::make_shared<DBCacheCommentInfo>(db...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `DBMeta`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `DatabaseInfo`

```

std::tuple<std::shared_ptr<DatabaseInfo>, Status> DBMeta::GetDatabaseInfo() {
    Status status;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Delete`

```
        std::string table_key = iter->Key().ToString();
        status = kv_instance_->Delete(table_key);
        if (!status.ok()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `DropTableKey`

```
    std::string drop_table_ts{};
    kv_instance_->Get(KeyEncode::DropTableKey(db_id_str_, table_name, table_id_str, max_commit_ts), drop_table_ts);

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `data`

```
Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `database`

```
Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_`

```

module infinity_core:db_meta.impl;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_cache`

```
    if (!comment_) {
        std::shared_ptr<MetaDbCache> db_cache = nullptr;
        if (txn_ != nullptr and txn_->readonly()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_comment`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_comment_`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_comment_key`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_entry_dir_`

```
    db_info->db_comment_ = std::make_shared<std::string>(*db_comment);
    db_info->db_entry_dir_ = std::make_shared<std::string>(fmt::format("db_{}",...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_id`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_id_str`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_id_str_`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_info`

```

    std::shared_ptr<DatabaseInfo> db_info = std::make_shared<DatabaseInfo>();

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_meta`

```

module infinity_core:db_meta.impl;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_name`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_name_`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_next_table_id_key`

```
    // Delete table comment
    std::string db_next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
    status = kv_instance_->Delete(db_next_table_id_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `db_table_prefix`

```

    std::string db_table_prefix = KeyEncode::CatalogDbTablePrefix(db_id_str_);

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `default_values`

```
import :meta_info;
import :default_values;
import :new_txn;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `drop_table_ts`

```

    std::string drop_table_ts{};
    kv_instance_->Get(KeyEncode::DropTableKey(db_id_str_, table_name, table_id_str, max_commit_ts), drop_table_ts);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        Status status = kv_instance_->Get(db_comment_key, comment_str);
        if (!status.ok() && status.code() != ErrorCode::kNotFound) {
         ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `emplace_back`

```
    while (iter2->Valid() && iter2->Key().starts_with(table_key_prefix)) {
        table_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `empty`

```

    if (table_kvs.empty()) {
        return Status::TableNotExist(table_name);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `end`

```
        size_t start = db_table_prefix.size();
        size_t end = key_str.find('|', start);
        std::string table_id_str = iter2->Value().ToStri...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## F

### `Fail`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Fail to get next table id from kv store, key: {}, cause: {}", next_table_id_key, statu...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `false`

```
        txn_->AddMetaCache(
            std::make_shared<MetaTableCache>(db_id, table_name, std::stoull(table_id_str), max_commit_ts, table_key, false...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `find`

```
        size_t start = db_table_prefix.size();
        size_t end = key_str.find('|', start);
        std::string table_id_str = iter2->Value().ToStri...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `first`

```
    for (size_t i = 0; i < table_kvs.size(); ++i) {
        TxnTimeStamp commit_ts = infinity::GetTimestampFromKey(table_kvs[i].first);
        if (co...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `fmt`

```
                if (db_cache->get_comment()) {
                    LOG_TRACE(fmt::format("Get db comment from db: {}", db_name_));
                   ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `format`

```
                if (db_cache->get_comment()) {
                    LOG_TRACE(fmt::format("Get db comment from db: {}", db_name_));
                   ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `found`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) {
            // "comment" not found is ok
            return status;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `from`

```
                if (db_cache->get_comment()) {
                    LOG_TRACE(fmt::format("Get db comment from db: {}", db_name_));
                   ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## G

### `Get`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetComment`

```

Status DBMeta::GetComment(std::string *&comment) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetDBTag`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetDatabaseInfo`

```

std::tuple<std::shared_ptr<DatabaseInfo>, Status> DBMeta::GetDatabaseInfo() {
    Status status;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetDb`

```
        if (txn_ != nullptr and txn_->readonly()) {
            db_cache = meta_cache_->GetDb(db_name_, txn_begin_ts_);
            if (db_cache.get()...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetIterator`

```

    auto iter = kv_instance_->GetIterator();
    iter->Seek(db_table_prefix);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetLastPartOfKey`

```
        for (size_t i = 0; i < table_kv.size(); ++i) {
            std::string commit_ts_str = GetLastPartOfKey(table_kv[i].first, '|');
            T...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetNextTableID`

```

std::tuple<std::string, Status> DBMeta::GetNextTableID() {
    std::string next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetTable`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetTableID`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetTableIDs`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `GetTimestampFromKey`

```
    for (size_t i = 0; i < table_kvs.size(); ++i) {
        TxnTimeStamp commit_ts = infinity::GetTimestampFromKey(table_kvs[i].first);
        if (co...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `get`

```
            db_cache = meta_cache_->GetDb(db_name_, txn_begin_ts_);
            if (db_cache.get() != nullptr) {
                if (db_cache->get_com...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `get_comment`

```
            if (db_cache.get() != nullptr) {
                if (db_cache->get_comment()) {
                    LOG_TRACE(fmt::format("Get db comment ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `InitSet`

```

Status DBMeta::InitSet(const std::string *comment) {
    if (comment) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `import`

```

import :db_meta;
import :kv_code;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:db_meta.impl;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:db_meta.impl;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :kv_store;
import :infinity_exception;
import :meta_info;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `is_dropped`

```
        if (table_cache.get() != nullptr) {
            if (table_cache->is_dropped()) {
                return Status::TableNotExist(table_name);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `iter`

```

    auto iter = kv_instance_->GetIterator();
    iter->Seek(db_table_prefix);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `iter2`

```
    std::string table_key_prefix = KeyEncode::CatalogTablePrefix(db_id_str_, table_name);
    auto iter2 = kv_instance_->GetIterator();
    iter2->See...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `KVInstance`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, KVInstance *kv_instance, MetaCache *meta_cache)
    : db_id_str_(db_id_str),...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Key`

```

    std::string db_table_prefix = KeyEncode::CatalogDbTablePrefix(db_id_str_);

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `KeyEncode`

```

    std::string db_table_prefix = KeyEncode::CatalogDbTablePrefix(db_id_str_);

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `key`

```
    if (comment) {
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `key_str`

```
    while (iter2->Valid() && iter2->Key().starts_with(db_table_prefix)) {
        std::string key_str = iter2->Key().ToString();
        size_t start ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `kv_code`

```
import :db_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `kv_instance`

```
    txn_begin_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `kv_instance_`

```
    txn_begin_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :infinity_exception;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `kv_utility`

```
import :utility;
import :kv_utility;
import :new_txn_manager;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `LOG_TRACE`

```
                if (db_cache->get_comment()) {
                    LOG_TRACE(fmt::format("Get db comment from db: {}", db_name_));
                   ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `LoadTableIDs`

```
    if (!table_id_strs_ || !table_names_) {
        Status status = LoadTableIDs();
        if (!status.ok()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `lock`

```
Status DBMeta::GetComment(std::string *&comment) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!comment_) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `lock_guard`

```
Status DBMeta::GetComment(std::string *&comment) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!comment_) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, KVInstance *kv_instance, MetaCache *meta_cache)
    : db_id_str_(db_id_str), ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `MetaCache`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, KVInstance *kv_instance, MetaCache *meta_cache)
    : db_id_str_(db_id_str),...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `MetaDbCache`

```
    if (!comment_) {
        std::shared_ptr<MetaDbCache> db_cache = nullptr;
        if (txn_ != nullptr and txn_->readonly()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `MetaTableCache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaTableCache> table_cache = meta_cache_->GetTable(db_id, table_name, txn_beg...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `make_shared`

```
        if (db_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
            txn_->AddCacheInfo(std::make_shared<DBCacheCommentInfo>(db...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `map`

```

    std::map<std::string, std::vector<std::pair<std::string, std::string>>> table_kvs_map;
    std::string db_table_prefix = KeyEncode::CatalogDbTabl...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `max`

```

    size_t max_visible_table_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `max_commit_ts`

```
    size_t max_visible_table_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
    for (size_t i = 0; i < table_kvs.size...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `max_visible_table_index`

```

    size_t max_visible_table_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Fail to get next table id from kv store, key: {}, cause: {}", next_table_id_key, statu...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `meta`

```

module infinity_core:db_meta.impl;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `meta_cache`

```
import :new_txn_manager;
import :meta_cache;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `meta_cache_`

```
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
}
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `meta_info`

```
import :infinity_exception;
import :meta_info;
import :default_values;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `module`

```

module infinity_core:db_meta.impl;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `move`

```
        }
        comment_ = std::move(comment_str);

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `mtx_`

```
Status DBMeta::GetComment(std::string *&comment) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!comment_) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `mutex`

```
Status DBMeta::GetComment(std::string *&comment) {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!comment_) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## N

### `NEXT_TABLE_ID`

```
    // Delete table comment
    std::string db_next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
    status = kv_instance_->Delete(db_next_table_id_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `NewTxn`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Next`

```
    // Create next table id;
    SetNextTableID("0");

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Null`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `new_next_table_id_str`

```
    ++next_table_id;
    std::string new_next_table_id_str = std::to_string(next_table_id);
    status = SetNextTableID(new_next_table_id_str);
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `new_txn`

```
import :default_values;
import :new_txn;
import :utility;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `new_txn_manager`

```
import :kv_utility;
import :new_txn_manager;
import :meta_cache;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `next`

```

    // Create next table id;
    SetNextTableID("0");
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `next_table_id`

```
    // Delete table comment
    std::string db_next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
    status = kv_instance_->Delete(db_next_table_id_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `next_table_id_key`

```
    // Delete table comment
    std::string db_next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
    status = kv_instance_->Delete(db_next_table_id_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `next_table_id_str`

```
    std::string next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
    std::string next_table_id_str;
    Status status = kv_instance_->Get(next_tabl...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `nullptr`

```
DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if (...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `numeric_limits`

```

    size_t max_visible_table_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## P

### `Put`

```
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
        if (!status.ok(...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `pair`

```

    std::vector<std::pair<std::string, std::string>> table_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(table_key_prefix)) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `pointer`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## R

### `RenameTableKey`

```
    std::string rename_table_ts{};
    kv_instance_->Get(KeyEncode::RenameTableKey(db_id_str_, table_name, table_id_str, max_commit_ts), rename_table_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `readonly`

```
        std::shared_ptr<MetaDbCache> db_cache = nullptr;
        if (txn_ != nullptr and txn_->readonly()) {
            db_cache = meta_cache_->GetDb...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `rename_table_ts`

```

    std::string rename_table_ts{};
    kv_instance_->Get(KeyEncode::RenameTableKey(db_id_str_, table_name, table_id_str, max_commit_ts), rename_table...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `return`

```

const std::string &DBMeta::db_id_str() const { return db_id_str_; }

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Seek`

```
    auto iter = kv_instance_->GetIterator();
    iter->Seek(db_table_prefix);
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `SetNextTableID`

```
    // Create next table id;
    SetNextTableID("0");

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Status`

```

Status DBMeta::InitSet(const std::string *comment) {
    if (comment) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `second`

```

    table_id_str = table_kvs[max_visible_table_index].second;
    table_key = table_kvs[max_visible_table_index].first;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `shared_ptr`

```
    if (!comment_) {
        std::shared_ptr<MetaDbCache> db_cache = nullptr;
        if (txn_ != nullptr and txn_->readonly()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `size`

```

    size_t max_visible_table_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `size_t`

```

    size_t max_visible_table_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `start`

```
    iter->Seek(db_table_prefix);
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
        std::string table_key = iter->Key().T...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `starts_with`

```
    iter->Seek(db_table_prefix);
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
        std::string table_key = iter->Key().T...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `status`

```
        std::string db_comment_key = GetDBTag("comment");
        Status status = kv_instance_->Put(db_comment_key, *comment);
        if (!status.ok(...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `storage`

```
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
}
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `store`

```
import :kv_code;
import :kv_store;
import :infinity_exception;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `stoull`

```

    u64 db_id = std::stoull(db_id_str_);
    if (txn_ != nullptr and txn_->readonly()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `string`

```

DBMeta::DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn) : db_id_str_(db_id_str), db_name_(db_name), txn_(txn) {
    if ...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `substr`

```
        std::string table_id_str = iter2->Value().ToString();
        std::string table_name = key_str.substr(start, end - start);
        table_kvs_m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## T

### `TableNotExist`

```
            if (table_cache->is_dropped()) {
                return Status::TableNotExist(table_name);
            }
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `ToString`

```
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
        std::string table_key = iter->Key().ToString();
        status = kv_in...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `TxnID`

```
        txn_->AddMetaCache(
            std::make_shared<MetaTableCache>(db_id, table_name, std::stoull(table_id_str), max_commit_ts, table_key, false...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `TxnTimeStamp`

```

Status DBMeta::GetTableID(const std::string &table_name, std::string &table_key, std::string &table_id_str, TxnTimeStamp &create_table_ts) {

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table`

```

    // Create next table id;
    SetNextTableID("0");
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_cache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaTableCache> table_cache = meta_cache_->GetTable(db_id, table_name, txn_beg...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_id`

```
    // Delete table comment
    std::string db_next_table_id_key = GetDBTag(NEXT_TABLE_ID.data());
    status = kv_instance_->Delete(db_next_table_id_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_id_ref`

```
        if (max_visible_table_index != std::numeric_limits<size_t>::max()) {
            const std::string &table_id_ref = table_kv[max_visible_table_...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_id_str`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_id_strs`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_id_strs_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!table_id_strs_ || !table_names_) {
        Status status = LoadTableIDs();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_key`

```
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
        std::string table_key = iter->Key().ToString();
        status = kv_in...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_key_prefix`

```

    std::string table_key_prefix = KeyEncode::CatalogTablePrefix(db_id_str_, table_name);
    auto iter2 = kv_instance_->GetIterator();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_kv`

```

    std::vector<std::pair<std::string, std::string>> table_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(table_key_prefix)) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_kvs`

```

    std::vector<std::pair<std::string, std::string>> table_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(table_key_prefix)) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_kvs_map`

```

    std::map<std::string, std::vector<std::pair<std::string, std::string>>> table_kvs_map;
    std::string db_table_prefix = KeyEncode::CatalogDbTabl...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_name`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_names`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `table_names_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!table_id_strs_ || !table_names_) {
        Status status = LoadTableIDs();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `tag`

```

std::string DBMeta::GetDBTag(const std::string &tag) const { return KeyEncode::CatalogDbTagKey(db_id_str_, tag); }

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `to_string`

```
            }
            table_id_str = std::to_string(table_cache->table_id());
            table_key = table_cache->table_key();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::shared_ptr<DatabaseInfo>, Status> DBMeta::GetDatabaseInfo() {
    Status status;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `txn`

```
import :default_values;
import :new_txn;
import :utility;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `txn_`

```
import :kv_utility;
import :new_txn_manager;
import :meta_cache;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `txn_begin_ts_`

```
    }
    txn_begin_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `txn_mgr`

```
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
}
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## U

### `UninitSet`

```

Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `u64`

```

    u64 db_id = std::stoull(db_id_str_);
    if (txn_ != nullptr and txn_->readonly()) {
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status DBMeta::UninitSet(UsageFlag usage_flag) {
    // called by cleanup to clean all data of the database.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `utility`

```
import :new_txn;
import :utility;
import :kv_utility;
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## V

### `Valid`

```
    iter->Seek(db_table_prefix);
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
        std::string table_key = iter->Key().T...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Value`

```
    while (iter2->Valid() && iter2->Key().starts_with(table_key_prefix)) {
        table_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `vector`

```

Status DBMeta::GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names) {
    std::lock_guard<std::mutex> lock(m...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `while`

```
    iter->Seek(db_table_prefix);
    while (iter->Valid() && iter->Key().starts_with(db_table_prefix)) {
        std::string table_key = iter->Key().T...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
