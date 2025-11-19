# Keywords Index: db_meta.cppm

**Source:** `src/storage/catalog/meta/db_meta.cppm`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](db_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `class`

```

class KVInstance;
struct DatabaseInfo;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `comment`

```

    Status InitSet(const std::string *comment = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `comment_`

```

    std::optional<std::string> comment_;
    std::optional<std::vector<std::string>> table_id_strs_;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `const`

```
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `create_table_ts`

```

    Status GetTableID(const std::string &table_name, std::string &table_key, std::string &table_id_str, TxnTimeStamp &create_table_ts);

```

[↑ Back to docs](db_meta_cppm_docs.md)


## D

### `DBMeta`

```

export class DBMeta {
public:
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `DatabaseInfo`

```
class KVInstance;
struct DatabaseInfo;
class NewTxn;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `db_id_str`

```
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `db_id_str_`

```

    std::string db_id_str_{};
    std::string db_name_{};
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `db_meta`

```

export module infinity_core:db_meta;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `db_name`

```
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `db_name_`

```
    std::string db_id_str_{};
    std::string db_name_{};
    NewTxn *txn_{};
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](db_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `export`

```

export module infinity_core:db_meta;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)


## G

### `GetComment`

```
private:
    Status GetComment(std::string *&comment);
    Status LoadTableIDs();
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `GetDBTag`

```
    Status LoadTableIDs();
    std::string GetDBTag(const std::string &tag) const;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `GetDatabaseInfo`

```

    std::tuple<std::shared_ptr<DatabaseInfo>, Status> GetDatabaseInfo();

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `GetNextTableID`

```

    std::tuple<std::string, Status> GetNextTableID();

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `GetTableID`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `GetTableIDs`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `InitSet`

```

    Status InitSet(const std::string *comment = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `import`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:db_meta;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:db_meta;

```

[↑ Back to docs](db_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
struct DatabaseInfo;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `kv_instance`

```
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string &db_name...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance *kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](db_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `LoadTableIDs`

```
    Status GetComment(std::string *&comment);
    Status LoadTableIDs();
    std::string GetDBTag(const std::string &tag) const;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](db_meta_cppm_docs.md)


## M

### `MetaCache`

```
class NewTxn;
class MetaCache;
class MetaTableCache;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `MetaTableCache`

```
class MetaCache;
class MetaTableCache;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `meta_cache`

```
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string &db_name...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `meta_cache_`

```
    KVInstance *kv_instance_{};
    MetaCache *meta_cache_{};

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `module`

```

export module infinity_core:db_meta;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](db_meta_cppm_docs.md)


## N

### `NewTxn`

```
struct DatabaseInfo;
class NewTxn;
class MetaCache;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `nullptr`

```

    Status InitSet(const std::string *comment = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `optional`

```

    std::optional<std::string> comment_;
    std::optional<std::vector<std::string>> table_id_strs_;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `private`

```

private:
    Status GetComment(std::string *&comment);
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `public`

```
export class DBMeta {
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
```

[↑ Back to docs](db_meta_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `return`

```

    KVInstance *kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](db_meta_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `SetNextTableID`

```

    Status SetNextTableID(const std::string &table_id_str);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `Status`

```

    Status InitSet(const std::string *comment = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `shared_ptr`

```

    std::tuple<std::shared_ptr<DatabaseInfo>, Status> GetDatabaseInfo();

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `status`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `std`

```
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `string`

```
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `struct`

```
class KVInstance;
struct DatabaseInfo;
class NewTxn;
```

[↑ Back to docs](db_meta_cppm_docs.md)


## T

### `TxnTimeStamp`

```

    Status GetTableID(const std::string &table_name, std::string &table_key, std::string &table_id_str, TxnTimeStamp &create_table_ts);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_id_str`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_id_strs`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_id_strs_`

```
    std::optional<std::string> comment_;
    std::optional<std::vector<std::string>> table_id_strs_;
    std::optional<std::vector<std::string>> table...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_key`

```

    Status GetTableID(const std::string &table_name, std::string &table_key, std::string &table_id_str, TxnTimeStamp &create_table_ts);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_name`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_names`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `table_names_`

```
    std::optional<std::vector<std::string>> table_id_strs_;
    std::optional<std::vector<std::string>> table_names_;
};
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `tag`

```
    Status LoadTableIDs();
    std::string GetDBTag(const std::string &tag) const;

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `tuple`

```

    std::tuple<std::shared_ptr<DatabaseInfo>, Status> GetDatabaseInfo();

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `txn`

```
public:
    DBMeta(const std::string &db_id_str, const std::string &db_name, NewTxn *txn);
    DBMeta(const std::string &db_id_str, const std::string ...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `txn_`

```
    std::string db_name_{};
    NewTxn *txn_{};
    TxnTimeStamp txn_begin_ts_{};
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `txn_begin_ts_`

```
    NewTxn *txn_{};
    TxnTimeStamp txn_begin_ts_{};
    KVInstance *kv_instance_{};
```

[↑ Back to docs](db_meta_cppm_docs.md)


## U

### `UninitSet`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `UsageFlag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](db_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `vector`

```

    Status GetTableIDs(std::vector<std::string> *&table_id_strs, std::vector<std::string> **table_names = nullptr);

```

[↑ Back to docs](db_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](db_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](db_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](db_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
