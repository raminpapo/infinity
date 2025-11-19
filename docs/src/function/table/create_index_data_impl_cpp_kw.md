# Keywords Index: create_index_data_impl.cpp

**Source:** `src/function/table/create_index_data_impl.cpp`
**Total Keywords:** 81

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `auto`

```
void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `BlockIndex`

```

CreateIndexSharedData::CreateIndexSharedData(BlockIndex *block_index) { Init(block_index); }

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `block_index`

```
import :create_index_data;
import :block_index;

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `CreateIndexSharedData`

```

CreateIndexSharedData::CreateIndexSharedData(BlockIndex *block_index) { Init(block_index); }

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `const`

```
void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `create_index_data`

```

module infinity_core:create_index_data.impl;

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `create_index_idxes_`

```
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        auto [iter, insert_ok] = create_index_idxes_.emplac...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## D

### `Duplicate`

```
        if (!insert_ok) {
            UnrecoverableError(fmt::format("Duplicate segment id: %u", segment_id));
        }
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `emplace`

```
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        auto [iter, insert_ok] = create_index_idxes_.emplac...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `fmt`

```
        if (!insert_ok) {
            UnrecoverableError(fmt::format("Duplicate segment id: %u", segment_id));
        }
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `format`

```
        if (!insert_ok) {
            UnrecoverableError(fmt::format("Duplicate segment id: %u", segment_id));
        }
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `Init`

```

CreateIndexSharedData::CreateIndexSharedData(BlockIndex *block_index) { Init(block_index); }

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `import`

```

import :create_index_data;
import :block_index;
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:create_index_data.impl;

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:create_index_data.impl;

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `insert_ok`

```
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        auto [iter, insert_ok] = create_index_idxes_.emplac...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `iter`

```
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        auto [iter, insert_ok] = create_index_idxes_.emplac...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `new_segment_block_index_`

```
void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `segment`

```
void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `segment_id`

```
void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `segment_info`

```
void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!insert_ok) {
            UnrecoverableError(fmt::format("Duplicate segment id: %u", segment_id));
        }
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `void`

```

void CreateIndexSharedData::Init(BlockIndex *block_index) {
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) ...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
