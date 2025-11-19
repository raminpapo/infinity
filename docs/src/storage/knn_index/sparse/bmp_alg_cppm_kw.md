# Keywords Index: bmp_alg.cppm

**Source:** `src/storage/knn_index/sparse/bmp_alg.cppm`
**Total Keywords:** 347

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `AddBlock`

```
        const auto &tail_terms = tail_fwd->GetTailTerms();
        this->bm_ivt_.AddBlock(block_id, tail_terms, mem_usage);
        mem_usage_.fetch_a...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `AddDoc`

```

    void AddDoc(const SparseVecRef<DataType, IdxType> &doc, BMPDocID doc_id, bool lck = true) {
        std::unique_lock<std::shared_mutex> lock;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `AddDocs`

```

    size_t AddDocs(DataIteratorConcept<SparseVecRef<DataType, IdxType>, BMPDocID> auto iter) {
        size_t cnt = 0;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `AddResult`

```
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
                result_handler.AddResult(0 /*query_id*/, score, doc_id);
         ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Append`

```
        }
        file_handle.Append(buffer.get(), sizeof(size) + size);
        file_handle.Sync();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `add`

```

        auto add_result = [&](DataType score, BMPDocID doc_id) {
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `add_result`

```

        auto add_result = [&](DataType score, BMPDocID doc_id) {
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `alpha_`

```
            DataType min_score = result_handler.GetDistance0(0 /*query_id*/);
            if (result_handler.GetSize(0) == u32(topk) && ub_score * opt...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `atomic`

```
private:
    std::atomic<size_t> mem_usage_ = 0;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `auto`

```
            DataType query_score = query_ref.data_[i];
            const auto &posting = bm_ivt_.GetPostings(query_term);
            threshold = std:...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMP`

```

// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPAlg`

```
export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
public:
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPAlgBase`

```
export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
public:
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPBlockID`

```

        std::vector<std::pair<DataType, BMPBlockID>> block_scores;
        for (size_t block_id = 0; block_id < block_num; ++block_id) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPBlockOffset`

```
    static void
    Calculate(size_t block_size, const BMPBlockOffset *block_offsets, const DataType *scores, std::vector<DataType> &res, DataType que...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPCompressType`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPDocID`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPIvt`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPOptimizeOptions`

```

    void Optimize(const BMPOptimizeOptions &options) {
        std::unique_lock lock(mtx_);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BMPOwnMem`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BPReordering`

```

            BPReordering<IdxType, BMPDocID> bp(term_num);
            // add bp parameter here
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Block`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BlockData`

```

    static void Calculate2(std::vector<DataType> &upper_bounds, DataType query_score, const BlockData<DataType, CompressType, OwnMem> &block_data) {
...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BlockFwd`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BlockTerms`

```
            BMPDocID off = block_id * block_size;
            const auto &block_terms = block_fwd_.GetBlockTerms(block_id);
            std::vector<Da...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `BmpSearchOptions`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `begin`

```
            std::vector<size_t> query_term_idxes(query.nnz_);
            std::iota(query_term_idxes.begin(), query_term_idxes.end(), 0);
            ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `beta_`

```
        SparseVecEle<DataType, IdxType> keeped_query;
        if (options.beta_ < 1.0) {
            i32 terms_to_keep = std::ceil(query.nnz_ * option...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `between`

```

        // DEBUG: Validate consistency between block structure and doc_ids
        size_t expected_doc_count = block_fwd.block_num() * block_fwd.bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_data`

```

    static void Calculate2(std::vector<DataType> &upper_bounds, DataType query_score, const BlockData<DataType, CompressType, OwnMem> &block_data) {
...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_fwd`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_fwd_`

```
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_ids)
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_id`

```
        std::vector<std::pair<DataType, BMPBlockID>> block_scores;
        for (size_t block_id = 0; block_id < block_num; ++block_id) {
            i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_ids`

```
            size_t block_num = block_data.block_num();
            const BMPBlockID *block_ids = block_data.block_ids();
            const DataType *m...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_num`

```
        DataType threshold = 0.0;
        size_t block_num = block_fwd_.block_num();
        std::vector<DataType> upper_bounds(block_num, 0.0);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_off`

```
            std::vector<DataType> scores = GetScores(block_terms, query_ref);
            for (size_t block_off = 0; block_off < scores.size(); ++bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_offset`

```
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offsets, scores] = iter...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_offsets`

```
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offsets, scores] = iter...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_scores`

```

        std::vector<std::pair<DataType, BMPBlockID>> block_scores;
        for (size_t block_id = 0; block_id < block_num; ++block_id) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_scores_num`

```

        size_t block_scores_num = block_scores.size();
        for (size_t i = 0; i < block_scores_num; ++i) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_size`

```
        : bm_ivt_(std::move(bm_ivt)), block_fwd_(std::move(block_fwd)), doc_ids_(std::move(doc_ids)) {}
    BMPAlgBase(size_t term_num, size_t block_s...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `block_terms`

```
            BMPDocID off = block_id * block_size;
            const auto &block_terms = block_fwd_.GetBlockTerms(block_id);
            std::vector<Da...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bm_ivt`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bm_ivt_`

```
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_ids)
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bmp_alg`

```

export module infinity_core:bmp_alg;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bmp_fwd`

```
import :bmp_ivt;
import :bmp_fwd;
import :bp_reordering;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bmp_ivt`

```
import :knn_result_handler;
import :bmp_ivt;
import :bmp_fwd;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bmp_util`

```
import :local_file_handle;
import :bmp_util;
import :hnsw_common;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bool`

```
    constexpr static size_t kAlign = 8;
    constexpr static bool kOwnMem = true;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bp_reorder_`

```

        while (options.bp_reorder_) {
            size_t block_size = this->block_fwd_.block_size();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `bp_reordering`

```
import :bmp_fwd;
import :bp_reordering;
import :infinity_exception;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `break`

```
            if (result_handler.GetSize(0) == u32(topk) && ub_score * options.alpha_ < min_score) {
                break;
            }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `buffer`

```
        auto size = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(size) + size);
        char *p = buffer.get();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `CPUs`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Calculate`

```
            threshold = std::max(threshold, query_score * posting.kth(topk));
            Calculate2(upper_bounds, query_score, posting.data());
     ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Calculate2`

```
            threshold = std::max(threshold, query_score * posting.kth(topk));
            Calculate2(upper_bounds, query_score, posting.data());
     ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Candidate`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `CompareMin`

```
        std::vector<DataType> result_score(topk);
        HeapResultHandler<CompareMin<DataType, BMPDocID>> result_handler(1 /*query_n*/, topk, result...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `CompressType`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ceil`

```
        if (options.beta_ < 1.0) {
            i32 terms_to_keep = std::ceil(query.nnz_ * options.beta_);
            std::vector<size_t> query_term_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `char`

```
        auto size = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(size) + size);
        char *p = buffer.get();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `class`

```
export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
public:
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `cnt`

```
    size_t AddDocs(DataIteratorConcept<SparseVecRef<DataType, IdxType>, BMPDocID> auto iter) {
        size_t cnt = 0;
        while (true) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `consistency`

```

        // DEBUG: Validate consistency between block structure and doc_ids
        size_t expected_doc_count = block_fwd.block_num() * block_fwd.bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `const`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `constexpr`

```
        auto add_result = [&](DataType score, BMPDocID doc_id) {
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
                r...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## D

### `DEBUG`

```

        // DEBUG: Validate consistency between block structure and doc_ids
        size_t expected_doc_count = block_fwd.block_num() * block_fwd.bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `DataIteratorConcept`

```

    size_t AddDocs(DataIteratorConcept<SparseVecRef<DataType, IdxType>, BMPDocID> auto iter) {
        size_t cnt = 0;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `DataT`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `DataType`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `DocNum`

```

    size_t DocNum() const {
        std::shared_lock lock(mtx_);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `data`

```
            std::partial_sort(query_term_idxes.begin(), query_term_idxes.begin() + terms_to_keep, query_term_idxes.end(), [&](size_t a, size_t b) {
  ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `data_`

```
            std::partial_sort(query_term_idxes.begin(), query_term_idxes.begin() + terms_to_keep, query_term_idxes.end(), [&](size_t a, size_t b) {
  ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `default`

```

    BMPAlg() = default;
    BMPAlg(size_t term_num, size_t block_size) : BMPAlgBase<DataType, IdxType, CompressType, BMPOwnMem::kTrue>(term_num, bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `defer_lock`

```
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptions &options, const Filter &filter) const {
        std::shar...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `doc`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `doc_id`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `doc_ids`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `doc_ids_`

```
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_ids)
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `doc_ids_ptr`

```
        size_t doc_num = ReadBufAdvAligned<size_t>(p);
        const BMPDocID *doc_ids_ptr = ReadBufVecAdvAligned<BMPDocID>(p, doc_num);
        std::...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `doc_num`

```
            size_t term_num = this->bm_ivt_.term_num();
            size_t doc_num = this->doc_ids_.size() - this->doc_ids_.size() % block_size;
     ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## E

### `End`

```
        size_t res_n = result_handler.GetSize(0 /*query_id*/);
        result_handler.End(0 /*query_id*/);
        result.erase(result.begin() + res_n...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `else`

```
                result_handler.AddResult(0 /*query_id*/, score, doc_id);
            } else {
                if (doc_id < BMPDocID(doc_ids_.size()) &...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `emplace_back`

```
            if (upper_bounds[block_id] >= threshold) {
                block_scores.emplace_back(upper_bounds[block_id], block_id);
            }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `end`

```
            std::vector<size_t> query_term_idxes(query.nnz_);
            std::iota(query_term_idxes.begin(), query_term_idxes.end(), 0);
            ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `engine`

```

// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `erase`

```
        result_handler.End(0 /*query_id*/);
        result.erase(result.begin() + res_n, result.end());
        result_score.erase(result_score.begin(...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `exchange`

```

            std::vector<BMPDocID> doc_ids = this->doc_ids_.exchange(std::vector<BMPDocID>());
            for (BMPDocID new_id = 0; new_id < doc_num;...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `expected_doc_count`

```
        // DEBUG: Validate consistency between block structure and doc_ids
        size_t expected_doc_count = block_fwd.block_num() * block_fwd.block...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `export`

```

export module infinity_core:bmp_alg;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## F

### `Fast`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Faster`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Filter`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `FilterConcept`

```

    template <FilterConcept<BMPDocID> Filter = std::nullopt_t>
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Filtering`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Finalize`

```
    void SaveToPtr(LocalFileHandle &file_handle) {
        Finalize();

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `false`

```
                SparseVecRef<DataType, IdxType> doc((i32)fwd[old_id].first.size(), fwd[old_id].first.data(), fwd[old_id].second.data());
             ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `fetch_add`

```
        if (!tail_fwd.has_value()) {
            mem_usage_.fetch_add(sizeof(BMPDocID) + mem_usage);
            return;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `file_handle`

```
import :sparse_util;
import :local_file_handle;
import :bmp_util;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `file_size`

```

    static std::unique_ptr<BMPAlg<DataType, IdxType, CompressType>> LoadFromPtr(LocalFileHandle &file_handle, size_t file_size) {
        auto buffer...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `filter`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `first`

```
        }
        std::sort(block_scores.begin(), block_scores.end(), [](const auto &a, const auto &b) { return a.first > b.first; });

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `fmt`

```
        if (size_t write_n = p - buffer.get(); write_n != sizeof(size) + size) {
            UnrecoverableError(fmt::format("BMPAlg::Save: write_n != ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `format`

```
        if (size_t write_n = p - buffer.get(); write_n != sizeof(size) + size) {
            UnrecoverableError(fmt::format("BMPAlg::Save: write_n != ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `fwd`

```
import :bmp_ivt;
import :bmp_fwd;
import :bp_reordering;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## G

### `GetBlockTerms`

```
            BMPDocID off = block_id * block_size;
            const auto &block_terms = block_fwd_.GetBlockTerms(block_id);
            std::vector<Da...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetDistance0`

```
            }
            DataType min_score = result_handler.GetDistance0(0 /*query_id*/);
            if (result_handler.GetSize(0) == u32(topk) && ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetFwd`

```
            this->bm_ivt_ = BMPIvt<DataType, CompressType, BMPOwnMem::kTrue>(term_num);
            std::vector<std::pair<std::vector<IdxType>, std::v...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetIvtScores`

```
            size_t term_num = this->bm_ivt_.term_num();
            std::vector<std::vector<DataType>> ivt_scores = this->block_fwd_.GetIvtScores(term...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetPostings`

```
            DataType query_score = query_ref.data_[i];
            const auto &posting = bm_ivt_.GetPostings(query_term);
            threshold = std:...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetScores`

```
            const auto &block_terms = block_fwd_.GetBlockTerms(block_id);
            std::vector<DataType> scores = GetScores(block_terms, query_ref)...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetScoresTail`

```
        if (options.use_tail_) {
            std::vector<DataType> tail_scores = block_fwd_.GetScoresTail(query_ref);
            for (size_t i = 0; i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetSize`

```
            DataType min_score = result_handler.GetDistance0(0 /*query_id*/);
            if (result_handler.GetSize(0) == u32(topk) && ub_score * opt...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetSizeInBytes`

```
    void Save(LocalFileHandle &file_handle) const {
        auto size = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(size) ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetSizeInBytesAligned`

```
        this->block_fwd_.GetSizeToPtr(p);
        GetSizeInBytesAligned<size_t>(p);
        GetSizeInBytesVecAligned<BMPDocID>(p, this->doc_ids_.size(...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetSizeInBytesVecAligned`

```
        GetSizeInBytesAligned<size_t>(p);
        GetSizeInBytesVecAligned<BMPDocID>(p, this->doc_ids_.size());
    }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetSizeToPtr`

```
        char *p0 = nullptr;
        GetSizeToPtr(p0);
        char *p1 = nullptr;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetTailFwd`

```
            std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> fwd = this->block_fwd_.GetFwd(doc_num, term_num);
            TailFwd<...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `GetTailTerms`

```
        BMPBlockID block_id = this->block_fwd_.block_num() - 1;
        const auto &tail_terms = tail_fwd->GetTailTerms();
        this->bm_ivt_.AddBl...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `get`

```
        const SparseVecRef<DataType, IdxType> &query_ref =
            options.beta_ < 1.0 ? SparseVecRef<DataType, IdxType>(keeped_query.nnz_, keeped...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `github`

```

// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## H

### `HasNext`

```
        i32 i = 0;
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offs...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `HeapResultHandler`

```
        std::vector<DataType> result_score(topk);
        HeapResultHandler<CompareMin<DataType, BMPDocID>> result_handler(1 /*query_n*/, topk, result...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `has_value`

```
        std::optional<TailFwd<DataType, IdxType>> tail_fwd = this->block_fwd_.AddDoc(doc, mem_usage);
        if (!tail_fwd.has_value()) {
           ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `here`

```
            BPReordering<IdxType, BMPDocID> bp(term_num);
            // add bp parameter here
            for (BMPDocID i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `hnsw_common`

```
import :bmp_util;
import :hnsw_common;
import :knn_result_handler;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## I

### `INCONSISTENCY`

```
        if (doc_num != expected_doc_count) {
            LOG_ERROR(fmt::format("BMP INCONSISTENCY: doc_num {} != expected_doc_count {} (block_num: {},...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `IdxT`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `IdxType`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Init`

```

            keeped_query.Init(query_term_idxes, query.data_, query.indices_);
        }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Iter`

```
        i32 i = 0;
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offs...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `i32`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `import`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `indices`

```
            query_term_idxes.resize(terms_to_keep);
            std::sort(query_term_idxes.begin(), query_term_idxes.end(), [&](size_t a, size_t b) { ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `indices_`

```
            query_term_idxes.resize(terms_to_keep);
            std::sort(query_term_idxes.begin(), query_term_idxes.end(), [&](size_t a, size_t b) { ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `infinity`

```

export module infinity_core:bmp_alg;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bmp_alg;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `infinity_exception`

```
import :bp_reordering;
import :infinity_exception;
import :sparse_vec_store;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `inline`

```

    inline size_t MemoryUsage() const { return mem_usage_.load(); }

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `iota`

```
            std::vector<size_t> query_term_idxes(query.nnz_);
            std::iota(query_term_idxes.begin(), query_term_idxes.end(), 0);
            ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `is_same_v`

```
        auto add_result = [&](DataType score, BMPDocID doc_id) {
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
                r...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `iter`

```
        i32 i = 0;
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offs...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ivt_scores`

```
            size_t term_num = this->bm_ivt_.term_num();
            std::vector<std::vector<DataType>> ivt_scores = this->block_fwd_.GetIvtScores(term...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `keeped_query`

```
        size_t block_size = block_fwd_.block_size();
        SparseVecEle<DataType, IdxType> keeped_query;
        if (options.beta_ < 1.0) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `knn_result_handler`

```
import :hnsw_common;
import :knn_result_handler;
import :bmp_ivt;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `kth`

```
            const auto &posting = bm_ivt_.GetPostings(query_term);
            threshold = std::max(threshold, query_score * posting.kth(topk));
     ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `LOG_ERROR`

```
        if (doc_num != expected_doc_count) {
            LOG_ERROR(fmt::format("BMP INCONSISTENCY: doc_num {} != expected_doc_count {} (block_num: {},...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Learned`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Load`

```

    static std::unique_ptr<BMPAlg<DataType, IdxType, CompressType>> Load(LocalFileHandle &file_handle) {
        size_t size;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `LoadFromPtr`

```

    static std::unique_ptr<BMPAlg<DataType, IdxType, CompressType>> LoadFromPtr(LocalFileHandle &file_handle, size_t file_size) {
        auto buffer...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const {
        auto size = GetSizeInBytes();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `lck`

```

    void AddDoc(const SparseVecRef<DataType, IdxType> &doc, BMPDocID doc_id, bool lck = true) {
        std::unique_lock<std::shared_mutex> lock;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `load`

```

    inline size_t MemoryUsage() const { return mem_usage_.load(); }

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `local_file_handle`

```
import :sparse_util;
import :local_file_handle;
import :bmp_util;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `lock`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## M

### `Max`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Mechanism`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `MemoryUsage`

```

    inline size_t MemoryUsage() const { return mem_usage_.load(); }

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Modern`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `make_unique`

```
        auto size = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(size) + size);
        char *p = buffer.get();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `max`

```
            const auto &posting = bm_ivt_.GetPostings(query_term);
            threshold = std::max(threshold, query_score * posting.kth(topk));
     ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `max_scores`

```
            const BMPBlockID *block_ids = block_data.block_ids();
            const DataType *max_scores = block_data.max_scores();
            for (s...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `maybe_unused`

```
        this->bm_ivt_.WriteToPtr(p);
        [[maybe_unused]] size_t sz1 = p - start;
        start = p;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `mem_usage`

```

        size_t mem_usage = 0;
        this->doc_ids_.push_back(doc_id);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `mem_usage_`

```
        if (!tail_fwd.has_value()) {
            mem_usage_.fetch_add(sizeof(BMPDocID) + mem_usage);
            return;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `min_score`

```
            }
            DataType min_score = result_handler.GetDistance0(0 /*query_id*/);
            if (result_handler.GetSize(0) == u32(topk) && ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `module`

```

export module infinity_core:bmp_alg;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `move`

```
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_ids)
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `mtx_`

```
        if (lck) {
            lock = std::unique_lock(mtx_);
        }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `mutable`

```

    mutable std::shared_mutex mtx_;
};
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## N

### `Next`

```
        i32 i = 0;
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offs...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `new_id`

```
            std::vector<BMPDocID> doc_ids = this->doc_ids_.exchange(std::vector<BMPDocID>());
            for (BMPDocID new_id = 0; new_id < doc_num; ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `next_block_id`

```
            if (i + 1 < block_scores_num) {
                BMPBlockID next_block_id = block_scores[i + 1].second;
                block_fwd_.Prefetch...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `next_query_term`

```
            // if (i + 1 < query_ref.nnz_) {
            //     IdxType next_query_term = query_ref.indices_[i + 1];
            //     bm_ivt_.Prefet...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `nnz_`

```
        if (options.beta_ < 1.0) {
            i32 terms_to_keep = std::ceil(query.nnz_ * options.beta_);
            std::vector<size_t> query_term_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `nullopt_t`

```

    template <FilterConcept<BMPDocID> Filter = std::nullopt_t>
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `nullptr`

```
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptions &options) const {
        return SearchKnn(query, topk, o...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `nullptr_t`

```
        auto add_result = [&](DataType score, BMPDocID doc_id) {
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
                r...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## O

### `Optimize`

```

    void Optimize(const BMPOptimizeOptions &options) {
        std::unique_lock lock(mtx_);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `OwnMem`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `off`

```
            const auto &[ub_score, block_id] = block_scores[i];
            BMPDocID off = block_id * block_size;
            const auto &block_terms ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `old_id`

```
            for (BMPDocID new_id = 0; new_id < doc_num; ++new_id) {
                BMPDocID old_id = remap[new_id];
                SparseVecRef<Data...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `optional`

```
        this->doc_ids_.push_back(doc_id);
        std::optional<TailFwd<DataType, IdxType>> tail_fwd = this->block_fwd_.AddDoc(doc, mem_usage);
      ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `options`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## P

### `Prefetch`

```
            //     IdxType next_query_term = query_ref.indices_[i + 1];
            //     bm_ivt_.Prefetch(next_query_term);
            // }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Processing`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Pruning`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `pair`

```

    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOpti...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `parameter`

```
            BPReordering<IdxType, BMPDocID> bp(term_num);
            // add bp parameter here
            for (BMPDocID i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `partial_sort`

```
            std::iota(query_term_idxes.begin(), query_term_idxes.end(), 0);
            std::partial_sort(query_term_idxes.begin(), query_term_idxes.b...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `pisa`

```

// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `posting`

```
            DataType query_score = query_ref.data_[i];
            const auto &posting = bm_ivt_.GetPostings(query_term);
            threshold = std:...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `postings`

```
    static std::unique_ptr<BMPAlg<DataType, IdxType, CompressType>> ReadAdv(const char *&p) {
        auto postings = BMPIvt<DataType, CompressType, B...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `private`

```

private:
    void Finalize() {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `protected`

```
public:
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMe...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `public`

```
class BMPAlgBase {
public:
protected:
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `push_back`

```
        size_t mem_usage = 0;
        this->doc_ids_.push_back(doc_id);
        std::optional<TailFwd<DataType, IdxType>> tail_fwd = this->block_fwd_....
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## Q

### `Query`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query_id`

```
            if constexpr (std::is_same_v<Filter, std::nullptr_t>) {
                result_handler.AddResult(0 /*query_id*/, score, doc_id);
         ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query_n`

```
        std::vector<DataType> result_score(topk);
        HeapResultHandler<CompareMin<DataType, BMPDocID>> result_handler(1 /*query_n*/, topk, result...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query_ref`

```
        }
        const SparseVecRef<DataType, IdxType> &query_ref =
            options.beta_ < 1.0 ? SparseVecRef<DataType, IdxType>(keeped_query.nn...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query_score`

```
            IdxType query_term = query_ref.indices_[i];
            DataType query_score = query_ref.data_[i];
            const auto &posting = bm_iv...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query_term`

```
            i32 terms_to_keep = std::ceil(query.nnz_ * options.beta_);
            std::vector<size_t> query_term_idxes(query.nnz_);
            std::...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `query_term_idxes`

```
            i32 terms_to_keep = std::ceil(query.nnz_ * options.beta_);
            std::vector<size_t> query_term_idxes(query.nnz_);
            std::...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## R

### `Read`

```
        size_t size;
        file_handle.Read(&size, sizeof(size));
        auto buffer = std::make_unique<char[]>(size);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ReadAdv`

```
        const char *p = buffer.get();
        return ReadAdv(p);
    }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ReadBufAdv`

```
        auto block_fwd = BlockFwd<DataType, IdxType, BMPOwnMem::kTrue>::LoadFromPtr(p);
        size_t doc_num = ReadBufAdvAligned<size_t>(p);
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ReadBufAdvAligned`

```
        auto block_fwd = BlockFwd<DataType, IdxType, BMPOwnMem::kTrue>::LoadFromPtr(p);
        size_t doc_num = ReadBufAdvAligned<size_t>(p);
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ReadBufVecAdvAligned`

```
        size_t doc_num = ReadBufAdvAligned<size_t>(p);
        const BMPDocID *doc_ids_ptr = ReadBufVecAdvAligned<BMPDocID>(p, doc_num);
        std::...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ReadFromPtr`

```
        const char *p = buffer.get();
        auto bm_ivt = BMPIvt<DataType, CompressType, BMPOwnMem::kTrue>::ReadFromPtr(p);
        auto block_fwd =...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Retrieval`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ref`

```

// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `reinterpret_cast`

```
    void WriteToPtr(char *&p) const {
        if (reinterpret_cast<size_t>(p) % kAlign != 0) {
            UnrecoverableError(fmt::format("BMPAlg::Wri...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `remap`

```
            }
            std::vector<BMPDocID> remap = bp();

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `res_n`

```

        size_t block_scores_num = block_scores.size();
        for (size_t i = 0; i < block_scores_num; ++i) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `resize`

```
            });
            query_term_idxes.resize(terms_to_keep);
            std::sort(query_term_idxes.begin(), query_term_idxes.end(), [&](size_t...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `result`

```
import :hnsw_common;
import :knn_result_handler;
import :bmp_ivt;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `result_docid`

```
        result_score.erase(result_score.begin() + res_n, result_score.end());
        std::vector<BMPDocID> result_docid(res_n);
        std::transfor...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `result_handler`

```
import :hnsw_common;
import :knn_result_handler;
import :bmp_ivt;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `result_score`

```
        std::vector<BMPDocID> result(topk);
        std::vector<DataType> result_score(topk);
        HeapResultHandler<CompareMin<DataType, BMPDocID>...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ret`

```
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptions &options) const {
        return SearchKnn(query, topk, o...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `return`

```
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptions &options) const {
        return SearchKnn(query, topk, o...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        auto size = GetSizeInBytes();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `SaveToPtr`

```

    void SaveToPtr(LocalFileHandle &file_handle) {
        Finalize();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `SearchKnn`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Sparse`

```
// ref: https://github.com/pisa-engine/BMP
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `SparseVecEle`

```
        size_t block_size = block_fwd_.block_size();
        SparseVecEle<DataType, IdxType> keeped_query;
        if (options.beta_ < 1.0) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `SparseVecRef`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Sync`

```
        file_handle.Append(buffer.get(), sizeof(size) + size);
        file_handle.Sync();
    }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `score`

```
            IdxType query_term = query_ref.indices_[i];
            DataType query_score = query_ref.data_[i];
            const auto &posting = bm_iv...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `scores`

```

        std::vector<std::pair<DataType, BMPBlockID>> block_scores;
        for (size_t block_id = 0; block_id < block_num; ++block_id) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `second`

```
            if (i + 1 < block_scores_num) {
                BMPBlockID next_block_id = block_scores[i + 1].second;
                block_fwd_.Prefetch...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `shared_lock`

```
    size_t DocNum() const {
        std::shared_lock lock(mtx_);
        return this->doc_ids_.size();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `shared_mutex`

```
    void AddDoc(const SparseVecRef<DataType, IdxType> &doc, BMPDocID doc_id, bool lck = true) {
        std::unique_lock<std::shared_mutex> lock;
    ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `size`

```
        : bm_ivt_(std::move(bm_ivt)), block_fwd_(std::move(block_fwd)), doc_ids_(std::move(doc_ids)) {}
    BMPAlgBase(size_t term_num, size_t block_s...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `size_t`

```
        : bm_ivt_(std::move(bm_ivt)), block_fwd_(std::move(block_fwd)), doc_ids_(std::move(doc_ids)) {}
    BMPAlgBase(size_t term_num, size_t block_s...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sizeof`

```
        if (!tail_fwd.has_value()) {
            mem_usage_.fetch_add(sizeof(BMPDocID) + mem_usage);
            return;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sort`

```
            std::iota(query_term_idxes.begin(), query_term_idxes.end(), 0);
            std::partial_sort(query_term_idxes.begin(), query_term_idxes.b...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sparse_ref`

```
            }
            const auto &[sparse_ref, doc_id] = *ret;
            AddDoc(sparse_ref, doc_id);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sparse_util`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sparse_vec_store`

```
import :infinity_exception;
import :sparse_vec_store;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `start`

```
        }
        char *start = p;
        this->bm_ivt_.WriteToPtr(p);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `static`

```

    static void
    Calculate(size_t block_size, const BMPBlockOffset *block_offsets, const DataType *scores, std::vector<DataType> &res, DataType qu...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `std`

```
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_ids)
       ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `structure`

```

        // DEBUG: Validate consistency between block structure and doc_ids
        size_t expected_doc_count = block_fwd.block_num() * block_fwd.bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sz1`

```
        this->bm_ivt_.WriteToPtr(p);
        [[maybe_unused]] size_t sz1 = p - start;
        start = p;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sz2`

```
        this->block_fwd_.WriteToPtr(p);
        [[maybe_unused]] size_t sz2 = p - start;
        start = p;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `sz3`

```
        WriteBufVecAdvAligned<BMPDocID>(p, this->doc_ids_.data(), this->doc_ids_.size());
        [[maybe_unused]] size_t sz3 = p - start;
    }
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## T

### `TailFwd`

```
        this->doc_ids_.push_back(doc_id);
        std::optional<TailFwd<DataType, IdxType>> tail_fwd = this->block_fwd_.AddDoc(doc, mem_usage);
      ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Top`

```
// ref: Faster Learned Sparse Retrieval with Block-Max Pruning
// ref: A Candidate Filtering Mechanism for Fast Top-K Query Processing on Modern CPUs

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `tail_fwd`

```
        this->doc_ids_.push_back(doc_id);
        std::optional<TailFwd<DataType, IdxType>> tail_fwd = this->block_fwd_.AddDoc(doc, mem_usage);
      ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `tail_scores`

```
        if (options.use_tail_) {
            std::vector<DataType> tail_scores = block_fwd_.GetScoresTail(query_ref);
            for (size_t i = 0; i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `tail_terms`

```
        BMPBlockID block_id = this->block_fwd_.block_num() - 1;
        const auto &tail_terms = tail_fwd->GetTailTerms();
        this->bm_ivt_.AddBl...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `template`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `term_id`

```
            i32 terms_to_keep = std::ceil(query.nnz_ * options.beta_);
            std::vector<size_t> query_term_idxes(query.nnz_);
            std::...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `term_num`

```
        : bm_ivt_(std::move(bm_ivt)), block_fwd_(std::move(block_fwd)), doc_ids_(std::move(doc_ids)) {}
    BMPAlgBase(size_t term_num, size_t block_s...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `terms_to_keep`

```
        if (options.beta_ < 1.0) {
            i32 terms_to_keep = std::ceil(query.nnz_ * options.beta_);
            std::vector<size_t> query_term_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `threshold`

```

        DataType threshold = 0.0;
        size_t block_num = block_fwd_.block_num();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `topk`

```
    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOptio...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `topk_`

```
        }
        if (options.topk_ != 0) {
            size_t term_num = this->bm_ivt_.term_num();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `transform`

```
        std::vector<BMPDocID> result_docid(res_n);
        std::transform(result.begin(), result.end(), result_docid.begin(), [&](BMPDocID doc_id) { r...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `true`

```
    constexpr static size_t kAlign = 8;
    constexpr static bool kOwnMem = true;

```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename IdxType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPAlgBase {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `UnrecoverableError`

```
        if (size_t write_n = p - buffer.get(); write_n != sizeof(size) + size) {
            UnrecoverableError(fmt::format("BMPAlg::Save: write_n != ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `u32`

```

        if (u32(topk) > doc_ids_.size()) {
            topk = doc_ids_.size();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `ub_score`

```
            }
            const auto &[ub_score, block_id] = block_scores[i];
            BMPDocID off = block_id * block_size;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `unique_lock`

```
    void AddDoc(const SparseVecRef<DataType, IdxType> &doc, BMPDocID doc_id, bool lck = true) {
        std::unique_lock<std::shared_mutex> lock;
    ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `unique_ptr`

```

    static std::unique_ptr<BMPAlg<DataType, IdxType, CompressType>> Load(LocalFileHandle &file_handle) {
        size_t size;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `upper_bounds`

```
        size_t block_num = block_fwd_.block_num();
        std::vector<DataType> upper_bounds(block_num, 0.0);
        for (i32 i = 0; i < query_ref.n...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `use_lock_`

```
        std::shared_lock lock(mtx_, std::defer_lock);
        if (options.use_lock_) {
            lock.lock();
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `use_tail_`

```

        if (options.use_tail_) {
            std::vector<DataType> tail_scores = block_fwd_.GetScoresTail(query_ref);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `using`

```
public:
    using DataT = DataType;
    using IdxT = IdxType;
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## V

### `Validate`

```

        // DEBUG: Validate consistency between block structure and doc_ids
        size_t expected_doc_count = block_fwd.block_num() * block_fwd.bloc...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Value`

```
        for (auto iter = block_terms.Iter(); iter.HasNext(); iter.Next()) {
            const auto [term_id, block_size, block_offsets, scores] = iter...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `VecPtr`

```
protected:
    BMPAlgBase(BMPIvt<DataType, CompressType, OwnMem> bm_ivt, BlockFwd<DataType, IdxType, OwnMem> block_fwd, VecPtr<BMPDocID, OwnMem> doc_i...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `vector`

```

    std::pair<std::vector<BMPDocID>, std::vector<DataType>>
    SearchKnn(const SparseVecRef<DataType, IdxType> &query, i32 topk, const BmpSearchOpti...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `void`

```

    static void
    Calculate(size_t block_size, const BMPBlockOffset *block_offsets, const DataType *scores, std::vector<DataType> &res, DataType qu...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WriteAdv`

```
        WriteBufAdv<size_t>(p, size);
        WriteAdv(p);
        if (size_t write_n = p - buffer.get(); write_n != sizeof(size) + size) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WriteBufAdv`

```
        char *p = buffer.get();
        WriteBufAdv<size_t>(p, size);
        WriteAdv(p);
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WriteBufAdvAligned`

```
        start = p;
        WriteBufAdvAligned<size_t>(p, this->doc_ids_.size());
        WriteBufVecAdvAligned<BMPDocID>(p, this->doc_ids_.data(), thi...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WriteBufVecAdv`

```
        WriteBufAdvAligned<size_t>(p, this->doc_ids_.size());
        WriteBufVecAdvAligned<BMPDocID>(p, this->doc_ids_.data(), this->doc_ids_.size())...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WriteBufVecAdvAligned`

```
        WriteBufAdvAligned<size_t>(p, this->doc_ids_.size());
        WriteBufVecAdvAligned<BMPDocID>(p, this->doc_ids_.data(), this->doc_ids_.size())...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `WriteToPtr`

```
        char *p = buffer.get();
        WriteToPtr(p);
        if (size_t write_n = p - buffer.get(); write_n != size) {
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `while`

```
            const auto [term_id, block_size, block_offsets, scores] = iter.Value();
            while (i < query.nnz_ && query.indices_[i] < term_id) ...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `write_n`

```
        WriteAdv(p);
        if (size_t write_n = p - buffer.get(); write_n != sizeof(size) + size) {
            UnrecoverableError(fmt::format("BMPA...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_alg_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_alg_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
