# Keywords Index: logical_match_tensor_scan.cppm

**Source:** `src/planner/node/logical_match_scan/logical_match_tensor_scan.cppm`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `BaseTableRef`

```
    explicit LogicalMatchTensorScan(u64 node_id,
                                    std::shared_ptr<BaseTableRef> base_table_ref,
                   ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `base_expression`

```
import :logical_match_scan_base;
import :base_expression;
import :match_tensor_expression;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `base_table_ref`

```
import :match_tensor_expression;
import :base_table_ref;
import :fast_rough_filter;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `bool`

```

    bool operator==(const MatchTensorScanIndexOptions &other) const {
        return topn_ == other.topn_ && emvb_centroid_nprobe_ == other.emvb_cent...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `class`

```

export class LogicalMatchTensorScan final : public LogicalMatchScanBase {
public:
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `common_query_filter`

```
import :fast_rough_filter;
import :common_query_filter;
import :default_values;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `const`

```

    bool operator==(const MatchTensorScanIndexOptions &other) const {
        return topn_ == other.topn_ && emvb_centroid_nprobe_ == other.emvb_cent...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## D

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `default_values`

```
import :common_query_filter;
import :default_values;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## E

### `EMVB_CENTROID_NPROBE`

```
    u32 topn_ = 0;
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR`

```
    u32 emvb_n_doc_to_score_ = topn_ * EMVB_N_DOC_TO_SCORE_FACTOR;
    u32 emvb_n_doc_out_second_stage_ = topn_ * EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR;
...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `EMVB_N_DOC_TO_SCORE_FACTOR`

```
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
    u32 emvb_n_doc_to_score_ = topn_ * EMVB_N_DOC_TO_SCORE_FACTOR;
    u32 emvb_n_doc_out_second...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `EMVB_THRESHOLD_FINAL`

```
    u32 emvb_n_doc_out_second_stage_ = topn_ * EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR;
    f32 emvb_threshold_final_ = EMVB_THRESHOLD_FINAL;
    explicit ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `EMVB_THRESHOLD_FIRST`

```
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
    u32 emvb_n_doc_to_score_ = topn_ * EMV...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `emvb`

```
export struct MatchTensorScanIndexOptions {
    // emvb index options
    u32 topn_ = 0;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `emvb_centroid_nprobe_`

```
    u32 topn_ = 0;
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `emvb_n_doc_out_second_stage_`

```
    u32 emvb_n_doc_to_score_ = topn_ * EMVB_N_DOC_TO_SCORE_FACTOR;
    u32 emvb_n_doc_out_second_stage_ = topn_ * EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR;
...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `emvb_n_doc_to_score_`

```
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
    u32 emvb_n_doc_to_score_ = topn_ * EMVB_N_DOC_TO_SCORE_FACTOR;
    u32 emvb_n_doc_out_second...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `emvb_threshold_final_`

```
    u32 emvb_n_doc_out_second_stage_ = topn_ * EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR;
    f32 emvb_threshold_final_ = EMVB_THRESHOLD_FINAL;
    explicit ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `emvb_threshold_first_`

```
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
    u32 emvb_n_doc_to_score_ = topn_ * EMV...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `explicit`

```
    f32 emvb_threshold_final_ = EMVB_THRESHOLD_FINAL;
    explicit MatchTensorScanIndexOptions(u32 topn) : topn_(topn) {}

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `export`

```

export module infinity_core:logical_match_tensor_scan;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `extra`

```
public:
    // extra options
    // will be parsed in InitExtraOptions()
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## F

### `f32`

```
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
    f32 emvb_threshold_first_ = EMVB_THRESHOLD_FIRST;
    u32 emvb_n_doc_to_score_ = topn_ * EMV...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `fast_rough_filter`

```
import :base_table_ref;
import :fast_rough_filter;
import :common_query_filter;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `final`

```
    u32 emvb_n_doc_out_second_stage_ = topn_ * EMVB_N_DOC_OUT_SECOND_STAGE_FACTOR;
    f32 emvb_threshold_final_ = EMVB_THRESHOLD_FINAL;
    explicit ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `InitExtraOptions`

```

    void InitExtraOptions();

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `index`

```
export struct MatchTensorScanIndexOptions {
    // emvb index options
    u32 topn_ = 0;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `index_options_`

```
    std::optional<f32> knn_threshold_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
};
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_match_tensor_scan;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_match_tensor_scan;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `knn_threshold_`

```
    u32 topn_ = 0;
    std::optional<f32> knn_threshold_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `LogicalMatchScanBase`

```

export class LogicalMatchTensorScan final : public LogicalMatchScanBase {
public:
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `LogicalMatchTensorScan`

```

export class LogicalMatchTensorScan final : public LogicalMatchScanBase {
public:
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `LogicalNodeType`

```
                                    std::shared_ptr<MatchTensorExpression> match_tensor_expr)
        : LogicalMatchScanBase(node_id, LogicalNodeType:...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `logical_match_scan_base`

```
import :logical_node;
import :logical_match_scan_base;
import :base_expression;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `logical_match_tensor_scan`

```

export module infinity_core:logical_match_tensor_scan;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## M

### `MatchTensorExpression`

```
                                    std::shared_ptr<BaseTableRef> base_table_ref,
                                    std::shared_ptr<MatchTensorExpre...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `MatchTensorScanIndexOptions`

```

export struct MatchTensorScanIndexOptions {
    // emvb index options
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `match_tensor_expr`

```
import :base_expression;
import :match_tensor_expression;
import :base_table_ref;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `match_tensor_expression`

```
import :base_expression;
import :match_tensor_expression;
import :base_table_ref;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `module`

```

export module infinity_core:logical_match_tensor_scan;

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalMatchTensorScan(u64 node_id,
                                    std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `operator`

```

    bool operator==(const MatchTensorScanIndexOptions &other) const {
        return topn_ == other.topn_ && emvb_centroid_nprobe_ == other.emvb_cent...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `optional`

```
    u32 topn_ = 0;
    std::optional<f32> knn_threshold_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `options`

```
export struct MatchTensorScanIndexOptions {
    // emvb index options
    u32 topn_ = 0;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `other`

```

    bool operator==(const MatchTensorScanIndexOptions &other) const {
        return topn_ == other.topn_ && emvb_centroid_nprobe_ == other.emvb_cent...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `override`

```

    std::string name() override { return "LogicalMatchTensorScan"; }

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## P

### `parsed`

```
    // extra options
    // will be parsed in InitExtraOptions()
    u32 topn_ = 0;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `public`

```

export class LogicalMatchTensorScan final : public LogicalMatchScanBase {
public:
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `return`

```
    bool operator==(const MatchTensorScanIndexOptions &other) const {
        return topn_ == other.topn_ && emvb_centroid_nprobe_ == other.emvb_centr...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `shared_ptr`

```
    explicit LogicalMatchTensorScan(u64 node_id,
                                    std::shared_ptr<BaseTableRef> base_table_ref,
                   ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `std`

```
    explicit LogicalMatchTensorScan(u64 node_id,
                                    std::shared_ptr<BaseTableRef> base_table_ref,
                   ...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `string`

```

    std::string name() override { return "LogicalMatchTensorScan"; }

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `struct`

```

export struct MatchTensorScanIndexOptions {
    // emvb index options
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `topn`

```
    // emvb index options
    u32 topn_ = 0;
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `topn_`

```
    // emvb index options
    u32 topn_ = 0;
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `u32`

```
    // emvb index options
    u32 topn_ = 0;
    u32 emvb_centroid_nprobe_ = EMVB_CENTROID_NPROBE;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `u64`

```
public:
    explicit LogicalMatchTensorScan(u64 node_id,
                                    std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `void`

```

    void InitExtraOptions();

```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `will`

```
    // extra options
    // will be parsed in InitExtraOptions()
    u32 topn_ = 0;
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
