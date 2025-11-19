# Keywords Index: decimal_info.cpp

**Source:** `src/parser/type/info/decimal_info.cpp`
**Total Keywords:** 98

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `auto`

```

    auto *decimal_info_ptr = (DecimalInfo *)(&other);

```

[↑ Back to docs](decimal_info_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `bool`

```

bool DecimalInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kDecimal)
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `const`

```

bool DecimalInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kDecimal)
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## D

### `Decimal`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `DecimalInfo`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `decimal_info`

```

#include "decimal_info.h"
#include "type/number/decimal_type.h"
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `decimal_info_ptr`

```

    auto *decimal_info_ptr = (DecimalInfo *)(&other);

```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `decimal_type`

```
#include "decimal_info.h"
#include "type/number/decimal_type.h"

```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## F

### `false`

```
    if (other.type() != TypeInfoType::kDecimal)
        return false;

```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `fmt`

```
    }
    ParserAssert(scale <= precision, fmt::format("Decimal scale {} is greater than precision {}.", scale, precision));
    ParserAssert(precisio...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `format`

```
    }
    ParserAssert(scale <= precision, fmt::format("Decimal scale {} is greater than precision {}.", scale, precision));
    ParserAssert(precisio...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `greater`

```
    }
    ParserAssert(scale <= precision, fmt::format("Decimal scale {} is greater than precision {}.", scale, precision));
    ParserAssert(precisio...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `include`

```

#include "decimal_info.h"
#include "type/number/decimal_type.h"
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `int64_t`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## J

### `json`

```

nlohmann::json DecimalInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](decimal_info_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `make_shared`

```

    return std::make_shared<DecimalInfo>(precision, scale);
}
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `nlohmann`

```

nlohmann::json DecimalInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `number`

```
#include "decimal_info.h"
#include "type/number/decimal_type.h"

```

[↑ Back to docs](decimal_info_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `operator`

```

bool DecimalInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kDecimal)
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `other`

```

bool DecimalInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kDecimal)
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `ParserAssert`

```
    }
    ParserAssert(scale <= precision, fmt::format("Decimal scale {} is greater than precision {}.", scale, precision));
    ParserAssert(precisio...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `precision`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `precision_`

```

    return this->precision_ == decimal_info_ptr->precision_ && this->scale_ == decimal_info_ptr->scale_;
}
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `return`

```

    return std::make_shared<DecimalInfo>(precision, scale);
}
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `Serialize`

```

nlohmann::json DecimalInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `scale`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `scale_`

```

    return this->precision_ == decimal_info_ptr->precision_ && this->scale_ == decimal_info_ptr->scale_;
}
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `std`

```

std::shared_ptr<DecimalInfo> DecimalInfo::Make(int64_t precision, int64_t scale) {
    if (precision == 0 && scale == 0) {
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## T

### `TypeInfo`

```

bool DecimalInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kDecimal)
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `TypeInfoType`

```
bool DecimalInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kDecimal)
        return false;
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `than`

```
    }
    ParserAssert(scale <= precision, fmt::format("Decimal scale {} is greater than precision {}.", scale, precision));
    ParserAssert(precisio...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `type`

```
#include "decimal_info.h"
#include "type/number/decimal_type.h"

```

[↑ Back to docs](decimal_info_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_info_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
