# Keywords Index: show_statement.h

**Source:** `src/parser/statement/show_statement.h`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](show_statement_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](show_statement_h_docs.md)

### `BaseStatement`

```

class ShowStatement : public BaseStatement {
public:
```

[↑ Back to docs](show_statement_h_docs.md)

### `base_statement`

```

#include "base_statement.h"

```

[↑ Back to docs](show_statement_h_docs.md)

### `block_id_`

```
    std::optional<int64_t> segment_id_{};
    std::optional<int64_t> block_id_{};
    std::optional<int64_t> chunk_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `bool`

```
    std::optional<std::string> snapshot_name_{};
    bool show_nullable_{true};
};
```

[↑ Back to docs](show_statement_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `chunk_id_`

```
    std::optional<int64_t> block_id_{};
    std::optional<int64_t> chunk_id_{};
    std::optional<uint64_t> column_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `class`

```

enum class ShowStmtType {
    kInvalid,
```

[↑ Back to docs](show_statement_h_docs.md)

### `column_id_`

```
    std::optional<int64_t> chunk_id_{};
    std::optional<uint64_t> column_id_{};
    std::optional<uint64_t> session_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](show_statement_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](show_statement_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](show_statement_h_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](show_statement_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](show_statement_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](show_statement_h_docs.md)

### `enum`

```

enum class ShowStmtType {
    kInvalid,
```

[↑ Back to docs](show_statement_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)

### `explicit`

```
public:
    explicit ShowStatement() : BaseStatement(StatementType::kShow) {}

```

[↑ Back to docs](show_statement_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)

### `file_name_`

```
    std::optional<std::string> index_name_{};
    std::optional<std::string> file_name_{};
    std::optional<std::string> file_path_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `file_path_`

```
    std::optional<std::string> file_name_{};
    std::optional<std::string> file_path_{};
    std::optional<std::string> function_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `final`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](show_statement_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)

### `function_name_`

```
    std::optional<std::string> file_path_{};
    std::optional<std::string> function_name_{};
    std::optional<int64_t> segment_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](show_statement_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](show_statement_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](show_statement_h_docs.md)

### `include`

```

#include "base_statement.h"

```

[↑ Back to docs](show_statement_h_docs.md)

### `index_name_`

```
    std::string table_name_{};
    std::optional<std::string> index_name_{};
    std::optional<std::string> file_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](show_statement_h_docs.md)

### `int64_t`

```
    std::optional<std::string> function_name_{};
    std::optional<int64_t> segment_id_{};
    std::optional<int64_t> block_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](show_statement_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](show_statement_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](show_statement_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](show_statement_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](show_statement_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](show_statement_h_docs.md)

### `optional`

```
    std::string table_name_{};
    std::optional<std::string> index_name_{};
    std::optional<std::string> file_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](show_statement_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](show_statement_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](show_statement_h_docs.md)

### `public`

```

class ShowStatement : public BaseStatement {
public:
```

[↑ Back to docs](show_statement_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](show_statement_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)

### `ShowStatement`

```

class ShowStatement : public BaseStatement {
public:
```

[↑ Back to docs](show_statement_h_docs.md)

### `ShowStmtType`

```

enum class ShowStmtType {
    kInvalid,
```

[↑ Back to docs](show_statement_h_docs.md)

### `StatementType`

```
public:
    explicit ShowStatement() : BaseStatement(StatementType::kShow) {}

```

[↑ Back to docs](show_statement_h_docs.md)

### `schema_name_`

```
    ShowStmtType show_type_{ShowStmtType::kTables};
    std::string schema_name_{};
    std::string table_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `segment_id_`

```
    std::optional<std::string> function_name_{};
    std::optional<int64_t> segment_id_{};
    std::optional<int64_t> block_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `session_id_`

```
    std::optional<uint64_t> column_id_{};
    std::optional<uint64_t> session_id_{};
    std::optional<uint64_t> txn_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `show_nullable_`

```
    std::optional<std::string> snapshot_name_{};
    bool show_nullable_{true};
};
```

[↑ Back to docs](show_statement_h_docs.md)

### `show_type_`

```

    ShowStmtType show_type_{ShowStmtType::kTables};
    std::string schema_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `snapshot_name_`

```
    std::optional<std::string> var_name_{};
    std::optional<std::string> snapshot_name_{};
    bool show_nullable_{true};
```

[↑ Back to docs](show_statement_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](show_statement_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](show_statement_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](show_statement_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](show_statement_h_docs.md)

### `table_name_`

```
    std::string schema_name_{};
    std::string table_name_{};
    std::optional<std::string> index_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](show_statement_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)

### `true`

```
    std::optional<std::string> snapshot_name_{};
    bool show_nullable_{true};
};
```

[↑ Back to docs](show_statement_h_docs.md)

### `txn_id_`

```
    std::optional<uint64_t> session_id_{};
    std::optional<uint64_t> txn_id_{};
    std::optional<std::string> var_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)

### `uint64_t`

```
    std::optional<int64_t> chunk_id_{};
    std::optional<uint64_t> column_id_{};
    std::optional<uint64_t> session_id_{};
```

[↑ Back to docs](show_statement_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](show_statement_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](show_statement_h_docs.md)

### `var_name_`

```
    std::optional<uint64_t> txn_id_{};
    std::optional<std::string> var_name_{};
    std::optional<std::string> snapshot_name_{};
```

[↑ Back to docs](show_statement_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](show_statement_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](show_statement_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](show_statement_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](show_statement_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](show_statement_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
