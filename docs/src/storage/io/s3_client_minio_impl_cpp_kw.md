# Keywords Index: s3_client_minio_impl.cpp

**Source:** `src/storage/io/s3_client_minio_impl.cpp`
**Total Keywords:** 117

---


## A

### `args`

```
    // Create download object arguments.
    minio::s3::DownloadObjectArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `arguments`

```
Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create dow...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `auto`

```
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp = client_->DownloadObject(arg...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## B

### `BucketExists`

```

Status S3ClientMinio::BucketExists(const std::string &bucket_name) {
    // Create bucket exists arguments.
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `BucketExistsArgs`

```
    // Create bucket exists arguments.
    minio::s3::BucketExistsArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `base_url`

```
Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
    return Status::OK();
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `bucket`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `bucket_name`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## C

### `Call`

```

    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Client`

```

Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `CopyObject`

```

Status S3ClientMinio::CopyObject(const std::string &src_bucket_name,
                                 const std::string &src_object_name,
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `CopyObjectArgs`

```
    // Create copy object arguments.
    minio::s3::CopyObjectArgs args;
    args.bucket = dst_bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `CopySource`

```

    minio::s3::CopySource source;
    source.bucket = src_bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Create`

```
Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create dow...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `case`

```
        switch (resp.status_code) {
            case 403: {
                return Status::MinioInvalidAccessKey(resp.Error().String());
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `check`

```
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO connection", res...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `client_`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `code`

```
        auto err_msg =
            fmt::format("Unable to upload object: {}/{}, code: {}, reason: {}", bucket_name, object_name, resp.code, resp.Error...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `connection`

```
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO connection", res...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `const`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `copied`

```
    if (auto resp = client_->CopyObject(args)) {
        LOG_TRACE(fmt::format("{} is copied to {} successfully", src_object_name, dst_object_name));
...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `copy`

```
                                 const std::string &dst_object_name) {
    // Create copy object arguments.
    minio::s3::CopyObjectArgs args;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `create`

```
    if (auto resp = client_->MakeBucket(args)) {
        LOG_TRACE(fmt::format("{} is created successfully", bucket_name));
    } else {
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `created`

```
    if (auto resp = client_->MakeBucket(args)) {
        LOG_TRACE(fmt::format("{} is created successfully", bucket_name));
    } else {
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## D

### `DownloadObject`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `DownloadObjectArgs`

```
    // Create download object arguments.
    minio::s3::DownloadObjectArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Downloading`

```
    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO co...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `download`

```
Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create dow...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `downloaded`

```
    if (auto resp = client_->DownloadObject(args)) {
        LOG_INFO(fmt::format("{}/{} downloaded to {} successfully", bucket_name, object_name, fil...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `dst_bucket_name`

```
                                 const std::string &src_object_name,
                                 const std::string &dst_bucket_name,
            ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `dst_object_name`

```
                                 const std::string &dst_bucket_name,
                                 const std::string &dst_object_name) {
    // Cre...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## E

### `Error`

```
    } else {
        auto err_msg = fmt::format("Unable to download object: {}/{}, reason: {}", bucket_name, object_name, resp.Error().String());
    ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `else`

```
        LOG_INFO(fmt::format("{}/{} downloaded to {} successfully", bucket_name, object_name, file_path));
    } else {
        auto err_msg = fmt::fo...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `emplace_back`

```
            auto &item = *resp;
            object_names.emplace_back(item.name);
        }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `err_msg`

```
    } else {
        auto err_msg = fmt::format("Unable to download object: {}/{}, reason: {}", bucket_name, object_name, resp.Error().String());
    ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `exist`

```
Status S3ClientMinio::BucketExists(const std::string &bucket_name) {
    // Create bucket exists arguments.
    minio::s3::BucketExistsArgs args;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `existence`

```
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO connection", res...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `exists`

```
Status S3ClientMinio::BucketExists(const std::string &bucket_name) {
    // Create bucket exists arguments.
    minio::s3::BucketExistsArgs args;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## F

### `file_path`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `filename`

```
    args.object = object_name;
    args.filename = file_path;
    args.overwrite = true;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `files`

```
    } else {
        LOG_WARN("No files in remote storage start with the prefix.");
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `fmt`

```
    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `for`

```
    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `format`

```
    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `from`

```
    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## I

### `Init`

```

Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `impl`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `import`

```

import :s3_client_minio;
import :infinity_exception;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `infinity_exception`

```
import :s3_client_minio;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `item`

```
        for (; resp; ++resp) {
            auto &item = *resp;
            object_names.emplace_back(item.name);
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## L

### `LOG_CRITICAL`

```
        auto err_msg = fmt::format("Unable to download object: {}/{}, reason: {}", bucket_name, object_name, resp.Error().String());
        LOG_CRITI...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `LOG_INFO`

```
    // Call download object.
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (auto resp = client_->CopyObject(args)) {
        LOG_TRACE(fmt::format("{} is copied to {} successfully", src_object_name, dst_object_name));
...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `LOG_WARN`

```
    } else {
        LOG_WARN("No files in remote storage start with the prefix.");
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `ListObjects`

```

Status S3ClientMinio::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    minio::s3::Lis...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `ListObjectsArgs`

```
Status S3ClientMinio::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    minio::s3::List...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## M

### `MINIO`

```
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO connection", res...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `MakeBucket`

```

Status S3ClientMinio::MakeBucket(const std::string &bucket_name) {
    // Create make bucket arguments.
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `MakeBucketArgs`

```
    // Create make bucket arguments.
    minio::s3::MakeBucketArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `MinioBucketNotExists`

```
        } else {
            return Status::MinioBucketNotExists(bucket_name);
        }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `MinioInvalidAccessKey`

```
            case 403: {
                return Status::MinioInvalidAccessKey(resp.Error().String());
            }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `make`

```
Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
    return Status::OK();
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `make_unique`

```
Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
    return Status::OK();
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `minio`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `module`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## O

### `object`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `object_name`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `object_names`

```

Status S3ClientMinio::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    minio::s3::Lis...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `overwrite`

```
    args.filename = file_path;
    args.overwrite = true;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## P

### `Please`

```
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO connection", res...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `prefix`

```

Status S3ClientMinio::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    minio::s3::Lis...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `provider`

```
Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
    return Status::OK();
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## R

### `RemoveObject`

```

Status S3ClientMinio::RemoveObject(const std::string &bucket_name, const std::string &object_name) {
    // Create remove object arguments.
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `RemoveObjectArgs`

```
    // Create remove object arguments.
    minio::s3::RemoveObjectArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Removing`

```
    // Call remove object.
    LOG_INFO(fmt::format("Removing object {} from {}", object_name, bucket_name));
    if (auto resp = client_->RemoveObjec...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `reason`

```
    } else {
        auto err_msg = fmt::format("Unable to download object: {}/{}, reason: {}", bucket_name, object_name, resp.Error().String());
    ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `recursive`

```
    args.prefix = prefix;
    args.recursive = true;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `remote`

```
    } else {
        LOG_WARN("No files in remote storage start with the prefix.");
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `remove`

```
Status S3ClientMinio::RemoveObject(const std::string &bucket_name, const std::string &object_name) {
    // Create remove object arguments.
    minio:...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `removed`

```
    if (auto resp = client_->RemoveObject(args)) {
        LOG_INFO(fmt::format("{} is removed from {} successfully", object_name, bucket_name));
    ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `reset`

```
Status S3ClientMinio::UnInit() {
    client_.reset();
    return Status::OK();
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `resp`

```
    LOG_INFO(fmt::format("Downloading object {} from {} to {}", object_name, bucket_name, file_path));
    if (auto resp = client_->DownloadObject(arg...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `return`

```
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
    return Status::OK();
}
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## S

### `S3ClientMinio`

```

Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Status`

```

Status S3ClientMinio::Init() {
    client_ = std::make_unique<minio::s3::Client>(base_url, &provider);
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `String`

```
    } else {
        auto err_msg = fmt::format("Unable to download object: {}/{}, reason: {}", bucket_name, object_name, resp.Error().String());
    ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `s3_client_minio`

```
module infinity_core:s3_client_minio.impl;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `source`

```

    minio::s3::CopySource source;
    source.bucket = src_bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `src_bucket_name`

```

Status S3ClientMinio::CopyObject(const std::string &src_bucket_name,
                                 const std::string &src_object_name,
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `src_object_name`

```
Status S3ClientMinio::CopyObject(const std::string &src_bucket_name,
                                 const std::string &src_object_name,
            ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `start`

```
    } else {
        LOG_WARN("No files in remote storage start with the prefix.");
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `status_code`

```
    } else {
        switch (resp.status_code) {
            case 403: {
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `storage`

```
    } else {
        LOG_WARN("No files in remote storage start with the prefix.");
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `string`

```

Status S3ClientMinio::DownloadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create do...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `string_view`

```

Status S3ClientMinio::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    minio::s3::Lis...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `successfully`

```
    if (auto resp = client_->DownloadObject(args)) {
        LOG_INFO(fmt::format("{}/{} downloaded to {} successfully", bucket_name, object_name, fil...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `switch`

```
    } else {
        switch (resp.status_code) {
            case 403: {
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## T

### `the`

```
            default: {
                auto err_msg = fmt::format("Unable to do bucket existence check: {}, Please check if the MINIO connection", res...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `true`

```
    args.filename = file_path;
    args.overwrite = true;

```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## U

### `UnInit`

```
}
Status S3ClientMinio::UnInit() {
    client_.reset();
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Unable`

```
    } else {
        auto err_msg = fmt::format("Unable to download object: {}/{}, reason: {}", bucket_name, object_name, resp.Error().String());
    ...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `UnrecoverableError`

```
        LOG_CRITICAL(err_msg);
        UnrecoverableError(err_msg);
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `UploadObject`

```

Status S3ClientMinio::UploadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create uplo...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `UploadObjectArgs`

```
    // Create upload object arguments.
    minio::s3::UploadObjectArgs args;
    args.bucket = bucket_name;
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `Uploading`

```
    // Call upload object.
    LOG_INFO(fmt::format("Uploading object {} to {} from {}", object_name, bucket_name, file_path));
    if (auto resp = cl...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `upload`

```
Status S3ClientMinio::UploadObject(const std::string &bucket_name, const std::string &object_name, const std::string &file_path) {
    // Create uploa...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)

### `uploaded`

```
    if (auto resp = client_->UploadObject(args)) {
        LOG_INFO(fmt::format("{} uploaded to {}/{} successfully", file_path, bucket_name, object_na...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## V

### `vector`

```

Status S3ClientMinio::ListObjects(std::string_view bucket_name, std::string_view prefix, std::vector<std::string> &object_names) {
    minio::s3::Lis...
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


## W

### `with`

```
    } else {
        LOG_WARN("No files in remote storage start with the prefix.");
    }
```

[↑ Back to docs](s3_client_minio_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
