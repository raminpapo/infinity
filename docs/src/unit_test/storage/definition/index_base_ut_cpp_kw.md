# Keywords Index: index_base_ut.cpp

**Source:** `src/unit_test/storage/definition/index_base_ut.cpp`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `auto`

```
    //    std::cout << "index_base: " << index_base->ToString() << std::endl;
    for (auto parameter : parameters) {
        delete parameter;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class IndexBaseTest : public BaseTest {};

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :index_base;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `buf`

```
    int32_t exp_size = index_base->GetSizeInBytes();
    std::vector<char> buf(exp_size, char(0));
    char *buf_beg = buf.data();
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `buf_beg`

```
    std::vector<char> buf(exp_size, char(0));
    char *buf_beg = buf.data();
    char *ptr = buf_beg;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `char`

```
    int32_t exp_size = index_base->GetSizeInBytes();
    std::vector<char> buf(exp_size, char(0));
    char *buf_beg = buf.data();
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class IndexBaseTest : public BaseTest {};

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `col1`

```

    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `col2`

```

    std::vector<std::string> columns{"col1", "col2"};
    std::vector<InitParameter *> parameters;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `columns`

```

    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `comment`

```
    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `const`

```

    const char *ptr_r = buf_beg;
    int32_t maxbytes = exp_size;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `cout`

```
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"), "tbl1_idx1", columns, parameters);
    //...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## D

### `data`

```
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParameter("plain_storage_data_type", "float"));

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `delete`

```
    for (auto parameter : parameters) {
        delete parameter;
    }
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    index_base->WriteAdv(ptr);
    EXPECT_EQ(ptr - buf_beg, exp_size);

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `EXPECT_NE`

```
    EXPECT_EQ(ptr_r - buf_beg, exp_size);
    EXPECT_NE(index_base.get(), nullptr);
    EXPECT_EQ(*index_base, *index_base1);
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `ef_construction`

```
    parameters.emplace_back(new InitParameter("m", "16"));
    parameters.emplace_back(new InitParameter("ef_construction", "200"));
    parameters.em...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `emplace_back`

```
    std::vector<InitParameter *> parameters;
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParam...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `encode`

```
    parameters.emplace_back(new InitParameter("ef_construction", "200"));
    parameters.emplace_back(new InitParameter("encode", "plain"));

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `endl`

```
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"), "tbl1_idx1", columns, parameters);
    //...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `exp_size`

```

    int32_t exp_size = index_base->GetSizeInBytes();
    std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `float`

```
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParameter("plain_storage_data_type", "float"));

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `full_text_readwrite`

```

TEST_F(IndexBaseTest, full_text_readwrite) {
    using namespace infinity;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## G

### `GetSizeInBytes`

```

    int32_t exp_size = index_base->GetSizeInBytes();
    std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `get`

```
    EXPECT_EQ(ptr_r - buf_beg, exp_size);
    EXPECT_NE(index_base.get(), nullptr);
    EXPECT_EQ(*index_base, *index_base1);
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## H

### `hnsw_readwrite`

```

TEST_F(IndexBaseTest, hnsw_readwrite) {
    using namespace infinity;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `IndexBase`

```
using namespace infinity;
class IndexBaseTest : public BaseTest {};

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `IndexBaseTest`

```
using namespace infinity;
class IndexBaseTest : public BaseTest {};

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `IndexFullText`

```
    auto index_base =
        IndexFullText::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"), "tbl1_idx1", c...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `IndexHnsw`

```
    auto index_base =
        IndexHnsw::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"), "tbl1_idx1", colum...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `IndexIVF`

```
    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `InitParameter`

```
    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
    parameters.emplace_back(new InitParameter("metric", "l2...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `idx1`

```
    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :index_base;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `index_base`

```

module infinity_core:ut.index_base;

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `index_base1`

```
    int32_t maxbytes = exp_size;
    std::shared_ptr<IndexBase> index_base1 = IndexBase::ReadAdv(ptr_r, maxbytes);
    //    std::cout << "index_base1...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `index_full_text`

```
import :index_hnsw;
import :index_full_text;

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_ivf;
import :index_hnsw;
import :index_full_text;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `index_ivf`

```
import :index_base;
import :index_ivf;
import :index_hnsw;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.index_base;

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.index_base;

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `int32_t`

```

    int32_t exp_size = index_base->GetSizeInBytes();
    std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `ivf_readwrite`

```

TEST_F(IndexBaseTest, ivf_readwrite) {
    using namespace infinity;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## M

### `Make`

```
    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `make_shared`

```
    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `maxbytes`

```
    const char *ptr_r = buf_beg;
    int32_t maxbytes = exp_size;
    std::shared_ptr<IndexBase> index_base1 = IndexBase::ReadAdv(ptr_r, maxbytes);
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `metric`

```
    std::vector<InitParameter *> parameters;
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParam...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class IndexBaseTest : public BaseTest {};
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `new`

```
    std::vector<InitParameter *> parameters;
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParam...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `nullptr`

```
    EXPECT_EQ(ptr_r - buf_beg, exp_size);
    EXPECT_NE(index_base.get(), nullptr);
    EXPECT_EQ(*index_base, *index_base1);
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## P

### `parameter`

```
    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
    parameters.emplace_back(new InitParameter("metric", "l2...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `parameters`

```
    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
    parameters.emplace_back(new InitParameter("metric", "l2...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `plain`

```
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParameter("plain_storage_data_type", "float"));

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `plain_storage_data_type`

```
    parameters.emplace_back(new InitParameter("metric", "l2"));
    parameters.emplace_back(new InitParameter("plain_storage_data_type", "float"));

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `ptr`

```

    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `ptr_r`

```

    const char *ptr_r = buf_beg;
    int32_t maxbytes = exp_size;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class IndexBaseTest : public BaseTest {};

```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## R

### `ReadAdv`

```
    int32_t maxbytes = exp_size;
    std::shared_ptr<IndexBase> index_base1 = IndexBase::ReadAdv(ptr_r, maxbytes);
    //    std::cout << "index_base1...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `statement_common`

```

import statement_common;

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `std`

```

    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `string`

```

    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(IndexBaseTest, ivf_readwrite) {
    using namespace infinity;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `ToString`

```
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"), "tbl1_idx1", columns, parameters);
    //...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `tbl1_idx1`

```
    std::shared_ptr<IndexBase> index_base =
        IndexIVF::Make(std::make_shared<std::string>("idx1"), std::make_shared<std::string>("test comment"...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class IndexBaseTest : public BaseTest {};
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `vector`

```

    std::vector<std::string> columns{"col1"};
    std::vector<InitParameter *> parameters;
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `WriteAdv`

```
    char *ptr = buf_beg;
    index_base->WriteAdv(ptr);
    EXPECT_EQ(ptr - buf_beg, exp_size);
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
