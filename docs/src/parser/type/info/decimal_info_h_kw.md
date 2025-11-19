# Keywords Index: decimal_info.h

**Source:** `src/parser/type/info/decimal_info.h`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `bool`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](decimal_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `class`

```

class DecimalInfo : public TypeInfo {
public:
```

[↑ Back to docs](decimal_info_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](decimal_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `const`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](decimal_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_info_h_docs.md)


## D

### `DecimalInfo`

```

class DecimalInfo : public TypeInfo {
public:
```

[↑ Back to docs](decimal_info_h_docs.md)

### `DecrObjectCount`

```
    ~DecimalInfo() override {
        //        GlobalResourceUsage::DecrObjectCount();
    }
```

[↑ Back to docs](decimal_info_h_docs.md)

### `decimal`

```
    [[nodiscard]] inline std::string ToString() const override {
        return "decimal(" + std::to_string(precision_) + ", " + std::to_string(scale_...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](decimal_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_info_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](decimal_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `explicit`

```

    explicit DecimalInfo(int64_t precision, int64_t scale) : TypeInfo(TypeInfoType::kDecimal), precision_(precision), scale_(scale) {
        //     ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)


## G

### `GlobalResourceUsage`

```
    explicit DecimalInfo(int64_t precision, int64_t scale) : TypeInfo(TypeInfoType::kDecimal), precision_(precision), scale_(scale) {
        //      ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `global_resource_usage`

```
#include "parser_assert.h"
#include "stats/global_resource_usage.h"
#include "type/type_info.h"
```

[↑ Back to docs](decimal_info_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `IncrObjectCount`

```
    explicit DecimalInfo(int64_t precision, int64_t scale) : TypeInfo(TypeInfoType::kDecimal), precision_(precision), scale_(scale) {
        //      ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](decimal_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](decimal_info_h_docs.md)

### `include`

```

#include "parser_assert.h"
#include "stats/global_resource_usage.h"
```

[↑ Back to docs](decimal_info_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](decimal_info_h_docs.md)

### `inline`

```

    [[nodiscard]] inline std::string ToString() const override {
        return "decimal(" + std::to_string(precision_) + ", " + std::to_string(scale...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `int64_t`

```
public:
    static std::shared_ptr<DecimalInfo> Make(int64_t precision, int64_t scale);

```

[↑ Back to docs](decimal_info_h_docs.md)


## J

### `json`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](decimal_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](decimal_info_h_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<DecimalInfo> Make(int64_t precision, int64_t scale);

```

[↑ Back to docs](decimal_info_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](decimal_info_h_docs.md)

### `nlohmann`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](decimal_info_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] int64_t precision() const { return precision_; }

```

[↑ Back to docs](decimal_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](decimal_info_h_docs.md)

### `operator`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](decimal_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `other`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](decimal_info_h_docs.md)

### `override`

```

    ~DecimalInfo() override {
        //        GlobalResourceUsage::DecrObjectCount();
```

[↑ Back to docs](decimal_info_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](decimal_info_h_docs.md)

### `parser_assert`

```

#include "parser_assert.h"
#include "stats/global_resource_usage.h"
```

[↑ Back to docs](decimal_info_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](decimal_info_h_docs.md)

### `precision`

```
public:
    static std::shared_ptr<DecimalInfo> Make(int64_t precision, int64_t scale);

```

[↑ Back to docs](decimal_info_h_docs.md)

### `precision_`

```

    explicit DecimalInfo(int64_t precision, int64_t scale) : TypeInfo(TypeInfoType::kDecimal), precision_(precision), scale_(scale) {
        //     ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `private`

```

private:
    int64_t precision_;
```

[↑ Back to docs](decimal_info_h_docs.md)

### `public`

```

class DecimalInfo : public TypeInfo {
public:
```

[↑ Back to docs](decimal_info_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `return`

```

    [[nodiscard]] int64_t precision() const { return precision_; }

```

[↑ Back to docs](decimal_info_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `Serialize`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](decimal_info_h_docs.md)

### `Size`

```

    [[nodiscard]] size_t Size() const override { return 16u; }

```

[↑ Back to docs](decimal_info_h_docs.md)

### `scale`

```
public:
    static std::shared_ptr<DecimalInfo> Make(int64_t precision, int64_t scale);

```

[↑ Back to docs](decimal_info_h_docs.md)

### `scale_`

```

    explicit DecimalInfo(int64_t precision, int64_t scale) : TypeInfo(TypeInfoType::kDecimal), precision_(precision), scale_(scale) {
        //     ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<DecimalInfo> Make(int64_t precision, int64_t scale);

```

[↑ Back to docs](decimal_info_h_docs.md)

### `size_t`

```

    [[nodiscard]] size_t Size() const override { return 16u; }

```

[↑ Back to docs](decimal_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `static`

```
public:
    static std::shared_ptr<DecimalInfo> Make(int64_t precision, int64_t scale);

```

[↑ Back to docs](decimal_info_h_docs.md)

### `stats`

```
#include "parser_assert.h"
#include "stats/global_resource_usage.h"
#include "type/type_info.h"
```

[↑ Back to docs](decimal_info_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](decimal_info_h_docs.md)

### `string`

```

    [[nodiscard]] inline std::string ToString() const override {
        return "decimal(" + std::to_string(precision_) + ", " + std::to_string(scale...
```

[↑ Back to docs](decimal_info_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const override {
        return "decimal(" + std::to_string(precision_) + ", " + std::to_string(scale...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `TypeInfo`

```

class DecimalInfo : public TypeInfo {
public:
```

[↑ Back to docs](decimal_info_h_docs.md)

### `TypeInfoType`

```

    explicit DecimalInfo(int64_t precision, int64_t scale) : TypeInfo(TypeInfoType::kDecimal), precision_(precision), scale_(scale) {
        //     ...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `to_string`

```
    [[nodiscard]] inline std::string ToString() const override {
        return "decimal(" + std::to_string(precision_) + ", " + std::to_string(scale_...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `type`

```
#include "stats/global_resource_usage.h"
#include "type/type_info.h"

```

[↑ Back to docs](decimal_info_h_docs.md)

### `type_info`

```
#include "stats/global_resource_usage.h"
#include "type/type_info.h"

```

[↑ Back to docs](decimal_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
