# Keywords Index: cached_match_scan_impl.cpp

**Source:** `src/planner/cached_node/cached_match_scan_impl.cpp`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &other = static_cast<const CachedMatchScanBase &>(other_base);
    if (!CachedScanBase::Eq(other)) {
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `base_table_ref`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sca...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sca...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `bool`

```

bool CachedMatchScanBase::Eq(const CachedNodeBase &other_base) const {
    if (type() != other_base.type()) {
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `CachedKnnScan`

```

CachedKnnScan::CachedKnnScan(TxnTimeStamp query_ts, const LogicalKnnScan *logical_knn_scan) : CachedMatchScanBase(query_ts, logical_knn_scan) {}

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `CachedMatchScanBase`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `CachedMatchSparseScan`

```

CachedMatchSparseScan::CachedMatchSparseScan(TxnTimeStamp query_ts, const LogicalMatchSparseScan *logical_sparse_scan)
    : CachedMatchScanBase(quer...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `CachedMatchTensorScan`

```

CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan)
    : CachedMatchScanBase(quer...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `CachedNodeBase`

```

bool CachedMatchScanBase::Eq(const CachedNodeBase &other_base) const {
    if (type() != other_base.type()) {
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `CachedScanBase`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sca...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `cached_match_scan`

```

module infinity_core:cached_match_scan.impl;

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `common_query_filter`

```
    : CachedScanBase(LogicalNodeType::kKnnScan, physical_knn_scan, query_ts), query_expression_(physical_knn_scan->knn_expression_),
      filter_expr...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `common_query_filter_`

```
    : CachedScanBase(LogicalNodeType::kKnnScan, physical_knn_scan, query_ts), query_expression_(physical_knn_scan->knn_expression_),
      filter_expr...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `const`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## D

### `dimension_`

```
    auto &expr = physical_knn_scan->knn_expression_;
    expr->query_embedding_.Own(expr->embedding_data_type_, expr->dimension_);
}
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `embedding_data_type_`

```
    auto &expr = physical_knn_scan->knn_expression_;
    expr->query_embedding_.Own(expr->embedding_data_type_, expr->dimension_);
}
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## F

### `false`

```
    if (type() != other_base.type()) {
        return false;
    }
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `filter_expression`

```
    : CachedScanBase(logical_match_scan->operator_type(), logical_match_scan->base_table_ref_.get(), query_ts, logical_match_scan->GetOutputNames()),
...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `filter_expression_`

```
    : CachedScanBase(logical_match_scan->operator_type(), logical_match_scan->base_table_ref_.get(), query_ts, logical_match_scan->GetOutputNames()),
...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## G

### `GetOutputNames`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sca...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `GetTopN`

```
CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const PhysicalMatchTensorScan *physical_tensor_scan)
    : CachedMatchScanBase(que...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `get`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sca...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## H

### `Hash`

```

u64 CachedMatchScanBase::Hash() const {
    u64 h = CachedScanBase::Hash();
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `hash`

```
    h ^= CachedMatchScanBase::Hash();
    h ^= std::hash<u32>()(topn_);
    return h;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `import`

```

import :cached_match_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `index_options`

```
CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan)
    : CachedMatchScanBase(query...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `index_options_`

```
CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan)
    : CachedMatchScanBase(query...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cached_match_scan.impl;

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cached_match_scan.impl;

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `knn_expression_`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalKnnScan *physical_knn_scan)
    : CachedScanBase(LogicalNodeType::kKnnSc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `LogicalKnnScan`

```

CachedKnnScan::CachedKnnScan(TxnTimeStamp query_ts, const LogicalKnnScan *logical_knn_scan) : CachedMatchScanBase(query_ts, logical_knn_scan) {}

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `LogicalMatchSparseScan`

```

CachedMatchSparseScan::CachedMatchSparseScan(TxnTimeStamp query_ts, const LogicalMatchSparseScan *logical_sparse_scan)
    : CachedMatchScanBase(quer...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `LogicalMatchTensorScan`

```

CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan)
    : CachedMatchScanBase(quer...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `LogicalNodeType`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalKnnScan *physical_knn_scan)
    : CachedScanBase(LogicalNodeType::kKnnSc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :physical_merge_match_tensor;
import :logical_knn_scan;

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_match_scan`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_match_sparse_scan`

```
import :cached_match_scan;
import :logical_match_sparse_scan;
import :logical_match_tensor_scan;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_match_sparse_scan;
import :logical_match_tensor_scan;
import :logical_node_type;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_match_tensor_scan;
import :logical_node_type;
import :physical_scan_base;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_sparse_scan`

```

CachedMatchSparseScan::CachedMatchSparseScan(TxnTimeStamp query_ts, const LogicalMatchSparseScan *logical_sparse_scan)
    : CachedMatchScanBase(quer...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `logical_tensor_scan`

```

CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan)
    : CachedMatchScanBase(quer...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## M

### `match_sparse_expr`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchSparseScan *physical_sparse_scan)
    : CachedScanBase(LogicalNodeT...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `match_tensor_expr`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchTensorScan *physical_tensor_scan)
    : CachedScanBase(LogicalNodeT...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## O

### `Own`

```
    auto &expr = physical_knn_scan->knn_expression_;
    expr->query_embedding_.Own(expr->embedding_data_type_, expr->dimension_);
}
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `operator_type`

```
CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sca...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `original_filter_`

```
    : CachedScanBase(LogicalNodeType::kKnnScan, physical_knn_scan, query_ts), query_expression_(physical_knn_scan->knn_expression_),
      filter_expr...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `other`

```

bool CachedMatchScanBase::Eq(const CachedNodeBase &other_base) const {
    if (type() != other_base.type()) {
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `other_base`

```

bool CachedMatchScanBase::Eq(const CachedNodeBase &other_base) const {
    if (type() != other_base.type()) {
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `other_tensor`

```
    }
    const auto &other_tensor = static_cast<const CachedMatchTensorScan &>(other);
    return topn_ == other_tensor.topn_ && *index_options_ == *...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## P

### `PhysicalKnnScan`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalKnnScan *physical_knn_scan)
    : CachedScanBase(LogicalNodeType::kKnnS...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `PhysicalMatchSparseScan`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchSparseScan *physical_sparse_scan)
    : CachedScanBase(LogicalNode...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `PhysicalMatchTensorScan`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchTensorScan *physical_tensor_scan)
    : CachedScanBase(LogicalNode...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `PhysicalMergeKnn`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMergeKnn *physical_merge_knn)
    : CachedScanBase(LogicalNodeType::kKn...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `PhysicalMergeMatchSparse`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMergeMatchSparse *physical_merge_match_sparse)
    : CachedScanBase(Log...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `PhysicalMergeMatchTensor`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMergeMatchTensor *physical_merge_match_tensor)
    : CachedScanBase(Log...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_knn_scan`

```
import :physical_scan_base;
import :physical_knn_scan;
import :physical_match_sparse_scan;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_match_sparse_scan`

```
import :physical_knn_scan;
import :physical_match_sparse_scan;
import :physical_match_tensor_scan;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```
import :physical_match_sparse_scan;
import :physical_match_tensor_scan;
import :physical_merge_knn;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_merge_knn`

```
import :physical_match_tensor_scan;
import :physical_merge_knn;
import :physical_merge_match_sparse;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_merge_match_sparse`

```
import :physical_merge_knn;
import :physical_merge_match_sparse;
import :physical_merge_match_tensor;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_merge_match_tensor`

```
import :physical_merge_match_sparse;
import :physical_merge_match_tensor;
import :logical_knn_scan;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_scan_base`

```
import :logical_node_type;
import :physical_scan_base;
import :physical_knn_scan;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_sparse_scan`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchSparseScan *physical_sparse_scan)
    : CachedScanBase(LogicalNode...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `physical_tensor_scan`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchTensorScan *physical_tensor_scan)
    : CachedScanBase(LogicalNode...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## Q

### `query_embedding_`

```
    auto &expr = physical_knn_scan->knn_expression_;
    expr->query_embedding_.Own(expr->embedding_data_type_, expr->dimension_);
}
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `query_expression_`

```
    : CachedScanBase(logical_match_scan->operator_type(), logical_match_scan->base_table_ref_.get(), query_ts, logical_match_scan->GetOutputNames()),
...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `query_ts`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `return`

```
    }
    return h;
}
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `static_cast`

```
    }
    const auto &other = static_cast<const CachedMatchScanBase &>(other_base);
    if (!CachedScanBase::Eq(other)) {
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `std`

```
    h ^= CachedMatchScanBase::Hash();
    h ^= std::hash<u32>()(topn_);
    return h;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```

CachedMatchScanBase::CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan)
    : CachedScanBase(logical_match_sc...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `topn_`

```
CachedMatchTensorScan::CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan)
    : CachedMatchScanBase(query...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `type`

```
import :logical_match_tensor_scan;
import :logical_node_type;
import :physical_scan_base;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `u32`

```
    h ^= CachedMatchScanBase::Hash();
    h ^= std::hash<u32>()(topn_);
    return h;
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `u64`

```

u64 CachedMatchScanBase::Hash() const {
    u64 h = CachedScanBase::Hash();
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
