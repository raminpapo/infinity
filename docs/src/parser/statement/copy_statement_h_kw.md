# Keywords Index: copy_statement.h

**Source:** `src/parser/statement/copy_statement.h`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `BaseStatement`

```

class CopyStatement final : public BaseStatement {
public:
```

[↑ Back to docs](copy_statement_h_docs.md)

### `base_statement`

```

#include "base_statement.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](copy_statement_h_docs.md)

### `bool`

```
    CopyOptionType option_type_{CopyOptionType::kFormat};
    bool header_{false};
    CopyFileType file_type_{CopyFileType::kInvalid};
```

[↑ Back to docs](copy_statement_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `CopyFileType`

```
    bool header_{false};
    CopyFileType file_type_{CopyFileType::kInvalid};
    char delimiter_{','};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `CopyOption`

```

enum class CopyOptionType {
    kFormat,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `CopyOptionType`

```

enum class CopyOptionType {
    kFormat,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `CopyStatement`

```

class CopyStatement final : public BaseStatement {
public:
```

[↑ Back to docs](copy_statement_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `char`

```
    CopyFileType file_type_{CopyFileType::kInvalid};
    char delimiter_{','};
    size_t offset_{0};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `class`

```

enum class CopyOptionType {
    kFormat,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `columns`

```

    // EXPORT columns
    std::vector<ParsedExpr *> *expr_array_{nullptr};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](copy_statement_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `copy_file_type_`

```
    bool header_{false};
    CopyFileType copy_file_type_{CopyFileType::kInvalid};
    char delimiter_{','};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `copy_from_`

```

    bool copy_from_{false};
    std::string file_path_{};
```

[↑ Back to docs](copy_statement_h_docs.md)


## D

### `delimiter_`

```
    CopyFileType file_type_{CopyFileType::kInvalid};
    char delimiter_{','};
    size_t offset_{0};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](copy_statement_h_docs.md)


## E

### `EXPORT`

```

    // EXPORT columns
    std::vector<ParsedExpr *> *expr_array_{nullptr};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `enum`

```

enum class CopyOptionType {
    kFormat,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `expr_array_`

```
    // EXPORT columns
    std::vector<ParsedExpr *> *expr_array_{nullptr};
};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)


## F

### `false`

```
    CopyOptionType option_type_{CopyOptionType::kFormat};
    bool header_{false};
    CopyFileType file_type_{CopyFileType::kInvalid};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `file_path_`

```
    bool copy_from_{false};
    std::string file_path_{};
    std::string table_name_{};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `file_type_`

```
    bool header_{false};
    CopyFileType file_type_{CopyFileType::kInvalid};
    char delimiter_{','};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `final`

```

class CopyStatement final : public BaseStatement {
public:
```

[↑ Back to docs](copy_statement_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)


## H

### `header_`

```
    CopyOptionType option_type_{CopyOptionType::kFormat};
    bool header_{false};
    CopyFileType file_type_{CopyFileType::kInvalid};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `include`

```

#include "base_statement.h"
#include "expr/parsed_expr.h"
```

[↑ Back to docs](copy_statement_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](copy_statement_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `limit_`

```
    size_t offset_{0};
    size_t limit_{0};
    size_t row_limit_{0};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](copy_statement_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](copy_statement_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](copy_statement_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `nullptr`

```
    // EXPORT columns
    std::vector<ParsedExpr *> *expr_array_{nullptr};
};
```

[↑ Back to docs](copy_statement_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `offset_`

```
    char delimiter_{','};
    size_t offset_{0};
    size_t limit_{0};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](copy_statement_h_docs.md)

### `option_type_`

```
struct CopyOption {
    CopyOptionType option_type_{CopyOptionType::kFormat};
    bool header_{false};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_h_docs.md)


## P

### `ParsedExpr`

```
    // EXPORT columns
    std::vector<ParsedExpr *> *expr_array_{nullptr};
};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `parsed_expr`

```
#include "base_statement.h"
#include "expr/parsed_expr.h"
#include "statement_common.h"
```

[↑ Back to docs](copy_statement_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](copy_statement_h_docs.md)

### `public`

```

class CopyStatement final : public BaseStatement {
public:
```

[↑ Back to docs](copy_statement_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `row_limit_`

```
    size_t limit_{0};
    size_t row_limit_{0};
};
```

[↑ Back to docs](copy_statement_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `StatementType`

```
public:
    CopyStatement() : BaseStatement(StatementType::kCopy) {}

```

[↑ Back to docs](copy_statement_h_docs.md)

### `schema_name_`

```
    std::string table_name_{};
    std::string schema_name_{};
    bool header_{false};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `size_t`

```
    char delimiter_{','};
    size_t offset_{0};
    size_t limit_{0};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `statement_common`

```
#include "expr/parsed_expr.h"
#include "statement_common.h"

```

[↑ Back to docs](copy_statement_h_docs.md)

### `std`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](copy_statement_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](copy_statement_h_docs.md)

### `struct`

```

struct CopyOption {
    CopyOptionType option_type_{CopyOptionType::kFormat};
```

[↑ Back to docs](copy_statement_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](copy_statement_h_docs.md)

### `table_name_`

```
    std::string file_path_{};
    std::string table_name_{};
    std::string schema_name_{};
```

[↑ Back to docs](copy_statement_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_h_docs.md)

### `vector`

```
    // EXPORT columns
    std::vector<ParsedExpr *> *expr_array_{nullptr};
};
```

[↑ Back to docs](copy_statement_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](copy_statement_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
