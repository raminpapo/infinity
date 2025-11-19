# Keywords Index: function_expr.cpp

**Source:** `src/parser/expr/function_expr.cpp`
**Total Keywords:** 93

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `argument`

```
FunctionExpr::~FunctionExpr() {
    if (arguments_ != nullptr) {
        for (auto &expr_ptr : *arguments_) {
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `arguments_`

```
FunctionExpr::~FunctionExpr() {
    if (arguments_ != nullptr) {
        for (auto &expr_ptr : *arguments_) {
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `auto`

```
    if (arguments_ != nullptr) {
        for (auto &expr_ptr : *arguments_) {
            delete expr_ptr;
```

[↑ Back to docs](function_expr_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `Binary`

```
    if (arguments_->size() == 2) {
        // Binary argument function
        ss << '(' << arguments_->at(0)->ToString() << " " << func_name_ << " " ...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `ColumnExpr`

```
        // Unary argument function
        ColumnExpr *column_expr = dynamic_cast<ColumnExpr *>(arguments_->at(0));
        if (column_expr && column_...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `column_expr`

```
#include "function_expr.h"
#include "expr/column_expr.h"

```

[↑ Back to docs](function_expr_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `const`

```

std::string FunctionExpr::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](function_expr_cpp_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `delete`

```
        for (auto &expr_ptr : *arguments_) {
            delete expr_ptr;
        }
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `dynamic_cast`

```
        // Unary argument function
        ColumnExpr *column_expr = dynamic_cast<ColumnExpr *>(arguments_->at(0));
        if (column_expr && column_...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `else`

```
            return ss.str();
        } else {
            ss << func_name_ << '(' << arguments_->at(0)->ToString() << ")";
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](function_expr_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `expr_ptr`

```
    if (arguments_ != nullptr) {
        for (auto &expr_ptr : *arguments_) {
            delete expr_ptr;
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## F

### `FunctionExpr`

```

FunctionExpr::~FunctionExpr() {
    if (arguments_ != nullptr) {
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `func_name_`

```
        // No argument function
        ss << func_name_ << "()";
        return ss.str();
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `function`

```

#include "function_expr.h"
#include "expr/column_expr.h"
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `function_expr`

```

#include "function_expr.h"
#include "expr/column_expr.h"
```

[↑ Back to docs](function_expr_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expr_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `include`

```

#include "function_expr.h"
#include "expr/column_expr.h"
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](function_expr_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](function_expr_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](function_expr_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `nullptr`

```
FunctionExpr::~FunctionExpr() {
    if (arguments_ != nullptr) {
        for (auto &expr_ptr : *arguments_) {
```

[↑ Back to docs](function_expr_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expr_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `ParsedExpr`

```
    if (arguments_ != nullptr) {
        for (ParsedExpr *expr_ptr : *arguments_) {
            ss << expr_ptr->ToString();
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `return`

```
        ss << func_name_ << "()";
        return ss.str();
    }
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](function_expr_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `size`

```

    if (arguments_->size() == 1) {
        // Unary argument function
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `ss`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `star`

```
        ColumnExpr *column_expr = dynamic_cast<ColumnExpr *>(arguments_->at(0));
        if (column_expr && column_expr->star_) {
            ss << fu...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `star_`

```
        ColumnExpr *column_expr = dynamic_cast<ColumnExpr *>(arguments_->at(0));
        if (column_expr && column_expr->star_) {
            ss << fu...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `string`

```

std::string FunctionExpr::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `stringstream`

```
std::string FunctionExpr::ToString() const {
    std::stringstream ss;

```

[↑ Back to docs](function_expr_cpp_docs.md)


## T

### `ToString`

```

std::string FunctionExpr::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## U

### `Unary`

```
    if (arguments_->size() == 1) {
        // Unary argument function
        ColumnExpr *column_expr = dynamic_cast<ColumnExpr *>(arguments_->at(0));
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](function_expr_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](function_expr_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](function_expr_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](function_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
