# Keywords Index: kv_utility_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/kv_utility_ut.cpp`
**Total Keywords:** 100

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `BaseTest`

```

class KVUtilityTest : public BaseTest {};

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :kv_utility;
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `CatalogDbKey`

```
    {
        std::string key = KeyEncode::CatalogDbKey(db_name, ts1);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `CatalogTableKey`

```
    {
        std::string key = KeyEncode::CatalogTableKey(db_id, table_name, ts2);
        EXPECT_STREQ(key.c_str(), "catalog|tbl|3|tbl1|0");
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `c_str`

```
        std::string key = KeyEncode::CatalogDbKey(db_name, ts1);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        u64 ts = GetTimestam...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `catalog`

```
        std::string key = KeyEncode::CatalogDbKey(db_name, ts1);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        u64 ts = GetTimestam...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `class`

```

class KVUtilityTest : public BaseTest {};

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `code`

```
import :kv_utility;
import :kv_code;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `col1`

```
    std::string table_id = "10";
    std::string column_name = "col1";
    TxnTimeStamp ts1 = 123;
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `column_name`

```
    std::string table_id = "10";
    std::string column_name = "col1";
    TxnTimeStamp ts1 = 123;
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## D

### `db1`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `db_id`

```
    std::string db_name = "db1";
    std::string db_id = "3";
    std::string table_name = "tbl1";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `db_name`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        u64 ts = GetTimestampFromKey(key);
        EXPECT_EQ(ts, 123);
    }
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        std::string key = KeyEncode::CatalogDbKey(db_name, ts1);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        u64 ts = GetTimestam...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## G

### `GetTimestampFromKey`

```
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        u64 ts = GetTimestampFromKey(key);
        EXPECT_EQ(ts, 123);
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## H

### `here`

```
TEST_F(KVUtilityTest, test1) {
    // Test code here
    std::string db_name = "db1";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :kv_utility;
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.kv_utility;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.kv_utility;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `KVUtilityTest`

```

class KVUtilityTest : public BaseTest {};

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `KeyEncode`

```
    {
        std::string key = KeyEncode::CatalogDbKey(db_name, ts1);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `key`

```
    {
        std::string key = KeyEncode::CatalogDbKey(db_name, ts1);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `kv_code`

```
import :kv_utility;
import :kv_code;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `kv_utility`

```

module infinity_core:ut.kv_utility;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `public`

```

class KVUtilityTest : public BaseTest {};

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `std`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `string`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(KVUtilityTest, test1) {
    // Test code here
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `Test`

```

class KVUtilityTest : public BaseTest {};

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `TxnTimeStamp`

```
    std::string column_name = "col1";
    TxnTimeStamp ts1 = 123;
    TxnTimeStamp ts2 = 0;
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `table_id`

```
    std::string table_name = "tbl1";
    std::string table_id = "10";
    std::string column_name = "col1";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `table_name`

```
    std::string db_id = "3";
    std::string table_name = "tbl1";
    std::string table_id = "10";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `tbl`

```
    std::string db_id = "3";
    std::string table_name = "tbl1";
    std::string table_id = "10";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `tbl1`

```
    std::string db_id = "3";
    std::string table_name = "tbl1";
    std::string table_id = "10";
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `test1`

```

TEST_F(KVUtilityTest, test1) {
    // Test code here
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `ts1`

```
    std::string column_name = "col1";
    TxnTimeStamp ts1 = 123;
    TxnTimeStamp ts2 = 0;
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `ts2`

```
    TxnTimeStamp ts1 = 123;
    TxnTimeStamp ts2 = 0;
    {
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `u64`

```
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        u64 ts = GetTimestampFromKey(key);
        EXPECT_EQ(ts, 123);
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
