# Keywords Index: case_expr.cpp

**Source:** `src/parser/expr/case_expr.cpp`
**Total Keywords:** 88

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `auto`

```
    if (case_check_array_ != nullptr) {
        for (auto &when_then : *case_check_array_) {
            ss << " WHEN " << when_then->when_->ToString(...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## C

### `CASE`

```

    ss << "CASE ";
    if (expr_ != nullptr) {
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `CaseExpr`

```

CaseExpr::~CaseExpr() {
    if (expr_ != nullptr) {
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `case_check_array_`

```
    }
    if (case_check_array_ != nullptr) {
        for (WhenThen *check_ptr : *case_check_array_) {
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `case_expr`

```

#include "case_expr.h"

```

[↑ Back to docs](case_expr_cpp_docs.md)

### `check_ptr`

```
    if (case_check_array_ != nullptr) {
        for (WhenThen *check_ptr : *case_check_array_) {
            delete check_ptr;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `const`

```

std::string CaseExpr::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](case_expr_cpp_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `delete`

```
    if (when_ != nullptr) {
        delete when_;
        when_ = nullptr;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## E

### `ELSE`

```
    if (else_expr_ != nullptr) {
        ss << " ELSE " << else_expr_->ToString();
    }
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `else_expr_`

```
    }
    if (else_expr_ != nullptr) {
        delete else_expr_;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](case_expr_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `expr_`

```
CaseExpr::~CaseExpr() {
    if (expr_ != nullptr) {
        delete expr_;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expr_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `include`

```

#include "case_expr.h"

```

[↑ Back to docs](case_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](case_expr_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](case_expr_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](case_expr_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `nullptr`

```
WhenThen::~WhenThen() {
    if (when_ != nullptr) {
        delete when_;
```

[↑ Back to docs](case_expr_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expr_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `return`

```
    }
    return ss.str();
}
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](case_expr_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `string`

```

std::string CaseExpr::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `stringstream`

```
std::string CaseExpr::ToString() const {
    std::stringstream ss;

```

[↑ Back to docs](case_expr_cpp_docs.md)


## T

### `THEN`

```
        for (auto &when_then : *case_check_array_) {
            ss << " WHEN " << when_then->when_->ToString() << " THEN " << when_then->then_->ToStr...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `ToString`

```

std::string CaseExpr::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `then_`

```
    }
    if (then_ != nullptr) {
        delete then_;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](case_expr_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `WHEN`

```
        for (auto &when_then : *case_check_array_) {
            ss << " WHEN " << when_then->when_->ToString() << " THEN " << when_then->then_->ToStr...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `WhenThen`

```

WhenThen::~WhenThen() {
    if (when_ != nullptr) {
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `when_`

```
WhenThen::~WhenThen() {
    if (when_ != nullptr) {
        delete when_;
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `when_then`

```
    if (case_check_array_ != nullptr) {
        for (auto &when_then : *case_check_array_) {
            ss << " WHEN " << when_then->when_->ToString(...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](case_expr_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](case_expr_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](case_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
