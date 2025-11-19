# Keywords Index: catalog_meta_impl.cpp

**Source:** `src/storage/catalog/meta/catalog_meta_impl.cpp`
**Total Keywords:** 174

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `AddMetaCache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        txn_->AddMetaCache(std::make_shared<MetaDbCache>(db_name, std::stoull(db_id_str), max_commit_t...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `auto`

```

    auto iter2 = kv_instance_->GetIterator();
    iter2->Seek(db_key_prefix);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `BeginTS`

```
    }
    read_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `CatalogDbPrefix`

```

    std::string db_key_prefix = KeyEncode::CatalogDbPrefix(db_name);

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `CatalogMeta`

```

CatalogMeta::CatalogMeta(NewTxn *txn) : txn_(txn) {
    if (txn == nullptr) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `cache`

```
import :storage;
import :meta_cache;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `catalog_meta`

```

module infinity_core:catalog_meta.impl;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `commit_ts`

```
            db_key = db_cache->db_key();
            create_ts = db_cache->commit_ts();
            LOG_TRACE(fmt::format("Get db meta from cache, db:...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `commit_ts_str`

```
    for (size_t i = 0; i < db_kvs.size(); ++i) {
        std::string commit_ts_str = GetLastPartOfKey(db_kvs[i].first, '|');
        TxnTimeStamp comm...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `const`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `create_ts`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## D

### `DBNotExist`

```
            if (db_cache->is_dropped()) {
                return Status::DBNotExist(db_name);
            }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `DropDBKey`

```
    std::string drop_db_ts{};
    kv_instance_->Get(KeyEncode::DropDBKey(db_name, max_commit_ts, db_id_str), drop_db_ts);

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_cache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaDbCache> db_cache = meta_cache_->GetDb(db_name, this->read_ts_);
        i...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_id`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_id_str`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_id_strs`

```

Status CatalogMeta::GetDBIDs(std::vector<std::string> *&db_id_strs, std::vector<std::string> **db_names) {
    Status status = LoadDBIDs();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_id_strs_`

```

    db_id_strs = &*db_id_strs_;
    if (db_names) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_key`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_key_prefix`

```

    std::string db_key_prefix = KeyEncode::CatalogDbPrefix(db_name);

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_kv`

```

    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_kvs`

```

    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_kvs_map`

```
    std::vector<std::string> db_names;
    std::map<std::string, std::vector<std::pair<std::string, std::string>>> db_kvs_map;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_name`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_names`

```

Status CatalogMeta::GetDBIDs(std::vector<std::string> *&db_id_strs, std::vector<std::string> **db_names) {
    Status status = LoadDBIDs();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `db_names_`

```
    if (db_names) {
        *db_names = &*db_names_;
    }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `default_values`

```
import :kv_utility;
import :default_values;
import :new_txn;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `drop_db_ts`

```

    std::string drop_db_ts{};
    kv_instance_->Get(KeyEncode::DropDBKey(db_name, max_commit_ts, db_id_str), drop_db_ts);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `emplace_back`

```
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToString()...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `empty`

```

    if (!drop_db_ts.empty() && std::stoull(drop_db_ts) <= read_ts_) {
        //        db_cache = std::make_shared<MetaDbCache>(db_name, std::stoull...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `end`

```
        size_t start = KeyEncode::kCatalogDbHeader.size();
        size_t end = key_str.find('|', start);
        std::string db_name = key_str.substr...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## F

### `false`

```
    if (txn_ != nullptr and txn_->readonly()) {
        txn_->AddMetaCache(std::make_shared<MetaDbCache>(db_name, std::stoull(db_id_str), max_commit_t...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `find`

```
        size_t start = KeyEncode::kCatalogDbHeader.size();
        size_t end = key_str.find('|', start);
        std::string db_name = key_str.substr...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `first`

```
    for (size_t i = 0; i < db_kvs.size(); ++i) {
        std::string commit_ts_str = GetLastPartOfKey(db_kvs[i].first, '|');
        TxnTimeStamp comm...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `fmt`

```
            create_ts = db_cache->commit_ts();
            LOG_TRACE(fmt::format("Get db meta from cache, db: {}, db_id: {}, commit_ts: {}", db_name, ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `format`

```
            create_ts = db_cache->commit_ts();
            LOG_TRACE(fmt::format("Get db meta from cache, db: {}, db_id: {}, commit_ts: {}", db_name, ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `from`

```
            create_ts = db_cache->commit_ts();
            LOG_TRACE(fmt::format("Get db meta from cache, db: {}, db_id: {}, commit_ts: {}", db_name, ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## G

### `Get`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `GetDBID`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `GetDBIDs`

```

Status CatalogMeta::GetDBIDs(std::vector<std::string> *&db_id_strs, std::vector<std::string> **db_names) {
    Status status = LoadDBIDs();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `GetDb`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaDbCache> db_cache = meta_cache_->GetDb(db_name, this->read_ts_);
        i...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `GetIterator`

```

    auto iter2 = kv_instance_->GetIterator();
    iter2->Seek(db_key_prefix);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `GetLastPartOfKey`

```
    for (size_t i = 0; i < db_kvs.size(); ++i) {
        std::string commit_ts_str = GetLastPartOfKey(db_kvs[i].first, '|');
        TxnTimeStamp comm...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `get`

```
        std::shared_ptr<MetaDbCache> db_cache = meta_cache_->GetDb(db_name, this->read_ts_);
        if (db_cache.get() != nullptr) {
            if (...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `import`

```

import :catalog_meta;
import :kv_code;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:catalog_meta.impl;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:catalog_meta.impl;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :kv_store;
import :infinity_exception;
import :kv_utility;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `is_dropped`

```
        if (db_cache.get() != nullptr) {
            if (db_cache->is_dropped()) {
                return Status::DBNotExist(db_name);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `iter2`

```

    auto iter2 = kv_instance_->GetIterator();
    iter2->Seek(db_key_prefix);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `KVInstance`

```

CatalogMeta::CatalogMeta(KVInstance *kv_instance, MetaCache *meta_cache)
    : read_ts_{MAX_TIMESTAMP}, kv_instance_{kv_instance}, meta_cache_(meta_c...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Key`

```

    std::string db_key_prefix = KeyEncode::CatalogDbPrefix(db_name);

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `KeyEncode`

```

    std::string db_key_prefix = KeyEncode::CatalogDbPrefix(db_name);

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `key_str`

```
    while (iter2->Valid() && iter2->Key().starts_with(KeyEncode::kCatalogDbHeader)) {
        std::string key_str = iter2->Key().ToString();
        s...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `kv_code`

```
import :catalog_meta;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `kv_instance`

```
    read_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `kv_instance_`

```
    read_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :infinity_exception;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `kv_utility`

```
import :infinity_exception;
import :kv_utility;
import :default_values;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `LOG_TRACE`

```
            create_ts = db_cache->commit_ts();
            LOG_TRACE(fmt::format("Get db meta from cache, db: {}, db_id: {}, commit_ts: {}", db_name, ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `LoadDBIDs`

```
Status CatalogMeta::GetDBIDs(std::vector<std::string> *&db_id_strs, std::vector<std::string> **db_names) {
    Status status = LoadDBIDs();
    if (!s...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
CatalogMeta::CatalogMeta(KVInstance *kv_instance, MetaCache *meta_cache)
    : read_ts_{MAX_TIMESTAMP}, kv_instance_{kv_instance}, meta_cache_(meta_ca...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `MetaCache`

```

CatalogMeta::CatalogMeta(KVInstance *kv_instance, MetaCache *meta_cache)
    : read_ts_{MAX_TIMESTAMP}, kv_instance_{kv_instance}, meta_cache_(meta_c...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `MetaDbCache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaDbCache> db_cache = meta_cache_->GetDb(db_name, this->read_ts_);
        i...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `make_shared`

```
    if (!drop_db_ts.empty() && std::stoull(drop_db_ts) <= read_ts_) {
        //        db_cache = std::make_shared<MetaDbCache>(db_name, std::stoull(...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `map`

```
    std::vector<std::string> db_names;
    std::map<std::string, std::vector<std::pair<std::string, std::string>>> db_kvs_map;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `max`

```

    size_t max_visible_db_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `max_commit_ts`

```
    size_t max_visible_db_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
    for (size_t i = 0; i < db_kvs.size(); ++...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `max_visible_db_index`

```

    size_t max_visible_db_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `meta`

```

module infinity_core:catalog_meta.impl;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `meta_cache`

```
import :storage;
import :meta_cache;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `meta_cache_`

```
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
}
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `move`

```

    db_id_strs_ = std::move(db_id_strs);
    db_names_ = std::move(db_names);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## N

### `NewTxn`

```

CatalogMeta::CatalogMeta(NewTxn *txn) : txn_(txn) {
    if (txn == nullptr) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Next`

```
        db_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToString());
        iter2->Next();
    }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Null`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `new_txn`

```
import :default_values;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :storage;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `nullptr`

```
CatalogMeta::CatalogMeta(NewTxn *txn) : txn_(txn) {
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `numeric_limits`

```

    size_t max_visible_db_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## P

### `Put`

```
        //        db_cache = std::make_shared<MetaDbCache>(db_name, std::stoull(db_id_str), max_commit_ts, db_key, true);
        //        meta_cache...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `pair`

```

    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `pointer`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `push_back`

```
            if (drop_db_ts.empty() || std::stoull(drop_db_ts) > read_ts_) {
                db_id_strs.push_back(db_id);
                db_names.push...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## R

### `read_ts_`

```
    }
    read_ts_ = txn->BeginTS();
    kv_instance_ = txn_->kv_instance();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `readonly`

```

    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaDbCache> db_cache = meta_cache_->GetDb(db_name, this->read_ts_);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `return`

```
            if (db_cache->is_dropped()) {
                return Status::DBNotExist(db_name);
            }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Seek`

```
    auto iter2 = kv_instance_->GetIterator();
    iter2->Seek(db_key_prefix);

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Status`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `second`

```
    db_key = db_kvs[max_visible_db_index].first;
    db_id_str = db_kvs[max_visible_db_index].second;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `shared_ptr`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaDbCache> db_cache = meta_cache_->GetDb(db_name, this->read_ts_);
        i...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `size`

```

    if (db_kvs.size() == 0) {
        return Status::DBNotExist(db_name);
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `size_t`

```

    size_t max_visible_db_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `start`

```
    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.em...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `starts_with`

```
    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.em...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `status`

```
Status CatalogMeta::GetDBIDs(std::vector<std::string> *&db_id_strs, std::vector<std::string> **db_names) {
    Status status = LoadDBIDs();
    if (!s...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `storage`

```
import :new_txn_manager;
import :storage;
import :meta_cache;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `stoull`

```
        std::string commit_ts_str = GetLastPartOfKey(db_kvs[i].first, '|');
        TxnTimeStamp commit_ts = std::stoull(commit_ts_str);
        if (c...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `string`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `substr`

```
        size_t end = key_str.find('|', start);
        std::string db_name = key_str.substr(start, end - start);
        db_kvs_map[db_name].emplace_b...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## T

### `ToString`

```
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToString()...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `TxnID`

```
    if (txn_ != nullptr and txn_->readonly()) {
        txn_->AddMetaCache(std::make_shared<MetaDbCache>(db_name, std::stoull(db_id_str), max_commit_t...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `TxnTimeStamp`

```

Status CatalogMeta::GetDBID(const std::string &db_name, std::string &db_key, std::string &db_id_str, TxnTimeStamp &create_ts) {

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `to_string`

```
            }
            db_id_str = std::to_string(db_cache->db_id());
            db_key = db_cache->db_key();
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `true`

```
    if (!drop_db_ts.empty() && std::stoull(drop_db_ts) <= read_ts_) {
        //        db_cache = std::make_shared<MetaDbCache>(db_name, std::stoull(...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `txn`

```
import :default_values;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `txn_`

```
import :new_txn;
import :new_txn_manager;
import :storage;
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `txn_mgr`

```
    kv_instance_ = txn_->kv_instance();
    meta_cache_ = txn_->txn_mgr()->storage()->meta_cache();
}
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## V

### `Valid`

```
    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.em...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Value`

```
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToString()...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `vector`

```

    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `while`

```
    std::vector<std::pair<std::string, std::string>> db_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(db_key_prefix)) {
        db_kvs.em...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
