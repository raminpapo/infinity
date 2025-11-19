# Keywords Index: logical_command_impl.cpp

**Source:** `src/planner/node/logical_command_impl.cpp`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `auto`

```
            ss << std::string(space, ' ') << arrow_str << "Dump index: ";
            auto *dump_index_info = static_cast<DumpIndexCmd *>(command_info...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `break`

```
            ss << std::string(space, ' ') << arrow_str << "Use table: " << use_cmd_info->db_name();
            break;
        }
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `CREATE`

```
                case SnapshotOp::kCreate: {
                    ss << "CREATE ";
                    break;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Check`

```
        }
        case CommandType::kCheckTable: {
            CheckTable *check_table_info = (CheckTable *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `CheckTable`

```
        }
        case CommandType::kCheckTable: {
            CheckTable *check_table_info = (CheckTable *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Cleanup`

```
        }
        case CommandType::kCleanup: {
            ss << std::string(space, ' ') << arrow_str << "Cleanup";
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalCommand::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `CommandType`

```
    switch (command_info_->type()) {
        case CommandType::kUse: {
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `case`

```
    switch (command_info_->type()) {
        case CommandType::kUse: {
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `check_table_info`

```
        case CommandType::kCheckTable: {
            CheckTable *check_table_info = (CheckTable *)(command_info_.get());
            ss << std::string...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `column_binding`

```

import :column_binding;
import :logical_node_type;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `command`

```

module infinity_core:logical_command.impl;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `command_content`

```
            auto *test_command_info = static_cast<TestCmd *>(command_info_.get());
            ss << std::string(space, ' ') << arrow_str << "Test com...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `command_info_`

```

    switch (command_info_->type()) {
        case CommandType::kUse: {
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `command_statement`

```
import data_type;
import command_statement;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalCommand::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## D

### `DATABASE`

```
                case SnapshotScope::kDatabase: {
                    ss << "DATABASE ";
                    break;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `DROP`

```
                case SnapshotOp::kDrop: {
                    ss << "DROP ";
                    break;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalCommand::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<Data...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Dump`

```
        }
        case CommandType::kDumpIndex: {
            ss << std::string(space, ' ') << arrow_str << "Dump index: ";
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `DumpIndexCmd`

```
            ss << std::string(space, ' ') << arrow_str << "Dump index: ";
            auto *dump_index_info = static_cast<DumpIndexCmd *>(command_info...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import command_statement;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `db_name`

```
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arrow_str << "Use table: " << use_cmd...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `dump_index_info`

```
            ss << std::string(space, ' ') << arrow_str << "Dump index: ";
            auto *dump_index_info = static_cast<DumpIndexCmd *>(command_info...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## E

### `Export`

```
        }
        case CommandType::kExport: {
            ExportCmd *export_cmd_info = (ExportCmd *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `ExportCmd`

```
        case CommandType::kExport: {
            ExportCmd *export_cmd_info = (ExportCmd *)(command_info_.get());
            ss << std::string(space,...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `ExportType`

```
            switch (export_cmd_info->export_type()) {
                case ExportType::kProfileRecord: {
                    ss << "Profile Record: " ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `else`

```
                ss << "Set session variable: ";
            } else {
                ss << "Set global variable: ";
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `emplace_back`

```
    std::shared_ptr<std::vector<std::string>> result = std::make_shared<std::vector<std::string>>();
    result->emplace_back("OK");
    return result...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `export_cmd_info`

```
        case CommandType::kExport: {
            ExportCmd *export_cmd_info = (ExportCmd *)(command_info_.get());
            ss << std::string(space,...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `export_type`

```
            ss << std::string(space, ' ') << arrow_str << "Export ";
            switch (export_cmd_info->export_type()) {
                case Export...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `file_no`

```
                case ExportType::kProfileRecord: {
                    ss << "Profile Record: " << export_cmd_info->file_no();
                }
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalCommand::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalCommand::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_s...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalCommand::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<Data...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `get`

```
        case CommandType::kUse: {
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arr...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `global`

```
            } else {
                ss << "Set global variable: ";
            }
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Invalid`

```
                }
                case SetVarType::kInvalid: {
                    UnrecoverableError("Invalid variable type.");
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `i64`

```

std::string LogicalCommand::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `import`

```

import :logical_command;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `index`

```
        case CommandType::kDumpIndex: {
            ss << std::string(space, ' ') << arrow_str << "Dump index: ";
            auto *dump_index_info = ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `index_name`

```
            auto *dump_index_info = static_cast<DumpIndexCmd *>(command_info_.get());
            ss << dump_index_info->db_name() << "." << dump_inde...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_command.impl;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_command.impl;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `infinity_exception`

```
import :logical_node_type;
import :infinity_exception;
import :logical_command;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `LogicalCommand`

```

std::vector<ColumnBinding> LogicalCommand::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_type = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    result_type-...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `logical_command`

```

module infinity_core:logical_command.impl;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `logical_node_type`

```
import :column_binding;
import :logical_node_type;
import :infinity_exception;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalCommand::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sh...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_command.impl;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `operation`

```
            ss << std::string(space, ' ') << arrow_str << "Snapshot command: ";
            switch (snapshot_info->operation()) {
                case...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## P

### `Profile`

```
            switch (export_cmd_info->export_type()) {
                case ExportType::kProfileRecord: {
                    ss << "Profile Record: " ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## R

### `RESTORE`

```
                case SnapshotOp::kRestore: {
                    ss << "RESTORE ";
                    break;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Record`

```
            switch (export_cmd_info->export_type()) {
                case ExportType::kProfileRecord: {
                    ss << "Profile Record: " ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::string>> LogicalCommand::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sh...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `result_type`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalCommand::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataT...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `return`

```

std::vector<ColumnBinding> LogicalCommand::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## S

### `SYSTEM`

```
                case SnapshotScope::kSystem: {
                    ss << "SYSTEM ";
                    break;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Set`

```
        }
        case CommandType::kSet: {
            SetCmd *set_cmd_info = (SetCmd *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `SetCmd`

```
        case CommandType::kSet: {
            SetCmd *set_cmd_info = (SetCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arr...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `SetScope`

```
            ss << std::string(space, ' ') << arrow_str;
            if (set_cmd_info->scope() == SetScope::kSession) {
                ss << "Set sess...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `SetVarType`

```
            switch (set_cmd_info->value_type()) {
                case SetVarType::kBool: {
                    ss << set_cmd_info->var_name() << " = ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Snapshot`

```
        }
        case CommandType::kSnapshot: {
            auto *snapshot_info = static_cast<SnapshotCmd *>(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `SnapshotCmd`

```
        case CommandType::kSnapshot: {
            auto *snapshot_info = static_cast<SnapshotCmd *>(command_info_.get());
            ss << std::strin...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `SnapshotOp`

```
            switch (snapshot_info->operation()) {
                case SnapshotOp::kCreate: {
                    ss << "CREATE ";
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `SnapshotScope`

```
            switch (snapshot_info->scope()) {
                case SnapshotScope::kSystem: {
                    ss << "SYSTEM ";
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `scope`

```
            ss << std::string(space, ' ') << arrow_str;
            if (set_cmd_info->scope() == SetScope::kSession) {
                ss << "Set sess...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `session`

```
            if (set_cmd_info->scope() == SetScope::kSession) {
                ss << "Set session variable: ";
            } else {
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `set_cmd_info`

```
        case CommandType::kSet: {
            SetCmd *set_cmd_info = (SetCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arr...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<std::string>> LogicalCommand::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_s...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `size`

```

    space += arrow_str.size();

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `snapshot`

```
        case CommandType::kSnapshot: {
            auto *snapshot_info = static_cast<SnapshotCmd *>(command_info_.get());
            ss << std::strin...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `snapshot_info`

```
        case CommandType::kSnapshot: {
            auto *snapshot_info = static_cast<SnapshotCmd *>(command_info_.get());
            ss << std::strin...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `static_cast`

```
            ss << std::string(space, ' ') << arrow_str << "Dump index: ";
            auto *dump_index_info = static_cast<DumpIndexCmd *>(command_info...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalCommand::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_s...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalCommand::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `switch`

```

    switch (command_info_->type()) {
        case CommandType::kUse: {
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## T

### `TABLE`

```
                case SnapshotScope::kTable: {
                    ss << "TABLE ";
                    break;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Test`

```
        }
        case CommandType::kTestCommand: {
            auto *test_command_info = static_cast<TestCmd *>(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `TestCmd`

```
        case CommandType::kTestCommand: {
            auto *test_command_info = static_cast<TestCmd *>(command_info_.get());
            ss << std::st...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `ToString`

```

std::string LogicalCommand::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `table`

```
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arrow_str << "Use table: " << use_cmd...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `table_name`

```
            CheckTable *check_table_info = (CheckTable *)(command_info_.get());
            ss << std::string(space, ' ') << arrow_str << "Check table...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `test_command_info`

```
        case CommandType::kTestCommand: {
            auto *test_command_info = static_cast<TestCmd *>(command_info_.get());
            ss << std::st...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `type`

```
import :column_binding;
import :logical_node_type;
import :infinity_exception;
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `UnrecoverableError`

```
                case SetVarType::kInvalid: {
                    UnrecoverableError("Invalid variable type.");
                }
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `Use`

```
    switch (command_info_->type()) {
        case CommandType::kUse: {
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `UseCmd`

```
        case CommandType::kUse: {
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arr...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `use_cmd_info`

```
        case CommandType::kUse: {
            UseCmd *use_cmd_info = (UseCmd *)(command_info_.get());
            ss << std::string(space, ' ') << arr...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `value_bool`

```
                case SetVarType::kBool: {
                    ss << set_cmd_info->var_name() << " = " << set_cmd_info->value_bool();
                 ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `value_double`

```
                case SetVarType::kDouble: {
                    ss << set_cmd_info->var_name() << " = " << set_cmd_info->value_double();
             ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `value_int`

```
                case SetVarType::kInteger: {
                    ss << set_cmd_info->var_name() << " = " << set_cmd_info->value_int();
               ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `value_str`

```
                case SetVarType::kString: {
                    ss << set_cmd_info->var_name() << " = " << set_cmd_info->value_str();
                ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `value_type`

```
            }
            switch (set_cmd_info->value_type()) {
                case SetVarType::kBool: {
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `var_name`

```
                case SetVarType::kBool: {
                    ss << set_cmd_info->var_name() << " = " << set_cmd_info->value_bool();
                 ...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `variable`

```
            if (set_cmd_info->scope() == SetScope::kSession) {
                ss << "Set session variable: ";
            } else {
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalCommand::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_command_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
