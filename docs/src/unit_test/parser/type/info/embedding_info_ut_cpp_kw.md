# Keywords Index: embedding_info_ut.cpp

**Source:** `src/unit_test/parser/type/info/embedding_info_ut.cpp`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `auto`

```

    auto embedding_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemBit, 256);
    EXPECT_EQ(embedding_info_ptr->Size(), 32u);
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `cout`

```
    json["type_info"] = embedding_info_ptr->Serialize();
    //    std::cout << json.dump() << std::endl;
    //    EXPECT_EQ(json.dump(), "{\"type_in...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## D

### `Dimension`

```
    EXPECT_EQ(embedding_info_ptr->Size(), 32u);
    EXPECT_EQ(embedding_info_ptr->Dimension(), 256u);
    EXPECT_EQ(embedding_info_ptr->Type(), Embedd...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `dump`

```
    json["type_info"] = embedding_info_ptr->Serialize();
    //    std::cout << json.dump() << std::endl;
    //    EXPECT_EQ(json.dump(), "{\"type_in...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    auto embedding_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemBit, 256);
    EXPECT_EQ(embedding_info_ptr->Size(), 32u);
    EXPECT_EQ(emb...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, PARSER_EMBEDDING_LIMIT + 1), ParserException);

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `EmbeddingDataType`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, PARSER_EMBEDDING_LIMIT + 1), ParserException);

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `EmbeddingInfo`

```
using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `EmbeddingInfoTest`

```
using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `embedding_info`

```

module infinity_core:ut.embedding_info;

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `embedding_info_ptr`

```

    auto embedding_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemBit, 256);
    EXPECT_EQ(embedding_info_ptr->Size(), 32u);
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `endl`

```
    json["type_info"] = embedding_info_ptr->Serialize();
    //    std::cout << json.dump() << std::endl;
    //    EXPECT_EQ(json.dump(), "{\"type_in...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.embedding_info;

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.embedding_info;

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import embedding_info;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## J

### `json`

```

    nlohmann::json json;
    json["type_info"] = embedding_info_ptr->Serialize();
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `knn_expr`

```
import embedding_info;
import knn_expr;
import parser_assert;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## M

### `Make`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, PARSER_EMBEDDING_LIMIT + 1), ParserException);

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `nlohmann`

```

    nlohmann::json json;
    json["type_info"] = embedding_info_ptr->Serialize();
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## P

### `PARSER_EMBEDDING_LIMIT`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, PARSER_EMBEDDING_LIMIT + 1), ParserException);

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `ParserException`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, PARSER_EMBEDDING_LIMIT + 1), ParserException);

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `parser_assert`

```
import knn_expr;
import parser_assert;
import parser_defaults;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `parser_defaults`

```
import parser_assert;
import parser_defaults;

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `precision`

```
    //    std::cout << json.dump() << std::endl;
    //    EXPECT_EQ(json.dump(), "{\"type_info\":{\"precision\":38,\"scale\":38}}");
}
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `Serialize`

```
    nlohmann::json json;
    json["type_info"] = embedding_info_ptr->Serialize();
    //    std::cout << json.dump() << std::endl;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `Size`

```
    auto embedding_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemBit, 256);
    EXPECT_EQ(embedding_info_ptr->Size(), 32u);
    EXPECT_EQ(emb...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `scale`

```
    //    std::cout << json.dump() << std::endl;
    //    EXPECT_EQ(json.dump(), "{\"type_info\":{\"precision\":38,\"scale\":38}}");
}
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `size_t`

```
    embedding_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemInt64, PARSER_EMBEDDING_LIMIT);
    EXPECT_EQ(embedding_info_ptr->Size(), size_t(...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `std`

```
    json["type_info"] = embedding_info_ptr->Serialize();
    //    std::cout << json.dump() << std::endl;
    //    EXPECT_EQ(json.dump(), "{\"type_in...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(EmbeddingInfoTest, embedding_info_A) {
    using namespace infinity;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `Type`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, PARSER_EMBEDDING_LIMIT + 1), ParserException);

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `type_info`

```
    nlohmann::json json;
    json["type_info"] = embedding_info_ptr->Serialize();
    //    std::cout << json.dump() << std::endl;
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `u64`

```
    EXPECT_EQ(embedding_info_ptr->Size(), size_t(PARSER_EMBEDDING_LIMIT * 8));
    EXPECT_EQ(embedding_info_ptr->Dimension(), (u64)PARSER_EMBEDDING_LI...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class EmbeddingInfoTest : public BaseTest {};
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
