# Keywords Index: alter_statement.h

**Source:** `src/parser/statement/alter_statement.h`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `AddColumnsStatement`

```

class AddColumnsStatement final : public AlterStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `AlterIndexStatement`

```

class AlterIndexStatement final : public AlterStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)

### `AlterStatement`

```

enum class AlterStatementType : uint8_t {
    kInvalid,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `AlterStatementType`

```

enum class AlterStatementType : uint8_t {
    kInvalid,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_statement_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `BaseStatement`

```

class AlterStatement : public BaseStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)

### `base_statement`

```

#include "base_statement.h"
#include "definition/column_def.h"
```

[↑ Back to docs](alter_statement_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `ColumnDef`

```

    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `char`

```
public:
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(typ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `class`

```

enum class AlterStatementType : uint8_t {
    kInvalid,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `column_def`

```
#include "base_statement.h"
#include "definition/column_def.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](alter_statement_h_docs.md)

### `column_defs_`

```

    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `column_names_`

```

    std::vector<std::string> column_names_;
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `const`

```
public:
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(typ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](alter_statement_h_docs.md)


## D

### `DropColumnsStatement`

```

class DropColumnsStatement final : public AlterStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)

### `default`

```

    ~AlterStatement() = default;

```

[↑ Back to docs](alter_statement_h_docs.md)

### `definition`

```
#include "base_statement.h"
#include "definition/column_def.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](alter_statement_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](alter_statement_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `enum`

```

enum class AlterStatementType : uint8_t {
    kInvalid,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `final`

```

class RenameTableStatement final : public AlterStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_statement_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `InitParameter`

```
    std::string index_name_{};
    std::vector<std::unique_ptr<InitParameter>> opt_params_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `include`

```

#include "base_statement.h"
#include "definition/column_def.h"
```

[↑ Back to docs](alter_statement_h_docs.md)

### `index_name_`

```

    std::string index_name_{};
    std::vector<std::unique_ptr<InitParameter>> opt_params_{};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](alter_statement_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_statement_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_statement_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](alter_statement_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](alter_statement_h_docs.md)

### `new_table_name_`

```

    std::string new_table_name_;
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `nullptr`

```
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(type) {
   ...
```

[↑ Back to docs](alter_statement_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](alter_statement_h_docs.md)

### `opt_params_`

```
    std::string index_name_{};
    std::vector<std::unique_ptr<InitParameter>> opt_params_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_statement_h_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](alter_statement_h_docs.md)

### `public`

```

class AlterStatement : public BaseStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)


## R

### `RenameTableStatement`

```

class RenameTableStatement final : public AlterStatement {
public:
```

[↑ Back to docs](alter_statement_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `return`

```

    std::string ToString() const final { return "RenameTableStatement"; }

```

[↑ Back to docs](alter_statement_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_statement_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `StatementType`

```

enum class AlterStatementType : uint8_t {
    kInvalid,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `schema_name`

```
public:
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(typ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `schema_name_`

```
        if (schema_name != nullptr) {
            schema_name_ = schema_name;
        }
```

[↑ Back to docs](alter_statement_h_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `statement`

```

#include "base_statement.h"
#include "definition/column_def.h"
```

[↑ Back to docs](alter_statement_h_docs.md)

### `statement_common`

```
#include "definition/column_def.h"
#include "statement/statement_common.h"

```

[↑ Back to docs](alter_statement_h_docs.md)

### `std`

```

    std::string schema_name_;
    std::string table_name_;
```

[↑ Back to docs](alter_statement_h_docs.md)

### `string`

```

    std::string schema_name_;
    std::string table_name_;
```

[↑ Back to docs](alter_statement_h_docs.md)


## T

### `ToString`

```

    std::string ToString() const final { return "RenameTableStatement"; }

```

[↑ Back to docs](alter_statement_h_docs.md)

### `table_name`

```
public:
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(typ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `table_name_`

```
        }
        table_name_ = table_name;
    }
```

[↑ Back to docs](alter_statement_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_statement_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `type`

```
public:
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(typ...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `type_`

```
public:
    AlterStatement(const char *schema_name, const char *table_name, AlterStatementType type) : BaseStatement(StatementType::kAlter), type_(typ...
```

[↑ Back to docs](alter_statement_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `uint8_t`

```

enum class AlterStatementType : uint8_t {
    kInvalid,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_statement_h_docs.md)

### `unique_ptr`

```
    std::string index_name_{};
    std::vector<std::unique_ptr<InitParameter>> opt_params_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_statement_h_docs.md)

### `vector`

```

    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
};
```

[↑ Back to docs](alter_statement_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_statement_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_statement_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](alter_statement_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_statement_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
