# Keywords Index: hnsw_benchmark.cpp

**Source:** `benchmark/local_infinity/knn/hnsw_benchmark.cpp`
**Total Keywords:** 337

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `App`

```
private:
    CLI::App app_;
};
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `add_option`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `alpha`

```

        float alpha = 1.0;
        hnsw->distance().SetLSGParam(alpha, avg.get());
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `app_`

```
public:
    BenchmarkOption() : app_("hnsw_benchmark") {}

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `argc`

```

    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `argv`

```

    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `assert`

```
#include "hnsw_benchmark_util.h"
#include <cassert>

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `atomic`

```
        std::vector<std::thread> query_threads;
        std::atomic<i32> cur_i = 0;
        for (size_t i = 0; i < option.thread_n_; ++i) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `auto`

```
std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<flo...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `avg`

```
std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<flo...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BUILD`

```
enum class ModeType : i8 {
    BUILD,
    QUERY,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BaseProfiler`

```
void Build(const BenchmarkOption &option) {
    BaseProfiler profiler;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Begin`

```

    profiler.Begin();
    auto hnsw = HnswT::Make(option.chunk_size_, option.max_chunk_num_, base_dim, option.M_, option.ef_construction_);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BenchmarkOption`

```

struct BenchmarkOption {
public:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BenchmarkType`

```

enum class BenchmarkType : i8 {
    SIFT,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BenchmarkTypeToString`

```

std::string BenchmarkTypeToString(BenchmarkType benchmark_type) {
    switch (benchmark_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Build`

```

enum class BuildType : i8 {
    PLAIN,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BuildType`

```

enum class BuildType : i8 {
    PLAIN,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `BuildTypeToString`

```

std::string BuildTypeToString(BuildType build_type) {
    switch (build_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `base_data`

```

    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `base_dim`

```

    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `base_id`

```
        for (size_t i = 0; i < pairs.size(); ++i) {
            const auto &base_id = pairs[i].second;
            const auto &base_vec = base_data.ge...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `base_num`

```

    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `base_path_`

```
            case BenchmarkType::SIFT: {
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "tes...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `base_vec`

```
            const auto &base_id = pairs[i].second;
            const auto &base_vec = base_data.get() + base_id * base_dim;
            pairs[i].first...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `begin`

```
            }
            std::sort(distances.begin(), distances.end());
            avg[i] = 0;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `benchmark`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `benchmark_type`

```

std::string BenchmarkTypeToString(BenchmarkType benchmark_type) {
    switch (benchmark_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `benchmark_type_`

```
                                                    {"crabitq", ModeType::CompressRabitq}};
        std::map<std::string, BenchmarkType> benchmark_typ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `benchmark_type_map`

```
                                                    {"crabitq", ModeType::CompressRabitq}};
        std::map<std::string, BenchmarkType> benchmark_typ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `bin`

```
        }
        index_save_path_ = index_dir_ / fmt::format("{}.bin", index_name);
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `break`

```
                groundtruth_path_ = "test/data/benchmark/sift_1m/sift_groundtruth.ivecs";
                break;
            }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `bucket_num`

```
    size_t bucket_size = std::max(kBuildBucketSize, base_num / option.thread_n_);
    size_t bucket_num = (base_num - 1) / bucket_size + 1;
    assert...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `bucket_size`

```
    const size_t kBuildBucketSize = 1024;
    size_t bucket_size = std::max(kBuildBucketSize, base_num / option.thread_n_);
    size_t bucket_num = (b...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `build`

```

std::string BuildTypeToString(BuildType build_type) {
    switch (build_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `build_threads`

```

    std::vector<std::thread> build_threads;
    const size_t kBuildBucketSize = 1024;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `build_type`

```

std::string BuildTypeToString(BuildType build_type) {
    switch (build_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `build_type_`

```
        std::map<std::string, BenchmarkType> benchmark_type_map = {{"sift", BenchmarkType::SIFT}, {"gist", BenchmarkType::GIST}};
        std::map<std...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `build_type_map`

```
        std::map<std::string, BenchmarkType> benchmark_type_map = {{"sift", BenchmarkType::SIFT}, {"gist", BenchmarkType::GIST}};
        std::map<std...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## C

### `CLI`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `CheckedTransformer`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Compress`

```
    QUERY,
    CompressLVQ,
    CompressRabitq,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `CompressLVQ`

```
    QUERY,
    CompressLVQ,
    CompressRabitq,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `CompressRabitq`

```
    CompressLVQ,
    CompressRabitq,
};
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `CompressToLVQ`

```
    Rabitq,
    CompressToLVQ,
    CompressToRabitq,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `CompressToRabitq`

```
    CompressToLVQ,
    CompressToRabitq,
    LSGBuild,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `cal_recall`

```
    };
    auto cal_recall = [&]() -> float {
        i32 correct = 0;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `case`

```
    switch (benchmark_type) {
        case BenchmarkType::SIFT:
            return "sift";
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `cassert`

```
#include "hnsw_benchmark_util.h"
#include <cassert>

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `catch`

```
            app_.parse(argc, argv);
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `char`

```

    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `chunk`

```

        app_.add_option("--chunk_size", chunk_size_, "chunk size")->required(false);
        app_.add_option("--max_chunk_num", max_chunk_num_, "max ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `chunk_size`

```

        app_.add_option("--chunk_size", chunk_size_, "chunk size")->required(false);
        app_.add_option("--max_chunk_num", max_chunk_num_, "max ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `chunk_size_`

```

        app_.add_option("--chunk_size", chunk_size_, "chunk size")->required(false);
        app_.add_option("--max_chunk_num", max_chunk_num_, "max ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `class`

```

enum class ModeType : i8 {
    BUILD,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `clear`

```
    }
    build_threads.clear();

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `clvq`

```
        case BuildType::CompressToLVQ:
            return "clvq";
        case BuildType::CompressToRabitq:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `clvq_lsg`

```
        case BuildType::LSGCompressToLVQ:
            return "clvq_lsg";
        case BuildType::LSGRabitqBuild:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `compress`

```
        profiler.Begin();
        std::unique_ptr<HnswT2> hnsw_compress;
        if constexpr (std::is_same_v<HnswT2, HnswLVQ>) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `const`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `constexpr`

```
    std::unique_ptr<float[]> avg;
    if constexpr (std::is_same_v<HnswT, HnswLSG> || std::is_same_v<HnswT, HnswLVQLSG> || std::is_same_v<HnswT, HnswR...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `construction`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `contains`

```
            for (size_t j = 0; j < results[i].size(); ++j) {
                if (gt_set.contains(results[i][j])) {
                    correct++;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `correct`

```
    auto cal_recall = [&]() -> float {
        i32 correct = 0;
        for (size_t i = 0; i < query_num; ++i) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `cout`

```
            if (i % 1000 == 0) {
                std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
            }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `crabitq`

```
        case BuildType::CompressToRabitq:
            return "crabitq";
        case BuildType::LSGBuild:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `crabitq_lsg`

```
        case BuildType::LSGCompressToRabitq:
            return "crabitq_lsg";
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `cur_i`

```
        std::vector<std::thread> query_threads;
        std::atomic<i32> cur_i = 0;
        for (size_t i = 0; i < option.thread_n_; ++i) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## D

### `DecodeFvecsDataset`

```

    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `DenseVectorIter`

```

    DenseVectorIter<float, LabelT> iter(base_data.get(), base_dim, base_num);
    hnsw->StoreData(iter);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `data`

```
            case BenchmarkType::SIFT: {
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "tes...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError("Unsupport compress type");
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `diff`

```
                for (size_t k = 0; k < dim; ++k) {
                    float diff = v[k] - v2[k];
                    distance += diff * diff;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `dim`

```

std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<fl...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `distance`

```
    auto task = [&](size_t start_i, size_t end_i) {
        std::vector<float> distances(sample_num);
        for (size_t i = start_i; i < end_i; ++i)...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `distances`

```
    auto task = [&](size_t start_i, size_t end_i) {
        std::vector<float> distances(sample_num);
        for (size_t i = start_i; i < end_i; ++i)...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## E

### `Elapsed`

```
    profiler.End();
    std::cout << "Build time: " << profiler.ElapsedToString(10) << std::endl;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ElapsedToString`

```
    profiler.End();
    std::cout << "Build time: " << profiler.ElapsedToString(10) << std::endl;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `End`

```

    profiler.End();
    std::cout << "Build time: " << profiler.ElapsedToString(10) << std::endl;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ef_`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ef_construction`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ef_construction_`

```
        app_.add_option("--M", M_, "M")->required(false);
        app_.add_option("--ef_construction", ef_construction_, "ef construction")->required(...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `efsearch`

```
            float recall = cal_recall();
            std::cout << fmt::format("efsearch={},QPS={:.2f},Recall@{}={:.4f}", ef, QPS, query_topk, recall) ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `else`

```
        save(hnsw);
    } else {
        profiler.Begin();
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `emplace_back`

```
        size_t end_i = std::min(start_i + task_size, vec_num);
        threads.emplace_back(task, start_i, end_i);
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `end`

```
    }
    auto task = [&](size_t start_i, size_t end_i) {
        std::vector<float> distances(sample_num);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `end_i`

```
    }
    auto task = [&](size_t start_i, size_t end_i) {
        std::vector<float> distances(sample_num);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `endl`

```
            if (i % 1000 == 0) {
                std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
            }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `enum`

```

enum class ModeType : i8 {
    BUILD,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `exists`

```
        } else {
            UnrecoverableError("Compress failed: Compress Type not exists!");
        }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## F

### `FileAccessMode`

```
    auto save = [&](auto &hnsw) {
        auto [index_file, index_status] = VirtualStore::Open(option.index_save_path_.string(), FileAccessMode::kWrit...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `failed`

```
        } else {
            UnrecoverableError("Compress failed: Compress Type not exists!");
        }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `false`

```
        app_.add_option("--build_type", build_type_, "build type")->required()->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `fetch_add`

```
                size_t i;
                while ((i = cur_i.fetch_add(1)) < query_num) {
                    const float *query = query_data.get() + i...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `filesystem`

```
public:
    std::filesystem::path base_path_;
    std::filesystem::path query_path_;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `first`

```
            const auto &base_vec = base_data.get() + base_id * base_dim;
            pairs[i].first = l2_distance(query_vec, base_vec, base_dim);
    ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `float`

```
using LabelT = u32;
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `fmt`

```
    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `format`

```
    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `fvecs`

```
            case BenchmarkType::SIFT: {
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "tes...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## G

### `GIST`

```
    SIFT,
    GIST,
};
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `GetAvgBF`

```

std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<fl...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `GetSIMD_FUNCTIONS`

```
    auto rerank = [&](const float *query_vec, std::vector<std::pair<float, LabelT>> &pairs) -> void {
        auto l2_distance = GetSIMD_FUNCTIONS().L...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `get`

```
        size_t ls_k = 10;
        avg = GetAvgBF(base_num, base_dim, base_data.get(), ls_k, sample_num);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gist`

```
        case BenchmarkType::GIST:
            return "gist";
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gist_1m`

```
            case BenchmarkType::GIST: {
                base_path_ = "./test/data/benchmark/gist_1m/gist_base.fvecs";
                query_path_ = "....
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gist_base`

```
            case BenchmarkType::GIST: {
                base_path_ = "./test/data/benchmark/gist_1m/gist_base.fvecs";
                query_path_ = "....
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gist_groundtruth`

```
                query_path_ = "./test/data/benchmark/gist_1m/gist_query.fvecs";
                groundtruth_path_ = "./test/data/benchmark/gist_1m/gis...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gist_query`

```
                base_path_ = "./test/data/benchmark/gist_1m/gist_base.fvecs";
                query_path_ = "./test/data/benchmark/gist_1m/gist_query....
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `groundtruth_path_`

```
                query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
                groundtruth_path_ = "test/data/benchmark/sift_1m/sift_gr...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gt_data`

```
    auto [query_num, query_dim, query_data] = benchmark::DecodeFvecsDataset<float>(option.query_path_);
    auto [gt_num, topk, gt_data] = benchmark::...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gt_num`

```
    auto [query_num, query_dim, query_data] = benchmark::DecodeFvecsDataset<float>(option.query_path_);
    auto [gt_num, topk, gt_data] = benchmark::...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `gt_set`

```
        for (size_t i = 0; i < query_num; ++i) {
            std::unordered_set<LabelT> gt_set(gt_data.get() + i * topk, gt_data.get() + i * topk + qu...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## H

### `Hnsw`

```
using LabelT = u32;
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswLSG`

```
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
using HnswLVQ = KnnHnsw<L...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswLVQ`

```
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
using HnswLVQ = KnnHnsw<LVQL2VecStoreType<float, i8>, LabelT>;
using HnswLVQLSG = K...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswLVQLSG`

```
using HnswLVQ = KnnHnsw<LVQL2VecStoreType<float, i8>, LabelT>;
using HnswLVQLSG = KnnHnsw<LVQL2VecStoreType<float, i8, true>, LabelT>;
using HnswRabit...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswRabitq`

```
using HnswLVQLSG = KnnHnsw<LVQL2VecStoreType<float, i8, true>, LabelT>;
using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
using HnswRab...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswRabitqLSG`

```
using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
using HnswRabitqLSG = KnnHnsw<RabitqL2VecStoreType<float, true>, LabelT>;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswT`

```

template <typename HnswT, typename HnswT2>
void Build(const BenchmarkOption &option) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `HnswT2`

```

template <typename HnswT, typename HnswT2>
void Build(const BenchmarkOption &option) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `hardware_concurrency`

```
    BuildType build_type_;
    size_t thread_n_ = std::thread::hardware_concurrency();

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `hnsw`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `hnsw_`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `hnsw_benchmark`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `hnsw_benchmark_util`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `hnsw_compress`

```
        profiler.Begin();
        std::unique_ptr<HnswT2> hnsw_compress;
        if constexpr (std::is_same_v<HnswT2, HnswLVQ>) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `IndexName`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `i32`

```
    auto [query_num, query_dim, query_data] = benchmark::DecodeFvecsDataset<float>(option.query_path_);
    auto [gt_num, topk, gt_data] = benchmark::...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ignore_case`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `import`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `include`

```

#include "hnsw_benchmark_util.h"
#include <cassert>
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_dir_`

```
        }
        index_save_path_ = index_dir_ / fmt::format("{}.bin", index_name);
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_file`

```
    auto save = [&](auto &hnsw) {
        auto [index_file, index_status] = VirtualStore::Open(option.index_save_path_.string(), FileAccessMode::kWrit...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_file_compress`

```
    }
    auto [index_file_compress, index_status_compress] = VirtualStore::Open(new_index_save_path.string(), FileAccessMode::kWrite);
    if (!index...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_name`

```
    void ParseInner() {
        std::string index_name = IndexName(benchmark_type_, build_type_, M_, ef_construction_);
        switch (benchmark_type...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_save_path_`

```
        }
        index_save_path_ = index_dir_ / fmt::format("{}.bin", index_name);
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_status`

```
    auto save = [&](auto &hnsw) {
        auto [index_file, index_status] = VirtualStore::Open(option.index_save_path_.string(), FileAccessMode::kWrit...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `index_status_compress`

```
    }
    auto [index_file_compress, index_status_compress] = VirtualStore::Open(new_index_save_path.string(), FileAccessMode::kWrite);
    if (!index...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `infinity`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `infinity_core`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `int`

```

    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `is_same_v`

```
    std::unique_ptr<float[]> avg;
    if constexpr (std::is_same_v<HnswT, HnswLSG> || std::is_same_v<HnswT, HnswLVQLSG> || std::is_same_v<HnswT, HnswR...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `iter`

```

    DenseVectorIter<float, LabelT> iter(base_data.get(), base_dim, base_num);
    hnsw->StoreData(iter);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ivecs`

```
                query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
                groundtruth_path_ = "test/data/benchmark/sift_1m/sift_gr...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## J

### `join`

```
    for (auto &thread : threads) {
        thread.join();
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `KnnHnsw`

```
using LabelT = u32;
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `KnnSearchOption`

```
    };
    auto test = [&](const KnnSearchOption &search_option) -> float {
        profiler.Begin();
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `KnnSearchSorted`

```
                    const float *query = query_data.get() + i * query_dim;
                    std::vector<std::pair<float, LabelT>> pairs = hnsw->Knn...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## L

### `L2Distance_func_ptr_`

```
    auto rerank = [&](const float *query_vec, std::vector<std::pair<float, LabelT>> &pairs) -> void {
        auto l2_distance = GetSIMD_FUNCTIONS().L...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LSGBuild`

```
    CompressToRabitq,
    LSGBuild,
    LSGLVQBuild,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LSGCompressToLVQ`

```
    LSGLVQBuild,
    LSGCompressToLVQ,
    LSGRabitqBuild,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LSGCompressToRabitq`

```
    LSGRabitqBuild,
    LSGCompressToRabitq
};
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LSGLVQBuild`

```
    LSGBuild,
    LSGLVQBuild,
    LSGCompressToLVQ,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LSGRabitqBuild`

```
    LSGCompressToLVQ,
    LSGRabitqBuild,
    LSGCompressToRabitq
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LVQ`

```
    QUERY,
    CompressLVQ,
    CompressRabitq,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LVQL2VecStoreType`

```
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
using HnswLVQ = KnnHnsw<LVQL2VecStoreType<float, i8>, LabelT>;
using HnswLVQLSG = K...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `LabelT`

```

using LabelT = u32;
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Load`

```

    auto hnsw = HnswT::Load(*index_file);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `l2_distance`

```
    auto rerank = [&](const float *query_vec, std::vector<std::pair<float, LabelT>> &pairs) -> void {
        auto l2_distance = GetSIMD_FUNCTIONS().L...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ls_k`

```

std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<fl...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `lsg`

```
        case BuildType::LSGBuild:
            return "lsg";
        case BuildType::LSGLVQBuild:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `lsg_k`

```

        app_.add_option("--lsg_k", lsg_k_, "lsg k")->required(false);
        app_.add_option("--topk", query_topk_, "topk")->required(false);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `lsg_k_`

```

        app_.add_option("--lsg_k", lsg_k_, "lsg k")->required(false);
        app_.add_option("--topk", query_topk_, "topk")->required(false);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `lvq`

```
        case BuildType::LVQ:
            return "lvq";
        case BuildType::Rabitq:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `lvq_lsg`

```
        case BuildType::LSGLVQBuild:
            return "lvq_lsg";
        case BuildType::LSGCompressToLVQ:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## M

### `Make`

```
    profiler.Begin();
    auto hnsw = HnswT::Make(option.chunk_size_, option.max_chunk_num_, base_dim, option.M_, option.ef_construction_);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ModeType`

```

enum class ModeType : i8 {
    BUILD,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `main`

```

int main(int argc, char *argv[]) {
    BenchmarkOption option;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `make_unique`

```
std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<flo...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `map`

```
    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
                             ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `max`

```
        app_.add_option("--chunk_size", chunk_size_, "chunk size")->required(false);
        app_.add_option("--max_chunk_num", max_chunk_num_, "max c...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `max_chunk_num`

```
        app_.add_option("--chunk_size", chunk_size_, "chunk size")->required(false);
        app_.add_option("--max_chunk_num", max_chunk_num_, "max c...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `max_chunk_num_`

```
        app_.add_option("--chunk_size", chunk_size_, "chunk size")->required(false);
        app_.add_option("--max_chunk_num", max_chunk_num_, "max c...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `message`

```
        if (!index_status.ok()) {
            UnrecoverableError(index_status.message());
        }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `min`

```
        size_t start_i = i * task_size;
        size_t end_i = std::min(start_i + task_size, vec_num);
        threads.emplace_back(task, start_i, end...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `mode`

```
    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
                             ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `mode_map`

```
    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
                             ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `mode_type_`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `move`

```
        if constexpr (std::is_same_v<HnswT2, HnswLVQ>) {
            hnsw_compress = std::move(*hnsw).CompressToLVQ();
        } else if (std::is_same...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `new_index_name`

```

    std::string new_index_name;
    if constexpr (std::is_same_v<HnswT, Hnsw>) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `new_index_save_path`

```
    }
    std::filesystem::path new_index_save_path = option.index_dir_ / fmt::format("{}.bin", new_index_name);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `number`

```
        app_.add_option("--build_type", build_type_, "build type")->required()->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## O

### `Open`

```
    auto save = [&](auto &hnsw) {
        auto [index_file, index_status] = VirtualStore::Open(option.index_save_path_.string(), FileAccessMode::kWrit...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `only`

```
    if (option.build_type_ != BuildType::PLAIN && option.build_type_ != BuildType::LSGBuild) {
        UnrecoverableError("Compress only support plain...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `option`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## P

### `PLAIN`

```
enum class BuildType : i8 {
    PLAIN,
    LVQ,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Parse`

```

    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ParseError`

```
            app_.parse(argc, argv);
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `ParseInner`

```
        }
        ParseInner();
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `PlainL2VecStoreType`

```
using LabelT = u32;
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `pair`

```
    std::vector<std::vector<LabelT>> results(query_num, std::vector<LabelT>(query_topk));
    auto rerank = [&](const float *query_vec, std::vector<st...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `pairs`

```
    std::vector<std::vector<LabelT>> results(query_num, std::vector<LabelT>(query_topk));
    auto rerank = [&](const float *query_vec, std::vector<st...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `parse`

```
        try {
            app_.parse(argc, argv);
        } catch (const CLI::ParseError &e) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `path`

```
            case BenchmarkType::SIFT: {
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "tes...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `plain`

```
        case BuildType::PLAIN:
            return "plain";
        case BuildType::LVQ:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `private`

```

private:
    CLI::App app_;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `profiler`

```
void Build(const BenchmarkOption &option) {
    BaseProfiler profiler;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `public`

```
struct BenchmarkOption {
public:
    BenchmarkOption() : app_("hnsw_benchmark") {}
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## Q

### `QPS`

```
            KnnSearchOption search_option{.ef_ = ef};
            float QPS = 0;
            for (size_t i = 0; i < option.test_n_; ++i) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `QUERY`

```
    BUILD,
    QUERY,
    CompressLVQ,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Query`

```
template <typename HnswT>
void Query(const BenchmarkOption &option) {
    BaseProfiler profiler;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query`

```
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
                                                    {"query", ModeType...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_data`

```
    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);
    auto [query_num, query_dim, query_data] = benc...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_dim`

```
    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);
    auto [query_num, query_dim, query_data] = benc...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_num`

```
    auto [base_num, base_dim, base_data] = benchmark::DecodeFvecsDataset<float>(option.base_path_);
    auto [query_num, query_dim, query_data] = benc...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_path_`

```
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "test/data/benchmark/sift_1m/sift_query.fvec...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_threads`

```
        profiler.Begin();
        std::vector<std::thread> query_threads;
        std::atomic<i32> cur_i = 0;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_topk`

```
        app_.add_option("--lsg_k", lsg_k_, "lsg k")->required(false);
        app_.add_option("--topk", query_topk_, "topk")->required(false);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_topk_`

```
        app_.add_option("--lsg_k", lsg_k_, "lsg k")->required(false);
        app_.add_option("--topk", query_topk_, "topk")->required(false);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `query_vec`

```
    std::vector<std::vector<LabelT>> results(query_num, std::vector<LabelT>(query_topk));
    auto rerank = [&](const float *query_vec, std::vector<st...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## R

### `Rabitq`

```
    CompressLVQ,
    CompressRabitq,
};
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `RabitqL2VecStoreType`

```
using HnswLVQLSG = KnnHnsw<LVQL2VecStoreType<float, i8, true>, LabelT>;
using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
using HnswRab...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Recall`

```
            float recall = cal_recall();
            std::cout << fmt::format("efsearch={},QPS={:.2f},Recall@{}={:.4f}", ef, QPS, query_topk, recall) ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `rabitq`

```
        case BuildType::Rabitq:
            return "rabitq";
        case BuildType::CompressToLVQ:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `rabitq_lsg`

```
        case BuildType::LSGRabitqBuild:
            return "rabitq_lsg";
        case BuildType::LSGCompressToRabitq:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `rand`

```
    for (size_t i = 0; i < sample_num; ++i) {
        sample_idx[i] = rand() % vec_num;
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `recall`

```
    };
    auto cal_recall = [&]() -> float {
        i32 correct = 0;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `rerank`

```
    std::vector<std::vector<LabelT>> results(query_num, std::vector<LabelT>(query_topk));
    auto rerank = [&](const float *query_vec, std::vector<st...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `reset`

```
    hnsw->StoreData(iter);
    base_data.reset();

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `result_n`

```
                    if (pairs.size() < query_topk) {
                        UnrecoverableError("result_n != topk");
                    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `results`

```
    }
    std::vector<std::vector<LabelT>> results(query_num, std::vector<LabelT>(query_topk));
    auto rerank = [&](const float *query_vec, std::vec...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `return`

```
        case BenchmarkType::SIFT:
            return "sift";
        case BenchmarkType::GIST:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## S

### `SIFT`

```
enum class BenchmarkType : i8 {
    SIFT,
    GIST,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Sample`

```
            if (i % 1000 == 0) {
                std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
            }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Save`

```
        }
        hnsw->Save(*index_file);
    };
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `SetLSGParam`

```
        float alpha = 1.0;
        hnsw->distance().SetLSGParam(alpha, avg.get());
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `StoreData`

```
    DenseVectorIter<float, LabelT> iter(base_data.get(), base_dim, base_num);
    hnsw->StoreData(iter);
    base_data.reset();
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sample_idx`

```
    auto avg = std::make_unique<float[]>(vec_num);
    std::vector<size_t> sample_idx(sample_num);
    for (size_t i = 0; i < sample_num; ++i) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sample_num`

```

std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<fl...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `save`

```
        }
        index_save_path_ = index_dir_ / fmt::format("{}.bin", index_name);
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `search_option`

```
    };
    auto test = [&](const KnnSearchOption &search_option) -> float {
        profiler.Begin();
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `second`

```
        for (size_t i = 0; i < pairs.size(); ++i) {
            const auto &base_id = pairs[i].second;
            const auto &base_vec = base_data.ge...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sift`

```
        case BenchmarkType::SIFT:
            return "sift";
        case BenchmarkType::GIST:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sift_1m`

```
            case BenchmarkType::SIFT: {
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "tes...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sift_base`

```
            case BenchmarkType::SIFT: {
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "tes...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sift_groundtruth`

```
                query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
                groundtruth_path_ = "test/data/benchmark/sift_1m/sift_gr...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sift_query`

```
                base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
                query_path_ = "test/data/benchmark/sift_1m/sift_query.fvec...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `size`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `size_t`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `sort`

```
            }
            std::sort(distances.begin(), distances.end());
            avg[i] = 0;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `start_i`

```
    }
    auto task = [&](size_t start_i, size_t end_i) {
        std::vector<float> distances(sample_num);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `static`

```

    static std::string IndexName(const BenchmarkType &benchmark_type, const BuildType &build_type, size_t M, size_t ef_construction) {
        return...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `std`

```

std::string BenchmarkTypeToString(BenchmarkType benchmark_type) {
    switch (benchmark_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `string`

```

std::string BenchmarkTypeToString(BenchmarkType benchmark_type) {
    switch (benchmark_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `struct`

```

struct BenchmarkOption {
public:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `support`

```
    if (option.build_type_ != BuildType::PLAIN && option.build_type_ != BuildType::LSGBuild) {
        UnrecoverableError("Compress only support plain...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `switch`

```
std::string BenchmarkTypeToString(BenchmarkType benchmark_type) {
    switch (benchmark_type) {
        case BenchmarkType::SIFT:
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## T

### `Type`

```

enum class ModeType : i8 {
    BUILD,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `task`

```
    }
    auto task = [&](size_t start_i, size_t end_i) {
        std::vector<float> distances(sample_num);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `task_size`

```
    size_t thread_num = 16;
    size_t task_size = (vec_num - 1) / thread_num + 1;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `template`

```

template <typename HnswT, typename HnswT2>
void Build(const BenchmarkOption &option) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `test`

```
        app_.add_option("--ef", ef_, "ef")->required(false);
        app_.add_option("--test_n", test_n_, "test n")->required(false);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `test_n`

```
        app_.add_option("--ef", ef_, "ef")->required(false);
        app_.add_option("--test_n", test_n_, "test n")->required(false);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `test_n_`

```
        app_.add_option("--ef", ef_, "ef")->required(false);
        app_.add_option("--test_n", test_n_, "test n")->required(false);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `thread`

```
        app_.add_option("--build_type", build_type_, "build type")->required()->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `thread_n`

```
        app_.add_option("--build_type", build_type_, "build type")->required()->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `thread_n_`

```
        app_.add_option("--build_type", build_type_, "build type")->required()->transform(CLI::CheckedTransformer(build_type_map, CLI::ignore_case));
...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `thread_num`

```
    std::vector<std::thread> threads;
    size_t thread_num = 16;
    size_t task_size = (vec_num - 1) / thread_num + 1;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `threads`

```
    };
    std::vector<std::thread> threads;
    size_t thread_num = 16;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `time`

```
    profiler.End();
    std::cout << "Build time: " << profiler.ElapsedToString(10) << std::endl;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `tmp_data_path`

```
    std::filesystem::path groundtruth_path_;
    std::filesystem::path index_dir_ = std::filesystem::path(tmp_data_path());
    std::filesystem::path ...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `topk`

```
        app_.add_option("--lsg_k", lsg_k_, "lsg k")->required(false);
        app_.add_option("--topk", query_topk_, "topk")->required(false);

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `transform`

```

        app_.add_option("--mode", mode_type_, "mode")->required()->transform(CLI::CheckedTransformer(mode_map, CLI::ignore_case));
        app_.add_o...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `true`

```
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
using HnswLSG = KnnHnsw<PlainL2VecStoreType<float, true>, LabelT>;
using HnswLVQ = KnnHnsw<L...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `try`

```

        try {
            app_.parse(argc, argv);
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `type`

```

std::string BenchmarkTypeToString(BenchmarkType benchmark_type) {
    switch (benchmark_type) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `typename`

```

template <typename HnswT, typename HnswT2>
void Build(const BenchmarkOption &option) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `UnrecoverableError`

```
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
        }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `Unsupport`

```
    } else {
        UnrecoverableError("Unsupport compress type");
    }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `u32`

```

using LabelT = u32;
using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<fl...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `unordered_set`

```
        for (size_t i = 0; i < query_num; ++i) {
            std::unordered_set<LabelT> gt_set(gt_data.get() + i * topk, gt_data.get() + i * topk + qu...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `VirtualStore`

```
    auto save = [&](auto &hnsw) {
        auto [index_file, index_status] = VirtualStore::Open(option.index_save_path_.string(), FileAccessMode::kWrit...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `vec_num`

```

std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
    auto avg = std::make_unique<fl...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `vector`

```
    auto avg = std::make_unique<float[]>(vec_num);
    std::vector<size_t> sample_idx(sample_num);
    for (size_t i = 0; i < sample_num; ++i) {
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `void`

```

    void Parse(int argc, char *argv[]) {
        std::map<std::string, ModeType> mode_map = {{"build", ModeType::BUILD},
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `what`

```
        } catch (const CLI::ParseError &e) {
            UnrecoverableError(e.what());
        }
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `while`

```
                size_t i;
                while ((i = cur_i.fetch_add(1)) < query_num) {
                    const float *query = query_data.get() + i...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
