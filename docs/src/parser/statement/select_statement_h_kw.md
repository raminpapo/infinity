# Keywords Index: select_statement.h

**Source:** `src/parser/statement/select_statement.h`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)

### `alias_`

```
    }
    std::string alias_{};
    BaseStatement *select_{};
```

[↑ Back to docs](select_statement_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](select_statement_h_docs.md)

### `BaseStatement`

```
    std::string alias_{};
    BaseStatement *select_{};
};
```

[↑ Back to docs](select_statement_h_docs.md)

### `BaseTableReference`

```

    BaseTableReference *table_ref_{nullptr};
    std::vector<ParsedExpr *> *select_list_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `base_statement`

```

#include "base_statement.h"
#include "expr/column_expr.h"
```

[↑ Back to docs](select_statement_h_docs.md)

### `base_table_reference`

```
#include "expr/constant_expr.h"
#include "table_reference/base_table_reference.h"

```

[↑ Back to docs](select_statement_h_docs.md)

### `bool`

```
    std::vector<ParsedExpr *> *highlight_list_{nullptr};
    bool select_distinct_{false};
    ParsedExpr *search_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `class`

```

class SelectStatement;

```

[↑ Back to docs](select_statement_h_docs.md)

### `column_expr`

```
#include "base_statement.h"
#include "expr/column_expr.h"
#include "expr/constant_expr.h"
```

[↑ Back to docs](select_statement_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)

### `const`

```
#include "expr/column_expr.h"
#include "expr/constant_expr.h"
#include "table_reference/base_table_reference.h"
```

[↑ Back to docs](select_statement_h_docs.md)

### `constant_expr`

```
#include "expr/column_expr.h"
#include "expr/constant_expr.h"
#include "table_reference/base_table_reference.h"
```

[↑ Back to docs](select_statement_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_statement_h_docs.md)


## D

### `delete`

```
        if (select_ != nullptr) {
            delete select_;
        }
```

[↑ Back to docs](select_statement_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](select_statement_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `enum`

```

enum class SetOperatorType { kUnion, kUnionAll, kIntersect, kExcept };

```

[↑ Back to docs](select_statement_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `expr_`

```
struct OrderByExpr {
    ~OrderByExpr() { delete expr_; }
    ParsedExpr *expr_{};
```

[↑ Back to docs](select_statement_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)


## F

### `false`

```
    std::vector<ParsedExpr *> *highlight_list_{nullptr};
    bool select_distinct_{false};
    ParsedExpr *search_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)

### `final`

```

class SelectStatement final : public BaseStatement {
public:
```

[↑ Back to docs](select_statement_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)

### `group_by_list_`

```
    ParsedExpr *where_expr_{nullptr};
    std::vector<ParsedExpr *> *group_by_list_{nullptr};
    ParsedExpr *having_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)


## H

### `having_expr_`

```
    std::vector<ParsedExpr *> *group_by_list_{nullptr};
    ParsedExpr *having_expr_{nullptr};
    std::vector<OrderByExpr *> *order_by_list_{nullptr}...
```

[↑ Back to docs](select_statement_h_docs.md)

### `highlight_list_`

```
    std::vector<ParsedExpr *> *select_list_{nullptr};
    std::vector<ParsedExpr *> *highlight_list_{nullptr};
    bool select_distinct_{false};
```

[↑ Back to docs](select_statement_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `include`

```

#include "base_statement.h"
#include "expr/column_expr.h"
```

[↑ Back to docs](select_statement_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](select_statement_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `limit_expr_`

```
    std::vector<OrderByExpr *> *order_by_list_{nullptr};
    ParsedExpr *limit_expr_{nullptr};
    ParsedExpr *offset_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](select_statement_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](select_statement_h_docs.md)

### `nested_select_`

```
    SetOperatorType set_op_{SetOperatorType::kUnion};
    SelectStatement *nested_select_{nullptr};

```

[↑ Back to docs](select_statement_h_docs.md)

### `nodiscard`

```
    static std::string ToString(OrderType type);
    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](select_statement_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)

### `nullptr`

```
    ~WithExpr() {
        if (select_ != nullptr) {
            delete select_;
```

[↑ Back to docs](select_statement_h_docs.md)


## O

### `OrderByExpr`

```

struct OrderByExpr {
    ~OrderByExpr() { delete expr_; }
```

[↑ Back to docs](select_statement_h_docs.md)

### `OrderType`

```

enum OrderType { kAsc, kDesc };

```

[↑ Back to docs](select_statement_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `offset_expr_`

```
    ParsedExpr *limit_expr_{nullptr};
    ParsedExpr *offset_expr_{nullptr};
    std::vector<WithExpr *> *with_exprs_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](select_statement_h_docs.md)

### `order_by_list_`

```
    ParsedExpr *having_expr_{nullptr};
    std::vector<OrderByExpr *> *order_by_list_{nullptr};
    ParsedExpr *limit_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_h_docs.md)


## P

### `ParsedExpr`

```
    ~OrderByExpr() { delete expr_; }
    ParsedExpr *expr_{};
    OrderType type_{OrderType::kAsc};
```

[↑ Back to docs](select_statement_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](select_statement_h_docs.md)

### `public`

```

class SelectStatement final : public BaseStatement {
public:
```

[↑ Back to docs](select_statement_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)

### `SelectStatement`

```

class SelectStatement;

```

[↑ Back to docs](select_statement_h_docs.md)

### `SetOperatorType`

```

enum class SetOperatorType { kUnion, kUnionAll, kIntersect, kExcept };

```

[↑ Back to docs](select_statement_h_docs.md)

### `StatementType`

```
public:
    SelectStatement() : BaseStatement(StatementType::kSelect) {}

```

[↑ Back to docs](select_statement_h_docs.md)

### `search_expr_`

```
    bool select_distinct_{false};
    ParsedExpr *search_expr_{nullptr};
    ParsedExpr *where_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `select_`

```
    ~WithExpr() {
        if (select_ != nullptr) {
            delete select_;
```

[↑ Back to docs](select_statement_h_docs.md)

### `select_distinct_`

```
    std::vector<ParsedExpr *> *highlight_list_{nullptr};
    bool select_distinct_{false};
    ParsedExpr *search_expr_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `select_list_`

```
    BaseTableReference *table_ref_{nullptr};
    std::vector<ParsedExpr *> *select_list_{nullptr};
    std::vector<ParsedExpr *> *highlight_list_{null...
```

[↑ Back to docs](select_statement_h_docs.md)

### `set_op_`

```

    SetOperatorType set_op_{SetOperatorType::kUnion};
    SelectStatement *nested_select_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_h_docs.md)

### `static`

```

    static std::string ToString(OrderType type);
    [[nodiscard]] std::string ToString() const final;
```

[↑ Back to docs](select_statement_h_docs.md)

### `std`

```
    }
    std::string alias_{};
    BaseStatement *select_{};
```

[↑ Back to docs](select_statement_h_docs.md)

### `string`

```
    }
    std::string alias_{};
    BaseStatement *select_{};
```

[↑ Back to docs](select_statement_h_docs.md)

### `struct`

```

struct WithExpr {
    ~WithExpr() {
```

[↑ Back to docs](select_statement_h_docs.md)


## T

### `ToString`

```

    static std::string ToString(OrderType type);
    [[nodiscard]] std::string ToString() const final;
```

[↑ Back to docs](select_statement_h_docs.md)

### `table_ref_`

```

    BaseTableReference *table_ref_{nullptr};
    std::vector<ParsedExpr *> *select_list_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `table_reference`

```
#include "expr/constant_expr.h"
#include "table_reference/base_table_reference.h"

```

[↑ Back to docs](select_statement_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)

### `total_hits_count_flag_`

```

    bool total_hits_count_flag_{false};
};
```

[↑ Back to docs](select_statement_h_docs.md)

### `type`

```
    ParsedExpr *expr_{};
    OrderType type_{OrderType::kAsc};
};
```

[↑ Back to docs](select_statement_h_docs.md)

### `type_`

```
    ParsedExpr *expr_{};
    OrderType type_{OrderType::kAsc};
};
```

[↑ Back to docs](select_statement_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_h_docs.md)

### `vector`

```
    BaseTableReference *table_ref_{nullptr};
    std::vector<ParsedExpr *> *select_list_{nullptr};
    std::vector<ParsedExpr *> *highlight_list_{null...
```

[↑ Back to docs](select_statement_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_h_docs.md)

### `WithExpr`

```

struct WithExpr {
    ~WithExpr() {
```

[↑ Back to docs](select_statement_h_docs.md)

### `where_expr_`

```
    ParsedExpr *search_expr_{nullptr};
    ParsedExpr *where_expr_{nullptr};
    std::vector<ParsedExpr *> *group_by_list_{nullptr};
```

[↑ Back to docs](select_statement_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)

### `with_exprs_`

```
    ParsedExpr *offset_expr_{nullptr};
    std::vector<WithExpr *> *with_exprs_{nullptr};

```

[↑ Back to docs](select_statement_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_statement_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
