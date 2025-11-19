# Keywords Index: sparse_benchmark_util.h

**Source:** `benchmark/local_infinity/sparse/sparse_benchmark_util.h`
**Total Keywords:** 310

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Alpha`

```
        app_.add_option("--block_size", block_size_, "Block size")->required(false)->transform(CLI::Range(1, 256));
        app_.add_option("--alpha",...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `App`

```
    }
    file_handle->Append(&query_n, sizeof(query_n));
    file_handle->Append(&top_k, sizeof(top_k));
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Append`

```
    }
    file_handle->Append(&query_n, sizeof(query_n));
    file_handle->Append(&top_k, sizeof(top_k));
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Atomic`

```
    Vector<Pair<Vector<u32>, Vector<f32>>> res(query_n);
    Atomic<i64> query_idx = 0;
    Vector<std::thread> threads;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `add_option`

```

        app_.add_option("--mode", mode_type_, "Mode type")->required()->transform(CLI::CheckedTransformer(mode_type_map, CLI::ignore_case));
        ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `alpha`

```
        app_.add_option("--block_size", block_size_, "Block size")->required(false)->transform(CLI::Range(1, 256));
        app_.add_option("--alpha",...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `alpha_`

```
        app_.add_option("--block_size", block_size_, "Block size")->required(false)->transform(CLI::Range(1, 256));
        app_.add_option("--alpha",...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `app_`

```
public:
    BenchmarkOption() : app_("sparse benchmark") {}

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `argc`

```

    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `argv`

```

    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `auto`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `BMP`

```

struct BMPOption : public BenchmarkOption {
public:
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `BMPCompressType`

```
    void ParseInner(CLI::App &app_) override {
        Map<String, BMPCompressType> bmp_compress_type_map = {
            {"compress", BMPCompressType...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `BMPCompressTypeToString`

```

    String IndexName() const override { return fmt::format("bmp_block{}_{}_i{}", block_size_, BMPCompressTypeToString(type_), test_i_); }

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `BMPOption`

```

struct BMPOption : public BenchmarkOption {
public:
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `BenchmarkOption`

```

struct BenchmarkOption {
public:
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Beta`

```
        app_.add_option("--alpha", alpha_, "Alpha")->required(false)->transform(CLI::Range(0.0, 100.0));
        app_.add_option("--beta", beta_, "Bet...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Block`

```
        app_.add_option("--topk", topk_, "Topk")->required(false)->transform(CLI::Range(1, 1024));
        app_.add_option("--block_size", block_size_...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Budget`

```
        app_.add_option("--candidate_ratio", candidate_ratio_, "Candidate ratio")->required(false)->transform(CLI::Range(1.0, 100.0));
        app_.ad...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `base_full`

```
                if (!shuffled_) {
                    data_path_ /= "base_full.csr";
                    groundtruth_path_ /= "base_full.dev.gt";
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `base_full_shuffled`

```
                } else {
                    data_path_ /= "base_full_shuffled.csr";
                    groundtruth_path_ /= "base_full_shuffled.dev....
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `base_small`

```
                if (!shuffled_) {
                    data_path_ /= "base_small.csr";
                    groundtruth_path_ /= "base_small.dev.gt";
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `base_small_shuffled`

```
                } else {
                    data_path_ /= "base_small_shuffled.csr";
                    groundtruth_path_ /= "base_small_shuffled.de...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `begin`

```
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_de...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `benchmark`

```

namespace benchmark {

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `beta`

```
        app_.add_option("--alpha", alpha_, "Alpha")->required(false)->transform(CLI::Range(0.0, 100.0));
        app_.add_option("--beta", beta_, "Bet...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `beta_`

```
        app_.add_option("--alpha", alpha_, "Alpha")->required(false)->transform(CLI::Range(0.0, 100.0));
        app_.add_option("--beta", beta_, "Bet...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bf_`

```
    void ParseInner(CLI::App &app_) override {
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeVal...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bin`

```
                }
                index_save_path_ /= fmt::format("small_{}.bin", index_name);
                data_save_path_ /= "base_small_shuffled...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `block_size`

```
        app_.add_option("--topk", topk_, "Topk")->required(false)->transform(CLI::Range(1, 1024));
        app_.add_option("--block_size", block_size_...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `block_size_`

```
        app_.add_option("--topk", topk_, "Topk")->required(false)->transform(CLI::Range(1, 1024));
        app_.add_option("--block_size", block_size_...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bmp_block`

```

    String IndexName() const override { return fmt::format("bmp_block{}_{}_i{}", block_size_, BMPCompressTypeToString(type_), test_i_); }

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bmp_compress_type_map`

```
    void ParseInner(CLI::App &app_) override {
        Map<String, BMPCompressType> bmp_compress_type_map = {
            {"compress", BMPCompressType...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bmp_util`

```
import compilation_config;
import :bmp_util;
import :local_file_handle;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bool`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bp_reorder`

```
            ->transform(CLI::CheckedTransformer(bmp_compress_type_map, CLI::ignore_case));
        app_.add_option("--bp_reorder", bp_reorder_, "BP re...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `bp_reorder_`

```
            ->transform(CLI::CheckedTransformer(bmp_compress_type_map, CLI::ignore_case));
        app_.add_option("--bp_reorder", bp_reorder_, "BP re...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `break`

```
                if (query_i >= query_n) {
                    break;
                }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `brute`

```
    void ParseInner(CLI::App &app_) override {
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeVal...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `budget_ratio`

```
        app_.add_option("--candidate_ratio", candidate_ratio_, "Candidate ratio")->required(false)->transform(CLI::Range(1.0, 100.0));
        app_.ad...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `budget_ratio_`

```
        app_.add_option("--candidate_ratio", candidate_ratio_, "Candidate ratio")->required(false)->transform(CLI::Range(1.0, 100.0));
        app_.ad...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## C

### `CLI`

```

#include "CLI11.hpp"

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `CLI11`

```

#include "CLI11.hpp"

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Can`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Candidate`

```
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--can...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `CheckGroundtruth`

```

f32 CheckGroundtruth(i32 *gt_indices_list, f32 *gt_score_list, const Vector<Pair<Vector<u32>, Vector<f32>>> &results, u32 top_k) {
    u32 query_n = ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `CheckedTransformer`

```

        app_.add_option("--mode", mode_type_, "Mode type")->required()->transform(CLI::CheckedTransformer(mode_type_map, CLI::ignore_case));
        ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `candidate_ratio`

```
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--can...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `candidate_ratio_`

```
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--can...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `case`

```

        app_.add_option("--mode", mode_type_, "Mode type")->required()->transform(CLI::CheckedTransformer(mode_type_map, CLI::ignore_case));
        ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `char`

```

    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `class`

```

enum class ModeType : i8 {
    kImport,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `compilation_config`

```
import :sparse_util;
import compilation_config;
import :bmp_util;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `compress`

```
    void ParseInner(CLI::App &app_) override {
        Map<String, BMPCompressType> bmp_compress_type_map = {
            {"compress", BMPCompressType...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `const`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `contains`

```
        for (u32 j = 0; j < top_k; ++j) {
            if (indices_set.contains(gt_indices[j])) {
                ++recall_n;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `cout`

```
                if (kQueryLogInterval != 0 && query_i % kQueryLogInterval == 0) {
                    std::cout << fmt::format("Querying doc {}\n", qu...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `csr`

```
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir / "queries.dev.csr";
        data_path_ ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## D

### `DataSetType`

```

enum class DataSetType : u8 {
    kSmall,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Dataset`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `DecodeGroundtruth`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `DecodeSparseDataset`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `data`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `data_`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `data_path`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `data_path_`

```
        query_path_ = dataset_dir / "queries.dev.csr";
        data_path_ = dataset_dir;
        groundtruth_path_ = dataset_dir;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `data_save_path_`

```
        index_save_path_ = tmp_data_path();
        data_save_path_ = dataset_dir;
        groundtruth_save_path_ = dataset_dir;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `dataset`

```
                                               {"optimize", ModeType::kOptimize}};
        Map<String, DataSetType> dataset_type_map = {
            {...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `dataset_dir`

```
        String index_name = IndexName();
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `dataset_type_`

```
                                               {"optimize", ModeType::kOptimize}};
        Map<String, DataSetType> dataset_type_map = {
            {...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `dataset_type_map`

```
                                               {"optimize", ModeType::kOptimize}};
        Map<String, DataSetType> dataset_type_map = {
            {...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `default`

```
            }
            default: {
                UnrecoverableError(fmt::format("Unsupported dataset type: {}.", static_cast<u8>(dataset_type_)));
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `dev`

```
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_device()()));

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `doc`

```
                if (kQueryLogInterval != 0 && query_i % kQueryLogInterval == 0) {
                    std::cout << fmt::format("Querying doc {}\n", qu...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## E

### `Exit`

```

    int Exit(const CLI::ParseError &e) { return app_.exit(e); }

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `else`

```
                    groundtruth_path_ /= "base_small.dev.gt";
                } else {
                    data_path_ /= "base_small_shuffled.csr";
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `emplace_back`

```
    for (i32 thread_id = 0; thread_id < thread_n; ++thread_id) {
        threads.emplace_back([&]() {
            while (true) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `end`

```
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_de...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `enum`

```

enum class ModeType : i8 {
    kImport,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `exit`

```

    int Exit(const CLI::ParseError &e) { return app_.exit(e); }

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## F

### `FileAccessMode`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `FileSize`

```
    file_handle->Read(&top_k, sizeof(top_k));
    size_t file_size = file_handle->FileSize();
    if (file_size != sizeof(u32) * 2 + (sizeof(i32) + si...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `f32`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `false`

```
            ->transform(CLI::CheckedTransformer(dataset_type_map, CLI::ignore_case));
        app_.add_option("--shuffled", shuffled_, "Shuffled data"...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `fetch_add`

```
            while (true) {
                i64 query_i = query_idx.fetch_add(1);
                if (query_i >= query_n) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `file_handle`

```
import :bmp_util;
import :local_file_handle;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `file_size`

```
    file_handle->Read(&top_k, sizeof(top_k));
    size_t file_size = file_handle->FileSize();
    if (file_size != sizeof(u32) * 2 + (sizeof(i32) + si...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `float`

```
    size_t file_size = file_handle->FileSize();
    if (file_size != sizeof(u32) * 2 + (sizeof(i32) + sizeof(float)) * (query_n * top_k)) {
        Un...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `fmt`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `force`

```
    void ParseInner(CLI::App &app_) override {
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeVal...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `format`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `full`

```
            {"1M", DataSetType::k1M},
            {"full", DataSetType::kFull},
        };
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `full_`

```
                } else {
                    data_path_ /= "base_full_shuffled.csr";
                    groundtruth_path_ /= "base_full_shuffled.dev....
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `function`

```
       i64 query_n,
       std::function<Pair<std::vector<u32>, std::vector<f32>>(const SparseVecRef<f32, i32> &, u32)> search_fn) {
    Vector<Pair<V...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## G

### `Groundtruth`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `get`

```
        indptr[i + 1] = indptr[i] + mat.indptr_[idx[i] + 1] - mat.indptr_[idx[i]];
        std::copy(mat.indices_.get() + mat.indptr_[idx[i]], mat.ind...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `groundtruth`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `groundtruth_path`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `groundtruth_path_`

```
        data_path_ = dataset_dir;
        groundtruth_path_ = dataset_dir;
        index_save_path_ = tmp_data_path();
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `groundtruth_save_path_`

```
        data_save_path_ = dataset_dir;
        groundtruth_save_path_ = dataset_dir;
        switch (dataset_type_) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `gt_indices`

```

void PrintQuery(u32 query_id, const i32 *gt_indices, const f32 *gt_scores, u32 gt_size, const Vector<i32> &indices, const Vector<f32> &scores) {
    ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `gt_indices_list`

```

f32 CheckGroundtruth(i32 *gt_indices_list, f32 *gt_score_list, const Vector<Pair<Vector<u32>, Vector<f32>>> &results, u32 top_k) {
    u32 query_n = ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `gt_score`

```

void PrintQuery(u32 query_id, const i32 *gt_indices, const f32 *gt_scores, u32 gt_size, const Vector<i32> &indices, const Vector<f32> &scores) {
    ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `gt_score_list`

```

f32 CheckGroundtruth(i32 *gt_indices_list, f32 *gt_score_list, const Vector<Pair<Vector<u32>, Vector<f32>>> &results, u32 top_k) {
    u32 query_n = ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `gt_scores`

```

void PrintQuery(u32 query_id, const i32 *gt_indices, const f32 *gt_scores, u32 gt_size, const Vector<i32> &indices, const Vector<f32> &scores) {
    ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `gt_size`

```

void PrintQuery(u32 query_id, const i32 *gt_indices, const f32 *gt_scores, u32 gt_size, const Vector<i32> &indices, const Vector<f32> &scores) {
    ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## H

### `HashSet`

```
        // PrintQuery(i, gt_indices, gt_score, top_k, indices, scores);
        HashSet<u32> indices_set(indices.begin(), indices.end());
        for ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `hpp`

```

#include "CLI11.hpp"

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `IndexName`

```

        String index_name = IndexName();
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Invalid`

```
    if (file_size != sizeof(u32) * 2 + (sizeof(i32) + sizeof(float)) * (query_n * top_k)) {
        UnrecoverableError("Invalid groundtruth file forma...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `i32`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `i64`

```

    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `idx`

```
std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `ignore_case`

```

        app_.add_option("--mode", mode_type_, "Mode type")->required()->transform(CLI::CheckedTransformer(mode_type_map, CLI::ignore_case));
        ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `import`

```

import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `include`

```

#include "CLI11.hpp"

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `index_name`

```

        String index_name = IndexName();
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `index_save_path_`

```
        groundtruth_path_ = dataset_dir;
        index_save_path_ = tmp_data_path();
        data_save_path_ = dataset_dir;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `indices`

```
    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
    auto d...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `indices_`

```
        indptr[i + 1] = indptr[i] + mat.indptr_[idx[i] + 1] - mat.indptr_[idx[i]];
        std::copy(mat.indices_.get() + mat.indptr_[idx[i]], mat.ind...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `indices_set`

```
        // PrintQuery(i, gt_indices, gt_score, top_k, indices, scores);
        HashSet<u32> indices_set(indices.begin(), indices.end());
        for ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `indptr`

```

    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `indptr_`

```
    for (i64 i = 0; i < mat.nrow_; ++i) {
        indptr[i + 1] = indptr[i] + mat.indptr_[idx[i] + 1] - mat.indptr_[idx[i]];
        std::copy(mat.ind...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `infinity`

```
import :virtual_store;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `infinity_exception`

```
import :virtual_store;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `int`

```

const int kQueryLogInterval = 100;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `iota`

```
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_de...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## J

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `LinScanOption`

```

struct LinScanOption : public BenchmarkOption {
public:
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Load`

```
    }
    return SparseMatrix<f32, i32>::Load(*file_handle);
}
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `linscan_i`

```

    String IndexName() const override { return fmt::format("linscan_i{}", test_i_); }

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `local_file_handle`

```
import :bmp_util;
import :local_file_handle;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## M

### `Map`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Mode`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `ModeType`

```

enum class ModeType : i8 {
    kImport,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `make_unique`

```

    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `make_unique_for_overwrite`

```

    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `mat`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `means`

```
    mat.indptr_ = std::move(indptr);
    return idx; // idx[i] = j means original i row is shuffled to j row
}
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `meta`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `mode`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `mode_type_`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `mode_type_map`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `move`

```
    }
    mat.data_ = std::move(data);
    mat.indices_ = std::move(indices);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `mt19937`

```
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_device()()));

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `nnz_`

```
    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
    auto d...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `nrow_`

```
std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `nullptr`

```
    if (meta) {
        return {top_k, query_n, nullptr, nullptr};
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `number`

```
        app_.add_option("--shuffled", shuffled_, "Shuffled data")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## O

### `Open`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `open`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `optimize`

```
                                               {"shuffle", ModeType::kShuffle},
                                               {"optimize", ModeType::...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `original`

```
    mat.indptr_ = std::move(indptr);
    return idx; // idx[i] = j means original i row is shuffled to j row
}
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `override`

```
public:
    void ParseInner(CLI::App &app_) override {
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI:...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## P

### `Pair`

```

std::vector<Pair<std::vector<u32>, std::vector<f32>>>
Search(i32 thread_n,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Parse`

```

    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `ParseError`

```

    int Exit(const CLI::ParseError &e) { return app_.exit(e); }

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `ParseInner`

```
        app_.add_option("--thread_n", thread_n_, "std::thread number")->required(false)->transform(CLI::Range(1, 1024));
        ParseInner(app_);
   ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Path`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `PrintQuery`

```

void PrintQuery(u32 query_id, const i32 *gt_indices, const f32 *gt_scores, u32 gt_size, const Vector<i32> &indices, const Vector<f32> &scores) {
    ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `parse`

```
import :infinity_exception;
import :sparse_util;
import compilation_config;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `protected`

```

protected:
    CLI::App app_;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `public`

```
struct BenchmarkOption {
public:
    BenchmarkOption() : app_("sparse benchmark") {}
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## Q

### `Query`

```

const int kQueryLogInterval = 100;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Querying`

```
                if (kQueryLogInterval != 0 && query_i % kQueryLogInterval == 0) {
                    std::cout << fmt::format("Querying doc {}\n", qu...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `queries`

```
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir / "queries.dev.csr";
        data_path_ ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query`

```
    u32 top_k = 0;
    u32 query_n = 0;
    file_handle->Read(&query_n, sizeof(query_n));
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_i`

```
    Vector<Pair<Vector<u32>, Vector<f32>>> res(query_n);
    Atomic<i64> query_idx = 0;
    Vector<std::thread> threads;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_id`

```
    Vector<Pair<Vector<u32>, Vector<f32>>> res(query_n);
    Atomic<i64> query_idx = 0;
    Vector<std::thread> threads;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_idx`

```
    Vector<Pair<Vector<u32>, Vector<f32>>> res(query_n);
    Atomic<i64> query_idx = 0;
    Vector<std::thread> threads;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_mat`

```
Search(i32 thread_n,
       const SparseMatrix<f32, i32> &query_mat,
       u32 top_k,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_n`

```
    u32 top_k = 0;
    u32 query_n = 0;
    file_handle->Read(&query_n, sizeof(query_n));
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_n_`

```
        app_.add_option("--shuffled", shuffled_, "Shuffled data")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `query_path_`

```
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir / "queries.dev.csr";
        data_path_ ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## R

### `Range`

```
        app_.add_option("--query_n", query_n_, "Test query number")->required(false)->transform(CLI::TypeValidator<i64>());
        app_.add_option("-...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Read`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Result`

```
    std::cout << fmt::format("Query {}\n", query_id);
    std::cout << "Result:\n";
    for (u32 i = 0; i < gt_size; ++i) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `radio`

```
        app_.add_option("--candidate_ratio", candidate_ratio_, "Candidate ratio")->required(false)->transform(CLI::Range(1.0, 100.0));
        app_.ad...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `random_device`

```
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_device()()));

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `ratio`

```
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--can...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `raw`

```
            {"compress", BMPCompressType::kCompressed},
            {"raw", BMPCompressType::kRaw},
        };
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `reason`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `recall`

```

    size_t recall_n = 0;
    for (u32 i = 0; i < results.size(); ++i) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `recall_n`

```

    size_t recall_n = 0;
    for (u32 i = 0; i < results.size(); ++i) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `reorder`

```
            ->transform(CLI::CheckedTransformer(bmp_compress_type_map, CLI::ignore_case));
        app_.add_option("--bp_reorder", bp_reorder_, "BP re...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `results`

```

f32 CheckGroundtruth(i32 *gt_indices_list, f32 *gt_score_list, const Vector<Pair<Vector<u32>, Vector<f32>>> &results, u32 top_k) {
    u32 query_n = ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `return`

```
    }
    return SparseMatrix<f32, i32>::Load(*file_handle);
}
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `row`

```
std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## S

### `Save`

```

void SaveSparseMatrix(const SparseMatrix<f32, i32> &mat, const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.strin...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `SaveGroundtruth`

```

void SaveGroundtruth(u32 top_k, u32 query_n, const i32 *indices, const f32 *scores, const Path &groundtruth_path) {
    auto [file_handle, status] = ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `SaveSparseMatrix`

```

void SaveSparseMatrix(const SparseMatrix<f32, i32> &mat, const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.strin...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Search`

```
std::vector<Pair<std::vector<u32>, std::vector<f32>>>
Search(i32 thread_n,
       const SparseMatrix<f32, i32> &query_mat,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `ShuffleSparseMatrix`

```

std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Shuffled`

```
            ->transform(CLI::CheckedTransformer(dataset_type_map, CLI::ignore_case));
        app_.add_option("--shuffled", shuffled_, "Shuffled data"...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `SparseMatrix`

```

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAcces...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `SparseVecRef`

```
       i64 query_n,
       std::function<Pair<std::vector<u32>, std::vector<f32>>(const SparseVecRef<f32, i32> &, u32)> search_fn) {
    Vector<Pair<V...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `String`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `scores`

```
    file_handle->Read(indices.get(), sizeof(i32) * query_n * top_k);
    auto scores = std::make_unique<f32[]>(query_n * top_k);
    file_handle->Read...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `search`

```
       i64 query_n,
       std::function<Pair<std::vector<u32>, std::vector<f32>>(const SparseVecRef<f32, i32> &, u32)> search_fn) {
    Vector<Pair<V...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `search_fn`

```
       i64 query_n,
       std::function<Pair<std::vector<u32>, std::vector<f32>>(const SparseVecRef<f32, i32> &, u32)> search_fn) {
    Vector<Pair<V...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `shuffle`

```
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_device()()));

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `shuffled`

```
    mat.indptr_ = std::move(indptr);
    return idx; // idx[i] = j means original i row is shuffled to j row
}
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `shuffled_`

```
            ->transform(CLI::CheckedTransformer(dataset_type_map, CLI::ignore_case));
        app_.add_option("--shuffled", shuffled_, "Shuffled data"...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `size`

```

std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `size_t`

```

std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `sizeof`

```
    u32 query_n = 0;
    file_handle->Read(&query_n, sizeof(query_n));
    file_handle->Read(&top_k, sizeof(top_k));
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `small`

```
        Map<String, DataSetType> dataset_type_map = {
            {"small", DataSetType::kSmall},
            {"1M", DataSetType::k1M},
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `small_`

```
                } else {
                    data_path_ /= "base_small_shuffled.csr";
                    groundtruth_path_ /= "base_small_shuffled.de...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `sparse`

```
import :infinity_exception;
import :sparse_util;
import compilation_config;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `sparse_util`

```
import :infinity_exception;
import :sparse_util;
import compilation_config;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `splade`

```
        String index_name = IndexName();
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `static_cast`

```
    }
    f32 recall = static_cast<f32>(recall_n) / (query_n * top_k);
    return recall;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `status`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `std`

```

std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `string`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `struct`

```

struct BenchmarkOption {
public:
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `switch`

```
        groundtruth_save_path_ = dataset_dir;
        switch (dataset_type_) {
            case DataSetType::kSmall: {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## T

### `Test`

```
        app_.add_option("--shuffled", shuffled_, "Shuffled data")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Topk`

```
        app_.add_option("--bp_reorder", bp_reorder_, "BP reorder")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("-...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Tuple`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `TypeValidator`

```
            ->transform(CLI::CheckedTransformer(dataset_type_map, CLI::ignore_case));
        app_.add_option("--shuffled", shuffled_, "Shuffled data"...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `test_data_path`

```
        String index_name = IndexName();
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `test_i_`

```
    i32 thread_n_ = 1;
    i32 test_i_ = 0;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :infinity_exception;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `thread`

```
std::vector<Pair<std::vector<u32>, std::vector<f32>>>
Search(i32 thread_n,
       const SparseMatrix<f32, i32> &query_mat,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `thread_id`

```
    Vector<std::thread> threads;
    for (i32 thread_id = 0; thread_id < thread_n; ++thread_id) {
        threads.emplace_back([&]() {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `thread_n`

```
std::vector<Pair<std::vector<u32>, std::vector<f32>>>
Search(i32 thread_n,
       const SparseMatrix<f32, i32> &query_mat,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `thread_n_`

```
        app_.add_option("--query_n", query_n_, "Test query number")->required(false)->transform(CLI::TypeValidator<i64>());
        app_.add_option("-...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `threads`

```
    Atomic<i64> query_idx = 0;
    Vector<std::thread> threads;
    for (i32 thread_id = 0; thread_id < thread_n; ++thread_id) {
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `tmp_data_path`

```
        groundtruth_path_ = dataset_dir;
        index_save_path_ = tmp_data_path();
        data_save_path_ = dataset_dir;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `top_k`

```

    u32 top_k = 0;
    u32 query_n = 0;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `topk`

```
        app_.add_option("--bp_reorder", bp_reorder_, "BP reorder")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("-...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `topk_`

```
        app_.add_option("--bp_reorder", bp_reorder_, "BP reorder")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("-...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `transform`

```

        app_.add_option("--mode", mode_type_, "Mode type")->required()->transform(CLI::CheckedTransformer(mode_type_map, CLI::ignore_case));
        ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `true`

```
        threads.emplace_back([&]() {
            while (true) {
                i64 query_i = query_idx.fetch_add(1);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `type`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `type_`

```
    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                               ...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Unsupported`

```
            default: {
                UnrecoverableError(fmt::format("Unsupported dataset type: {}.", static_cast<u8>(dataset_type_)));
            }
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Use`

```
    void ParseInner(CLI::App &app_) override {
        app_.add_option("--bf", bf_, "Use brute force search")->required(false)->transform(CLI::TypeVal...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `u32`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `unique_ptr`

```

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, s...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## V

### `Vector`

```
       std::function<Pair<std::vector<u32>, std::vector<f32>>(const SparseVecRef<f32, i32> &, u32)> search_fn) {
    Vector<Pair<Vector<u32>, Vector<f...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `VirtualStore`

```
SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccess...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `vector`

```

std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `virtual`

```

import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `virtual_store`

```

import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `void`

```

void SaveSparseMatrix(const SparseMatrix<f32, i32> &mat, const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.strin...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `while`

```
        threads.emplace_back([&]() {
            while (true) {
                i64 query_i = query_idx.fetch_add(1);
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_util_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
