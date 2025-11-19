# Keywords Index: filter_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/filter_iterator_impl.cpp`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `AlwaysTrue`

```
    assert(common_query_filter_ != nullptr);
    if (!common_query_filter_->AlwaysTrue() && common_query_filter_->filter_result_count_ == 0)
        r...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `auto`

```
        return nullptr;
    auto search_iter = query_tree_->CreateSearch(params, is_top_level);
    if (!search_iter) {
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `bool`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `CreateSearch`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `CreateSearchParams`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `column_index_reader`

```
import :query_node;
import :column_index_reader;
import :explain_logical_plan;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `common_query_filter_`

```
    os << (is_final ? "└──" : "├──");
    os << "FilterIterator (fake_doc_freq: " << common_query_filter_->filter_result_count_ << ") (filter expressi...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `const`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## D

### `DocIterator`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `doc_iterator`

```
import :filter_iterator;
import :doc_iterator;
import :query_node;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## E

### `Explain`

```
    if (common_query_filter_->original_filter_.get()) {
        ExplainLogicalPlan::Explain(common_query_filter_->original_filter_.get(), filter_str);...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `ExplainLogicalPlan`

```
    if (common_query_filter_->original_filter_.get()) {
        ExplainLogicalPlan::Explain(common_query_filter_->original_filter_.get(), filter_str);...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `else`

```
        ExplainLogicalPlan::Explain(common_query_filter_->original_filter_.get(), filter_str);
    } else {
        filter_str = "None";
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `explain_logical_plan`

```
import :column_index_reader;
import :explain_logical_plan;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `expression`

```
    os << (is_final ? "└──" : "├──");
    os << "FilterIterator (fake_doc_freq: " << common_query_filter_->filter_result_count_ << ") (filter expressi...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## F

### `Filter`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `FilterIterator`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `FilterQueryNode`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `fake_doc_freq`

```
    os << (is_final ? "└──" : "├──");
    os << "FilterIterator (fake_doc_freq: " << common_query_filter_->filter_result_count_ << ") (filter expressi...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `filter`

```

module infinity_core:filter_iterator.impl;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `filter_expression`

```
    std::string filter_str;
    if (filter_expression) {
        ExplainLogicalPlan::Explain(filter_expression, filter_str);
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `filter_iterator`

```

module infinity_core:filter_iterator.impl;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `filter_result_count`

```
    os << (is_final ? "└──" : "├──");
    os << "FilterIterator (fake_doc_freq: " << common_query_filter_->filter_result_count_ << ") (filter expressi...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `filter_result_count_`

```
    os << (is_final ? "└──" : "├──");
    os << "FilterIterator (fake_doc_freq: " << common_query_filter_->filter_result_count_ << ") (filter expressi...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `filter_str`

```
    os << "FilterIterator (fake_doc_freq: " << common_query_filter_->filter_result_count_ << ") (filter expression: ";
    std::string filter_str;
   ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## G

### `get`

```
    std::string filter_str;
    if (common_query_filter_->original_filter_.get()) {
        ExplainLogicalPlan::Explain(common_query_filter_->original...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `import`

```

import :filter_iterator;
import :doc_iterator;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:filter_iterator.impl;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:filter_iterator.impl;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `internal_types`

```
import std;
import internal_types;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `is_final`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `is_top_level`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## M

### `make_unique`

```
    }
    return std::make_unique<FilterIterator>(common_query_filter_, std::move(search_iter));
}
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `move`

```
    }
    return std::make_unique<FilterIterator>(common_query_filter_, std::move(search_iter));
}
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## N

### `None`

```
    } else {
        filter_str = "None";
    }
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `next_prefix`

```
    os << filter_str << ")\n";
    const std::string next_prefix = prefix + (is_final ? "    " : "│   ");
    query_iterator_->PrintTree(os, next_pref...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `nullptr`

```
    // assert(is_top_level);
    assert(common_query_filter_ != nullptr);
    if (!common_query_filter_->AlwaysTrue() && common_query_filter_->filter_...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `original_filter_`

```
    std::string filter_str;
    if (common_query_filter_->original_filter_.get()) {
        ExplainLogicalPlan::Explain(common_query_filter_->original...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `ostream`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## P

### `PrintTree`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `params`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `prefix`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## Q

### `query_iterator_`

```
    const std::string next_prefix = prefix + (is_final ? "    " : "│   ");
    query_iterator_->PrintTree(os, next_prefix, true);
}
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `query_node`

```
import :doc_iterator;
import :query_node;
import :column_index_reader;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `query_tree_`

```
        return nullptr;
    auto search_iter = query_tree_->CreateSearch(params, is_top_level);
    if (!search_iter) {
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `return`

```
    if (!common_query_filter_->AlwaysTrue() && common_query_filter_->filter_result_count_ == 0)
        return nullptr;
    auto search_iter = query_t...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `search_iter`

```
        return nullptr;
    auto search_iter = query_tree_->CreateSearch(params, is_top_level);
    if (!search_iter) {
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `std`

```

import std;
import internal_types;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `string`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `true`

```
    const std::string next_prefix = prefix + (is_final ? "    " : "│   ");
    query_iterator_->PrintTree(os, next_prefix, true);
}
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<DocIterator> FilterQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    // assert(is_top_lev...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `void`

```

void FilterIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
