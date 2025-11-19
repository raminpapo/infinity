# Keywords Index: persistence_manager.cppm

**Source:** `src/storage/persistence/persistence_manager.cppm`
**Total Keywords:** 271

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `AddObjAddrToKVStore`

```

    // void AddObjAddrToKVStore(const std::string &path, const ObjAddr &obj_addr);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `AddrSerializer`

```
    size_t current_object_ref_count_ = 0;
    friend struct AddrSerializer;
};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Append`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `after`

```
    // file_path is the key of local_path_obj_ and may not exist. tmp_file_path is the file which contains the data to be persisted.
    // tmp_file_p...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `all`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `append`

```

    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `because`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `before`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `bool`

```

    bool Valid() const { return !obj_key_.empty(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `buf`

```
    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
    // static ObjAddr ReadBufAdv(const char *&buf);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `build`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## C

### `COMPACT`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CheckValid`

```

    void CheckValid();

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Cleanup`

```

    [[nodiscard]] PersistWriteResult Cleanup(const std::string &file_path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CleanupNoLock`

```
    // Cleanup
    void CleanupNoLock(const ObjAddr &object_addr,
                       std::vector<std::string> &persist_keys,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Create`

```

    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Current`

```
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX operations should call this method to finalize the current object.
    [[nodiscard]] PersistWriteR...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CurrentObjAppendNoLock`

```
    // It finalizes current object if new size exceeds the size limit.
    void CurrentObjAppendNoLock(const std::string &tmp_file_path, size_t file_s...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CurrentObjFinalize`

```
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX operations should call this method to finalize the current object.
    [[nodiscard]] PersistWriteR...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CurrentObjFinalizeNoLock`

```
    // Finalize current object.
    void CurrentObjFinalizeNoLock(std::vector<std::string> &persist_keys);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `CurrentObjRoomNoLock`

```
    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoomN...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `cache`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `cached`

```

    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `call`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `char`

```
    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
    // static ObjAddr ReadBufAdv(const char *&buf);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `check`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `check_ref_count`

```
                       std::vector<std::string> &drop_from_remote_keys,
                       bool check_ref_count = false);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `class`

```

class KVStore;
class KVInstance;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `cleanup`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `const`

```

    bool Valid() const { return !obj_key_.empty(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `constexpr`

```
    // static ObjAddr ReadBufAdv(const char *&buf);
    static constexpr std::string KeyEmpty = "KEY_EMPTY";
};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `contains`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `current`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `current_object`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `current_object_key_`

```
    // Current unsealed object key
    std::string current_object_key_;
    size_t current_object_size_ = 0;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `current_object_parts_`

```
    size_t current_object_size_ = 0;
    size_t current_object_parts_ = 0;
    size_t current_object_ref_count_ = 0;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `current_object_ref_count_`

```
    size_t current_object_parts_ = 0;
    size_t current_object_ref_count_ = 0;
    friend struct AddrSerializer;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `current_object_size_`

```
    std::string current_object_key_;
    size_t current_object_size_ = 0;
    size_t current_object_parts_ = 0;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## D

### `DUMP`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Deserialize`

```

    void Deserialize(std::string_view obj_str);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Download`

```

    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `data`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `data_dir`

```
                       const std::string &workspace,
                       const std::string &data_dir,
                       size_t object_size_lim...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `deleted`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `disk`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `drop_from_remote_keys`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `drop_from_remote_keys_`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `drop_keys_`

```
    std::vector<std::string> persist_keys_;          // object that should be persisted to local disk. because of cleanup current_object
    std::vect...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## E

### `each`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `empty`

```

    bool Valid() const { return !obj_key_.empty(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `exceeds`

```
    // Append file to the current object.
    // It finalizes current object if new size exceeds the size limit.
    void CurrentObjAppendNoLock(const...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `exist`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `existing`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `export`

```

export module infinity_core:persistence_manager;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## F

### `Finalize`

```
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX operations should call this method to finalize the current object.
    [[nodiscard]] PersistWriteR...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Force`

```

    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX ope...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `false`

```
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX operations should call this method to finalize the current object.
    [[nodiscard]] PersistWriteR...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `file_path`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `file_size`

```
    // It finalizes current object if new size exceeds the size limit.
    void CurrentObjAppendNoLock(const std::string &tmp_file_path, size_t file_s...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `files`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `filesystem`

```

    std::string GetObjPath(const std::string &obj_key) const { return std::filesystem::path(workspace_).append(obj_key).string(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `finalize`

```

    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX ope...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `finalized`

```

    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX ope...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `finalizes`

```
    // Append file to the current object.
    // It finalizes current object if new size exceeds the size limit.
    void CurrentObjAppendNoLock(const...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `forbidden`

```

    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX ope...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `friend`

```
    size_t current_object_ref_count_ = 0;
    friend struct AddrSerializer;
};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `from`

```
    std::vector<std::string> persist_keys_;          // object that should be persisted to local disk. because of cleanup current_object
    std::vect...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## G

### `GetAllFiles`

```
    std::unordered_map<std::string, std::shared_ptr<ObjStat>> GetAllObjects() const;
    std::unordered_map<std::string, ObjAddr> GetAllFiles() const;...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetAllObjects`

```

    std::unordered_map<std::string, std::shared_ptr<ObjStat>> GetAllObjects() const;
    std::unordered_map<std::string, ObjAddr> GetAllFiles() const...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetDirectorySize`

```

    // std::tuple<size_t, Status> GetDirectorySize(const std::string &path_str);
    // ObjAddr GetObjCacheWithoutCnt(const std::string &local_path);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetFileSize`

```

    std::tuple<size_t, Status> GetFileSize(const std::string &file_path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetObjCache`

```
    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] P...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetObjCacheWithoutCnt`

```
    // std::tuple<size_t, Status> GetDirectorySize(const std::string &path_str);
    // ObjAddr GetObjCacheWithoutCnt(const std::string &local_path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetObjPath`

```

    std::string GetObjPath(const std::string &obj_key) const { return std::filesystem::path(workspace_).append(obj_key).string(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetObjStatByObjAddr`

```

    // ObjStat GetObjStatByObjAddr(const ObjAddr &obj_addr);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `GetSizeInBytes`

```

    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## I

### `IMPORT`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `INDEX`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Increase`

```

    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `import`

```

import :obj_status;
import :status;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:persistence_manager;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:persistence_manager;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `int`

```
    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoomN...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `its`

```
    // file_path is the key of local_path_obj_ and may not exist. tmp_file_path is the file which contains the data to be persisted.
    // tmp_file_p...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## J

### `json`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## K

### `KEY_EMPTY`

```
    // static ObjAddr ReadBufAdv(const char *&buf);
    static constexpr std::string KeyEmpty = "KEY_EMPTY";
};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `KVInstance`

```
class KVStore;
class KVInstance;
class ObjectStatAccessor;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `KVStore`

```

class KVStore;
class KVInstance;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `KeyEmpty`

```
    // static ObjAddr ReadBufAdv(const char *&buf);
    static constexpr std::string KeyEmpty = "KEY_EMPTY";
};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `key`

```
export struct ObjAddr {
    std::string obj_key_{};
    size_t part_offset_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `kv_store`

```
     */
    KVStore *kv_store() const { return kv_store_; }
    void SetKvStore(KVStore *kv_store);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `kv_store_`

```
     */
    KVStore *kv_store() const { return kv_store_; }
    void SetKvStore(KVStore *kv_store);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `local`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `local_data_dir_`

```
    std::string workspace_;
    std::string local_data_dir_;
    size_t object_size_limit_;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `local_path`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `local_path_obj_`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `local_storage`

```
                       size_t object_size_limit,
                       bool local_storage = true);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `location`

```

    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `logical`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## M

### `MEM`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `means`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `method`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `mtx_`

```

    mutable std::mutex mtx_;
    // std::unordered_map<std::string, ObjStat> object_stats_;        // obj_key -> ObjStat
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `mutable`

```

    mutable std::mutex mtx_;
    // std::unordered_map<std::string, ObjStat> object_stats_;        // obj_key -> ObjStat
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `mutex`

```

    mutable std::mutex mtx_;
    // std::unordered_map<std::string, ObjStat> object_stats_;        // obj_key -> ObjStat
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## N

### `namespace`

```
// A view means a logical plan
namespace infinity {

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `new`

```

    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `nlohmann`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `nodiscard`

```
    // tmp_file_path will be deleted after its data be persisted.
    [[nodiscard]] PersistWriteResult Persist(const std::string &file_path, const std...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `nullptr`

```
    std::vector<std::string> drop_from_remote_keys_; // object that should be removed from remote storage. because of object's all parts are deleted
 ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## O

### `OPTIMIZE`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjAddr`

```

export struct ObjAddr {
    std::string obj_key_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjAlignment`

```
public:
    constexpr static size_t ObjAlignment = 8;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjAppend`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjCreate`

```
private:
    std::string ObjCreate();

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjStat`

```
    std::vector<std::string> drop_from_remote_keys_; // object that should be removed from remote storage. because of object's all parts are deleted
 ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjectStatAccessor`

```
class KVInstance;
class ObjectStatAccessor;
class ObjectStats;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `ObjectStats`

```
class ObjectStatAccessor;
class ObjectStats;
export class Storage;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_addr`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_addr_`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_key`

```
export struct ObjAddr {
    std::string obj_key_{};
    size_t part_offset_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_key_`

```
export struct ObjAddr {
    std::string obj_key_{};
    size_t part_offset_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_stat`

```

import :obj_status;
import :status;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_stat_`

```
    std::vector<std::string> drop_from_remote_keys_; // object that should be removed from remote storage. because of object's all parts are deleted
 ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_status`

```

import :obj_status;
import :status;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obj_str`

```

    void Deserialize(std::string_view obj_str);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `object`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `object_addr`

```
    // Cleanup
    void CleanupNoLock(const ObjAddr &object_addr,
                       std::vector<std::string> &persist_keys,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `object_size_limit`

```
                       const std::string &data_dir,
                       size_t object_size_limit,
                       bool local_storage = true)...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `object_size_limit_`

```
    std::string local_data_dir_;
    size_t object_size_limit_;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `object_stats_`

```
    mutable std::mutex mtx_;
    // std::unordered_map<std::string, ObjStat> object_stats_;        // obj_key -> ObjStat
    // std::shared_ptr<Object...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `only`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `operation`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `operations`

```
    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX oper...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## P

### `Persist`

```

export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `PersistReadResult`

```

export struct PersistReadResult {
    ObjAddr obj_addr_;                               // where data should read from
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `PersistWriteResult`

```

export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `PersistenceManager`

```

export class PersistenceManager {
public:
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `PutObjCache`

```

    [[nodiscard]] PersistWriteResult PutObjCache(const std::string &file_path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `part_offset_`

```
    std::string obj_key_{};
    size_t part_offset_{};
    size_t part_size_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `part_size_`

```
    size_t part_offset_{};
    size_t part_size_{};

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `parts`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `path`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `path_str`

```

    // std::tuple<size_t, Status> GetDirectorySize(const std::string &path_str);
    // ObjAddr GetObjCacheWithoutCnt(const std::string &local_path);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `persist_keys`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `persist_keys_`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `persisted`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `persistence_manager`

```

export module infinity_core:persistence_manager;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `plan`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `private`

```

private:
    std::string ObjCreate();
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `public`

```
export class PersistenceManager {
public:
    constexpr static size_t ObjAlignment = 8;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## R

### `ReadBufAdv`

```
    // void WriteBufAdv(char *&buf) const;
    // static ObjAddr ReadBufAdv(const char *&buf);
    static constexpr std::string KeyEmpty = "KEY_EMPTY"...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `RemovePrefix`

```

    std::string RemovePrefix(const std::string &path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Returns`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `read`

```
export struct PersistReadResult {
    ObjAddr obj_addr_;                               // where data should read from
    std::vector<std::string> dro...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `refcount`

```

    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `remote`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `removed`

```
    std::vector<std::string> persist_keys_;          // object that should be persisted to local disk. because of cleanup current_object
    std::vect...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `return`

```

    bool Valid() const { return !obj_key_.empty(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `returned`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `returns`

```

    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `room`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## S

### `SaveLocalPath`

```
public: // for unit test
        // void SaveLocalPath(const std::string &local_path, const ObjAddr &object_addr);
private:
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `SaveObjStat`

```
private:
    // void SaveObjStat(const std::string &obj_key, const std::shared_ptr<ObjStat> &obj_stat);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Serialize`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `SetKvStore`

```
    KVStore *kv_store() const { return kv_store_; }
    void SetKvStore(KVStore *kv_store);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Status`

```

    std::tuple<size_t, Status> GetFileSize(const std::string &file_path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Storage`

```
class ObjectStats;
export class Storage;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Subsequent`

```

    // Force finalize current object. Subsequent append on the finalized object is forbidden.
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX ope...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `shared_ptr`

```
    std::vector<std::string> drop_from_remote_keys_; // object that should be removed from remote storage. because of object's all parts are deleted
 ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `should`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `size`

```
    std::string obj_key_{};
    size_t part_offset_{};
    size_t part_size_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `size_t`

```
    std::string obj_key_{};
    size_t part_offset_{};
    size_t part_size_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `stat`

```

import :obj_status;
import :status;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `static`

```
    // void WriteBufAdv(char *&buf) const;
    // static ObjAddr ReadBufAdv(const char *&buf);
    static constexpr std::string KeyEmpty = "KEY_EMPTY"...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `status`

```

import :obj_status;
import :status;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `storage`

```
    std::vector<std::string> drop_keys_;             // object that should be removed from local disk. because of 1. disk used over limit
    std::vec...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `storage_`

```

    Storage *storage_;
    KVStore *kv_store_{nullptr};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `store`

```

    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `string`

```
export struct ObjAddr {
    std::string obj_key_{};
    size_t part_offset_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `string_view`

```

    void Deserialize(std::string_view obj_str);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `struct`

```

export struct ObjAddr {
    std::string obj_key_{};
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `sum_of_parts_size`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## T

### `TODO`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `test`

```

public: // for unit test
        // void SaveLocalPath(const std::string &local_path, const ObjAddr &object_addr);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `that`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `tmp_file_path`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `true`

```
                       size_t object_size_limit,
                       bool local_storage = true);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `try_compose`

```
    // tmp_file_path will be deleted after its data be persisted.
    [[nodiscard]] PersistWriteResult Persist(const std::string &file_path, const std...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `tuple`

```

    std::tuple<size_t, Status> GetFileSize(const std::string &file_path);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `User`

```

    // Returns the room (size limit - sum_of_parts_size) of current object. User should check before each ObjAppend operation.
    int CurrentObjRoom...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Utils`

```
    /**
     * Utils
     */
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `unit`

```

public: // for unit test
        // void SaveLocalPath(const std::string &local_path, const ObjAddr &object_addr);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `unordered_map`

```

    std::unordered_map<std::string, std::shared_ptr<ObjStat>> GetAllObjects() const;
    std::unordered_map<std::string, ObjAddr> GetAllFiles() const...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `unsealed`

```
    std::shared_ptr<ObjectStats> object_stats_{};
    // Current unsealed object key
    std::string current_object_key_;
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `used`

```
    std::vector<std::string> persist_keys_;          // object that should be persisted to local disk. because of cleanup current_object
    std::vect...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## V

### `Valid`

```

    bool Valid() const { return !obj_key_.empty(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `validate`

```
    // IMPORT / COMPACT / OPTIMIZE / DUMP MEM INDEX operations should call this method to finalize the current object.
    [[nodiscard]] PersistWriteR...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `vector`

```
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::vector<std::string> persist_keys_; ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `view`

```

// A view means a logical plan
namespace infinity {
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `void`

```

    void Deserialize(std::string_view obj_str);

```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `WriteBufAdv`

```
    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
    // static ObjAddr ReadBufAdv(const char *&buf);
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `where`

```
export struct PersistWriteResult {
    ObjAddr obj_addr_;                               // where data is persisted, only returned by Persist
    std::...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `which`

```
    // Create new object or append to current object, and returns the location.
    // file_path is the key of local_path_obj_ and may not exist. tmp_...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `whole`

```

    // Download the whole object from object store if it's not in cache. Increase refcount and return the cached object file path.
    [[nodiscard]] ...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `will`

```
    // file_path is the key of local_path_obj_ and may not exist. tmp_file_path is the file which contains the data to be persisted.
    // tmp_file_p...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `workspace`

```

    // TODO: build cache from existing files under workspace
    PersistenceManager(Storage *storage,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `workspace_`

```

    std::string GetObjPath(const std::string &obj_key) const { return std::filesystem::path(workspace_).append(obj_key).string(); }

```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persistence_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
