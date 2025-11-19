# Keywords Index: base_table.cppm

**Source:** `src/storage/base_table.cppm`
**Total Keywords:** 103

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `BaseTable`

```

enum class BaseTableType {
    kInvalid,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `BaseTableType`

```

enum class BaseTableType {
    kInvalid,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `base`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `base_table`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `Collection`

```
    kTable,
    kCollection,
};
```

[↑ Back to docs](base_table_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `case`

```
    switch (type) {
        case BaseTableType::kTable: {
            return "Table";
```

[↑ Back to docs](base_table_cppm_docs.md)

### `class`

```

enum class BaseTableType {
    kInvalid,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `const`

```

    BaseTable(const BaseTable &other_table) = delete;
    BaseTable(BaseTable &&other) = delete;
```

[↑ Back to docs](base_table_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_table_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("BaseTable");
#endif
```

[↑ Back to docs](base_table_cppm_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Invalid base table type");
```

[↑ Back to docs](base_table_cppm_docs.md)

### `delete`

```

    BaseTable(const BaseTable &other_table) = delete;
    BaseTable(BaseTable &&other) = delete;
```

[↑ Back to docs](base_table_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_table_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("BaseTable");
#endif
    }
```

[↑ Back to docs](base_table_cppm_docs.md)

### `enum`

```

enum class BaseTableType {
    kInvalid,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `explicit`

```
public:
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(sch...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `export`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseTable");
#endif
```

[↑ Back to docs](base_table_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        : schema_name_(std::move(schema_name)), table_name_(std::move(table_name)) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCoun...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseTable");
#endif
```

[↑ Back to docs](base_table_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `Invalid`

```
enum class BaseTableType {
    kInvalid,
    kTable,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `ifdef`

```
        : schema_name_(std::move(schema_name)), table_name_(std::move(table_name)) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCoun...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `import`

```

import :infinity_exception;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `infinity`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `inline`

```

inline std::string ToString(BaseTableType type) {
    switch (type) {
```

[↑ Back to docs](base_table_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](base_table_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `module`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `move`

```
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(schema_name...
```

[↑ Back to docs](base_table_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_table_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline const std::shared_ptr<std::string> &schema_name() const { return schema_name_; }

```

[↑ Back to docs](base_table_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `other`

```

    BaseTable(const BaseTable &other_table) = delete;
    BaseTable(BaseTable &&other) = delete;
```

[↑ Back to docs](base_table_cppm_docs.md)

### `other_table`

```

    BaseTable(const BaseTable &other_table) = delete;
    BaseTable(BaseTable &&other) = delete;
```

[↑ Back to docs](base_table_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `public`

```
export class BaseTable {
public:
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
```

[↑ Back to docs](base_table_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `return`

```
        case BaseTableType::kTable: {
            return "Table";
        }
```

[↑ Back to docs](base_table_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `schema_name`

```
public:
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(sch...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `schema_name_`

```
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(schema_name...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(sch...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `std`

```

inline std::string ToString(BaseTableType type) {
    switch (type) {
```

[↑ Back to docs](base_table_cppm_docs.md)

### `string`

```

inline std::string ToString(BaseTableType type) {
    switch (type) {
```

[↑ Back to docs](base_table_cppm_docs.md)

### `switch`

```
inline std::string ToString(BaseTableType type) {
    switch (type) {
        case BaseTableType::kTable: {
```

[↑ Back to docs](base_table_cppm_docs.md)


## T

### `Table`

```

enum class BaseTableType {
    kInvalid,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `ToString`

```

inline std::string ToString(BaseTableType type) {
    switch (type) {
```

[↑ Back to docs](base_table_cppm_docs.md)

### `table`

```

export module infinity_core:base_table;

```

[↑ Back to docs](base_table_cppm_docs.md)

### `table_name`

```
public:
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(sch...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `table_name_`

```
    explicit BaseTable(std::shared_ptr<std::string> schema_name, std::shared_ptr<std::string> table_name)
        : schema_name_(std::move(schema_name...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `type`

```

inline std::string ToString(BaseTableType type) {
    switch (type) {
```

[↑ Back to docs](base_table_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Invalid base table type");
        }
```

[↑ Back to docs](base_table_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_cppm_docs.md)

### `virtual`

```

    virtual ~BaseTable() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](base_table_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_table_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
