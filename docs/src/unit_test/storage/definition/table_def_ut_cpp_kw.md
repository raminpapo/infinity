# Keywords Index: table_def_ut.cpp

**Source:** `src/unit_test/storage/definition/table_def_ut.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `auto`

```
        constraints.insert(ConstraintType::kNotNull);
        auto column_def_ptr =
            std::make_shared<ColumnDef>(column_id++, std::make_sha...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class TableDefTest : public BaseTest {};

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `buf`

```
        int32_t exp_size = table_def.GetSizeInBytes();
        std::vector<char> buf(exp_size, char(0));
        char *buf_beg = buf.data();
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `buf_beg`

```
        std::vector<char> buf(exp_size, char(0));
        char *buf_beg = buf.data();
        char *ptr = buf_beg;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `ColumnDef`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `ConstraintType`

```
    {
        std::set<ConstraintType> constraints;
        constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `char`

```
        auto column_def_ptr =
            std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kVarchar)), "c2", ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class TableDefTest : public BaseTest {};

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `column_count`

```
    EXPECT_EQ(*table_def.table_comment(), "t1_comment");
    EXPECT_EQ(table_def.column_count(), 2u);
    EXPECT_EQ(table_def.GetColIdByName("c1"), 0u...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `column_def`

```
import logical_type;
import column_def;
import data_type;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `column_def_ptr`

```
        constraints.insert(ConstraintType::kNotNull);
        auto column_def_ptr =
            std::make_shared<ColumnDef>(column_id++, std::make_sha...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `column_id`

```

    i64 column_id = 0;
    {
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `columns`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `const`

```
    {
        std::set<ConstraintType> constraints;
        constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `constraints`

```
    {
        std::set<ConstraintType> constraints;
        constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## D

### `DataType`

```
        auto column_def_ptr =
            std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "c1", ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `data`

```
import column_def;
import data_type;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `default_db`

```

    TableDef table_def(std::make_shared<std::string>("default_db"),
                       std::make_shared<std::string>("t1"),
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(*table_def.table_name(), "t1");
    EXPECT_EQ(*table_def.schema_name(), "default_db");
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `EXPECT_NE`

```
        EXPECT_EQ(ptr_r - buf_beg, exp_size);
        EXPECT_NE(table_def2, nullptr);
        EXPECT_EQ(*table_def2, table_def);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `emplace_back`

```
            std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "c1", constraints);
        columns....
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `exp_size`

```

        int32_t exp_size = table_def.GetSizeInBytes();
        std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## G

### `GetColIdByName`

```
    EXPECT_EQ(table_def.column_count(), 2u);
    EXPECT_EQ(table_def.GetColIdByName("c1"), 0u);
    EXPECT_EQ(table_def.GetColIdByName("c2"), 1u);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `GetSizeInBytes`

```

        int32_t exp_size = table_def.GetSizeInBytes();
        std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `i64`

```

    i64 column_id = 0;
    {
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.table_def;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `infinity_context`

```
import :table_def;
import :infinity_context;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.table_def;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `insert`

```
        std::set<ConstraintType> constraints;
        constraints.insert(ConstraintType::kUnique);
        constraints.insert(ConstraintType::kNotNull...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `int32_t`

```

        int32_t exp_size = table_def.GetSizeInBytes();
        std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `LogicalType`

```
        auto column_def_ptr =
            std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "c1", ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :table_def;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import column_def;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## M

### `make_shared`

```
        auto column_def_ptr =
            std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "c1", ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `maxbytes`

```
        const char *ptr_r = buf_beg;
        int32_t maxbytes = exp_size;
        std::shared_ptr<TableDef> table_def2 = table_def.ReadAdv(ptr_r, maxb...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class TableDefTest : public BaseTest {};
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `nullptr`

```
        EXPECT_EQ(ptr_r - buf_beg, exp_size);
        EXPECT_NE(table_def2, nullptr);
        EXPECT_EQ(*table_def2, table_def);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `ptr`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `ptr_r`

```

        const char *ptr_r = buf_beg;
        int32_t maxbytes = exp_size;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class TableDefTest : public BaseTest {};

```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## R

### `ReadAdv`

```
        int32_t maxbytes = exp_size;
        std::shared_ptr<TableDef> table_def2 = table_def.ReadAdv(ptr_r, maxbytes);
        EXPECT_EQ(ptr_r - buf_...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `ReadWrite`

```

TEST_F(TableDefTest, ReadWrite) {
    using namespace infinity;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `schema_name`

```
    EXPECT_EQ(*table_def.table_name(), "t1");
    EXPECT_EQ(*table_def.schema_name(), "default_db");
    EXPECT_EQ(*table_def.table_comment(), "t1_com...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `set`

```
    {
        std::set<ConstraintType> constraints;
        constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `std`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `string`

```

    TableDef table_def(std::make_shared<std::string>("default_db"),
                       std::make_shared<std::string>("t1"),
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(TableDefTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `TableDef`

```
using namespace infinity;
class TableDefTest : public BaseTest {};

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `TableDefTest`

```
using namespace infinity;
class TableDefTest : public BaseTest {};

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `t1_comment`

```
                       std::make_shared<std::string>("t1"),
                       std::make_shared<std::string>("t1_comment"),
                      ...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `table_comment`

```
    EXPECT_EQ(*table_def.schema_name(), "default_db");
    EXPECT_EQ(*table_def.table_comment(), "t1_comment");
    EXPECT_EQ(table_def.column_count()...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `table_def`

```

module infinity_core:ut.table_def;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `table_def2`

```
        int32_t maxbytes = exp_size;
        std::shared_ptr<TableDef> table_def2 = table_def.ReadAdv(ptr_r, maxbytes);
        EXPECT_EQ(ptr_r - buf_...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `table_name`

```

    EXPECT_EQ(*table_def.table_name(), "t1");
    EXPECT_EQ(*table_def.schema_name(), "default_db");
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `test1`

```

TEST_F(TableDefTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class TableDefTest : public BaseTest {};
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `vector`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;

```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `WriteAdv`

```
        char *ptr = buf_beg;
        table_def.WriteAdv(ptr);
        EXPECT_EQ(ptr - buf_beg, exp_size);
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
