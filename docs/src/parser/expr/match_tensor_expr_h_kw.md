# Keywords Index: match_tensor_expr.h

**Source:** `src/parser/expr/match_tensor_expr.h`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `bool`

```
public:
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `ConstantExpr`

```
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void S...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `char`

```
    [[nodiscard]] std::string ToString() const override;
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string s...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `class`

```

enum class MatchTensorSearchMethod : uint8_t {
    kInvalid,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `column_expr`

```
    void SetSearchMethodStr(std::string search_method);
    void SetSearchColumn(ParsedExpr *&column_expr) noexcept;
    void SetOptionalFilter(Parsed...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `column_expr_`

```
    MatchTensorSearchMethod search_method_enum_ = MatchTensorSearchMethod::kInvalid;
    std::unique_ptr<ParsedExpr> column_expr_;
    EmbeddingDataTy...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `complex`

```
#include "parsed_expr.h"
#include "parser/type/complex/embedding_type.h"

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `const`

```

#include "constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `constant_expr`

```

#include "constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `dimension_`

```
    std::unique_ptr<char[]> query_tensor_data_ptr_;
    uint32_t dimension_ = 0;
    std::string options_text_;
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## E

### `EmbeddingDataType`

```
    std::unique_ptr<ParsedExpr> column_expr_;
    EmbeddingDataType embedding_data_type_ = EmbeddingDataType::kElemInvalid;
    std::unique_ptr<char[]...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `embedding_data_type`

```
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void S...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `embedding_data_type_`

```
    std::unique_ptr<ParsedExpr> column_expr_;
    EmbeddingDataType embedding_data_type_ = EmbeddingDataType::kElemInvalid;
    std::unique_ptr<char[]...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `embedding_type`

```
#include "parsed_expr.h"
#include "parser/type/complex/embedding_type.h"

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `enum`

```

enum class MatchTensorSearchMethod : uint8_t {
    kInvalid,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `explicit`

```
public:
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## F

### `false`

```
    std::string index_name_;
    bool ignore_index_ = false;
};
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `filter_expr`

```
    void SetSearchColumn(ParsedExpr *&column_expr) noexcept;
    void SetOptionalFilter(ParsedExpr *&filter_expr) noexcept;
    void SetExtraOptions(c...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `filter_expr_`

```
    std::string options_text_;
    std::unique_ptr<ParsedExpr> filter_expr_;
    std::string index_name_;
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `final`

```

class MatchTensorExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `ignore_index_`

```
    std::string index_name_;
    bool ignore_index_ = false;
};
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `include`

```

#include "constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `index_name_`

```
    std::unique_ptr<ParsedExpr> filter_expr_;
    std::string index_name_;
    bool ignore_index_ = false;
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## M

### `MatchTensorExpr`

```

class MatchTensorExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `MatchTensorSearchMethod`

```

enum class MatchTensorSearchMethod : uint8_t {
    kInvalid,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `method`

```
    [[nodiscard]] std::string ToString() const override;
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string s...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `nodiscard`

```
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] std::str...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `noexcept`

```
    void SetSearchMethodStr(std::string search_method);
    void SetSearchColumn(ParsedExpr *&column_expr) noexcept;
    void SetOptionalFilter(Parsed...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `options_text_`

```
    uint32_t dimension_ = 0;
    std::string options_text_;
    std::unique_ptr<ParsedExpr> filter_expr_;
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `override`

```
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] std::str...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `own_memory`

```
public:
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `own_memory_`

```
public:
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `ParsedExpr`

```

class MatchTensorExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `ParsedExprType`

```
public:
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `parsed_expr`

```
#include "constant_expr.h"
#include "parsed_expr.h"
#include "parser/type/complex/embedding_type.h"
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `parser`

```
#include "parsed_expr.h"
#include "parser/type/complex/embedding_type.h"

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `public`

```

class MatchTensorExpr final : public ParsedExpr {
public:
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## Q

### `query_tensor_data_ptr_`

```
    EmbeddingDataType embedding_data_type_ = EmbeddingDataType::kElemInvalid;
    std::unique_ptr<char[]> query_tensor_data_ptr_;
    uint32_t dimensi...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## R

### `raw_embedding_data_type`

```
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void S...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `raw_options_text`

```
    void SetOptionalFilter(ParsedExpr *&filter_expr) noexcept;
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_e...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `raw_search_method`

```
    [[nodiscard]] std::string ToString() const override;
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string s...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `raw_tensor_expr`

```
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void S...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## S

### `SearchMethodToString`

```
    void SetQueryTensorStr(std::string embedding_data_type, const ConstantExpr *tensor_expr);
    static std::string SearchMethodToString(MatchTensorS...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetExtraOptions`

```
    void SetOptionalFilter(ParsedExpr *&filter_expr) noexcept;
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_e...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetOptionalFilter`

```
    void SetSearchColumn(ParsedExpr *&column_expr) noexcept;
    void SetOptionalFilter(ParsedExpr *&filter_expr) noexcept;
    void SetExtraOptions(c...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetQueryTensor`

```
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void S...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetQueryTensorStr`

```
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void SetQueryTensorStr(std::string embedding_data_type, c...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetSearchColumn`

```
    void SetSearchMethodStr(std::string search_method);
    void SetSearchColumn(ParsedExpr *&column_expr) noexcept;
    void SetOptionalFilter(Parsed...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetSearchMethod`

```
    [[nodiscard]] std::string ToString() const override;
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string s...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `SetSearchMethodStr`

```
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string search_method);
    void SetSearchColumn(ParsedExpr *&colu...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `search_method`

```
    [[nodiscard]] std::string ToString() const override;
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string s...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `search_method_enum_`

```
    const bool own_memory_;
    MatchTensorSearchMethod search_method_enum_ = MatchTensorSearchMethod::kInvalid;
    std::unique_ptr<ParsedExpr> colum...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `static`

```
    void SetQueryTensorStr(std::string embedding_data_type, const ConstantExpr *tensor_expr);
    static std::string SearchMethodToString(MatchTensorS...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `string`

```
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] std::str...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## T

### `ToString`

```
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] std::str...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `tensor_expr`

```
    void SetExtraOptions(char *&raw_options_text);
    void SetQueryTensor(char *&raw_embedding_data_type, ConstantExpr *&raw_tensor_expr);
    void S...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `true`

```
public:
    explicit MatchTensorExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kMatchTensor), own_memory_(own_memory) {}
    [[nodiscard]] ...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `type`

```
#include "parsed_expr.h"
#include "parser/type/complex/embedding_type.h"

```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `uint32_t`

```
    std::unique_ptr<char[]> query_tensor_data_ptr_;
    uint32_t dimension_ = 0;
    std::string options_text_;
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `uint8_t`

```

enum class MatchTensorSearchMethod : uint8_t {
    kInvalid,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `unique_ptr`

```
    MatchTensorSearchMethod search_method_enum_ = MatchTensorSearchMethod::kInvalid;
    std::unique_ptr<ParsedExpr> column_expr_;
    EmbeddingDataTy...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `void`

```
    [[nodiscard]] std::string ToString() const override;
    void SetSearchMethod(char *&raw_search_method);
    void SetSearchMethodStr(std::string s...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_expr_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_expr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
