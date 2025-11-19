# Keywords Index: match_tensor_scan_data.cppm

**Source:** `src/function/table/match_tensor_scan_data.cppm`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `Begin`

```
            GetMergeKnnResultHandler<ReservoirResultHandler, CompareMin, float>(1, topn_, score_result_.get(), row_id_result_.get(), knn_threshold_);
...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `bool`

```

    bool finished_ = false;
    const u32 topn_ = 0;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `CompareMin`

```
        result_handler_ =
            GetMergeKnnResultHandler<ReservoirResultHandler, CompareMin, float>(1, topn_, score_result_.get(), row_id_result...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `called`

```
        if (finished_) {
            UnrecoverableError("End() is called twice!");
            return 0;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `class`

```

export class MatchTensorScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `const`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## E

### `End`

```

    u32 End() {
        if (finished_) {
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `explicit`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `export`

```

export module infinity_core:match_tensor_scan_function_data;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## F

### `f32`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `false`

```

    bool finished_ = false;
    const u32 topn_ = 0;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `final`

```

export class MatchTensorScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `finished_`

```
    u32 End() {
        if (finished_) {
            UnrecoverableError("End() is called twice!");
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `float`

```
public:
    using TensorResultHandler = MergeKnnResultHandler<float>;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `function_data`

```

export module infinity_core:match_tensor_scan_function_data;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## G

### `GetMergeKnnResultHandler`

```
        result_handler_ =
            GetMergeKnnResultHandler<ReservoirResultHandler, CompareMin, float>(1, topn_, score_result_.get(), row_id_result...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `GetSize`

```
        result_handler_->End();
        return result_handler_->GetSize(0); // WARNING: This relies on ReservoirResultHandler
    }
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `get`

```
        result_handler_ =
            GetMergeKnnResultHandler<ReservoirResultHandler, CompareMin, float>(1, topn_, score_result_.get(), row_id_result...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `global_block_id`

```
import :table_function_data;
import :global_block_id;
import :knn_result_handler;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `Init`

```
    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
      ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `import`

```

import :function_data;
import :table_function_data;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:match_tensor_scan_function_data;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:match_tensor_scan_function_data;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `infinity_exception`

```
import :knn_result_handler;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `knn_result_handler`

```
import :global_block_id;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `knn_threshold`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `knn_threshold_`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :merge_knn;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## M

### `MatchTensorScanFunctionData`

```

export class MatchTensorScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `MergeKnnResultHandler`

```
public:
    using TensorResultHandler = MergeKnnResultHandler<float>;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `make_unique_for_overwrite`

```
    void Init() {
        score_result_ = std::make_unique_for_overwrite<float[]>(topn_);
        row_id_result_ = std::make_unique_for_overwrite<RowI...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `match_tensor_scan_function_data`

```

export module infinity_core:match_tensor_scan_function_data;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `merge_knn`

```
import :logger;
import :merge_knn;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `module`

```

export module infinity_core:match_tensor_scan_function_data;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `optional`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `public`

```

export class MatchTensorScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## R

### `ReservoirResultHandler`

```
        result_handler_ =
            GetMergeKnnResultHandler<ReservoirResultHandler, CompareMin, float>(1, topn_, score_result_.get(), row_id_result...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `RowID`

```
        score_result_ = std::make_unique_for_overwrite<float[]>(topn_);
        row_id_result_ = std::make_unique_for_overwrite<RowID[]>(topn_);
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `relies`

```
        result_handler_->End();
        return result_handler_->GetSize(0); // WARNING: This relies on ReservoirResultHandler
    }
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `result_handler_`

```
        row_id_result_ = std::make_unique_for_overwrite<RowID[]>(topn_);
        result_handler_ =
            GetMergeKnnResultHandler<ReservoirResul...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `return`

```
            UnrecoverableError("End() is called twice!");
            return 0;
        }
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `row_id_result_`

```
        score_result_ = std::make_unique_for_overwrite<float[]>(topn_);
        row_id_result_ = std::make_unique_for_overwrite<RowID[]>(topn_);
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `score_result_`

```
    void Init() {
        score_result_ = std::make_unique_for_overwrite<float[]>(topn_);
        row_id_result_ = std::make_unique_for_overwrite<RowI...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `std`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## T

### `TableFunctionData`

```

export class MatchTensorScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `TensorResultHandler`

```
public:
    using TensorResultHandler = MergeKnnResultHandler<float>;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `This`

```
        result_handler_->End();
        return result_handler_->GetSize(0); // WARNING: This relies on ReservoirResultHandler
    }
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `table_function_data`

```
import :function_data;
import :table_function_data;
import :global_block_id;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `topn`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `topn_`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `true`

```
        }
        finished_ = true;
        result_handler_->End();
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `twice`

```
        if (finished_) {
            UnrecoverableError("End() is called twice!");
            return 0;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `UnrecoverableError`

```
        if (finished_) {
            UnrecoverableError("End() is called twice!");
            return 0;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `u32`

```

    explicit MatchTensorScanFunctionData(const u32 topn, const std::optional<f32> knn_threshold) : topn_(topn), knn_threshold_(knn_threshold) {
     ...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `unique_ptr`

```
    const std::optional<f32> knn_threshold_;
    std::unique_ptr<float[]> score_result_;
    std::unique_ptr<RowID[]> row_id_result_;
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `using`

```
public:
    using TensorResultHandler = MergeKnnResultHandler<float>;

```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `void`

```

    void Init() {
        score_result_ = std::make_unique_for_overwrite<float[]>(topn_);
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## W

### `WARNING`

```
        result_handler_->End();
        return result_handler_->GetSize(0); // WARNING: This relies on ReservoirResultHandler
    }
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_tensor_scan_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
