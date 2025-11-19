# Keywords Index: constant_expr.h

**Source:** `src/parser/expr/constant_expr.h`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `bool`

```

    bool bool_value_{false};
    int64_t integer_value_{0};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `bool_value_`

```

    bool bool_value_{false};
    int64_t integer_value_{0};
```

[↑ Back to docs](constant_expr_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `ColumnDef`

```

class ColumnDef;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `ConstantExpr`

```

class ConstantExpr : public ParsedExpr {
public:
```

[↑ Back to docs](constant_expr_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `char`

```

    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `class`

```

class ColumnDef;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `col_def`

```

    void TrySortSparseVec(const ColumnDef *col_def);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](constant_expr_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `const`

```

    ConstantExpr(ConstantExpr &&constant_expr) noexcept;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `constant_expr`

```

    ConstantExpr(ConstantExpr &&constant_expr) noexcept;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `constant_expr_str`

```

    static std::shared_ptr<ParsedExpr> Deserialize(std::string_view constant_expr_str);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `curly_brackets_array_`

```
    std::pair<std::vector<int64_t>, std::vector<double>> double_sparse_array_{};
    std::vector<std::shared_ptr<ConstantExpr>> curly_brackets_array_{...
```

[↑ Back to docs](constant_expr_h_docs.md)


## D

### `Deserialize`

```

    static std::shared_ptr<ParsedExpr> Deserialize(std::string_view constant_expr_str);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `date_value_`

```
    TimeUnit interval_type_{TimeUnit::kInvalidUnit};
    char *date_value_{nullptr};
    std::vector<int64_t> long_array_{};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `datetime`

```
#include "parsed_expr.h"
#include "type/datetime/interval_type.h"

```

[↑ Back to docs](constant_expr_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](constant_expr_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `double`

```
    int64_t integer_value_{0};
    double double_value_{0};
    char *str_value_{nullptr};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `double_array_`

```
    std::vector<int64_t> long_array_{};
    std::vector<double> double_array_{};
    std::vector<std::shared_ptr<ConstantExpr>> sub_array_array_{};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `double_sparse_array_`

```
    std::pair<std::vector<int64_t>, std::vector<int64_t>> long_sparse_array_{};
    std::pair<std::vector<int64_t>, std::vector<double>> double_sparse...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `double_value_`

```
    int64_t integer_value_{0};
    double double_value_{0};
    char *str_value_{nullptr};
```

[↑ Back to docs](constant_expr_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](constant_expr_h_docs.md)

### `enum`

```

enum class LiteralType : int32_t {
    kBoolean,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `explicit`

```
public:
    explicit ConstantExpr(LiteralType literal_type) : ParsedExpr(ParsedExprType::kConstant), literal_type_(literal_type) {}

```

[↑ Back to docs](constant_expr_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)


## F

### `false`

```

    bool bool_value_{false};
    int64_t integer_value_{0};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)


## G

### `GetSizeInBytes`

```

    int32_t GetSizeInBytes() const;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](constant_expr_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](constant_expr_h_docs.md)

### `include`

```

#include "parsed_expr.h"
#include "type/datetime/interval_type.h"
```

[↑ Back to docs](constant_expr_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](constant_expr_h_docs.md)

### `int32_t`

```

enum class LiteralType : int32_t {
    kBoolean,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `int64_t`

```
    bool bool_value_{false};
    int64_t integer_value_{0};
    double double_value_{0};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `integer_value_`

```
    bool bool_value_{false};
    int64_t integer_value_{0};
    double double_value_{0};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `interval_type`

```
#include "parsed_expr.h"
#include "type/datetime/interval_type.h"

```

[↑ Back to docs](constant_expr_h_docs.md)

### `interval_type_`

```
    char *str_value_{nullptr};
    TimeUnit interval_type_{TimeUnit::kInvalidUnit};
    char *date_value_{nullptr};
```

[↑ Back to docs](constant_expr_h_docs.md)


## J

### `json`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](constant_expr_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_h_docs.md)

### `LiteralType`

```

enum class LiteralType : int32_t {
    kBoolean,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](constant_expr_h_docs.md)

### `literal_type`

```
public:
    explicit ConstantExpr(LiteralType literal_type) : ParsedExpr(ParsedExprType::kConstant), literal_type_(literal_type) {}

```

[↑ Back to docs](constant_expr_h_docs.md)

### `literal_type_`

```
public:
    explicit ConstantExpr(LiteralType literal_type) : ParsedExpr(ParsedExprType::kConstant), literal_type_(literal_type) {}

```

[↑ Back to docs](constant_expr_h_docs.md)

### `long_array_`

```
    char *date_value_{nullptr};
    std::vector<int64_t> long_array_{};
    std::vector<double> double_array_{};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `long_sparse_array_`

```
    std::vector<std::shared_ptr<ConstantExpr>> sub_array_array_{};
    std::pair<std::vector<int64_t>, std::vector<int64_t>> long_sparse_array_{};
   ...
```

[↑ Back to docs](constant_expr_h_docs.md)


## M

### `maxbytes`

```

    static std::shared_ptr<ParsedExpr> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](constant_expr_h_docs.md)

### `nlohmann`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `noexcept`

```

    ConstantExpr(ConstantExpr &&constant_expr) noexcept;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `nullptr`

```
    double double_value_{0};
    char *str_value_{nullptr};
    TimeUnit interval_type_{TimeUnit::kInvalidUnit};
```

[↑ Back to docs](constant_expr_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](constant_expr_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `override`

```

    ~ConstantExpr() override;

```

[↑ Back to docs](constant_expr_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](constant_expr_h_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](constant_expr_h_docs.md)

### `ParsedExpr`

```

class ConstantExpr : public ParsedExpr {
public:
```

[↑ Back to docs](constant_expr_h_docs.md)

### `ParsedExprType`

```
public:
    explicit ConstantExpr(LiteralType literal_type) : ParsedExpr(ParsedExprType::kConstant), literal_type_(literal_type) {}

```

[↑ Back to docs](constant_expr_h_docs.md)

### `pair`

```
    std::vector<std::shared_ptr<ConstantExpr>> sub_array_array_{};
    std::pair<std::vector<int64_t>, std::vector<int64_t>> long_sparse_array_{};
   ...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `parsed_expr`

```

#include "parsed_expr.h"
#include "type/datetime/interval_type.h"
```

[↑ Back to docs](constant_expr_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](constant_expr_h_docs.md)

### `ptr`

```

    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `public`

```

class ConstantExpr : public ParsedExpr {
public:
```

[↑ Back to docs](constant_expr_h_docs.md)


## R

### `ReadAdv`

```

    static std::shared_ptr<ParsedExpr> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](constant_expr_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `Serialize`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `shared_ptr`

```

    static std::shared_ptr<ParsedExpr> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `static`

```

    static std::shared_ptr<ParsedExpr> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](constant_expr_h_docs.md)

### `str_value_`

```
    double double_value_{0};
    char *str_value_{nullptr};
    TimeUnit interval_type_{TimeUnit::kInvalidUnit};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `string_view`

```

    static std::shared_ptr<ParsedExpr> Deserialize(std::string_view constant_expr_str);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `sub_array_array_`

```
    std::vector<double> double_array_{};
    std::vector<std::shared_ptr<ConstantExpr>> sub_array_array_{};
    std::pair<std::vector<int64_t>, std::v...
```

[↑ Back to docs](constant_expr_h_docs.md)


## T

### `TimeUnit`

```
    char *str_value_{nullptr};
    TimeUnit interval_type_{TimeUnit::kInvalidUnit};
    char *date_value_{nullptr};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `TrySortSparseVec`

```

    void TrySortSparseVec(const ColumnDef *col_def);

```

[↑ Back to docs](constant_expr_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_h_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](constant_expr_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `type`

```
#include "parsed_expr.h"
#include "type/datetime/interval_type.h"

```

[↑ Back to docs](constant_expr_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](constant_expr_h_docs.md)

### `vector`

```
    char *date_value_{nullptr};
    std::vector<int64_t> long_array_{};
    std::vector<double> double_array_{};
```

[↑ Back to docs](constant_expr_h_docs.md)

### `void`

```

    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](constant_expr_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](constant_expr_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](constant_expr_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](constant_expr_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](constant_expr_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](constant_expr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
