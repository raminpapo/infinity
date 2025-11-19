# Keywords Index: array_info.h

**Source:** `src/parser/type/info/array_info.h`
**Total Keywords:** 110

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_info_h_docs.md)

### `Array`

```

class ArrayInfo : public TypeInfo {
public:
```

[↑ Back to docs](array_info_h_docs.md)

### `ArrayInfo`

```

class ArrayInfo : public TypeInfo {
public:
```

[↑ Back to docs](array_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)

### `always`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](array_info_h_docs.md)

### `bool`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `bytes`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_info_h_docs.md)

### `class`

```

class ArrayInfo : public TypeInfo {
public:
```

[↑ Back to docs](array_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)

### `const`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](array_info_h_docs.md)

### `costs`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)


## D

### `DataType`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `data`

```

#include "type/data_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](array_info_h_docs.md)

### `data_type`

```

#include "type/data_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](array_info_h_docs.md)

### `default`

```

    ~ArrayInfo() override = default;

```

[↑ Back to docs](array_info_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std;
```

[↑ Back to docs](array_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](array_info_h_docs.md)


## E

### `ElemSize`

```

    [[nodiscard]] size_t ElemSize() const { return elem_type_.Size(); }

```

[↑ Back to docs](array_info_h_docs.md)

### `ElemType`

```

    [[nodiscard]] const DataType &ElemType() const { return elem_type_; }

```

[↑ Back to docs](array_info_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)

### `elem_type`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `elem_type_`

```

    explicit ArrayInfo(DataType elem_type) : TypeInfo(TypeInfoType::kArray), elem_type_(std::move(elem_type)) {}

```

[↑ Back to docs](array_info_h_docs.md)

### `endif`

```
import std;
#endif

```

[↑ Back to docs](array_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)

### `explicit`

```

    explicit ArrayInfo(DataType elem_type) : TypeInfo(TypeInfoType::kArray), elem_type_(std::move(elem_type)) {}

```

[↑ Back to docs](array_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)


## H

### `heap`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_info_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_info_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](array_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std;
#endif
```

[↑ Back to docs](array_info_h_docs.md)

### `include`

```

#include "type/data_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](array_info_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](array_info_h_docs.md)


## J

### `json`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](array_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](array_info_h_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `make_shared`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)

### `memory`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)

### `move`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](array_info_h_docs.md)

### `nlohmann`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `nodiscard`

```
    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](array_info_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](array_info_h_docs.md)

### `operator`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_info_h_docs.md)

### `other`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `override`

```

    ~ArrayInfo() override = default;

```

[↑ Back to docs](array_info_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](array_info_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](array_info_h_docs.md)

### `private`

```

private:
    DataType elem_type_;
```

[↑ Back to docs](array_info_h_docs.md)

### `public`

```

class ArrayInfo : public TypeInfo {
public:
```

[↑ Back to docs](array_info_h_docs.md)


## R

### `Real`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_info_h_docs.md)

### `return`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)

### `Serialize`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `Size`

```
    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `size_t`

```
    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_info_h_docs.md)

### `static`

```
public:
    static std::shared_ptr<ArrayInfo> Make(DataType elem_type) { return std::make_shared<ArrayInfo>(std::move(elem_type)); }

```

[↑ Back to docs](array_info_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std;
#endif
```

[↑ Back to docs](array_info_h_docs.md)

### `stored`

```

    // Array always costs 8 bytes. Real data is stored in heap memory.
    [[nodiscard]] size_t Size() const override;
```

[↑ Back to docs](array_info_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](array_info_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](array_info_h_docs.md)

### `TypeInfo`

```

class ArrayInfo : public TypeInfo {
public:
```

[↑ Back to docs](array_info_h_docs.md)

### `TypeInfoType`

```

    explicit ArrayInfo(DataType elem_type) : TypeInfo(TypeInfoType::kArray), elem_type_(std::move(elem_type)) {}

```

[↑ Back to docs](array_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)

### `type`

```

#include "type/data_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](array_info_h_docs.md)

### `type_info`

```
#include "type/data_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](array_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](array_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
