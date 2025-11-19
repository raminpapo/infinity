# Keywords Index: remote_query_benchmark.cpp

**Source:** `benchmark/remote_infinity/remote_query_benchmark.cpp`
**Total Keywords:** 271

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `all`

```

inline void ParallelFor(size_t start, size_t end, size_t numThreads, auto fn) {
    if (numThreads <= 0) {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `assert`

```
#include "InfinityService.h"
#include <cassert>
#include <fstream>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `auto`

```
    in.seekg(0, std::ios::end);
    auto ss = in.tellg();
    num = ((size_t)ss) / (dim + 1) / 4;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `avg_cnt`

```
    threads.reserve(numThreads);
    size_t avg_cnt = (end - start) / numThreads;
    size_t extra_cnt = (end - start) % numThreads;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `BaseProfiler`

```
        };
        infinity::BaseProfiler profiler;
        profiler.Begin();
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Begin`

```
        infinity::BaseProfiler profiler;
        profiler.Begin();
        ParallelFor(0, query_count, thread_num, query_function);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Benchmark`

```

    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << st...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `beg`

```

    in.seekg(0, std::ios::beg);
    for (size_t i = 0; i < num; i++) {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `benchmark`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `binary`

```
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::binary);
    if (!in.is_...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `CommonRequest`

```
        CommonResponse ret;
        CommonRequest req;
        req.session_id = session_id;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `CommonResponse`

```
        transport->open();
        CommonResponse response;
        ConnectRequest request;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Connect`

```
        CommonResponse response;
        ConnectRequest request;
        request.__set_client_version(32); // 0.6.5
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ConnectRequest`

```
        CommonResponse response;
        ConnectRequest request;
        request.__set_client_version(32); // 0.6.5
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `cassert`

```
#include "InfinityService.h"
#include <cassert>
#include <fstream>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `cerr`

```
    if (!infinity::VirtualStore::Exists(sift_query_path)) {
        std::cerr << "File: " << sift_query_path << " doesn't exist" << std::endl;
       ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `char`

```
    }
    in.read((char *)&dim, 4);
    in.seekg(0, std::ios::end);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `cin`

```
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
    std::cout << "Please input total_...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `client`

```
    std::shared_ptr<TProtocol> protocol;
    std::unique_ptr<InfinityServiceClient> client;
    int64_t session_id;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `close`

```
        client->Disconnect(ret, req);
        transport->close();
    }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `col1`

```
                {
                    knn_expr->column_expr.column_name.emplace_back("col1");
                    knn_expr->column_expr.__isset.column...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `column_expr`

```
                {
                    knn_expr->column_expr.column_name.emplace_back("col1");
                    knn_expr->column_expr.__isset.column...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `column_fields`

```
            {
                auto select_result = (const infinity::RowID *)(ret.column_fields[0].column_vectors[0].data());
                for (int6...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `column_name`

```
                {
                    knn_expr->column_expr.column_name.emplace_back("col1");
                    knn_expr->column_expr.__isset.column...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `column_vectors`

```
            {
                auto select_result = (const infinity::RowID *)(ret.column_fields[0].column_vectors[0].data());
                for (int6...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;
import statement_common;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `const`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `contains`

```
                for (size_t i = 0; i < result.size(); ++i) {
                    if (i < 1 and ground_truth_1.contains(result[i])) {
                 ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `correct_1`

```
        {
            size_t correct_1 = 0, correct_10 = 0, correct_100 = 0;
            for (size_t query_idx = 0; query_idx < query_count; ++query_i...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `correct_10`

```
        {
            size_t correct_1 = 0, correct_10 = 0, correct_100 = 0;
            for (size_t query_idx = 0; query_idx < query_count; ++query_i...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `correct_100`

```
        {
            size_t correct_1 = 0, correct_10 = 0, correct_100 = 0;
            for (size_t query_idx = 0; query_idx < query_count; ++query_i...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `cost`

```

        results.push_back(fmt::format("Total cost: {}", profiler.ElapsedToString(1000)));
        {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `cout`

```
    if (!in.is_open()) {
        std::cout << "open file error" << std::endl;
        exit(-1);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `cur`

```
    for (size_t i = 0; i < num; i++) {
        in.seekg(4, std::ios::cur);
        in.read((char *)(data.get() + i * dim), dim * 4);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## D

### `Disconnect`

```
        req.session_id = session_id;
        client->Disconnect(ret, req);
        transport->close();
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `data`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `db_name`

```
                req.__isset.session_id = true;
                req.db_name = "default_db";
                req.__isset.db_name = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `default_db`

```
                req.__isset.session_id = true;
                req.db_name = "default_db";
                req.__isset.db_name = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `dim`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `dimension`

```
    size_t query_count;
    int64_t dimension = 128;
    {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `distance_type`

```
                    knn_expr->__isset.embedding_data_type = true;
                    knn_expr->distance_type = KnnDistanceType::type::L2;
           ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `doesn`

```
    if (!infinity::VirtualStore::Exists(sift_query_path)) {
        std::cerr << "File: " << sift_query_path << " doesn't exist" << std::endl;
       ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## E

### `ElapsedToString`

```

        results.push_back(fmt::format("Total cost: {}", profiler.ElapsedToString(1000)));
        {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ElementFloat32`

```
                    knn_expr->__isset.embedding_data = true;
                    knn_expr->embedding_data_type = ElementType::type::ElementFloat32;
  ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ElementType`

```
                    knn_expr->__isset.embedding_data = true;
                    knn_expr->embedding_data_type = ElementType::type::ElementFloat32;
  ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `End`

```
        ParallelFor(0, query_count, thread_num, query_function);
        profiler.End();

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Exists`

```
    std::string sift_groundtruth_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_groundtruth.ivecs";
    if (!infinity::Virt...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `embedding_data`

```
                    knn_expr->__isset.column_expr = true;
                    auto &q = knn_expr->embedding_data.f32_array_value;
                    ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `embedding_data_type`

```
                    knn_expr->__isset.embedding_data = true;
                    knn_expr->embedding_data_type = ElementType::type::ElementFloat32;
  ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `emplace_back`

```
        size_t id_end = id_begin + avg_cnt + (threadId < extra_cnt);
        threads.emplace_back([id_begin, id_end, threadId, fn] { LoopFor(id_begin,...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `end`

```
    if (!in.is_open()) {
        std::cout << "open file error" << std::endl;
        exit(-1);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `endl`

```
    if (!in.is_open()) {
        std::cout << "open file error" << std::endl;
        exit(-1);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `error`

```
    if (!in.is_open()) {
        std::cout << "open file error" << std::endl;
        exit(-1);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `exist`

```
    if (!infinity::VirtualStore::Exists(sift_query_path)) {
        std::cerr << "File: " << sift_query_path << " doesn't exist" << std::endl;
       ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `exit`

```
        std::cout << "open file error" << std::endl;
        exit(-1);
    }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `extra_cnt`

```
    size_t avg_cnt = (end - start) / numThreads;
    size_t extra_cnt = (end - start) % numThreads;
    for (size_t id_begin = start, threadId = 0; th...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## F

### `File`

```
    if (!infinity::VirtualStore::Exists(sift_query_path)) {
        std::cerr << "File: " << sift_query_path << " doesn't exist" << std::endl;
       ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `FunctionExpr`

```
                {
                    expr.type.function_expr = std::make_shared<FunctionExpr>();
                    expr.type.function_expr->functio...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `f32_array_value`

```
                    knn_expr->__isset.column_expr = true;
                    auto &q = knn_expr->embedding_data.f32_array_value;
                    ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `filename`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `float`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `fmt`

```

        results.push_back(fmt::format("Total cost: {}", profiler.ElapsedToString(1000)));
        {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `format`

```

        results.push_back(fmt::format("Total cost: {}", profiler.ElapsedToString(1000)));
        {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `fstream`

```
#include <cassert>
#include <fstream>
#include <functional>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `function_expr`

```
                {
                    expr.type.function_expr = std::make_shared<FunctionExpr>();
                    expr.type.function_expr->functio...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `function_name`

```
                    expr.type.function_expr = std::make_shared<FunctionExpr>();
                    expr.type.function_expr->function_name = "row_id";...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `functional`

```
#include <fstream>
#include <functional>
#include <iostream>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `fvecs`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## G

### `GenericMatchExpr`

```
                }
                GenericMatchExpr generic_match_expr;
                generic_match_expr.__set_match_vector_expr(knn_expr);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `generic_match_expr`

```
                }
                GenericMatchExpr generic_match_expr;
                generic_match_expr.__set_match_vector_expr(knn_expr);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `get`

```
        in.seekg(4, std::ios::cur);
        in.read((char *)(data.get() + i * dim), dim * 4);
    }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ground_truth_1`

```

                auto &ground_truth_1 = ground_truth_sets_1[query_idx];
                auto &ground_truth_10 = ground_truth_sets_10[query_idx];
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ground_truth_10`

```
                auto &ground_truth_1 = ground_truth_sets_1[query_idx];
                auto &ground_truth_10 = ground_truth_sets_10[query_idx];
      ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ground_truth_100`

```
                auto &ground_truth_10 = ground_truth_sets_10[query_idx];
                auto &ground_truth_100 = ground_truth_sets_100[query_idx];
  ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ground_truth_sets_1`

```
    int64_t topk = 100;
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ground_truth_sets_10`

```
    int64_t topk = 100;
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ground_truth_sets_100`

```
    int64_t topk = 100;
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, ground_truth_sets_100;
    {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `gt_count`

```
        std::unique_ptr<int[]> gt;
        size_t gt_count;
        int gt_top_k;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `gt_top_k`

```
        size_t gt_count;
        int gt_top_k;
        {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## H

### `hardware_concurrency`

```
    if (numThreads <= 0) {
        numThreads = std::thread::hardware_concurrency();
    }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `InfinityClient`

```

struct InfinityClient {
    std::shared_ptr<TTransport> socket;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `InfinityService`

```

#include "InfinityService.h"
#include <cassert>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `InfinityServiceClient`

```
    std::shared_ptr<TProtocol> protocol;
    std::unique_ptr<InfinityServiceClient> client;
    int64_t session_id;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `InitParameter`

```
                    knn_expr->__isset.topn = true;
                    InitParameter init_param;
                    {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `id_begin`

```

inline void LoopFor(size_t id_begin, size_t id_end, size_t threadId, auto fn) {
    std::cout << "threadId = " << threadId << " [" << id_begin << ", ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `id_end`

```

inline void LoopFor(size_t id_begin, size_t id_end, size_t threadId, auto fn) {
    std::cout << "threadId = " << threadId << " [" << id_begin << ", ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ifstream`

```
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::binary);
    if (!in.is_...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `import`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `include`

```

#include "InfinityService.h"
#include <cassert>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `infinity`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `infinity_core`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `infinity_thrift_rpc`

```
using namespace apache::thrift::transport;
using namespace infinity_thrift_rpc;

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `init_param`

```
                    knn_expr->__isset.topn = true;
                    InitParameter init_param;
                    {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `inline`

```

inline void LoopFor(size_t id_begin, size_t id_end, size_t threadId, auto fn) {
    std::cout << "threadId = " << threadId << " [" << id_begin << ", ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `input`

```
    size_t ef = 100;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `insert`

```
                if (j < 1) {
                    ground_truth_sets_1[i].insert(x);
                }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `int`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `int64_t`

```
    std::unique_ptr<InfinityServiceClient> client;
    int64_t session_id;
    InfinityClient() {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `internal_types`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ios`

```
#include <functional>
#include <iostream>
#include <memory>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `iostream`

```
#include <functional>
#include <iostream>
#include <memory>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `is_open`

```
    std::ifstream in(filename, std::ios::binary);
    if (!in.is_open()) {
        std::cout << "open file error" << std::endl;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `isn`

```
        queries_ptr = load_data<float>(sift_query_path, query_count, dim);
        assert(dimension == dim || !"query vector dim isn't 128");
    }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `item`

```
    std::cout << ">>> Query Benchmark End <<<" << std::endl;
    for (const auto &item : results) {
        std::cout << item << std::endl;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ivecs`

```
    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_pa...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## J

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `KnnDistanceType`

```
                    knn_expr->__isset.embedding_data_type = true;
                    knn_expr->distance_type = KnnDistanceType::type::L2;
           ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `KnnExpr`

```
                req.__isset.select_list = true;
                auto knn_expr = std::make_shared<KnnExpr>();
                {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `knn_expr`

```
                req.__isset.select_list = true;
                auto knn_expr = std::make_shared<KnnExpr>();
                {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `LoopFor`

```

inline void LoopFor(size_t id_begin, size_t id_end, size_t threadId, auto fn) {
    std::cout << "threadId = " << threadId << " [" << id_begin << ", ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `load_data`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## M

### `main`

```

int main() {
    size_t thread_num = 1;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `make_shared`

```
                {
                    expr.type.function_expr = std::make_shared<FunctionExpr>();
                    expr.type.function_expr->functio...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `make_unique`

```
        protocol.reset(new TBinaryProtocol(transport));
        client = std::make_unique<InfinityServiceClient>(protocol);
        transport->open();
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `make_unique_for_overwrite`

```
    num = ((size_t)ss) / (dim + 1) / 4;
    auto data = std::make_unique_for_overwrite<T[]>(num * dim);

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `match_exprs`

```
                generic_match_expr.__set_match_vector_expr(knn_expr);
                req.search_expr.match_exprs.push_back(generic_match_expr);
     ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `means`

```
    size_t ef = 100;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `memory`

```
#include <iostream>
#include <memory>
#include <thread>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `move`

```
                }
                req.select_list.push_back(std::move(expr));
                req.__isset.select_list = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## N

### `Num`

```
    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << std...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `namespace`

```

using namespace apache::thrift;
using namespace apache::thrift::protocol;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `new`

```
    InfinityClient() {
        socket.reset(new TSocket("127.0.0.1", 23817));
        transport.reset(new TBufferedTransport(socket));
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `num`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `open`

```
        client = std::make_unique<InfinityServiceClient>(protocol);
        transport->open();
        CommonResponse response;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `opt_params`

```
                    }
                    knn_expr->opt_params.push_back(std::move(init_param));
                    knn_expr->__isset.opt_params = tr...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## P

### `ParallelFor`

```

inline void ParallelFor(size_t start, size_t end, size_t numThreads, auto fn) {
    if (numThreads <= 0) {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ParsedExpr`

```
                req.__isset.table_name = true;
                ParsedExpr expr;
                {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Please`

```
    size_t ef = 100;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `param_name`

```
                    {
                        init_param.param_name = "ef";
                        init_param.__isset.param_name = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `param_value`

```
                        init_param.__isset.param_name = true;
                        init_param.param_value = std::to_string(ef);
                   ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `profiler`

```
        };
        infinity::BaseProfiler profiler;
        profiler.Begin();
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `protocol`

```
#include <thread>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `push_back`

```
                }
                req.select_list.push_back(std::move(expr));
                req.__isset.select_list = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## Q

### `Query`

```

    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << st...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `queries`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `queries_ptr`

```
    }
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `query`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `query_count`

```
    std::unique_ptr<float[]> queries_ptr;
    size_t query_count;
    int64_t dimension = 128;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `query_function`

```
        }
        auto query_function = [ef, dimension, topk, queries, &query_results](size_t query_idx, InfinityClient &client, size_t threadId) {
  ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `query_idx`

```
        }
        auto query_function = [ef, dimension, topk, queries, &query_results](size_t query_idx, InfinityClient &client, size_t threadId) {
  ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `query_results`

```
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::vector<std::vector<uint64_t>> query_results(query_count);
      ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## R

### `RowID`

```
            {
                auto select_result = (const infinity::RowID *)(ret.column_fields[0].column_vectors[0].data());
                for (int6...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `read`

```
#include <memory>
#include <thread>
#include <thrift/protocol/TBinaryProtocol.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `req`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `request`

```
        CommonResponse response;
        ConnectRequest request;
        request.__set_client_version(32); // 0.6.5
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `reset`

```
    InfinityClient() {
        socket.reset(new TSocket("127.0.0.1", 23817));
        transport.reset(new TBufferedTransport(socket));
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `resize`

```
        }
        ground_truth_sets_1.resize(gt_count);
        ground_truth_sets_10.resize(gt_count);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `resources`

```
    size_t ef = 100;
    std::cout << "Please input thread_num, 0 means use all resources:" << std::endl;
    std::cin >> thread_num;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `response`

```
        transport->open();
        CommonResponse response;
        ConnectRequest request;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `result`

```

    std::vector<std::string> results;

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `results`

```

    std::vector<std::string> results;

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ret`

```
    ~InfinityClient() {
        CommonResponse ret;
        CommonRequest req;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `return`

```
    in.close();
    return data;
}
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `row_id`

```
                    expr.type.function_expr = std::make_shared<FunctionExpr>();
                    expr.type.function_expr->function_name = "row_id";...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `run`

```
    do {
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::vector<std::vector<uint64_t>> query_results(query_count...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Select`

```
        auto query_function = [ef, dimension, topk, queries, &query_results](size_t query_idx, InfinityClient &client, size_t threadId) {
            ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `SelectRequest`

```
        auto query_function = [ef, dimension, topk, queries, &query_results](size_t query_idx, InfinityClient &client, size_t threadId) {
            ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `SelectResponse`

```
            SelectRequest req;
            SelectResponse ret;
            {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Start`

```

    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << st...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `search`

```
    do {
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::vector<std::vector<uint64_t>> query_results(query_count...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `search_expr`

```
                generic_match_expr.__set_match_vector_expr(knn_expr);
                req.search_expr.match_exprs.push_back(generic_match_expr);
     ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `seekg`

```
    in.read((char *)&dim, 4);
    in.seekg(0, std::ios::end);
    auto ss = in.tellg();
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `select_list`

```
                }
                req.select_list.push_back(std::move(expr));
                req.__isset.select_list = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `select_result`

```
            {
                auto select_result = (const infinity::RowID *)(ret.column_fields[0].column_vectors[0].data());
                for (int6...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `session_id`

```
    std::unique_ptr<InfinityServiceClient> client;
    int64_t session_id;
    InfinityClient() {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `shared_ptr`

```
struct InfinityClient {
    std::shared_ptr<TTransport> socket;
    std::shared_ptr<TTransport> transport;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `sift_1m`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `sift_benchmark`

```
                req.__isset.db_name = true;
                req.table_name = "sift_benchmark";
                req.__isset.table_name = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `sift_groundtruth`

```
    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_pa...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `sift_groundtruth_path`

```
    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_pa...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `sift_query`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `sift_query_path`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `size`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `size_t`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `socket`

```
struct InfinityClient {
    std::shared_ptr<TTransport> socket;
    std::shared_ptr<TTransport> transport;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `src_ptr`

```
                    q.reserve(dimension);
                    auto src_ptr = queries + query_idx * dimension;
                    for (int64_t i = 0; ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `start`

```

inline void ParallelFor(size_t start, size_t end, size_t numThreads, auto fn) {
    if (numThreads <= 0) {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `statement_common`

```
import compilation_config;
import statement_common;
import internal_types;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `std`

```
struct InfinityClient {
    std::shared_ptr<TTransport> socket;
    std::shared_ptr<TTransport> transport;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `string`

```
template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
    std::ifstream in(filename, std::ios::bi...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `struct`

```

struct InfinityClient {
    std::shared_ptr<TTransport> socket;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## T

### `TBinaryProtocol`

```
#include <thread>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `TBufferedTransport`

```
        socket.reset(new TSocket("127.0.0.1", 23817));
        transport.reset(new TBufferedTransport(socket));
        protocol.reset(new TBinaryProt...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `TProtocol`

```
    std::shared_ptr<TTransport> transport;
    std::shared_ptr<TProtocol> protocol;
    std::unique_ptr<InfinityServiceClient> client;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `TSocket`

```
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `TTransport`

```
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
#include <unordered_set>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `TTransportUtils`

```
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
#include <unordered_set>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Times`

```
    std::cout << ">>> Query Benchmark Start <<<" << std::endl;
    std::cout << "std::thread Num: " << thread_num << ", Times: " << total_times << std...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `ToUint64`

```
                for (int64_t i = 0; i < topk; ++i) {
                    query_results[query_idx].push_back(select_result[i].ToUint64());
            ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `Total`

```

        results.push_back(fmt::format("Total cost: {}", profiler.ElapsedToString(1000)));
        {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `table_name`

```
                req.__isset.db_name = true;
                req.table_name = "sift_benchmark";
                req.__isset.table_name = true;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `tellg`

```
    in.seekg(0, std::ios::end);
    auto ss = in.tellg();
    num = ((size_t)ss) / (dim + 1) / 4;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `template`

```

template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `test_data_path`

```

    std::string sift_query_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_query.fvecs";
    std::string sift_groundtruth_p...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `thread`

```
#include <memory>
#include <thread>
#include <thrift/protocol/TBinaryProtocol.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `thread_num`

```
int main() {
    size_t thread_num = 1;
    size_t total_times = 1;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `threads`

```
    }
    std::vector<std::thread> threads;
    threads.reserve(numThreads);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `thrift`

```
#include <thread>
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `to_string`

```
                        init_param.__isset.param_name = true;
                        init_param.param_value = std::to_string(ef);
                   ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `topk`

```
    auto queries = queries_ptr.get();
    int64_t topk = 100;
    std::vector<std::unordered_set<int>> ground_truth_sets_1, ground_truth_sets_10, grou...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `topn`

```
                    knn_expr->__isset.distance_type = true;
                    knn_expr->topn = topk;
                    knn_expr->__isset.topn = tr...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `total_times`

```
    size_t thread_num = 1;
    size_t total_times = 1;
    size_t ef = 100;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `transport`

```
#include <thrift/protocol/TBinaryProtocol.h>
#include <thrift/transport/TSocket.h>
#include <thrift/transport/TTransportUtils.h>
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `true`

```
                req.session_id = client.session_id;
                req.__isset.session_id = true;
                req.db_name = "default_db";
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `type`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `typename`

```

template <typename T>
std::unique_ptr<T[]> load_data(const std::string &filename, size_t &num, int &dim) {
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `uint64_t`

```
        std::cout << "--- Start to run search benchmark: " << std::endl;
        std::vector<std::vector<uint64_t>> query_results(query_count);
      ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `unique_ptr`

```
    std::shared_ptr<TProtocol> protocol;
    std::unique_ptr<InfinityServiceClient> client;
    int64_t session_id;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `unordered_set`

```
#include <thrift/transport/TTransportUtils.h>
#include <unordered_set>

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `using`

```

using namespace apache::thrift;
using namespace apache::thrift::protocol;
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `VirtualStore`

```
    std::string sift_groundtruth_path = std::string(infinity::test_data_path()) + "/benchmark/sift_1m/sift_groundtruth.ivecs";
    if (!infinity::Virt...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `vector`

```
    }
    std::vector<std::thread> threads;
    threads.reserve(numThreads);
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `void`

```

inline void LoopFor(size_t id_begin, size_t id_end, size_t threadId, auto fn) {
    std::cout << "threadId = " << threadId << " [" << id_begin << ", ...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `while`

```
        }
    } while (--total_times);

```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](remote_query_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
