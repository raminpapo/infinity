# Keywords Index: cached_index_scan_impl.cpp

**Source:** `src/planner/cached_node/cached_index_scan_impl.cpp`
**Total Keywords:** 91

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &other = static_cast<const CachedIndexScan &>(other_base);
    return filter_expression_->Eq(*other.filter_expression_);
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator_...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `bool`

```

bool CachedIndexScan::Eq(const CachedNodeBase &other_base) const {
    if (!CachedScanBase::Eq(other_base)) {
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `CachedIndexScan`

```

CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `CachedNodeBase`

```

bool CachedIndexScan::Eq(const CachedNodeBase &other_base) const {
    if (!CachedScanBase::Eq(other_base)) {
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `CachedScanBase`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator_...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `cached_index_scan`

```

module infinity_core:cached_index_scan.impl;

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `const`

```

CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## F

### `FilterExpression`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const PhysicalIndexScan *physical_index_scan)
    : CachedScanBase(LogicalNodeType::kIndexScan...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `false`

```
    if (!CachedScanBase::Eq(other_base)) {
        return false;
    }
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `filter_expression_`

```
    : CachedScanBase(logical_index_scan->operator_type(), logical_index_scan->base_table_ref_.get(), query_ts, logical_index_scan->GetOutputNames()),
...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## G

### `GetOutputNames`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator_...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `get`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator_...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## H

### `Hash`

```

u64 CachedIndexScan::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `import`

```

import :cached_index_scan;
import :logical_index_scan;
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `index_filter_`

```
    : CachedScanBase(logical_index_scan->operator_type(), logical_index_scan->base_table_ref_.get(), query_ts, logical_index_scan->GetOutputNames()),
...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cached_index_scan.impl;

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cached_index_scan.impl;

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `LogicalIndexScan`

```

CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `LogicalNodeType`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const PhysicalIndexScan *physical_index_scan)
    : CachedScanBase(LogicalNodeType::kIndexScan...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `logical_index_scan`

```
import :cached_index_scan;
import :logical_index_scan;
import :physical_index_scan;
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `logical_node_type`

```
import :physical_index_scan;
import :logical_node_type;

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `operator_type`

```
CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator_...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `other`

```

bool CachedIndexScan::Eq(const CachedNodeBase &other_base) const {
    if (!CachedScanBase::Eq(other_base)) {
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `other_base`

```

bool CachedIndexScan::Eq(const CachedNodeBase &other_base) const {
    if (!CachedScanBase::Eq(other_base)) {
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## P

### `PhysicalIndexScan`

```

CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const PhysicalIndexScan *physical_index_scan)
    : CachedScanBase(LogicalNodeType::kIndexSca...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `physical_index_scan`

```
import :logical_index_scan;
import :physical_index_scan;
import :logical_node_type;
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## Q

### `query_ts`

```

CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `return`

```
    h ^= filter_expression_->Hash();
    return h;
}
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const CachedIndexScan &>(other_base);
    return filter_expression_->Eq(*other.filter_expression_);
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```

CachedIndexScan::CachedIndexScan(TxnTimeStamp query_ts, const LogicalIndexScan *logical_index_scan)
    : CachedScanBase(logical_index_scan->operator...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `type`

```
import :physical_index_scan;
import :logical_node_type;

```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `u64`

```

u64 CachedIndexScan::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_index_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
