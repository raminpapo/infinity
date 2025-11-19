# Keywords Index: create_index_info.h

**Source:** `src/parser/statement/extra/create_index_info.h`
**Total Keywords:** 100

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `CreateIndexInfo`

```

class CreateIndexInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_index_info_h_docs.md)

### `class`

```

enum class IndexType {
    kIVF,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `column_name_`

```
    IndexType index_type_{IndexType::kInvalid};
    std::string column_name_{};
    std::vector<InitParameter *> *index_param_list_{nullptr};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_index_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `const`

```
    static std::string IndexTypeToString(IndexType index_type);
    static IndexType StringToIndexType(const std::string &index_type_str);
};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_info_h_docs.md)


## D

### `DDLType`

```
public:
    explicit CreateIndexInfo() : ExtraDDLInfo(DDLType::kIndex) {}

```

[↑ Back to docs](create_index_info_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](create_index_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_info_h_docs.md)


## E

### `ExtraDDLInfo`

```

class CreateIndexInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_index_info_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](create_index_info_h_docs.md)

### `enum`

```

enum class IndexType {
    kIVF,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `explicit`

```
public:
    explicit CreateIndexInfo() : ExtraDDLInfo(DDLType::kIndex) {}

```

[↑ Back to docs](create_index_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `extra_ddl_info`

```

#include "extra_ddl_info.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](create_index_info_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `final`

```

class CreateIndexInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_index_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `IndexInfo`

```

struct IndexInfo {
    ~IndexInfo();
```

[↑ Back to docs](create_index_info_h_docs.md)

### `IndexType`

```

enum class IndexType {
    kIVF,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `IndexTypeToString`

```

    static std::string IndexTypeToString(IndexType index_type);
    static IndexType StringToIndexType(const std::string &index_type_str);
```

[↑ Back to docs](create_index_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `InitParameter`

```
    std::string column_name_{};
    std::vector<InitParameter *> *index_param_list_{nullptr};

```

[↑ Back to docs](create_index_info_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](create_index_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_index_info_h_docs.md)

### `include`

```

#include "extra_ddl_info.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](create_index_info_h_docs.md)

### `index_info_`

```

    IndexInfo *index_info_{};
};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `index_name_`

```
    std::string table_name_{};
    std::string index_name_{};

```

[↑ Back to docs](create_index_info_h_docs.md)

### `index_param_list_`

```
    std::string column_name_{};
    std::vector<InitParameter *> *index_param_list_{nullptr};

```

[↑ Back to docs](create_index_info_h_docs.md)

### `index_type`

```
    ~IndexInfo();
    IndexType index_type_{IndexType::kInvalid};
    std::string column_name_{};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `index_type_`

```
    ~IndexInfo();
    IndexType index_type_{IndexType::kInvalid};
    std::string column_name_{};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `index_type_str`

```
    static std::string IndexTypeToString(IndexType index_type);
    static IndexType StringToIndexType(const std::string &index_type_str);
};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](create_index_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](create_index_info_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](create_index_info_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](create_index_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `nullptr`

```
    std::string column_name_{};
    std::vector<InitParameter *> *index_param_list_{nullptr};

```

[↑ Back to docs](create_index_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](create_index_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](create_index_info_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](create_index_info_h_docs.md)

### `public`

```

class CreateIndexInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_index_info_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `StringToIndexType`

```
    static std::string IndexTypeToString(IndexType index_type);
    static IndexType StringToIndexType(const std::string &index_type_str);
};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `schema_name_`

```

    std::string schema_name_{};
    std::string table_name_{};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `statement`

```
#include "extra_ddl_info.h"
#include "statement/statement_common.h"

```

[↑ Back to docs](create_index_info_h_docs.md)

### `statement_common`

```
#include "extra_ddl_info.h"
#include "statement/statement_common.h"

```

[↑ Back to docs](create_index_info_h_docs.md)

### `static`

```

    static std::string IndexTypeToString(IndexType index_type);
    static IndexType StringToIndexType(const std::string &index_type_str);
```

[↑ Back to docs](create_index_info_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_index_info_h_docs.md)

### `string`

```
    IndexType index_type_{IndexType::kInvalid};
    std::string column_name_{};
    std::vector<InitParameter *> *index_param_list_{nullptr};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `struct`

```

struct IndexInfo {
    ~IndexInfo();
```

[↑ Back to docs](create_index_info_h_docs.md)


## T

### `ToString`

```

    static std::string IndexTypeToString(IndexType index_type);
    static IndexType StringToIndexType(const std::string &index_type_str);
```

[↑ Back to docs](create_index_info_h_docs.md)

### `table_name_`

```
    std::string schema_name_{};
    std::string table_name_{};
    std::string index_name_{};
```

[↑ Back to docs](create_index_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_h_docs.md)

### `vector`

```
    std::string column_name_{};
    std::vector<InitParameter *> *index_param_list_{nullptr};

```

[↑ Back to docs](create_index_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
