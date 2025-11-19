# Keywords Index: command_statement.h

**Source:** `src/parser/statement/command_statement.h`
**Total Keywords:** 159

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](command_statement_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](command_statement_h_docs.md)

### `BaseStatement`

```

class CommandStatement final : public BaseStatement {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `Boolean`

```
            case SetVarType::kBool: {
                return "Boolean";
            }
```

[↑ Back to docs](command_statement_h_docs.md)

### `base_statement`

```

#include "base_statement.h"
#include "statement_common.h"
```

[↑ Back to docs](command_statement_h_docs.md)

### `bool`

```
public:
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scop...
```

[↑ Back to docs](command_statement_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)

### `CheckTable`

```
    kExport,
    kCheckTable,
    kCleanup,
```

[↑ Back to docs](command_statement_h_docs.md)

### `CleanupCmd`

```

class CleanupCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `CommandInfo`

```

class CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `CommandStatement`

```

class CommandStatement final : public BaseStatement {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `CommandType`

```

enum class CommandType {
    kInvalid,
```

[↑ Back to docs](command_statement_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `case`

```
        switch (value_type_) {
            case SetVarType::kBool: {
                return "Boolean";
```

[↑ Back to docs](command_statement_h_docs.md)

### `char`

```
public:
    explicit UseCmd(const char *db_name) : CommandInfo(CommandType::kUse), db_name_(db_name) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `class`

```

enum class CommandType {
    kInvalid,
```

[↑ Back to docs](command_statement_h_docs.md)

### `command_content`

```
public:
    TestCmd(std::string command_content) : CommandInfo(CommandType::kTestCommand), command_content_(std::move(command_content)) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `command_content_`

```
public:
    TestCmd(std::string command_content) : CommandInfo(CommandType::kTestCommand), command_content_(std::move(command_content)) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `command_info_`

```

    std::shared_ptr<CommandInfo> command_info_{};

```

[↑ Back to docs](command_statement_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](command_statement_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `const`

```

    [[nodiscard]] virtual std::string ToString() const = 0;

```

[↑ Back to docs](command_statement_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](command_statement_h_docs.md)


## D

### `Double`

```

enum class SetVarType { kBool, kInteger, kDouble, kString, kInvalid };

```

[↑ Back to docs](command_statement_h_docs.md)

### `DumpIndexCmd`

```

class DumpIndexCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `db_name`

```
public:
    explicit UseCmd(const char *db_name) : CommandInfo(CommandType::kUse), db_name_(db_name) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `db_name_`

```
public:
    explicit UseCmd(const char *db_name) : CommandInfo(CommandType::kUse), db_name_(db_name) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `default`

```

    virtual ~CommandInfo() = default;

```

[↑ Back to docs](command_statement_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](command_statement_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](command_statement_h_docs.md)

### `double`

```

    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, double value_double)
        : CommandInfo(CommandType::kSet), scope_(scope),...
```

[↑ Back to docs](command_statement_h_docs.md)


## E

### `ExportCmd`

```

class ExportCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `ExportType`

```

enum class ExportType {
    kProfileRecord,
```

[↑ Back to docs](command_statement_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](command_statement_h_docs.md)

### `enum`

```

enum class CommandType {
    kInvalid,
```

[↑ Back to docs](command_statement_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `explicit`

```
public:
    explicit CommandInfo(CommandType type) : type_(type) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `export_type`

```
public:
    explicit ExportCmd(const char *file_name, ExportType export_type, int64_t file_no)
        : CommandInfo(CommandType::kExport), file_name_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `export_type_`

```
    explicit ExportCmd(const char *file_name, ExportType export_type, int64_t file_no)
        : CommandInfo(CommandType::kExport), file_name_(file_na...
```

[↑ Back to docs](command_statement_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `file_name`

```
public:
    explicit ExportCmd(const char *file_name, ExportType export_type, int64_t file_no)
        : CommandInfo(CommandType::kExport), file_name_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `file_name_`

```
    explicit ExportCmd(const char *file_name, ExportType export_type, int64_t file_no)
        : CommandInfo(CommandType::kExport), file_name_(file_na...
```

[↑ Back to docs](command_statement_h_docs.md)

### `file_no`

```
public:
    explicit ExportCmd(const char *file_name, ExportType export_type, int64_t file_no)
        : CommandInfo(CommandType::kExport), file_name_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `file_no_`

```
    explicit ExportCmd(const char *file_name, ExportType export_type, int64_t file_no)
        : CommandInfo(CommandType::kExport), file_name_(file_na...
```

[↑ Back to docs](command_statement_h_docs.md)

### `final`

```

class UseCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](command_statement_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `Integer`

```

enum class SetVarType { kBool, kInteger, kDouble, kString, kInvalid };

```

[↑ Back to docs](command_statement_h_docs.md)

### `Invalid`

```
enum class CommandType {
    kInvalid,
    kUse,
```

[↑ Back to docs](command_statement_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](command_statement_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](command_statement_h_docs.md)

### `include`

```

#include "base_statement.h"
#include "statement_common.h"
```

[↑ Back to docs](command_statement_h_docs.md)

### `index_name`

```
public:
    explicit DumpIndexCmd(const char *db_name, const char *table_name, const char *index_name)
        : CommandInfo(CommandType::kDumpIndex),...
```

[↑ Back to docs](command_statement_h_docs.md)

### `index_name_`

```
    explicit DumpIndexCmd(const char *db_name, const char *table_name, const char *index_name)
        : CommandInfo(CommandType::kDumpIndex), db_name...
```

[↑ Back to docs](command_statement_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](command_statement_h_docs.md)

### `inline`

```

    [[nodiscard]] inline SetScope scope() const { return scope_; }
    [[nodiscard]] inline std::string var_name() const { return var_name_; }
```

[↑ Back to docs](command_statement_h_docs.md)

### `int64_t`

```

    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, int64_t value_int)
        : CommandInfo(CommandType::kSet), scope_(scope), v...
```

[↑ Back to docs](command_statement_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](command_statement_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](command_statement_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](command_statement_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `move`

```
    SetCmd(SetScope scope, SetVarType value_type, std::string var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scope), var_...
```

[↑ Back to docs](command_statement_h_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](command_statement_h_docs.md)

### `name_`

```
public:
    explicit UseCmd(const char *db_name) : CommandInfo(CommandType::kUse), db_name_(db_name) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](command_statement_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] virtual std::string ToString() const = 0;

```

[↑ Back to docs](command_statement_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `nullopt`

```
public:
    SnapshotCmd(std::string name, SnapshotOp op, SnapshotScope scope, std::optional<std::string> object_name = std::nullopt)
        : Command...
```

[↑ Back to docs](command_statement_h_docs.md)

### `nullptr`

```
    explicit DumpIndexCmd(const char *db_name, const char *table_name, const char *index_name)
        : CommandInfo(CommandType::kDumpIndex), db_name...
```

[↑ Back to docs](command_statement_h_docs.md)


## O

### `object_name`

```
public:
    SnapshotCmd(std::string name, SnapshotOp op, SnapshotScope scope, std::optional<std::string> object_name = std::nullopt)
        : Command...
```

[↑ Back to docs](command_statement_h_docs.md)

### `object_name_`

```
    SnapshotCmd(std::string name, SnapshotOp op, SnapshotScope scope, std::optional<std::string> object_name = std::nullopt)
        : CommandInfo(Com...
```

[↑ Back to docs](command_statement_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](command_statement_h_docs.md)

### `operation`

```
    SnapshotCmd(std::string name, SnapshotOp op, SnapshotScope scope, std::optional<std::string> object_name = std::nullopt)
        : CommandInfo(Com...
```

[↑ Back to docs](command_statement_h_docs.md)

### `operation_`

```
    SnapshotCmd(std::string name, SnapshotOp op, SnapshotScope scope, std::optional<std::string> object_name = std::nullopt)
        : CommandInfo(Com...
```

[↑ Back to docs](command_statement_h_docs.md)

### `optional`

```
public:
    SnapshotCmd(std::string name, SnapshotOp op, SnapshotScope scope, std::optional<std::string> object_name = std::nullopt)
        : Command...
```

[↑ Back to docs](command_statement_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](command_statement_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](command_statement_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](command_statement_h_docs.md)

### `private`

```

private:
    CommandType type_{CommandType::kInvalid};
```

[↑ Back to docs](command_statement_h_docs.md)

### `public`

```
class CommandInfo {
public:
    explicit CommandInfo(CommandType type) : type_(type) {}
```

[↑ Back to docs](command_statement_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `return`

```

    CommandType type() const { return type_; }

```

[↑ Back to docs](command_statement_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](command_statement_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `SetCmd`

```

class SetCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `SetDBName`

```

    void SetDBName(const std::string &db_name) { db_name_ = db_name; }

```

[↑ Back to docs](command_statement_h_docs.md)

### `SetScope`

```

enum class SetScope {
    kSession,
```

[↑ Back to docs](command_statement_h_docs.md)

### `SetVarType`

```

enum class SetVarType { kBool, kInteger, kDouble, kString, kInvalid };

```

[↑ Back to docs](command_statement_h_docs.md)

### `SnapshotCmd`

```

class SnapshotCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `SnapshotOp`

```

enum class SnapshotOp { kCreate, kDrop, kRestore, kInvalid };
enum class SnapshotScope : uint8_t { kTable = 0, kDatabase, kSystem, kIgnore, kInvalid ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `SnapshotScope`

```
enum class SnapshotOp { kCreate, kDrop, kRestore, kInvalid };
enum class SnapshotScope : uint8_t { kTable = 0, kDatabase, kSystem, kIgnore, kInvalid }...
```

[↑ Back to docs](command_statement_h_docs.md)

### `StatementType`

```
public:
    CommandStatement() : BaseStatement(StatementType::kCommand) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `String`

```

    [[nodiscard]] virtual std::string ToString() const = 0;

```

[↑ Back to docs](command_statement_h_docs.md)

### `scope`

```
public:
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scop...
```

[↑ Back to docs](command_statement_h_docs.md)

### `scope_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scope), var_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `shared_ptr`

```

    std::shared_ptr<CommandInfo> command_info_{};

```

[↑ Back to docs](command_statement_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `statement_common`

```
#include "base_statement.h"
#include "statement_common.h"

```

[↑ Back to docs](command_statement_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](command_statement_h_docs.md)

### `string`

```

    [[nodiscard]] virtual std::string ToString() const = 0;

```

[↑ Back to docs](command_statement_h_docs.md)

### `switch`

```
    [[nodiscard]] inline std::string value_type_str() const {
        switch (value_type_) {
            case SetVarType::kBool: {
```

[↑ Back to docs](command_statement_h_docs.md)


## T

### `TestCmd`

```

class TestCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `ToString`

```

    [[nodiscard]] virtual std::string ToString() const = 0;

```

[↑ Back to docs](command_statement_h_docs.md)

### `table_name`

```
public:
    explicit CheckTable(const char *table_name) : CommandInfo(CommandType::kCheckTable), table_name_(table_name) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `table_name_`

```
public:
    explicit CheckTable(const char *table_name) : CommandInfo(CommandType::kCheckTable), table_name_(table_name) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](command_statement_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `type`

```
public:
    explicit CommandInfo(CommandType type) : type_(type) {}

```

[↑ Back to docs](command_statement_h_docs.md)

### `type_`

```
public:
    explicit CommandInfo(CommandType type) : type_(type) {}

```

[↑ Back to docs](command_statement_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)

### `UseCmd`

```

class UseCmd final : public CommandInfo {
public:
```

[↑ Back to docs](command_statement_h_docs.md)

### `uint8_t`

```
enum class SnapshotOp { kCreate, kDrop, kRestore, kInvalid };
enum class SnapshotScope : uint8_t { kTable = 0, kDatabase, kSystem, kIgnore, kInvalid }...
```

[↑ Back to docs](command_statement_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](command_statement_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](command_statement_h_docs.md)

### `value`

```
public:
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scop...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_bool`

```
public:
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scop...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_bool_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scope), var_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_double`

```

    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, double value_double)
        : CommandInfo(CommandType::kSet), scope_(scope),...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_double_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, double value_double)
        : CommandInfo(CommandType::kSet), scope_(scope), ...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_int`

```

    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, int64_t value_int)
        : CommandInfo(CommandType::kSet), scope_(scope), v...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_int_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, int64_t value_int)
        : CommandInfo(CommandType::kSet), scope_(scope), va...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_str`

```

    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, const char *value_str)
        : CommandInfo(CommandType::kSet), scope_(scope...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_str_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, const char *value_str)
        : CommandInfo(CommandType::kSet), scope_(scope)...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_type`

```
public:
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scop...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_type_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scope), var_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `value_type_str`

```
    [[nodiscard]] inline SetVarType value_type() const { return value_type_; }
    [[nodiscard]] inline std::string value_type_str() const {
        s...
```

[↑ Back to docs](command_statement_h_docs.md)

### `var_name`

```
public:
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scop...
```

[↑ Back to docs](command_statement_h_docs.md)

### `var_name_`

```
    SetCmd(SetScope scope, SetVarType value_type, const char *var_name, bool value_bool)
        : CommandInfo(CommandType::kSet), scope_(scope), var_...
```

[↑ Back to docs](command_statement_h_docs.md)

### `virtual`

```

    virtual ~CommandInfo() = default;

```

[↑ Back to docs](command_statement_h_docs.md)

### `void`

```

    void SetDBName(const std::string &db_name) { db_name_ = db_name; }

```

[↑ Back to docs](command_statement_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](command_statement_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](command_statement_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](command_statement_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](command_statement_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](command_statement_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
