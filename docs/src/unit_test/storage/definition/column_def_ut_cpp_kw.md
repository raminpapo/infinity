# Keywords Index: column_def_ut.cpp

**Source:** `src/unit_test/storage/definition/column_def_ut.cpp`
**Total Keywords:** 106

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `auto`

```
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(Logical...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class ColumnDefTest : public BaseTest {};

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `ColumnDef`

```
using namespace infinity;
class ColumnDefTest : public BaseTest {};

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `ColumnDefTest`

```
using namespace infinity;
class ColumnDefTest : public BaseTest {};

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `ConstraintType`

```

    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `c_str`

```
    EXPECT_EQ(column_def_ptr->id(), 0);
    EXPECT_STREQ(column_def_ptr->name().c_str(), "c1");
    EXPECT_EQ(column_def_ptr->ToString(), "c1 TinyInt ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class ColumnDefTest : public BaseTest {};

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `column_def`

```

module infinity_core:ut.column_def;

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `column_def_ptr`

```
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(Logical...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `constraints`

```

    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## D

### `DataType`

```
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(Logical...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `default`

```
    EXPECT_STREQ(column_def_ptr->name().c_str(), "c1");
    EXPECT_EQ(column_def_ptr->ToString(), "c1 TinyInt Not nullable Unique default Null");
}
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "c1", constraints);
    EXPECT_E...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    EXPECT_EQ(column_def_ptr->id(), 0);
    EXPECT_STREQ(column_def_ptr->name().c_str(), "c1");
    EXPECT_EQ(column_def_ptr->ToString(), "c1 TinyInt ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column_def;

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column_def;

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `insert`

```
    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kUnique);
    constraints.insert(ConstraintType::kNotNull);
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `LogicalType`

```
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(Logical...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import column_def;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## M

### `make_shared`

```
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(Logical...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## N

### `Not`

```
    constraints.insert(ConstraintType::kUnique);
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDe...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `Null`

```
    constraints.insert(ConstraintType::kUnique);
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDe...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `name`

```

using namespace infinity;
class ColumnDefTest : public BaseTest {};
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class ColumnDefTest : public BaseTest {};
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `nullable`

```
    EXPECT_STREQ(column_def_ptr->name().c_str(), "c1");
    EXPECT_EQ(column_def_ptr->ToString(), "c1 TinyInt Not nullable Unique default Null");
}
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## P

### `PrimaryKey`

```
    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kPrimaryKey);
    auto column_def_ptr = std::make_shared<ColumnDef>(3...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class ColumnDefTest : public BaseTest {};

```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `set`

```

    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `std`

```

    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ColumnDefTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `TinyInt`

```
    constraints.insert(ConstraintType::kNotNull);
    auto column_def_ptr = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(DataType(Logical...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `ToString`

```
    EXPECT_STREQ(column_def_ptr->name().c_str(), "c1");
    EXPECT_EQ(column_def_ptr->ToString(), "c1 TinyInt Not nullable Unique default Null");
}
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `test1`

```

TEST_F(ColumnDefTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `test2`

```

TEST_F(ColumnDefTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## U

### `Unique`

```
    std::set<ConstraintType> constraints;
    constraints.insert(ConstraintType::kUnique);
    constraints.insert(ConstraintType::kNotNull);
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class ColumnDefTest : public BaseTest {};
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## V

### `Varchar`

```
    constraints.insert(ConstraintType::kPrimaryKey);
    auto column_def_ptr = std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_def_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_def_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
