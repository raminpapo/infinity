# Keywords Index: result_cache_getter_impl.cpp

**Source:** `src/planner/optimizer/result_cache_getter_impl.cpp`
**Total Keywords:** 167

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `ApplyToPlan`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `after`

```

        // visit children after handling current node
        visit_node(op->left_node());
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `auto`

```
            case LogicalNodeType::kMatch: {
                auto *logical_match = static_cast<LogicalMatch *>(op.get());
                base_table_re...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `BaseTableRef`

```
        std::optional<CacheOutput> cache_output;
        std::shared_ptr<BaseTableRef> base_table_ref;
        bool is_min_heap = false;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `BeginTS`

```
    }
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `base_table_ref`

```
import :cached_index_scan;
import :base_table_ref;
import :knn_expression;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `base_table_ref_`

```
                auto *logical_match = static_cast<LogicalMatch *>(op.get());
                base_table_ref = logical_match->base_table_ref_;
        ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `begin_ts`

```
    }
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `bool`

```
        std::shared_ptr<BaseTableRef> base_table_ref;
        bool is_min_heap = false;
        switch (op->operator_type()) {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `break`

```
                is_min_heap = true;
                break;
            }
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `Cache`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `CacheOutput`

```
        }
        std::optional<CacheOutput> cache_output;
        std::shared_ptr<BaseTableRef> base_table_ref;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `CachedIndexScan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_index_scan->base_table_ref_->max_commit_ts());
                CachedIndexScan cach...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `CachedKnnScan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_knn_scan->base_table_ref_->max_commit_ts());
                CachedKnnScan cached_k...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `CachedMatch`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match->base_table_ref_->max_commit_ts());
                CachedMatch cached_match(...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `CachedMatchSparseScan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match_sparse_scan->base_table_ref_->max_commit_ts());
                CachedMatchSp...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `CachedMatchTensorScan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match_tensor_scan->base_table_ref_->max_commit_ts());
                CachedMatchTe...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cache`

```

module infinity_core:result_cache_getter.impl;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cache_content_`

```
                                                                         base_table_ref,
                                                             ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cache_mgr`

```
void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr =...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cache_output`

```
        }
        std::optional<CacheOutput> cache_output;
        std::shared_ptr<BaseTableRef> base_table_ref;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cached_index_scan`

```
import :cached_match_scan;
import :cached_index_scan;
import :base_table_ref;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cached_knn_scan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_knn_scan->base_table_ref_->max_commit_ts());
                CachedKnnScan cached_k...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cached_match`

```
import :logical_index_scan;
import :cached_match;
import :cached_match_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cached_match_scan`

```
import :cached_match;
import :cached_match_scan;
import :cached_index_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cached_match_sparse_scan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match_sparse_scan->base_table_ref_->max_commit_ts());
                CachedMatchSp...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `cached_match_tensor_scan`

```
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match_tensor_scan->base_table_ref_->max_commit_ts());
                CachedMatchTe...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `case`

```
        switch (op->operator_type()) {
            case LogicalNodeType::kMatch: {
                auto *logical_match = static_cast<LogicalMatch *>(o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `child`

```

        // visit children after handling current node
        visit_node(op->left_node());
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `children`

```

        // visit children after handling current node
        visit_node(op->left_node());
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `column_map_`

```
                                                                         std::move(cache_output->cache_content_),
                                    ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `const`

```
                cache_output = cache_mgr->GetCache(cached_knn_scan);
                is_min_heap = static_cast<const KnnExpression *>(cached_knn_scan....
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `current`

```

        // visit children after handling current node
        visit_node(op->left_node());
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## D

### `default`

```
            }
            default: {
                break;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `else`

```
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
        } else {
            LOG_INFO(fmt::format("Cache found f...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## F

### `false`

```
        std::shared_ptr<BaseTableRef> base_table_ref;
        bool is_min_heap = false;
        switch (op->operator_type()) {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `fmt`

```
        if (!cache_output.has_value()) {
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
        } else {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `format`

```
        if (!cache_output.has_value()) {
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
        } else {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `found`

```
        if (!cache_output.has_value()) {
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
        } else {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `function`

```
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](std::s...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `fusion`

```
import :logical_read_cache;
import :logical_fusion;
import :logical_match_tensor_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## G

### `GetCache`

```
                CachedMatch cached_match(query_ts, logical_match);
                cache_output = cache_mgr->GetCache(cached_match);
                i...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `GetNewTxn`

```
    }
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `get`

```

module infinity_core:result_cache_getter.impl;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## H

### `handling`

```

        // visit children after handling current node
        visit_node(op->left_node());
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `has_value`

```
        }
        if (!cache_output.has_value()) {
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `IsKnnMinHeap`

```
                cache_output = cache_mgr->GetCache(cached_knn_scan);
                is_min_heap = static_cast<const KnnExpression *>(cached_knn_scan....
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `import`

```

import :result_cache_getter;
import :logical_match;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:result_cache_getter.impl;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:result_cache_getter.impl;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `is_min_heap`

```
        std::shared_ptr<BaseTableRef> base_table_ref;
        bool is_min_heap = false;
        switch (op->operator_type()) {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `KnnExpression`

```
                cache_output = cache_mgr->GetCache(cached_knn_scan);
                is_min_heap = static_cast<const KnnExpression *>(cached_knn_scan....
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `knn_expression`

```
import :base_table_ref;
import :knn_expression;
import :new_txn;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LOG_INFO`

```
        if (!cache_output.has_value()) {
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
        } else {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalFusion`

```
        if (op->operator_type() == LogicalNodeType::kFusion) {
            for (auto &fusion = static_cast<LogicalFusion &>(*op); auto &child : fusion...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalIndexScan`

```
            case LogicalNodeType::kIndexScan: {
                auto *logical_index_scan = static_cast<LogicalIndexScan *>(op.get());
                ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalKnnScan`

```
            case LogicalNodeType::kKnnScan: {
                auto *logical_knn_scan = static_cast<LogicalKnnScan *>(op.get());
                base_t...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalMatch`

```
            case LogicalNodeType::kMatch: {
                auto *logical_match = static_cast<LogicalMatch *>(op.get());
                base_table_re...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalMatchSparseScan`

```
            case LogicalNodeType::kMatchSparseScan: {
                auto *logical_match_sparse_scan = static_cast<LogicalMatchSparseScan *>(op.get()...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalMatchTensorScan`

```
            case LogicalNodeType::kMatchTensorScan: {
                auto *logical_match_tensor_scan = static_cast<LogicalMatchTensorScan *>(op.get()...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalNode`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalNodeType`

```
        switch (op->operator_type()) {
            case LogicalNodeType::kMatch: {
                auto *logical_match = static_cast<LogicalMatch *>(o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `LogicalReadCache`

```
            LOG_INFO(fmt::format("Cache found for match node {}", op->node_id()));
            auto logical_read_cache = std::make_shared<LogicalReadC...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `left_node`

```
                                                                         is_min_heap);
            logical_read_cache->set_left_node(op->left_node());...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_read_cache;
import :logical_fusion;
import :logical_match_tensor_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_knn_scan;
import :logical_index_scan;
import :cached_match;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_match_sparse_scan;
import :logical_knn_scan;
import :logical_index_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_match`

```
import :result_cache_getter;
import :logical_match;
import :result_cache_manager;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_match_sparse_scan`

```
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
import :logical_knn_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_fusion;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_node_type`

```
import :result_cache_manager;
import :logical_node_type;
import :logical_read_cache;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_plan`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `logical_read_cache`

```
import :logical_node_type;
import :logical_read_cache;
import :logical_fusion;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## M

### `make_shared`

```
            LOG_INFO(fmt::format("Cache found for match node {}", op->node_id()));
            auto logical_read_cache = std::make_shared<LogicalReadC...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `match`

```
import :result_cache_getter;
import :logical_match;
import :result_cache_manager;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `max_commit_ts`

```
                base_table_ref = logical_match->base_table_ref_;
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match->base_table_...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `min`

```
        std::shared_ptr<BaseTableRef> base_table_ref;
        bool is_min_heap = false;
        switch (op->operator_type()) {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `move`

```
                                                                         base_table_ref,
                                                             ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `new_txn`

```
import :knn_expression;
import :new_txn;
import :query_context;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `node`

```
import :result_cache_manager;
import :logical_node_type;
import :logical_read_cache;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `node_id`

```
        if (!cache_output.has_value()) {
            LOG_INFO(fmt::format("No cache found for match node {}", op->node_id()));
        } else {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `nullptr`

```
    ResultCacheManager *cache_mgr = query_context_ptr->storage()->result_cache_manager();
    if (cache_mgr == nullptr) {
        return;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `operator_type`

```
        bool is_min_heap = false;
        switch (op->operator_type()) {
            case LogicalNodeType::kMatch: {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `optional`

```
        }
        std::optional<CacheOutput> cache_output;
        std::shared_ptr<BaseTableRef> base_table_ref;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `other_children_`

```
        if (op->operator_type() == LogicalNodeType::kFusion) {
            for (auto &fusion = static_cast<LogicalFusion &>(*op); auto &child : fusion...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `query_context`

```
import :new_txn;
import :query_context;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `query_context_ptr`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `query_expression`

```
                cache_output = cache_mgr->GetCache(cached_knn_scan);
                is_min_heap = static_cast<const KnnExpression *>(cached_knn_scan....
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `query_ts`

```
                base_table_ref = logical_match->base_table_ref_;
                TxnTimeStamp query_ts = std::min(begin_ts, logical_match->base_table_...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## R

### `ResultCacheGetter`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `ResultCacheManager`

```
void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr =...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `result_cache_getter`

```

module infinity_core:result_cache_getter.impl;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `result_cache_manager`

```
import :logical_match;
import :result_cache_manager;
import :logical_node_type;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `return`

```
    if (cache_mgr == nullptr) {
        return;
    }
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `right_node`

```
            logical_read_cache->set_left_node(op->left_node());
            logical_read_cache->set_right_node(op->right_node());
            op = log...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `set_left_node`

```
                                                                         is_min_heap);
            logical_read_cache->set_left_node(op->left_node());...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `set_right_node`

```
            logical_read_cache->set_left_node(op->left_node());
            logical_read_cache->set_right_node(op->right_node());
            op = log...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `shared_ptr`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `static_cast`

```
            case LogicalNodeType::kMatch: {
                auto *logical_match = static_cast<LogicalMatch *>(op.get());
                base_table_re...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `storage`

```
void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr =...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `switch`

```
        bool is_min_heap = false;
        switch (op->operator_type()) {
            case LogicalNodeType::kMatch: {
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```
    }
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `true`

```
                cache_output = cache_mgr->GetCache(cached_match);
                is_min_heap = true;
                break;
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `visit`

```
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](std::s...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `visit_node`

```
    TxnTimeStamp begin_ts = query_context_ptr->GetNewTxn()->BeginTS();
    std::function<void(std::shared_ptr<LogicalNode> &)> visit_node = [&](std::s...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `void`

```

void ResultCacheGetter::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    ResultCacheManager *cache_mgr ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](result_cache_getter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
