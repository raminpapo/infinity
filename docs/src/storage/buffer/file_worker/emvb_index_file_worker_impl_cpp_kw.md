# Keywords Index: emvb_index_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/emvb_index_file_worker_impl.cpp`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void EMVBIndexFileWorker::AllocateInMemory() {
    if (data_) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &data_type = column_def_->type();
    if (data_type->type() != LogicalType::kTensor) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `bool`

```

bool EMVBIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    auto *index = static_cast<EMVBInd...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `column`

```
import knn_expr;
import column_def;
import internal_types;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `column_def`

```
import knn_expr;
import column_def;
import internal_types;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `column_def_`

```
    }
    const auto &data_type = column_def_->type();
    if (data_type->type() != LogicalType::kTensor) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `column_embedding_dim`

```
    }
    const auto column_embedding_dim = column_embedding_info->Dimension();
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get(...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `column_embedding_info`

```
    }
    const EmbeddingInfo *column_embedding_info = GetEmbeddingInfo();
    if (column_embedding_info->Type() != EmbeddingDataType::kElemFloat) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `const`

```
    }
    const auto &data_type = column_def_->type();
    if (data_type->type() != LogicalType::kTensor) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `create_index_info`

```
import embedding_info;
import create_index_info;
import knn_expr;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `created`

```
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVB Index should be created on Tensor column now.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool EMVBIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    auto *index = static_cast<EMVBInd...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Dimension`

```
    }
    const auto column_embedding_dim = column_embedding_info->Dimension();
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get(...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `data_`

```
EMVBIndexFileWorker::~EMVBIndexFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `data_type`

```
    }
    const auto &data_type = column_def_->type();
    if (data_type->type() != LogicalType::kTensor) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `delete`

```
    auto index = static_cast<EMVBIndex *>(data_);
    delete index;
    data_ = nullptr;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `dimension`

```
    if (column_embedding_dim % residual_pq_subspace_num != 0) {
        const auto error_msg = fmt::format("The dimension of the column embedding shou...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `divisible`

```
    if (column_embedding_dim % residual_pq_subspace_num != 0) {
        const auto error_msg = fmt::format("The dimension of the column embedding shou...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## E

### `EMVB`

```

EMVBIndexFileWorker::~EMVBIndexFileWorker() {
    if (data_ != nullptr) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `EMVBIndex`

```

EMVBIndexFileWorker::~EMVBIndexFileWorker() {
    if (data_ != nullptr) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `EMVBIndexFileWorker`

```

EMVBIndexFileWorker::~EMVBIndexFileWorker() {
    if (data_ != nullptr) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `EmbeddingDataType`

```
    const EmbeddingInfo *column_embedding_info = GetEmbeddingInfo();
    if (column_embedding_info->Type() != EmbeddingDataType::kElemFloat) {
       ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `EmbeddingInfo`

```
    }
    const EmbeddingInfo *column_embedding_info = GetEmbeddingInfo();
    if (column_embedding_info->Type() != EmbeddingDataType::kElemFloat) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;
import create_index_info;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import create_index_info;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `emvb_index`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `emvb_index_file_worker`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `emvb_product_quantization`

```
import :file_worker_type;
import :emvb_product_quantization;
import :status;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `error_msg`

```
    if (column_embedding_dim % residual_pq_subspace_num != 0) {
        const auto error_msg = fmt::format("The dimension of the column embedding shou...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## F

### `FileWorkerSaveCtx`

```

bool EMVBIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    auto *index = static_cast<EMVBInd...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Float`

```
    const EmbeddingInfo *column_embedding_info = GetEmbeddingInfo();
    if (column_embedding_info->Type() != EmbeddingDataType::kElemFloat) {
       ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
    auto *index = static_cast<EMVBIndex *>(data_);
    index->SaveIndexInner(*file_handle_);
    prepare_success = true;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `file_size`

```

void EMVBIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `file_worker`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `file_worker_type`

```
import :infinity_exception;
import :file_worker_type;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `fmt`

```
    if (column_embedding_dim % residual_pq_subspace_num != 0) {
        const auto error_msg = fmt::format("The dimension of the column embedding shou...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `format`

```
    if (column_embedding_dim % residual_pq_subspace_num != 0) {
        const auto error_msg = fmt::format("The dimension of the column embedding shou...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void EMVBIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## G

### `GetEmbeddingInfo`

```
    }
    const EmbeddingInfo *column_embedding_info = GetEmbeddingInfo();
    if (column_embedding_info->Type() != EmbeddingDataType::kElemFloat) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `get`

```
    const auto column_embedding_dim = column_embedding_info->Dimension();
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get());
  ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Index`

```

EMVBIndexFileWorker::~EMVBIndexFileWorker() {
    if (data_ != nullptr) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `IndexEMVB`

```
    const auto column_embedding_dim = column_embedding_info->Dimension();
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get());
  ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `IndexType`

```
    }
    if (index_base_->index_type_ != IndexType::kEMVB) {
        UnrecoverableError("Index type is mismatched");
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `InvalidParameter`

```
                                           residual_pq_subspace_num);
        RecoverableError(Status::InvalidParameter(error_msg));
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `import`

```

import :emvb_index_file_worker;
import :index_file_worker;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `index`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `index_base`

```
import :file_worker;
import :index_base;
import :emvb_index;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `index_base_`

```
    }
    if (index_base_->index_type_ != IndexType::kEMVB) {
        UnrecoverableError("Index type is mismatched");
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `index_emvb`

```
import :emvb_index;
import :index_emvb;
import :infinity_exception;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `index_file_worker`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `index_type_`

```
    }
    if (index_base_->index_type_ != IndexType::kEMVB) {
        UnrecoverableError("Index type is mismatched");
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_emvb;
import :infinity_exception;
import :file_worker_type;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `internal_types`

```
import column_def;
import internal_types;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `knn_expr`

```
import create_index_info;
import knn_expr;
import column_def;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `LogicalType`

```
    const auto &data_type = column_def_->type();
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVB Index should be...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import embedding_info;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `mismatched`

```
    if (index_base_->index_type_ != IndexType::kEMVB) {
        UnrecoverableError("Index type is mismatched");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `module`

```

module infinity_core:emvb_index_file_worker.impl;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    data_ = static_cast<void *>(new EMVBIndex(start_segment_offset_, column_embedding_dim, residual_pq_subspace_num, residual_pq_subspace_bits))...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `now`

```
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVB Index should be created on Tensor column now.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `nullptr`

```
EMVBIndexFileWorker::~EMVBIndexFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool EMVBIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    auto *index = static_cast<EMVBInd...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## R

### `ReadFromFileImpl`

```

void EMVBIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `ReadIndexInner`

```
    data_ = static_cast<void *>(index);
    index->ReadIndexInner(*file_handle_);
}
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `RecoverableError`

```
                                           residual_pq_subspace_num);
        RecoverableError(Status::InvalidParameter(error_msg));
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `residual_pq_subspace_bits`

```
    const auto residual_pq_subspace_num = index_emvb->residual_pq_subspace_num_;
    const auto residual_pq_subspace_bits = index_emvb->residual_pq_su...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `residual_pq_subspace_bits_`

```
    const auto residual_pq_subspace_num = index_emvb->residual_pq_subspace_num_;
    const auto residual_pq_subspace_bits = index_emvb->residual_pq_su...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `residual_pq_subspace_num`

```
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get());
    const auto residual_pq_subspace_num = index_emvb->residual_pq_subspace_n...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `residual_pq_subspace_num_`

```
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get());
    const auto residual_pq_subspace_num = index_emvb->residual_pq_subspace_n...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `return`

```
    prepare_success = true;
    return true;
}
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## S

### `SaveIndexInner`

```
    auto *index = static_cast<EMVBIndex *>(data_);
    index->SaveIndexInner(*file_handle_);
    prepare_success = true;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Status`

```
                                           residual_pq_subspace_num);
        RecoverableError(Status::InvalidParameter(error_msg));
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `should`

```
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVB Index should be created on Tensor column now.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `size_t`

```

void EMVBIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `start_segment_offset_`

```
    }
    data_ = static_cast<void *>(new EMVBIndex(start_segment_offset_, column_embedding_dim, residual_pq_subspace_num, residual_pq_subspace_bits))...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    const auto column_embedding_dim = column_embedding_info->Dimension();
    const auto *index_emvb = static_cast<IndexEMVB *>(index_base_.get());
  ...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `status`

```
import :emvb_product_quantization;
import :status;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## T

### `Tensor`

```
    const auto &data_type = column_def_->type();
    if (data_type->type() != LogicalType::kTensor) {
        UnrecoverableError("EMVB Index should be...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `The`

```
    if (column_embedding_dim % residual_pq_subspace_num != 0) {
        const auto error_msg = fmt::format("The dimension of the column embedding shou...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `Type`

```
    }
    if (index_base_->index_type_ != IndexType::kEMVB) {
        UnrecoverableError("Index type is mismatched");
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool EMVBIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    auto *index = static_cast<EMVBInd...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `true`

```
    index->SaveIndexInner(*file_handle_);
    prepare_success = true;
    return true;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `type`

```
import :infinity_exception;
import :file_worker_type;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `type_info`

```

const EmbeddingInfo *EMVBIndexFileWorker::GetEmbeddingInfo() const { return static_cast<EmbeddingInfo *>(column_def_->type()->type_info().get()); }

```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `void`

```

void EMVBIndexFileWorker::AllocateInMemory() {
    if (data_) {
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool EMVBIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    auto *index = static_cast<EMVBInd...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
