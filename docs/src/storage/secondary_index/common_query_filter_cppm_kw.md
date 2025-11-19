# Keywords Index: common_query_filter.cppm

**Source:** `src/storage/secondary_index/common_query_filter.cppm`
**Total Keywords:** 195

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `AlwaysTrue`

```
    // result will not be populated if always_true_ be true
    bool AlwaysTrue() const { return always_true_; }

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `always_true_`

```

    // result will not be populated if always_true_ be true
    std::atomic_flag finish_build_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `ascending`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `atomic_flag`

```
    // result will not be populated if always_true_ be true
    std::atomic_flag finish_build_;
    std::mutex result_mutex_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `atomic_uint32_t`

```
    u32 begin_task_num_ = 0;
    std::atomic_uint32_t end_task_num_ = 0;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `available`

```
    // 1. try to finish building the filter
    // 2. return true if the filter is available for query
    // if other threads are building the filter...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `BaseExpression`

```
class BaseTableRef;
class BaseExpression;
class QueryContext;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `BaseTableRef`

```
class FastRoughFilterEvaluator;
class BaseTableRef;
class BaseExpression;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `Bitmask`

```
    std::mutex result_mutex_;
    std::map<SegmentID, Bitmask> filter_result_;
    size_t filter_result_count_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `BufferManager`

```
class QueryContext;
class BufferManager;
class NewTxn;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `BuildFilter`

```
            }
            NewBuildFilter(task_id);
            if (++end_task_num_ == total_task_num_) {
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `base_table_ref`

```
    std::shared_ptr<BaseExpression> original_filter_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
    // input filter
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `base_table_ref_`

```
    std::shared_ptr<BaseExpression> original_filter_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
    // input filter
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `begin_task_num_`

```
    std::mutex task_mutex_;
    u32 begin_task_num_ = 0;
    std::atomic_uint32_t end_task_num_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `bloom`

```
    // input filter
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `bool`

```
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_ev...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `break`

```
                if (begin_task_num_ == total_task_num_) {
                    break;
                }
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `building`

```

    // 1. try to finish building the filter
    // 2. return true if the filter is available for query
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `Check`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `CommonQueryFilter`

```

export struct CommonQueryFilter {
    NewTxn *new_txn_ptr_ = nullptr;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `can`

```
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filt...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `case`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `class`

```
namespace infinity {
class FastRoughFilterEvaluator;
class BaseTableRef;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `common_query_filter`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `const`

```
    // result will not be populated if always_true_ be true
    bool AlwaysTrue() const { return always_true_; }

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `current_roaring_iterator_`

```
    const Bitmask *doc_id_bitmask_ = nullptr;
    std::unique_ptr<RoaringForwardIterator> current_roaring_iterator_;
    bool always_true_ = false;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `current_segment_id_`

```
    // for PassFilter
    SegmentID current_segment_id_ = INVALID_SEGMENT_ID;
    const Bitmask *doc_id_bitmask_ = nullptr;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## D

### `datablocks`

```

    // 2. filter for datablocks
    std::shared_ptr<BaseExpression> leftover_filter_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `default_values`

```
import :roaring_bitmap;
import :default_values;
import :filter_expression_push_down;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `doc`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `doc_id`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `doc_id_bitmask_`

```
    SegmentID current_segment_id_ = INVALID_SEGMENT_ID;
    const Bitmask *doc_id_bitmask_ = nullptr;
    std::unique_ptr<RoaringForwardIterator> curr...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## E

### `EqualOrLarger`

```
private:
    RowID EqualOrLarger(RowID doc_id);

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `early`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `end_task_num_`

```
    u32 begin_task_num_ = 0;
    std::atomic_uint32_t end_task_num_ = 0;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `evaluated`

```
    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterat...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `export`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## F

### `FastRoughFilterEvaluator`

```
namespace infinity {
class FastRoughFilterEvaluator;
class BaseTableRef;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `false`

```
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_ev...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `fast_rough_filter_evaluator_`

```
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_evaluator_;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `filter`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `filter_expression_push_down`

```
import :default_values;
import :filter_expression_push_down;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `filter_result_`

```
    std::mutex result_mutex_;
    std::map<SegmentID, Bitmask> filter_result_;
    size_t filter_result_count_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `filter_result_count_`

```
    std::map<SegmentID, Bitmask> filter_result_;
    size_t filter_result_count_ = 0;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `finish`

```
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_ev...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `finish_build_`

```
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_ev...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `finish_build_fast_rough_filter_`

```
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_ev...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `finish_build_index_filter_`

```
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filter_ = false;
    std::shared_ptr<BaseExpression> index_filter...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `forward`

```
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filt...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `fulltext`

```
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filt...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## G

### `given`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## I

### `INVALID_SEGMENT_ID`

```
    // for PassFilter
    SegmentID current_segment_id_ = INVALID_SEGMENT_ID;
    const Bitmask *doc_id_bitmask_ = nullptr;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `IndexFilterEvaluator`

```
    std::shared_ptr<BaseExpression> index_filter_;
    std::unique_ptr<IndexFilterEvaluator> index_filter_evaluator_;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `import`

```

import :roaring_bitmap;
import :default_values;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `including`

```

    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `index`

```

    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `index_filter_`

```
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filter_ = false;
    std::shared_ptr<BaseExpression> index_filter...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `index_filter_evaluator_`

```
    std::shared_ptr<BaseExpression> index_filter_;
    std::unique_ptr<IndexFilterEvaluator> index_filter_evaluator_;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `infinity`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `info`

```

    // task info
    std::vector<SegmentID> tasks_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `input`

```
    std::shared_ptr<BaseTableRef> base_table_ref_;
    // input filter
    // 1. minmax and bloom filter
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `iterate`

```
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filt...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `left`

```
    // 2. filter for datablocks
    std::shared_ptr<BaseExpression> leftover_filter_;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `leftover_filter_`

```
    // 2. filter for datablocks
    std::shared_ptr<BaseExpression> leftover_filter_;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `lock`

```

    // 2. filter for datablocks
    std::shared_ptr<BaseExpression> leftover_filter_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## M

### `map`

```

import :roaring_bitmap;
import :default_values;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `memory_order_acquire`

```
    bool TryFinishBuild() {
        if (finish_build_.test(std::memory_order_acquire)) {
            return true;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `memory_order_release`

```
            if (++end_task_num_ == total_task_num_) {
                finish_build_.test_and_set(std::memory_order_release);
                break;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `minmax`

```
    // input filter
    // 1. minmax and bloom filter
    bool finish_build_fast_rough_filter_ = false;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `module`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `more`

```
        }
        // no more begin_task_num_ left
        // but it is possible that other threads are still building the filter
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `mutex`

```
    std::atomic_flag finish_build_;
    std::mutex result_mutex_;
    std::map<SegmentID, Bitmask> filter_result_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## N

### `NewBuildFilter`

```
            }
            NewBuildFilter(task_id);
            if (++end_task_num_ == total_task_num_) {
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `NewTxn`

```
class BufferManager;
class NewTxn;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `namespace`

```

namespace infinity {
class FastRoughFilterEvaluator;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `new_txn`

```
export struct CommonQueryFilter {
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `new_txn_ptr_`

```
export struct CommonQueryFilter {
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `next`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `nullptr`

```
export struct CommonQueryFilter {
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `once`

```
    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterat...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `one`

```
    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterat...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `operator`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `order`

```
    bool TryFinishBuild() {
        if (finish_build_.test(std::memory_order_acquire)) {
            return true;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `original_filter`

```
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `original_filter_`

```
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `other`

```
    // 2. return true if the filter is available for query
    // if other threads are building the filter, the filter is not available for query
    ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## P

### `PassFilter`

```
    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `pass`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `perform`

```
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterate)
    bool finish_build_index_filt...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `physical`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `populated`

```

    // result will not be populated if always_true_ be true
    std::atomic_flag finish_build_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `possible`

```
        // no more begin_task_num_ left
        // but it is possible that other threads are still building the filter
        return finish_build_.te...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `private`

```

private:
    RowID EqualOrLarger(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `public`

```

public:
    CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## Q

### `QueryContext`

```
class BaseExpression;
class QueryContext;
class BufferManager;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `query`

```

export module infinity_core:common_query_filter;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `query_context`

```
    void TryApplyFastRoughFilterOptimizer();
    void TryApplyIndexFilterOptimizer(QueryContext *query_context);

```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## R

### `Requires`

```

    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `RoaringForwardIterator`

```
    const Bitmask *doc_id_bitmask_ = nullptr;
    std::unique_ptr<RoaringForwardIterator> current_roaring_iterator_;
    bool always_true_ = false;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `RowID`

```
    // Check if given doc pass filter. Requires doc_id be in ascending order.
    bool PassFilter(RowID doc_id);

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `result`

```

    // result will not be populated if always_true_ be true
    std::atomic_flag finish_build_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `result_mutex_`

```
    std::atomic_flag finish_build_;
    std::mutex result_mutex_;
    std::map<SegmentID, Bitmask> filter_result_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `return`

```
    // 1. try to finish building the filter
    // 2. return true if the filter is available for query
    // if other threads are building the filter...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `roaring_bitmap`

```

import :roaring_bitmap;
import :default_values;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `SegmentID`

```
    std::mutex result_mutex_;
    std::map<SegmentID, Bitmask> filter_result_;
    size_t filter_result_count_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `scheduling`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `scoped_lock`

```
            {
                std::scoped_lock lock(task_mutex_);
                if (begin_task_num_ == total_task_num_) {
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `secondary`

```
    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterat...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `segment`

```
    // 3. index filter, including:
    // 3.1. secondary index (evaluated once for one segment)
    // 3.2. fulltext index (can perform forward iterat...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `shared_ptr`

```
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `should`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `size_t`

```
    std::map<SegmentID, Bitmask> filter_result_;
    size_t filter_result_count_ = 0;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `std`

```
    NewTxn *new_txn_ptr_ = nullptr;
    std::shared_ptr<BaseExpression> original_filter_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `still`

```
        // no more begin_task_num_ left
        // but it is possible that other threads are still building the filter
        return finish_build_.te...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `struct`

```

export struct CommonQueryFilter {
    NewTxn *new_txn_ptr_ = nullptr;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## T

### `TryApplyFastRoughFilterOptimizer`

```

    void TryApplyFastRoughFilterOptimizer();
    void TryApplyIndexFilterOptimizer(QueryContext *query_context);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `TryApplyIndexFilterOptimizer`

```
    void TryApplyFastRoughFilterOptimizer();
    void TryApplyIndexFilterOptimizer(QueryContext *query_context);

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `TryFinishBuild`

```
    // in this case, physical operator should return early and wait for next scheduling
    bool TryFinishBuild() {
        if (finish_build_.test(std...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `task`

```

    // task info
    std::vector<SegmentID> tasks_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `task_id`

```
        while (true) {
            u32 task_id = -1;
            {
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `task_mutex_`

```
    u32 total_task_num_ = 0;
    std::mutex task_mutex_;
    u32 begin_task_num_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `tasks_`

```
    // task info
    std::vector<SegmentID> tasks_;
    u32 total_task_num_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `test`

```
    bool TryFinishBuild() {
        if (finish_build_.test(std::memory_order_acquire)) {
            return true;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `test_and_set`

```
            if (++end_task_num_ == total_task_num_) {
                finish_build_.test_and_set(std::memory_order_release);
                break;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `that`

```
        // no more begin_task_num_ left
        // but it is possible that other threads are still building the filter
        return finish_build_.te...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `threads`

```
    // 2. return true if the filter is available for query
    // if other threads are building the filter, the filter is not available for query
    ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `total_task_num_`

```
    std::vector<SegmentID> tasks_;
    u32 total_task_num_ = 0;
    std::mutex task_mutex_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `true`

```

    // result will not be populated if always_true_ be true
    std::atomic_flag finish_build_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `try`

```

    // 1. try to finish building the filter
    // 2. return true if the filter is available for query
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `u32`

```
    std::vector<SegmentID> tasks_;
    u32 total_task_num_ = 0;
    std::mutex task_mutex_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `unique_ptr`

```
    bool finish_build_fast_rough_filter_ = false;
    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_evaluator_;

```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `vector`

```
    // task info
    std::vector<SegmentID> tasks_;
    u32 total_task_num_ = 0;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `void`

```

    void TryApplyFastRoughFilterOptimizer();
    void TryApplyIndexFilterOptimizer(QueryContext *query_context);
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `wait`

```
    // if other threads are building the filter, the filter is not available for query
    // in this case, physical operator should return early and ...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `while`

```
        }
        while (true) {
            u32 task_id = -1;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `will`

```

    // result will not be populated if always_true_ be true
    std::atomic_flag finish_build_;
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_query_filter_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
