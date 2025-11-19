# Keywords Index: cached_scan_base_impl.cpp

**Source:** `src/planner/cached_node/cached_scan_base_impl.cpp`
**Total Keywords:** 97

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &other = static_cast<const CachedScanBase &>(other_base);
    return *schema_name_ == *other.schema_name_ && *table_name_ == *oth...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `BaseTableRef`

```
CachedScanBase::CachedScanBase(LogicalNodeType type,
                               const BaseTableRef *base_table_ref,
                              ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `base_table_ref`

```
import :cached_scan_base;
import :base_table_ref;
import :physical_scan_base;
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `base_table_ref_`

```
CachedScanBase::CachedScanBase(LogicalNodeType type, const PhysicalScanBase *physical_scan_base, TxnTimeStamp query_ts)
    : CachedNodeBase(type, phy...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `bool`

```

bool CachedScanBase::Eq(const CachedNodeBase &other_base) const {
    if (!CachedNodeBase::Eq(other_base)) {
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `CachedNodeBase`

```
                               std::shared_ptr<std::vector<std::string>> output_names)
    : CachedNodeBase(type, output_names), schema_name_(base_tab...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `CachedScanBase`

```

CachedScanBase::CachedScanBase(LogicalNodeType type,
                               const BaseTableRef *base_table_ref,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `cached_scan_base`

```

module infinity_core:cached_scan_base.impl;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `column_ids_`

```
    : CachedNodeBase(type, output_names), schema_name_(base_table_ref->db_name()), table_name_(base_table_ref->table_name()),
      column_ids_(base_t...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `const`

```
CachedScanBase::CachedScanBase(LogicalNodeType type,
                               const BaseTableRef *base_table_ref,
                              ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## D

### `db_name`

```
                               std::shared_ptr<std::vector<std::string>> output_names)
    : CachedNodeBase(type, output_names), schema_name_(base_tab...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## F

### `false`

```
    if (!CachedNodeBase::Eq(other_base)) {
        return false;
    }
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## G

### `GetOutputNames`

```
CachedScanBase::CachedScanBase(LogicalNodeType type, const PhysicalScanBase *physical_scan_base, TxnTimeStamp query_ts)
    : CachedNodeBase(type, phy...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## H

### `Hash`

```

u64 CachedScanBase::Hash() const {
    u64 h = CachedNodeBase::Hash();
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `hash`

```
    u64 h = CachedNodeBase::Hash();
    h = h ^ std::hash<std::string>{}(*schema_name_);
    h = h ^ std::hash<std::string>{}(*table_name_);
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `import`

```

import :cached_scan_base;
import :base_table_ref;
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cached_scan_base.impl;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cached_scan_base.impl;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `LogicalNodeType`

```

CachedScanBase::CachedScanBase(LogicalNodeType type,
                               const BaseTableRef *base_table_ref,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `logical_node_type`

```
import :physical_scan_base;
import :logical_node_type;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `other`

```

bool CachedScanBase::Eq(const CachedNodeBase &other_base) const {
    if (!CachedNodeBase::Eq(other_base)) {
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `other_base`

```

bool CachedScanBase::Eq(const CachedNodeBase &other_base) const {
    if (!CachedNodeBase::Eq(other_base)) {
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `output_names`

```
                               TxnTimeStamp query_ts,
                               std::shared_ptr<std::vector<std::string>> output_names)
    : Cac...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## P

### `PhysicalScanBase`

```

CachedScanBase::CachedScanBase(LogicalNodeType type, const PhysicalScanBase *physical_scan_base, TxnTimeStamp query_ts)
    : CachedNodeBase(type, ph...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `physical_scan_base`

```
import :base_table_ref;
import :physical_scan_base;
import :logical_node_type;
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## Q

### `query_ts`

```
                               const BaseTableRef *base_table_ref,
                               TxnTimeStamp query_ts,
                             ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `query_ts_`

```
    : CachedNodeBase(type, output_names), schema_name_(base_table_ref->db_name()), table_name_(base_table_ref->table_name()),
      column_ids_(base_t...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `return`

```
    h = h ^ std::hash<TxnTimeStamp>{}(query_ts_);
    return h;
}
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `schema_name_`

```
                               std::shared_ptr<std::vector<std::string>> output_names)
    : CachedNodeBase(type, output_names), schema_name_(base_tab...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `shared_ptr`

```
                               TxnTimeStamp query_ts,
                               std::shared_ptr<std::vector<std::string>> output_names)
    : Cac...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const CachedScanBase &>(other_base);
    return *schema_name_ == *other.schema_name_ && *table_name_ == *oth...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `string`

```
                               TxnTimeStamp query_ts,
                               std::shared_ptr<std::vector<std::string>> output_names)
    : Cac...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```
                               const BaseTableRef *base_table_ref,
                               TxnTimeStamp query_ts,
                             ...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `table_name`

```
                               std::shared_ptr<std::vector<std::string>> output_names)
    : CachedNodeBase(type, output_names), schema_name_(base_tab...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `table_name_`

```
                               std::shared_ptr<std::vector<std::string>> output_names)
    : CachedNodeBase(type, output_names), schema_name_(base_tab...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `type`

```
import :physical_scan_base;
import :logical_node_type;

```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `u64`

```

u64 CachedScanBase::Hash() const {
    u64 h = CachedNodeBase::Hash();
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `vector`

```
                               TxnTimeStamp query_ts,
                               std::shared_ptr<std::vector<std::string>> output_names)
    : Cac...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_scan_base_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
