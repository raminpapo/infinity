# Keywords Index: data_access_state.cppm

**Source:** `src/storage/meta/entry/data_access_state.cppm`
**Total Keywords:** 91

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `AccessState`

```

export struct AccessState {
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> rows_;
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `BlockID`

```
    // std::unordered_map<<segment, block_id>, block_offset>
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>>
...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `BlockOffset`

```
    // std::unordered_map<<segment, block_id>, block_offset>
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>>
...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `block`

```

import :data_block;
import :column_vector;
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `block_id`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `block_offset`

```
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_map<<segment, block_id>, block...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `class`

```

export enum class ScanStateType {
    kTableScan,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## D

### `DeleteState`

```

export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `data_access_state`

```

export module infinity_core:data_access_state;

```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `data_block`

```

import :data_block;
import :column_vector;
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `enum`

```

export enum class ScanStateType {
    kTableScan,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `export`

```

export module infinity_core:data_access_state;

```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `first`

```
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>>
        rows_; // use segment id, as the first level key, blo...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `import`

```

import :data_block;
import :column_vector;
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `infinity`

```

export module infinity_core:data_access_state;

```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:data_access_state;

```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](data_access_state_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `key`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `level`

```
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>>
        rows_; // use segment id, as the first level key, blo...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_access_state_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `module`

```

export module infinity_core:data_access_state;

```

[↑ Back to docs](data_access_state_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## P

### `pair`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## R

### `RowID`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `rows_`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## S

### `ScanLocation`

```

export enum class ScanLocation {
    kLocal,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `ScanStateType`

```

export enum class ScanStateType {
    kTableScan,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `SegmentID`

```
    // std::unordered_map<<segment, block_id>, block_offset>
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>>
...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `second`

```
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>>
        rows_; // use segment id, as the first level key, blo...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `segment`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `segment_id`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `std`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `struct`

```

export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `u64`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `unordered_map`

```
export struct DeleteState {
    //    std::unordered_map<u64, std::vector<RowID>> rows_; // key is pair<segment_id, block_id>
    // std::unordered_ma...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](data_access_state_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_access_state_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_access_state_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
