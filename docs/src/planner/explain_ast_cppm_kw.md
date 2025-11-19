# Keywords Index: explain_ast.cppm

**Source:** `src/planner/explain_ast.cppm`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `alias_ptr`

```
                              i64 intent_size,
                              std::shared_ptr<std::string> alias_ptr = nullptr);

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BaseStatement`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BaseTableReference`

```
    static Status
    BuildBaseTableRef(const BaseTableReference *table_ref, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildBaseTableRef`

```
    static Status
    BuildBaseTableRef(const BaseTableReference *table_ref, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildCheck`

```
    static Status
    BuildCheck(const CheckStatement *check_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildCopy`

```

    static Status BuildCopy(const CopyStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildCreate`

```
    static Status
    BuildCreate(const CreateStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 inten...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildDrop`

```

    static Status BuildDrop(const DropStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildFlush`

```
    static Status
    BuildFlush(const FlushStatement *flush_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildInsert`

```
    static Status
    BuildInsert(const InsertStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 inten...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildOptimize`

```

    static Status BuildOptimize(const OptimizeStatement *optimize_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildSelect`

```

    static Status BuildSelect(const SelectStatement *statement,
                              std::shared_ptr<std::vector<std::shared_ptr<std::string...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `BuildShow`

```

    static Status BuildShow(const ShowStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `base_statement`

```

import base_statement;
import create_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `base_table_reference`

```
import check_statement;
import base_table_reference;

```

[↑ Back to docs](explain_ast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `CheckStatement`

```
    static Status
    BuildCheck(const CheckStatement *check_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `CopyStatement`

```

    static Status BuildCopy(const CopyStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `CreateStatement`

```
    static Status
    BuildCreate(const CreateStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 inten...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `check_statement`

```
import optimize_statement;
import check_statement;
import base_table_reference;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `class`

```

export class ExplainAST {
public:
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `const`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `copy_statement`

```
import insert_statement;
import copy_statement;
import drop_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `create_statement`

```
import base_statement;
import create_statement;
import insert_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## D

### `DropStatement`

```

    static Status BuildDrop(const DropStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `drop_statement`

```
import copy_statement;
import drop_statement;
import select_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## E

### `Explain`

```

export class ExplainAST {
public:
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `ExplainAST`

```

export class ExplainAST {
public:
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `explain_ast`

```

export module infinity_core:explain_ast;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `export`

```

export module infinity_core:explain_ast;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## F

### `FlushStatement`

```
    static Status
    BuildFlush(const FlushStatement *flush_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `flush_statement`

```
import show_statement;
import flush_statement;
import optimize_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `InsertStatement`

```
    static Status
    BuildInsert(const InsertStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 inten...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `i64`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `infinity`

```

export module infinity_core:explain_ast;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:explain_ast;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `insert_statement`

```
import create_statement;
import insert_statement;
import copy_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `intent_size`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_ast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `module`

```

export module infinity_core:explain_ast;

```

[↑ Back to docs](explain_ast_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `nullptr`

```
                              i64 intent_size,
                              std::shared_ptr<std::string> alias_ptr = nullptr);

```

[↑ Back to docs](explain_ast_cppm_docs.md)


## O

### `OptimizeStatement`

```

    static Status BuildOptimize(const OptimizeStatement *optimize_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `optimize_statement`

```
import flush_statement;
import optimize_statement;
import check_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `public`

```
export class ExplainAST {
public:
    static Status
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `result`

```
    static Status
    BuildFlush(const FlushStatement *flush_statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `SelectStatement`

```

    static Status BuildSelect(const SelectStatement *statement,
                              std::shared_ptr<std::vector<std::shared_ptr<std::string...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `ShowStatement`

```

    static Status BuildShow(const ShowStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size)...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `Status`

```
public:
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 int...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `select_statement`

```
import drop_statement;
import select_statement;
import show_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `shared_ptr`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `show_statement`

```
import select_statement;
import show_statement;
import flush_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `statement`

```

import base_statement;
import create_statement;
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `static`

```
public:
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 int...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `std`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `stmt_string`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `string`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## T

### `table_ref`

```
import check_statement;
import base_table_reference;

```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `vector`

```
    static Status
    Explain(const BaseStatement *statement, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &stmt_string, i64 intent_size...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
