# Keywords Index: sparse_util.cppm

**Source:** `src/storage/knn_index/sparse/sparse_util.cppm`
**Total Keywords:** 170

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `AddResult`

```
            DataT score = SparseVecUtil::DistanceIP(query, vec);
            result_handler.AddResult(0 /*query_id*/, score, row_id);
        }
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Append`

```
    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&nrow_, sizeof(nrow_));
        file_handle.Append(&ncol_, sizeof(ncol_...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `all`

```
        file_handle.Read(indices.get(), sizeof(IdxT) * nnz);
        // assert all element in indices >= 0 and < ncol
        {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `all_of`

```
        {
            bool check = std::all_of(indices.get(), indices.get() + nnz, [ncol](IdxT ele) { return ele >= 0 && ele < ncol; });
            i...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `assert`

```
        file_handle.Read(indices.get(), sizeof(IdxT) * nnz);
        // assert all element in indices >= 0 and < ncol
        {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `auto`

```
        i32 nnz = indptr_[row_id + 1] - offset;
        const auto *indices = reinterpret_cast<const IdxT *>(indices_.get() + offset);
        const f...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `bool`

```
        {
            bool check = std::all_of(indices.get(), indices.get() + nnz, [ncol](IdxT ele) { return ele >= 0 && ele < ncol; });
            i...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Clear`

```

    void Clear() {
        data_.reset();
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `CompareMin`

```

        HeapResultHandler<CompareMin<DataT, u32>> result_handler(1 /*query_n*/, topk, result_score.data(), result.data());
        for (u32 row_id : ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `candidates`

```
    static std::pair<std::vector<u32>, std::vector<DataT>>
    Rerank(const SparseMatrix<DataT, IdxT> &mat, const SparseVecRef<DataT, IdxT> &query, st...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `check`

```
        {
            bool check = std::all_of(indices.get(), indices.get() + nnz, [ncol](IdxT ele) { return ele >= 0 && ele < ncol; });
            i...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `class`

```
export template <typename DataT, typename IdxT>
class SparseMatrixIter {
public:
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `const`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## D

### `DataT`

```

export template <typename DataT, typename IdxT>
struct SparseVecRef {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `DataType`

```
struct SparseVecRef {
    using DataType = DataT;
    using IdxType = IdxT;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `DistanceIP`

```
    template <typename DataT, typename IdxT>
    static DataT DistanceIP(const SparseVecRef<DataT, IdxT> &vec1, const SparseVecRef<DataT, IdxT> &vec2)...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `data`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `data_`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `default`

```
struct SparseVecEle {
    SparseVecEle() = default;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## E

### `End`

```
        }
        result_handler.End(0 /*query_id*/);
        return {std::move(result), std::move(result_score)};
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `ele`

```
        file_handle.Read(indices.get(), sizeof(IdxT) * nnz);
        // assert all element in indices >= 0 and < ncol
        {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `element`

```
        file_handle.Read(indices.get(), sizeof(IdxT) * nnz);
        // assert all element in indices >= 0 and < ncol
        {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `export`

```

export module infinity_core:sparse_util;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `file_handle`

```
import :infinity_exception;
import :local_file_handle;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `float`

```
        const auto *indices = reinterpret_cast<const IdxT *>(indices_.get() + offset);
        const float *data = data_.get() + offset;
        retur...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## G

### `get`

```

    SparseVecRef<DataT, IdxT> ToRef() const { return {nnz_, indices_.get(), data_.get()}; }
};
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## H

### `HasNext`

```

    bool HasNext() { return row_i_ < mat_.nrow_; }

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `HeapResultHandler`

```

        HeapResultHandler<CompareMin<DataT, u32>> result_handler(1 /*query_n*/, topk, result_score.data(), result.data());
        for (u32 row_id : ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## I

### `IdxT`

```

export template <typename DataT, typename IdxT>
struct SparseVecRef {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `IdxType`

```
    using DataType = DataT;
    using IdxType = IdxT;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Init`

```

    void Init(const std::vector<size_t> &keep_idxes, const DataType *data, const IdxType *indices) {
        nnz_ = keep_idxes.size();
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Invalid`

```
        if (indptr[nrow] != nnz) {
            UnrecoverableError("Invalid indptr.");
        }
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `i32`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `i64`

```
public:
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
        i64 offset = indptr_[row_id];
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `import`

```

import :sparse_vector_distance;
import :knn_result_handler;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `indice`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `indices`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `indices_`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `indptr`

```
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
        i64 offset = indptr_[row_id];
        i32 nnz = indptr_[row_id + 1] - offset;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `indptr_`

```
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
        i64 offset = indptr_[row_id];
        i32 nnz = indptr_[row_id + 1] - offset;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `infinity`

```

export module infinity_core:sparse_util;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:sparse_util;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `infinity_exception`

```
import :knn_result_handler;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `keep_idxes`

```

    void Init(const std::vector<size_t> &keep_idxes, const DataType *data, const IdxType *indices) {
        nnz_ = keep_idxes.size();
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `knn_result_handler`

```
import :sparse_vector_distance;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Load`

```

    static SparseMatrix Load(LocalFileHandle &file_handle) {
        i64 nrow = 0;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `LocalFileHandle`

```

    static SparseMatrix Load(LocalFileHandle &file_handle) {
        i64 nrow = 0;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;

```

[↑ Back to docs](sparse_util_cppm_docs.md)


## M

### `make_unique`

```
        nnz_ = keep_idxes.size();
        indices_ = std::make_unique_for_overwrite<IdxType[]>(nnz_);
        data_ = std::make_unique_for_overwrite<D...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `make_unique_for_overwrite`

```
        nnz_ = keep_idxes.size();
        indices_ = std::make_unique_for_overwrite<IdxType[]>(nnz_);
        data_ = std::make_unique_for_overwrite<D...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `mat`

```
public:
    SparseMatrixIter(const SparseMatrix<DataT, IdxT> &mat) : mat_(mat) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `mat_`

```
public:
    SparseMatrixIter(const SparseMatrix<DataT, IdxT> &mat) : mat_(mat) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `module`

```

export module infinity_core:sparse_util;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `move`

```
        file_handle.Read(data.get(), sizeof(DataT) * nnz);
        return {std::move(data), std::move(indices), std::move(indptr), nrow, ncol, nnz};
 ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## N

### `Next`

```

    bool HasNext() { return row_i_ < mat_.nrow_; }

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `ncol`

```
        i64 nrow = 0;
        i64 ncol = 0;
        i64 nnz = 0;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `ncol_`

```
        file_handle.Append(&nrow_, sizeof(nrow_));
        file_handle.Append(&ncol_, sizeof(ncol_));
        file_handle.Append(&nnz_, sizeof(nnz_));
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `nnz`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `nnz_`

```

    SparseVecRef(i32 nnz, const IdxT *indices, const DataT *data) : nnz_(nnz), indices_(indices), data_(data) {}

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `nrow`

```
    static SparseMatrix Load(LocalFileHandle &file_handle) {
        i64 nrow = 0;
        i64 ncol = 0;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `nrow_`

```
    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&nrow_, sizeof(nrow_));
        file_handle.Append(&ncol_, sizeof(ncol_...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `nullptr`

```
    i32 nnz_ = 0;
    const IdxType *indices_ = nullptr;
    const DataType *data_ = nullptr;
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `offset`

```
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
        i64 offset = indptr_[row_id];
        i32 nnz = indptr_[row_id + 1] - offset;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `offset_`

```
        ++row_i_;
        offset_ = mat_.indptr_[row_i_];
    }
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## P

### `pair`

```
    template <typename DataT, typename IdxT>
    static std::pair<std::vector<u32>, std::vector<DataT>>
    Rerank(const SparseMatrix<DataT, IdxT> &ma...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `private`

```

private:
    const SparseMatrix<DataT, IdxT> &mat_;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `public`

```
struct SparseMatrix {
public:
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## Q

### `query`

```
    static std::pair<std::vector<u32>, std::vector<DataT>>
    Rerank(const SparseMatrix<DataT, IdxT> &mat, const SparseVecRef<DataT, IdxT> &query, st...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `query_id`

```
            DataT score = SparseVecUtil::DistanceIP(query, vec);
            result_handler.AddResult(0 /*query_id*/, score, row_id);
        }
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `query_n`

```

        HeapResultHandler<CompareMin<DataT, u32>> result_handler(1 /*query_n*/, topk, result_score.data(), result.data());
        for (u32 row_id : ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## R

### `Read`

```
        i64 nnz = 0;
        file_handle.Read(&nrow, sizeof(nrow));
        file_handle.Read(&ncol, sizeof(ncol));
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `Rerank`

```
    static std::pair<std::vector<u32>, std::vector<DataT>>
    Rerank(const SparseMatrix<DataT, IdxT> &mat, const SparseVecRef<DataT, IdxT> &query, st...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `reinterpret_cast`

```
        i32 nnz = indptr_[row_id + 1] - offset;
        const auto *indices = reinterpret_cast<const IdxT *>(indices_.get() + offset);
        const f...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `reset`

```
    void Clear() {
        data_.reset();
        indices_.reset();
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `result`

```
import :sparse_vector_distance;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `result_handler`

```
import :sparse_vector_distance;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `result_score`

```
        std::vector<u32> result(topk);
        std::vector<DataT> result_score(topk);

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `return`

```

    SparseVecRef<DataT, IdxT> ToRef() const { return {nnz_, indices_.get(), data_.get()}; }
};
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `row`

```
public:
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
        i64 offset = indptr_[row_id];
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `row_i_`

```

    bool HasNext() { return row_i_ < mat_.nrow_; }

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `row_id`

```
public:
    SparseVecRef<DataT, IdxT> at(i64 row_id) const {
        i64 offset = indptr_[row_id];
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## S

### `Save`

```

    void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&nrow_, sizeof(nrow_));
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseIPDistance`

```
    static DataT DistanceIP(const SparseVecRef<DataT, IdxT> &vec1, const SparseVecRef<DataT, IdxT> &vec2) {
        return SparseIPDistance(vec1.data_...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseMatrix`

```
export template <typename DataT, typename IdxT>
struct SparseMatrix {
public:
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseMatrixIter`

```
export template <typename DataT, typename IdxT>
class SparseMatrixIter {
public:
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseVec`

```
export template <typename DataT, typename IdxT>
struct SparseVecRef {
    using DataType = DataT;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseVecEle`

```
export template <typename DataType, typename IdxType>
struct SparseVecEle {
    SparseVecEle() = default;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseVecRef`

```
export template <typename DataT, typename IdxT>
struct SparseVecRef {
    using DataType = DataT;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `SparseVecUtil`

```

export struct SparseVecUtil {
    template <typename DataT, typename IdxT>
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `score`

```
        std::vector<u32> result(topk);
        std::vector<DataT> result_score(topk);

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `size`

```

    void Init(const std::vector<size_t> &keep_idxes, const DataType *data, const IdxType *indices) {
        nnz_ = keep_idxes.size();
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `size_t`

```

    void Init(const std::vector<size_t> &keep_idxes, const DataType *data, const IdxType *indices) {
        nnz_ = keep_idxes.size();
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `sizeof`

```
        i64 nnz = 0;
        file_handle.Read(&nrow, sizeof(nrow));
        file_handle.Read(&ncol, sizeof(ncol));
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `sparse_util`

```

export module infinity_core:sparse_util;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `sparse_vector_distance`

```

import :sparse_vector_distance;
import :knn_result_handler;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `static`

```

    static SparseMatrix Load(LocalFileHandle &file_handle) {
        i64 nrow = 0;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `std`

```
    i32 nnz_ = 0;
    std::unique_ptr<IdxT[]> indices_;
    std::unique_ptr<DataT[]> data_;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `stored`

```
    std::unique_ptr<IdxT[]> indices_{};
    std::unique_ptr<i64[]> indptr_{}; // row i's data and indice is stored in data_[indptr_[i]:indptr_[i+1]], ...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `struct`

```
export template <typename DataT, typename IdxT>
struct SparseVecRef {
    using DataType = DataT;
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## T

### `ToRef`

```

    SparseVecRef<DataT, IdxT> ToRef() const { return {nnz_, indices_.get(), data_.get()}; }
};
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `template`

```

export template <typename DataT, typename IdxT>
struct SparseVecRef {
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `topk`

```
    static std::pair<std::vector<u32>, std::vector<DataT>>
    Rerank(const SparseMatrix<DataT, IdxT> &mat, const SparseVecRef<DataT, IdxT> &query, st...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `typename`

```

export template <typename DataT, typename IdxT>
struct SparseVecRef {
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `UnrecoverableError`

```
        if (indptr[nrow] != nnz) {
            UnrecoverableError("Invalid indptr.");
        }
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `u32`

```
    template <typename DataT, typename IdxT>
    static std::pair<std::vector<u32>, std::vector<DataT>>
    Rerank(const SparseMatrix<DataT, IdxT> &ma...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `unique_ptr`

```
    i32 nnz_ = 0;
    std::unique_ptr<IdxT[]> indices_;
    std::unique_ptr<DataT[]> data_;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `using`

```
struct SparseVecRef {
    using DataType = DataT;
    using IdxType = IdxT;
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `val`

```
        if (indptr[nrow] != nnz) {
            UnrecoverableError("Invalid indptr.");
        }
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `vec`

```

import :sparse_vector_distance;
import :knn_result_handler;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `vec1`

```
    template <typename DataT, typename IdxT>
    static DataT DistanceIP(const SparseVecRef<DataT, IdxT> &vec1, const SparseVecRef<DataT, IdxT> &vec2)...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `vec2`

```
    template <typename DataT, typename IdxT>
    static DataT DistanceIP(const SparseVecRef<DataT, IdxT> &vec1, const SparseVecRef<DataT, IdxT> &vec2)...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `vector`

```

import :sparse_vector_distance;
import :knn_result_handler;
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `void`

```

    void Init(const std::vector<size_t> &keep_idxes, const DataType *data, const IdxType *indices) {
        nnz_ = keep_idxes.size();
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_util_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_util_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
