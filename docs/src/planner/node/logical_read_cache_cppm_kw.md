# Keywords Index: logical_read_cache.cppm

**Source:** `src/planner/node/logical_read_cache.cppm`
**Total Keywords:** 108

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `BaseTableRef`

```
                     LogicalNodeType origin_type,
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `base_table_ref`

```
import :column_binding;
import :base_table_ref;
import :logical_node_type;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `base_table_ref_`

```
    LogicalNodeType origin_type_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
    std::shared_ptr<CacheContent> cache_content_;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `bool`

```
                     std::vector<size_t> column_map,
                     bool is_min_heap);

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `CacheContent`

```

export struct CacheContent;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `ColumnBinding`

```
public:
    virtual std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `cache`

```

export module infinity_core:logical_read_cache;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `cache_content`

```
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_ptr<CacheContent> cache_content,
                 ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `cache_content_`

```
    std::shared_ptr<BaseTableRef> base_table_ref_;
    std::shared_ptr<CacheContent> cache_content_;
    std::vector<size_t> column_map_; // result co...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `class`

```

export class LogicalReadCache : public LogicalNode {
public:
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `column`

```
import :data_block;
import :column_binding;
import :base_table_ref;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `column_binding`

```
import :data_block;
import :column_binding;
import :base_table_ref;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `column_map`

```
                     std::shared_ptr<CacheContent> cache_content,
                     std::vector<size_t> column_map,
                     bool is_mi...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `column_map_`

```
    std::shared_ptr<CacheContent> cache_content_;
    std::vector<size_t> column_map_; // result column id -> cache column id
    bool is_min_heap_;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `const`

```
public:
    virtual std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## D

### `DataType`

```

    virtual std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `data_block`

```
import :logical_node;
import :data_block;
import :column_binding;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `export`

```

export module infinity_core:logical_read_cache;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## G

### `GetColumnBindings`

```
public:
    virtual std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `GetOutputNames`

```

    virtual std::shared_ptr<std::vector<std::string>> GetOutputNames() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `GetOutputTypes`

```

    virtual std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `i64`

```

    virtual std::string ToString(i64 &space) const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `import`

```

import :logical_node;
import :data_block;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_read_cache;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_read_cache;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `is_min_heap`

```
                     std::vector<size_t> column_map,
                     bool is_min_heap);

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `is_min_heap_`

```
    std::vector<size_t> column_map_; // result column id -> cache column id
    bool is_min_heap_;
};
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `LogicalNode`

```

export class LogicalReadCache : public LogicalNode {
public:
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `LogicalNodeType`

```
    LogicalReadCache(u64 node_id,
                     LogicalNodeType origin_type,
                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `LogicalReadCache`

```

export class LogicalReadCache : public LogicalNode {
public:
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `logical_node`

```

import :logical_node;
import :data_block;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `logical_node_type`

```
import :base_table_ref;
import :logical_node_type;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `logical_read_cache`

```

export module infinity_core:logical_read_cache;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `module`

```

export module infinity_core:logical_read_cache;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `node_id`

```
public:
    LogicalReadCache(u64 node_id,
                     LogicalNodeType origin_type,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `origin_type`

```
    LogicalReadCache(u64 node_id,
                     LogicalNodeType origin_type,
                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `origin_type_`

```
public:
    LogicalNodeType origin_type_;
    std::shared_ptr<BaseTableRef> base_table_ref_;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `public`

```

export class LogicalReadCache : public LogicalNode {
public:
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `result`

```
    std::shared_ptr<CacheContent> cache_content_;
    std::vector<size_t> column_map_; // result column id -> cache column id
    bool is_min_heap_;
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `return`

```

    virtual std::string name() { return "LogicalReadCache"; }

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `shared_ptr`

```
                     LogicalNodeType origin_type,
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `size_t`

```
                     std::shared_ptr<CacheContent> cache_content,
                     std::vector<size_t> column_map,
                     bool is_mi...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `std`

```
                     LogicalNodeType origin_type,
                     std::shared_ptr<BaseTableRef> base_table_ref,
                     std::shared_...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `string`

```

    virtual std::shared_ptr<std::vector<std::string>> GetOutputNames() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `struct`

```

export struct CacheContent;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## T

### `ToString`

```

    virtual std::string ToString(i64 &space) const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `u64`

```
public:
    LogicalReadCache(u64 node_id,
                     LogicalNodeType origin_type,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `vector`

```
                     std::shared_ptr<CacheContent> cache_content,
                     std::vector<size_t> column_map,
                     bool is_mi...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `virtual`

```
public:
    virtual std::vector<ColumnBinding> GetColumnBindings() const;

```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_read_cache_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
