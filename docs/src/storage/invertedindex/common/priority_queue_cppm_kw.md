# Keywords Index: priority_queue.cppm

**Source:** `src/storage/invertedindex/common/priority_queue.cppm`
**Total Keywords:** 103

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `AdjustTop`

```
            heap_[1] = element;
            AdjustTop();
            return true;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `bool`

```

    virtual bool LessThan(Type a, Type b) = 0;

```

[↑ Back to docs](priority_queue_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `class`

```

export template <class Type>
class PriorityQueue {
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `const`

```

    void Initialize(const u32 max_size) {
        size_ = 0;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## D

### `DownHeap`

```
    }
    void DownHeap() {
        u32 i = 1;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `delete`

```
public:
    virtual ~PriorityQueue() { delete[] heap_; }

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `element`

```

    void Put(Type element) {
        size_++;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `else`

```
            return true;
        } else if (size_ > 0 && !LessThan(element, Top())) {
            heap_[1] = element;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `export`

```

export module infinity_core:priority_queue;

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## F

### `false`

```
        } else
            return false;
    }
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## H

### `heap_`

```
private:
    Type *heap_{nullptr};
    u32 size_{0};
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `heap_size`

```
        max_size_ = max_size;
        u32 heap_size = max_size_ + 1;
        heap_ = new Type[heap_size];
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Initialize`

```

    void Initialize(const u32 max_size) {
        size_ = 0;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Insert`

```

    bool Insert(Type element) {
        if (size_ < max_size_) {
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `infinity`

```

export module infinity_core:priority_queue;

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:priority_queue;

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](priority_queue_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `LessThan`

```
        u32 j = i >> 1;
        while (j > 0 && LessThan(node, heap_[j])) {
            heap_[i] = heap_[j];
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](priority_queue_cppm_docs.md)


## M

### `max_size`

```
    u32 size_{0};
    u32 max_size_{0};

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `max_size_`

```
    u32 size_{0};
    u32 max_size_{0};

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `module`

```

export module infinity_core:priority_queue;

```

[↑ Back to docs](priority_queue_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `new`

```
        u32 heap_size = max_size_ + 1;
        heap_ = new Type[heap_size];
    }
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `node`

```
        u32 i = size_;
        Type node = heap_[i];
        u32 j = i >> 1;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `nullptr`

```
private:
    Type *heap_{nullptr};
    u32 size_{0};
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `operator`

```

    Type operator[](u32 pos) { return heap_[pos + 1]; }

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## P

### `Pop`

```

    Type Pop() {
        if (size_ > 0) {
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `PriorityQueue`

```
export template <class Type>
class PriorityQueue {

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Put`

```

    void Put(Type element) {
        size_++;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `pos`

```

    Type operator[](u32 pos) { return heap_[pos + 1]; }

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `priority_queue`

```

export module infinity_core:priority_queue;

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `private`

```

private:
    Type *heap_{nullptr};
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `protected`

```

protected:
    PriorityQueue() {}
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `public`

```

public:
    virtual ~PriorityQueue() { delete[] heap_; }
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `result`

```
        if (size_ > 0) {
            Type result = heap_[1];
            heap_[1] = heap_[size_];
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `return`

```
            Put(element);
            return true;
        } else if (size_ > 0 && !LessThan(element, Top())) {
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Size`

```

    u32 Size() { return size_; }

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `size_`

```
    Type *heap_{nullptr};
    u32 size_{0};
    u32 max_size_{0};
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## T

### `Top`

```
            return true;
        } else if (size_ > 0 && !LessThan(element, Top())) {
            heap_[1] = element;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `Type`

```

export template <class Type>
class PriorityQueue {
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `template`

```

export template <class Type>
class PriorityQueue {
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `true`

```
            Put(element);
            return true;
        } else if (size_ > 0 && !LessThan(element, Top())) {
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `UpHeap`

```

    void UpHeap() {
        u32 i = size_;
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `u32`

```
    Type *heap_{nullptr};
    u32 size_{0};
    u32 max_size_{0};
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `virtual`

```

    virtual bool LessThan(Type a, Type b) = 0;

```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `void`

```

    void UpHeap() {
        u32 i = size_;
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `while`

```
        u32 j = i >> 1;
        while (j > 0 && LessThan(node, heap_[j])) {
            heap_[i] = heap_[j];
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](priority_queue_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](priority_queue_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
