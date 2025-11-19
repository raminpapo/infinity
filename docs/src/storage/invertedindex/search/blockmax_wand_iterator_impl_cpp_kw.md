# Keywords Index: blockmax_wand_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/blockmax_wand_iterator_impl.cpp`
**Total Keywords:** 367

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Aggressively`

```

// Aggressively optimized pivot estimation with safety guarantees
bool BlockMaxWandIterator::TryFastPivotEstimation(float threshold, size_t &estimate...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Avoid`

```
    while (left < right) {
        size_t mid = left + ((right - left) >> 1); // Avoid overflow
        if (score_ub_prefix_sums_[mid + 1] > threshold...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `access`

```

    // Pre-populate iterator indices for cache-friendly access
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `accumulation`

```

    // Vectorized accumulation for better performance
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `adaptive`

```

    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `adaptive_interval`

```
    // Skip more aggressively if we've had many consecutive skips without issues
    u32 adaptive_interval = LAZY_SORT_INTERVAL;
    if (consecutive_s...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `after`

```
            iterations_since_sort_ = 0;
            prefix_sums_valid_ = false; // Invalidate prefix sums after sorting
        } else {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `aggressively`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `algorithm`

```
        } else {
            // Critical: BMW algorithm requires sorted order for correctness
            if (!should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `all`

```

    // Resize only if necessary to avoid memory allocations
    if (score_ub_prefix_sums_.size() != num_iterators + 1) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `allocations`

```

    // Resize only if necessary to avoid memory allocations
    if (score_ub_prefix_sums_.size() != num_iterators + 1) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `always`

```

    // For small keyword sets, always sort for optimal performance
    if (num_iterators <= SORT_SKIP_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `auto`

```
        for (size_t i = 0; i < num_history; i++) {
            auto &p = pivot_history_[i];
            u32 pivot = std::get<0>(p);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `avoid`

```

    // Resize only if necessary to avoid memory allocations
    if (score_ub_prefix_sums_.size() != num_iterators + 1) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BM25Score`

```
        }
        bm25_score_upper_bound_ += tdi->BM25ScoreUpperBound();
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
        }
        bm25_score_upper_bound_ += tdi->BM25ScoreUpperBound();
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BMW`

```
        if (tdi == nullptr) {
            UnrecoverableError("BMW only supports BlockMaxLeafIterator");
        }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Binary`

```

    // Binary search for pivot using prefix sums - more cache-friendly
    size_t left = 0, right = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BlockLastDocID`

```
                              sorted_iterators_.begin() + pivot + 1,
                              [](const auto &a, const auto &b) { return a->BlockL...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BlockMaxBM25Score`

```
            if (ok) [[likely]] {
                sum_score_bm += sorted_iterators_[i]->BlockMaxBM25Score();
            } else {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BlockMaxLeafIterator`

```
    for (size_t i = 0; i < num_iterators; i++) {
        BlockMaxLeafIterator *tdi = dynamic_cast<BlockMaxLeafIterator *>(children_[i].get());
       ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `BlockMaxWandIterator`

```

BlockMaxWandIterator::~BlockMaxWandIterator() {
    if (SHOULD_LOG_TRACE()) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `backup_iterators_`

```
    next_sum_score_bm_low_cnt_dist_.resize(100, 0);
    backup_iterators_.reserve(sorted_iterators_.size());

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `backward`

```

            // Linear search backward to find exact pivot
            for (size_t j = prev_i; j < i && j < num_iterators; ++j) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `base_threshold`

```
        threshold_ = threshold;
        const float base_threshold = threshold - BM25ScoreUpperBound();
        size_t num_iterators = sorted_iterator...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `batch`

```

        // remove exhausted lists - optimized for batch removal
        size_t write_pos = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `before`

```
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by ca...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `begin`

```
    if (limit >= num_iterators) {
        std::sort(sorted_iterators_.begin(), sorted_iterators_.end(), [](const auto &a, const auto &b) { return a->D...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `better`

```

    // Vectorized accumulation for better performance
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `block_last_doc_id_0`

```
            float sum_score_bm_0 = sum_score_bm - sorted_iterators_[0]->BlockMaxBM25Score();
            RowID block_last_doc_id_0 = sorted_iterators_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `block_max`

```
                              [](const auto &a, const auto &b) { return a->BlockLastDocID() < b->BlockLastDocID(); });
            // sum_score_bm_0 i...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `blockmax`

```

module infinity_core:blockmax_wand_iterator.impl;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `blockmax_leaf_iterator`

```
import :index_defines;
import :blockmax_leaf_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `blockmax_wand_iterator`

```

module infinity_core:blockmax_wand_iterator.impl;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `bm25_score_cache_`

```
                    doc_id_ = d;
                    bm25_score_cache_ = sum_score;
                    bm25_score_cached_ = true;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `bm25_score_cached_`

```
    assert(doc_id != INVALID_ROWID);
    bm25_score_cached_ = false;
    size_t num_iterators = sorted_iterators_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
    : MultiDocIterator(std::move(iterators)), pivot_(sorted_iterators_.size()) {
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `bool`

```

bool BlockMaxWandIterator::ShouldSkipSort() const {
    const size_t num_iterators = sorted_iterators_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `bounds`

```

    // Safety check - ensure we don't return an out-of-bounds pivot
    return std::min(left, num_iterators);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `break`

```
        if (sum + max_remaining_score <= threshold) {
            break;
        }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Choose`

```
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by ca...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Critical`

```
        } else {
            // Critical: BMW algorithm requires sorted order for correctness
            if (!should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `cache`

```

    // Pre-populate iterator indices for cache-friendly access
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `calculation`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `calling`

```
        assert(doc_id_ < doc_id);
        // Move all pointers from lists[0] to lists[p] by calling Next(list, d + 1)
        for (size_t i = 0; i <= ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `changes`

```
        }
        // Invalidate prefix sums when threshold changes significantly
        prefix_sums_valid_ = false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `check`

```

    // Safety check for empty iterator list
    if (num_iterators == 0) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `children`

```
    estimate_iterate_cost_ = {};
    size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `children_`

```
    estimate_iterate_cost_ = {};
    size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `cnt_next_shallow`

```
            RowID block_last_doc_id_0 = sorted_iterators_[0]->BlockLastDocID();
            size_t cnt_next_shallow = 0;
            while (block_last...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `consecutive`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `consecutive_skips_`

```
    u32 adaptive_interval = LAZY_SORT_INTERVAL;
    if (consecutive_skips_ > 10) {
        adaptive_interval = std::min(adaptive_interval + 2, 8u);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `const`

```
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
    const size_t num_iterators = sorted_iterators_.size();

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `constexpr`

```
    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
    float sum = 0.0f;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `continue`

```
            indices_valid_ = false;
            continue;
        }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `correct`

```
        } else {
            // Critical: BMW algorithm requires sorted order for correctness
            if (!should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `correctness`

```
        } else {
            // Critical: BMW algorithm requires sorted order for correctness
            if (!should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `count`

```
        float max_remaining_score = 0.0f;
        size_t remaining_count = num_iterators - i - 1;
        size_t sample_size = std::min(remaining_coun...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `counter`

```
            next_sort_cnt_++;
            consecutive_skips_ = 0; // Reset consecutive skip counter

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `critical`

```
                // We must ensure sorted order for correct pivot calculation
                // Use a more efficient sort for this critical path
     ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `current_doc_id`

```
    u32 count = 0;
    if (const auto current_doc_id = DocID(); current_doc_id != INVALID_ROWID) {
        for (u32 i = 0; i < sorted_iterators_.size(...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
    if (limit >= num_iterators) {
        std::sort(sorted_iterators_.begin(), sorted_iterators_.end(), [](const auto &a, const auto &b) { return a->D...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `DocIterator`

```

BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Double`

```
        if (TryFastPivotEstimation(threshold, estimated_pivot)) {
            // Double-check the estimated pivot for safety
            if (estimated...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool BlockMaxWandIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `doc_id_`

```
    size_t num_iterators = sorted_iterators_.size();
    if (doc_id_ == INVALID_ROWID) {
        // Initialize children once.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `don`

```

    // Safety check - ensure we don't return an out-of-bounds pivot
    return std::min(left, num_iterators);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `dynamic_cast`

```
    for (size_t i = 0; i < num_iterators; i++) {
        BlockMaxLeafIterator *tdi = dynamic_cast<BlockMaxLeafIterator *>(children_[i].get());
       ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## E

### `Enhanced`

```
    while (1) {
        // Enhanced sorting strategy for many keywords
        bool should_sort = !ShouldSkipSort();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Ensure`

```

    // Ensure prefix sums are valid
    if (!prefix_sums_valid_) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `EvaluatePartial`

```
            if (sorted_iterators_[0]->DocID() == d) {
                // EvaluatePartial(d , p);
                float sum_score = 0.0f;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Exhaused`

```
                std::ostringstream oss;
                sorted_iterators_[i]->PrintTree(oss, "Exhaused: ", true);
                LOG_TRACE(oss.str())...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Exhausted`

```
                    std::ostringstream oss;
                    sorted_iterators_[i]->PrintTree(oss, "Exhausted: ", true);
                    LOG_TRA...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `early`

```

    // Level 2: Strided sampling with early termination
    const size_t stride = std::max<size_t>(1, std::min(num_iterators / 20, (num_iterators - T...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `efficient`

```
                // We must ensure sorted order for correct pivot calculation
                // Use a more efficient sort for this critical path
     ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `else`

```
            right = mid;
        } else {
            left = mid + 1;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `emplace_back`

```
                    bm25_score_cached_ = true;
                    pivot_history_.emplace_back(pivot_, doc_id_.ToUint64(), sum_score);
               ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `empty`

```

    // Safety check for empty iterator list
    if (num_iterators == 0) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `end`

```

    // Pre-populate iterator indices for cache-friendly access
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `ensure`

```

    // Safety check - ensure we don't return an out-of-bounds pivot
    return std::min(left, num_iterators);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `erase`

```
        if (write_pos < num_iterators) {
            sorted_iterators_.erase(sorted_iterators_.begin() + write_pos, sorted_iterators_.end());
        ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
    size_t num_iterators = children_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `estimated`

```
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
        size_t estimated_pivot;
        if (TryFastPivotEstimation(threshold, estimated_pivot)) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `estimated_limit`

```
                    // For very large sets, sort only what we likely need
                    size_t estimated_limit = std::min(num_iterators, num_ite...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `estimated_pivot`

```
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
        size_t estimated_pivot;
        if (TryFastPivotEstimation(threshold, estimated_pivot)) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `estimation`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `even`

```

            // Use optimized pivot calculation even for smaller sets
            if (prefix_sums_valid_ || num_iterators > 30) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `exact`

```

            // Linear search backward to find exact pivot
            for (size_t j = prev_i; j < i && j < num_iterators; ++j) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `exhausted`

```

        // remove exhausted lists - optimized for batch removal
        size_t write_pos = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `exhausted_idx`

```
        bool found_exhausted_it = false;
        size_t exhausted_idx = 0;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## F

### `FAST_PIVOT_THRESHOLD`

```
    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
        size_t estimated_pivot;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `FindPivotOptimized`

```
// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `For`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `false`

```
    if (num_iterators <= SORT_SKIP_THRESHOLD) {
        return false;
    }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `fast`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `find`

```

            // Linear search backward to find exact pivot
            for (size_t j = prev_i; j < i && j < num_iterators; ++j) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `first`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `float`

```
            u64 row_id = std::get<1>(p);
            float score = std::get<2>(p);
            // oss << " (" << pivot << ", " << row_id << ", " << sc...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `fmt`

```
            // oss << " (" << pivot << ", " << row_id << ", " << score << ")";
            msg += fmt::format(" ({}, {}, {:6f})", pivot, row_id, score...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `format`

```
            // oss << " (" << pivot << ", " << row_id << ", " << score << ")";
            msg += fmt::format(" ({}, {}, {:6f})", pivot, row_id, score...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `found_exhausted_it`

```
        float sum_score_bm = 0.0f;
        bool found_exhausted_it = false;
        size_t exhausted_idx = 0;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `friendly`

```

    // Pre-populate iterator indices for cache-friendly access
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `from`

```
        assert(doc_id_ < doc_id);
        // Move all pointers from lists[0] to lists[p] by calling Next(list, d + 1)
        for (size_t i = 0; i <= ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `full`

```
            } else {
                // For smaller keyword sets, use full sort
                std::sort(sorted_iterators_.begin(), sorted_iterators_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## G

### `GetEstimateIterateCost`

```
        bm25_score_upper_bound_ += tdi->BM25ScoreUpperBound();
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
        sorted_iterato...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `GetNewCandidate`

```
            next_sum_score_bm_low_cnt_++;
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including li...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `get`

```
            auto &p = pivot_history_[i];
            u32 pivot = std::get<0>(p);
            u64 row_id = std::get<1>(p);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `guarantees`

```

// Aggressively optimized pivot estimation with safety guarantees
bool BlockMaxWandIterator::TryFastPivotEstimation(float threshold, size_t &estimate...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## H

### `Highly`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `had`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `here`

```

    UnrecoverableError("Should not reach here!");
    return false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `high`

```

    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `hot`

```

    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## I

### `IDF`

```
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by ca...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `INVALID_ROWID`

```
bool BlockMaxWandIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
    bm25_score_cached_ = false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Initialize`

```

    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Invalidate`

```
        }
        // Invalidate prefix sums when threshold changes significantly
        prefix_sums_valid_ = false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `idx`

```
            for (size_t s = 0; s < sample_size; ++s) {
                size_t idx = i + 1 + (s * remaining_count / sample_size);
                if (i...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `import`

```

import :blockmax_wand_iterator;
import :index_defines;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `improved`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `including`

```
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by ca...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :blockmax_wand_iterator;
import :index_defines;
import :blockmax_leaf_iterator;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `indices`

```
    score_ub_prefix_sums_.reserve(num_iterators + 1);
    iterator_indices_.reserve(num_iterators);

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `indices_valid_`

```
    }
    indices_valid_ = true;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:blockmax_wand_iterator.impl;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:blockmax_wand_iterator.impl;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `int`

```
import third_party;
import internal_types;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `intelligent`

```
            if (num_iterators > SORT_SKIP_THRESHOLD) {
                // For large keyword sets, use intelligent partial sort
                size_t ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `internal_types`

```
import third_party;
import internal_types;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `issues`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `iterations_since_sort_`

```

    return iterations_since_sort_ < adaptive_interval;
}
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `iterator`

```

module infinity_core:blockmax_wand_iterator.impl;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `iterator_indices_`

```
    score_ub_prefix_sums_.reserve(num_iterators + 1);
    iterator_indices_.reserve(num_iterators);

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `iterators`

```

BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `keyword`

```

    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `keywords`

```

    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## L

### `LAZY_SORT_INTERVAL`

```
    // Skip more aggressively if we've had many consecutive skips without issues
    u32 adaptive_interval = LAZY_SORT_INTERVAL;
    if (consecutive_s...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `LOG_TRACE`

```
BlockMaxWandIterator::~BlockMaxWandIterator() {
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Level`

```

    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Linear`

```

            // Linear search backward to find exact pivot
            for (size_t j = prev_i; j < i && j < num_iterators; ++j) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `large`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `largest`

```
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by ca...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `lazy`

```

    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `left`

```
    // Binary search for pivot using prefix sums - more cache-friendly
    size_t left = 0, right = num_iterators;
    while (left < right) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `likely`

```
        }
        if (bm25_score_upper_bound_ <= threshold_) [[unlikely]] {
            doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `list`

```

    // Safety check for empty iterator list
    if (num_iterators == 0) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `lists`

```
        assert(doc_id_ < doc_id);
        // Move all pointers from lists[0] to lists[p] by calling Next(list, d + 1)
        for (size_t i = 0; i <= ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `logger`

```
import :multi_doc_iterator;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 BlockMaxWandIterator::MatchCount() const {
    u32 count = 0;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Move`

```
        assert(doc_id_ < doc_id);
        // Move all pointers from lists[0] to lists[p] by calling Next(list, d + 1)
        for (size_t i = 0; i <= ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```
BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `many`

```

    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `max`

```

module infinity_core:blockmax_wand_iterator.impl;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `max_remaining_score`

```

        float max_remaining_score = 0.0f;
        size_t remaining_count = num_iterators - i - 1;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `max_score`

```
        if (sample_size > 0) {
            float max_score = 0.0f;
            for (size_t s = 0; s < sample_size; ++s) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `memory`

```

    // Resize only if necessary to avoid memory allocations
    if (score_ub_prefix_sums_.size() != num_iterators + 1) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `mid`

```
    while (left < right) {
        size_t mid = left + ((right - left) >> 1); // Avoid overflow
        if (score_ub_prefix_sums_[mid + 1] > threshold...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `min`

```
    // Safety check - ensure we don't return an out-of-bounds pivot
    return std::min(left, num_iterators);
}
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `more`

```

    // Binary search for pivot using prefix sums - more cache-friendly
    size_t left = 0, right = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `most`

```
            } else {
                // Linear search for very small sets (most cache-friendly)
                pivot = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `move`

```
BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `msg`

```
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :blockmax_leaf_iterator;
import :multi_doc_iterator;
import :logger;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `multiple`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `must`

```
            if (!should_sort) {
                // We must ensure sorted order for correct pivot calculation
                // Use a more efficient s...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool BlockMaxWandIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `NextShallow`

```

        // NextShallow iterators 0..pivot to d, sum the blockmax score, and purge exhausted lists
        float sum_score_bm = 0.0f;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `necessary`

```

    // Resize only if necessary to avoid memory allocations
    if (score_ub_prefix_sums_.size() != num_iterators + 1) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `need`

```

// Optimized partial sort that only sorts what we need
void BlockMaxWandIterator::OptimizedPartialSort(size_t limit) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `new_threshold`

```
            auto &it = sorted_iterators_[i];
            float new_threshold = base_threshold + it->BM25ScoreUpperBound();
            it->UpdateScore...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `next_it0_docid_mismatch_cnt_`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `next_sort_cnt_`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `next_sum_score_bm_low_cnt_`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `next_sum_score_bm_low_cnt_dist_`

```
    }
    next_sum_score_bm_low_cnt_dist_.resize(100, 0);
    backup_iterators_.reserve(sorted_iterators_.size());
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `next_sum_score_low_cnt_`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `nnext_sort_cnt_`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `nullptr`

```
        BlockMaxLeafIterator *tdi = dynamic_cast<BlockMaxLeafIterator *>(children_[i].get());
        if (tdi == nullptr) {
            UnrecoverableE...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `num_history`

```
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
        for (size_t i = 0; i < n...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `num_iterators`

```
    estimate_iterate_cost_ = {};
    size_t num_iterators = children_.size();
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## O

### `Optimized`

```
// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `OptimizedPartialSort`

```
// Optimized partial sort that only sorts what we need
void BlockMaxWandIterator::OptimizedPartialSort(size_t limit) {
    const size_t num_iterators ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `once`

```
    if (doc_id_ == INVALID_ROWID) {
        // Initialize children once.
        for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `one`

```
            // d′ = GetNewCandidate();
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by ca...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `only`

```
        if (tdi == nullptr) {
            UnrecoverableError("BMW only supports BlockMaxLeafIterator");
        }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `optimal`

```

    // For small keyword sets, always sort for optimal performance
    if (num_iterators <= SORT_SKIP_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `optimization`

```

    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `optimized`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `order`

```
        } else {
            // Critical: BMW algorithm requires sorted order for correctness
            if (!should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `oss`

```
            float score = std::get<2>(p);
            // oss << " (" << pivot << ", " << row_id << ", " << score << ")";
            msg += fmt::forma...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `ostringstream`

```
            if (SHOULD_LOG_TRACE()) {
                std::ostringstream oss;
                sorted_iterators_[i]->PrintTree(oss, "Exhaused: ", true)...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `out`

```

    // Safety check - ensure we don't return an out-of-bounds pivot
    return std::min(left, num_iterators);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `overflow`

```
    while (left < right) {
        size_t mid = left + ((right - left) >> 1); // Avoid overflow
        if (score_ub_prefix_sums_[mid + 1] > threshold...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## P

### `PARTIAL_SORT_FACTOR`

```
                // For large keyword sets, use intelligent partial sort
                size_t sort_limit = num_iterators / PARTIAL_SORT_FACTOR + 5;
 ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Pre`

```

    // Pre-populate iterator indices for cache-friendly access
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `PrintTree`

```
                std::ostringstream oss;
                sorted_iterators_[i]->PrintTree(oss, "Exhaused: ", true);
                LOG_TRACE(oss.str())...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `partial`

```

// Optimized partial sort that only sorts what we need
void BlockMaxWandIterator::OptimizedPartialSort(size_t limit) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `partial_sort`

```
    } else {
        std::partial_sort(sorted_iterators_.begin(), sorted_iterators_.begin() + limit, sorted_iterators_.end(), [](const auto &a, const ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `path`

```

    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `performance`

```

    // Vectorized accumulation for better performance
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `pivot`

```
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `pivot_`

```
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `pivot_history`

```
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `pivot_history_`

```
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
        for (size_t i = 0; i < n...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `pointers`

```
        assert(doc_id_ < doc_id);
        // Move all pointers from lists[0] to lists[p] by calling Next(list, d + 1)
        for (size_t i = 0; i <= ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `populate`

```

    // Pre-populate iterator indices for cache-friendly access
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `prefix`

```
    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
    iterator_indices_.reserve(num_it...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `prefix_sums_valid_`

```
    // Ensure prefix sums are valid
    if (!prefix_sums_valid_) {
        UpdateScoreUpperBoundPrefixSums();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `prev_i`

```
    float prev_sum = sum;
    size_t prev_i = TOP_K;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `prev_sum`

```
    const size_t stride = std::max<size_t>(1, std::min(num_iterators / 20, (num_iterators - TOP_K) / 10));
    float prev_sum = sum;
    size_t prev_i...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `purge`

```

        // NextShallow iterators 0..pivot to d, sum the blockmax score, and purge exhausted lists
        float sum_score_bm = 0.0f;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `push_back`

```
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
        sorted_iterators_.push_back(tdi);
    }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## R

### `Remove`

```
        if (found_exhausted_it) [[unlikely]] {
            // Remove exhausted iterator and update bounds
            bm25_score_upper_bound_ -= sorte...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Reset`

```
            next_sort_cnt_++;
            consecutive_skips_ = 0; // Reset consecutive skip counter

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Resize`

```

    // Resize only if necessary to avoid memory allocations
    if (score_ub_prefix_sums_.size() != num_iterators + 1) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `RowID`

```

bool BlockMaxWandIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `reach`

```

    UnrecoverableError("Should not reach here!");
    return false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `remaining_count`

```
        float max_remaining_score = 0.0f;
        size_t remaining_count = num_iterators - i - 1;
        size_t sample_size = std::min(remaining_coun...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `removal`

```

        // remove exhausted lists - optimized for batch removal
        size_t write_pos = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `remove`

```

        // remove exhausted lists - optimized for batch removal
        size_t write_pos = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `removed`

```
            num_iterators = sorted_iterators_.size();
            prefix_sums_valid_ = false; // Invalidate prefix sums when iterators are removed
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `requires`

```
        } else {
            // Critical: BMW algorithm requires sorted order for correctness
            if (!should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `resize`

```
    }
    next_sum_score_bm_low_cnt_dist_.resize(100, 0);
    backup_iterators_.reserve(sorted_iterators_.size());
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `return`

```
    if (num_iterators == 0) {
        return 0;
    }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `row_id`

```
            u32 pivot = std::get<0>(p);
            u64 row_id = std::get<1>(p);
            float score = std::get<2>(p);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## S

### `SHOULD_LOG_TRACE`

```
BlockMaxWandIterator::~BlockMaxWandIterator() {
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `SORT_SKIP_THRESHOLD`

```
    // For small keyword sets, always sort for optimal performance
    if (num_iterators <= SORT_SKIP_THRESHOLD) {
        return false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Safety`

```

    // Safety check for empty iterator list
    if (num_iterators == 0) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Should`

```

bool BlockMaxWandIterator::ShouldSkipSort() const {
    const size_t num_iterators = sorted_iterators_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `ShouldSkipSort`

```

bool BlockMaxWandIterator::ShouldSkipSort() const {
    const size_t num_iterators = sorted_iterators_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Skip`

```

bool BlockMaxWandIterator::ShouldSkipSort() const {
    const size_t num_iterators = sorted_iterators_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Strided`

```

    // Level 2: Strided sampling with early termination
    const size_t stride = std::max<size_t>(1, std::min(num_iterators / 20, (num_iterators - T...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `safety`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sample_size`

```
        size_t remaining_count = num_iterators - i - 1;
        size_t sample_size = std::min(remaining_count, size_t(10));

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sampling`

```

    // Level 2: Strided sampling with early termination
    const size_t stride = std::max<size_t>(1, std::min(num_iterators / 20, (num_iterators - T...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `score`

```
            u64 row_id = std::get<1>(p);
            float score = std::get<2>(p);
            // oss << " (" << pivot << ", " << row_id << ", " << sc...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `score_ub_prefix_sums_`

```
    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
    iterator_indices_.reserve(num_it...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `search`

```

    // Binary search for pivot using prefix sums - more cache-friendly
    size_t left = 0, right = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sets`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `shallowed_did`

```
                up_to = sorted_iterators_[pivot + 1]->DocID();
            RowID shallowed_did = INVALID_ROWID;
            std::partial_sort(sorted_i...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `should_sort`

```
        // Enhanced sorting strategy for many keywords
        bool should_sort = !ShouldSkipSort();
        if (should_sort) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `significantly`

```
        }
        // Invalidate prefix sums when threshold changes significantly
        prefix_sums_valid_ = false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `size`

```
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
        for (size_t i = 0; i < n...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `size_t`

```
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
        for (size_t i = 0; i < n...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `skip`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `skips`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `small`

```

    // For small keyword sets, always sort for optimal performance
    if (num_iterators <= SORT_SKIP_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `smaller`

```
            } else {
                // For smaller keyword sets, use full sort
                std::sort(sorted_iterators_.begin(), sorted_iterators_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sort`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sort_limit`

```
                // For large keyword sets, use intelligent partial sort
                size_t sort_limit = num_iterators / PARTIAL_SORT_FACTOR + 5;
 ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sorted`

```
BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sorted_iterators_`

```
BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot_...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sorting`

```

    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sorts`

```

// Optimized partial sort that only sorts what we need
void BlockMaxWandIterator::OptimizedPartialSort(size_t limit) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `std`

```
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `strategies`

```

// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `strategy`

```

    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `stride`

```
    // Level 2: Strided sampling with early termination
    const size_t stride = std::max<size_t>(1, std::min(num_iterators / 20, (num_iterators - TO...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `string`

```
    if (SHOULD_LOG_TRACE()) {
        std::string msg = "BlockMaxWandIterator pivot_history: ";
        size_t num_history = pivot_history_.size();
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `structures`

```

    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sum`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sum_score`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sum_score_bm`

```
        }
        msg += fmt::format("\nnext_sort_cnt_ {}, next_it0_docid_mismatch_cnt_ {}, next_sum_score_low_cnt_ {}, next_sum_score_bm_low_cnt_ {}"...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sum_score_bm_0`

```
                              [](const auto &a, const auto &b) { return a->BlockLastDocID() < b->BlockLastDocID(); });
            // sum_score_bm_0 i...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sum_score_ub`

```
                pivot = num_iterators;
                float sum_score_ub = 0.0f;
                for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `sums`

```
    // Initialize optimization structures for many keywords
    score_ub_prefix_sums_.reserve(num_iterators + 1);
    iterator_indices_.reserve(num_it...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `supports`

```
        if (tdi == nullptr) {
            UnrecoverableError("BMW only supports BlockMaxLeafIterator");
        }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## T

### `TOP_K`

```
    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
    float sum = 0.0f;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `ToUint64`

```
                    bm25_score_cached_ = true;
                    pivot_history_.emplace_back(pivot_, doc_id_.ToUint64(), sum_score);
               ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Top`

```

    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `TryFastPivotEstimation`

```
        size_t estimated_pivot;
        if (TryFastPivotEstimation(threshold, estimated_pivot)) {
            // Double-check the estimated pivot for ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `tdi`

```
    for (size_t i = 0; i < num_iterators; i++) {
        BlockMaxLeafIterator *tdi = dynamic_cast<BlockMaxLeafIterator *>(children_[i].get());
       ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `termination`

```

    // Level 2: Strided sampling with early termination
    const size_t stride = std::max<size_t>(1, std::min(num_iterators / 20, (num_iterators - T...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `terms`

```

    // Level 1: Top 5 high-score terms check (hot path)
    constexpr size_t TOP_K = 5;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `that`

```

// Optimized partial sort that only sorts what we need
void BlockMaxWandIterator::OptimizedPartialSort(size_t limit) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `third_party`

```

import third_party;
import internal_types;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `threshold`

```
// Highly optimized pivot calculation with multiple strategies and improved safety
size_t BlockMaxWandIterator::FindPivotOptimized(float threshold) {
...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `threshold_`

```
void BlockMaxWandIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold > threshold_) {
        threshold_ = threshold;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `true`

```
    }
    indices_valid_ = true;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `try`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (tdi == nullptr) {
            UnrecoverableError("BMW only supports BlockMaxLeafIterator");
        }
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `UpdateScoreThreshold`

```

void BlockMaxWandIterator::UpdateScoreThreshold(const float threshold) {
    if (threshold > threshold_) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `UpdateScoreUpperBoundPrefixSums`

```

    UpdateScoreUpperBoundPrefixSums();
}
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Use`

```
                // We must ensure sorted order for correct pivot calculation
                // Use a more efficient sort for this critical path
     ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `u32`

```
            auto &p = pivot_history_[i];
            u32 pivot = std::get<0>(p);
            u64 row_id = std::get<1>(p);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `u64`

```
            u32 pivot = std::get<0>(p);
            u64 row_id = std::get<1>(p);
            float score = std::get<2>(p);
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `unlikely`

```
        }
        if (bm25_score_upper_bound_ <= threshold_) [[unlikely]] {
            doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `up_to`

```
            // Choose one list from the lists before and including lists[p] with the largest IDF, move it by calling Next(list, d′)
            RowID ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `update`

```
        if (found_exhausted_it) [[unlikely]] {
            // Remove exhausted iterator and update bounds
            bm25_score_upper_bound_ -= sorte...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `using`

```

    // Binary search for pivot using prefix sums - more cache-friendly
    size_t left = 0, right = num_iterators;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## V

### `Vectorized`

```

    // Vectorized accumulation for better performance
    for (size_t i = 0; i < num_iterators; i++) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `valid`

```
    }
    indices_valid_ = true;

```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `vector`

```

BlockMaxWandIterator::BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators)
    : MultiDocIterator(std::move(iterators)), pivot...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `very`

```

    // For very large sets, try fast estimation first
    if (num_iterators > FAST_PIVOT_THRESHOLD) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `void`

```
    while (left < right) {
        size_t mid = left + ((right - left) >> 1); // Avoid overflow
        if (score_ub_prefix_sums_[mid + 1] > threshold...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `what`

```

// Optimized partial sort that only sorts what we need
void BlockMaxWandIterator::OptimizedPartialSort(size_t limit) {
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `when`

```
        }
        // Invalidate prefix sums when threshold changes significantly
        prefix_sums_valid_ = false;
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `while`

```
    size_t left = 0, right = num_iterators;
    while (left < right) {
        size_t mid = left + ((right - left) >> 1); // Avoid overflow
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `without`

```
    // For large keyword sets, use adaptive lazy sorting strategy
    // Skip more aggressively if we've had many consecutive skips without issues
   ...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `write_pos`

```
        // remove exhausted lists - optimized for batch removal
        size_t write_pos = num_iterators;
        for (int i = int(num_iterators) - 1;...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
