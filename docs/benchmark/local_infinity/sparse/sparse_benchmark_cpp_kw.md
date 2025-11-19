# Keywords Index: sparse_benchmark.cpp

**Source:** `benchmark/local_infinity/sparse/sparse_benchmark.cpp`
**Total Keywords:** 200

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `algorithm`

```
#include "sparse_benchmark_util.h"
#include <algorithm>
#include <iostream>
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `all`

```

            auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
            {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `all_query_n`

```

            auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
            {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `argc`

```

int main(int argc, char *argv[]) {
    LinScanOption opt;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `argv`

```

int main(int argc, char *argv[]) {
    LinScanOption opt;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `auto`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `avg`

```
                    profiler.End();
                    std::cout << fmt::format("avg budget: {}\n", (f32)used_budget_all / query_mat.nrow_);
        ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `BaseProfiler`

```

    BaseProfiler profiler;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Begin`

```
            LinScan<f32, i32> index(data_mat.ncol_);
            profiler.Begin();
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.Ha...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `benchmark`

```

#include "sparse_benchmark_util.h"
#include <algorithm>
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `bf_`

```
            i32 thread_n = opt.thread_n_;
            bool bf = opt.bf_;
            f32 candidate_ratio = opt.candidate_ratio_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `bool`

```
            i32 thread_n = opt.thread_n_;
            bool bf = opt.bf_;
            f32 candidate_ratio = opt.candidate_ratio_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `break`

```
            index.Save(*file_handle);
            break;
        }
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `budget`

```
    u32 candidate_n_;
    i32 budget_;
};
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `budget_`

```
    u32 candidate_n_;
    i32 budget_;
};
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `budget_ratio`

```
            f32 candidate_ratio = opt.candidate_ratio_;
            f32 budget_ratio = opt.budget_ratio_;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `budget_ratio_`

```
            f32 candidate_ratio = opt.candidate_ratio_;
            f32 budget_ratio = opt.budget_ratio_;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## C

### `CLI`

```
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Can`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", opt.index_save_path_.string(), statu...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `CheckGroundtruth`

```
                auto [_1, _2, gt_indices_list, gt_score_list] = DecodeGroundtruth(opt.groundtruth_path_, false);
                f32 recall = CheckGro...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Clear`

```
            profiler.End();
            data_mat.Clear();
            std::cout << fmt::format("Import data time: {}\n", profiler.ElapsedToString(1000...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `candidate_indices`

```
                                          [&](const SparseVecRef<f32, i32> &query, u32 top_k) -> Pair<std::vector<u32>, std::vector<f32>> {
          ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `candidate_n`

```
struct SearchKnnOption {
    u32 candidate_n_;
    i32 budget_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `candidate_n_`

```
struct SearchKnnOption {
    u32 candidate_n_;
    i32 budget_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `candidate_ratio`

```
            bool bf = opt.bf_;
            f32 candidate_ratio = opt.candidate_ratio_;
            f32 budget_ratio = opt.budget_ratio_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `candidate_ratio_`

```
            bool bf = opt.bf_;
            f32 candidate_ratio = opt.candidate_ratio_;
            f32 budget_ratio = opt.budget_ratio_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `candidate_scores`

```
                                          [&](const SparseVecRef<f32, i32> &query, u32 top_k) -> Pair<std::vector<u32>, std::vector<f32>> {
          ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `case`

```
    switch (opt.mode_type_) {
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `catch`

```
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `char`

```

int main(int argc, char *argv[]) {
    LinScanOption opt;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `compilation_config`

```
import infinity_core;
import compilation_config;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `const`

```

// const f32 error_bound = 1e-6;
const int LogInterval = 10000;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `cout`

```
                if (LogInterval != 0 && doc_id % LogInterval == 0) {
                    std::cout << fmt::format("Inserting doc {}\n", doc_id);
     ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## D

### `DecodeGroundtruth`

```

            auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
            {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `DecodeSparseDataset`

```
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> ind...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `data`

```
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> ind...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `data_mat`

```
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> ind...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `data_path_`

```
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> ind...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unknown mode type");
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `doc`

```
                SparseVecRef vec = iter.val();
                u32 doc_id = iter.row_id();
                index.Insert(vec, doc_id);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `doc_id`

```
                SparseVecRef vec = iter.val();
                u32 doc_id = iter.row_id();
                index.Insert(vec, doc_id);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## E

### `ElapsedToString`

```
            data_mat.Clear();
            std::cout << fmt::format("Import data time: {}\n", profiler.ElapsedToString(1000));

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `End`

```
            }
            profiler.End();
            data_mat.Clear();
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Exit`

```
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
    }
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `else`

```
                    profiler.End();
                } else {
                    SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_)...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `error_bound`

```

// const f32 error_bound = 1e-6;
const int LogInterval = 10000;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## F

### `FileAccessMode`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `f32`

```

// const f32 error_bound = 1e-6;
const int LogInterval = 10000;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `false`

```
            {
                auto [_1, _2, gt_indices_list, gt_score_list] = DecodeGroundtruth(opt.groundtruth_path_, false);
                f32 rec...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `file_handle`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `fmt`

```
                if (LogInterval != 0 && doc_id % LogInterval == 0) {
                    std::cout << fmt::format("Inserting doc {}\n", doc_id);
     ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `format`

```
                if (LogInterval != 0 && doc_id % LogInterval == 0) {
                    std::cout << fmt::format("Inserting doc {}\n", doc_id);
     ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## G

### `get`

```
    u32 candidate_n_;
    i32 budget_;
};
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `groundtruth_path_`

```

            auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
            {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `gt_indices_list`

```
            {
                auto [_1, _2, gt_indices_list, gt_score_list] = DecodeGroundtruth(opt.groundtruth_path_, false);
                f32 rec...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `gt_score_list`

```
            {
                auto [_1, _2, gt_indices_list, gt_score_list] = DecodeGroundtruth(opt.groundtruth_path_, false);
                f32 rec...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## H

### `HasNext`

```
            profiler.Begin();
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                SparseVecRef ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## I

### `Import`

```
    switch (opt.mode_type_) {
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Insert`

```
                u32 doc_id = iter.row_id();
                index.Insert(vec, doc_id);

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Inserting`

```
                if (LogInterval != 0 && doc_id % LogInterval == 0) {
                    std::cout << fmt::format("Inserting doc {}\n", doc_id);
     ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `i32`

```
    u32 candidate_n_;
    i32 budget_;
};
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `i64`

```
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n_;
            i32 thread_n = opt...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `import`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `include`

```

#include "sparse_benchmark_util.h"
#include <algorithm>
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `index`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> index(data_mat.ncol_);
            pr...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `index_save_path_`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `infinity`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `infinity_core`

```

import infinity_core;
import compilation_config;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `int`

```
// const f32 error_bound = 1e-6;
const int LogInterval = 10000;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `iostream`

```
#include <algorithm>
#include <iostream>
#include <stdexcept>
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `iter`

```
            profiler.Begin();
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                SparseVecRef ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `LinScan`

```
int main(int argc, char *argv[]) {
    LinScanOption opt;
    try {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `LinScanOption`

```
int main(int argc, char *argv[]) {
    LinScanOption opt;
    try {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Load`

```
                }
                LinScan<f32, i32> index = LinScan<f32, i32>::Load(*file_handle);

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `LogInterval`

```
// const f32 error_bound = 1e-6;
const int LogInterval = 10000;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `larger`

```
                if (query_n > all_query_n) {
                    UnrecoverableError(fmt::format("Query number: {} is larger than all query number: {}"...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## M

### `ModeType`

```
    switch (opt.mode_type_) {
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `main`

```

int main(int argc, char *argv[]) {
    LinScanOption opt;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", opt.index_save_path_.string(), statu...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `mismatch`

```
                if (all_query_n != query_mat.nrow_) {
                    UnrecoverableError(fmt::format("Query number mismatch: {} vs {}", query_n, q...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `mode`

```

    switch (opt.mode_type_) {
        case ModeType::kImport: {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `mode_type_`

```

    switch (opt.mode_type_) {
        case ModeType::kImport: {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## N

### `Next`

```
            profiler.Begin();
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                SparseVecRef ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `namespace`

```

using namespace infinity;
using namespace benchmark;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `ncol_`

```
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> index(data_mat.ncol_);
            pr...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `nnz_`

```
                    u64 used_budget_all = 0;
                    i32 budget = static_cast<f32>(data_mat.nnz_) * data_mat.nnz_ / (data_mat.nrow_ * data...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `nrow_`

```
                SparseMatrix<f32, i32> query_mat = DecodeSparseDataset(opt.query_path_);
                if (all_query_n != query_mat.nrow_) {
       ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `number`

```
                if (all_query_n != query_mat.nrow_) {
                    UnrecoverableError(fmt::format("Query number mismatch: {} vs {}", query_n, q...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## O

### `Open`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `open`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", opt.index_save_path_.string(), statu...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `opt`

```
int main(int argc, char *argv[]) {
    LinScanOption opt;
    try {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `option`

```
                    u32 candidate_n = top_k * candidate_ratio;
                    SearchKnnOption option{.candidate_n_ = candidate_n, .budget_ = budg...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## P

### `Pair`

```
        case ModeType::kQuery: {
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Parse`

```
    try {
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `ParseError`

```
        opt.Parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `profiler`

```

    BaseProfiler profiler;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## Q

### `Query`

```
        }
        case ModeType::kQuery: {
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `query`

```
        case ModeType::kQuery: {
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `query_mat`

```

                SparseMatrix<f32, i32> query_mat = DecodeSparseDataset(opt.query_path_);
                if (all_query_n != query_mat.nrow_) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `query_n`

```
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n_;
            i32 thread_n = opt...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `query_n_`

```
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n_;
            i32 thread_n = opt...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `query_path_`

```

                SparseMatrix<f32, i32> query_mat = DecodeSparseDataset(opt.query_path_);
                if (all_query_n != query_mat.nrow_) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `query_result`

```
        case ModeType::kQuery: {
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## R

### `Recall`

```
                f32 recall = CheckGroundtruth(gt_indices_list.get(), gt_score_list.get(), query_result, top_k);
                std::cout << fmt::form...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Rerank`

```
                                              used_budget_all += used_budget;
                                              return SparseVecUtil::Rera...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `reason`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", opt.index_save_path_.string(), statu...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `recall`

```
                auto [_1, _2, gt_indices_list, gt_score_list] = DecodeGroundtruth(opt.groundtruth_path_, false);
                f32 recall = CheckGro...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `return`

```
    } catch (const CLI::ParseError &e) {
        return opt.Exit(e);
    }
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `row_id`

```
                SparseVecRef vec = iter.val();
                u32 doc_id = iter.row_id();
                index.Insert(vec, doc_id);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## S

### `Save`

```
            }
            index.Save(*file_handle);
            break;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Search`

```

struct SearchKnnOption {
    u32 candidate_n_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SearchBF`

```
                                          [&](const SparseVecRef<f32, i32> &query, u32 top_k) -> Pair<std::vector<u32>, std::vector<f32>> {
          ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SearchKnn`

```

struct SearchKnnOption {
    u32 candidate_n_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SearchKnnOption`

```

struct SearchKnnOption {
    u32 candidate_n_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SparseMatrix`

```
        case ModeType::kImport: {
            SparseMatrix<f32, i32> data_mat = DecodeSparseDataset(opt.data_path_);
            LinScan<f32, i32> ind...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SparseMatrixIter`

```
            profiler.Begin();
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                SparseVecRef ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SparseVecRef`

```
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
            ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `SparseVecUtil`

```
                                              used_budget_all += used_budget;
                                              return SparseVecUtil::Rera...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `sparse_benchmark_util`

```

#include "sparse_benchmark_util.h"
#include <algorithm>
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `static_cast`

```
                    u64 used_budget_all = 0;
                    i32 budget = static_cast<f32>(data_mat.nnz_) * data_mat.nnz_ / (data_mat.nrow_ * data...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `status`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `std`

```
#include <iostream>
#include <stdexcept>

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `stdexcept`

```
#include <iostream>
#include <stdexcept>

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `string`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `struct`

```

struct SearchKnnOption {
    u32 candidate_n_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `switch`

```

    switch (opt.mode_type_) {
        case ModeType::kImport: {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## T

### `than`

```
                if (query_n > all_query_n) {
                    UnrecoverableError(fmt::format("Query number: {} is larger than all query number: {}"...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `thread_n`

```
            i64 query_n = opt.query_n_;
            i32 thread_n = opt.thread_n_;
            bool bf = opt.bf_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `thread_n_`

```
            i64 query_n = opt.query_n_;
            i32 thread_n = opt.thread_n_;
            bool bf = opt.bf_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `time`

```
            data_mat.Clear();
            std::cout << fmt::format("Import data time: {}\n", profiler.ElapsedToString(1000));

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `top_k`

```

            auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
            {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `true`

```

            auto [top_k, all_query_n, _1, _2] = DecodeGroundtruth(opt.groundtruth_path_, true);
            {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `try`

```
    LinScanOption opt;
    try {
        opt.Parse(argc, argv);
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `type`

```

    switch (opt.mode_type_) {
        case ModeType::kImport: {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## U

### `Unknown`

```
        default: {
            UnrecoverableError("Unknown mode type");
        }
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", opt.index_save_path_.string(), statu...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `u32`

```
struct SearchKnnOption {
    u32 candidate_n_;
    i32 budget_;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `u64`

```

                    u64 used_budget_all = 0;
                    i32 budget = static_cast<f32>(data_mat.nnz_) * data_mat.nnz_ / (data_mat.nrow_ * dat...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `used_budget`

```

                    u64 used_budget_all = 0;
                    i32 budget = static_cast<f32>(data_mat.nnz_) * data_mat.nnz_ / (data_mat.nrow_ * dat...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `used_budget_all`

```

                    u64 used_budget_all = 0;
                    i32 budget = static_cast<f32>(data_mat.nnz_) * data_mat.nnz_ / (data_mat.nrow_ * dat...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `using`

```

using namespace infinity;
using namespace benchmark;
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `VirtualStore`

```

            auto [file_handle, status] = VirtualStore::Open(opt.index_save_path_.string(), FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `val`

```
// const f32 error_bound = 1e-6;
const int LogInterval = 10000;

```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `vec`

```
            for (SparseMatrixIter<f32, i32> iter(data_mat); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
            ...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `vector`

```
        case ModeType::kQuery: {
            std::vector<Pair<std::vector<u32>, std::vector<f32>>> query_result;
            i64 query_n = opt.query_n...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_benchmark_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
