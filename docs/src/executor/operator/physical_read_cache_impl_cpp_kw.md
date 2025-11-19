# Keywords Index: physical_read_cache_impl.cpp

**Source:** `src/executor/operator/physical_read_cache_impl.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `auto`

```
bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `BaseTableRef`

```
                                     LogicalNodeType origin_type,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
 ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `base_table_ref`

```
                                     LogicalNodeType origin_type,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
 ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `base_table_ref_`

```
                                     bool is_min_heap)
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), bas...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `blocks`

```
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache_state->data_block_array_;
    for (const std::unique_ptr<DataBlock> &cache_...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `bool`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     bool is_min_heap)
    : P...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `break`

```
            origin_type_ = PhysicalOperatorType::kMatch;
            break;
        }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `CacheContent`

```
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                                     std::shared_ptr<CacheContent> ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `ColumnVector`

```
    for (const std::unique_ptr<DataBlock> &cache_block : cache_content_->data_blocks_) {
        std::vector<std::shared_ptr<ColumnVector>> column_vec...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `cache_block`

```
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache_state->data_block_array_;
    for (const std::unique_ptr<DataBlock> &cache_...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `cache_content`

```
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                                     std::shared_ptr<CacheContent> ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `cache_content_`

```
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      cache_content_(cach...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `case`

```
    switch (origin_type) {
        case LogicalNodeType::kMatch: {
            origin_type_ = PhysicalOperatorType::kMatch;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `col_id`

```
    auto result_strings = std::make_shared<std::vector<std::string>>();
    for (size_t col_id : column_map_) {
        std::string column_name = cach...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_binding`

```
import :physical_read_cache;
import :column_binding;
import :infinity_exception;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_map`

```
                                     std::shared_ptr<CacheContent> cache_content,
                                     std::vector<size_t> column_map,...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_map_`

```
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      cache_content_(cach...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_name`

```
    for (size_t col_id : column_map_) {
        std::string column_name = cache_content_->column_names_->at(col_id);
        result_strings->push_back...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_names_`

```
    for (size_t col_id : column_map_) {
        std::string column_name = cache_content_->column_names_->at(col_id);
        result_strings->push_back...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `column_vectors`

```
    for (const std::unique_ptr<DataBlock> &cache_block : cache_content_->data_blocks_) {
        std::vector<std::shared_ptr<ColumnVector>> column_vec...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `compliance`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `const`

```
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache_state->data_block_array_;
    for (const std::unique_ptr<DataBlock> &cache_...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## D

### `DataBlock`

```
    auto *read_cache_state = static_cast<ReadCacheState *>(operator_state);
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalReadCache::GetOutputTypes() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `data`

```
import :infinity_exception;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `data_block_array`

```
    auto *read_cache_state = static_cast<ReadCacheState *>(operator_state);
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `data_block_array_`

```
    auto *read_cache_state = static_cast<ReadCacheState *>(operator_state);
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `data_blocks_`

```
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache_state->data_block_array_;
    for (const std::unique_ptr<DataBlock> &cache_...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Not implemented");
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `emplace_back`

```
        data_block->Init(std::move(column_vectors));
        data_block_array.emplace_back(std::move(data_block));
    }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `empty`

```
std::shared_ptr<std::vector<std::string>> PhysicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
        Unrecove...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `except`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## F

### `file`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## G

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalReadCache::GetOutputTypes() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## I

### `Init`

```

void PhysicalReadCache::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `implemented`

```
        default: {
            UnrecoverableError("Not implemented");
        }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `import`

```

import :physical_read_cache;
import :column_binding;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_read_cache.impl;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_read_cache.impl;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_binding;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `is_min_heap`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     bool is_min_heap)
    : P...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `is_min_heap_`

```
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), base_table_ref_(base_table_ref),
      cache_content_(cach...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `License`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `LoadMeta`

```
                                     std::vector<size_t> column_map,
                                     std::shared_ptr<std::vector<LoadMeta>> load_...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `LogicalNodeType`

```
PhysicalReadCache::PhysicalReadCache(u64 id,
                                     LogicalNodeType origin_type,
                                     st...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `load_metas`

```
                                     std::vector<size_t> column_map,
                                     std::shared_ptr<std::vector<LoadMeta>> load_...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## M

### `MatchCache`

```
    if (cache_content_->data_blocks_.empty()) {
        UnrecoverableError("MatchCache data blocks is empty");
    }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `make_shared`

```
    }
    auto result_strings = std::make_shared<std::vector<std::string>>();
    for (size_t col_id : column_map_) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `make_unique`

```
        }
        auto data_block = std::make_unique<DataBlock>();
        data_block->Init(std::move(column_vectors));
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `may`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `move`

```
        auto data_block = std::make_unique<DataBlock>();
        data_block->Init(std::move(column_vectors));
        data_block_array.emplace_back(st...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            UnrecoverableError("Not implemented");
        }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `not`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `nullptr`

```
                                     bool is_min_heap)
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), bas...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `operator_state`

```

bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `origin_type`

```
PhysicalReadCache::PhysicalReadCache(u64 id,
                                     LogicalNodeType origin_type,
                                     st...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `origin_type_`

```
        case LogicalNodeType::kMatch: {
            origin_type_ = PhysicalOperatorType::kMatch;
            break;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## P

### `PhysicalOperator`

```
                                     bool is_min_heap)
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), bas...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                     bool is_min_heap)
    : PhysicalOperator(PhysicalOperatorType::kReadCache, nullptr, nullptr, id, load_metas), bas...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `PhysicalReadCache`

```

void PhysicalReadCache::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `physical_read_cache`

```

module infinity_core:physical_read_cache.impl;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `push_back`

```
        for (size_t i : column_map_) {
            column_vectors.push_back(cache_block->column_vectors[i]);
        }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalReadCache::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `query_context`

```

void PhysicalReadCache::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## R

### `ReadCacheState`

```
bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `read_cache_state`

```
bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `result_strings`

```
    }
    auto result_strings = std::make_shared<std::vector<std::string>>();
    for (size_t col_id : column_map_) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `result_types`

```
    }
    auto result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    for (size_t i : column_map_) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `return`

```
    read_cache_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `SetComplete`

```
    }
    read_cache_state->SetComplete();
    return true;
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `shared_ptr`

```
                                     LogicalNodeType origin_type,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
 ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `size_t`

```
                                     std::shared_ptr<CacheContent> cache_content,
                                     std::vector<size_t> column_map,...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalReadCache::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *read_cache_state = static_cast<ReadCacheState ...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> PhysicalReadCache::GetOutputNames() const {
    if (cache_content_->data_blocks_.empty()) {
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `switch`

```
      cache_content_(cache_content), column_map_(column_map), is_min_heap_(is_min_heap) {
    switch (origin_type) {
        case LogicalNodeType::kMa...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## T

### `the`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `this`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `true`

```
    read_cache_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Not implemented");
        }
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `u64`

```

PhysicalReadCache::PhysicalReadCache(u64 id,
                                     LogicalNodeType origin_type,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `under`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `unique_ptr`

```
    auto *read_cache_state = static_cast<ReadCacheState *>(operator_state);
    std::vector<std::unique_ptr<DataBlock>> &data_block_array = read_cache...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `use`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## V

### `vector`

```
import :data_block;
import :column_vector;

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `void`

```

void PhysicalReadCache::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `with`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)

### `you`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
