# Keywords Index: logical_match_tensor_scan_impl.cpp

**Source:** `src/planner/node/logical_match_scan/logical_match_tensor_scan_impl.cpp`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `auto`

```
                                                        "emvb_threshold_final"};
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(que...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `base_table_ref`

```
import :logical_match_tensor_scan;
import :base_table_ref;
import :column_binding;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `column_binding`

```
import :base_table_ref;
import :column_binding;
import :logical_node_type;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `const`

```
void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
                                    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `contains`

```
    for (const auto &[x, _] : options.options_) {
        if (!valid_options.contains(x)) {
            RecoverableError(
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## D

### `DEFAULT_MATCH_TENSOR_OPTION_TOP_N`

```
    } else {
        topn_ = DEFAULT_MATCH_TENSOR_OPTION_TOP_N;
    }
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `default_values`

```
import :match_tensor_expression;
import :default_values;
import :explain_logical_plan;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `else`

```
        topn_ = top_n_option;
    } else {
        topn_ = DEFAULT_MATCH_TENSOR_OPTION_TOP_N;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_centroid_nprobe`

```
                                                        "threshold",
                                                        "emvb_centroid_nprobe",
 ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_centroid_nprobe_`

```
    index_options_ = std::make_unique<MatchTensorScanIndexOptions>(topn_);
    if (const auto emvb_centroid_nprobe_it = options.options_.find("emvb_ce...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_centroid_nprobe_candidate`

```
    if (const auto emvb_centroid_nprobe_it = options.options_.find("emvb_centroid_nprobe"); emvb_centroid_nprobe_it != options.options_.end()) {
     ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_centroid_nprobe_it`

```
    index_options_ = std::make_unique<MatchTensorScanIndexOptions>(topn_);
    if (const auto emvb_centroid_nprobe_it = options.options_.find("emvb_ce...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_out_second_stage`

```
                                                        "emvb_n_doc_to_score",
                                                        "emvb_n_doc_out...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_out_second_stage_`

```
    }
    if (const auto emvb_n_doc_out_second_stage_it = options.options_.find("emvb_n_doc_out_second_stage");
        emvb_n_doc_out_second_stage_it...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_out_second_stage_candidate`

```
        emvb_n_doc_out_second_stage_it != options.options_.end()) {
        const auto emvb_n_doc_out_second_stage_candidate = std::stoi(emvb_n_doc_ou...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_out_second_stage_it`

```
    }
    if (const auto emvb_n_doc_out_second_stage_it = options.options_.find("emvb_n_doc_out_second_stage");
        emvb_n_doc_out_second_stage_it...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_to_score`

```
                                                        "emvb_threshold_first",
                                                        "emvb_n_doc_to...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_to_score_`

```
    }
    if (const auto emvb_n_doc_to_score_it = options.options_.find("emvb_n_doc_to_score"); emvb_n_doc_to_score_it != options.options_.end()) {
  ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_to_score_candidate`

```
    if (const auto emvb_n_doc_to_score_it = options.options_.find("emvb_n_doc_to_score"); emvb_n_doc_to_score_it != options.options_.end()) {
        ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_to_score_it`

```
    }
    if (const auto emvb_n_doc_to_score_it = options.options_.find("emvb_n_doc_to_score"); emvb_n_doc_to_score_it != options.options_.end()) {
  ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_final`

```
                                                        "emvb_n_doc_out_second_stage",
                                                        "emvb_t...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_final_`

```
    }
    if (const auto emvb_threshold_final_it = options.options_.find("emvb_threshold_final"); emvb_threshold_final_it != options.options_.end()) {...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_final_it`

```
    }
    if (const auto emvb_threshold_final_it = options.options_.find("emvb_threshold_final"); emvb_threshold_final_it != options.options_.end()) {...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_first`

```
                                                        "emvb_centroid_nprobe",
                                                        "emvb_threshol...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_first_`

```
    }
    if (const auto emvb_threshold_first_it = options.options_.find("emvb_threshold_first"); emvb_threshold_first_it != options.options_.end()) {...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_first_it`

```
    }
    if (const auto emvb_threshold_first_it = options.options_.find("emvb_threshold_first"); emvb_threshold_first_it != options.options_.end()) {...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `end`

```
    }
    if (const auto threshold_it = options.options_.find("threshold"); threshold_it != options.options_.end()) {
        knn_threshold_ = std::st...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `explain_logical_plan`

```
import :default_values;
import :explain_logical_plan;
import :infinity_exception;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `find`

```
    }
    if (const auto threshold_it = options.options_.find("threshold"); threshold_it != options.options_.end()) {
        knn_threshold_ = std::st...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `fmt`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `format`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## G

### `get`

```
                                                        "emvb_threshold_final"};
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(que...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## H

### `has`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `InitExtraOptions`

```

void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `Input`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `import`

```

import :logical_match_tensor_scan;
import :base_table_ref;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `index_options_`

```
    }
    index_options_ = std::make_unique<MatchTensorScanIndexOptions>(topn_);
    if (const auto emvb_centroid_nprobe_it = options.options_.find("e...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_match_tensor_scan.impl;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_match_tensor_scan.impl;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `infinity_exception`

```
import :explain_logical_plan;
import :infinity_exception;
import :status;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `integer`

```
        if (top_n_option <= 0) {
            Status status = Status::SyntaxError("topn must be a positive integer");
            RecoverableError(std:...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `invalid`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `knn_threshold_`

```
    if (const auto threshold_it = options.options_.find("threshold"); threshold_it != options.options_.end()) {
        knn_threshold_ = std::stof(thr...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `LogicalMatchTensorScan`

```

void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `least`

```
    if (index_options_->emvb_n_doc_to_score_ < topn_) {
        Status status = Status::SyntaxError("emvb_n_doc_to_score must be at least topn");
    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```

module infinity_core:logical_match_tensor_scan.impl;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `logical_node_type`

```
import :column_binding;
import :logical_node_type;
import :match_tensor_expression;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `logical_type`

```
import search_options;
import logical_type;
import internal_types;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## M

### `MatchTensorExpression`

```
                                                        "emvb_threshold_final"};
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(que...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorScanIndexOptions`

```
    }
    index_options_ = std::make_unique<MatchTensorScanIndexOptions>(topn_);
    if (const auto emvb_centroid_nprobe_it = options.options_.find("e...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `make_unique`

```
    }
    index_options_ = std::make_unique<MatchTensorScanIndexOptions>(topn_);
    if (const auto emvb_centroid_nprobe_it = options.options_.find("e...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_expr`

```
import :logical_node_type;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_expression`

```
import :logical_node_type;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_match_tensor_scan.impl;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `more`

```
    if (index_options_->emvb_n_doc_out_second_stage_ > index_options_->emvb_n_doc_to_score_) {
        Status status = Status::SyntaxError("emvb_n_doc...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `move`

```
            Status status = Status::SyntaxError("topn must be a positive integer");
            RecoverableError(std::move(status));
        }
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `must`

```
        if (top_n_option <= 0) {
            Status status = Status::SyntaxError("topn must be a positive integer");
            RecoverableError(std:...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `option`

```

import search_options;
import logical_type;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `options`

```

import search_options;
import logical_type;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `options_`

```
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(query_expression_.get());
    SearchOptions options(match_tensor_expr->options_text_...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `options_text_`

```
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(query_expression_.get());
    SearchOptions options(match_tensor_expr->options_text_...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## P

### `part`

```
import std;
import third_party;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `positive`

```
        if (top_n_option <= 0) {
            Status status = Status::SyntaxError("topn must be a positive integer");
            RecoverableError(std:...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## Q

### `query_expression_`

```
                                                        "emvb_threshold_final"};
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(que...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (!valid_options.contains(x)) {
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## S

### `SearchOptions`

```
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(query_expression_.get());
    SearchOptions options(match_tensor_expr->options_text_...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `Status`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `SyntaxError`

```
            RecoverableError(
                Status::SyntaxError(fmt::format(R"(Input option text "{}" has invalid part "{}".)", match_tensor_expr->o...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `search_options`

```

import search_options;
import logical_type;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `second`

```
                                                        "emvb_n_doc_to_score",
                                                        "emvb_n_doc_out...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `set`

```
void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
                                    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `static`

```
void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
                                    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `static_cast`

```
                                                        "emvb_threshold_final"};
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(que...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `stof`

```
    if (const auto threshold_it = options.options_.find("threshold"); threshold_it != options.options_.end()) {
        knn_threshold_ = std::stof(thr...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `stoi`

```
    if (auto top_n_it = options.options_.find("topn"); top_n_it != options.options_.end()) {
        const int top_n_option = std::stoi(top_n_it->seco...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `string`

```
void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
                                    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## T

### `text`

```
    auto match_tensor_expr = static_cast<MatchTensorExpression *>(query_expression_.get());
    SearchOptions options(match_tensor_expr->options_text_...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `than`

```
    if (index_options_->emvb_n_doc_out_second_stage_ > index_options_->emvb_n_doc_to_score_) {
        Status status = Status::SyntaxError("emvb_n_doc...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `threshold`

```
    static const std::set<std::string> valid_options = {"topn",
                                                        "threshold",
                 ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `threshold_it`

```
    }
    if (const auto threshold_it = options.options_.find("threshold"); threshold_it != options.options_.end()) {
        knn_threshold_ = std::st...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `top_n_it`

```
    // topn option
    if (auto top_n_it = options.options_.find("topn"); top_n_it != options.options_.end()) {
        const int top_n_option = std::...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `top_n_option`

```
    if (auto top_n_it = options.options_.find("topn"); top_n_it != options.options_.end()) {
        const int top_n_option = std::stoi(top_n_it->seco...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `topn`

```
void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
                                    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `topn_`

```
        }
        topn_ = top_n_option;
    } else {
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `valid_options`

```
void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
                                    ...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `void`

```

void LogicalMatchTensorScan::InitExtraOptions() {
    static const std::set<std::string> valid_options = {"topn",
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_tensor_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
