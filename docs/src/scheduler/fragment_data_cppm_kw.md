# Keywords Index: fragment_data.cppm

**Source:** `src/scheduler/fragment_data.cppm`
**Total Keywords:** 108

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `bool`

```
    size_t data_count_{std::numeric_limits<u64>::max()};
    bool is_last_{false};
    bool total_hits_count_flag_{false};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `class`

```

export enum class FragmentDataType {
    kData,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## D

### `DataBlock`

```
export struct FragmentData : public FragmentDataBase {
    std::unique_ptr<DataBlock> data_block_{};
    i64 task_id_{-1};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `data_block`

```

import :data_block;
import :status;
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `data_block_`

```
export struct FragmentData : public FragmentDataBase {
    std::unique_ptr<DataBlock> data_block_{};
    i64 task_id_{-1};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `data_count`

```
    std::optional<size_t> data_idx_{};
    size_t data_count_{std::numeric_limits<u64>::max()};
    bool is_last_{false};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `data_count_`

```
    std::optional<size_t> data_idx_{};
    size_t data_count_{std::numeric_limits<u64>::max()};
    bool is_last_{false};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `data_idx`

```
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
    size_t data_count_{std::numeric_limits<u64>::max()};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `data_idx_`

```
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
    size_t data_count_{std::numeric_limits<u64>::max()};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `default`

```
    FragmentDataBase(FragmentDataType type, u64 fragment_id) : type_(type), fragment_id_(fragment_id) {}
    virtual ~FragmentDataBase() = default;
};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `enum`

```

export enum class FragmentDataType {
    kData,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `error_message_`

```
export struct FragmentError : public FragmentDataBase {
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `export`

```

export module infinity_core:fragment_data;

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## F

### `FragmentData`

```

export enum class FragmentDataType {
    kData,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `FragmentDataBase`

```

export struct FragmentDataBase {
    FragmentDataType type_{FragmentDataType::kInvalid};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `FragmentDataType`

```

export enum class FragmentDataType {
    kData,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `FragmentError`

```

export struct FragmentError : public FragmentDataBase {
    //    std::unique_ptr<std::string> error_message_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `FragmentNone`

```

export struct FragmentNone : public FragmentDataBase {
    FragmentNone(u64 fragment_id) : FragmentDataBase(FragmentDataType::kNone, fragment_id) {}
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `false`

```
    size_t data_count_{std::numeric_limits<u64>::max()};
    bool is_last_{false};
    bool total_hits_count_flag_{false};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `fragment_data`

```

export module infinity_core:fragment_data;

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `fragment_id`

```
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `fragment_id_`

```
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};

```

[↑ Back to docs](fragment_data_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `i64`

```
    std::unique_ptr<DataBlock> data_block_{};
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `import`

```

import :data_block;
import :status;
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:fragment_data;

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fragment_data;

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `is_last`

```
    size_t data_count_{std::numeric_limits<u64>::max()};
    bool is_last_{false};
    bool total_hits_count_flag_{false};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `is_last_`

```
    size_t data_count_{std::numeric_limits<u64>::max()};
    bool is_last_{false};
    bool total_hits_count_flag_{false};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_data_cppm_docs.md)


## M

### `max`

```
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `module`

```

export module infinity_core:fragment_data;

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `move`

```

    FragmentError(u64 fragment_id, Status status) : FragmentDataBase(FragmentDataType::kError, fragment_id), status_(std::move(status)) {}
};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `numeric_limits`

```
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};

```

[↑ Back to docs](fragment_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `optional`

```
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
    size_t data_count_{std::numeric_limits<u64>::max()};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `public`

```

export struct FragmentError : public FragmentDataBase {
    //    std::unique_ptr<std::string> error_message_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `Status`

```
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `size_t`

```
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
    size_t data_count_{std::numeric_limits<u64>::max()};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `status`

```
import :data_block;
import :status;

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `status_`

```
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `std`

```
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `string`

```
export struct FragmentError : public FragmentDataBase {
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `struct`

```

export struct FragmentDataBase {
    FragmentDataType type_{FragmentDataType::kInvalid};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## T

### `task_id`

```
    std::unique_ptr<DataBlock> data_block_{};
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `task_id_`

```
    std::unique_ptr<DataBlock> data_block_{};
    i64 task_id_{-1};
    std::optional<size_t> data_idx_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `total_hits_count`

```
    bool is_last_{false};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `total_hits_count_`

```
    bool is_last_{false};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `total_hits_count_flag`

```
    bool is_last_{false};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `total_hits_count_flag_`

```
    bool is_last_{false};
    bool total_hits_count_flag_{false};
    size_t total_hits_count_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `type`

```
export struct FragmentDataBase {
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `type_`

```
export struct FragmentDataBase {
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `u64`

```
    FragmentDataType type_{FragmentDataType::kInvalid};
    u64 fragment_id_{std::numeric_limits<u64>::max()};

```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `unique_ptr`

```
export struct FragmentError : public FragmentDataBase {
    //    std::unique_ptr<std::string> error_message_{};
    Status status_{};
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `virtual`

```
    FragmentDataBase(FragmentDataType type, u64 fragment_id) : type_(type), fragment_id_(fragment_id) {}
    virtual ~FragmentDataBase() = default;
};
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
