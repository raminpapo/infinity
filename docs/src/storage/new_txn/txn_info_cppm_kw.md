# Keywords Index: txn_info.cppm

**Source:** `src/storage/new_txn/txn_info.cppm`
**Total Keywords:** 106

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `auto_flush_`

```
    bool committed_{false};
    bool auto_flush_{false};
    std::vector<std::shared_ptr<FlushDataEntry>> entries_{};
```

[↑ Back to docs](txn_info_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `begin_ts_`

```
    TransactionID txn_id_;
    TxnTimeStamp begin_ts_;
    TxnTimeStamp commit_ts_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `bool`

```
    TxnTimeStamp checkpoint_ts_;
    bool committed_{false};
    bool auto_flush_{false};
```

[↑ Back to docs](txn_info_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `ChunkID`

```
    SegmentID segment_id_;
    std::vector<ChunkID> deprecated_chunk_ids_;
    ChunkID new_chunk_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `checkpoint_ts_`

```
    TxnTimeStamp commit_ts_;
    TxnTimeStamp checkpoint_ts_;
    bool committed_{false};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `commit_ts_`

```
    TxnTimeStamp begin_ts_;
    TxnTimeStamp commit_ts_;
    TxnTimeStamp checkpoint_ts_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `committed_`

```
    TxnTimeStamp checkpoint_ts_;
    bool committed_{false};
    bool auto_flush_{false};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_info_cppm_docs.md)


## D

### `db_id_`

```
    std::string table_name_;
    u64 db_id_;
    std::string db_name_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `db_name_`

```
    u64 db_id_;
    std::string db_name_;
};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `deprecated_chunk_ids_`

```
    SegmentID segment_id_;
    std::vector<ChunkID> deprecated_chunk_ids_;
    ChunkID new_chunk_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `deprecated_segment_ids_`

```
    bool committed_{false};
    std::vector<SegmentID> deprecated_segment_ids_;
    SegmentID new_segment_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `dropped_keys_`

```
    bool committed_{false};
    std::vector<std::string> dropped_keys_;
    std::vector<std::shared_ptr<MetaKey>> metas_;
```

[↑ Back to docs](txn_info_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `entries_`

```
    bool auto_flush_{false};
    std::vector<std::shared_ptr<FlushDataEntry>> entries_{};
};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `export`

```

export module infinity_core:txn_info;

```

[↑ Back to docs](txn_info_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## F

### `FlushDataEntry`

```

struct FlushDataEntry;
struct MetaKey;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `false`

```
    TxnTimeStamp checkpoint_ts_;
    bool committed_{false};
    bool auto_flush_{false};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_info_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `import`

```

import std;
import :infinity_type;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `index_id_`

```
    std::string index_name_;
    u64 index_id_;
};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `index_name_`

```
    std::string db_name_;
    std::string index_name_;
    u64 index_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `infinity`

```

export module infinity_core:txn_info;

```

[↑ Back to docs](txn_info_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:txn_info;

```

[↑ Back to docs](txn_info_cppm_docs.md)

### `infinity_type`

```
import std;
import :infinity_type;

```

[↑ Back to docs](txn_info_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](txn_info_cppm_docs.md)


## M

### `MetaKey`

```
struct FlushDataEntry;
struct MetaKey;

```

[↑ Back to docs](txn_info_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `metas_`

```
    std::vector<std::string> dropped_keys_;
    std::vector<std::shared_ptr<MetaKey>> metas_;
};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `module`

```

export module infinity_core:txn_info;

```

[↑ Back to docs](txn_info_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](txn_info_cppm_docs.md)

### `new_chunk_id_`

```
    std::vector<ChunkID> deprecated_chunk_ids_;
    ChunkID new_chunk_id_;
    u64 table_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `new_segment_id_`

```
    std::vector<SegmentID> deprecated_segment_ids_;
    SegmentID new_segment_id_;
    u64 table_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_info_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `row_count_`

```
    std::vector<SegmentID> segment_ids_{};
    u64 row_count_{};
};
```

[↑ Back to docs](txn_info_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `SegmentID`

```
    bool committed_{false};
    std::vector<SegmentID> deprecated_segment_ids_;
    SegmentID new_segment_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `segment_id_`

```
    std::vector<SegmentID> deprecated_segment_ids_;
    SegmentID new_segment_id_;
    u64 table_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `segment_ids_`

```
    bool committed_{false};
    std::vector<SegmentID> deprecated_segment_ids_;
    SegmentID new_segment_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `shared_ptr`

```
    TransactionID txn_id_;
    std::shared_ptr<std::string> txn_text_;
};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `std`

```

import std;
import :infinity_type;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `string`

```
    TransactionID txn_id_;
    std::shared_ptr<std::string> txn_text_;
};
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `struct`

```

struct FlushDataEntry;
struct MetaKey;
```

[↑ Back to docs](txn_info_cppm_docs.md)


## T

### `TransactionID`

```
export struct TxnInfo {
    TransactionID txn_id_;
    std::shared_ptr<std::string> txn_text_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnCheckpointInfo`

```

export struct TxnCheckpointInfo {
    TransactionID txn_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnCleanInfo`

```

export struct TxnCleanInfo {
    TransactionID txn_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnCompactInfo`

```

export struct TxnCompactInfo {
    TransactionID txn_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnImportInfo`

```

export struct TxnImportInfo {
    TransactionID txn_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnInfo`

```

export struct TxnInfo {
    TransactionID txn_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnOptimizeInfo`

```

export struct TxnOptimizeInfo {
    TransactionID txn_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `TxnTimeStamp`

```
    TransactionID txn_id_;
    TxnTimeStamp begin_ts_;
    TxnTimeStamp commit_ts_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `table_id_`

```
    SegmentID new_segment_id_;
    u64 table_id_;
    std::string table_name_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `table_name_`

```
    u64 table_id_;
    std::string table_name_;
    u64 db_id_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `txn_id_`

```
export struct TxnInfo {
    TransactionID txn_id_;
    std::shared_ptr<std::string> txn_text_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `txn_info`

```

export module infinity_core:txn_info;

```

[↑ Back to docs](txn_info_cppm_docs.md)

### `txn_text_`

```
    TransactionID txn_id_;
    std::shared_ptr<std::string> txn_text_;
};
```

[↑ Back to docs](txn_info_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `u64`

```
    SegmentID new_segment_id_;
    u64 table_id_;
    std::string table_name_;
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `vector`

```
    bool auto_flush_{false};
    std::vector<std::shared_ptr<FlushDataEntry>> entries_{};
};
```

[↑ Back to docs](txn_info_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](txn_info_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](txn_info_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](txn_info_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
