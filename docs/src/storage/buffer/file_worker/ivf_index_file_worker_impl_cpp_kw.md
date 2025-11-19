# Keywords Index: ivf_index_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/ivf_index_file_worker_impl.cpp`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void IVFIndexFileWorker::AllocateInMemory() {
    if (data_) [[unlikely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `Already`

```
    if (data_) [[unlikely]] {
        UnrecoverableError("AllocateInMemory: Already allocated.");
    }
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_) [[unlikely]] {
        UnrecoverableError("AllocateInMemory: Already allocated.");
    }
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `auto`

```
    if (data_) [[likely]] {
        auto index = static_cast<IVFIndexInChunk *>(data_);
        delete index;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `bool`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `column_def_`

```
    }
    data_ = static_cast<void *>(IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get()));
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `const`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    } else {
        UnrecoverableError("FreeInMemory: Data is not allocated.");
    }
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `data_`

```
IVFIndexFileWorker::~IVFIndexFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `delete`

```
        auto index = static_cast<IVFIndexInChunk *>(data_);
        delete index;
        data_ = nullptr;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `deleted`

```
        data_ = nullptr;
        LOG_TRACE("Finished IVFIndexFileWorker::FreeInMemory(), deleted data_ ptr.");
    } else {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `else`

```
        LOG_TRACE("Finished IVFIndexFileWorker::FreeInMemory(), deleted data_ ptr.");
    } else {
        UnrecoverableError("FreeInMemory: Data is n...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## F

### `FileWorkerSaveCtx`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `Finished`

```
        data_ = nullptr;
        LOG_TRACE("Finished IVFIndexFileWorker::FreeInMemory(), deleted data_ ptr.");
    } else {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
        auto index = static_cast<IVFIndexInChunk *>(data_);
        index->SaveIndexInner(*file_handle_);
        prepare_success = true;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `file_size`

```

void IVFIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (!data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `file_worker`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void IVFIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (!data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## G

### `GetNewIVFIndexInChunk`

```
    }
    data_ = static_cast<void *>(IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get()));
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `get`

```
    }
    data_ = static_cast<void *>(IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get()));
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## I

### `IVFIndexFileWorker`

```

IVFIndexFileWorker::~IVFIndexFileWorker() {
    if (data_ != nullptr) {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `IVFIndexInChunk`

```
    }
    data_ = static_cast<void *>(IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get()));
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `import`

```

import :ivf_index_file_worker;
import :index_file_worker;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `index`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `index_base`

```
import :logger;
import :index_base;
import :ivf_index_data;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `index_base_`

```
    }
    data_ = static_cast<void *>(IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get()));
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `index_file_worker`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :ivf_index_data;
import :infinity_exception;
import :persistence_manager;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `ivf_index_data`

```
import :index_base;
import :ivf_index_data;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `ivf_index_file_worker`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `LOG_TRACE`

```
        data_ = nullptr;
        LOG_TRACE("Finished IVFIndexFileWorker::FreeInMemory(), deleted data_ ptr.");
    } else {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `likely`

```
void IVFIndexFileWorker::AllocateInMemory() {
    if (data_) [[unlikely]] {
        UnrecoverableError("AllocateInMemory: Already allocated.");
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `logger`

```
import :file_worker;
import :logger;
import :index_base;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `module`

```

module infinity_core:ivf_index_file_worker.impl;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `nullptr`

```
IVFIndexFileWorker::~IVFIndexFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :infinity_exception;
import :persistence_manager;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `ptr`

```
IVFIndexFileWorker::~IVFIndexFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## R

### `ReadFromFileImpl`

```

void IVFIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (!data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `ReadIndexInner`

```
        auto index = IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get());
        index->ReadIndexInner(*file_handle_);
     ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `return`

```
    }
    return true;
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## S

### `SaveIndexInner`

```
        auto index = static_cast<IVFIndexInChunk *>(data_);
        index->SaveIndexInner(*file_handle_);
        prepare_success = true;
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `size_t`

```

void IVFIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (!data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    }
    data_ = static_cast<void *>(IVFIndexInChunk::GetNewIVFIndexInChunk(index_base_.get(), column_def_.get()));
}
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `true`

```
        index->SaveIndexInner(*file_handle_);
        prepare_success = true;
        LOG_TRACE("Finished WriteToFileImpl(bool &prepare_success).");
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_) [[unlikely]] {
        UnrecoverableError("AllocateInMemory: Already allocated.");
    }
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `unlikely`

```
void IVFIndexFileWorker::AllocateInMemory() {
    if (data_) [[unlikely]] {
        UnrecoverableError("AllocateInMemory: Already allocated.");
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `void`

```

void IVFIndexFileWorker::AllocateInMemory() {
    if (data_) [[unlikely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool IVFIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_) [[likely]] {
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
