# Keywords Index: virtual_store_impl.cpp

**Source:** `src/storage/io/virtual_store_impl.cpp`
**Total Keywords:** 401

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `AddFileCompress`

```

Status VirtualStore::AddFileCompress(std::ofstream &ofstream, const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `absolute`

```
Status VirtualStore::DeleteFile(const std::string &file_name) {
    if (!std::filesystem::path(file_name).is_absolute()) {
        UnrecoverableError(...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `access_key`

```
                                     bool HTTPS,
                                     const std::string &access_key,
                                 ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `access_mode`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `align_length`

```
    size_t diff = offset - align_offset;
    size_t align_length = length + diff;
    int fd = open(file_path.c_str(), O_RDONLY);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `align_offset`

```
i32 VirtualStore::MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr) {
    size_t align_offset = offset / getpage...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `aligned_ptr`

```
    size_t align_offset = offset / getpagesize() * getpagesize();
    u8 *aligned_ptr = data_ptr - offset + align_offset;
    size_t align_length = le...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `aliyun`

```
        case StorageType::kOSS: {
            return "aliyun object storage service";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `atomic_uint64_t`

```
std::unique_ptr<S3Client> VirtualStore::s3_client_ = nullptr;
std::atomic_uint64_t VirtualStore::total_request_count_ = 0;
std::atomic_uint64_t Virtua...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `auto`

```
std::unique_ptr<StreamReader> VirtualStore::OpenStreamReader(const std::string &path) {
    auto res = std::make_unique<StreamReader>();
    auto stat...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `aws`

```

    if (storage_type == "aws_s3") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `aws_s3`

```

    if (storage_type == "aws_s3") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `azure`

```

    if (storage_type == "azure_blob") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `azure_blob`

```

    if (storage_type == "azure_blob") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `BeginCompress`

```

std::ofstream VirtualStore::BeginCompress(const std::string &compressed_file) {
    std::ofstream output(compressed_file, std::ios::binary);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `BucketExists`

```
Status VirtualStore::CreateBucket() {
    auto bucket_check_status = s3_client_->BucketExists(bucket_);
    if (!bucket_check_status.ok()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `beg`

```
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `begin`

```
    std::lock_guard<std::mutex> lock(mtx_);
    for (auto it = mapped_files_.begin(); it != mapped_files_.end(); ++it) {
        auto &mmap_info = it-...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `binary`

```
    if (!std::filesystem::exists(file_name)) {
        std::ofstream file(file_name, std::ios::out | std::ios::binary | std::ios::trunc);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `blob`

```

    if (storage_type == "azure_blob") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `bool`

```
// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
    std::error_code error_cod...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `break`

```
            fd = open(path.c_str(), O_RDONLY, 0666);
            break;
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `bucket`

```
StorageType VirtualStore::storage_type_ = StorageType::kInvalid;
std::string VirtualStore::bucket_ = "infinity";
std::unique_ptr<S3Client> VirtualStor...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `bucket_`

```
StorageType VirtualStore::storage_type_ = StorageType::kInvalid;
std::string VirtualStore::bucket_ = "infinity";
std::unique_ptr<S3Client> VirtualStor...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `bucket_check_status`

```
Status VirtualStore::CreateBucket() {
    auto bucket_check_status = s3_client_->BucketExists(bucket_);
    if (!bucket_check_status.ok()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `bucket_name`

```

Status VirtualStore::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    s3_client_->Lis...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `buffer`

```
    }
    char buffer[DEFAULT_READ_BUFFER_SIZE];
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `CalcMD5`

```
    // Write raw file md5
    std::string md5 = CalcMD5(raw_data.data(), raw_file_size);
    ofstream.write(md5.c_str(), MD5_DIGEST_LENGTH);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Can`

```
        if (!std::filesystem::create_directories(new_dir_path, ec)) {
            UnrecoverableError(fmt::format("Can't create parent directory {}: {}...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Clean`

```
    }
    LOG_DEBUG(fmt::format("Clean file: {}", file_name));
    return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `CleanupDirectory`

```

Status VirtualStore::CleanupDirectory(const std::string &path) {
    if (!std::filesystem::path(path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Compression`

```
    if (compressed_size < 0) {
        return Status::IOError("Compression failed");
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ConcatenatePath`

```

std::string VirtualStore::ConcatenatePath(const std::string &dir_path, const std::string &file_path) {
    std::filesystem::path full_path = std::fil...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `CopyObject`

```
}
Status VirtualStore::CopyObject(const std::string &src_object_name, const std::string &dst_object_name) {
    if (VirtualStore::storage_type_ == Sto...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `CopyTask`

```
        case StorageType::kMinio: {
            auto copy_task = std::make_shared<CopyTask>(src_object_name, dst_object_name);
            auto object...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `CreateBucket`

```

Status VirtualStore::CreateBucket() {
    auto bucket_check_status = s3_client_->BucketExists(bucket_);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `c_str`

```
        case FileAccessMode::kRead: {
            fd = open(path.c_str(), O_RDONLY, 0666);
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `cache`

```

// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `cache_miss_count_`

```
std::atomic_uint64_t VirtualStore::total_request_count_ = 0;
std::atomic_uint64_t VirtualStore::cache_miss_count_ = 0;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `case`

```
    switch (storage_type) {
        case StorageType::kLocal: {
            return "local";
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `catch`

```
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry); });
    ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `cerrno`

```

#include <cerrno>
#include <fcntl.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `char`

```
    }
    char buffer[DEFAULT_READ_BUFFER_SIZE];
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `cleanup`

```
    } catch (const std::filesystem::filesystem_error &e) {
        UnrecoverableError(fmt::format("CleanupDirectory cleanup {} exception: {}", path, e...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `clear`

```
    }
    mapped_files_.clear();
}
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `close`

```
    dstFile.write(buffer, srcFile.gcount());
    srcFile.close();
    dstFile.close();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `cloud`

```
        case StorageType::kGCS: {
            return "google cloud storage";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `code`

```
bool VirtualStore::Exists(const std::string &path) {
    std::error_code error_code;
    fs::path p{path};
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `compressed`

```

std::ofstream VirtualStore::BeginCompress(const std::string &compressed_file) {
    std::ofstream output(compressed_file, std::ios::binary);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `compressed_data`

```
    size_t max_compressed_size = LZ4_compressBound(raw_file_size);
    std::vector<char> compressed_data(max_compressed_size);

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `compressed_file`

```

std::ofstream VirtualStore::BeginCompress(const std::string &compressed_file) {
    std::ofstream output(compressed_file, std::ios::binary);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `compressed_size`

```

    size_t max_compressed_size = LZ4_compressBound(raw_file_size);
    std::vector<char> compressed_data(max_compressed_size);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `const`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `copy_options`

```
    try {
        std::filesystem::copy(src_path, dst_path, fs::copy_options::update_existing);
    } catch (const std::filesystem::filesystem_error &...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `copy_task`

```
        case StorageType::kMinio: {
            auto copy_task = std::make_shared<CopyTask>(src_object_name, dst_object_name);
            auto object...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `cos`

```

    if (storage_type == "cos") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `create`

```
    fs::path p{path};
    std::filesystem::create_directories(p, error_code);
    if (error_code.value() != 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `create_directories`

```
    fs::path p{path};
    std::filesystem::create_directories(p, error_code);
    if (error_code.value() != 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## D

### `DEFAULT_READ_BUFFER_SIZE`

```
    }
    char buffer[DEFAULT_READ_BUFFER_SIZE];
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Delete`

```

Status VirtualStore::DeleteFile(const std::string &file_name) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `DeleteFile`

```

Status VirtualStore::DeleteFile(const std::string &file_name) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `DeleteFileBG`

```

Status VirtualStore::DeleteFileBG(const std::string &path) {
    switch (VirtualStore::storage_type_) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `DownloadObject`

```

Status VirtualStore::DownloadObject(const std::string &file_path, const std::string &object_name) {
    if (VirtualStore::storage_type_ == StorageTyp...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `DownloadTask`

```
        case StorageType::kMinio: {
            auto download_task = std::make_shared<DownloadTask>(file_path, object_name);
            auto object_s...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `data`

```

i32 VirtualStore::MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len) {
    if (!std::filesystem::path(file_path).is_absolute()) ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `data_len`

```

i32 VirtualStore::MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len) {
    if (!std::filesystem::path(file_path).is_absolute()) ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `data_len_`

```
        data_ptr = mmap_info.data_ptr_;
        data_len = mmap_info.data_len_;
        mmap_info.rc_++;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `data_ptr`

```

i32 VirtualStore::MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len) {
    if (!std::filesystem::path(file_path).is_absolute()) ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `data_ptr_`

```
        auto &mmap_info = it->second;
        data_ptr = mmap_info.data_ptr_;
        data_len = mmap_info.data_len_;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            return "invalid";
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `defined`

```
                     MADV_NORMAL
#if defined(linux) || defined(__linux) || defined(__linux__)
                         | MADV_DONTDUMP
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `delete`

```
    if (!Exists(p)) {
        LOG_WARN(fmt::format("The {} to be deleted does not exists ", file_name));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `deleted`

```
    if (!Exists(p)) {
        LOG_WARN(fmt::format("The {} to be deleted does not exists ", file_name));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `destination`

```
    if (!dstFile.is_open()) {
        UnrecoverableError(fmt::format("Failed to open destination file {}", dst_path));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `diff`

```
    size_t align_offset = offset / getpagesize() * getpagesize();
    size_t diff = offset - align_offset;
    size_t align_length = length + diff;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `dir_entry`

```
    try {
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `dir_path`

```

    std::filesystem::path new_dir_path = std::filesystem::path(new_path).parent_path();
    if (!std::filesystem::exists(new_dir_path)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `directory`

```
    if (VirtualStore::Exists(path)) {
        if (std::filesystem::is_directory(path)) {
            return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `directory_entry`

```

std::tuple<std::vector<std::shared_ptr<std::filesystem::directory_entry>>, Status> VirtualStore::ListDirectory(const std::string &path) {
    if (!st...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `directory_iterator`

```
    try {
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `disk`

```

// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `does`

```
    if (!Exists(p)) {
        LOG_WARN(fmt::format("The {} to be deleted does not exists ", file_name));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `download_task`

```
        case StorageType::kMinio: {
            auto download_task = std::make_shared<DownloadTask>(file_path, object_name);
            auto object_s...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `drop_task`

```
        case StorageType::kMinio: {
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = in...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `dst`

```

Status VirtualStore::Merge(const std::string &dst_path, const std::string &src_path) {
    if (!std::filesystem::path(dst_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `dst_dir`

```

    std::string dst_dir = GetParentPath(dst_path);
    if (!VirtualStore::Exists(dst_dir)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `dst_object_name`

```
}
Status VirtualStore::CopyObject(const std::string &src_object_name, const std::string &dst_object_name) {
    if (VirtualStore::storage_type_ == Sto...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `dst_path`

```

Status VirtualStore::Merge(const std::string &dst_path, const std::string &src_path) {
    if (!std::filesystem::path(dst_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## E

### `EndCompress`

```

void VirtualStore::EndCompress(std::ofstream &ofstream) { ofstream.close(); }

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ErrorCode`

```
    if (!bucket_check_status.ok()) {
        if (bucket_check_status.code() == ErrorCode::kMinioBucketNotExists) {
            return s3_client_->Make...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Exists`

```
// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
    std::error_code error_cod...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `else`

```
        return is_exists;
    } else {
        UnrecoverableError(fmt::format("{} exists exception: {}", path, strerror(errno)));
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `emplace`

```
    std::ranges::for_each(std::filesystem::directory_iterator{path},
                          [&](const auto &dir_entry) { file_array.emplace_back(st...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `emplace_back`

```
    std::ranges::for_each(std::filesystem::directory_iterator{path},
                          [&](const auto &dir_entry) { file_array.emplace_back(st...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `end`

```
    auto it = mapped_files_.find(file_path);
    if (it != mapped_files_.end()) {
        auto &mmap_info = it->second;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `endif`

```
                         | MADV_DONTDUMP
#endif
    );
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `entry`

```
    try {
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `erase`

```
        munmap(mmap_info.data_ptr_, mmap_info.data_len_);
        mapped_files_.erase(it);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `errno`

```

#include <cerrno>
#include <fcntl.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `error_code`

```
bool VirtualStore::Exists(const std::string &path) {
    std::error_code error_code;
    fs::path p{path};
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `error_msg`

```
    if (!is_deleted) {
        std::string error_msg = fmt::format("Failed to delete file: {}: {}", file_name, strerror(errno));
        LOG_ERROR(err...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `exception`

```
    } else {
        UnrecoverableError(fmt::format("{} exists exception: {}", path, strerror(errno)));
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `exists`

```
    fs::path p{path};
    bool is_exists = std::filesystem::exists(p, error_code);
    if (error_code.value() == 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## F

### `Failed`

```
    if (!is_deleted) {
        std::string error_msg = fmt::format("Failed to delete file: {}: {}", file_name, strerror(errno));
        LOG_ERROR(err...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `File`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `FileAccessMode`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `For`

```

// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `failed`

```
    if (fd == -1) {
        return {nullptr, Status::IOError(fmt::format("File: {} open failed: {}", path, strerror(errno)))};
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `fcntl`

```
#include <cerrno>
#include <fcntl.h>
#include <lz4.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `file_array`

```

    std::vector<std::shared_ptr<std::filesystem::directory_entry>> file_array;
    std::ranges::for_each(std::filesystem::directory_iterator{path},
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `file_name`

```

Status VirtualStore::DeleteFile(const std::string &file_name) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `file_path`

```

std::string VirtualStore::ConcatenatePath(const std::string &dir_path, const std::string &file_path) {
    std::filesystem::path full_path = std::fil...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `file_size`

```
    }
    return std::filesystem::file_size(path);
}
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `filename`

```

    // Write the filename size
    size_t filename_size = input_file.size();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `filename_size`

```
    // Write the filename size
    size_t filename_size = input_file.size();
    ofstream.write(reinterpret_cast<char *>(&filename_size), sizeof(filen...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `filesystem_error`

```
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry); });
    ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `find`

```
    std::lock_guard<std::mutex> lock(mtx_);
    auto it = mapped_files_.find(file_path);
    if (it != mapped_files_.end()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `fmt`

```
    if (fd == -1) {
        return {nullptr, Status::IOError(fmt::format("File: {} open failed: {}", path, strerror(errno)))};
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `for_each`

```
    try {
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `format`

```
    if (fd == -1) {
        return {nullptr, Status::IOError(fmt::format("File: {} open failed: {}", path, strerror(errno)))};
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `full_path`

```
std::string VirtualStore::ConcatenatePath(const std::string &dir_path, const std::string &file_path) {
    std::filesystem::path full_path = std::file...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## G

### `GetDirectorySize`

```

size_t VirtualStore::GetDirectorySize(const std::string &path) {
    if (!std::filesystem::path(path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `GetFileSize`

```

size_t VirtualStore::GetFileSize(const std::string &path) {
    if (!std::filesystem::path(path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `GetParentPath`

```

    std::string dst_dir = GetParentPath(dst_path);
    if (!VirtualStore::Exists(dst_dir)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `gcount`

```
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
        dstFile.write(buffer, srcFile.gcount());
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `gcs`

```

    if (storage_type == "gcs") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `get`

```
i32 VirtualStore::MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr) {
    size_t align_offset = offset / getpage...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `getpagesize`

```
i32 VirtualStore::MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr) {
    size_t align_offset = offset / getpage...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `google`

```
        case StorageType::kGCS: {
            return "google cloud storage";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## H

### `HTTPS`

```
                                     const std::string &URL,
                                     bool HTTPS,
                                     con...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `hadoop`

```
        case StorageType::kHDFS: {
            return "hadoop file system";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `hdfs`

```

    if (storage_type == "hdfs") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `huawei`

```
        case StorageType::kOBS: {
            return "huawei object storage service";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## I

### `IOError`

```
    if (fd == -1) {
        return {nullptr, Status::IOError(fmt::format("File: {} open failed: {}", path, strerror(errno)))};
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `InfinityContext`

```
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = infinity::InfinityContext::instance()....
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Init`

```
    auto res = std::make_unique<StreamReader>();
    auto status = res->Init(path);
    if (!status.ok()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `InitRemoteStore`

```

Status VirtualStore::InitRemoteStore(StorageType storage_type,
                                     const std::string &URL,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `InvalidStorageType`

```
    if (VirtualStore::storage_type_ == StorageType::kLocal) {
        return Status::InvalidStorageType("object_storage", "local");
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `IsInit`

```

bool VirtualStore::IsInit() { return s3_client_.get() != nullptr; }

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `i32`

```
std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
    sw...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ifstream`

```
    fs::path src{src_path};
    std::ifstream srcFile(src, std::ios::binary);
    if (!srcFile.is_open()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `import`

```

import :virtual_store;
import :s3_client_minio;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `include`

```

#include <cerrno>
#include <fcntl.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:virtual_store.impl;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `infinity_context`

```
import :s3_client_minio;
import :infinity_context;
import :utility;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:virtual_store.impl;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `input`

```

Status VirtualStore::AddFileCompress(std::ofstream &ofstream, const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `input_file`

```

Status VirtualStore::AddFileCompress(std::ofstream &ofstream, const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `instance`

```
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = infinity::InfinityContext::instance()....
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `int`

```
    size_t filename_size = input_file.size();
    ofstream.write(reinterpret_cast<char *>(&filename_size), sizeof(filename_size));

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `invalid`

```
        default: {
            return "invalid";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ios`

```
    if (!std::filesystem::exists(file_name)) {
        std::ofstream file(file_name, std::ios::out | std::ios::binary | std::ios::trunc);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_absolute`

```
Status VirtualStore::DeleteFile(const std::string &file_name) {
    if (!std::filesystem::path(file_name).is_absolute()) {
        UnrecoverableError(...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_deleted`

```
    }
    bool is_deleted = std::filesystem::remove(p, error_code);
    if (error_code.value() != 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_directory`

```
    if (VirtualStore::Exists(path)) {
        if (std::filesystem::is_directory(path)) {
            return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_empty`

```

    if (std::filesystem::is_empty(path)) {
        std::filesystem::remove(path);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_exists`

```
    fs::path p{path};
    bool is_exists = std::filesystem::exists(p, error_code);
    if (error_code.value() == 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_open`

```
    std::ifstream srcFile(src, std::ios::binary);
    if (!srcFile.is_open()) {
        UnrecoverableError(fmt::format("Failed to open source file {}"...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `is_regular_file`

```
    for (const auto &entry : std::filesystem::recursive_directory_iterator(path)) {
        if (std::filesystem::is_regular_file(entry.status())) {
  ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `isn`

```
    if (!std::filesystem::path(file_name).is_absolute()) {
        UnrecoverableError(fmt::format("{} isn't absolute path.", file_name));
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    }
    LOG_DEBUG(fmt::format("Clean file: {}", file_name));
    return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LOG_ERROR`

```
        std::string error_msg = fmt::format("Failed to delete file: {}: {}", file_name, strerror(errno));
        LOG_ERROR(error_msg);
        Status...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (!Exists(p)) {
        LOG_WARN(fmt::format("The {} to be deleted does not exists ", file_name));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LZ4_compressBound`

```

    size_t max_compressed_size = LZ4_compressBound(raw_file_size);
    std::vector<char> compressed_data(max_compressed_size);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LZ4_compress_default`

```

    i32 compressed_size = LZ4_compress_default(raw_data.data(), compressed_data.data(), raw_file_size, max_compressed_size);
    if (compressed_size ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ListDirectory`

```

std::tuple<std::vector<std::shared_ptr<std::filesystem::directory_entry>>, Status> VirtualStore::ListDirectory(const std::string &path) {
    if (!st...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ListObjects`

```

Status VirtualStore::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    s3_client_->Lis...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LocalDropTask`

```
        case StorageType::kMinio: {
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = in...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `LocalFileHandle`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `len_f`

```
    }
    long len_f = std::filesystem::file_size(file_path);
    if (len_f == 0)
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `length`

```

Status VirtualStore::Truncate(const std::string &file_name, size_t new_length) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `linux`

```
                     MADV_NORMAL
#if defined(linux) || defined(__linux) || defined(__linux__)
                         | MADV_DONTDUMP
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `local`

```
StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `lock`

```
    data_len = 0;
    std::lock_guard<std::mutex> lock(mtx_);
    auto it = mapped_files_.find(file_path);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `lock_guard`

```
    data_len = 0;
    std::lock_guard<std::mutex> lock(mtx_);
    auto it = mapped_files_.find(file_path);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `long`

```
    }
    long len_f = std::filesystem::file_size(file_path);
    if (len_f == 0)
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `lz4`

```
#include <fcntl.h>
#include <lz4.h>
#include <openssl/md5.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## M

### `MADV_DONTDUMP`

```
#if defined(linux) || defined(__linux) || defined(__linux__)
                         | MADV_DONTDUMP
#endif
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MADV_NORMAL`

```
                     len_f,
                     MADV_NORMAL
#if defined(linux) || defined(__linux) || defined(__linux__)
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MAP_FAILED`

```
    close(f);
    if (tmpd == MAP_FAILED)
        return -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MAP_SHARED`

```
    i32 f = open(file_path.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    close(f);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MD5_DIGEST_LENGTH`

```
    std::string md5 = CalcMD5(raw_data.data(), raw_file_size);
    ofstream.write(md5.c_str(), MD5_DIGEST_LENGTH);

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MakeBucket`

```
        if (bucket_check_status.code() == ErrorCode::kMinioBucketNotExists) {
            return s3_client_->MakeBucket(bucket_);
        } else {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MakeDirectory`

```

Status VirtualStore::MakeDirectory(const std::string &path) {
    if (VirtualStore::Exists(path)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Merge`

```

Status VirtualStore::Merge(const std::string &dst_path, const std::string &src_path) {
    if (!std::filesystem::path(dst_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MmapFile`

```

i32 VirtualStore::MmapFile(const std::string &file_path, u8 *&data_ptr, size_t &data_len) {
    if (!std::filesystem::path(file_path).is_absolute()) ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MmapFilePart`

```

i32 VirtualStore::MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr) {
    size_t align_offset = offset / getpag...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MmapInfo`

```
std::mutex VirtualStore::mtx_;
std::unordered_map<std::string, MmapInfo> VirtualStore::mapped_files_;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MunmapAllFiles`

```

void VirtualStore::MunmapAllFiles() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MunmapFile`

```

i32 VirtualStore::MunmapFile(const std::string &file_path) {
    if (!std::filesystem::path(file_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `MunmapFilePart`

```

i32 VirtualStore::MunmapFilePart(u8 *data_ptr, size_t offset, size_t length) {
    size_t align_offset = offset / getpagesize() * getpagesize();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `madvise`

```
        return -1;
    i32 rc = madvise(tmpd,
                     len_f,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `make_shared`

```
        case StorageType::kMinio: {
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = in...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `make_unique`

```
    }
    return {std::make_unique<LocalFileHandle>(fd, path, access_mode), Status::OK()};
}
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `mapped_files_`

```
std::mutex VirtualStore::mtx_;
std::unordered_map<std::string, MmapInfo> VirtualStore::mapped_files_;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `max_compressed_size`

```

    size_t max_compressed_size = LZ4_compressBound(raw_file_size);
    std::vector<char> compressed_data(max_compressed_size);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `md5`

```
#include <lz4.h>
#include <openssl/md5.h>
#include <sys/mman.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `message`

```
    if (error_code.value() != 0) {
        UnrecoverableError(fmt::format("Delete directory {} exception: {}", path, error_code.message()));
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `minio`

```
import :virtual_store;
import :s3_client_minio;
import :infinity_context;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `mman`

```
#include <openssl/md5.h>
#include <sys/mman.h>
#include <sys/stat.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `mmap`

```
    if (it != mapped_files_.end()) {
        auto &mmap_info = it->second;
        data_ptr = mmap_info.data_ptr_;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `mmap_info`

```
    if (it != mapped_files_.end()) {
        auto &mmap_info = it->second;
        data_ptr = mmap_info.data_ptr_;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `mtx_`

```

std::mutex VirtualStore::mtx_;
std::unordered_map<std::string, MmapInfo> VirtualStore::mapped_files_;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `munmap`

```
    if (mmap_info.rc_ == 0) {
        munmap(mmap_info.data_ptr_, mmap_info.data_len_);
        mapped_files_.erase(it);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `mutex`

```

std::mutex VirtualStore::mtx_;
std::unordered_map<std::string, MmapInfo> VirtualStore::mapped_files_;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## N

### `NULL`

```
    i32 f = open(file_path.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    close(f);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Not`

```
        default: {
            return Status::NotSupport("Not support storage type");
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            return Status::NotSupport("Not support storage type");
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `network`

```
        case StorageType::kNFS: {
            return "network file system";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `new_dir_path`

```

    std::filesystem::path new_dir_path = std::filesystem::path(new_path).parent_path();
    if (!std::filesystem::exists(new_dir_path)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `new_length`

```

Status VirtualStore::Truncate(const std::string &file_name, size_t new_length) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `new_path`

```

Status VirtualStore::Rename(const std::string &old_path, const std::string &new_path) {
    if (!std::filesystem::path(old_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `nfs`

```

    if (storage_type == "nfs") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `now`

```
        case FileAccessMode::kMmapRead: {
            UnrecoverableError("Unsupported now.");
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `nullptr`

```
    if (fd == -1) {
        return {nullptr, Status::IOError(fmt::format("File: {} open failed: {}", path, strerror(errno)))};
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## O

### `O_CREAT`

```
        case FileAccessMode::kWrite: {
            fd = open(path.c_str(), O_RDWR | O_CREAT, 0666);
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `O_RDONLY`

```
        case FileAccessMode::kRead: {
            fd = open(path.c_str(), O_RDONLY, 0666);
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `O_RDWR`

```
        case FileAccessMode::kWrite: {
            fd = open(path.c_str(), O_RDWR | O_CREAT, 0666);
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Open`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `OpenStreamReader`

```

std::unique_ptr<StreamReader> VirtualStore::OpenStreamReader(const std::string &path) {
    auto res = std::make_unique<StreamReader>();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `object`

```
        case StorageType::kOSS: {
            return "aliyun object storage service";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `object_name`

```

Status VirtualStore::DownloadObject(const std::string &file_path, const std::string &object_name) {
    if (VirtualStore::storage_type_ == StorageTyp...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `object_names`

```

Status VirtualStore::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    s3_client_->Lis...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `object_storage`

```
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = infinity::InfinityContext::instance()....
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `object_storage_processor`

```
            auto drop_task = std::make_shared<LocalDropTask>(path);
            auto object_storage_processor = infinity::InfinityContext::instance()....
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `obs`

```
    }
    if (storage_type == "obs") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `offset`

```

i32 VirtualStore::MmapFilePart(const std::string &file_path, size_t offset, size_t length, u8 *&data_ptr) {
    size_t align_offset = offset / getpag...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ofstream`

```
    if (!std::filesystem::exists(file_name)) {
        std::ofstream file(file_name, std::ios::out | std::ios::binary | std::ios::trunc);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `old_path`

```

Status VirtualStore::Rename(const std::string &old_path, const std::string &new_path) {
    if (!std::filesystem::path(old_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `open`

```
#include <lz4.h>
#include <openssl/md5.h>
#include <sys/mman.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `openssl`

```
#include <lz4.h>
#include <openssl/md5.h>
#include <sys/mman.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `oss`

```

    if (storage_type == "oss") {
        return StorageType::kLocal;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `out`

```
    if (!std::filesystem::exists(file_name)) {
        std::ofstream file(file_name, std::ios::out | std::ios::binary | std::ios::trunc);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `output`

```
std::ofstream VirtualStore::BeginCompress(const std::string &compressed_file) {
    std::ofstream output(compressed_file, std::ios::binary);
    retur...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## P

### `PROT_READ`

```
    i32 f = open(file_path.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    close(f);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `parent`

```

    std::filesystem::path new_dir_path = std::filesystem::path(new_path).parent_path();
    if (!std::filesystem::exists(new_dir_path)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `parent_path`

```

    std::filesystem::path new_dir_path = std::filesystem::path(new_path).parent_path();
    if (!std::filesystem::exists(new_dir_path)) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `path`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `prefix`

```

Status VirtualStore::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    s3_client_->Lis...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `RecursiveCleanupAllEmptyDir`

```

void VirtualStore::RecursiveCleanupAllEmptyDir(const std::string &path) {
    if (!VirtualStore::Exists(path) || !std::filesystem::is_directory(path)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Remote`

```

// Remote storage
StorageType VirtualStore::storage_type_ = StorageType::kInvalid;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `RemoveDirectory`

```

Status VirtualStore::RemoveDirectory(const std::string &path) {
    if (!std::filesystem::path(path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `RemoveObject`

```

Status VirtualStore::RemoveObject(const std::string &object_name) {
    if (VirtualStore::storage_type_ == StorageType::kLocal) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `RemoveTask`

```
        case StorageType::kMinio: {
            auto remove_task = std::make_shared<RemoveTask>(object_name);
            auto object_storage_processo...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Rename`

```

Status VirtualStore::Rename(const std::string &old_path, const std::string &new_path) {
    if (!std::filesystem::path(old_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ranges`

```
    try {
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_entry)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `raw`

```
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `raw_data`

```

    std::vector<char> raw_data(raw_file_size);
    input.read(raw_data.data(), raw_file_size);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `raw_file_size`

```
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `rc_`

```

Status VirtualStore::Merge(const std::string &dst_path, const std::string &src_path) {
    if (!std::filesystem::path(dst_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `read`

```
    char buffer[DEFAULT_READ_BUFFER_SIZE];
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
        dstFile.write(buffer, srcFile.gcount()...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `recursive_directory_iterator`

```

    for (const auto &entry : std::filesystem::recursive_directory_iterator(path)) {
        if (std::filesystem::is_regular_file(entry.status())) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `reinterpret_cast`

```
    size_t filename_size = input_file.size();
    ofstream.write(reinterpret_cast<char *>(&filename_size), sizeof(filename_size));

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `remove`

```
    }
    bool is_deleted = std::filesystem::remove(p, error_code);
    if (error_code.value() != 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `remove_all`

```
    fs::path p{path};
    std::filesystem::remove_all(p, error_code);
    if (error_code.value() != 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `remove_task`

```
        case StorageType::kMinio: {
            auto remove_task = std::make_shared<RemoveTask>(object_name);
            auto object_storage_processo...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `rename`

```

    if (rename(old_path.c_str(), new_path.c_str()) != 0) {
        UnrecoverableError(fmt::format("Can't rename file: {}, {}", old_path, strerror(err...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `reset`

```
    VirtualStore::storage_type_ = StorageType::kInvalid;
    s3_client_.reset();
    return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `resize_file`

```
    }
    std::filesystem::resize_file(file_name, new_length, error_code);
    if (error_code.value() != 0) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ret`

```
    if (storage_type == "local") {
        return StorageType::kLocal;
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `return`

```
    if (storage_type == "local") {
        return StorageType::kLocal;
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## S

### `S3Client`

```
std::string VirtualStore::bucket_ = "infinity";
std::unique_ptr<S3Client> VirtualStore::s3_client_ = nullptr;
std::atomic_uint64_t VirtualStore::total...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `S3ClientMinio`

```
            storage_type_ = StorageType::kMinio;
            s3_client_ = std::make_unique<S3ClientMinio>(URL, HTTPS, access_key, secret_key);
       ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Status`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `StorageType`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `StreamReader`

```

std::unique_ptr<StreamReader> VirtualStore::OpenStreamReader(const std::string &path) {
    auto res = std::make_unique<StreamReader>();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `String2StorageType`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Submit`

```
            auto object_storage_processor = infinity::InfinityContext::instance().storage()->object_storage_processor();
            object_storage_pr...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `s3_client_`

```
import :virtual_store;
import :s3_client_minio;
import :infinity_context;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `s3_client_minio`

```
import :virtual_store;
import :s3_client_minio;
import :infinity_context;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `second`

```
    if (it != mapped_files_.end()) {
        auto &mmap_info = it->second;
        data_ptr = mmap_info.data_ptr_;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `secret_key`

```
                                     const std::string &access_key,
                                     const std::string &secret_key,
              ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `seekg`

```

    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `service`

```
        case StorageType::kOSS: {
            return "aliyun object storage service";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `shared_ptr`

```

std::tuple<std::vector<std::shared_ptr<std::filesystem::directory_entry>>, Status> VirtualStore::ListDirectory(const std::string &path) {
    if (!st...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `size`

```

Status VirtualStore::Truncate(const std::string &file_name, size_t new_length) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `size_t`

```

Status VirtualStore::Truncate(const std::string &file_name, size_t new_length) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `sizeof`

```
    size_t filename_size = input_file.size();
    ofstream.write(reinterpret_cast<char *>(&filename_size), sizeof(filename_size));

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `source`

```
    if (!srcFile.is_open()) {
        UnrecoverableError(fmt::format("Failed to open source file {}", src_path));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `src`

```

Status VirtualStore::Merge(const std::string &dst_path, const std::string &src_path) {
    if (!std::filesystem::path(dst_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `src_object_name`

```
}
Status VirtualStore::CopyObject(const std::string &src_object_name, const std::string &dst_object_name) {
    if (VirtualStore::storage_type_ == Sto...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `src_path`

```

Status VirtualStore::Merge(const std::string &dst_path, const std::string &src_path) {
    if (!std::filesystem::path(dst_path).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `stat`

```
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `status`

```
    auto res = std::make_unique<StreamReader>();
    auto status = res->Init(path);
    if (!status.ok()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `std`

```
#include <sys/stat.h>
#include <unistd.h>

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `storage`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `storage_type`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `storage_type_`

```
Status VirtualStore::DeleteFileBG(const std::string &path) {
    switch (VirtualStore::storage_type_) {
        case StorageType::kMinio: {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `strerror`

```
    if (fd == -1) {
        return {nullptr, Status::IOError(fmt::format("File: {} open failed: {}", path, strerror(errno)))};
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `string`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `string_view`

```

Status VirtualStore::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    s3_client_->Lis...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `such`

```

// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `support`

```
        case FileAccessMode::kMmapRead: {
            UnrecoverableError("Unsupported now.");
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `switch`

```
std::string ToString(StorageType storage_type) {
    switch (storage_type) {
        case StorageType::kLocal: {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `sys`

```
#include <openssl/md5.h>
#include <sys/mman.h>
#include <sys/stat.h>
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `system`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## T

### `The`

```
    if (!Exists(p)) {
        LOG_WARN(fmt::format("The {} to be deleted does not exists ", file_name));
        return Status::OK();
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `ToString`

```

std::string ToString(StorageType storage_type) {
    switch (storage_type) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Truncate`

```

Status VirtualStore::Truncate(const std::string &file_name, size_t new_length) {
    if (!std::filesystem::path(file_name).is_absolute()) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `tellg`

```
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `temp`

```

// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `tencent`

```
        case StorageType::kCOS: {
            return "tencent cloud object storage";
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `tmpd`

```
    i32 f = open(file_path.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    close(f);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `total_request_count_`

```
std::unique_ptr<S3Client> VirtualStore::s3_client_ = nullptr;
std::atomic_uint64_t VirtualStore::total_request_count_ = 0;
std::atomic_uint64_t Virtua...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `trunc`

```
    if (!std::filesystem::exists(file_name)) {
        std::ofstream file(file_name, std::ios::out | std::ios::binary | std::ios::trunc);
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `truncate`

```
    if (error_code.value() != 0) {
        UnrecoverableError(fmt::format("Failed to truncate {} to size {}", file_name, strerror(errno)));
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `try`

```
    }
    try {
        std::ranges::for_each(std::filesystem::directory_iterator{path}, [&](const auto &dir_entry) { std::filesystem::remove_all(dir_...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `type`

```

StorageType String2StorageType(const std::string &storage_type) {
    if (storage_type == "local") {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## U

### `URL`

```
Status VirtualStore::InitRemoteStore(StorageType storage_type,
                                     const std::string &URL,
                          ...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `UnInitRemoteStore`

```

Status VirtualStore::UnInitRemoteStore() {
    VirtualStore::storage_type_ = StorageType::kInvalid;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Unable`

```
    if (!input.is_open()) {
        return Status::IOError(fmt::format("Unable to open input file: {}", input_file));
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Unknown`

```
        default: {
            return Status::InvalidStorageType("Unknown", "Unknown");
        }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case FileAccessMode::kMmapRead: {
            UnrecoverableError("Unsupported now.");
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Unsupported`

```
        case FileAccessMode::kMmapRead: {
            UnrecoverableError("Unsupported now.");
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `UploadObject`

```

Status VirtualStore::UploadObject(const std::string &file_path, const std::string &object_name) {
    if (VirtualStore::storage_type_ == StorageType:...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `UploadTask`

```
        case StorageType::kMinio: {
            auto upload_task = std::make_shared<UploadTask>(file_path, object_name);
            auto object_stora...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `u64`

```
    }
    u64 totalSize = 0;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `unique_ptr`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `unistd`

```
#include <sys/stat.h>
#include <unistd.h>

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `unordered_map`

```
std::mutex VirtualStore::mtx_;
std::unordered_map<std::string, MmapInfo> VirtualStore::mapped_files_;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `update_existing`

```
    try {
        std::filesystem::copy(src_path, dst_path, fs::copy_options::update_existing);
    } catch (const std::filesystem::filesystem_error &...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `upload_task`

```
        case StorageType::kMinio: {
            auto upload_task = std::make_shared<UploadTask>(file_path, object_name);
            auto object_stora...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `utility`

```
import :infinity_context;
import :utility;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `VirtualStore`

```

std::tuple<std::unique_ptr<LocalFileHandle>, Status> VirtualStore::Open(const std::string &path, FileAccessMode access_mode) {
    i32 fd = -1;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `value`

```
    bool is_exists = std::filesystem::exists(p, error_code);
    if (error_code.value() == 0) {
        return is_exists;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `vector`

```

std::tuple<std::vector<std::shared_ptr<std::filesystem::directory_entry>>, Status> VirtualStore::ListDirectory(const std::string &path) {
    if (!st...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `virtual_store`

```

module infinity_core:virtual_store.impl;

```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `void`

```

void VirtualStore::RecursiveCleanupAllEmptyDir(const std::string &path) {
    if (!VirtualStore::Exists(path) || !std::filesystem::is_directory(path)...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## W

### `WAL`

```

// For local disk filesystem, such as temp file, disk cache and WAL
bool VirtualStore::Exists(const std::string &path) {
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Wait`

```
            object_storage_processor->Submit(drop_task);
            drop_task->Wait();
            break;
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `Write`

```
        }
        case FileAccessMode::kWrite: {
            fd = open(path.c_str(), O_RDWR | O_CREAT, 0666);
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `what`

```
    } catch (const std::filesystem::filesystem_error &e) {
        UnrecoverableError(fmt::format("CleanupDirectory cleanup {} exception: {}", path, e...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `while`

```
    char buffer[DEFAULT_READ_BUFFER_SIZE];
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
        dstFile.write(buffer, srcFile.gcount()...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `write`

```
    while (srcFile.read(buffer, DEFAULT_READ_BUFFER_SIZE)) {
        dstFile.write(buffer, srcFile.gcount());
    }
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
