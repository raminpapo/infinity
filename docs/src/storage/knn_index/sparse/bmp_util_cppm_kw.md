# Keywords Index: bmp_util.cppm

**Source:** `src/storage/knn_index/sparse/bmp_util.cppm`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `alpha_`

```
export struct BmpSearchOptions {
    f32 alpha_ = 1.0;
    f32 beta_ = 1.0;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPBlockID`

```

export using BMPBlockID = i32;
export using BMPBlockOffset = u8;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPBlockOffset`

```
export using BMPBlockID = i32;
export using BMPBlockOffset = u8;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPCompressType`

```

export enum class BMPCompressType : i8 {
    kRaw = 0,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPCompressTypeFromString`

```

export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPCompressTypeToString`

```

export std::string BMPCompressTypeToString(BMPCompressType compress_type) {
    switch (compress_type) {
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPDocID`

```

export using BMPDocID = u32;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPOptimizeOptions`

```

export struct BMPOptimizeOptions {
    i32 topk_ = 0;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPOwnMem`

```

export enum class BMPOwnMem : i8 {
    kTrue = 0,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BMPUtil`

```

export class BMPUtil {
public:
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `BmpSearchOptions`

```
}
export struct BmpSearchOptions {
    f32 alpha_ = 1.0;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `beta_`

```
    f32 alpha_ = 1.0;
    f32 beta_ = 1.0;
    bool use_tail_ = true;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `bmp_util`

```

export module infinity_core:bmp_util;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `bool`

```
    f32 beta_ = 1.0;
    bool use_tail_ = true;
    bool use_lock_ = true;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `bp_reorder_`

```
    i32 topk_ = 0;
    bool bp_reorder_ = false;
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `case`

```
    switch (compress_type) {
        case BMPCompressType::kRaw: {
            return "raw";
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `class`

```

export enum class BMPCompressType : i8 {
    kRaw = 0,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `compress`

```

export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `compress_type`

```

export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `compress_type_str`

```

export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `const`

```
    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## D

### `data`

```

    T *data() { return vec_.data(); }
    const T *data() const { return vec_.data(); }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `default`

```
public:
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `else`

```
        return BMPCompressType::kRaw;
    } else if (compress_type_str == "compress") {
        return BMPCompressType::kCompressed;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `enum`

```

export enum class BMPCompressType : i8 {
    kRaw = 0,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `exchange`

```

    std::vector<T> exchange(std::vector<T> vec) { return std::exchange(vec_, std::move(vec)); }

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `export`

```

export module infinity_core:bmp_util;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## F

### `f32`

```
export struct BmpSearchOptions {
    f32 alpha_ = 1.0;
    f32 beta_ = 1.0;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `false`

```
    i32 topk_ = 0;
    bool bp_reorder_ = false;
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `forward`

```
    void push_back(U &&val) {
        vec_.push_back(std::forward<U>(val));
    }
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `InitParameter`

```
public:
    static BmpSearchOptions ParseBmpSearchOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `Invalid`

```
    kCompressed = 1,
    kInvalid = 2,
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `i32`

```

export using BMPBlockID = i32;
export using BMPBlockOffset = u8;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `idx`

```

    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `infinity`

```

export module infinity_core:bmp_util;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bmp_util;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](bmp_util_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_util_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `module`

```

export module infinity_core:bmp_util;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `move`

```
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `nullptr`

```
private:
    const T *ptr_ = nullptr;
    size_t size_ = 0;
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## O

### `OwnMem`

```

export enum class BMPOwnMem : i8 {
    kTrue = 0,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `operator`

```

    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `opt_params`

```
public:
    static BmpSearchOptions ParseBmpSearchOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `optional`

```

    static std::optional<BMPOptimizeOptions> ParseBMPOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## P

### `ParseBMPOptimizeOptions`

```

    static std::optional<BMPOptimizeOptions> ParseBMPOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `ParseBmpSearchOptions`

```
public:
    static BmpSearchOptions ParseBmpSearchOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `private`

```

private:
    std::vector<T> vec_;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `ptr`

```
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `ptr_`

```
    VecPtr() = default;
    VecPtr(const T *ptr, size_t size) : ptr_(ptr), size_(size) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `public`

```
class VecPtr<T, BMPOwnMem::kTrue> {
public:
    VecPtr() = default;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `push_back`

```
    template <typename U>
    void push_back(U &&val) {
        vec_.push_back(std::forward<U>(val));
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## R

### `raw`

```
export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
        return BMPComp...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `raww`

```
export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
        return BMPComp...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `return`

```

    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `size`

```

    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `size_`

```

    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `size_t`

```

    T &operator[](size_t idx) { return vec_[idx]; }
    const T &operator[](size_t idx) const { return vec_[idx]; }
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `statement_common`

```

import statement_common;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `static`

```
public:
    static BmpSearchOptions ParseBmpSearchOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `std`

```
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `string`

```

export BMPCompressType BMPCompressTypeFromString(const std::string &compress_type_str) {
    if (compress_type_str == "raww") {
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `struct`

```
}
export struct BmpSearchOptions {
    f32 alpha_ = 1.0;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `switch`

```
export std::string BMPCompressTypeToString(BMPCompressType compress_type) {
    switch (compress_type) {
        case BMPCompressType::kRaw: {
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `template`

```

export template <typename T, BMPOwnMem OwnMem>
class VecPtr {};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `topk_`

```
export struct BMPOptimizeOptions {
    i32 topk_ = 0;
    bool bp_reorder_ = false;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `true`

```
    f32 beta_ = 1.0;
    bool use_tail_ = true;
    bool use_lock_ = true;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `typename`

```

export template <typename T, BMPOwnMem OwnMem>
class VecPtr {};
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `u32`

```

export using BMPDocID = u32;

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `unique_ptr`

```
public:
    static BmpSearchOptions ParseBmpSearchOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params);

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `use_lock_`

```
    bool use_tail_ = true;
    bool use_lock_ = true;
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `use_tail_`

```
    f32 beta_ = 1.0;
    bool use_tail_ = true;
    bool use_lock_ = true;
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `using`

```

export using BMPBlockID = i32;
export using BMPBlockOffset = u8;
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## V

### `VecPtr`

```
export template <typename T, BMPOwnMem OwnMem>
class VecPtr {};

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `val`

```
    kCompressed = 1,
    kInvalid = 2,
};
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `vec`

```
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `vec_`

```
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `vector`

```
    VecPtr() = default;
    VecPtr(std::vector<T> ptr) : vec_(std::move(ptr)) {}

```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `void`

```
    template <typename U>
    void push_back(U &&val) {
        vec_.push_back(std::forward<U>(val));
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_util_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_util_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
