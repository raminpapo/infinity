# Keywords Index: new_txn_store.cppm

**Source:** `src/storage/new_txn/new_txn_store.cppm`
**Total Keywords:** 108

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `AccessState`

```
struct DeleteState;
struct AccessState;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `BGTaskProcessor`

```
export class NewTxn;
class BGTaskProcessor;
struct DataBlock;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `BufferManager`

```
struct DataBlock;
class BufferManager;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `class`

```

export class NewTxn;
class BGTaskProcessor;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `command_statement`

```

import command_statement;
import extra_ddl_info;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `commit`

```
private:
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
    std::unique_ptr<DeleteState> undo_delete_state...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `const`

```

    Status Delete(const std::vector<RowID> &row_ids);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## D

### `DataBlock`

```
class BGTaskProcessor;
struct DataBlock;
class BufferManager;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `Delete`

```

struct DeleteState;
struct AccessState;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `DeleteState`

```

struct DeleteState;
struct AccessState;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `db_id_str`

```
public:
    NewTxnTableStore1 *GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `delete`

```

    DeleteState &delete_state() const { return *delete_state_; }
    DeleteState &undo_delete_state();
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `delete_state`

```

    DeleteState &delete_state() const { return *delete_state_; }
    DeleteState &undo_delete_state();
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `delete_state_`

```

    DeleteState &delete_state() const { return *delete_state_; }
    DeleteState &undo_delete_state();
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `export`

```

export module infinity_core:new_txn_store;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `extra_ddl_info`

```
import command_statement;
import extra_ddl_info;
import internal_types;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## G

### `GetNewTxnTableStore1`

```
public:
    NewTxnTableStore1 *GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `import`

```

import :status;
import :index_base;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `index_base`

```
import :status;
import :index_base;
import :meta_key;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:new_txn_store;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:new_txn_store;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `internal_types`

```
import extra_ddl_info;
import internal_types;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
struct WalSegmentInfo;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `meta_key`

```
import :index_base;
import :meta_key;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `module`

```

export module infinity_core:new_txn_store;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## N

### `NewTxn`

```

export class NewTxn;
class BGTaskProcessor;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `NewTxnStore`

```

export class NewTxnStore {
public:
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `NewTxnTableStore1`

```

export class NewTxnTableStore1 {
public:
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `new_txn_store`

```

export module infinity_core:new_txn_store;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `operation`

```
private:
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
    std::unique_ptr<DeleteState> undo_delete_state...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `private`

```

private:
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `public`

```
export class NewTxnTableStore1 {
public:
    NewTxnTableStore1();
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## R

### `RowID`

```

    Status Delete(const std::vector<RowID> &row_ids);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `return`

```

    DeleteState &delete_state() const { return *delete_state_; }
    DeleteState &undo_delete_state();
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `rollback`

```
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
    std::unique_ptr<DeleteState> undo_delete_state_{}; // U...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `row_ids`

```

    Status Delete(const std::vector<RowID> &row_ids);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `Status`

```

    Status Delete(const std::vector<RowID> &row_ids);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `status`

```

import :status;
import :index_base;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `string`

```
public:
    NewTxnTableStore1 *GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `struct`

```
class BGTaskProcessor;
struct DataBlock;
class BufferManager;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## T

### `table_id_str`

```
public:
    NewTxnTableStore1 *GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `txn_tables_store1_`

```
private:
    std::unordered_map<std::string, std::unique_ptr<NewTxnTableStore1>> txn_tables_store1_{};
};
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `Used`

```
private:
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
    std::unique_ptr<DeleteState> undo_delete_state...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `undo_delete_state`

```
    DeleteState &delete_state() const { return *delete_state_; }
    DeleteState &undo_delete_state();

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `undo_delete_state_`

```
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
    std::unique_ptr<DeleteState> undo_delete_state_{}; // U...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `unique_ptr`

```
private:
    std::unique_ptr<DeleteState> delete_state_{};      // Used for commit delete operation
    std::unique_ptr<DeleteState> undo_delete_state...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `unordered_map`

```
private:
    std::unordered_map<std::string, std::unique_ptr<NewTxnTableStore1>> txn_tables_store1_{};
};
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `vector`

```

    Status Delete(const std::vector<RowID> &row_ids);

```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `WalCmdDumpIndexV2`

```
struct WalSegmentInfo;
struct WalCmdDumpIndexV2;

```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `WalSegmentInfo`

```
class KVInstance;
struct WalSegmentInfo;
struct WalCmdDumpIndexV2;
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
