# Keywords Index: bmp_benchmark.cpp

**Source:** `benchmark/local_infinity/sparse/bmp_benchmark.cpp`
**Total Keywords:** 215

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `AddDoc`

```
                    SparseVecRef<f32, i16> vec1(vec.nnz_, indices.data(), vec.data_);
                    index.AddDoc(vec1, doc_id);

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `algorithm`

```
#include "sparse_benchmark_util.h"
#include <algorithm>
#include <iostream>
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `all`

```
            auto inner = [&](auto &index) {
                auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
      ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `all_query_n`

```
            auto inner = [&](auto &index) {
                auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
      ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `alpha_`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `argc`

```

int main(int argc, char *argv[]) {
    BMPOption opt;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `argv`

```

int main(int argc, char *argv[]) {
    BMPOption opt;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `auto`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `BMPAlg`

```
                case BMPCompressType::kCompressed: {
                    BMPAlg<f32, i16, BMPCompressType::kCompressed> index = BMPAlg<f32, i16, BMPCo...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `BMPCompressType`

```
            switch (opt.type_) {
                case BMPCompressType::kCompressed: {
                    BMPAlg<f32, i16, BMPCompressType::kCompresse...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `BMPOptimizeOptions`

```
            auto inner = [&](auto &index) {
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.bp_reorder_};
 ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `BMPOption`

```
int main(int argc, char *argv[]) {
    BMPOption opt;
    try {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `BaseProfiler`

```

    BaseProfiler profiler;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Begin`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            profiler.Begin();

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `BmpSearchOptions`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `benchmark`

```

#include "sparse_benchmark_util.h"
#include <algorithm>
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `beta_`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `block_size_`

```
                case BMPCompressType::kCompressed: {
                    BMPAlg<f32, i16, BMPCompressType::kCompressed> index(data_mat.ncol_, opt.bloc...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `bp_reorder_`

```
            auto inner = [&](auto &index) {
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.bp_reorder_};
 ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `break`

```
            SaveGroundtruth(topk, query_n, new_indices.get(), scores.get(), opt.groundtruth_save_path_);
            break;
        }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `built`

```
                index.Optimize(optimize_options);
                std::cout << "Index built\n";

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## C

### `CLI`

```
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `CheckGroundtruth`

```
                    auto [_1, _2, gt_indices, gt_scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
                    f32 recall = CheckGrou...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Clear`

```
                }
                data_mat.Clear();

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `case`

```
    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `catch`

```
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `char`

```

int main(int argc, char *argv[]) {
    BMPOption opt;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `compress`

```
                default: {
                    UnrecoverableError("Unknown compress type");
                }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `const`

```

const int LogInterval = 10000;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `cout`

```
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.bp_reorder_};
                std::cout << "Optimizing inde...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## D

### `DecodeGroundtruth`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `DecodeSparseDataset`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `data`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `data_`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `data_mat`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `data_path_`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `data_save_path_`

```
            }
            SaveSparseMatrix(data_mat, opt.data_save_path_);

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `default`

```
                }
                default: {
                    UnrecoverableError("Unknown compress type");
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `doc_id`

```
                    SparseVecRef vec = iter.val();
                    u32 doc_id = iter.row_id();
                    std::vector<i16> indices(vec.nn...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `docs`

```
                    if (LogInterval != 0 && doc_id % LogInterval == 0) {
                        std::cout << fmt::format("Imported {} docs\n", doc_id...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## E

### `ElapsedToString`

```

                std::cout << fmt::format("Import data time: {}\n", profiler.ElapsedToString(1000));
                auto [file_handler, status] = Vir...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `End`

```

                profiler.End();

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Exit`

```
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
    }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `endl`

```
                if ((int)top_k != opt.topk_) {
                    std::cout << fmt::format("Topk mismatch: {} vs {}", top_k, opt.topk_) << std::endl;...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## F

### `Failed`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", opt.index_save_path_.string()));
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `FileAccessMode`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `f32`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `false`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `file_handle`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `file_handler`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `fmt`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", opt.index_save_path_.string()));
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `format`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", opt.index_save_path_.string()));
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## G

### `get`

```
                for (size_t j = 0; j < topk; j++) {
                    new_indices.get()[i * topk + j] = inv_idx[indices.get()[i * topk + j]];
      ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `groundtruth_path_`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `groundtruth_save_path_`

```
            }
            SaveGroundtruth(topk, query_n, new_indices.get(), scores.get(), opt.groundtruth_save_path_);
            break;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `gt_indices`

```
                {
                    auto [_1, _2, gt_indices, gt_scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
                    f32 ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `gt_scores`

```
                {
                    auto [_1, _2, gt_indices, gt_scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
                    f32 ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## H

### `HasNext`

```
            auto inner = [&](auto &index) {
                for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## I

### `Import`

```
        }
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Imported`

```
                    if (LogInterval != 0 && doc_id % LogInterval == 0) {
                        std::cout << fmt::format("Imported {} docs\n", doc_id...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Index`

```
                index.Optimize(optimize_options);
                std::cout << "Index built\n";

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `i16`

```
                case BMPCompressType::kCompressed: {
                    BMPAlg<f32, i16, BMPCompressType::kCompressed> index = BMPAlg<f32, i16, BMPCo...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `i32`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `i64`

```
            std::vector<size_t> inv_idx(data_mat.nrow_);
            for (i64 i = 0; i < data_mat.nrow_; i++) {
                inv_idx[idx[i]] = i;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `idx`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `import`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `include`

```

#include "sparse_benchmark_util.h"
#include <algorithm>
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `index`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `index_save_path_`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `indices`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `indices_`

```
                    for (i32 i = 0; i < vec.nnz_; i++) {
                        indices[i] = static_cast<i16>(vec.indices_[i]);
                    }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `infinity`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `infinity_core`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `inner`

```
            }
            auto inner = [&](auto &index) {
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.b...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `int`

```

const int LogInterval = 10000;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `inv_idx`

```
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat);
            std::vector<size_t> inv_idx(data_mat.nrow_);
            for (i64 i =...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `iostream`

```
#include <algorithm>
#include <iostream>
#include <stdexcept>
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `iter`

```
            auto inner = [&](auto &index) {
                for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Load`

```
                case BMPCompressType::kCompressed: {
                    BMPAlg<f32, i16, BMPCompressType::kCompressed> index = BMPAlg<f32, i16, BMPCo...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `LogInterval`

```

const int LogInterval = 10000;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `larger`

```
                    if (query_n > all_query_n) {
                        UnrecoverableError(fmt::format("Query number: {} is larger than all query num...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## M

### `ModeType`

```
    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `main`

```

int main(int argc, char *argv[]) {
    BMPOption opt;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `make_unique_for_overwrite`

```
            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_f...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `mismatch`

```
                if ((int)top_k != opt.topk_) {
                    std::cout << fmt::format("Topk mismatch: {} vs {}", top_k, opt.topk_) << std::endl;...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `mode`

```

    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `mode_type_`

```

    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## N

### `Next`

```
            auto inner = [&](auto &index) {
                for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `namespace`

```

using namespace infinity;
using namespace benchmark;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `ncol_`

```
                case BMPCompressType::kCompressed: {
                    BMPAlg<f32, i16, BMPCompressType::kCompressed> index(data_mat.ncol_, opt.bloc...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `new_indices`

```
            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_f...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `nnz_`

```
                    u32 doc_id = iter.row_id();
                    std::vector<i16> indices(vec.nnz_);
                    for (i32 i = 0; i < vec.nn...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `nrow_`

```
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat);
            std::vector<size_t> inv_idx(data_mat.nrow_);
            for (i64 i =...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `number`

```
                    if (all_query_n != query_mat.nrow_) {
                        UnrecoverableError(fmt::format("Query number mismatch: {} vs {}", qu...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## O

### `Open`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Optimize`

```
        }
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMo...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Optimizing`

```
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.bp_reorder_};
                std::cout << "Optimizing inde...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `open`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", opt.index_save_path_.string()));
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `opt`

```
int main(int argc, char *argv[]) {
    BMPOption opt;
    try {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `optimize_options`

```
            auto inner = [&](auto &index) {
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.bp_reorder_};
 ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## P

### `Pair`

```
                }
                std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
                {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Parse`

```
    try {
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `ParseError`

```
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `profiler`

```

    BaseProfiler profiler;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## Q

### `Query`

```
        }
        case ModeType::kQuery: {
            i64 query_n = opt.query_n_;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query1`

```
                                              }
                                              SparseVecRef<f32, i16> query1(query.nnz_, indices.data()...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query_mat`

```
                {
                    SparseMatrix<f32, i32> query_mat = DecodeSparseDataset(opt.query_path_);
                    if (all_query_n != ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query_n`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query_n_`

```
        case ModeType::kQuery: {
            i64 query_n = opt.query_n_;
            i32 thread_n = opt.thread_n_;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query_path_`

```
                {
                    SparseMatrix<f32, i32> query_mat = DecodeSparseDataset(opt.query_path_);
                    if (all_query_n != ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `query_result`

```
                }
                std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
                {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## R

### `Recall`

```
                    f32 recall = CheckGroundtruth(gt_indices.get(), gt_scores.get(), query_result, top_k);
                    std::cout << fmt::forma...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `recall`

```
                    auto [_1, _2, gt_indices, gt_scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
                    f32 recall = CheckGrou...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `return`

```
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
    }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `row_id`

```
                    SparseVecRef vec = iter.val();
                    u32 doc_id = iter.row_id();
                    std::vector<i16> indices(vec.nn...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## S

### `Save`

```
            }
            SaveSparseMatrix(data_mat, opt.data_save_path_);

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `SaveGroundtruth`

```
            }
            SaveGroundtruth(topk, query_n, new_indices.get(), scores.get(), opt.groundtruth_save_path_);
            break;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `SaveSparseMatrix`

```
            }
            SaveSparseMatrix(data_mat, opt.data_save_path_);

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Search`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `SearchKnn`

```
                                              SparseVecRef<f32, i16> query1(query.nnz_, indices.data(), query.data_);
                                ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `ShuffleSparseMatrix`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `SparseMatrix`

```
        case ModeType::kShuffle: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `SparseMatrixIter`

```
            auto inner = [&](auto &index) {
                for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `SparseVecRef`

```
                for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                    SparseVecRef vec = iter.val();
    ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `scores`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `search_options`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `size_t`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `sparse_benchmark_util`

```

#include "sparse_benchmark_util.h"
#include <algorithm>
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `static_cast`

```
                    for (i32 i = 0; i < vec.nnz_; i++) {
                        indices[i] = static_cast<i16>(vec.indices_[i]);
                    }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `status`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `std`

```
#include <iostream>
#include <stdexcept>

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `stdexcept`

```
#include <iostream>
#include <stdexcept>

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `string`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `switch`

```

    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## T

### `Topk`

```
                if ((int)top_k != opt.topk_) {
                    std::cout << fmt::format("Topk mismatch: {} vs {}", top_k, opt.topk_) << std::endl;...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `than`

```
                    if (query_n > all_query_n) {
                        UnrecoverableError(fmt::format("Query number: {} is larger than all query num...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `thread_n`

```
            i64 query_n = opt.query_n_;
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .b...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `thread_n_`

```
            i64 query_n = opt.query_n_;
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .b...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `time`

```

                std::cout << fmt::format("Import data time: {}\n", profiler.ElapsedToString(1000));
                auto [file_handler, status] = Vir...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `top_k`

```
            auto inner = [&](auto &index) {
                auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
      ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `topk`

```

            auto [topk, query_n, indices, scores] = DecodeGroundtruth(opt.groundtruth_path_, false);
            auto new_indices = std::make_unique_...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `topk_`

```
            auto inner = [&](auto &index) {
                BMPOptimizeOptions optimize_options{.topk_ = opt.topk_, .bp_reorder_ = opt.bp_reorder_};
 ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `true`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `try`

```
    BMPOption opt;
    try {
        opt.Parse(argc, argv);
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `type`

```

    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `type_`

```

    switch (opt.mode_type_) {
        case ModeType::kShuffle: {
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## U

### `Unknown`

```
                default: {
                    UnrecoverableError("Unknown compress type");
                }
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", opt.index_save_path_.string()));
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `u32`

```
                    SparseVecRef vec = iter.val();
                    u32 doc_id = iter.row_id();
                    std::vector<i16> indices(vec.nn...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `use_lock_`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `use_tail_`

```
            i32 thread_n = opt.thread_n_;
            BmpSearchOptions search_options{.alpha_ = opt.alpha_, .beta_ = opt.beta_, .use_tail_ = true, .us...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;
using namespace benchmark;
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## V

### `Vector`

```
                                          [&](const SparseVecRef<f32, i32> &query, u32 topk) -> Pair<std::vector<u32>, std::vector<f32>> {
           ...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `VirtualStore`

```
        case ModeType::kOptimize: {
            auto [file_handler, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kRead)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `val`

```

const int LogInterval = 10000;

```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `vec`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `vec1`

```
                    }
                    SparseVecRef<f32, i16> vec1(vec.nnz_, indices.data(), vec.data_);
                    index.AddDoc(vec1, doc...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `vector`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            std::vector<size_t> idx = ShuffleSparseMatrix(data_mat)...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
