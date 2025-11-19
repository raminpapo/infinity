# Keywords Index: create_table_info.h

**Source:** `src/parser/statement/extra/create_table_info.h`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `bitmap_info`

```
#include "type/data_type.h"
#include "type/info/bitmap_info.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `ColumnDef`

```

    std::vector<ColumnDef *> column_defs_{};
    std::vector<TableConstraint *> constraints_{};
```

[↑ Back to docs](create_table_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `CreateTableInfo`

```

class CreateTableInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_table_info_h_docs.md)

### `class`

```

class CreateTableInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_table_info_h_docs.md)

### `column_def`

```

#include "definition/column_def.h"
#include "extra_ddl_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `column_defs_`

```

    std::vector<ColumnDef *> column_defs_{};
    std::vector<TableConstraint *> constraints_{};
```

[↑ Back to docs](create_table_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](create_table_info_h_docs.md)

### `constraints_`

```
    std::vector<ColumnDef *> column_defs_{};
    std::vector<TableConstraint *> constraints_{};

```

[↑ Back to docs](create_table_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_table_info_h_docs.md)


## D

### `DDLType`

```
public:
    explicit CreateTableInfo() : ExtraDDLInfo(DDLType::kTable) {}

```

[↑ Back to docs](create_table_info_h_docs.md)

### `data_type`

```
#include "statement/statement_common.h"
#include "type/data_type.h"
#include "type/info/bitmap_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `decimal_info`

```
#include "type/info/bitmap_info.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `definition`

```

#include "definition/column_def.h"
#include "extra_ddl_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_table_info_h_docs.md)


## E

### `ExtraDDLInfo`

```

class CreateTableInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_table_info_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `embedding_info`

```
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `explicit`

```
public:
    explicit CreateTableInfo() : ExtraDDLInfo(DDLType::kTable) {}

```

[↑ Back to docs](create_table_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `extra_ddl_info`

```
#include "definition/column_def.h"
#include "extra_ddl_info.h"
#include "statement/select_statement.h"
```

[↑ Back to docs](create_table_info_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `final`

```

class CreateTableInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_table_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `InitParameter`

```

    std::vector<infinity::InitParameter *> properties_{};

```

[↑ Back to docs](create_table_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `include`

```

#include "definition/column_def.h"
#include "extra_ddl_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](create_table_info_h_docs.md)

### `info`

```
#include "definition/column_def.h"
#include "extra_ddl_info.h"
#include "statement/select_statement.h"
```

[↑ Back to docs](create_table_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](create_table_info_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](create_table_info_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](create_table_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `nullptr`

```

    SelectStatement *select_{nullptr};
};
```

[↑ Back to docs](create_table_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](create_table_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_h_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](create_table_info_h_docs.md)

### `properties_`

```

    std::vector<infinity::InitParameter *> properties_{};

```

[↑ Back to docs](create_table_info_h_docs.md)

### `public`

```

class CreateTableInfo final : public ExtraDDLInfo {
public:
```

[↑ Back to docs](create_table_info_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `SelectStatement`

```

    SelectStatement *select_{nullptr};
};
```

[↑ Back to docs](create_table_info_h_docs.md)

### `select_`

```
#include "extra_ddl_info.h"
#include "statement/select_statement.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `select_statement`

```
#include "extra_ddl_info.h"
#include "statement/select_statement.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)

### `sparse_info`

```
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"

```

[↑ Back to docs](create_table_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `statement`

```
#include "extra_ddl_info.h"
#include "statement/select_statement.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `statement_common`

```
#include "statement/select_statement.h"
#include "statement/statement_common.h"
#include "type/data_type.h"
```

[↑ Back to docs](create_table_info_h_docs.md)

### `std`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](create_table_info_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](create_table_info_h_docs.md)


## T

### `TableConstraint`

```
    std::vector<ColumnDef *> column_defs_{};
    std::vector<TableConstraint *> constraints_{};

```

[↑ Back to docs](create_table_info_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](create_table_info_h_docs.md)

### `table_name_`

```

    std::string table_name_{};

```

[↑ Back to docs](create_table_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `type`

```
#include "statement/statement_common.h"
#include "type/data_type.h"
#include "type/info/bitmap_info.h"
```

[↑ Back to docs](create_table_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_h_docs.md)

### `vector`

```

    std::vector<ColumnDef *> column_defs_{};
    std::vector<TableConstraint *> constraints_{};
```

[↑ Back to docs](create_table_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_table_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
