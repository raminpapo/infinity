# Keywords Index: match_expression_impl.cpp

**Source:** `src/expression/match_expression_impl.cpp`
**Total Keywords:** 101

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `alias_`

```
std::string MatchExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &other = static_cast<const MatchExpression &>(other_base);
    bool eq = (fields_ == other.fields_ && matching_text_ == other.mat...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `BaseExpression`

```
MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(Ex...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `base_expression`

```
import :logger;
import :base_expression;
import :expression_type;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `bool`

```

bool MatchExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatch) {
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `const`

```

MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(E...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(Ex...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `empty`

```
std::string MatchExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `expr_str`

```
    }
    std::string expr_str = fmt::format("MATCH TEXT ('{}', '{}', '{}'{})",
                                       fields_,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `expression_type`

```
import :base_expression;
import :expression_type;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## F

### `false`

```
    if (other_base.type() != ExpressionType::kMatch) {
        return false;
    }
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `fields`

```

MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(E...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `fields_`

```
MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(Ex...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `fmt`

```
    }
    std::string expr_str = fmt::format("MATCH TEXT ('{}', '{}', '{}'{})",
                                       fields_,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `format`

```
    }
    std::string expr_str = fmt::format("MATCH TEXT ('{}', '{}', '{}'{})",
                                       fields_,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 MatchExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `hash`

```
    u64 h = 0;
    h ^= std::hash<std::string>()(fields_);
    h ^= std::hash<std::string>()(matching_text_);
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `import`

```

import :match_expression;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:match_expression.impl;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:match_expression.impl;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `logger`

```

import :logger;
import :base_expression;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## M

### `MATCH`

```
    }
    std::string expr_str = fmt::format("MATCH TEXT ('{}', '{}', '{}'{})",
                                       fields_,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `MatchExpression`

```

MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(E...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `match_expression`

```

module infinity_core:match_expression.impl;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `matching_text`

```

MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(E...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `matching_text_`

```
MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(Ex...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `optional_filter_`

```
                                       options_text_,
                                       optional_filter_ ? fmt::format(", WHERE {}", optional_fil...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `options_text`

```

MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(E...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `options_text_`

```
    : BaseExpression(ExpressionType::kMatch, std::vector<std::shared_ptr<BaseExpression>>()), fields_(fields), matching_text_(matching_text),
      op...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `other`

```

bool MatchExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatch) {
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `other_base`

```

bool MatchExpression::Eq(const BaseExpression &other_base) const {
    if (other_base.type() != ExpressionType::kMatch) {
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `return`

```
    if (!alias_.empty()) {
        return alias_;
    }
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `shared_ptr`

```
MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(Ex...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const MatchExpression &>(other_base);
    bool eq = (fields_ == other.fields_ && matching_text_ == other.mat...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `string`

```

MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(E...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## T

### `TEXT`

```
    }
    std::string expr_str = fmt::format("MATCH TEXT ('{}', '{}', '{}'{})",
                                       fields_,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `ToString`

```

std::string MatchExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `type`

```
import :base_expression;
import :expression_type;

```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `u64`

```

u64 MatchExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `vector`

```
MatchExpression::MatchExpression(const std::string &fields, const std::string &matching_text, const std::string &options_text)
    : BaseExpression(Ex...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `WHERE`

```
                                       options_text_,
                                       optional_filter_ ? fmt::format(", WHERE {}", optional_fil...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
