# Keywords Index: knn_query_benchmark.cpp

**Source:** `benchmark/local_infinity/knn/knn_query_benchmark.cpp`
**Total Keywords:** 305

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Average`

```
    size_t QPS = query_count / elapsed_s_avg;
    std::cout << fmt::format("thread : {}, ef : {}, Average cost : {:.4f} s, QPS : {}, Recall@1 : {:.4f}...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `all`

```
template <typename Function>
inline void ParallelFor(size_t start, size_t end, size_t numThreads, Function fn, const std::string &db_name, const std::...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `argc`

```

int main(int argc, char *argv[]) {
    if (argc < 3) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `argv`

```

int main(int argc, char *argv[]) {
    if (argc < 3) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `assert`

```
#include "hnsw_benchmark_util.h"
#include <cassert>

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `auto`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `avg_cnt`

```
    threads.reserve(numThreads);
    size_t avg_cnt = (end - start) / numThreads;
    size_t extra_cnt = (end - start) % numThreads;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `BaseProfiler`

```
        };
        BaseProfiler profiler("ParallelFor");
        profiler.Begin();
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Begin`

```
        BaseProfiler profiler("ParallelFor");
        profiler.Begin();
        ParallelFor(0, query_count, thread_num, query_function, db_name, table...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Benchmark`

```

    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << st...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `base_path`

```

    std::string base_path = std::string(test_data_path());
    if (argc >= 5) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `benchmark`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `bool`

```
    size_t ef = std::stoull(argv[2]);
    bool rerank = false;
    if (argc >= 4) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Cache`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    QueryResult cache_result = infinity->ShowCache();

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ColumnExpr`

```

            ColumnExpr *column_expr = new ColumnExpr();
            column_expr->names_.emplace_back("col1");
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cache_result`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    QueryResult cache_result = infinity->ShowCache();

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cassert`

```
#include "hnsw_benchmark_util.h"
#include <cassert>

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cerr`

```
    } else {
        std::cerr << "dataset: " << dataset << " doesn't support" << std::endl;
        exit(-1);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `char`

```

int main(int argc, char *argv[]) {
    if (argc < 3) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cin`

```
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
    std::cout << "Please input total_...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cnt`

```
    threads.reserve(numThreads);
    size_t avg_cnt = (end - start) / numThreads;
    size_t extra_cnt = (end - start) % numThreads;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `col1`

```
            ColumnExpr *column_expr = new ColumnExpr();
            column_expr->names_.emplace_back("col1");
            knn_expr->column_expr_ = col...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column`

```
import knn_expr;
import column_expr;
import parsed_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column1`

```
    std::cout << "columns: " << vectors.size() << std::endl;
    auto column1 = reinterpret_cast<const u64 *>(vectors[1]->data());
    auto column2 = ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column2`

```
    auto column1 = reinterpret_cast<const u64 *>(vectors[1]->data());
    auto column2 = reinterpret_cast<const u64 *>(vectors[2]->data());
    auto c...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column3`

```
    auto column2 = reinterpret_cast<const u64 *>(vectors[2]->data());
    auto column3 = reinterpret_cast<const u64 *>(vectors[3]->data());
    auto c...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column4`

```
    auto column3 = reinterpret_cast<const u64 *>(vectors[3]->data());
    auto column4 = reinterpret_cast<const double *>(vectors[4]->data());

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column_expr`

```
import knn_expr;
import column_expr;
import parsed_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column_expr_`

```
            column_expr->names_.emplace_back("col1");
            knn_expr->column_expr_ = column_expr;
            std::vector<ParsedExpr *> *exprs =...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `column_vectors`

```
            {
                auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
                auto &column = *cv[0];
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `columns`

```

            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>;
            auto select_rowid_expr = new FunctionExpr();
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `compat`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;
import knn_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `config_path`

```

    std::string config_path;
    if (argc >= 7) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `const`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `contains`

```
                for (size_t i = 0; i < result.size(); ++i) {
                    if (i < 1 and ground_truth_1.contains(result[i])) {
                 ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `correct_1`

```
        {
            size_t correct_1 = 0, correct_10 = 0, correct_100 = 0;
            for (size_t query_idx = 0; query_idx < query_count; ++query_i...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `correct_10`

```
        {
            size_t correct_1 = 0, correct_10 = 0, correct_100 = 0;
            for (size_t query_idx = 0; query_idx < query_count; ++query_i...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `correct_100`

```
        {
            size_t correct_1 = 0, correct_10 = 0, correct_100 = 0;
            for (size_t query_idx = 0; query_idx < query_count; ++query_i...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cost`

```
            auto elapsed_s = elapsed_ns / (1'000'000'000.0);
            results.push_back(fmt::format("Total cost : {} s", elapsed_s));
            e...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `cout`

```
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std::string &table_name) {
    st...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## D

### `DecodeFvecsDataset`

```
        int dim = -1;
        std::tie(query_count, dim, queries_ptr) = benchmark::DecodeFvecsDataset<float>(query_path);
        assert((int)dimensio...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `data`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `data_base`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `dataset`

```
    }
    std::string dataset = std::string(argv[1]);
    size_t ef = std::stoull(argv[2]);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `db_name`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `default`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `default_db`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `dim`

```
    std::string groundtruth_path = base_path;
    size_t dimension = 0;
    int64_t topk = 100;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `dimension`

```
    std::string groundtruth_path = base_path;
    size_t dimension = 0;
    int64_t topk = 100;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `dimension_`

```
            KnnExpr *knn_expr = new KnnExpr();
            knn_expr->dimension_ = dimension;
            knn_expr->distance_type_ = KnnDistanceType::k...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `distance_type_`

```
            knn_expr->dimension_ = dimension;
            knn_expr->distance_type_ = KnnDistanceType::kL2;
            knn_expr->topn_ = topk;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `docker`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `doesn`

```
    } else {
        std::cerr << "dataset: " << dataset << " doesn't support" << std::endl;
        exit(-1);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `double`

```
    auto column3 = reinterpret_cast<const u64 *>(vectors[3]->data());
    auto column4 = reinterpret_cast<const double *>(vectors[4]->data());

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## E

### `Elapsed`

```
        if (times >= 2) {
            auto elapsed_ns = profiler.Elapsed();
            auto elapsed_s = elapsed_ns / (1'000'000'000.0);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `EmbeddingDataType`

```
            }
            knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
            auto embedding_data_ptr = new float[dimension];
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `End`

```
        ParallelFor(0, query_count, thread_num, query_function, db_name, table_name);
        profiler.End();
        // skip 2 warm up loops
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Exists`

```

    if (!VirtualStore::Exists(query_path)) {
        std::cerr << "File: " << query_path << " doesn't exist" << std::endl;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `elapsed_ns`

```
        if (times >= 2) {
            auto elapsed_ns = profiler.Elapsed();
            auto elapsed_s = elapsed_ns / (1'000'000'000.0);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `elapsed_s`

```
    }
    float elapsed_s_sum = 0;
    float recall_1 = 0, recall_10 = 0, recall_100 = 0;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `elapsed_s_avg`

```
    }
    float elapsed_s_avg = elapsed_s_sum / total_times;
    size_t QPS = query_count / elapsed_s_avg;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `elapsed_s_sum`

```
    }
    float elapsed_s_sum = 0;
    float recall_1 = 0, recall_10 = 0, recall_100 = 0;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `else`

```
        table_name = "sift_benchmark";
    } else if (dataset == "gist") {
        dimension = 960;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `embedding_data_ptr`

```
            knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
            auto embedding_data_ptr = new float[dimension];
            kn...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `embedding_data_ptr_`

```
            auto embedding_data_ptr = new float[dimension];
            knn_expr->embedding_data_ptr_ = embedding_data_ptr;
            auto src_ptr =...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `embedding_data_type_`

```
            }
            knn_expr->embedding_data_type_ = EmbeddingDataType::kElemFloat;
            auto embedding_data_ptr = new float[dimension];
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `emplace_back`

```
        size_t id_end = id_begin + avg_cnt + (thread_id < extra_cnt);
        threads.emplace_back(
            [id_begin, id_end, thread_id, fn, db_n...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `end`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `endl`

```
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std::string &table_name) {
    st...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `exist`

```
    if (!VirtualStore::Exists(query_path)) {
        std::cerr << "File: " << query_path << " doesn't exist" << std::endl;
        exit(-1);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `exit`

```
        std::cerr << "dataset: " << dataset << " doesn't support" << std::endl;
        exit(-1);
    }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `exprs`

```
            knn_expr->column_expr_ = column_expr;
            std::vector<ParsedExpr *> *exprs = new std::vector<ParsedExpr *>();
            exprs->e...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `extra_cnt`

```
    size_t avg_cnt = (end - start) / numThreads;
    size_t extra_cnt = (end - start) % numThreads;
    for (size_t id_begin = start, thread_id = 0; t...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## F

### `File`

```
    if (!VirtualStore::Exists(query_path)) {
        std::cerr << "File: " << query_path << " doesn't exist" << std::endl;
        exit(-1);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Function`

```

template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `FunctionExpr`

```
            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>;
            auto select_rowid_expr = new FunctionExpr();
      ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `false`

```
    size_t ef = std::stoull(argv[2]);
    bool rerank = false;
    if (argc >= 4) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `float`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `fmt`

```
            auto elapsed_s = elapsed_ns / (1'000'000'000.0);
            results.push_back(fmt::format("Total cost : {} s", elapsed_s));
            e...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `format`

```
            auto elapsed_s = elapsed_ns / (1'000'000'000.0);
            results.push_back(fmt::format("Total cost : {} s", elapsed_s));
            e...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `from`

```
    }
    std::cout << "query from: " << query_path << std::endl;
    std::cout << "groundtruth is: " << groundtruth_path << std::endl;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `func_name_`

```
            auto select_rowid_expr = new FunctionExpr();
            select_rowid_expr->func_name_ = "row_id";
            output_columns->emplace_bac...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `function_expr`

```
import search_expr;
import function_expr;
import statement_common;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `fvecs`

```
        dimension = 128;
        query_path += "/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path += "/benchmark/sift_1m/sift_groundtruth...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## G

### `GetDataBlockById`

```
            {
                auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
                auto &column = *cv[0];
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `GetDatabase`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `GetTable`

```
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //    auto [table, status2] = data_base->GetTable(table_name);
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `get`

```
    for (auto id = id_begin; id < id_end; ++id) {
        fn(id, thread_id, infinity.get(), db_name, table_name);
    }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gist`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gist_1m`

```
        dimension = 960;
        query_path += "/benchmark/gist_1m/gist_query.fvecs";
        groundtruth_path += "/benchmark/gist_1m/gist_groundtruth...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gist_benchmark`

```
        groundtruth_path += "/benchmark/gist_1m/gist_groundtruth.ivecs";
        table_name = "gist_benchmark";
    } else if (dataset == "msmarco") {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gist_groundtruth`

```
        query_path += "/benchmark/gist_1m/gist_query.fvecs";
        groundtruth_path += "/benchmark/gist_1m/gist_groundtruth.ivecs";
        table_na...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gist_query`

```
        dimension = 960;
        query_path += "/benchmark/gist_1m/gist_query.fvecs";
        groundtruth_path += "/benchmark/gist_1m/gist_groundtruth...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ground_truth_1`

```
                auto &result = query_results[query_idx];
                auto &ground_truth_1 = ground_truth_sets_1[query_idx];
                auto &...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ground_truth_10`

```
                auto &ground_truth_1 = ground_truth_sets_1[query_idx];
                auto &ground_truth_10 = ground_truth_sets_10[query_idx];
      ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ground_truth_100`

```
                auto &ground_truth_10 = ground_truth_sets_10[query_idx];
                auto &ground_truth_100 = ground_truth_sets_100[query_idx];
  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ground_truth_sets_1`

```
    auto queries = queries_ptr.get();
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ground_truth_sets_10`

```
    auto queries = queries_ptr.get();
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ground_truth_sets_100`

```
    auto queries = queries_ptr.get();
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `groundtruth`

```
    std::string query_path = base_path;
    std::string groundtruth_path = base_path;
    size_t dimension = 0;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `groundtruth_path`

```
    std::string query_path = base_path;
    std::string groundtruth_path = base_path;
    size_t dimension = 0;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gt_count`

```
        std::unique_ptr<int[]> gt;
        size_t gt_count;
        int gt_top_k;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `gt_top_k`

```
        size_t gt_count;
        int gt_top_k;
        {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## H

### `hardware_concurrency`

```
    if (numThreads <= 0) {
        numThreads = std::thread::hardware_concurrency();
    }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `hit`

```

    std::cout << "Cache db, items: " << column1[0] << ", hits: " << column2[0] << ", request: " << column3[0] << ", hit rate: " << column4[0]
       ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `hits`

```

    std::cout << "Cache db, items: " << column1[0] << ", hits: " << column2[0] << ", request: " << column3[0] << ", hit rate: " << column4[0]
       ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `hnsw_benchmark_util`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Infinity`

```
    std::cout << "thread_id = " << thread_id << " [" << id_begin << ", " << id_end << ")" << std::endl;
    std::shared_ptr<Infinity> infinity = Infin...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `InitParameter`

```
            knn_expr->topn_ = topk;
            knn_expr->opt_params_ = new std::vector<InitParameter *>();
            {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `id_begin`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `id_end`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `import`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `include`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `index`

```
              << std::endl;
    std::cout << "Cache index, items: " << column1[2] << ", hits: " << column2[2] << ", request: " << column3[2] << ", hit...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `infinity`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `infinity_core`

```
import std.compat;
import infinity_core;
import compilation_config;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `inline`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `input`

```
    size_t total_times = 1;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `insert`

```
                if (j < 1) {
                    ground_truth_sets_1[i].insert(x);
                }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `int`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `int64_t`

```
    size_t dimension = 0;
    int64_t topk = 100;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `internal_types`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `isn`

```
        std::tie(query_count, dim, queries_ptr) = benchmark::DecodeFvecsDataset<float>(query_path);
        assert((int)dimension == dim || !"query ve...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `item`

```
    std::cout << ">>> Query Benchmark End <<<" << std::endl;
    for (const auto &item : results) {
        std::cout << item << std::endl;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `items`

```

    std::cout << "Cache db, items: " << column1[0] << ", hits: " << column2[0] << ", request: " << column3[0] << ", hit rate: " << column4[0]
       ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ivecs`

```
        query_path += "/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path += "/benchmark/sift_1m/sift_groundtruth.ivecs";
        table_na...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## J

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `KnnDistanceType`

```
            knn_expr->dimension_ = dimension;
            knn_expr->distance_type_ = KnnDistanceType::kL2;
            knn_expr->topn_ = topk;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `KnnExpr`

```
        auto query_function = [&](size_t query_idx, size_t thread_id, Infinity *infinity, const std::string &db_name, const std::string &table_name) {...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `knn_expr`

```
import compilation_config;
import knn_expr;
import column_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `LocalConnect`

```
    std::cout << "thread_id = " << thread_id << " [" << id_begin << ", " << id_end << ")" << std::endl;
    std::shared_ptr<Infinity> infinity = Infin...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `LocalInit`

```

    Infinity::LocalInit(path, config_path);

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `LocalUnInit`

```

    Infinity::LocalUnInit();
}
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `LoopFor`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `loops`

```
        profiler.End();
        // skip 2 warm up loops
        if (times >= 2) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## M

### `main`

```

int main(int argc, char *argv[]) {
    if (argc < 3) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `means`

```
    size_t total_times = 1;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `memmove`

```
            auto src_ptr = queries + query_idx * dimension;
            memmove(knn_expr->embedding_data_ptr_, src_ptr, dimension * sizeof(float));

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `move`

```
    //    auto [table, status2] = data_base->GetTable(table_name);
    //    std::shared_ptr<Table> shared_table(std::move(table));
    for (auto id =...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `msmarco`

```
        table_name = "gist_benchmark";
    } else if (dataset == "msmarco") {
        dimension = 1024;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `msmarco_1m`

```
        dimension = 1024;
        query_path += "/benchmark/msmarco_1m/msmarco_query.fvecs";
        groundtruth_path += "/benchmark/msmarco_1m/msmarc...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `msmarco_benchmark`

```
        groundtruth_path += "/benchmark/msmarco_1m/msmarco_groundtruth.ivecs";
        table_name = "msmarco_benchmark";
    } else {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `msmarco_groundtruth`

```
        query_path += "/benchmark/msmarco_1m/msmarco_query.fvecs";
        groundtruth_path += "/benchmark/msmarco_1m/msmarco_groundtruth.ivecs";
    ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `msmarco_query`

```
        dimension = 1024;
        query_path += "/benchmark/msmarco_1m/msmarco_query.fvecs";
        groundtruth_path += "/benchmark/msmarco_1m/msmarc...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## N

### `Num`

```
    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << std...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `names_`

```
            ColumnExpr *column_expr = new ColumnExpr();
            column_expr->names_.emplace_back("col1");
            knn_expr->column_expr_ = col...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `new`

```
        auto query_function = [&](size_t query_idx, size_t thread_id, Infinity *infinity, const std::string &db_name, const std::string &table_name) {...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `nullptr`

```
                infinity
                    ->Search(db_name, table_name, search_expr, nullptr, nullptr, nullptr, output_columns, nullptr, nullptr, n...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `opt_params_`

```
            knn_expr->topn_ = topk;
            knn_expr->opt_params_ = new std::vector<InitParameter *>();
            {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `optional`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `output_columns`

```

            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>;
            auto select_rowid_expr = new FunctionExpr();
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## P

### `ParallelFor`

```
template <typename Function>
inline void ParallelFor(size_t start, size_t end, size_t numThreads, Function fn, const std::string &db_name, const std::...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ParsedExpr`

```
            knn_expr->column_expr_ = column_expr;
            std::vector<ParsedExpr *> *exprs = new std::vector<ParsedExpr *>();
            exprs->e...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Please`

```
    size_t total_times = 1;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `parsed_expr`

```
import column_expr;
import parsed_expr;
import search_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `path`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `profiler`

```
        };
        BaseProfiler profiler("ParallelFor");
        profiler.Begin();
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `push_back`

```
            {
                knn_expr->opt_params_->push_back(new InitParameter("ef", std::to_string(ef)));
                if (rerank) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## Q

### `QPS`

```
    float elapsed_s_avg = elapsed_s_sum / total_times;
    size_t QPS = query_count / elapsed_s_avg;
    std::cout << fmt::format("thread : {}, ef : {...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Query`

```

    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << st...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `QueryResult`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    QueryResult cache_result = infinity->ShowCache();

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `queries`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `queries_ptr`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `query`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `query_count`

```
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
    {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `query_function`

```
        }
        auto query_function = [&](size_t query_idx, size_t thread_id, Infinity *infinity, const std::string &db_name, const std::string &tab...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `query_idx`

```
        }
        auto query_function = [&](size_t query_idx, size_t thread_id, Infinity *infinity, const std::string &db_name, const std::string &tab...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `query_path`

```
    }
    std::string query_path = base_path;
    std::string groundtruth_path = base_path;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `query_results`

```
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::vector<std::vector<uint64_t>> query_results(query_count);
      ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## R

### `Recall`

```
    size_t QPS = query_count / elapsed_s_avg;
    std::cout << fmt::format("thread : {}, ef : {}, Average cost : {:.4f} s, QPS : {}, Recall@1 : {:.4f}...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `RowID`

```
                auto &column = *cv[0];
                auto data = reinterpret_cast<const RowID *>(column.data());
                auto cnt = column.S...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `rate`

```

    std::cout << "Cache db, items: " << column1[0] << ", hits: " << column2[0] << ", request: " << column3[0] << ", hit rate: " << column4[0]
       ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `recall_1`

```
    float elapsed_s_sum = 0;
    float recall_1 = 0, recall_10 = 0, recall_100 = 0;
    for (size_t times = 0; times < total_times + 2; ++times) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `recall_10`

```
    float elapsed_s_sum = 0;
    float recall_1 = 0, recall_10 = 0, recall_100 = 0;
    for (size_t times = 0; times < total_times + 2; ++times) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `recall_100`

```
    float elapsed_s_sum = 0;
    float recall_1 = 0, recall_10 = 0, recall_100 = 0;
    for (size_t times = 0; times < total_times + 2; ++times) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `reinterpret_cast`

```
                auto &column = *cv[0];
                auto data = reinterpret_cast<const RowID *>(column.data());
                auto cnt = column.S...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `request`

```

    std::cout << "Cache db, items: " << column1[0] << ", hits: " << column2[0] << ", request: " << column3[0] << ", hit rate: " << column4[0]
       ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `rerank`

```
    size_t ef = std::stoull(argv[2]);
    bool rerank = false;
    if (argc >= 4) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `resize`

```
        }
        ground_truth_sets_1.resize(gt_count);
        ground_truth_sets_10.resize(gt_count);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `resources`

```
    size_t total_times = 1;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `result`

```

    std::vector<std::string> results;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `result_table_`

```
            {
                auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
                auto &column = *cv[0];
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `results`

```

    std::vector<std::string> results;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `return`

```
                  << std::endl;
        return 1;
    }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `row_id`

```
            auto select_rowid_expr = new FunctionExpr();
            select_rowid_expr->func_name_ = "row_id";
            output_columns->emplace_bac...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `run`

```
    for (size_t times = 0; times < total_times + 2; ++times) {
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::v...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## S

### `Search`

```
            exprs->emplace_back(knn_expr);
            SearchExpr *search_expr = new SearchExpr();
            search_expr->SetExprs(exprs);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `SearchExpr`

```
            exprs->emplace_back(knn_expr);
            SearchExpr *search_expr = new SearchExpr();
            search_expr->SetExprs(exprs);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `SetExprs`

```
            SearchExpr *search_expr = new SearchExpr();
            search_expr->SetExprs(exprs);

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ShowCache`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    QueryResult cache_result = infinity->ShowCache();

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Size`

```
                auto data = reinterpret_cast<const RowID *>(column.data());
                auto cnt = column.Size();
                for (size_t i = ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Start`

```

    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << st...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `search`

```
import parsed_expr;
import search_expr;
import function_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `search_expr`

```
import parsed_expr;
import search_expr;
import function_expr;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `select_rowid_expr`

```
            std::vector<ParsedExpr *> *output_columns = new std::vector<ParsedExpr *>;
            auto select_rowid_expr = new FunctionExpr();
      ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `shared_ptr`

```
    std::cout << "thread_id = " << thread_id << " [" << id_begin << ", " << id_end << ")" << std::endl;
    std::shared_ptr<Infinity> infinity = Infin...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `shared_table`

```
    //    auto [table, status2] = data_base->GetTable(table_name);
    //    std::shared_ptr<Table> shared_table(std::move(table));
    for (auto id =...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `sift`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `sift_1m`

```
        dimension = 128;
        query_path += "/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path += "/benchmark/sift_1m/sift_groundtruth...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `sift_benchmark`

```
        groundtruth_path += "/benchmark/sift_1m/sift_groundtruth.ivecs";
        table_name = "sift_benchmark";
    } else if (dataset == "gist") {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `sift_groundtruth`

```
        query_path += "/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path += "/benchmark/sift_1m/sift_groundtruth.ivecs";
        table_na...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `sift_query`

```
        dimension = 128;
        query_path += "/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path += "/benchmark/sift_1m/sift_groundtruth...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `size`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `size_t`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `sizeof`

```
            auto src_ptr = queries + query_idx * dimension;
            memmove(knn_expr->embedding_data_ptr_, src_ptr, dimension * sizeof(float));

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `skip`

```
        profiler.End();
        // skip 2 warm up loops
        if (times >= 2) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `src_ptr`

```
            knn_expr->embedding_data_ptr_ = embedding_data_ptr;
            auto src_ptr = queries + query_idx * dimension;
            memmove(knn_ex...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `start`

```
template <typename Function>
inline void ParallelFor(size_t start, size_t end, size_t numThreads, Function fn, const std::string &db_name, const std::...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `statement_common`

```
import function_expr;
import statement_common;
import internal_types;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `status1`

```
    std::shared_ptr<Infinity> infinity = Infinity::LocalConnect();
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `status2`

```
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //    auto [table, status2] = data_base->GetTable(table_name);
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `std`

```

import std.compat;
import infinity_core;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `stoull`

```
    std::string dataset = std::string(argv[1]);
    size_t ef = std::stoull(argv[2]);
    bool rerank = false;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `string`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `support`

```
    } else {
        std::cerr << "dataset: " << dataset << " doesn't support" << std::endl;
        exit(-1);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## T

### `Table`

```
    //    auto [data_base, status1] = infinity->GetDatabase("default_db");
    //    auto [table, status2] = data_base->GetTable(table_name);
    //  ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Times`

```
    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << std...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `ToUint64`

```
                for (size_t i = 0; i < cnt; ++i) {
                    query_results[query_idx].emplace_back(data[i].ToUint64());
                }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `Total`

```
            auto elapsed_s = elapsed_ns / (1'000'000'000.0);
            results.push_back(fmt::format("Total cost : {} s", elapsed_s));
            e...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `table`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `table_name`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `template`

```

template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `test`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `test_data_path`

```
    if (argc < 3) {
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `thread`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `thread_id`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `thread_num`

```

    size_t thread_num = 1;
    size_t total_times = 1;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `threads`

```
    }
    std::vector<std::thread> threads;
    threads.reserve(numThreads);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `tie`

```
        int dim = -1;
        std::tie(query_count, dim, queries_ptr) = benchmark::DecodeFvecsDataset<float>(query_path);
        assert((int)dimensio...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `times`

```
    size_t thread_num = 1;
    size_t total_times = 1;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `to_string`

```
            {
                knn_expr->opt_params_->push_back(new InitParameter("ef", std::to_string(ef)));
                if (rerank) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `topk`

```
    size_t dimension = 0;
    int64_t topk = 100;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `topn_`

```
            knn_expr->distance_type_ = KnnDistanceType::kL2;
            knn_expr->topn_ = topk;
            knn_expr->opt_params_ = new std::vector<I...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `total_times`

```
    size_t thread_num = 1;
    size_t total_times = 1;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `true`

```
    if (argc >= 4) {
        rerank = std::string(argv[3]) == "true";
    }
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `typename`

```

template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `u64`

```
    std::cout << "columns: " << vectors.size() << std::endl;
    auto column1 = reinterpret_cast<const u64 *>(vectors[1]->data());
    auto column2 = ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `uint64_t`

```
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::vector<std::vector<uint64_t>> query_results(query_count);
      ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `unique_ptr`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `unordered_set`

```
    auto queries = queries_ptr.get();
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `VirtualStore`

```

    if (!VirtualStore::Exists(query_path)) {
        std::cerr << "File: " << query_path << " doesn't exist" << std::endl;
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `var`

```
        std::cout << "query gist/sift ef=? , with optional test_data_path (default to /infinity/test/data in docker) and optional infinity path "
    ...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `vector`

```
    }
    std::vector<std::thread> threads;
    threads.reserve(numThreads);
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `vectors`

```
            {
                auto &cv = result.result_table_->GetDataBlockById(0)->column_vectors;
                auto &column = *cv[0];
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `void`

```
template <typename Function>
inline void LoopFor(size_t id_begin, size_t id_end, size_t thread_id, Function fn, const std::string &db_name, const std:...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `warm`

```
        profiler.End();
        // skip 2 warm up loops
        if (times >= 2) {
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_query_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
