# Keywords Index: txn_context.cppm

**Source:** `src/storage/new_txn/txn_context.cppm`
**Total Keywords:** 110

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `AddOperation`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `begin_ts_`

```
    TransactionID txn_id_{};
    TxnTimeStamp begin_ts_{};
    TxnTimeStamp commit_ts_{UNCOMMIT_TS};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `bool`

```

    bool is_write_transaction_{false};
    bool replay_{false};
```

[↑ Back to docs](txn_context_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `can`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `commit_ts_`

```
    TxnTimeStamp begin_ts_{};
    TxnTimeStamp commit_ts_{UNCOMMIT_TS};
    TxnTimeStamp kv_commit_ts_{UNCOMMIT_TS};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `const`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_context_cppm_docs.md)


## D

### `debugging`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `default_values`

```
import :txn_state;
import :default_values;

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `export`

```

export module infinity_core:txn_context;

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## F

### `false`

```

    bool is_write_transaction_{false};
    bool replay_{false};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## G

### `GetOperations`

```
    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<s...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## H

### `history`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_context_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `import`

```

import :txn_state;
import :default_values;
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `infinity`

```

export module infinity_core:txn_context;

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:txn_context;

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `is_write_transaction_`

```

    bool is_write_transaction_{false};
    bool replay_{false};
```

[↑ Back to docs](txn_context_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `kv_commit_ts_`

```
    TxnTimeStamp commit_ts_{UNCOMMIT_TS};
    TxnTimeStamp kv_commit_ts_{UNCOMMIT_TS};
    TxnTimeStamp last_kv_commit_ts_{};
```

[↑ Back to docs](txn_context_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `last_commit_ts_`

```
    TxnTimeStamp last_kv_commit_ts_{};
    TxnTimeStamp last_commit_ts_{};
    TxnState state_{TxnState::kStarted};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `last_kv_commit_ts_`

```
    TxnTimeStamp kv_commit_ts_{UNCOMMIT_TS};
    TxnTimeStamp last_kv_commit_ts_{};
    TxnTimeStamp last_commit_ts_{};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](txn_context_cppm_docs.md)


## M

### `Make`

```
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes.
    static std::shared_pt...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `make_shared`

```
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes.
    static std::shared_pt...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `module`

```

export module infinity_core:txn_context;

```

[↑ Back to docs](txn_context_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `operation`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `operation_text`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `operations_`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_context_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `purposes`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `push_back`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## R

### `replay_`

```
    bool is_write_transaction_{false};
    bool replay_{false};

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `return`

```
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes.
    static std::shared_pt...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_context_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `shared_ptr`

```
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes.
    static std::shared_pt...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `state_`

```
    TxnTimeStamp last_commit_ts_{};
    TxnState state_{TxnState::kStarted};
    TransactionType txn_type_{TransactionType::kInvalid};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `static`

```
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes.
    static std::shared_pt...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `std`

```
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes.
    static std::shared_pt...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `store`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `string`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `struct`

```

export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purpose...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## T

### `This`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `ToString`

```
    std::vector<std::shared_ptr<std::string>> GetOperations() const { return operations_; }
    std::string ToString();

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `TransactionID`

```

    TransactionID txn_id_{};
    TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `TransactionType`

```
    TxnState state_{TxnState::kStarted};
    TransactionType txn_type_{TransactionType::kInvalid};

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `TxnContext`

```

export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purpose...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `TxnState`

```
    TxnTimeStamp last_commit_ts_{};
    TxnState state_{TxnState::kStarted};
    TransactionType txn_type_{TransactionType::kInvalid};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `TxnTimeStamp`

```
    TransactionID txn_id_{};
    TxnTimeStamp begin_ts_{};
    TxnTimeStamp commit_ts_{UNCOMMIT_TS};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `text_`

```

    std::shared_ptr<std::string> text_{};
    std::vector<std::shared_ptr<std::string>> operations_;
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `transaction`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `txn_context`

```

export module infinity_core:txn_context;

```

[↑ Back to docs](txn_context_cppm_docs.md)

### `txn_id_`

```

    TransactionID txn_id_{};
    TxnTimeStamp begin_ts_{};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `txn_state`

```

import :txn_state;
import :default_values;
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `txn_type_`

```
    TxnState state_{TxnState::kStarted};
    TransactionType txn_type_{TransactionType::kInvalid};

```

[↑ Back to docs](txn_context_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    TxnTimeStamp begin_ts_{};
    TxnTimeStamp commit_ts_{UNCOMMIT_TS};
    TxnTimeStamp kv_commit_ts_{UNCOMMIT_TS};
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `used`

```
export struct TxnContext {
    // This struct is used to store the operation history of a transaction. This history can be used for debugging purposes...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `vector`

```
    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<s...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `void`

```

    void AddOperation(const std::shared_ptr<std::string> &operation_text) { operations_.push_back(operation_text); }
    std::vector<std::shared_ptr<...
```

[↑ Back to docs](txn_context_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_context_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_context_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_context_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
