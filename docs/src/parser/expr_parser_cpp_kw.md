# Keywords Index: expr_parser.cpp

**Source:** `src/parser/expr_parser.cpp`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `avoid`

```

    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `c_str`

```

    state_ = expression_scan_string(expr_text.c_str(), scanner_);

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `cerr`

```
    if (sqllex_init(&scanner_)) {
        std::cerr << "Init lexer error" << std::endl;
    }
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `const`

```

void ExprParser::Parse(const std::string &expr_text, ExpressionParserResult *result) {

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## E

### `ExprParser`

```

ExprParser::ExprParser() {
    scanner_ = nullptr;
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `ExpressionParserResult`

```

void ExprParser::Parse(const std::string &expr_text, ExpressionParserResult *result) {

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `endl`

```
    if (sqllex_init(&scanner_)) {
        std::cerr << "Init lexer error" << std::endl;
    }
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `error`

```
    if (sqllex_init(&scanner_)) {
        std::cerr << "Init lexer error" << std::endl;
    }
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expr_parser`

```

#include "expr_parser.h"

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expr_text`

```

void ExprParser::Parse(const std::string &expr_text, ExpressionParserResult *result) {

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expression`

```

ExprParser::~ExprParser() { expressionlex_destroy(scanner_); }

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expression_delete_buffer`

```

    expression_delete_buffer(state_, scanner_);
}
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expression_scan_string`

```

    state_ = expression_scan_string(expr_text.c_str(), scanner_);

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expressionlex_destroy`

```

ExprParser::~ExprParser() { expressionlex_destroy(scanner_); }

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `expressionparse`

```
    result->Reset();
    if (expressionparse(scanner_, result)) {
        std::cerr << "Parse expression error: " << expr_text << std::endl;
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `Init`

```
    if (sqllex_init(&scanner_)) {
        std::cerr << "Init lexer error" << std::endl;
    }
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `include`

```

#include "expr_parser.h"

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](expr_parser_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `later`

```

    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `lexer`

```

#include "lexer.h"

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expr_parser_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `nullptr`

```
ExprParser::ExprParser() {
    scanner_ = nullptr;
    state_ = nullptr;
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `Parse`

```

ExprParser::ExprParser() {
    scanner_ = nullptr;
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `polluting`

```

    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## R

### `Reset`

```
    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
    if (expressionparse(scanner_, result)) {
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `reset`

```

    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `result`

```

void ExprParser::Parse(const std::string &expr_text, ExpressionParserResult *result) {

```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `scanner_`

```
ExprParser::ExprParser() {
    scanner_ = nullptr;
    state_ = nullptr;
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `shall`

```

    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `sqllex_init`

```
    state_ = nullptr;
    if (sqllex_init(&scanner_)) {
        std::cerr << "Init lexer error" << std::endl;
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `state_`

```
    scanner_ = nullptr;
    state_ = nullptr;
    if (sqllex_init(&scanner_)) {
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `string`

```

void ExprParser::Parse(const std::string &expr_text, ExpressionParserResult *result) {

```

[↑ Back to docs](expr_parser_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `void`

```

void ExprParser::Parse(const std::string &expr_text, ExpressionParserResult *result) {

```

[↑ Back to docs](expr_parser_cpp_docs.md)


## W

### `WARNING`

```

    // WARNING: shall reset result to avoid polluting later Parse!
    result->Reset();
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expr_parser_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expr_parser_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
