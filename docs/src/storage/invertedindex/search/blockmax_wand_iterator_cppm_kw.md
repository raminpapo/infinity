# Keywords Index: blockmax_wand_iterator.cppm

**Source:** `src/storage/invertedindex/search/blockmax_wand_iterator.cppm`
**Total Keywords:** 192

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Advanced`

```
private:
    // Advanced optimization methods
    size_t FindPivotOptimized(float threshold);
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `accuracy`

```
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // Mor...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `always`

```
    // block max info
    RowID common_block_min_possible_doc_id_{}; // not always exist
    RowID common_block_last_doc_id_{};
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `ascending`

```
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::v...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `avoiding`

```
    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices fo...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `BM25Score`

```

    float BM25Score();

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `BlockMaxLeafIterator`

```
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::v...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `BlockMaxWandIterator`

```
// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `backup_iterators_`

```
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::vector<BlockMaxLeafIterator *> backup_itera...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `balance`

```
    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `better`

```
    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `block`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `blockmax_leaf_iterator`

```
import :doc_iterator;
import :blockmax_leaf_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `blockmax_wand_iterator`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `bm25`

```
    RowID common_block_last_doc_id_{};
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `bm25_score_cache_`

```
    bool bm25_score_cached_ = false;
    float bm25_score_cache_ = 0.0f;
    std::vector<std::tuple<u32, u64, float>> pivot_history_; // pivot, row_id...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `bm25_score_cached_`

```
    // bm25 score cache
    bool bm25_score_cached_ = false;
    float bm25_score_cache_ = 0.0f;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `bmw`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `bool`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Cached`

```
    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices fo...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `cache`

```

    // bm25 score cache
    bool bm25_score_cached_ = false;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `calculation`

```

    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `chasing`

```
    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices fo...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `class`

```
// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `common_block_last_doc_id_`

```
    RowID common_block_min_possible_doc_id_{}; // not always exist
    RowID common_block_last_doc_id_{};
    float common_block_max_bm25_score_{};
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `common_block_max_bm25_score_`

```
    RowID common_block_last_doc_id_{};
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `common_block_min_possible_doc_id_`

```
    // block max info
    RowID common_block_min_possible_doc_id_{}; // not always exist
    RowID common_block_last_doc_id_{};
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `consecutive`

```
    u32 iterations_since_sort_ = 0;
    u32 consecutive_skips_ = 0; // Track consecutive sort skips

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `consecutive_skips_`

```
    u32 iterations_since_sort_ = 0;
    u32 consecutive_skips_ = 0; // Track consecutive sort skips

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `const`

```

    DocIteratorType GetType() const override { return DocIteratorType::kBMWIterator; }

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `constexpr`

```
    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## D

### `DocID`

```
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::v...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `DocIterator`

```
// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kBMWIterator; }

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `debug`

```
    std::vector<std::tuple<u32, u64, float>> pivot_history_; // pivot, row_id, score
    // debug info
    u32 next_sort_cnt_ = 0;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `doc_id`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `doc_iterator`

```
import :index_defines;
import :doc_iterator;
import :blockmax_leaf_iterator;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## E

### `Enhanced`

```

    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `edu`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `engineering`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `estimated_pivot`

```
    void OptimizedPartialSort(size_t limit);
    bool TryFastPivotEstimation(float threshold, size_t &estimated_pivot);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `estimation`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `exist`

```
    // block max info
    RowID common_block_min_possible_doc_id_{}; // not always exist
    RowID common_block_last_doc_id_{};
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `explicit`

```
public:
    explicit BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## F

### `FAST_PIVOT_THRESHOLD`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `FindPivotOptimized`

```
    // Advanced optimization methods
    size_t FindPivotOptimized(float threshold);
    void UpdateScoreUpperBoundPrefixSums();
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `f32`

```

    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `false`

```
    std::vector<size_t> iterator_indices_;  // Cached indices for avoiding pointer chasing
    bool prefix_sums_valid_ = false;
    bool indices_valid...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `fast`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `float`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `frequent`

```
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // Mor...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## G

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kBMWIterator; }

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `import`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :doc_iterator;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `indices`

```
    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices fo...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `indices_valid_`

```
    bool prefix_sums_valid_ = false;
    bool indices_valid_ = false;
    u32 iterations_since_sort_ = 0;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `info`

```

    // block max info
    RowID common_block_min_possible_doc_id_{}; // not always exist
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `iterations_since_sort_`

```
    bool indices_valid_ = false;
    u32 iterations_since_sort_ = 0;
    u32 consecutive_skips_ = 0; // Track consecutive sort skips
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `iterator_indices_`

```
    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices fo...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `iterators`

```
public:
    explicit BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `keywords`

```

    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## L

### `LAZY_SORT_INTERVAL`

```
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // Mor...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `large`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `More`

```
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // Mor...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `MultiDocIterator`

```
// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `many`

```

    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `max`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `methods`

```
private:
    // Advanced optimization methods
    size_t FindPivotOptimized(float threshold);
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:blockmax_wand_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `multi_doc_iterator`

```
import :blockmax_leaf_iterator;
import :multi_doc_iterator;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "BlockMaxWandIterator"; }

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Next`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `next_it0_docid_mismatch_cnt_`

```
    u32 next_sort_cnt_ = 0;
    u32 next_it0_docid_mismatch_cnt_ = 0;
    u32 next_sum_score_low_cnt_ = 0;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `next_sort_cnt_`

```
    // debug info
    u32 next_sort_cnt_ = 0;
    u32 next_it0_docid_mismatch_cnt_ = 0;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `next_sum_score_bm_low_cnt_`

```
    u32 next_sum_score_low_cnt_ = 0;
    u32 next_sum_score_bm_low_cnt_ = 0;
    std::vector<size_t> next_sum_score_bm_low_cnt_dist_{};
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `next_sum_score_bm_low_cnt_dist_`

```
    u32 next_sum_score_bm_low_cnt_ = 0;
    std::vector<size_t> next_sum_score_bm_low_cnt_dist_{};
};
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `next_sum_score_low_cnt_`

```
    u32 next_it0_docid_mismatch_cnt_ = 0;
    u32 next_sum_score_low_cnt_ = 0;
    u32 next_sum_score_bm_low_cnt_ = 0;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `nyu`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## O

### `OptimizedPartialSort`

```
    bool ShouldSkipSort() const;
    void OptimizedPartialSort(size_t limit);
    bool TryFastPivotEstimation(float threshold, size_t &estimated_pivot...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `only`

```
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use fast estimation for very large sets
    static constexpr u32 PARTIAL_SORT_FACTOR = 3;   // ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `optimization`

```
private:
    // Advanced optimization methods
    size_t FindPivotOptimized(float threshold);
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `order`

```
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::v...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `override`

```

    ~BlockMaxWandIterator() override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## P

### `PARTIAL_SORT_FACTOR`

```
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use fast estimation for very large sets
    static constexpr u32 PARTIAL_SORT_FACTOR = 3;   // ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Prefix`

```
    size_t FindPivotOptimized(float threshold);
    void UpdateScoreUpperBoundPrefixSums();
    bool ShouldSkipSort() const;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `papers`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `pdf`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `pivot`

```
    void OptimizedPartialSort(size_t limit);
    bool TryFastPivotEstimation(float threshold, size_t &estimated_pivot);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `pivot_`

```
    std::vector<BlockMaxLeafIterator *> backup_iterators_;
    size_t pivot_;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `pivot_history_`

```
    float bm25_score_cache_ = 0.0f;
    std::vector<std::tuple<u32, u64, float>> pivot_history_; // pivot, row_id, score
    // debug info
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `pointer`

```
    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices fo...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `prefix_sums_valid_`

```
    std::vector<size_t> iterator_indices_;  // Cached indices for avoiding pointer chasing
    bool prefix_sums_valid_ = false;
    bool indices_valid...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `private`

```

private:
    // Advanced optimization methods
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `public`

```
// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
public:
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## R

### `Reduced`

```
    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Refers`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `RowID`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `return`

```

    DocIteratorType GetType() const override { return DocIteratorType::kBMWIterator; }

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `row_id`

```
    float bm25_score_cache_ = 0.0f;
    std::vector<std::tuple<u32, u64, float>> pivot_history_; // pivot, row_id, score
    // debug info
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## S

### `SORT_SKIP_THRESHOLD`

```
    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Score`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `ShouldSkipSort`

```
    void UpdateScoreUpperBoundPrefixSums();
    bool ShouldSkipSort() const;
    void OptimizedPartialSort(size_t limit);
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Sort`

```
    void UpdateScoreUpperBoundPrefixSums();
    bool ShouldSkipSort() const;
    void OptimizedPartialSort(size_t limit);
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `score`

```
    RowID common_block_last_doc_id_{};
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `score_ub_prefix_sums_`

```

    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `sets`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `size_t`

```
    // Advanced optimization methods
    size_t FindPivotOptimized(float threshold);
    void UpdateScoreUpperBoundPrefixSums();
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `skips`

```
    u32 iterations_since_sort_ = 0;
    u32 consecutive_skips_ = 0; // Track consecutive sort skips

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `sort`

```
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::v...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `sorted_iterators_`

```
    float common_block_max_bm25_score_{};
    std::vector<BlockMaxLeafIterator *> sorted_iterators_; // sort by DocID(), in ascending order
    std::v...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `sorting`

```
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // Mor...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `static`

```
    // Enhanced optimization for many keywords
    static constexpr u32 SORT_SKIP_THRESHOLD = 15;  // Reduced threshold for better balance
    static ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `std`

```
public:
    explicit BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `string`

```

    std::string Name() const override { return "BlockMaxWandIterator"; }

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `suel`

```

// Refers to https://engineering.nyu.edu/~suel/papers/bmw.pdf
export class BlockMaxWandIterator : public MultiDocIterator {
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `sums`

```

    std::vector<f32> score_ub_prefix_sums_; // Prefix sums for fast pivot calculation
    std::vector<size_t> iterator_indices_;  // Cached indices f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## T

### `Track`

```
    u32 iterations_since_sort_ = 0;
    u32 consecutive_skips_ = 0; // Track consecutive sort skips

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `TryFastPivotEstimation`

```
    void OptimizedPartialSort(size_t limit);
    bool TryFastPivotEstimation(float threshold, size_t &estimated_pivot);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `top`

```
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use fast estimation for very large sets
    static constexpr u32 PARTIAL_SORT_FACTOR = 3;   // ...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `tuple`

```
    float bm25_score_cache_ = 0.0f;
    std::vector<std::tuple<u32, u64, float>> pivot_history_; // pivot, row_id, score
    // debug info
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `UpdateScoreUpperBoundPrefixSums`

```
    size_t FindPivotOptimized(float threshold);
    void UpdateScoreUpperBoundPrefixSums();
    bool ShouldSkipSort() const;
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `Use`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `u32`

```

    u32 MatchCount() const override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `u64`

```
    float bm25_score_cache_ = 0.0f;
    std::vector<std::tuple<u32, u64, float>> pivot_history_; // pivot, row_id, score
    // debug info
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    explicit BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `vector`

```
public:
    explicit BlockMaxWandIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators);

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `very`

```
    static constexpr u32 LAZY_SORT_INTERVAL = 3;    // More frequent sorting for accuracy
    static constexpr u32 FAST_PIVOT_THRESHOLD = 50; // Use f...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `void`

```

    void UpdateScoreThreshold(float threshold) override;

```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_wand_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
