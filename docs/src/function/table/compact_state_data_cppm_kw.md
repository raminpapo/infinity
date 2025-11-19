# Keywords Index: compact_state_data.cppm

**Source:** `src/function/table/compact_state_data.cppm`
**Total Keywords:** 144

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `AddMap`

```

    void AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `AddToDelete`

```

    void AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `after`

```
    std::mutex mutex2_;
    std::shared_ptr<BaseTableRef> new_table_ref_{}; // table ref after compact
};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `BaseTableRef`

```

    BaseTableRef *GetNewTableRef() const { return new_table_ref_.get(); }

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `BlockID`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `BlockOffset`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `base_table_ref`

```
import :meta_info;
import :base_table_ref;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `block_capacity`

```
public:
    RowIDRemap(size_t block_capacity = DEFAULT_BLOCK_CAPACITY) : block_capacity_(block_capacity) {}

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `block_capacity_`

```
public:
    RowIDRemap(size_t block_capacity = DEFAULT_BLOCK_CAPACITY) : block_capacity_(block_capacity) {}

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `block_id`

```
import :infinity_exception;
import :global_block_id;
import :default_values;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `block_offset`

```

    void AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `CompactSegmentData`

```

export class CompactSegmentData {
public:
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `CompactStateData`

```

export class CompactStateData {
public:
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `class`

```

export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `commit_ts`

```

    void AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `compact`

```

export module infinity_core:compact_state_data;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `compact_state_data`

```

export module infinity_core:compact_state_data;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `const`

```

    RowID GetNewRowID(SegmentID segment_id, BlockID block_id, BlockOffset block_offset) const;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
public:
    RowIDRemap(size_t block_capacity = DEFAULT_BLOCK_CAPACITY) : block_capacity_(block_capacity) {}

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `default_values`

```
import :global_block_id;
import :default_values;
import :meta_info;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `delete_offsets`

```

    void AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `export`

```

export module infinity_core:compact_state_data;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## G

### `GetNewRowID`

```

    RowID GetNewRowID(SegmentID segment_id, BlockID block_id, BlockOffset block_offset) const;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `GetNewTableRef`

```

    BaseTableRef *GetNewTableRef() const { return new_table_ref_.get(); }

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `GetSegmentIndexEntries`

```

    // std::map<SegmentID, SegmentIndexEntry *> GetSegmentIndexEntries(const std::string &index_name);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `GetToDelete`

```

    std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> GetToDelete() const;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `GlobalBlockID`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `GlobalBlockIDHash`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `get`

```

    BaseTableRef *GetNewTableRef() const { return new_table_ref_.get(); }

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `global_block_id`

```
import :infinity_exception;
import :global_block_id;
import :default_values;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :global_block_id;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `index_name`

```

    // std::map<SegmentID, SegmentIndexEntry *> GetSegmentIndexEntries(const std::string &index_name);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:compact_state_data;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:compact_state_data;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :global_block_id;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `lock`

```
import :infinity_exception;
import :global_block_id;
import :default_values;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `lock_guard`

```
    void SetScanTS(TxnTimeStamp scan_ts) {
        std::lock_guard lock(mutex_);
        scan_ts_ = scan_ts;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## M

### `map`

```

export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `meta_info`

```
import :default_values;
import :meta_info;
import :base_table_ref;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `module`

```

export module infinity_core:compact_state_data;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `mutex`

```
private:
    std::mutex mutex_;
    const size_t block_capacity_;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `mutex2_`

```

    std::mutex mutex2_;
    std::shared_ptr<BaseTableRef> new_table_ref_{}; // table ref after compact
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `mutex_`

```
private:
    std::mutex mutex_;
    const size_t block_capacity_;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `new_row_id`

```

    void AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `new_segment_`

```
public:
    // std::shared_ptr<SegmentEntry> new_segment_{};
    // std::vector<SegmentEntry *> old_segments_{};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `new_table_ref_`

```

    BaseTableRef *GetNewTableRef() const { return new_table_ref_.get(); }

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `old_row_id`

```

    void AddMap(RowID old_row_id, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `old_segments_`

```
    // std::shared_ptr<SegmentEntry> new_segment_{};
    // std::vector<SegmentEntry *> old_segments_{};
};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## P

### `pair`

```

    std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> GetToDelete() const;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `private`

```

private:
    std::mutex mutex_;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `public`

```

public:
    RowIDRemap(size_t block_capacity = DEFAULT_BLOCK_CAPACITY) : block_capacity_(block_capacity) {}
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## R

### `RowID`

```

export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `RowIDMap`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `RowIDRemap`

```

export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `range`

```
    RowIDRemap remapper_{};
    TxnTimeStamp scan_ts_ = UNCOMMIT_TS; // ts when compact get the visible range

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `ref`

```
import :meta_info;
import :base_table_ref;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `remapper_`

```
    std::vector<CompactSegmentData> segment_data_list_;
    RowIDRemap remapper_{};
    TxnTimeStamp scan_ts_ = UNCOMMIT_TS; // ts when compact get th...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `return`

```

    BaseTableRef *GetNewTableRef() const { return new_table_ref_.get(); }

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `row_id_map_`

```

    RowIDMap row_id_map_;
};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `SegmentEntry`

```
public:
    // std::shared_ptr<SegmentEntry> new_segment_{};
    // std::vector<SegmentEntry *> old_segments_{};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `SegmentID`

```

    void AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `SegmentIndexEntry`

```

    // std::map<SegmentID, SegmentIndexEntry *> GetSegmentIndexEntries(const std::string &index_name);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `SegmentOffset`

```

    void AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `SetScanTS`

```

    void SetScanTS(TxnTimeStamp scan_ts) {
        std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `scan_ts`

```

    void SetScanTS(TxnTimeStamp scan_ts) {
        std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `scan_ts_`

```
        std::lock_guard lock(mutex_);
        scan_ts_ = scan_ts;
    }
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `segment_data_list_`

```
public:
    std::vector<CompactSegmentData> segment_data_list_;
    RowIDRemap remapper_{};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `segment_id`

```

    void AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `shared_ptr`

```
public:
    // std::shared_ptr<SegmentEntry> new_segment_{};
    // std::vector<SegmentEntry *> old_segments_{};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `size_t`

```
public:
    RowIDRemap(size_t block_capacity = DEFAULT_BLOCK_CAPACITY) : block_capacity_(block_capacity) {}

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `std`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `string`

```

    // std::map<SegmentID, SegmentIndexEntry *> GetSegmentIndexEntries(const std::string &index_name);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `struct`

```

struct BlockIndex;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## T

### `TableInfo`

```
public:
    CompactStateData(std::shared_ptr<TableInfo> table_info);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `TxnTimeStamp`

```

    void AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `table`

```
import :meta_info;
import :base_table_ref;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `table_info`

```
public:
    CompactStateData(std::shared_ptr<TableInfo> table_info);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `to_delete_`

```
    std::mutex mutex_;
    std::vector<std::tuple<TxnTimeStamp, SegmentID, std::vector<SegmentOffset>>> to_delete_;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `tuple`

```
    std::mutex mutex_;
    std::vector<std::tuple<TxnTimeStamp, SegmentID, std::vector<SegmentOffset>>> to_delete_;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```
    RowIDRemap remapper_{};
    TxnTimeStamp scan_ts_ = UNCOMMIT_TS; // ts when compact get the visible range

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `unordered_map`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `using`

```
export class RowIDRemap {
    using RowIDMap = std::unordered_map<GlobalBlockID, std::map<BlockOffset, RowID>, GlobalBlockIDHash>;

```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `vector`

```
    // std::shared_ptr<SegmentEntry> new_segment_{};
    // std::vector<SegmentEntry *> old_segments_{};
};
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `visible`

```
    RowIDRemap remapper_{};
    TxnTimeStamp scan_ts_ = UNCOMMIT_TS; // ts when compact get the visible range

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `void`

```

    void AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id);

```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `when`

```
    RowIDRemap remapper_{};
    TxnTimeStamp scan_ts_ = UNCOMMIT_TS; // ts when compact get the visible range

```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_state_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
