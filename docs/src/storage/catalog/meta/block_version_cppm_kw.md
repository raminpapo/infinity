# Keywords Index: block_version.cppm

**Source:** `src/storage/catalog/meta/block_version.cppm`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_cppm_docs.md)

### `Append`

```

    void Append(TxnTimeStamp commit_ts, i32 row_count);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `BlockOffset`

```

    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `BlockVersion`

```

export struct BlockVersion {
    constexpr static std::string_view PATH = "version";
```

[↑ Back to docs](block_version_cppm_docs.md)

### `begin_ts`

```
    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
    i64 GetRowCount...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `block`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `block_version`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `bool`

```

    bool operator==(const CreateField &rhs) const { return create_ts_ == rhs.create_ts_ && row_count_ == rhs.row_count_; }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `buffer`

```
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind will issue BlockVersion::SaveToFile has
      ...
```

[↑ Back to docs](block_version_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `CheckDelete`

```

    bool CheckDelete(i32 offset, TxnTimeStamp check_ts) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `ColumnVector`

```

struct ColumnVector;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `CommitAppend`

```

    void CommitAppend(TxnTimeStamp save_ts, TxnTimeStamp commit_ts);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `CreateField`

```

struct CreateField {
    TxnTimeStamp create_ts_{};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `capacity`

```

    explicit BlockVersion(size_t capacity) : deleted_(capacity, 0) {}
    BlockVersion() = default;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `check_ts`

```

    bool CheckDelete(i32 offset, TxnTimeStamp check_ts) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `checkpoint`

```

    bool SaveToFile(TxnTimeStamp checkpoint_ts, LocalFileHandle &file_handler) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `checkpoint_ts`

```

    bool SaveToFile(TxnTimeStamp checkpoint_ts, LocalFileHandle &file_handler) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `commit_ts`

```

    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `const`

```

    bool operator==(const CreateField &rhs) const { return create_ts_ == rhs.create_ts_ && row_count_ == rhs.row_count_; }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `constexpr`

```
export struct BlockVersion {
    constexpr static std::string_view PATH = "version";

```

[↑ Back to docs](block_version_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `create_ts_`

```
struct CreateField {
    TxnTimeStamp create_ts_{};
    i64 row_count_{};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `created_`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)


## D

### `Delete`

```

    void GetDeleteTS(size_t offset, size_t size, ColumnVector &res) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `decide`

```

    TxnTimeStamp latest_change_ts_{}; // used by checkpoint to decide if the version file need to be flushed or not.
};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `default`

```
    explicit BlockVersion(size_t capacity) : deleted_(capacity, 0) {}
    BlockVersion() = default;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `deleted_`

```

    explicit BlockVersion(size_t capacity) : deleted_(capacity, 0) {}
    BlockVersion() = default;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_version_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `explicit`

```

    explicit BlockVersion(size_t capacity) : deleted_(capacity, 0) {}
    BlockVersion() = default;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `export`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)


## F

### `FileName`

```

    static std::shared_ptr<std::string> FileName() { return std::make_shared<std::string>(PATH); }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `field`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `file_handle`

```

import :local_file_handle;
import :status;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `file_handler`

```

    bool SaveToFile(TxnTimeStamp checkpoint_ts, LocalFileHandle &file_handler) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `flushed`

```

    TxnTimeStamp latest_change_ts_{}; // used by checkpoint to decide if the version file need to be flushed or not.
};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `from`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)


## G

### `GetCommitRowCount`

```

    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `GetCreateTS`

```

    void GetCreateTS(size_t offset, size_t size, ColumnVector &res) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `GetDeleteTS`

```

    void GetDeleteTS(size_t offset, size_t size, ColumnVector &res) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `GetRowCount`

```
    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
    i64 GetRowCount...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)


## H

### `has`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `i32`

```

    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `i64`

```
    TxnTimeStamp create_ts_{};
    i64 row_count_{};

```

[↑ Back to docs](block_version_cppm_docs.md)

### `ignore_invisible`

```

    Status Print(TxnTimeStamp commit_ts, i32 offset, bool ignore_invisible);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `import`

```

import :local_file_handle;
import :status;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `infinity`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `issue`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_cppm_docs.md)

### `LoadFromFile`

```
    void SaveToFile(LocalFileHandle *file_handle) const;
    static CreateField LoadFromFile(LocalFileHandle *file_handle);
};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `LocalFileHandle`

```

    void SaveToFile(LocalFileHandle *file_handle) const;
    static CreateField LoadFromFile(LocalFileHandle *file_handle);
```

[↑ Back to docs](block_version_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `latest_change_ts`

```

    [[nodiscard]] TxnTimeStamp latest_change_ts() const {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_cppm_docs.md)

### `latest_change_ts_`

```
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
        return latest_change_ts_;
    }
```

[↑ Back to docs](block_version_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_version_cppm_docs.md)

### `local_file_handle`

```

import :local_file_handle;
import :status;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `lock`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)


## M

### `make_shared`

```

    static std::shared_ptr<std::string> FileName() { return std::make_shared<std::string>(PATH); }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `meta`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)

### `module`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `mutable`

```
private:
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Val...
```

[↑ Back to docs](block_version_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](block_version_cppm_docs.md)

### `need`

```

    TxnTimeStamp latest_change_ts_{}; // used by checkpoint to decide if the version file need to be flushed or not.
};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] TxnTimeStamp latest_change_ts() const {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](block_version_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `offset`

```

    void GetCreateTS(size_t offset, size_t size, ColumnVector &res) const;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `only`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)

### `operator`

```

    bool operator==(const CreateField &rhs) const { return create_ts_ == rhs.create_ts_ && row_count_ == rhs.row_count_; }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `otherwise`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)


## P

### `PATH`

```
export struct BlockVersion {
    constexpr static std::string_view PATH = "version";

```

[↑ Back to docs](block_version_cppm_docs.md)

### `Print`

```

    Status Print(TxnTimeStamp commit_ts, i32 offset, bool ignore_invisible);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `pair`

```

    std::pair<BlockOffset, i32> GetCommitRowCount(TxnTimeStamp commit_ts) const;
    i32 GetRowCount(TxnTimeStamp begin_ts) const;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `private`

```

private:
    mutable std::shared_mutex rw_mutex_{};
```

[↑ Back to docs](block_version_cppm_docs.md)


## R

### `RestoreFromSnapshot`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)

### `RollbackDelete`

```

    void RollbackDelete(i32 offset);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `restore`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)

### `return`

```

    bool operator==(const CreateField &rhs) const { return create_ts_ == rhs.create_ts_ && row_count_ == rhs.row_count_; }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `rhs`

```

    bool operator==(const CreateField &rhs) const { return create_ts_ == rhs.create_ts_ && row_count_ == rhs.row_count_; }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `risk`

```
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind will issue BlockVersion::SaveToFile has
      ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `row_count`

```
    TxnTimeStamp create_ts_{};
    i64 row_count_{};

```

[↑ Back to docs](block_version_cppm_docs.md)

### `row_count_`

```
    TxnTimeStamp create_ts_{};
    i64 row_count_{};

```

[↑ Back to docs](block_version_cppm_docs.md)

### `rows`

```
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind will issue BlockVersion::SaveToFile has
      ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `rw_mutex_`

```
    [[nodiscard]] TxnTimeStamp latest_change_ts() const {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
        return latest_change_ts...
```

[↑ Back to docs](block_version_cppm_docs.md)


## S

### `SaveToFile`

```

    void SaveToFile(LocalFileHandle *file_handle) const;
    static CreateField LoadFromFile(LocalFileHandle *file_handle);
```

[↑ Back to docs](block_version_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `SpillToFile`

```

    void SpillToFile(LocalFileHandle *file_handle) const;
    static std::unique_ptr<BlockVersion> LoadFromFile(LocalFileHandle *file_handle);
```

[↑ Back to docs](block_version_cppm_docs.md)

### `Status`

```

    Status Delete(i32 offset, TxnTimeStamp commit_ts);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `same`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `save_ts`

```

    void CommitAppend(TxnTimeStamp save_ts, TxnTimeStamp commit_ts);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `second`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `shared_lock`

```
    [[nodiscard]] TxnTimeStamp latest_change_ts() const {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
        return latest_change_ts...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `shared_mutex`

```
    [[nodiscard]] TxnTimeStamp latest_change_ts() const {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
        return latest_change_ts...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `shared_ptr`

```

    static std::shared_ptr<std::string> FileName() { return std::make_shared<std::string>(PATH); }

```

[↑ Back to docs](block_version_cppm_docs.md)

### `size`

```

    explicit BlockVersion(size_t capacity) : deleted_(capacity, 0) {}
    BlockVersion() = default;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `size_t`

```

    explicit BlockVersion(size_t capacity) : deleted_(capacity, 0) {}
    BlockVersion() = default;
```

[↑ Back to docs](block_version_cppm_docs.md)

### `snapshot`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `static`

```
    void SaveToFile(LocalFileHandle *file_handle) const;
    static CreateField LoadFromFile(LocalFileHandle *file_handle);
};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `status`

```
import :local_file_handle;
import :status;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `std`

```
export struct BlockVersion {
    constexpr static std::string_view PATH = "version";

```

[↑ Back to docs](block_version_cppm_docs.md)

### `string`

```
export struct BlockVersion {
    constexpr static std::string_view PATH = "version";

```

[↑ Back to docs](block_version_cppm_docs.md)

### `string_view`

```
export struct BlockVersion {
    constexpr static std::string_view PATH = "version";

```

[↑ Back to docs](block_version_cppm_docs.md)

### `struct`

```

struct ColumnVector;

```

[↑ Back to docs](block_version_cppm_docs.md)


## T

### `TxnTimeStamp`

```
struct CreateField {
    TxnTimeStamp create_ts_{};
    i64 row_count_{};
```

[↑ Back to docs](block_version_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `timestamp`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_cppm_docs.md)

### `uninitialized`

```
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind will issue BlockVersion::SaveToFile has
      ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `unique_ptr`

```
    void SpillToFile(LocalFileHandle *file_handle) const;
    static std::unique_ptr<BlockVersion> LoadFromFile(LocalFileHandle *file_handle);

```

[↑ Back to docs](block_version_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `used`

```

    void RestoreFromSnapshot(TxnTimeStamp commit_ts); // restore from snapshot, only used by block meta

```

[↑ Back to docs](block_version_cppm_docs.md)


## V

### `Valgrind`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_cppm_docs.md)

### `vector`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `version`

```

export module infinity_core:block_version;

```

[↑ Back to docs](block_version_cppm_docs.md)

### `void`

```

    void SaveToFile(LocalFileHandle *file_handle) const;
    static CreateField LoadFromFile(LocalFileHandle *file_handle);
```

[↑ Back to docs](block_version_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `width`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `will`

```
    mutable std::shared_mutex rw_mutex_{};
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind wil...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `write`

```
    std::vector<CreateField> created_{}; // second field width is same as timestamp, otherwise Valgrind will issue BlockVersion::SaveToFile has
      ...
```

[↑ Back to docs](block_version_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
