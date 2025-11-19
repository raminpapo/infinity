# Keywords Index: ivf_index_util_func.cppm

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_util_func.cppm`
**Total Keywords:** 100

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `BFloat16T`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `ColumnEmbeddingElementT`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `column_vector`

```

import :column_vector;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `const`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `constexpr`

```
    std::pair<const f32 *, std::unique_ptr<f32[]>> dst_data_ptr;
    if constexpr (std::is_same_v<f32, ColumnEmbeddingElementT>) {
        dst_data_pt...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `dst_data_ptr`

```
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(const ColumnEmbeddingElementT *src_data_ptr, const u32 src_data_cnt) {
    std::pair<const f3...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## E

### `EmbeddingDataType`

```

template <EmbeddingDataType t>
struct EmbeddingDataTypeToCppType;
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `EmbeddingDataTypeToCppType`

```
template <EmbeddingDataType t>
struct EmbeddingDataTypeToCppType;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `EmbeddingDataTypeToCppTypeT`

```
export template <EmbeddingDataType t>
using EmbeddingDataTypeToCppTypeT = typename EmbeddingDataTypeToCppType<t>::type;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `else`

```
        dst_data_ptr.first = src_data_ptr;
    } else {
        dst_data_ptr.second = std::make_unique_for_overwrite<f32[]>(src_data_cnt);
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `export`

```

export module infinity_core:ivf_index_util_func;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## F

### `Float16T`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `f32`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `f64`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `first`

```
    if constexpr (std::is_same_v<f32, ColumnEmbeddingElementT>) {
        dst_data_ptr.first = src_data_ptr;
    } else {
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## G

### `GetF32Ptr`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `GetSearchCalcPtr`

```
export template <IsAnyOf<u8, i8, f32> QueryDataType, IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const QueryData...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `get`

```
        dst_data_ptr.second = std::make_unique_for_overwrite<f32[]>(src_data_cnt);
        dst_data_ptr.first = dst_data_ptr.second.get();
        for...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `IsAnyOf`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `import`

```

import :column_vector;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `infinity`

```

export module infinity_core:ivf_index_util_func;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ivf_index_util_func;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `is_same_v`

```
    std::pair<const f32 *, std::unique_ptr<f32[]>> dst_data_ptr;
    if constexpr (std::is_same_v<f32, ColumnEmbeddingElementT>) {
        dst_data_pt...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `ivf_index_util_func`

```

export module infinity_core:ivf_index_util_func;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## M

### `make_unique_for_overwrite`

```
    } else {
        dst_data_ptr.second = std::make_unique_for_overwrite<f32[]>(src_data_cnt);
        dst_data_ptr.first = dst_data_ptr.second.get()...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `module`

```

export module infinity_core:ivf_index_util_func;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `nullptr`

```
    if constexpr (std::is_same_v<QueryDataType, ColumnEmbeddingElementT>) {
        return {src_data_ptr, nullptr};
    } else {
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## P

### `pair`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## Q

### `QueryDataType`

```

export template <IsAnyOf<u8, i8, f32> QueryDataType, IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const QueryDat...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `return`

```
    }
    return dst_data_ptr;
}
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `second`

```
    } else {
        dst_data_ptr.second = std::make_unique_for_overwrite<f32[]>(src_data_cnt);
        dst_data_ptr.first = dst_data_ptr.second.get()...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `src_data_cnt`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `src_data_ptr`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `static_assert`

```
    } else {
        static_assert(std::is_same_v<QueryDataType, f32>);
        static_assert(IsAnyOf<ColumnEmbeddingElementT, f64, Float16T, BFloat16...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `static_cast`

```
            if constexpr (std::is_same_v<f64, ColumnEmbeddingElementT>) {
                dst_data_ptr.second[i] = static_cast<f32>(src_data_ptr[i]);
...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `std`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `struct`

```
template <EmbeddingDataType t>
struct EmbeddingDataTypeToCppType;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## T

### `template`

```

export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(con...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `type`

```

import internal_types;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `typename`

```
export template <EmbeddingDataType t>
using EmbeddingDataTypeToCppTypeT = typename EmbeddingDataTypeToCppType<t>::type;

```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `u32`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `unique_ptr`

```
export template <IsAnyOf<u8, i8, f64, f32, Float16T, BFloat16T> ColumnEmbeddingElementT>
std::pair<const f32 *, std::unique_ptr<f32[]>> GetF32Ptr(cons...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `using`

```
struct EmbeddingDataTypeToCppType<EmbeddingDataType::kElemInt8> {
    using type = i8;
};
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_util_func_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
