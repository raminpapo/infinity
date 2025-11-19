# Keywords Index: vector_heap_chunk.cppm

**Source:** `src/storage/column_vector/vector_heap_chunk.cppm`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `allocator`

```

import :allocator;
import :buffer_obj;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `BufferHandle`

```
        } else {
            ptr_ = std::move(std::get<BufferHandle>(other.ptr_));
        }
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `BufferObj`

```
public:
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :infinity_exception;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `buffer_obj`

```
import :allocator;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `ChunkId`

```

export using ChunkId = i64;
export constexpr ChunkId INVALID_CHUNK_ID = -1;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `capacity`

```

    explicit VectorHeapChunk(u64 capacity) : ptr_(std::make_unique_for_overwrite<char[]>(capacity)) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `char`

```

    explicit VectorHeapChunk(u64 capacity) : ptr_(std::make_unique_for_overwrite<char[]>(capacity)) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `const`

```
export using ChunkId = i64;
export constexpr ChunkId INVALID_CHUNK_ID = -1;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `constexpr`

```
export using ChunkId = i64;
export constexpr ChunkId INVALID_CHUNK_ID = -1;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("VectorHeapChunk");
#endif
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `delete`

```

    VectorHeapChunk(const VectorHeapChunk &) = delete;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `else`

```
            ptr_ = std::move(std::get<std::unique_ptr<char[]>>(other.ptr_));
        } else {
            ptr_ = std::move(std::get<BufferHandle>(othe...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("VectorHeapChunk");
#endif
    }
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `explicit`

```
public:
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `export`

```

export module infinity_core:vector_heap_chunk;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## G

### `GetData`

```
        } else {
            return static_cast<const char *>(std::get<BufferHandle>(ptr_).GetData());
        }
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `GetDataMut`

```
        } else {
            return static_cast<char *>(std::get<BufferHandle>(ptr_).GetDataMut());
        }
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `GetPtr`

```

    const char *GetPtr() const { // Pattern Matching here
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `GetPtrMut`

```

    char *GetPtrMut() {
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("VectorHeapChunk");
#endif
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `get`

```
        if (std::holds_alternative<std::unique_ptr<char[]>>(other.ptr_)) {
            ptr_ = std::move(std::get<std::unique_ptr<char[]>>(other.ptr_))...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## H

### `here`

```

    const char *GetPtr() const { // Pattern Matching here
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `holds_alternative`

```
#endif
        if (std::holds_alternative<std::unique_ptr<char[]>>(other.ptr_)) {
            ptr_ = std::move(std::get<std::unique_ptr<char[]>>(other...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("V...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `INVALID_CHUNK_ID`

```
export using ChunkId = i64;
export constexpr ChunkId INVALID_CHUNK_ID = -1;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("VectorHeapChunk");
#endif
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `i64`

```

export using ChunkId = i64;
export constexpr ChunkId INVALID_CHUNK_ID = -1;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `ifdef`

```
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("V...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `import`

```

import :allocator;
import :buffer_obj;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `infinity`

```

export module infinity_core:vector_heap_chunk;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:vector_heap_chunk;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `infinity_exception`

```
import :buffer_handle;
import :infinity_exception;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `Load`

```
public:
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## M

### `Matching`

```

    const char *GetPtr() const { // Pattern Matching here
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `make_unique_for_overwrite`

```

    explicit VectorHeapChunk(u64 capacity) : ptr_(std::make_unique_for_overwrite<char[]>(capacity)) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `module`

```

export module infinity_core:vector_heap_chunk;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `move`

```
        if (std::holds_alternative<std::unique_ptr<char[]>>(other.ptr_)) {
            ptr_ = std::move(std::get<std::unique_ptr<char[]>>(other.ptr_))...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `operator`

```

    VectorHeapChunk &operator=(const VectorHeapChunk &) = delete;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `other`

```

    VectorHeapChunk(VectorHeapChunk &&other) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## P

### `Pattern`

```

    const char *GetPtr() const { // Pattern Matching here
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `private`

```

private:
    std::variant<std::unique_ptr<char[]>, BufferHandle> ptr_;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `ptr_`

```
public:
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `public`

```
export struct VectorHeapChunk {
public:
    explicit VectorHeapChunk(BufferObj *buffer_obj) : ptr_(buffer_obj->Load()) {
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `return`

```
        if (std::holds_alternative<std::unique_ptr<char[]>>(ptr_)) {
            return std::get<std::unique_ptr<char[]>>(ptr_).get();
        } else ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `static_cast`

```
        } else {
            return static_cast<const char *>(std::get<BufferHandle>(ptr_).GetData());
        }
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `std`

```

    explicit VectorHeapChunk(u64 capacity) : ptr_(std::make_unique_for_overwrite<char[]>(capacity)) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `struct`

```

export struct VectorHeapChunk {
public:
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `u64`

```

    explicit VectorHeapChunk(u64 capacity) : ptr_(std::make_unique_for_overwrite<char[]>(capacity)) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `unique_ptr`

```
#endif
        if (std::holds_alternative<std::unique_ptr<char[]>>(other.ptr_)) {
            ptr_ = std::move(std::get<std::unique_ptr<char[]>>(other...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `using`

```

export using ChunkId = i64;
export constexpr ChunkId INVALID_CHUNK_ID = -1;
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## V

### `VectorHeapChunk`

```

export struct VectorHeapChunk {
public:
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `variant`

```
private:
    std::variant<std::unique_ptr<char[]>, BufferHandle> ptr_;
};
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `vector_heap_chunk`

```

export module infinity_core:vector_heap_chunk;

```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](vector_heap_chunk_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
