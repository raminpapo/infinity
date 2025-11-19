# Keywords Index: linscan_alg.cppm

**Source:** `src/storage/knn_index/sparse/linscan_alg.cppm`
**Total Keywords:** 169

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `AddResult`

```
            }
            result_handler.AddResult(0 /*query_id*/, score, row_id);
        }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Append`

```
        WriteAdv(p);
        file_handle.Append(buffer.get(), sizeof(bytes) + bytes);
    }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `abs`

```
        std::sort(query_vec_idx.begin(), query_vec_idx.end(), [&query](u32 i1, u32 i2) {
            return std::abs(query.data_[i1]) > std::abs(query...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `auto`

```
            const std::vector<Posting<DataType>> &posting_list = inverted_idx_[indice];
            for (const auto &posting : posting_list) {
       ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `begin`

```
        std::vector<u32> query_vec_idx(query.nnz_);
        std::iota(query_vec_idx.begin(), query_vec_idx.end(), 0);
        std::sort(query_vec_idx....
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `budget`

```

    std::tuple<std::vector<u32>, std::vector<DataType>, i32> SearchKnn(const SparseVecRef<DataType, IdxType> &query, u32 top_k, i32 budget) const {
 ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `budget_i`

```
        i32 cur_budget = 0;
        for (i32 budget_i = 0; cur_budget < budget && budget_i < query.nnz_; ++budget_i) {
            u32 indice = query....
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `buffer`

```
        size_t bytes = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(bytes) + bytes);
        char *p = buffer.get();
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `buffer_ptr`

```
        file_handle.Read(buffer.get(), bytes);
        const char *buffer_ptr = buffer.get();
        return ReadAdv(buffer_ptr);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `bytes`

```
    void Save(LocalFileHandle &file_handle) const {
        size_t bytes = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(byt...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `CompareMin`

```
        std::vector<DataType> res_score(result_n);
        HeapResultHandler<CompareMin<DataType, u32>> result_handler(1 /*query_n*/, result_n, res_sc...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `char`

```

    void WriteAdv(char *&p) const {
        WriteBufAdv<u32>(p, doc_id_);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `class`

```
export template <typename DataType, typename IdxType>
class LinScan {
public:
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `const`

```

    void WriteAdv(char *&p) const {
        WriteBufAdv<u32>(p, doc_id_);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `continue`

```
            if (val == 0.0) {
                continue;
            }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `cur_budget`

```
        std::unordered_map<u32, DataType> scores;
        i32 cur_budget = 0;
        for (i32 budget_i = 0; cur_budget < budget && budget_i < query.n...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## D

### `DataType`

```

template <typename DataType>
struct Posting {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Duplicate`

```
                if (j > 0 && posting_list[j].doc_id_ <= posting_list[j - 1].doc_id_) {
                    UnrecoverableError("Duplicate doc_id in pos...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `data`

```
            u32 indice = vec.indices_[i];
            DataType val = vec.data_[i];
            if (val == 0.0) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `data_`

```
            u32 indice = vec.indices_[i];
            DataType val = vec.data_[i];
            if (val == 0.0) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `doc_id`

```
struct Posting {
    u32 doc_id_;
    DataType val_;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `doc_id_`

```
struct Posting {
    u32 doc_id_;
    DataType val_;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## E

### `End`

```
        }
        result_handler.End(0 /*query_id*/);
        return {res, res_score};
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `EndWithoutSort`

```
        }
        result_handler.EndWithoutSort(0 /*query_id*/);
        return {result, result_score, cur_budget};
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `empty`

```
            }
            if (!res.inverted_idx_.empty()) {
                UnrecoverableError("Duplicate indice in inverted index");
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `end`

```
        std::vector<u32> query_vec_idx(query.nnz_);
        std::iota(query_vec_idx.begin(), query_vec_idx.end(), 0);
        std::sort(query_vec_idx....
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `export`

```

export module infinity_core:linscan_alg;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `file_handle`

```
import :sparse_util;
import :local_file_handle;
import :knn_result_handler;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## G

### `GetSizeInBytes`

```

    static size_t GetSizeInBytes() { return sizeof(doc_id_) + sizeof(val_); }
};
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `get`

```

    std::tuple<std::vector<u32>, std::vector<DataType>, i32> SearchKnn(const SparseVecRef<DataType, IdxType> &query, u32 top_k, i32 budget) const {
 ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## H

### `HeapResultHandler`

```
        std::vector<DataType> res_score(result_n);
        HeapResultHandler<CompareMin<DataType, u32>> result_handler(1 /*query_n*/, result_n, res_sc...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## I

### `IdxType`

```

export template <typename DataType, typename IdxType>
class LinScan {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Insert`

```

    void Insert(const SparseVecRef<DataType, IdxType> &vec, u32 doc_id) {
        for (i32 i = 0; i < vec.nnz_; ++i) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `i32`

```
    void Insert(const SparseVecRef<DataType, IdxType> &vec, u32 doc_id) {
        for (i32 i = 0; i < vec.nnz_; ++i) {
            u32 indice = vec.in...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `import`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `index`

```
            if (!res.inverted_idx_.empty()) {
                UnrecoverableError("Duplicate indice in inverted index");
            }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `indice`

```
        for (i32 i = 0; i < vec.nnz_; ++i) {
            u32 indice = vec.indices_[i];
            DataType val = vec.data_[i];
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `indices_`

```
        for (i32 i = 0; i < vec.nnz_; ++i) {
            u32 indice = vec.indices_[i];
            DataType val = vec.data_[i];
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `infinity`

```

export module infinity_core:linscan_alg;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:linscan_alg;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `infinity_exception`

```
import :knn_result_handler;
import :infinity_exception;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `inverted`

```
public:
    LinScan(size_t max_col) : inverted_idx_(max_col) {}

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `inverted_idx_`

```
public:
    LinScan(size_t max_col) : inverted_idx_(max_col) {}

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `inverted_idx_size`

```
        WriteBufAdv<u32>(p, row_num_);
        size_t inverted_idx_size = inverted_idx_.size();
        WriteBufAdv<size_t>(p, inverted_idx_size);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `iota`

```
        std::vector<u32> query_vec_idx(query.nnz_);
        std::iota(query_vec_idx.begin(), query_vec_idx.end(), 0);
        std::sort(query_vec_idx....
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `knn_result_handler`

```
import :local_file_handle;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `LinScan`

```
export template <typename DataType, typename IdxType>
class LinScan {
public:
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `Load`

```

    static LinScan Load(LocalFileHandle &file_handle) {
        size_t bytes;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `LocalFileHandle`

```

    void Save(LocalFileHandle &file_handle) const {
        size_t bytes = GetSizeInBytes();
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `linscan_alg`

```

export module infinity_core:linscan_alg;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `list`

```

            const std::vector<Posting<DataType>> &posting_list = inverted_idx_[indice];
            for (const auto &posting : posting_list) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `local_file_handle`

```
import :sparse_util;
import :local_file_handle;
import :knn_result_handler;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## M

### `make_unique`

```
        size_t bytes = GetSizeInBytes();
        auto buffer = std::make_unique<char[]>(sizeof(bytes) + bytes);
        char *p = buffer.get();
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `max_col`

```
public:
    LinScan(size_t max_col) : inverted_idx_(max_col) {}

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `min`

```
    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `module`

```

export module infinity_core:linscan_alg;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `move`

```
            Posting<DataType> posting{doc_id, val};
            inverted_idx_[indice].push_back(std::move(posting));
        }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `nnz_`

```
    void Insert(const SparseVecRef<DataType, IdxType> &vec, u32 doc_id) {
        for (i32 i = 0; i < vec.nnz_; ++i) {
            u32 indice = vec.in...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## P

### `Posting`

```
template <typename DataType>
struct Posting {
    u32 doc_id_;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `pair`

```

    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `posting`

```
            }
            Posting<DataType> posting{doc_id, val};
            inverted_idx_[indice].push_back(std::move(posting));
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `posting_list`

```

            const std::vector<Posting<DataType>> &posting_list = inverted_idx_[indice];
            for (const auto &posting : posting_list) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `posting_size`

```
            WriteBufAdv<u32>(p, indice);
            size_t posting_size = posting_list.size();
            WriteBufAdv<size_t>(p, posting_size);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `private`

```

private:
    void WriteAdv(char *&p) const {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `public`

```
class LinScan {
public:
    LinScan(size_t max_col) : inverted_idx_(max_col) {}
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `push_back`

```
            Posting<DataType> posting{doc_id, val};
            inverted_idx_[indice].push_back(std::move(posting));
        }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## Q

### `query`

```

    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `query_id`

```
            }
            result_handler.AddResult(0 /*query_id*/, score, row_id);
        }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `query_n`

```
        std::vector<DataType> res_score(result_n);
        HeapResultHandler<CompareMin<DataType, u32>> result_handler(1 /*query_n*/, result_n, res_sc...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `query_vec_idx`

```

        std::vector<u32> query_vec_idx(query.nnz_);
        std::iota(query_vec_idx.begin(), query_vec_idx.end(), 0);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## R

### `Read`

```

    static Posting<DataType> ReadAdv(const char *&p) {
        Posting<DataType> res;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `ReadAdv`

```

    static Posting<DataType> ReadAdv(const char *&p) {
        Posting<DataType> res;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `ReadBufAdv`

```
        Posting<DataType> res;
        res.doc_id_ = ReadBufAdv<u32>(p);
        res.val_ = ReadBufAdv<DataType>(p);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `res_score`

```
        std::vector<u32> res(result_n);
        std::vector<DataType> res_score(result_n);
        HeapResultHandler<CompareMin<DataType, u32>> result...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `result`

```
import :local_file_handle;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `result_handler`

```
import :local_file_handle;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `result_n`

```
    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `result_score`

```
        std::vector<u32> result(result_n);
        std::vector<DataType> result_score(result_n);
        HeapResultHandler<CompareMin<DataType, u32>> ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `return`

```
        res.val_ = ReadBufAdv<DataType>(p);
        return res;
    }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `row_id`

```
        HeapResultHandler<CompareMin<DataType, u32>> result_handler(1 /*query_n*/, result_n, res_score.data(), res.data());
        for (const auto &[...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `row_num`

```
        }
        ++row_num_;
    }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `row_num_`

```
        }
        ++row_num_;
    }
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        size_t bytes = GetSizeInBytes();
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `SearchBF`

```

    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `SearchKnn`

```

    std::tuple<std::vector<u32>, std::vector<DataType>, i32> SearchKnn(const SparseVecRef<DataType, IdxType> &query, u32 top_k, i32 budget) const {
 ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `SparseVecRef`

```

    void Insert(const SparseVecRef<DataType, IdxType> &vec, u32 doc_id) {
        for (i32 i = 0; i < vec.nnz_; ++i) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `score`

```

        std::unordered_map<u32, DataType> scores;
        for (i32 i = 0; i < query.nnz_; ++i) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `scores`

```

        std::unordered_map<u32, DataType> scores;
        for (i32 i = 0; i < query.nnz_; ++i) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `size`

```

    static size_t GetSizeInBytes() { return sizeof(doc_id_) + sizeof(val_); }
};
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `size_t`

```

    static size_t GetSizeInBytes() { return sizeof(doc_id_) + sizeof(val_); }
};
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `sizeof`

```

    static size_t GetSizeInBytes() { return sizeof(doc_id_) + sizeof(val_); }
};
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `sort`

```
        std::iota(query_vec_idx.begin(), query_vec_idx.end(), 0);
        std::sort(query_vec_idx.begin(), query_vec_idx.end(), [&query](u32 i1, u32 i...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `sparse_util`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `static`

```

    static Posting<DataType> ReadAdv(const char *&p) {
        Posting<DataType> res;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `struct`

```
template <typename DataType>
struct Posting {
    u32 doc_id_;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## T

### `template`

```

template <typename DataType>
struct Posting {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `top_k`

```

    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `tuple`

```

    std::tuple<std::vector<u32>, std::vector<DataType>, i32> SearchKnn(const SparseVecRef<DataType, IdxType> &query, u32 top_k, i32 budget) const {
 ...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `typename`

```

template <typename DataType>
struct Posting {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `UnrecoverableError`

```
                if (j > 0 && posting_list[j].doc_id_ <= posting_list[j - 1].doc_id_) {
                    UnrecoverableError("Duplicate doc_id in pos...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `u32`

```
struct Posting {
    u32 doc_id_;
    DataType val_;
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `unordered_map`

```

        std::unordered_map<u32, DataType> scores;
        for (i32 i = 0; i < query.nnz_; ++i) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `val`

```
    u32 doc_id_;
    DataType val_;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `val_`

```
    u32 doc_id_;
    DataType val_;

```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `vec`

```

    void Insert(const SparseVecRef<DataType, IdxType> &vec, u32 doc_id) {
        for (i32 i = 0; i < vec.nnz_; ++i) {
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `vector`

```

    std::pair<std::vector<u32>, std::vector<DataType>> SearchBF(const SparseVecRef<DataType, IdxType> &query, u32 top_k) const {
        u32 result_n...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `void`

```

    void WriteAdv(char *&p) const {
        WriteBufAdv<u32>(p, doc_id_);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&p) const {
        WriteBufAdv<u32>(p, doc_id_);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `WriteBufAdv`

```
    void WriteAdv(char *&p) const {
        WriteBufAdv<u32>(p, doc_id_);
        WriteBufAdv<DataType>(p, val_);
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](linscan_alg_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](linscan_alg_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
