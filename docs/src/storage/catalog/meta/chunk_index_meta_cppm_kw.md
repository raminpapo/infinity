# Keywords Index: chunk_index_meta.cppm

**Source:** `src/storage/catalog/meta/chunk_index_meta.cppm`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `BufferObj`

```
class SegmentIndexMeta;
class BufferObj;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `base_name`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `base_name_`

```
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_size)
        : base_name_(base_name), ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `base_row_id`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `base_row_id_`

```
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_size)
        : base_name_(base_name), ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `ChunkID`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `ChunkIndexMeta`

```

export struct ChunkIndexMetaInfo {
    ChunkIndexMetaInfo() = default;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

export struct ChunkIndexMetaInfo {
    ChunkIndexMetaInfo() = default;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `ChunkIndexSnapshotInfo`

```
namespace infinity {
export struct ChunkIndexSnapshotInfo;
class KVInstance;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `chunk_`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `chunk_id`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `chunk_id_`

```

    ChunkID chunk_id() const { return chunk_id_; }

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `chunk_index_meta`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `chunk_info`

```

    Status GetChunkInfo(ChunkIndexMetaInfo *&chunk_info);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `chunk_info_`

```

    std::optional<ChunkIndexMetaInfo> chunk_info_;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `class`

```
export struct ChunkIndexSnapshotInfo;
class KVInstance;
class SegmentIndexMeta;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `const`

```

    void ToJson(nlohmann::json &json) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## D

### `default`

```
export struct ChunkIndexMetaInfo {
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `export`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## F

### `FilePaths`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `FromJson`

```

    void FromJson(std::string_view json_str);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `fmt`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `format`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `fulltext`

```
    size_t row_cnt_{};
    size_t term_cnt_{}; // used only in fulltext index
    size_t index_size_{};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## G

### `GetChunkIndexTag`

```

    std::string GetChunkIndexTag(const std::string &tag) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `GetChunkInfo`

```

    Status GetChunkInfo(ChunkIndexMetaInfo *&chunk_info);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `GetIndexBuffer`

```

    Status GetIndexBuffer(BufferObj *&index_buffer);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `IndexFileName`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `InitSet`

```

    Status InitSet(const ChunkIndexMetaInfo &chunk_info);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `idx`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `import`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `index`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `index_buffer`

```

    Status GetIndexBuffer(BufferObj *&index_buffer);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `index_buffer_`

```

    BufferObj *index_buffer_ = nullptr;
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `index_size`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `index_size_`

```
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_size)
        : base_name_(base_name), ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## J

### `json`

```

    void ToJson(nlohmann::json &json) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `json_str`

```

    void FromJson(std::string_view json_str);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `KVInstance`

```
export struct ChunkIndexSnapshotInfo;
class KVInstance;
class SegmentIndexMeta;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance &kv_instance_;
    SegmentIndexMeta &segment_index_meta_;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `LoadChunkInfo`

```
private:
    Status LoadChunkInfo();

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `LoadIndexBuffer`

```

    Status LoadIndexBuffer();

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `LoadSet`

```

    Status LoadSet();

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo(ChunkID chunk_id);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `module`

```

export module infinity_core:chunk_index_meta;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `mtx_`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `mutable`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `mutex`

```
private:
    mutable std::mutex mtx_;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export struct ChunkIndexSnapshotInfo;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `nlohmann`

```

    void ToJson(nlohmann::json &json) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `nullptr`

```

    BufferObj *index_buffer_ = nullptr;
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `only`

```
    size_t row_cnt_{};
    size_t term_cnt_{}; // used only in fulltext index
    size_t index_size_{};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `optional`

```

    std::optional<ChunkIndexMetaInfo> chunk_info_;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## P

### `paths`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `private`

```

private:
    Status LoadChunkInfo();
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `public`

```
export class ChunkIndexMeta {
public:
    ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta);
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## R

### `RestoreSet`

```

    Status RestoreSet();

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `RestoreSetFromSnapshot`

```

    Status RestoreSetFromSnapshot(const ChunkIndexMetaInfo &chunk_info);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `RowID`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `return`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `row_cnt`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `row_cnt_`

```
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_size)
        : base_name_(base_name), ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `SegmentIndexMeta`

```
class KVInstance;
class SegmentIndexMeta;
class BufferObj;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `SetChunkInfo`

```

    Status SetChunkInfo(const ChunkIndexMetaInfo &chunk_info);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `Status`

```

    Status GetChunkInfo(ChunkIndexMetaInfo *&chunk_info);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `segment_index_meta`

```
public:
    ChunkIndexMeta(ChunkID chunk_id, SegmentIndexMeta &segment_index_meta);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `segment_index_meta_`

```

    SegmentIndexMeta &segment_index_meta() const { return segment_index_meta_; }

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `shared_ptr`

```

    std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo(ChunkID chunk_id);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `size_t`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `static`

```

    static std::string IndexFileName(ChunkID chunk_id) { return fmt::format("chunk_{}.idx", chunk_id); }
};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `status`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `std`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `string`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `string_view`

```

    void FromJson(std::string_view json_str);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `struct`

```
namespace infinity {
export struct ChunkIndexSnapshotInfo;
class KVInstance;
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## T

### `ToJson`

```

    void ToJson(nlohmann::json &json) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `tag`

```

    std::string GetChunkIndexTag(const std::string &tag) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `term_cnt`

```
    ChunkIndexMetaInfo() = default;
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_siz...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `term_cnt_`

```
    ChunkIndexMetaInfo(std::string base_name, RowID base_row_id, size_t row_cnt, size_t term_cnt, size_t index_size)
        : base_name_(base_name), ...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `tuple`

```

    std::tuple<std::shared_ptr<ChunkIndexSnapshotInfo>, Status> MapMetaToSnapShotInfo(ChunkID chunk_id);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## U

### `UninitSet`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `UsageFlag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `used`

```
    size_t row_cnt_{};
    size_t term_cnt_{}; // used only in fulltext index
    size_t index_size_{};
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `vector`

```

    Status FilePaths(std::vector<std::string> &paths);

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `void`

```

    void ToJson(nlohmann::json &json) const;

```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chunk_index_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
