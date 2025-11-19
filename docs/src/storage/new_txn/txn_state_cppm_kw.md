# Keywords Index: txn_state.cppm

**Source:** `src/storage/new_txn/txn_state.cppm`
**Total Keywords:** 127

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `AddColumn`

```
    kAlterIndex,
    kAddColumn,
    kSetCommand,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Append`

```
    kNewCheckpoint,
    kAppend,
    kUpdate,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `alter_index`

```
        case TransactionType::kAlterIndex: {
            return "alter_index";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `break`

```
        default: {
            break;
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Cleanup`

```
    kDropColumn,
    kCleanup,
    kCreateTableSnapshot
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Committed`

```
    kCommitting,
    kCommitted,
    kRollbacking,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Committing`

```
    kStarted,
    kCommitting,
    kCommitted,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `CreateDB`

```
    kCompact,
    kCreateDB,
    kCreateTable,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `CreateIndex`

```
    kRenameTable,
    kCreateIndex,
    kDropIndex,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `CreateTable`

```
    kCreateDB,
    kCreateTable,
    kRestoreTable,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `CreateTableSnapshot`

```
    kCleanup,
    kCreateTableSnapshot
};
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `case`

```
    switch (txn_state) {
        case TxnState::kNotStarted: {
            return "Not Started";
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `checkpoint`

```
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it's a checkpoint txn
    kRead,      ...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `class`

```

export enum class TxnState {
    kNotStarted,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `compact`

```
        case TransactionType::kCompact: {
            return "compact";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_state_cppm_docs.md)


## D

### `Delete`

```
    kImport,
    kDelete,
    kCompact,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Develop`

```
export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Developer`

```
export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `DropColumn`

```
    kSetCommand,
    kDropColumn,
    kCleanup,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `DropDB`

```
    kRestoreDatabase,
    kDropDB,
    kDropTable,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `DropIndex`

```
    kCreateIndex,
    kDropIndex,
    kDumpMemIndex,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `DropTable`

```
    kDropDB,
    kDropTable,
    kRenameTable,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Dummy`

```
    kRead,              // Developer know it's a read txn
    kDummy,
    kReplay,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Dump`

```
    kDropIndex,
    kDumpMemIndex,
    kOptimizeIndex,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `default`

```
        }
        default: {
            break;
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `doesn`

```
export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `enum`

```

export enum class TxnState {
    kNotStarted,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `export`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_state_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Invalid`

```
    kRollbacked,
    kInvalid,
};
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `import`

```

import :infinity_exception;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `index`

```
        case TransactionType::kOptimizeIndex: {
            return "optimize_index";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `infinity`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `inline`

```

export inline std::string TxnState2Str(TxnState txn_state) {
    switch (txn_state) {
```

[↑ Back to docs](txn_state_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `know`

```
export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](txn_state_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `mem`

```
        case TransactionType::kDumpMemIndex: {
            return "Dump mem index";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `module`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)


## N

### `NewCheckpoint`

```
    kRecovery,
    kNewCheckpoint,
    kAppend,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Normal`

```
    }
    return "Normal";
}
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Not`

```
export enum class TxnState {
    kNotStarted,
    kStarted,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `optimize_index`

```
        case TransactionType::kOptimizeIndex: {
            return "optimize_index";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_state_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## R

### `Read`

```
    kSkippedCheckpoint, // Develop know it's a checkpoint txn
    kRead,              // Developer know it's a read txn
    kDummy,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Recovery`

```
    kReplay,
    kRecovery,
    kNewCheckpoint,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `RenameTable`

```
    kDropTable,
    kRenameTable,
    kCreateIndex,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Replay`

```
    kDummy,
    kReplay,
    kRecovery,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `RestoreDatabase`

```
    kRestoreTable,
    kRestoreDatabase,
    kDropDB,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `RestoreTable`

```
    kCreateTable,
    kRestoreTable,
    kRestoreDatabase,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Rollbacked`

```
    kRollbacking,
    kRollbacked,
    kInvalid,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Rollbacking`

```
    kCommitted,
    kRollbacking,
    kRollbacked,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `read`

```
    kSkippedCheckpoint, // Develop know it's a checkpoint txn
    kRead,              // Developer know it's a read txn
    kDummy,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `return`

```
        case TxnState::kNotStarted: {
            return "Not Started";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_state_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `SetCommand`

```
    kAddColumn,
    kSetCommand,
    kDropColumn,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Skipped_Checkpoint`

```
        case TransactionType::kSkippedCheckpoint: {
            return "Skipped_Checkpoint";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `Started`

```
export enum class TxnState {
    kNotStarted,
    kStarted,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `state`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `string`

```

export inline std::string TxnState2Str(TxnState txn_state) {
    switch (txn_state) {
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `switch`

```
export inline std::string TxnState2Str(TxnState txn_state) {
    switch (txn_state) {
        case TxnState::kNotStarted: {
```

[↑ Back to docs](txn_state_cppm_docs.md)


## T

### `TransactionType`

```

export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `TransactionType2Str`

```

export inline std::string TransactionType2Str(TransactionType txn_type) {
    switch (txn_type) {
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `TxnState`

```

export enum class TxnState {
    kNotStarted,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `TxnState2Str`

```

export inline std::string TxnState2Str(TxnState txn_state) {
    switch (txn_state) {
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `transaction`

```
    }
    UnrecoverableError("Invalid transaction state.");
    return std::string{};
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `txn`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `txn_state`

```

export module infinity_core:txn_state;

```

[↑ Back to docs](txn_state_cppm_docs.md)

### `txn_type`

```

export inline std::string TransactionType2Str(TransactionType txn_type) {
    switch (txn_type) {
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `type`

```
export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `UnrecoverableError`

```
    }
    UnrecoverableError("Invalid transaction state.");
    return std::string{};
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `update`

```
        case TransactionType::kUpdate: {
            return "update";
        }
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_state_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `what`

```
export enum class TransactionType {
    kInvalid,           // Developer doesn't know what type is this txn
    kSkippedCheckpoint, // Develop know it...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_state_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_state_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_state_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
