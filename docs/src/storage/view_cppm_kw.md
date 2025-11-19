# Keywords Index: view.cppm

**Source:** `src/storage/view.cppm`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](view_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](view_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](view_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](view_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](view_cppm_docs.md)

### `CreateViewInfo`

```
public:
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
                  std::shared_ptr<std::vector<std::string>> column_names,
```

[↑ Back to docs](view_cppm_docs.md)

### `class`

```

export class View {
public:
```

[↑ Back to docs](view_cppm_docs.md)

### `column_names`

```
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
                  std::shared_ptr<std::vector<std::string>> column_names,
        ...
```

[↑ Back to docs](view_cppm_docs.md)

### `column_names_`

```
                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types)
        : create_view_info_(std::move(create_view_info)), colu...
```

[↑ Back to docs](view_cppm_docs.md)

### `column_types`

```
                  std::shared_ptr<std::vector<std::string>> column_names,
                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> co...
```

[↑ Back to docs](view_cppm_docs.md)

### `column_types_`

```
                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types)
        : create_view_info_(std::move(create_view_info)), colu...
```

[↑ Back to docs](view_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline const std::string &schema_name() const { return create_view_info_->schema_name_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](view_cppm_docs.md)

### `create_view_info`

```
import select_statement;
import create_view_info;
import data_type;
```

[↑ Back to docs](view_cppm_docs.md)

### `create_view_info_`

```
                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types)
        : create_view_info_(std::move(create_view_info)), colu...
```

[↑ Back to docs](view_cppm_docs.md)


## D

### `DataType`

```
                  std::shared_ptr<std::vector<std::string>> column_names,
                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> co...
```

[↑ Back to docs](view_cppm_docs.md)

### `data_type`

```
import create_view_info;
import data_type;

```

[↑ Back to docs](view_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](view_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)

### `explicit`

```
public:
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
                  std::shared_ptr<std::vector<std::string>> column_names,
```

[↑ Back to docs](view_cppm_docs.md)

### `export`

```

export module infinity_core:view;

```

[↑ Back to docs](view_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)


## G

### `GetSQLStatement`

```

    const SelectStatement *GetSQLStatement() { return create_view_info_->select_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](view_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](view_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](view_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)

### `import`

```

import std;

```

[↑ Back to docs](view_cppm_docs.md)

### `infinity`

```

export module infinity_core:view;

```

[↑ Back to docs](view_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:view;

```

[↑ Back to docs](view_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline const std::string &schema_name() const { return create_view_info_->schema_name_; }

```

[↑ Back to docs](view_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](view_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](view_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](view_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](view_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](view_cppm_docs.md)

### `logical`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](view_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)

### `means`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](view_cppm_docs.md)

### `module`

```

export module infinity_core:view;

```

[↑ Back to docs](view_cppm_docs.md)

### `move`

```
                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types)
        : create_view_info_(std::move(create_view_info)), colu...
```

[↑ Back to docs](view_cppm_docs.md)


## N

### `namespace`

```
// A view means a logical plan
namespace infinity {

```

[↑ Back to docs](view_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline const std::string &schema_name() const { return create_view_info_->schema_name_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](view_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](view_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)

### `plan`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](view_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<CreateViewInfo> create_view_info_{};
```

[↑ Back to docs](view_cppm_docs.md)

### `public`

```
export class View {
public:
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
```

[↑ Back to docs](view_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](view_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline const std::string &schema_name() const { return create_view_info_->schema_name_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](view_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)

### `SelectStatement`

```

    const SelectStatement *GetSQLStatement() { return create_view_info_->select_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `schema_name`

```

    [[nodiscard]] inline const std::string &schema_name() const { return create_view_info_->schema_name_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `schema_name_`

```

    [[nodiscard]] inline const std::string &schema_name() const { return create_view_info_->schema_name_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `select_`

```

import select_statement;
import create_view_info;
```

[↑ Back to docs](view_cppm_docs.md)

### `select_statement`

```

import select_statement;
import create_view_info;
```

[↑ Back to docs](view_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
                  std::shared_ptr<std::vector<std::string>> column_names,
```

[↑ Back to docs](view_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](view_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](view_cppm_docs.md)

### `string`

```
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
                  std::shared_ptr<std::vector<std::string>> column_names,
        ...
```

[↑ Back to docs](view_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](view_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](view_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](view_cppm_docs.md)

### `View`

```

export class View {
public:
```

[↑ Back to docs](view_cppm_docs.md)

### `vector`

```
    explicit View(std::shared_ptr<CreateViewInfo> create_view_info,
                  std::shared_ptr<std::vector<std::string>> column_names,
        ...
```

[↑ Back to docs](view_cppm_docs.md)

### `view`

```

export module infinity_core:view;

```

[↑ Back to docs](view_cppm_docs.md)

### `view_name`

```

    [[nodiscard]] inline const std::string &view_name() const { return create_view_info_->view_name_; }

```

[↑ Back to docs](view_cppm_docs.md)

### `view_name_`

```

    [[nodiscard]] inline const std::string &view_name() const { return create_view_info_->view_name_; }

```

[↑ Back to docs](view_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](view_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](view_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](view_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](view_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](view_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
