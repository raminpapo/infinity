# Keywords Index: table_scan_data.cppm

**Source:** `src/function/table/table_scan_data.cppm`
**Total Keywords:** 89

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `BlockIndex`

```

class BlockIndex;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `block_index`

```
public:
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_b...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `block_index_`

```

    const BlockIndex *block_index_{};
    const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids_{};
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `class`

```

class BlockIndex;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `column_ids`

```
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                          const std::vector<size_t> &co...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `column_ids_`

```
    const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids_{};
    const std::vector<size_t> &column_ids_{};

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `const`

```
public:
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_b...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `current_block_ids_idx_`

```

    u64 current_block_ids_idx_{0};
    size_t current_read_offset_{0};
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `current_read_offset_`

```
    u64 current_block_ids_idx_{0};
    size_t current_read_offset_{0};

```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `export`

```

export module infinity_core:table_scan_function_data;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `function_data`

```

export module infinity_core:table_scan_function_data;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## G

### `GlobalBlockID`

```
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `get_visible_range_state_`

```

    std::optional<NewTxnGetVisibleRangeState> get_visible_range_state_{};
};
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `global_block_id`

```
import :table_function_data;
import :global_block_id;
import :new_catalog;
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `global_block_ids`

```
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `global_block_ids_`

```
    const BlockIndex *block_index_{};
    const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids_{};
    const std::vector<size_t> &colum...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `import`

```

import :function_data;
import :table_function_data;
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:table_scan_function_data;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:table_scan_function_data;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `module`

```

export module infinity_core:table_scan_function_data;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## N

### `NewTxnGetVisibleRangeState`

```

    std::optional<NewTxnGetVisibleRangeState> get_visible_range_state_{};
};
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `new_catalog`

```
import :global_block_id;
import :new_catalog;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `optional`

```

    std::optional<NewTxnGetVisibleRangeState> get_visible_range_state_{};
};
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `public`

```

export class TableScanFunctionData : public TableFunctionData {
public:
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `shared_ptr`

```
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `size_t`

```
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                          const std::vector<size_t> &co...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `std`

```
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## T

### `TableFunctionData`

```

export class TableScanFunctionData : public TableFunctionData {
public:
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `TableScanFunctionData`

```

export class TableScanFunctionData : public TableFunctionData {
public:
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `table_function_data`

```
import :function_data;
import :table_function_data;
import :global_block_id;
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `table_scan_function_data`

```

export module infinity_core:table_scan_function_data;

```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `u64`

```

    u64 current_block_ids_idx_{0};
    size_t current_read_offset_{0};
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `vector`

```
    TableScanFunctionData(const BlockIndex *block_index,
                          const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_scan_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_scan_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
