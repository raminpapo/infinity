# Keywords Index: emvb_shared_vec_impl.cpp

**Source:** `src/storage/knn_index/emvb/emvb_shared_vec_impl.cpp`
**Total Keywords:** 87

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `auto`

```
    }
    auto new_data = std::make_shared<T[]>(new_capacity);
    std::copy_n(data_.get(), size_, new_data.get());
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `cannot`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `capacity_`

```
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) {
    if (new_capacity <= capacity_) {
        return;
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `class`

```

template class EMVBSharedVec<u32>;

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `copy_n`

```
    auto new_data = std::make_shared<T[]>(new_capacity);
    std::copy_n(data_.get(), size_, new_data.get());
    data_ = std::move(new_data);
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `cppm`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## D

### `data_`

```
    auto new_data = std::make_shared<T[]>(new_capacity);
    std::copy_n(data_.get(), size_, new_data.get());
    data_ = std::move(new_data);
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## E

### `EMVBSharedVec`

```
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) {
    if (new_capacity <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `emvb_shared_vec`

```

module infinity_core:emvb_shared_vec.impl;

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## G

### `get`

```
    auto new_data = std::make_shared<T[]>(new_capacity);
    std::copy_n(data_.get(), size_, new_data.get());
    data_ = std::move(new_data);
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `import`

```

import :emvb_shared_vec;
import :emvb_shared_vec;
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:emvb_shared_vec.impl;

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:emvb_shared_vec.impl;

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `into`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## M

### `make_shared`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `module`

```

module infinity_core:emvb_shared_vec.impl;

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `move`

```
    std::copy_n(data_.get(), size_, new_data.get());
    data_ = std::move(new_data);
    capacity_ = new_capacity;
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `new_capacity`

```
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) {
    if (new_capacity <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `new_data`

```
    }
    auto new_data = std::make_shared<T[]>(new_capacity);
    std::copy_n(data_.get(), size_, new_data.get());
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `put`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## R

### `ReserveUnderLock`

```
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) {
    if (new_capacity <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `return`

```
    if (new_capacity <= capacity_) {
        return;
    }
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `seems`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `size_`

```
    auto new_data = std::make_shared<T[]>(new_capacity);
    std::copy_n(data_.get(), size_, new_data.get());
    data_ = std::move(new_data);
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `std`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## T

### `template`

```
// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `that`

```

// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `typename`

```
// It seems that 'std::make_shared' cannot be put into the cppm file.
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) ...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `u32`

```
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) {
    if (new_capacity <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `void`

```
template <typename T>
void EMVBSharedVec<T>::ReserveUnderLock(u32 new_capacity) {
    if (new_capacity <= capacity_) {
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_shared_vec_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
