# Keywords Index: virtual_store.cppm

**Source:** `src/storage/io/virtual_store.cppm`
**Total Keywords:** 200

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `AddCacheMissCount`

```
    static void AddRequestCount() { ++total_request_count_; }
    static void AddCacheMissCount() { ++cache_miss_count_; }
    static u64 TotalRequest...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `AddFileCompress`

```
    static std::ofstream BeginCompress(const std::string &compressed_file);
    static Status AddFileCompress(std::ofstream &ofstream, const std::stri...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `AddRequestCount`

```

    static void AddRequestCount() { ++total_request_count_; }
    static void AddCacheMissCount() { ++cache_miss_count_; }
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Aliyun`

```
    kGCS,       // Google cloud storage
    kOSS,       // Aliyun OSS
    kCOS,       // Tencent object store
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Azure`

```
    kAwsS3,
    kAzureBlob, // Azure object store
    kGCS,       // Google cloud storage
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `access_key`

```
                                  bool HTTPS = false,
                                  const std::string &access_key = "minioadmin",
                ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `access_mode`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `atomic`

```

    static std::atomic<u64> total_request_count_;
    static std::atomic<u64> cache_miss_count_;
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `BeginCompress`

```

    static std::ofstream BeginCompress(const std::string &compressed_file);
    static Status AddFileCompress(std::ofstream &ofstream, const std::str...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `BucketExists`

```
    //
    static Status BucketExists();

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `bool`

```
    static std::unique_ptr<StreamReader> OpenStreamReader(const std::string &path);
    static bool IsRegularFile(const std::string &path);
    static...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `bucket`

```
                                  const std::string &secret_key = "minioadmin",
                                  const std::string &bucket = "infinit...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `bucket_`

```
    static Status CopyObject(const std::string &src_object_name, const std::string &dst_object_name);
    static Status ListObjects(std::string_view b...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `bucket_name`

```
    static Status CopyObject(const std::string &src_object_name, const std::string &dst_object_name);
    static Status ListObjects(std::string_view b...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `CacheMissCount`

```
    static void AddRequestCount() { ++total_request_count_; }
    static void AddCacheMissCount() { ++cache_miss_count_; }
    static u64 TotalRequest...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `CleanupDirectory`

```
    static Status RemoveDirectory(const std::string &path);
    static Status CleanupDirectory(const std::string &path);
    static void RecursiveClea...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `ConcatenatePath`

```
    static size_t GetDirectorySize(const std::string &path);
    static std::string ConcatenatePath(const std::string &dir_path, const std::string &fi...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Copy`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `CopyObject`

```
    static Status RemoveObject(const std::string &object_name);
    static Status CopyObject(const std::string &src_object_name, const std::string &ds...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `CreateBucket`

```
    static bool IsInit();
    static Status CreateBucket();
    static Status DownloadObject(const std::string &file_dir, const std::string &object_na...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `cache_miss_count_`

```
    static void AddRequestCount() { ++total_request_count_; }
    static void AddCacheMissCount() { ++cache_miss_count_; }
    static u64 TotalRequest...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `class`

```

export enum class StorageType {
    kInvalid,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `cloud`

```
    kAzureBlob, // Azure object store
    kGCS,       // Google cloud storage
    kOSS,       // Aliyun OSS
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `compressed_file`

```

    static std::ofstream BeginCompress(const std::string &compressed_file);
    static Status AddFileCompress(std::ofstream &ofstream, const std::str...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `const`

```

export StorageType String2StorageType(const std::string &storage_type);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## D

### `DeleteFile`

```
    static bool Exists(const std::string &path);
    static Status DeleteFile(const std::string &path);
    static Status DeleteFileBG(const std::stri...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `DeleteFileBG`

```
    static Status DeleteFile(const std::string &path);
    static Status DeleteFileBG(const std::string &path);
    static Status MakeDirectory(const ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `DownloadObject`

```
    static Status CreateBucket();
    static Status DownloadObject(const std::string &file_dir, const std::string &object_name);
    static Status Upl...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `data_len`

```
    u8 *data_ptr_{};
    size_t data_len_{};
    size_t rc_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `data_len_`

```
    u8 *data_ptr_{};
    size_t data_len_{};
    size_t rc_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `data_ptr`

```
export struct MmapInfo {
    u8 *data_ptr_{};
    size_t data_len_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `data_ptr_`

```
export struct MmapInfo {
    u8 *data_ptr_{};
    size_t data_len_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `dir_path`

```
    static size_t GetDirectorySize(const std::string &path);
    static std::string ConcatenatePath(const std::string &dir_path, const std::string &fi...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `directory_entry`

```
    static Status Copy(const std::string &dst_file, const std::string &src_file);
    static std::tuple<std::vector<std::shared_ptr<std::filesystem::d...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `dst_file`

```
    static Status Truncate(const std::string &file_name, size_t new_length);
    static Status Merge(const std::string &dst_file, const std::string &s...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `dst_object_name`

```
    static Status RemoveObject(const std::string &object_name);
    static Status CopyObject(const std::string &src_object_name, const std::string &ds...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## E

### `EndCompress`

```
    static Status AddFileCompress(std::ofstream &ofstream, const std::string &filename);
    static void EndCompress(std::ofstream &ofstream);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Exists`

```
    static bool IsRegularFile(const std::string &path);
    static bool Exists(const std::string &path);
    static Status DeleteFile(const std::strin...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `enum`

```

export enum class StorageType {
    kInvalid,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `export`

```

export module infinity_core:virtual_store;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## F

### `FileAccessMode`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `false`

```
                                  const std::string &URL = "http://localhost:9000",
                                  bool HTTPS = false,
            ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `file_dir`

```
    static Status CreateBucket();
    static Status DownloadObject(const std::string &file_dir, const std::string &object_name);
    static Status Upl...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `file_name`

```
    static Status Rename(const std::string &old_path, const std::string &new_path);
    static Status Truncate(const std::string &file_name, size_t ne...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `file_path`

```
    static size_t GetDirectorySize(const std::string &path);
    static std::string ConcatenatePath(const std::string &dir_path, const std::string &fi...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `filename`

```
    static std::ofstream BeginCompress(const std::string &compressed_file);
    static Status AddFileCompress(std::ofstream &ofstream, const std::stri...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `filesystem`

```
    static Status Copy(const std::string &dst_file, const std::string &src_file);
    static std::tuple<std::vector<std::shared_ptr<std::filesystem::d...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `friend`

```

    friend class ObjectStorageProcess;
};
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## G

### `GetDirectorySize`

```
    static std::string GetParentPath(const std::string &path);
    static size_t GetDirectorySize(const std::string &path);
    static std::string Con...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `GetFileSize`

```
    static std::tuple<std::vector<std::shared_ptr<std::filesystem::directory_entry>>, Status> ListDirectory(const std::string &path);
    static size_...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `GetParentPath`

```
    static size_t GetFileSize(const std::string &path);
    static std::string GetParentPath(const std::string &path);
    static size_t GetDirectoryS...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Google`

```
    kAzureBlob, // Azure object store
    kGCS,       // Google cloud storage
    kOSS,       // Aliyun OSS
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## H

### `HTTPS`

```
                                  const std::string &URL = "http://localhost:9000",
                                  bool HTTPS = false,
            ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Huawei`

```
    kCOS,       // Tencent object store
    kOBS,       // Huawei object store
    kHDFS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `http`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `InitRemoteStore`

```

    static Status InitRemoteStore(StorageType storage_type = StorageType::kMinio,
                                  const std::string &URL = "http://...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `IsInit`

```

    static bool IsInit();
    static Status CreateBucket();
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `IsRegularFile`

```
    static std::unique_ptr<StreamReader> OpenStreamReader(const std::string &path);
    static bool IsRegularFile(const std::string &path);
    static...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `i32`

```

    static i32 MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len);
    static i32 MunmapFile(const std::string &file_path);
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `import`

```

import :status;
import :local_file_handle;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:virtual_store;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:virtual_store;

```

[↑ Back to docs](virtual_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `ListDirectory`

```
    static Status Copy(const std::string &dst_file, const std::string &src_file);
    static std::tuple<std::vector<std::shared_ptr<std::filesystem::d...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `ListObjects`

```
    static Status CopyObject(const std::string &src_object_name, const std::string &dst_object_name);
    static Status ListObjects(std::string_view b...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `LocalFileHandle`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `length`

```
    static Status Rename(const std::string &old_path, const std::string &new_path);
    static Status Truncate(const std::string &file_name, size_t ne...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `local_file_handle`

```
import :status;
import :local_file_handle;
import :stream_reader;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `localhost`

```
    static Status InitRemoteStore(StorageType storage_type = StorageType::kMinio,
                                  const std::string &URL = "http://l...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## M

### `MakeDirectory`

```
    static Status DeleteFileBG(const std::string &path);
    static Status MakeDirectory(const std::string &path);
    static Status RemoveDirectory(c...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Merge`

```
    static Status Truncate(const std::string &file_name, size_t new_length);
    static Status Merge(const std::string &dst_file, const std::string &s...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `MmapFile`

```

    static i32 MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len);
    static i32 MunmapFile(const std::string &file_path);
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `MmapFilePart`

```

    static i32 MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr);
    static i32 MunmapFilePart(u8 *data_ptr, s...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `MmapInfo`

```

export struct MmapInfo {
    u8 *data_ptr_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `MunmapAllFiles`

```

    static void MunmapAllFiles();

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `MunmapFile`

```
    static i32 MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len);
    static i32 MunmapFile(const std::string &file_path);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `MunmapFilePart`

```
    static i32 MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr);
    static i32 MunmapFilePart(u8 *data_ptr, si...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `mapped_files_`

```
    static std::mutex mtx_;
    static std::unordered_map<std::string, MmapInfo> mapped_files_;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `minioadmin`

```
                                  bool HTTPS = false,
                                  const std::string &access_key = "minioadmin",
                ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `module`

```

export module infinity_core:virtual_store;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `mtx_`

```
private:
    static std::mutex mtx_;
    static std::unordered_map<std::string, MmapInfo> mapped_files_;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `mutex`

```
private:
    static std::mutex mtx_;
    static std::unordered_map<std::string, MmapInfo> mapped_files_;
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `new_length`

```
    static Status Rename(const std::string &old_path, const std::string &new_path);
    static Status Truncate(const std::string &file_name, size_t ne...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `new_path`

```
    static void RecursiveCleanupAllEmptyDir(const std::string &path);
    static Status Rename(const std::string &old_path, const std::string &new_pat...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## O

### `OSS`

```
    kGCS,       // Google cloud storage
    kOSS,       // Aliyun OSS
    kCOS,       // Tencent object store
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `ObjectStorageProcess`

```

    friend class ObjectStorageProcess;
};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Open`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `OpenStreamReader`

```
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::unique_ptr<...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `object`

```
import :s3_client;
import :object_storage_process;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `object_name`

```
    static Status CreateBucket();
    static Status DownloadObject(const std::string &file_dir, const std::string &object_name);
    static Status Upl...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `object_names`

```
    static Status CopyObject(const std::string &src_object_name, const std::string &dst_object_name);
    static Status ListObjects(std::string_view b...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `object_storage_process`

```
import :s3_client;
import :object_storage_process;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `offset`

```

    static i32 MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr);
    static i32 MunmapFilePart(u8 *data_ptr, s...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `ofstream`

```

    static std::ofstream BeginCompress(const std::string &compressed_file);
    static Status AddFileCompress(std::ofstream &ofstream, const std::str...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `old_path`

```
    static void RecursiveCleanupAllEmptyDir(const std::string &path);
    static Status Rename(const std::string &old_path, const std::string &new_pat...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## P

### `path`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `prefix`

```
    static Status CopyObject(const std::string &src_object_name, const std::string &dst_object_name);
    static Status ListObjects(std::string_view b...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `private`

```

private:
    static std::mutex mtx_;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `public`

```
export class VirtualStore {
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode acces...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## R

### `RecursiveCleanupAllEmptyDir`

```
    static Status CleanupDirectory(const std::string &path);
    static void RecursiveCleanupAllEmptyDir(const std::string &path);
    static Status R...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `RemoveDirectory`

```
    static Status MakeDirectory(const std::string &path);
    static Status RemoveDirectory(const std::string &path);
    static Status CleanupDirecto...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `RemoveObject`

```
    static Status UploadObject(const std::string &file_dir, const std::string &object_name);
    static Status RemoveObject(const std::string &object_...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Rename`

```
    static void RecursiveCleanupAllEmptyDir(const std::string &path);
    static Status Rename(const std::string &old_path, const std::string &new_pat...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `rc_`

```
    size_t data_len_{};
    size_t rc_{};
};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `return`

```
    static void AddCacheMissCount() { ++cache_miss_count_; }
    static u64 TotalRequestCount() { return total_request_count_; }
    static u64 CacheM...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## S

### `S3Client`

```
    static std::string bucket_;
    static std::unique_ptr<S3Client> s3_client_;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Status`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `StorageType`

```

export enum class StorageType {
    kInvalid,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `StreamReader`

```
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::unique_ptr<...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `String2StorageType`

```

export StorageType String2StorageType(const std::string &storage_type);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `s3_client`

```
import :stream_reader;
import :s3_client;
import :object_storage_process;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `s3_client_`

```
    static std::string bucket_;
    static std::unique_ptr<S3Client> s3_client_;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `secret_key`

```
                                  const std::string &access_key = "minioadmin",
                                  const std::string &secret_key = "min...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `shared_ptr`

```
    static Status Copy(const std::string &dst_file, const std::string &src_file);
    static std::tuple<std::vector<std::shared_ptr<std::filesystem::d...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `size_t`

```
    u8 *data_ptr_{};
    size_t data_len_{};
    size_t rc_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `src_file`

```
    static Status Truncate(const std::string &file_name, size_t new_length);
    static Status Merge(const std::string &dst_file, const std::string &s...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `src_object_name`

```
    static Status RemoveObject(const std::string &object_name);
    static Status CopyObject(const std::string &src_object_name, const std::string &ds...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `static`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `status`

```

import :status;
import :local_file_handle;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `storage`

```
import :s3_client;
import :object_storage_process;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `storage_type`

```

export StorageType String2StorageType(const std::string &storage_type);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `storage_type_`

```

    static StorageType storage_type_;
    static std::string bucket_;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `store`

```

export module infinity_core:virtual_store;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `stream_reader`

```
import :local_file_handle;
import :stream_reader;
import :s3_client;
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `string`

```

export StorageType String2StorageType(const std::string &storage_type);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `string_view`

```
    static Status CopyObject(const std::string &src_object_name, const std::string &dst_object_name);
    static Status ListObjects(std::string_view b...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `struct`

```

export struct MmapInfo {
    u8 *data_ptr_{};
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## T

### `Tencent`

```
    kOSS,       // Aliyun OSS
    kCOS,       // Tencent object store
    kOBS,       // Huawei object store
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `ToString`

```

export std::string ToString(StorageType storage_type);

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `TotalRequestCount`

```
    static void AddCacheMissCount() { ++cache_miss_count_; }
    static u64 TotalRequestCount() { return total_request_count_; }
    static u64 CacheM...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Truncate`

```
    static Status Rename(const std::string &old_path, const std::string &new_path);
    static Status Truncate(const std::string &file_name, size_t ne...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `total_request_count_`

```

    static void AddRequestCount() { ++total_request_count_; }
    static void AddCacheMissCount() { ++cache_miss_count_; }
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `tuple`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## U

### `URL`

```
    static Status InitRemoteStore(StorageType storage_type = StorageType::kMinio,
                                  const std::string &URL = "http://l...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `UnInitRemoteStore`

```

    static Status UnInitRemoteStore();

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `UploadObject`

```
    static Status DownloadObject(const std::string &file_dir, const std::string &object_name);
    static Status UploadObject(const std::string &file_...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `u64`

```
    static void AddCacheMissCount() { ++cache_miss_count_; }
    static u64 TotalRequestCount() { return total_request_count_; }
    static u64 CacheM...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `unique_ptr`

```
public:
    static std::tuple<std::unique_ptr<LocalFileHandle>, Status> Open(const std::string &path, FileAccessMode access_mode);
    static std::uni...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `unordered_map`

```
    static std::mutex mtx_;
    static std::unordered_map<std::string, MmapInfo> mapped_files_;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `VirtualStore`

```

export class VirtualStore {
public:
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `vector`

```
    static Status Copy(const std::string &dst_file, const std::string &src_file);
    static std::tuple<std::vector<std::shared_ptr<std::filesystem::d...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `virtual_store`

```

export module infinity_core:virtual_store;

```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `void`

```
    static Status CleanupDirectory(const std::string &path);
    static void RecursiveCleanupAllEmptyDir(const std::string &path);
    static Status R...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
