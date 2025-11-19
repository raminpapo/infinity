# Keywords Index: explain_ut.cpp

**Source:** `src/unit_test/executor/pipeline/explain_ut.cpp`
**Total Keywords:** 102

---


## A

### `AGGREGATE`

```
    fragment_text.push_back(std::make_shared<std::string>("   - expressions: [c1 (#0)]"));
    fragment_text.push_back(std::make_shared<std::string>("...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `AlignParagraphs`

```

    PhysicalExplain::AlignParagraphs(fragment_text, task_text);

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `aggregate`

```
    fragment_text.push_back(std::make_shared<std::string>("-> AGGREGATE (3)"));
    fragment_text.push_back(std::make_shared<std::string>("   - aggreg...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class ExplainTest : public BaseTest {};

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :physical_explain;
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class ExplainTest : public BaseTest {};

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## D

### `default_db`

```
    fragment_text.push_back(std::make_shared<std::string>("-> TABLE SCAN (2)"));
    fragment_text.push_back(std::make_shared<std::string>("   - table...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(fragment_text.size(), task_text.size());
}
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `ExplainTest`

```
using namespace infinity;
class ExplainTest : public BaseTest {};

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `explain`

```

module infinity_core:ut.explain;

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `expressions`

```
    fragment_text.push_back(std::make_shared<std::string>("   - table index: #4"));
    fragment_text.push_back(std::make_shared<std::string>("   - ex...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## F

### `FRAGMENT`

```

    fragment_text.push_back(std::make_shared<std::string>("FRAGMENT (1)"));
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (7)"))...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `Fragment`

```

    task_text.push_back(std::make_shared<std::string>("Fragment #1 * 4 Task"));
    task_text.push_back(std::make_shared<std::string>("-> Task #0"));
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `fragment_text`

```

    std::vector<std::shared_ptr<std::string>> fragment_text;
    std::vector<std::shared_ptr<std::string>> task_text;
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `group`

```
    fragment_text.push_back(std::make_shared<std::string>("   - aggregate: []"));
    fragment_text.push_back(std::make_shared<std::string>("   - grou...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](explain_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :physical_explain;
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `index`

```
    fragment_text.push_back(std::make_shared<std::string>("-> PROJECT (4)"));
    fragment_text.push_back(std::make_shared<std::string>("   - table in...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.explain;

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.explain;

```

[↑ Back to docs](explain_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_ut_cpp_docs.md)


## M

### `make_shared`

```

    fragment_text.push_back(std::make_shared<std::string>("FRAGMENT (1)"));
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (7)"))...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](explain_ut_cpp_docs.md)


## N

### `name`

```

using namespace infinity;
class ExplainTest : public BaseTest {};
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class ExplainTest : public BaseTest {};
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `output_columns`

```
    fragment_text.push_back(std::make_shared<std::string>("   - table index: #1"));
    fragment_text.push_back(std::make_shared<std::string>("   - ou...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## P

### `PROJECT`

```
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (7)"));
    fragment_text.push_back(std::make_shared<std::string>("-> PROJECT (4)")...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `PhysicalExplain`

```

    PhysicalExplain::AlignParagraphs(fragment_text, task_text);

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `physical_explain`

```
import :ut.base_test;
import :physical_explain;

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class ExplainTest : public BaseTest {};

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `push_back`

```

    fragment_text.push_back(std::make_shared<std::string>("FRAGMENT (1)"));
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (7)"))...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## S

### `SCAN`

```
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (9)"));
    fragment_text.push_back(std::make_shared<std::string>("-> TABLE SCAN (2...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `SINK`

```
    fragment_text.push_back(std::make_shared<std::string>("FRAGMENT (1)"));
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (7)"));...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `SOURCE`

```
    fragment_text.push_back(std::make_shared<std::string>("   - group by: [c1 (#0)]"));
    fragment_text.push_back(std::make_shared<std::string>("-> ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<std::string>> fragment_text;
    std::vector<std::shared_ptr<std::string>> task_text;
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `size`

```

    EXPECT_EQ(fragment_text.size(), task_text.size());
}
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `std`

```

    std::vector<std::shared_ptr<std::string>> fragment_text;
    std::vector<std::shared_ptr<std::string>> task_text;
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `string`

```

    std::vector<std::shared_ptr<std::string>> fragment_text;
    std::vector<std::shared_ptr<std::string>> task_text;
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## T

### `TABLE`

```
    fragment_text.push_back(std::make_shared<std::string>("-> SINK (9)"));
    fragment_text.push_back(std::make_shared<std::string>("-> TABLE SCAN (2...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `TEST_F`

```

TEST_F(ExplainTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `Task`

```

    task_text.push_back(std::make_shared<std::string>("Fragment #1 * 4 Task"));
    task_text.push_back(std::make_shared<std::string>("-> Task #0"));
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `table`

```
    fragment_text.push_back(std::make_shared<std::string>("-> PROJECT (4)"));
    fragment_text.push_back(std::make_shared<std::string>("   - table in...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `task_text`

```
    std::vector<std::shared_ptr<std::string>> fragment_text;
    std::vector<std::shared_ptr<std::string>> task_text;

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `test1`

```

TEST_F(ExplainTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class ExplainTest : public BaseTest {};
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `vector`

```

    std::vector<std::shared_ptr<std::string>> fragment_text;
    std::vector<std::shared_ptr<std::string>> task_text;
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
