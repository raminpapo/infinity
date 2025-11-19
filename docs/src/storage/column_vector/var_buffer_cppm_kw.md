# Keywords Index: var_buffer.cppm

**Source:** `src/storage/column_vector/var_buffer.cppm`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `Append`

```
public:
    size_t Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success = nullptr);

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `BufferHandle`

```
    std::unique_ptr<VarBuffer> mem_buffer_;
    std::optional<BufferHandle> buffer_handle_;
    BufferObj *outline_buffer_obj_ = nullptr;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `BufferManager`

```

class BufferManager;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `BufferObj`

```

    VarBuffer(BufferObj *buffer_obj) : buffer_size_prefix_sum_({0}), buffer_obj_(buffer_obj) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `BufferType`

```
public:
    VarBufferManager() : type_(BufferType::kBuffer), mem_buffer_(nullptr) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `bool`

```
public:
    size_t Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success = nullptr);

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffer`

```

export module infinity_core:var_buffer;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffer_handle_`

```
    std::unique_ptr<VarBuffer> mem_buffer_;
    std::optional<BufferHandle> buffer_handle_;
    BufferObj *outline_buffer_obj_ = nullptr;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffer_obj`

```

import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffer_obj_`

```

    VarBuffer(BufferObj *buffer_obj) : buffer_size_prefix_sum_({0}), buffer_obj_(buffer_obj) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffer_size_prefix_sum_`

```

    VarBuffer(BufferObj *buffer_obj) : buffer_size_prefix_sum_({0}), buffer_obj_(buffer_obj) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `buffers_`

```
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0, size}), buffer_obj_(buffer_obj) {
    ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `called`

```

    // this is called by VarFileWorker
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `char`

```
    // this is called by VarFileWorker
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0,...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `class`

```

class BufferManager;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `const`

```

    VarBuffer(BufferObj *buffer_obj, const char *buffer, size_t size) : buffer_size_prefix_sum_({0, size}), buffer_obj_(buffer_obj) {
        buffers...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## D

### `data`

```

    size_t Append(const char *data, size_t size, bool *free_success = nullptr);

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `default`

```
public:
    VarBuffer() = default;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `enum`

```

    enum class BufferType {
        kBuffer,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `export`

```

export module infinity_core:var_buffer;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `free_success`

```
public:
    size_t Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success = nullptr);

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `friend`

```
export class VarBuffer {
    friend class VarFileWorker;

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## G

### `Get`

```

    const char *Get(size_t offset, size_t size) const;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `GetInnerMutNoLock`

```
private:
    VarBuffer *GetInnerMutNoLock();

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `GetInnerNoLock`

```

    const VarBuffer *GetInnerNoLock();

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `GetSize`

```

    size_t GetSize(size_t row_cnt) const;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `get`

```
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0, size}), buffer_obj_(buffer_obj) {
    ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `import`

```

import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `infinity`

```

export module infinity_core:var_buffer;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:var_buffer;

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `mem_buffer_`

```
public:
    VarBufferManager() : type_(BufferType::kBuffer), mem_buffer_(nullptr) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `module`

```

export module infinity_core:var_buffer;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `move`

```
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0, size}), buffer_obj_(buffer_obj) {
    ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::shared_mutex mtx_;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `mutable`

```
private:
    mutable std::shared_mutex mtx_;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `mutex`

```
private:
    mutable std::shared_mutex mtx_;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `mutex_`

```

    mutable std::mutex mutex_;
};
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `nullptr`

```
public:
    size_t Append(std::unique_ptr<char[]> buffer, size_t size, bool *free_success = nullptr);

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `offset`

```

    const char *Get(size_t offset, size_t size) const;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `operator`

```

    VarBuffer &operator=(VarBuffer &&other) {
        if (this != &other) {
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `optional`

```
    std::unique_ptr<VarBuffer> mem_buffer_;
    std::optional<BufferHandle> buffer_handle_;
    BufferObj *outline_buffer_obj_ = nullptr;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `other`

```

    VarBuffer(VarBuffer &&other)
        : buffers_(std::move(other.buffers_)), buffer_size_prefix_sum_(std::move(other.buffer_size_prefix_sum_)), bu...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `outline_buffer_obj`

```

    VarBufferManager(BufferObj *outline_buffer_obj);

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `outline_buffer_obj_`

```
    std::optional<BufferHandle> buffer_handle_;
    BufferObj *outline_buffer_obj_ = nullptr;

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `private`

```

private:
    mutable std::shared_mutex mtx_;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `ptr`

```
    // this is called by VarFileWorker
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0,...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `public`

```

public:
    VarBuffer() = default;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `push_back`

```
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0, size}), buffer_obj_(buffer_obj) {
    ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `row_cnt`

```

    size_t GetSize(size_t row_cnt) const;

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `SetToCatalog`

```

    void SetToCatalog(BufferObj *outline_buffer_obj);

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `shared_mutex`

```
private:
    mutable std::shared_mutex mtx_;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `size`

```

    VarBuffer(BufferObj *buffer_obj) : buffer_size_prefix_sum_({0}), buffer_obj_(buffer_obj) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `size_t`

```
    // this is called by VarFileWorker
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0,...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `std`

```
    // this is called by VarFileWorker
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0,...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## T

### `TotalSize`

```

    size_t TotalSize() const;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `type_`

```
public:
    VarBufferManager() : type_(BufferType::kBuffer), mem_buffer_(nullptr) {}

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `unique_ptr`

```
    // this is called by VarFileWorker
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0,...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## V

### `VarBuffer`

```

export class VarBuffer {
    friend class VarFileWorker;
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `VarBufferManager`

```

export class VarBufferManager {
public:
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `VarFileWorker`

```
export class VarBuffer {
    friend class VarFileWorker;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `var_buffer`

```

export module infinity_core:var_buffer;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `variant`

```

    std::variant<std::vector<std::unique_ptr<char[]>>, const char *> buffers_;
    std::vector<size_t> buffer_size_prefix_sum_ = {0};
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `vector`

```
    VarBuffer(BufferObj *buffer_obj, std::unique_ptr<char[]> buffer, size_t size) : buffer_size_prefix_sum_({0, size}), buffer_obj_(buffer_obj) {
    ...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `void`

```

    void SetToCatalog(BufferObj *outline_buffer_obj);

```

[↑ Back to docs](var_buffer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `Write`

```

    size_t Write(char *ptr) const;

```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
