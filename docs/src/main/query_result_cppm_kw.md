# Keywords Index: query_result.cppm

**Source:** `src/main/query_result.cppm`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `BaseResult`

```

export struct BaseResult {
public:
```

[↑ Back to docs](query_result_cppm_docs.md)

### `bool`

```

    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
```

[↑ Back to docs](query_result_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `char`

```
    [[nodiscard]] inline DataTable *ResultTable() const { return result_table_.get(); }
    [[nodiscard]] inline const char *ErrorMsg() const { return...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `class`

```
namespace infinity {
class DataTable;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `code`

```
    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
  ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
```

[↑ Back to docs](query_result_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_result_cppm_docs.md)


## D

### `DataTable`

```
namespace infinity {
class DataTable;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](query_result_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_result_cppm_docs.md)


## E

### `ErrorCode`

```
    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
  ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `ErrorMsg`

```
    [[nodiscard]] inline DataTable *ResultTable() const { return result_table_.get(); }
    [[nodiscard]] inline const char *ErrorMsg() const { return...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `ErrorStr`

```
    [[nodiscard]] inline const char *ErrorMsg() const { return status_.message(); }
    [[nodiscard]] inline std::string &ErrorStr() const { return *s...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
    }
```

[↑ Back to docs](query_result_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `export`

```

export module infinity_core:query_result;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](query_result_cppm_docs.md)

### `get`

```
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
    [[nodiscard]] inline DataTable *ResultTable() const { return resul...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    BaseResult() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
```

[↑ Back to docs](query_result_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](query_result_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `IsOk`

```

    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
```

[↑ Back to docs](query_result_cppm_docs.md)

### `ifdef`

```
    BaseResult() {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
```

[↑ Back to docs](query_result_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `import`

```

import :status;
import :logical_node_type;
```

[↑ Back to docs](query_result_cppm_docs.md)

### `infinity`

```

export module infinity_core:query_result;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:query_result;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
```

[↑ Back to docs](query_result_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_cppm_docs.md)

### `LogicalNodeType`

```
export struct QueryResult : public BaseResult {
    LogicalNodeType root_operator_type_{LogicalNodeType::kInvalid};
    std::string ToString() const;
```

[↑ Back to docs](query_result_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_result_cppm_docs.md)

### `logical_node_type`

```
import :status;
import :logical_node_type;

```

[↑ Back to docs](query_result_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `message`

```
    [[nodiscard]] inline DataTable *ResultTable() const { return result_table_.get(); }
    [[nodiscard]] inline const char *ErrorMsg() const { return...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `module`

```

export module infinity_core:query_result;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `move`

```

    BaseResult(BaseResult &&other) : status_(std::move(other.status_)), result_table_(std::move(other.result_table_)) {}

```

[↑ Back to docs](query_result_cppm_docs.md)

### `msg_`

```
    [[nodiscard]] inline const char *ErrorMsg() const { return status_.message(); }
    [[nodiscard]] inline std::string &ErrorStr() const { return *s...
```

[↑ Back to docs](query_result_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class DataTable;
```

[↑ Back to docs](query_result_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline bool IsOk() const { return status_.ok(); }
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
```

[↑ Back to docs](query_result_cppm_docs.md)

### `noexcept`

```

    BaseResult &operator=(BaseResult &&other) noexcept {
        status_ = std::move(other.status_);
```

[↑ Back to docs](query_result_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `operator`

```

    BaseResult &operator=(BaseResult &&other) noexcept {
        status_ = std::move(other.status_);
```

[↑ Back to docs](query_result_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `other`

```

    BaseResult(BaseResult &other) : status_(other.status_), result_table_(other.result_table_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_result_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `public`

```
export struct BaseResult {
public:
    BaseResult() {
```

[↑ Back to docs](query_result_cppm_docs.md)


## Q

### `QueryResult`

```

export struct QueryResult : public BaseResult {
    LogicalNodeType root_operator_type_{LogicalNodeType::kInvalid};
```

[↑ Back to docs](query_result_cppm_docs.md)

### `query_result`

```

export module infinity_core:query_result;

```

[↑ Back to docs](query_result_cppm_docs.md)


## R

### `ResultTable`

```
    [[nodiscard]] inline ErrorCode ErrorCode() const { return status_.code(); }
    [[nodiscard]] inline DataTable *ResultTable() const { return resul...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `result_table_`

```

    BaseResult(BaseResult &other) : status_(other.status_), result_table_(other.result_table_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_result_cppm_docs.md)

### `return`

```
        result_table_ = std::move(other.result_table_);
        return *this;
    }
```

[↑ Back to docs](query_result_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `root_operator_type_`

```
export struct QueryResult : public BaseResult {
    LogicalNodeType root_operator_type_{LogicalNodeType::kInvalid};
    std::string ToString() const;
```

[↑ Back to docs](query_result_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `Status`

```
public:
    Status status_{};
    std::shared_ptr<DataTable> result_table_{};
```

[↑ Back to docs](query_result_cppm_docs.md)

### `shared_ptr`

```
    Status status_{};
    std::shared_ptr<DataTable> result_table_{};
};
```

[↑ Back to docs](query_result_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `static`

```

    static QueryResult UnusedResult() { return {}; }
};
```

[↑ Back to docs](query_result_cppm_docs.md)

### `status`

```

import :status;
import :logical_node_type;
```

[↑ Back to docs](query_result_cppm_docs.md)

### `status_`

```

    BaseResult(BaseResult &other) : status_(other.status_), result_table_(other.result_table_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_result_cppm_docs.md)

### `std`

```

    BaseResult(BaseResult &&other) : status_(std::move(other.status_)), result_table_(std::move(other.result_table_)) {}

```

[↑ Back to docs](query_result_cppm_docs.md)

### `string`

```
    [[nodiscard]] inline const char *ErrorMsg() const { return status_.message(); }
    [[nodiscard]] inline std::string &ErrorStr() const { return *s...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `struct`

```

export struct BaseResult {
public:
```

[↑ Back to docs](query_result_cppm_docs.md)


## T

### `ToString`

```
    LogicalNodeType root_operator_type_{LogicalNodeType::kInvalid};
    std::string ToString() const;

```

[↑ Back to docs](query_result_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)

### `UnusedResult`

```

    static QueryResult UnusedResult() { return {}; }
};
```

[↑ Back to docs](query_result_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_result_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
