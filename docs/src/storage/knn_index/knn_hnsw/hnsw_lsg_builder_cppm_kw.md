# Keywords Index: hnsw_lsg_builder.cppm

**Source:** `src/storage/knn_index/knn_hnsw/hnsw_lsg_builder.cppm`
**Total Keywords:** 311

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `alpha`

```

    float alpha() { return index_hnsw_->lsg_config_->alpha_; }

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `alpha_`

```

    float alpha() { return index_hnsw_->lsg_config_->alpha_; }

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `auto`

```
        while (count < sample_num) {
            if (auto ret = iter.Next(); ret) {
                auto &[embedding, offset] = *ret;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `avg`

```
        : index_hnsw_(other.index_hnsw_), column_def_(other.column_def_), knn_distance_(std::move(other.knn_distance_)),
          bf_sample_vecs_(std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `avg_v`

```
                auto dist = merge_heap.GetDistances();
                auto avg_v = GetDistMean(dist, ls_k);
                bf_avg_[offset] = avg_v;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Begin`

```
                GetIVFSearchHandler<LogicalType::kEmbedding, Compare, DistanceType>(ivf_search_params, use_bitmask, bitmask, row_count);
            i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Bitmask`

```

        Bitmask bitmask;
        bool use_bitmask = false;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `BuildIVFIndex`

```
        auto ivf_index = MakeIVFIndex();
        ivf_index->BuildIVFIndex(RowID(0, 0), ivf_sample_iter_.size(), &ivf_sample_iter_, column_def_);

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `bf_avg_`

```
        : index_hnsw_(other.index_hnsw_), column_def_(other.column_def_), knn_distance_(std::move(other.knn_distance_)),
          bf_sample_vecs_(std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `bf_sample_vecs_`

```
        : index_hnsw_(other.index_hnsw_), column_def_(other.column_def_), knn_distance_(std::move(other.knn_distance_)),
          bf_sample_vecs_(std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `bitmask`

```

        Bitmask bitmask;
        bool use_bitmask = false;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `block_id`

```
                        const auto *query = reinterpret_cast<const DataType *>(data);
                        merge_heap.Search(query, sample_data.dat...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `bool`

```
        Bitmask bitmask;
        bool use_bitmask = false;
        while (true) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `break`

```
            } else {
                break;
            }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `build`

```

export module infinity_core:hnsw_lsg_builder;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `build_type_`

```
    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        if...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ColumnDef`

```

    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Compare`

```
            case MetricType::kMetricL2:
                return GetAvgByIVF<Iter, CompareMax>(std::move(iter), row_count);
            case MetricType:...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `CompareMax`

```
            case MetricType::kMetricL2:
                return GetAvgByIVF<Iter, CompareMax>(std::move(iter), row_count);
            case MetricType:...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `CompareMin`

```
            case MetricType::kMetricCosine:
                return GetAvgByIVF<Iter, CompareMin>(std::move(iter), row_count);
            default:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `case`

```
        switch (index_hnsw_->metric_type_) {
            case MetricType::kMetricL2:
                distance_type = KnnDistanceType::kL2;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `centroids_num_ratio`

```
        //     std::string sample_ratio_ = std::to_string(lsg_config_.sample_ratio_);
        //     parameters.push_back(new InitParameter("centroids...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `char`

```
                auto &[embedding, offset] = *ret;
                embeddings_.emplace_back(reinterpret_cast<const char *>(embedding), offset);
       ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `class`

```

class IterIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `column`

```
import std.compat;
import column_def;
import statement_common;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `column_def`

```
import std.compat;
import column_def;
import statement_common;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `column_def_`

```

    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `column_names`

```
        std::string filename = "tmp_index_file";
        std::vector<std::string> column_names = {column_def_->name()};

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `column_type`

```
        }
        const auto *column_type = column_def_->type().get();
        if (column_type->type() != LogicalType::kEmbedding) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `compat`

```

import std.compat;
import column_def;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `const`

```
                auto &[embedding, offset] = *ret;
                embeddings_.emplace_back(reinterpret_cast<const char *>(embedding), offset);
       ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `constexpr`

```
        size_t ls_k = std::min(lsg_config.ls_k_, sample_count);
        if constexpr (SplitIter<Iter>) {
            Iter iter_copy = iter;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `count`

```
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
        size_t count = 0;
        while (count < sample_num) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## D

### `DataType`

```

export template <typename DataType, typename DistanceType>
class HnswLSGBuilder {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `DeferFn`

```
        std::vector<InitParameter *> parameters;
        DeferFn defer_params([&] {
            for (auto parameter : parameters) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Dimension`

```
#else
        size_t dim = static_cast<EmbeddingInfo *>(column_def_->type()->type_info().get())->Dimension();
        SampleIter<Iter> sample_iter(ite...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `DistanceType`

```

export template <typename DataType, typename DistanceType>
class HnswLSGBuilder {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `d_ptr`

```

    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `data`

```
import :index_base;
import :ivf_index_data;
import :knn_scan_data;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `data_type`

```
import knn_expr;
import data_type;
import logical_type;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `decltype`

```
    auto Next() {
        using RtnType = decltype(iter_.Next());
        if (ratio_ >= 1.0) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `default`

```
                break;
            default:
                UnrecoverableError(fmt::format("Invalid metric type: {}", MetricTypeToString(index_hnsw_->...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `defer_op`

```
import :index_ivf;
import :defer_op;
import :infinity_exception;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `defer_params`

```
        std::vector<InitParameter *> parameters;
        DeferFn defer_params([&] {
            for (auto parameter : parameters) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `define`

```

// #define use_ivf

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `delete`

```
            for (auto parameter : parameters) {
                delete parameter;
            }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `dim`

```
#else
        size_t dim = static_cast<EmbeddingInfo *>(column_def_->type()->type_info().get())->Dimension();
        SampleIter<Iter> sample_iter(ite...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `dist_f`

```
        }
        KnnDistance1<DataType, DistanceType> dist_f(dist_type);
        size_t ls_k = std::min(lsg_config.ls_k_, sample_count);
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `dist_func_`

```
                        const auto *query = reinterpret_cast<const DataType *>(data);
                        merge_heap.Search(query, sample_data.dat...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `dist_type`

```
        bf_avg_.resize(bf_avg_.size() + row_count);
        KnnDistanceType dist_type = KnnDistanceType::kInvalid;
        switch (index_hnsw_->metric...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `distance_type`

```
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
        KnnDistanceType distance_type = KnnDistanceType::...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## E

### `EmbeddingDataType2String`

```
        {
            std::string data_type = EmbeddingT::EmbeddingDataType2String(embedding_info->Type());
            parameters.push_back(new InitP...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `EmbeddingInfo`

```
        }
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
        KnnDistanceType distance_type = KnnDist...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `EmbeddingT`

```
        {
            std::string data_type = EmbeddingT::EmbeddingDataType2String(embedding_info->Type());
            parameters.push_back(new InitP...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `End`

```
            ivf_result_handler->Search(ivf_index.get());
            auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `EndWithoutSort`

```
            ivf_result_handler->Search(ivf_index.get());
            auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `else`

```
                ++count;
            } else {
                break;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `embeddings_`

```
                auto &[embedding, offset] = *ret;
                embeddings_.emplace_back(reinterpret_cast<const char *>(embedding), offset);
       ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `emplace_back`

```
                auto &[embedding, offset] = *ret;
                embeddings_.emplace_back(reinterpret_cast<const char *>(embedding), offset);
       ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `end`

```
            const auto &[embedding, offset] = next_opt.value();
            bf_sample_vecs_.insert(bf_sample_vecs_.end(), embedding, embedding + dim);...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `endif`

```
        }
#endif
        return count;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `export`

```

export module infinity_core:hnsw_lsg_builder;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## F

### `Future`

```
                fut.get();
                LOG_INFO(fmt::format("Future {} finished", i++));
            }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `false`

```
        Bitmask bitmask;
        bool use_bitmask = false;
        while (true) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `filename`

```
        auto index_name = std::make_shared<std::string>("tmp_index_name");
        std::string filename = "tmp_index_file";
        std::vector<std::s...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `finished`

```
                fut.get();
                LOG_INFO(fmt::format("Future {} finished", i++));
            }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `first`

```

    const char *GetEmbedding(size_t offset) override { return embeddings_[offset].first; }

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `float`

```

    SampleIter(Iter iter, float ratio) : iter_(std::move(iter)), ratio_(ratio) {}

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `fmt`

```
            default:
                UnrecoverableError(fmt::format("Invalid metric type: {}", MetricTypeToString(index_hnsw_->metric_type_)));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `format`

```
            default:
                UnrecoverableError(fmt::format("Invalid metric type: {}", MetricTypeToString(index_hnsw_->metric_type_)));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `fut`

```
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
            std::vector<std::future<void>> futs;
            for ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `futs`

```
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
            std::vector<std::future<void>> futs;
            for ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `future`

```
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
            std::vector<std::future<void>> futs;
            for ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## G

### `GetAvgBF`

```
            case MetricType::kMetricL2:
                return GetAvgBF<Iter, CompareMax>(std::move(iter), row_count);
            case MetricType::kM...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetAvgByIVF`

```
            case MetricType::kMetricL2:
                return GetAvgByIVF<Iter, CompareMax>(std::move(iter), row_count);
            case MetricType:...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetDistMean`

```
private:
    DistanceType GetDistMean(const DistanceType *data, u32 size) {
        DistanceType sum = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetDistances`

```

                        auto dist = merge_heap.GetDistances();
                        if (bf_avg_[offset] != 0) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetEmbedding`

```

    const char *GetEmbedding(size_t offset) override { return embeddings_[offset].first; }

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetIVFSearchHandler`

```
            auto ivf_result_handler =
                GetIVFSearchHandler<LogicalType::kEmbedding, Compare, DistanceType>(ivf_search_params, use_bitma...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetLsgBuildThreadPool`

```
            auto iters = std::move(iter_copy).split();
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
          ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetMultiVector`

```

    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        UnrecoverableError("Not implemented");
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `GetNewIVFIndexInChunk`

```
        std::shared_ptr<IndexIVF> index_ivf = IndexIVF::Make(index_name, nullptr, filename, std::move(column_names), parameters);
        std::unique_...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `get`

```
        }
        const auto *column_type = column_def_->type().get();
        if (column_type->type() != LogicalType::kEmbedding) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## H

### `HnswBuildType`

```
    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        if...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `HnswLSGBuilder`

```
export template <typename DataType, typename DistanceType>
class HnswLSGBuilder {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `has_value`

```
            auto next_opt = iter_.Next();
            if (!next_opt.has_value()) {
                return RtnType{};
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `hnsw_common`

```
import :knn_result_handler;
import :hnsw_common;
import :status;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `hnsw_lsg_builder`

```

export module infinity_core:hnsw_lsg_builder;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## I

### `IVFDataAccessorBase`

```

class IterIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `IVFIndexInChunk`

```

    std::unique_ptr<IVFIndexInChunk> MakeIVFIndex() {
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_inf...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `IVF_Search_Params`

```

    IVF_Search_Params MakeIVFSearchParams() const {
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_info(...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `IndexHnsw`

```

    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `IndexIVF`

```

        std::shared_ptr<IndexIVF> index_ivf = IndexIVF::Make(index_name, nullptr, filename, std::move(column_names), parameters);
        std::unique...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `InfinityContext`

```
            auto iters = std::move(iter_copy).split();
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
          ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `InitParameter`

```

        std::vector<InitParameter *> parameters;
        DeferFn defer_params([&] {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `InsertEmbedding`

```
    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
        size_t count = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `InsertLSAvg`

```
    template <typename Iter>
    void InsertLSAvg(Iter iter, size_t row_count) {
#ifdef use_ivf
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `InsertSampleVec`

```
    template <typename Iter>
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_rati...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Invalid`

```
        if (column_type->type() != LogicalType::kEmbedding) {
            UnrecoverableError("Invalid column type");
        }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Iter`

```

class IterIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `IterIVFDataAccessor`

```

class IterIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ifdef`

```
        size_t count = 0;
#ifdef use_ivf
        SampleIter<Iter> sample_iter(iter, sample_ratio);
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `implemented`

```
    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        UnrecoverableError("Not implemented");
        return {}...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `import`

```

import :index_hnsw;
import :index_ivf;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :ivf_index_data;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `index_hnsw`

```

import :index_hnsw;
import :index_ivf;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `index_hnsw_`

```

    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `index_ivf`

```
import :index_hnsw;
import :index_ivf;
import :defer_op;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `index_name`

```

        auto index_name = std::make_shared<std::string>("tmp_index_name");
        std::string filename = "tmp_index_file";
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `infinity`

```

export module infinity_core:hnsw_lsg_builder;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `infinity_context`

```
import :merge_knn;
import :infinity_context;
import :logger;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hnsw_lsg_builder;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `infinity_exception`

```
import :defer_op;
import :infinity_exception;
import :index_base;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `insert`

```
            const auto &[embedding, offset] = next_opt.value();
            bf_sample_vecs_.insert(bf_sample_vecs_.end(), embedding, embedding + dim);...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `instance`

```
            auto iters = std::move(iter_copy).split();
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
          ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `int`

```
import third_party;
import internal_types;
import knn_expr;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `internal_types`

```
import third_party;
import internal_types;
import knn_expr;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `iter`

```
    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
        size_t count = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `iter_`

```

    SampleIter(Iter iter, float ratio) : iter_(std::move(iter)), ratio_(ratio) {}

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `iter_copy`

```
        if constexpr (SplitIter<Iter>) {
            Iter iter_copy = iter;
            auto iters = std::move(iter_copy).split();
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `iters`

```
            Iter iter_copy = iter;
            auto iters = std::move(iter_copy).split();
            auto &thread_pool = InfinityContext::instance()....
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_avg_`

```
          bf_sample_vecs_(std::move(other.bf_sample_vecs_)), bf_avg_(std::move(other.bf_avg_)), ivf_sample_iter_(std::move(other.ivf_sample_iter_)),
 ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_index`

```
import :index_base;
import :ivf_index_data;
import :knn_scan_data;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_index_data`

```
import :index_base;
import :ivf_index_data;
import :knn_scan_data;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_index_search`

```
import :knn_scan_data;
import :ivf_index_search;
import :roaring_bitmap;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_result_handler`

```

            auto ivf_result_handler =
                GetIVFSearchHandler<LogicalType::kEmbedding, Compare, DistanceType>(ivf_search_params, use_bitm...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_sample_iter_`

```
        : index_hnsw_(other.index_hnsw_), column_def_(other.column_def_), knn_distance_(std::move(other.knn_distance_)),
          bf_sample_vecs_(std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ivf_search_params`

```

        IVF_Search_Params ivf_search_params;
        ivf_search_params.knn_distance_ = knn_distance_.get();
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `KnnDistance1`

```
        }
        KnnDistance1<DataType, DistanceType> dist_f(dist_type);
        size_t ls_k = std::min(lsg_config.ls_k_, sample_count);
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `KnnDistanceBase1`

```
        }
        knn_distance_ = KnnDistanceBase1::Make(embedding_info->Type(), distance_type);
    }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `KnnDistanceType`

```
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
        KnnDistanceType distance_type = KnnDistanceType::...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `knn_distance_`

```
        }
        knn_distance_ = KnnDistanceBase1::Make(embedding_info->Type(), distance_type);
    }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `knn_distance_type_`

```
            case MetricType::kMetricL2:
                ivf_search_params.knn_distance_type_ = KnnDistanceType::kL2;
                break;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `knn_expr`

```
import internal_types;
import knn_expr;
import data_type;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `knn_result_handler`

```
import :roaring_bitmap;
import :knn_result_handler;
import :hnsw_common;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `knn_scan_data`

```
import :ivf_index_data;
import :knn_scan_data;
import :ivf_index_search;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `LOG_INFO`

```
                fut.get();
                LOG_INFO(fmt::format("Future {} finished", i++));
            }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `LSG`

```
export template <typename DataType, typename DistanceType>
class HnswLSGBuilder {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `LSGConfig`

```
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_info().get());
        const LSGConfig &lsg_config = *inde...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `LogicalType`

```
        const auto *column_type = column_def_->type().get();
        if (column_type->type() != LogicalType::kEmbedding) {
            UnrecoverableEr...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `logger`

```
import :infinity_context;
import :logger;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ls_k`

```
        ivf_search_params.knn_distance_ = knn_distance_.get();
        ivf_search_params.topk_ = lsg_config.ls_k_;
        ivf_search_params.query_ele...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ls_k_`

```
        ivf_search_params.knn_distance_ = knn_distance_.get();
        ivf_search_params.topk_ = lsg_config.ls_k_;
        ivf_search_params.query_ele...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `lsg_config`

```
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_ratio = index_hnsw_->lsg_config_-...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `lsg_config_`

```
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_ratio = index_hnsw_->lsg_config_-...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## M

### `Make`

```
        }
        knn_distance_ = KnnDistanceBase1::Make(embedding_info->Type(), distance_type);
    }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `MakeIVFIndex`

```

    std::unique_ptr<IVFIndexInChunk> MakeIVFIndex() {
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_inf...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `MakeIVFSearchParams`

```

    IVF_Search_Params MakeIVFSearchParams() const {
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_info(...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `MergeKnn`

```
                futs.emplace_back(thread_pool.push([&](int id) {
                    MergeKnn<DataType, Compare, DistanceType> merge_heap(1, ls_k, std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `MetricType`

```
        switch (index_hnsw_->metric_type_) {
            case MetricType::kMetricL2:
                distance_type = KnnDistanceType::kL2;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `MetricTypeToString`

```
            default:
                UnrecoverableError(fmt::format("Invalid metric type: {}", MetricTypeToString(index_hnsw_->metric_type_)));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `make_shared`

```

        auto index_name = std::make_shared<std::string>("tmp_index_name");
        std::string filename = "tmp_index_file";
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `max`

```
    template <typename Iter>
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_rati...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `maybe_unused`

```
            }
            [[maybe_unused]] size_t i = 0;
            for (auto &fut : futs) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `merge_heap`

```
                futs.emplace_back(thread_pool.push([&](int id) {
                    MergeKnn<DataType, Compare, DistanceType> merge_heap(1, ls_k, std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `merge_knn`

```
import :status;
import :merge_knn;
import :infinity_context;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `metric`

```
        KnnDistanceType distance_type = KnnDistanceType::kInvalid;
        switch (index_hnsw_->metric_type_) {
            case MetricType::kMetricL2...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `metric_type_`

```
        KnnDistanceType distance_type = KnnDistanceType::kInvalid;
        switch (index_hnsw_->metric_type_) {
            case MetricType::kMetricL2...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `min`

```
        KnnDistance1<DataType, DistanceType> dist_f(dist_type);
        size_t ls_k = std::min(lsg_config.ls_k_, sample_count);
        if constexpr (...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `module`

```

export module infinity_core:hnsw_lsg_builder;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `move`

```

    SampleIter(Iter iter, float ratio) : iter_(std::move(iter)), ratio_(ratio) {}

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## N

### `Next`

```
        while (count < sample_num) {
            if (auto ret = iter.Next(); ret) {
                auto &[embedding, offset] = *ret;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Not`

```
    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        UnrecoverableError("Not implemented");
        return {}...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `NotSupport`

```
        if (index_hnsw_->build_type_ != HnswBuildType::kLSG) {
            RecoverableError(Status::NotSupport("Only support LSG build type"));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `new`

```
            }
            parameters.push_back(new InitParameter("metric", std::move(metric)));
        }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `next_opt`

```
        while (true) {
            auto next_opt = iter_.Next();
            if (!next_opt.has_value()) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `nullopt`

```
                futs.emplace_back(thread_pool.push([&](int id) {
                    MergeKnn<DataType, Compare, DistanceType> merge_heap(1, ls_k, std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `nullptr`

```

        std::shared_ptr<IndexIVF> index_ivf = IndexIVF::Make(index_name, nullptr, filename, std::move(column_names), parameters);
        std::unique...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `numeric_limits`

```
    template <typename Iter>
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_rati...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## O

### `Only`

```
        if (index_hnsw_->build_type_ != HnswBuildType::kLSG) {
            RecoverableError(Status::NotSupport("Only support LSG build type"));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `offset`

```
            if (auto ret = iter.Next(); ret) {
                auto &[embedding, offset] = *ret;
                embeddings_.emplace_back(reinterpret_...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `offset_ptr`

```
            ivf_result_handler->Search(ivf_index.get());
            auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `operator`

```
          ivf_avg_(std::move(other.ivf_avg_)) {}
    This &operator=(This &&other) {
        if (this != &other) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `other`

```
    }
    HnswLSGBuilder(This &&other)
        : index_hnsw_(other.index_hnsw_), column_def_(other.column_def_), knn_distance_(std::move(other.knn_dis...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `override`

```

    const char *GetEmbedding(size_t offset) override { return embeddings_[offset].first; }

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## P

### `pair`

```

    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        UnrecoverableError("Not implemented");
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `parameter`

```

        std::vector<InitParameter *> parameters;
        DeferFn defer_params([&] {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `parameters`

```

        std::vector<InitParameter *> parameters;
        DeferFn defer_params([&] {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `plain`

```
        // }
        parameters.push_back(new InitParameter("storage_type", "plain"));
        {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `plain_storage_data_type`

```
            std::string data_type = EmbeddingT::EmbeddingDataType2String(embedding_info->Type());
            parameters.push_back(new InitParameter("...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `private`

```

private:
    std::vector<std::pair<const char *, size_t>> embeddings_;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `public`

```

class IterIVFDataAccessor : public IVFDataAccessorBase {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `push`

```
            }
            parameters.push_back(new InitParameter("metric", std::move(metric)));
        }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `push_back`

```
            }
            parameters.push_back(new InitParameter("metric", std::move(metric)));
        }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## Q

### `query`

```
        ivf_search_params.topk_ = lsg_config.ls_k_;
        ivf_search_params.query_elem_type_ = embedding_info->Type();
        switch (index_hnsw_->...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `query_elem_type_`

```
        ivf_search_params.topk_ = lsg_config.ls_k_;
        ivf_search_params.query_elem_type_ = embedding_info->Type();
        switch (index_hnsw_->...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `query_embedding_`

```
            const auto &[data, offset] = next_opt.value();
            ivf_search_params.query_embedding_ = reinterpret_cast<const void *>(data);

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## R

### `RecoverableError`

```
        if (index_hnsw_->build_type_ != HnswBuildType::kLSG) {
            RecoverableError(Status::NotSupport("Only support LSG build type"));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `RowID`

```
        auto ivf_index = MakeIVFIndex();
        ivf_index->BuildIVFIndex(RowID(0, 0), ivf_sample_iter_.size(), &ivf_sample_iter_, column_def_);

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `RtnType`

```
    auto Next() {
        using RtnType = decltype(iter_.Next());
        if (ratio_ >= 1.0) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `rand`

```
            }
            float r = rand() % 1000 / 1000.0;
            if (r <= ratio_) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ratio`

```

    SampleIter(Iter iter, float ratio) : iter_(std::move(iter)), ratio_(ratio) {}

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ratio_`

```

    SampleIter(Iter iter, float ratio) : iter_(std::move(iter)), ratio_(ratio) {}

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `reinterpret_cast`

```
                auto &[embedding, offset] = *ret;
                embeddings_.emplace_back(reinterpret_cast<const char *>(embedding), offset);
       ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `resize`

```

        ivf_avg_.resize(ivf_avg_.size() + row_count);

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `result_n`

```
            ivf_result_handler->Search(ivf_index.get());
            auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `ret`

```
        while (count < sample_num) {
            if (auto ret = iter.Next(); ret) {
                auto &[embedding, offset] = *ret;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `return`

```
        }
        return count;
    }
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `roaring_bitmap`

```
import :ivf_index_search;
import :roaring_bitmap;
import :knn_result_handler;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `row_count`

```
    template <typename Iter>
    void InsertLSAvg(Iter iter, size_t row_count) {
#ifdef use_ivf
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## S

### `SampleIter`

```
template <typename Iter>
class SampleIter {
public:
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Search`

```

    IVF_Search_Params MakeIVFSearchParams() const {
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_info(...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `SplitIter`

```
        size_t ls_k = std::min(lsg_config.ls_k_, sample_count);
        if constexpr (SplitIter<Iter>) {
            Iter iter_copy = iter;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Status`

```
        if (index_hnsw_->build_type_ != HnswBuildType::kLSG) {
            RecoverableError(Status::NotSupport("Only support LSG build type"));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sample_count`

```

        const size_t sample_count = bf_sample_vecs_.size() / dim;
        const auto &sample_data = bf_sample_vecs_;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sample_data`

```
        const size_t sample_count = bf_sample_vecs_.size() / dim;
        const auto &sample_data = bf_sample_vecs_;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sample_iter`

```
        : index_hnsw_(other.index_hnsw_), column_def_(other.column_def_), knn_distance_(std::move(other.knn_distance_)),
          bf_sample_vecs_(std...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sample_num`

```
    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
        size_t count = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sample_ratio`

```
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_ratio = index_hnsw_->lsg_config_-...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sample_ratio_`

```
    size_t InsertSampleVec(Iter iter, size_t sample_num = std::numeric_limits<size_t>::max()) {
        float sample_ratio = index_hnsw_->lsg_config_-...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `segment_id`

```
                        const auto *query = reinterpret_cast<const DataType *>(data);
                        merge_heap.Search(query, sample_data.dat...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `shared_ptr`

```

    HnswLSGBuilder(const IndexHnsw *index_hnsw, std::shared_ptr<ColumnDef> column_def) : index_hnsw_(index_hnsw), column_def_(column_def) {
        i...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `size`

```
    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
        size_t count = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `size_t`

```
    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
        size_t count = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `span`

```

    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        UnrecoverableError("Not implemented");
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `split`

```
            Iter iter_copy = iter;
            auto iters = std::move(iter_copy).split();
            auto &thread_pool = InfinityContext::instance()....
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `splited_iter`

```
            std::vector<std::future<void>> futs;
            for (auto &splited_iter : iters) {
                futs.emplace_back(thread_pool.push([&]...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import third_party;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `static_cast`

```
        }
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
        KnnDistanceType distance_type = KnnDist...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `status`

```
import :hnsw_common;
import :status;
import :merge_knn;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `std`

```

import std.compat;
import column_def;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `storage_type`

```
        // }
        parameters.push_back(new InitParameter("storage_type", "plain"));
        {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `string`

```

        auto index_name = std::make_shared<std::string>("tmp_index_name");
        std::string filename = "tmp_index_file";
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `sum`

```
    DistanceType GetDistMean(const DistanceType *data, u32 size) {
        DistanceType sum = 0;
        for (u32 i = 0; i < size; ++i) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `support`

```
        if (index_hnsw_->build_type_ != HnswBuildType::kLSG) {
            RecoverableError(Status::NotSupport("Only support LSG build type"));
      ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `switch`

```
        KnnDistanceType distance_type = KnnDistanceType::kInvalid;
        switch (index_hnsw_->metric_type_) {
            case MetricType::kMetricL2...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## T

### `This`

```
public:
    using This = HnswLSGBuilder<DataType, DistanceType>;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Type`

```
public:
    using ValueType = typename Iter::ValueType;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `template`

```

    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `third_party`

```
import statement_common;
import third_party;
import internal_types;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `thread_pool`

```
            auto iters = std::move(iter_copy).split();
            auto &thread_pool = InfinityContext::instance().GetLsgBuildThreadPool();
          ...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `tmp_index_file`

```
        auto index_name = std::make_shared<std::string>("tmp_index_name");
        std::string filename = "tmp_index_file";
        std::vector<std::s...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `tmp_index_name`

```

        auto index_name = std::make_shared<std::string>("tmp_index_name");
        std::string filename = "tmp_index_file";
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `to_string`

```
        // {
        //     std::string sample_ratio_ = std::to_string(lsg_config_.sample_ratio_);
        //     parameters.push_back(new InitParamet...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `topk_`

```
        ivf_search_params.knn_distance_ = knn_distance_.get();
        ivf_search_params.topk_ = lsg_config.ls_k_;
        ivf_search_params.query_ele...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `true`

```
        }
        while (true) {
            auto next_opt = iter_.Next();
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `type`

```
import third_party;
import internal_types;
import knn_expr;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `type_info`

```
        }
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_type->type_info().get());
        KnnDistanceType distance_type = KnnDist...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `typename`

```

    template <typename Iter>
    size_t InsertEmbedding(Iter iter, size_t sample_num) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `UnrecoverableError`

```
    std::pair<std::span<const char>, size_t> GetMultiVector(size_t offset) override {
        UnrecoverableError("Not implemented");
        return {}...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `u32`

```
private:
    DistanceType GetDistMean(const DistanceType *data, u32 size) {
        DistanceType sum = 0;
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<IVFIndexInChunk> MakeIVFIndex() {
        auto *embedding_info = static_cast<EmbeddingInfo *>(column_def_->type().get()->type_inf...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `use_bitmask`

```
        Bitmask bitmask;
        bool use_bitmask = false;
        while (true) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `use_ivf`

```

// #define use_ivf

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `using`

```
public:
    using ValueType = typename Iter::ValueType;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## V

### `ValueType`

```
public:
    using ValueType = typename Iter::ValueType;

```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `value`

```
            auto next_opt = iter_.Next();
            if (!next_opt.has_value()) {
                return RtnType{};
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `vector`

```
private:
    std::vector<std::pair<const char *, size_t>> embeddings_;
};
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `void`

```
    template <typename Iter>
    void InsertLSAvg(Iter iter, size_t row_count) {
#ifdef use_ivf
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `while`

```
        size_t count = 0;
        while (count < sample_num) {
            if (auto ret = iter.Next(); ret) {
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_lsg_builder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
