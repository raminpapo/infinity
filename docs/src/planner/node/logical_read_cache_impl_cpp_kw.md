# Keywords Index: logical_read_cache_impl.cpp

**Source:** `src/planner/node/logical_read_cache_impl.cpp`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `auto`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `BaseTableRef`

```
                                   LogicalNodeType origin_type,
                                   std::shared_ptr<BaseTableRef> base_table_ref,
     ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `base_table_ref`

```
                                   LogicalNodeType origin_type,
                                   std::shared_ptr<BaseTableRef> base_table_ref,
     ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `base_table_ref_`

```
                                   bool is_min_heap)
    : LogicalNode(node_id, LogicalNodeType::kReadCache), origin_type_(origin_type), base_table_re...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `blocks`

```
std::shared_ptr<std::vector<std::string>> LogicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
        Unrecover...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `bool`

```
                                   std::vector<size_t> column_map,
                                   bool is_min_heap)
    : LogicalNode(node_id, Log...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `CacheContent`

```
                                   std::shared_ptr<BaseTableRef> base_table_ref,
                                   std::shared_ptr<CacheContent> cach...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalReadCache::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `cache_content`

```
                                   std::shared_ptr<BaseTableRef> base_table_ref,
                                   std::shared_ptr<CacheContent> cach...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `cache_content_`

```
    : LogicalNode(node_id, LogicalNodeType::kReadCache), origin_type_(origin_type), base_table_ref_(std::move(base_table_ref)),
      cache_content_(s...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `col_id`

```
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_id`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_ids`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_ids_`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_map`

```
                                   std::shared_ptr<CacheContent> cache_content,
                                   std::vector<size_t> column_map,
   ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_map_`

```
    : LogicalNode(node_id, LogicalNodeType::kReadCache), origin_type_(origin_type), base_table_ref_(std::move(base_table_ref)),
      cache_content_(s...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_name`

```
    for (size_t col_id : column_map_) {
        std::string column_name = cache_content_->column_names_->at(col_id);
        result_strings->push_back...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_names_`

```
    for (size_t col_id : column_map_) {
        std::string column_name = cache_content_->column_names_->at(col_id);
        result_strings->push_back...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `column_vectors`

```
    for (size_t column_id : column_map_) {
        std::shared_ptr<DataType> data_type = cache_content_->data_blocks_[0]->column_vectors[column_id]->d...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalReadCache::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalReadCache::GetOutputTypes() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `data`

```
import logical_type;
import data_type;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `data_blocks_`

```
std::shared_ptr<std::vector<std::string>> LogicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
        Unrecover...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `default_values`

```
import :logical_read_cache;
import :default_values;
import :result_cache_manager;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `emplace_back`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `empty`

```
std::shared_ptr<std::vector<std::string>> LogicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
        Unrecover...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalReadCache::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalReadCache::GetOutputTypes() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `i64`

```

std::string LogicalReadCache::ToString(i64 &space) const { return ""; }

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `import`

```

import :logical_read_cache;
import :default_values;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_read_cache.impl;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_read_cache.impl;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `infinity_exception`

```
import :result_cache_manager;
import :infinity_exception;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `is_min_heap`

```
                                   std::vector<size_t> column_map,
                                   bool is_min_heap)
    : LogicalNode(node_id, Log...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `is_min_heap_`

```
    : LogicalNode(node_id, LogicalNodeType::kReadCache), origin_type_(origin_type), base_table_ref_(std::move(base_table_ref)),
      cache_content_(s...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `LogicalNode`

```
LogicalReadCache::LogicalReadCache(u64 node_id,
                                   LogicalNodeType origin_type,
                                   std...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `LogicalNodeType`

```
LogicalReadCache::LogicalReadCache(u64 node_id,
                                   LogicalNodeType origin_type,
                                   std...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `LogicalReadCache`

```

LogicalReadCache::LogicalReadCache(u64 node_id,
                                   LogicalNodeType origin_type,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `logical_read_cache`

```

module infinity_core:logical_read_cache.impl;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## M

### `make_shared`

```
    }
    auto result_strings = std::make_shared<std::vector<std::string>>();
    for (size_t col_id : column_map_) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `move`

```
                                   bool is_min_heap)
    : LogicalNode(node_id, LogicalNodeType::kReadCache), origin_type_(origin_type), base_table_re...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `node_id`

```

LogicalReadCache::LogicalReadCache(u64 node_id,
                                   LogicalNodeType origin_type,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `origin_type`

```
LogicalReadCache::LogicalReadCache(u64 node_id,
                                   LogicalNodeType origin_type,
                                   std...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `origin_type_`

```
                                   bool is_min_heap)
    : LogicalNode(node_id, LogicalNodeType::kReadCache), origin_type_(origin_type), base_table_re...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `push_back`

```
        std::string column_name = cache_content_->column_names_->at(col_id);
        result_strings->push_back(std::move(column_name));
    }
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `result`

```
import :default_values;
import :result_cache_manager;
import :infinity_exception;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `result_cache_manager`

```
import :default_values;
import :result_cache_manager;
import :infinity_exception;
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `result_strings`

```
    }
    auto result_strings = std::make_shared<std::vector<std::string>>();
    for (size_t col_id : column_map_) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `result_types`

```
    }
    auto result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    for (size_t column_id : column_map_) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `shared_ptr`

```
                                   LogicalNodeType origin_type,
                                   std::shared_ptr<BaseTableRef> base_table_ref,
     ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `size`

```
                                   std::shared_ptr<CacheContent> cache_content,
                                   std::vector<size_t> column_map,
   ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `size_t`

```
                                   std::shared_ptr<CacheContent> cache_content,
                                   std::vector<size_t> column_map,
   ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalReadCache::ToString(i64 &space) const { return ""; }

```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `table_index_`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (cache_content_->data_blocks_.empty()) {
        UnrecoverableError("CacheContent data blocks is empty");
    }
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `u64`

```

LogicalReadCache::LogicalReadCache(u64 node_id,
                                   LogicalNodeType origin_type,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `vector`

```
                                   std::shared_ptr<CacheContent> cache_content,
                                   std::vector<size_t> column_map,
   ...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
