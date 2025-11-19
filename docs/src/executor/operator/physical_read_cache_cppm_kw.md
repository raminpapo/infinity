# Keywords Index: physical_read_cache.cppm

**Source:** `src/executor/operator/physical_read_cache.cppm`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `BaseTableRef`

```
                      LogicalNodeType origin_type,
                      std::shared_ptr<BaseTableRef> base_table_ref,
                      std::shar...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `base_table_ref`

```
import :operator_state;
import :base_table_ref;
import :result_cache_manager;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `base_table_ref_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `bool`

```
                      std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      bool is_min_heap);

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `CacheContent`

```
                      std::shared_ptr<BaseTableRef> base_table_ref,
                      std::shared_ptr<CacheContent> cache_content,
               ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `cache`

```

export module infinity_core:physical_read_cache;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `cache_content`

```
                      std::shared_ptr<BaseTableRef> base_table_ref,
                      std::shared_ptr<CacheContent> cache_content,
               ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `cache_content_`

```

    std::shared_ptr<CacheContent> cache_content_;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `class`

```

export class PhysicalReadCache : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `column`

```
                      std::shared_ptr<CacheContent> cache_content,
                      std::vector<size_t> column_map,
                      std::sh...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `column_map`

```
                      std::shared_ptr<CacheContent> cache_content,
                      std::vector<size_t> column_map,
                      std::sh...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `column_map_`

```
    PhysicalOperatorType origin_type_;
    std::vector<size_t> column_map_; // result column id -> cache column id
    bool is_min_heap_;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `compliance`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `const`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## D

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `except`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `export`

```

export module infinity_core:physical_read_cache;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## F

### `FillingTableRefs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `file`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `get`

```

    const BaseTableRef *base_table_ref() const { return base_table_ref_.get(); }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## I

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `import`

```

import :physical_operator;
import :query_context;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_read_cache;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_read_cache;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `insert`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `is_min_heap`

```
                      std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      bool is_min_heap);

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `is_min_heap_`

```

    bool is_min_heap() const { return is_min_heap_; }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `License`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `LoadMeta`

```
                      std::vector<size_t> column_map,
                      std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      b...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `LogicalNodeType`

```
    PhysicalReadCache(u64 id,
                      LogicalNodeType origin_type,
                      std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `load_meta`

```
import :physical_operator_type;
import :load_meta;
import :logical_node_type;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `load_metas`

```
                      std::vector<size_t> column_map,
                      std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      b...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `logical_node_type`

```
import :load_meta;
import :logical_node_type;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## M

### `may`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `module`

```

export module infinity_core:physical_read_cache;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `not`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :base_table_ref;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `origin_type`

```
    PhysicalReadCache(u64 id,
                      LogicalNodeType origin_type,
                      std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `origin_type_`

```

    PhysicalOperatorType origin_type() const { return origin_type_; }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `override`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## P

### `PhysicalOperator`

```

export class PhysicalReadCache : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `PhysicalOperatorType`

```

    PhysicalOperatorType origin_type() const { return origin_type_; }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `PhysicalReadCache`

```

export class PhysicalReadCache : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `physical_operator`

```

import :physical_operator;
import :query_context;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `physical_operator_type`

```
import :result_cache_manager;
import :physical_operator_type;
import :load_meta;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `physical_read_cache`

```

export module infinity_core:physical_read_cache;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<BaseTableRef> base_table_ref_;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `public`

```

export class PhysicalReadCache : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `query_context`

```
import :physical_operator;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `result`

```
import :base_table_ref;
import :result_cache_manager;
import :physical_operator_type;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `result_cache_manager`

```
import :base_table_ref;
import :result_cache_manager;
import :physical_operator_type;
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `return`

```

    virtual size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `shared_ptr`

```
                      LogicalNodeType origin_type,
                      std::shared_ptr<BaseTableRef> base_table_ref,
                      std::shar...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `size_t`

```
                      std::shared_ptr<CacheContent> cache_content,
                      std::vector<size_t> column_map,
                      std::sh...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `std`

```
                      LogicalNodeType origin_type,
                      std::shared_ptr<BaseTableRef> base_table_ref,
                      std::shar...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## T

### `TaskletCount`

```

    virtual size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `table_index_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `table_refs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `the`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `this`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `u64`

```
public:
    PhysicalReadCache(u64 id,
                      LogicalNodeType origin_type,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `under`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `unordered_map`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `use`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## V

### `vector`

```
                      std::shared_ptr<CacheContent> cache_content,
                      std::vector<size_t> column_map,
                      std::sh...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `virtual`

```

    virtual size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `with`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)

### `you`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
```

[↑ Back to docs](physical_read_cache_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
