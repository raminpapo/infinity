# Keywords Index: cached_scan_base.cppm

**Source:** `src/planner/cached_node/cached_scan_base.cppm`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `BaseTableRef`

```

class BaseTableRef;
class PhysicalScanBase;
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `base_table_ref`

```
    CachedScanBase(LogicalNodeType type,
                   const BaseTableRef *base_table_ref,
                   TxnTimeStamp query_ts,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `bool`

```

    bool Eq(const CachedNodeBase &other) const override;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `CachedNodeBase`

```

export class CachedScanBase : public CachedNodeBase {
public:
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `CachedScanBase`

```

export class CachedScanBase : public CachedNodeBase {
public:
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `ColumnID`

```
    std::shared_ptr<std::string> table_name_{};
    std::vector<ColumnID> column_ids_{};
    TxnTimeStamp query_ts_{};
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `cached_node_base`

```

import :cached_node_base;
import :logical_node_type;
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `cached_scan_base`

```

export module infinity_core:cached_scan_base;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `class`

```

class BaseTableRef;
class PhysicalScanBase;
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `column_ids_`

```
    std::shared_ptr<std::string> table_name_{};
    std::vector<ColumnID> column_ids_{};
    TxnTimeStamp query_ts_{};
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `const`

```
    CachedScanBase(LogicalNodeType type,
                   const BaseTableRef *base_table_ref,
                   TxnTimeStamp query_ts,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `export`

```

export module infinity_core:cached_scan_base;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const override;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `import`

```

import :cached_node_base;
import :logical_node_type;
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `infinity`

```

export module infinity_core:cached_scan_base;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:cached_scan_base;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `LogicalNodeType`

```
public:
    CachedScanBase(LogicalNodeType type,
                   const BaseTableRef *base_table_ref,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `logical_node_type`

```
import :cached_node_base;
import :logical_node_type;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `module`

```

export module infinity_core:cached_scan_base;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `other`

```

    bool Eq(const CachedNodeBase &other) const override;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `output_names`

```
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::string>> output_names);

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `override`

```

    u64 Hash() const override;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## P

### `PhysicalScanBase`

```
class BaseTableRef;
class PhysicalScanBase;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `physical_scan_base`

```

    CachedScanBase(LogicalNodeType type, const PhysicalScanBase *physical_scan_base, TxnTimeStamp query_ts);

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `protected`

```

protected:
    std::shared_ptr<std::string> schema_name_{};
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `public`

```

export class CachedScanBase : public CachedNodeBase {
public:
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## Q

### `query_ts`

```
                   const BaseTableRef *base_table_ref,
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::s...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `query_ts_`

```
    std::vector<ColumnID> column_ids_{};
    TxnTimeStamp query_ts_{};
};
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `return`

```

    const std::string &schema_name() const { return *schema_name_; }
    const std::string &table_name() const { return *table_name_; }
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `schema_name`

```

    const std::string &schema_name() const { return *schema_name_; }
    const std::string &table_name() const { return *table_name_; }
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `schema_name_`

```

    const std::string &schema_name() const { return *schema_name_; }
    const std::string &table_name() const { return *table_name_; }
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `shared_ptr`

```
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::string>> output_names);

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `std`

```
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::string>> output_names);

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `string`

```
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::string>> output_names);

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## T

### `TxnTimeStamp`

```
                   const BaseTableRef *base_table_ref,
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::s...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `table_name`

```
    const std::string &schema_name() const { return *schema_name_; }
    const std::string &table_name() const { return *table_name_; }

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `table_name_`

```
    const std::string &schema_name() const { return *schema_name_; }
    const std::string &table_name() const { return *table_name_; }

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `type`

```
import :cached_node_base;
import :logical_node_type;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `u64`

```

    u64 Hash() const override;

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `vector`

```
                   TxnTimeStamp query_ts,
                   std::shared_ptr<std::vector<std::string>> output_names);

```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
