# Keywords Index: select_statement.cpp

**Source:** `src/parser/statement/select_statement.cpp`
**Total Keywords:** 94

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `ASC`

```
        case OrderType::kAsc:
            return "ASC";
        case OrderType::kDesc:
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `auto`

```
    if (select_list_ != nullptr) {
        for (auto &expr_ptr : *select_list_) {
            delete expr_ptr;
```

[↑ Back to docs](select_statement_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `case`

```
    switch (type) {
        case OrderType::kAsc:
            return "ASC";
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `const`

```

std::string SelectStatement::ToString() const { return "Select Statement"; }

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_statement_cpp_docs.md)


## D

### `DESC`

```
        case OrderType::kDesc:
            return "DESC";
    }
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `delete`

```
    if (table_ref_ != nullptr) {
        delete table_ref_;
        table_ref_ = nullptr;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `expr_ptr`

```
    if (select_list_ != nullptr) {
        for (auto &expr_ptr : *select_list_) {
            delete expr_ptr;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `group_by_list_`

```

    if (group_by_list_ != nullptr) {
        for (auto &expr_ptr : *group_by_list_) {
```

[↑ Back to docs](select_statement_cpp_docs.md)


## H

### `having_expr_`

```

    if (having_expr_ != nullptr) {
        delete having_expr_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `highlight_list_`

```

    if (highlight_list_ != nullptr) {
        for (auto &expr_ptr : *highlight_list_) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `include`

```

#include "select_statement.h"
#include "parser_assert.h"
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](select_statement_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `limit_expr_`

```

    if (limit_expr_ != nullptr) {
        delete limit_expr_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](select_statement_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `nested_select_`

```

    if (nested_select_ != nullptr) {
        delete nested_select_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `nullptr`

```
SelectStatement::~SelectStatement() {
    if (table_ref_ != nullptr) {
        delete table_ref_;
```

[↑ Back to docs](select_statement_cpp_docs.md)


## O

### `OrderType`

```

std::string SelectStatement::ToString(OrderType type) {
    switch (type) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `offset_expr_`

```

    if (offset_expr_ != nullptr) {
        delete offset_expr_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `order`

```

    if (order_by_list_ != nullptr) {
        for (auto &expr_ptr : *order_by_list_) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `order_by_list_`

```

    if (order_by_list_ != nullptr) {
        for (auto &expr_ptr : *order_by_list_) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_cpp_docs.md)


## P

### `ParserError`

```
    }
    ParserError("Unexpected order type");
}
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `parser_assert`

```
#include "select_statement.h"
#include "parser_assert.h"

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `return`

```

std::string SelectStatement::ToString() const { return "Select Statement"; }

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](select_statement_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `Select`

```

SelectStatement::~SelectStatement() {
    if (table_ref_ != nullptr) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `SelectStatement`

```

SelectStatement::~SelectStatement() {
    if (table_ref_ != nullptr) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `Statement`

```

SelectStatement::~SelectStatement() {
    if (table_ref_ != nullptr) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `search_expr_`

```

    if (search_expr_ != nullptr) {
        delete search_expr_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `select_list_`

```

    if (select_list_ != nullptr) {
        for (auto &expr_ptr : *select_list_) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `select_statement`

```

#include "select_statement.h"
#include "parser_assert.h"
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `std`

```

std::string SelectStatement::ToString() const { return "Select Statement"; }

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `string`

```

std::string SelectStatement::ToString() const { return "Select Statement"; }

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `switch`

```
std::string SelectStatement::ToString(OrderType type) {
    switch (type) {
        case OrderType::kAsc:
```

[↑ Back to docs](select_statement_cpp_docs.md)


## T

### `ToString`

```

std::string SelectStatement::ToString() const { return "Select Statement"; }

```

[↑ Back to docs](select_statement_cpp_docs.md)

### `table_ref_`

```
SelectStatement::~SelectStatement() {
    if (table_ref_ != nullptr) {
        delete table_ref_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `type`

```

std::string SelectStatement::ToString(OrderType type) {
    switch (type) {
```

[↑ Back to docs](select_statement_cpp_docs.md)


## U

### `Unexpected`

```
    }
    ParserError("Unexpected order type");
}
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_statement_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `where_expr_`

```

    if (where_expr_ != nullptr) {
        delete where_expr_;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `with_expr_ptr`

```
    if (with_exprs_ != nullptr) {
        for (auto &with_expr_ptr : *with_exprs_) {
            delete with_expr_ptr;
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `with_exprs_`

```

    if (with_exprs_ != nullptr) {
        for (auto &with_expr_ptr : *with_exprs_) {
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_statement_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_statement_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_statement_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
