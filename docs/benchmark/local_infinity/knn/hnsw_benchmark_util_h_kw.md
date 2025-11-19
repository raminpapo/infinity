# Keywords Index: hnsw_benchmark_util.h

**Source:** `benchmark/local_infinity/knn/hnsw_benchmark_util.h`
**Total Keywords:** 97

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `auto`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `benchmark`

```

namespace benchmark {

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `compat`

```
import infinity_core;
import std.compat;

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `const`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## D

### `DecodeFvecsDataset`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `data`

```
    size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
    auto data = std::make_unique_for_overwrite<T[]>(vec_num * dim);
    for (size_t ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `dim`

```
    }
    i32 dim = 0;
    file_handle->Read(&dim, sizeof(dim));
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `dim1`

```
        file_handle->Read(data.get() + i * dim, dim * sizeof(T));
        i32 dim1 = 0;
        file_handle->Read(&dim1, sizeof(dim1));
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## F

### `FileAccessMode`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `FileSize`

```
    file_handle->Read(&dim, sizeof(dim));
    size_t file_size = file_handle->FileSize();
    size_t vec_num = file_size / (dim * sizeof(T) + sizeof(d...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `file_handle`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `file_size`

```
    file_handle->Read(&dim, sizeof(dim));
    size_t file_size = file_handle->FileSize();
    size_t vec_num = file_size / (dim * sizeof(T) + sizeof(d...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `filesystem`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## G

### `get`

```
    for (size_t i = 0; i < vec_num - 1; ++i) {
        file_handle->Read(data.get() + i * dim, dim * sizeof(T));
        i32 dim1 = 0;
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `i32`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `import`

```

import infinity_core;
import std.compat;
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `infinity`

```

import infinity_core;
import std.compat;
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `infinity_core`

```

import infinity_core;
import std.compat;
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## M

### `make_unique_for_overwrite`

```
    size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
    auto data = std::make_unique_for_overwrite<T[]>(vec_num * dim);
    for (size_t ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `match`

```
        if (dim1 != dim) {
            UnrecoverableError("dim not match");
        }
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `move`

```
    file_handle->Read(data.get() + (vec_num - 1) * dim, dim * sizeof(T));
    return {vec_num, dim, std::move(data)};
}
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## O

### `Open`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## P

### `path`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## R

### `Read`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `return`

```
    file_handle->Read(data.get() + (vec_num - 1) * dim, dim * sizeof(T));
    return {vec_num, dim, std::move(data)};
}
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `size_t`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `sizeof`

```
    i32 dim = 0;
    file_handle->Read(&dim, sizeof(dim));
    size_t file_size = file_handle->FileSize();
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `status`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `std`

```
import infinity_core;
import std.compat;

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `string`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## T

### `template`

```

template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `tuple`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `typename`

```

template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `unique_ptr`

```
template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, sta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `VirtualStore`

```
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::O...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `vec_num`

```
    size_t file_size = file_handle->FileSize();
    size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
    auto data = std::make_unique_for...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_benchmark_util_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
