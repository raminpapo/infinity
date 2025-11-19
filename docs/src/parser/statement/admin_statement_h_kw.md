# Keywords Index: admin_statement.h

**Source:** `src/parser/statement/admin_statement.h`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `AdminStatement`

```

class AdminStatement : public BaseStatement {
public:
```

[↑ Back to docs](admin_statement_h_docs.md)

### `AdminStmtType`

```

enum class AdminStmtType {
    kListLogFiles,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_statement_h_docs.md)

### `admin_type_`

```

    AdminStmtType admin_type_{AdminStmtType::kInvalid};
    std::optional<int64_t> catalog_file_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `BaseStatement`

```

class AdminStatement : public BaseStatement {
public:
```

[↑ Back to docs](admin_statement_h_docs.md)

### `base_statement`

```

#include "base_statement.h"

```

[↑ Back to docs](admin_statement_h_docs.md)

### `block_index_`

```
    std::optional<int64_t> segment_index_{};
    std::optional<int64_t> block_index_{};
    std::optional<int64_t> column_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `catalog_file_end_index_`

```
    std::optional<int64_t> catalog_file_start_index_{};
    std::optional<int64_t> catalog_file_end_index_{};
    std::optional<int64_t> database_meta...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `catalog_file_index_`

```
    AdminStmtType admin_type_{AdminStmtType::kInvalid};
    std::optional<int64_t> catalog_file_index_{};
    std::optional<int64_t> catalog_file_star...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `catalog_file_start_index_`

```
    std::optional<int64_t> catalog_file_index_{};
    std::optional<int64_t> catalog_file_start_index_{};
    std::optional<int64_t> catalog_file_end_...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `class`

```

enum class AdminStmtType {
    kListLogFiles,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `column_index_`

```
    std::optional<int64_t> block_index_{};
    std::optional<int64_t> column_index_{};
    std::optional<int64_t> index_meta_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](admin_statement_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](admin_statement_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](admin_statement_h_docs.md)


## D

### `database_entry_index_`

```
    std::optional<int64_t> database_meta_index_{};
    std::optional<int64_t> database_entry_index_{};
    std::optional<int64_t> table_meta_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `database_meta_index_`

```
    std::optional<int64_t> catalog_file_end_index_{};
    std::optional<int64_t> database_meta_index_{};
    std::optional<int64_t> database_entry_ind...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](admin_statement_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](admin_statement_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](admin_statement_h_docs.md)

### `enum`

```

enum class AdminStmtType {
    kListLogFiles,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `explicit`

```
public:
    explicit AdminStatement() : BaseStatement(StatementType::kAdmin) {}

```

[↑ Back to docs](admin_statement_h_docs.md)

### `export_path_`

```
    std::optional<std::string> snapshot_name_{};
    std::optional<std::string> export_path_{};
};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `final`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](admin_statement_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_statement_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](admin_statement_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](admin_statement_h_docs.md)

### `include`

```

#include "base_statement.h"

```

[↑ Back to docs](admin_statement_h_docs.md)

### `index_entry_index_`

```
    std::optional<int64_t> index_meta_index_{};
    std::optional<int64_t> index_entry_index_{};
    std::optional<int64_t> log_file_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `index_meta_index_`

```
    std::optional<int64_t> column_index_{};
    std::optional<int64_t> index_meta_index_{};
    std::optional<int64_t> index_entry_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](admin_statement_h_docs.md)

### `int64_t`

```
    AdminStmtType admin_type_{AdminStmtType::kInvalid};
    std::optional<int64_t> catalog_file_index_{};
    std::optional<int64_t> catalog_file_star...
```

[↑ Back to docs](admin_statement_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_statement_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_statement_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `leader_address_`

```
    std::optional<NodeRole> node_role_{};
    std::optional<std::string> leader_address_{};
    std::optional<std::string> variable_name_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](admin_statement_h_docs.md)

### `log_file_index_`

```
    AdminStmtType admin_type_{AdminStmtType::kInvalid};
    std::optional<int64_t> catalog_file_index_{};
    std::optional<int64_t> catalog_file_star...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `log_index_in_file_`

```
    std::optional<int64_t> log_file_index_{};
    std::optional<int64_t> log_index_in_file_{};
    std::optional<NodeRole> node_role_{};
```

[↑ Back to docs](admin_statement_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)


## N

### `NodeRole`

```

enum class NodeRole { kAdmin, kStandalone, kLeader, kFollower, kLearner, kUnInitialized };

```

[↑ Back to docs](admin_statement_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](admin_statement_h_docs.md)

### `node_name_`

```
    std::optional<std::string> variable_name_{};
    std::optional<std::string> node_name_{};
    std::optional<std::string> snapshot_name_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `node_role_`

```
    std::optional<int64_t> log_index_in_file_{};
    std::optional<NodeRole> node_role_{};
    std::optional<std::string> leader_address_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](admin_statement_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](admin_statement_h_docs.md)

### `optional`

```
    AdminStmtType admin_type_{AdminStmtType::kInvalid};
    std::optional<int64_t> catalog_file_index_{};
    std::optional<int64_t> catalog_file_star...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_statement_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](admin_statement_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](admin_statement_h_docs.md)

### `public`

```

class AdminStatement : public BaseStatement {
public:
```

[↑ Back to docs](admin_statement_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](admin_statement_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `StatementType`

```
public:
    explicit AdminStatement() : BaseStatement(StatementType::kAdmin) {}

```

[↑ Back to docs](admin_statement_h_docs.md)

### `segment_index_`

```
    std::optional<int64_t> table_entry_index_{};
    std::optional<int64_t> segment_index_{};
    std::optional<int64_t> block_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `snapshot_name_`

```
    std::optional<std::string> node_name_{};
    std::optional<std::string> snapshot_name_{};
    std::optional<std::string> export_path_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](admin_statement_h_docs.md)

### `string`

```

std::string ToString(NodeRole);

```

[↑ Back to docs](admin_statement_h_docs.md)


## T

### `ToString`

```

std::string ToString(NodeRole);

```

[↑ Back to docs](admin_statement_h_docs.md)

### `table_entry_index_`

```
    std::optional<int64_t> table_meta_index_{};
    std::optional<int64_t> table_entry_index_{};
    std::optional<int64_t> segment_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `table_meta_index_`

```
    std::optional<int64_t> database_entry_index_{};
    std::optional<int64_t> table_meta_index_{};
    std::optional<int64_t> table_entry_index_{};
```

[↑ Back to docs](admin_statement_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_statement_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_statement_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](admin_statement_h_docs.md)

### `variable_name_`

```
    std::optional<std::string> leader_address_{};
    std::optional<std::string> variable_name_{};
    std::optional<std::string> node_name_{};
```

[↑ Back to docs](admin_statement_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](admin_statement_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](admin_statement_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](admin_statement_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](admin_statement_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
