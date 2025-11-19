# Keywords Index: args.h

**Source:** `third_party/minio-cpp/include/miniocpp/args.h`
**Total Keywords:** 323

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `AWS4`

```
  static constexpr const char* starts_with_ = "starts-with";
  static constexpr const char* algorithm_ = "AWS4-HMAC-SHA256";

```

[↑ Back to docs](args_h_docs.md)

### `AbortMultipartUploadArgs`

```

struct AbortMultipartUploadArgs : public ObjectArgs {
  std::string upload_id;
```

[↑ Back to docs](args_h_docs.md)

### `AddContentLengthRangeCondition`

```
  error::Error RemoveStartsWithCondition(std::string element);
  error::Error AddContentLengthRangeCondition(size_t lower_limit,
                     ...
```

[↑ Back to docs](args_h_docs.md)

### `AddEqualsCondition`

```

  error::Error AddEqualsCondition(std::string element, std::string value);
  error::Error RemoveEqualsCondition(std::string element);
```

[↑ Back to docs](args_h_docs.md)

### `AddStartsWithCondition`

```
  error::Error RemoveEqualsCondition(std::string element);
  error::Error AddStartsWithCondition(std::string element, std::string value);
  error::Err...
```

[↑ Back to docs](args_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_h_docs.md)

### `access_key`

```
  error::Error FormData(std::map<std::string, std::string>& data,
                        std::string access_key, std::string secret_key,
            ...
```

[↑ Back to docs](args_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `algorithm_`

```
  static constexpr const char* starts_with_ = "starts-with";
  static constexpr const char* algorithm_ = "AWS4-HMAC-SHA256";

```

[↑ Back to docs](args_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `args`

```

  explicit ListObjectsV1Args(ListObjectsArgs args);
  ListObjectsV1Args& operator=(ListObjectsArgs args);
```

[↑ Back to docs](args_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](args_h_docs.md)

### `BaseArgs`

```

struct BaseArgs {
  utils::Multimap extra_headers;
```

[↑ Back to docs](args_h_docs.md)

### `Boolean`

```
struct SetBucketVersioningArgs : public BucketArgs {
  Boolean status;
  Boolean mfa_delete;
```

[↑ Back to docs](args_h_docs.md)

### `BucketArgs`

```

struct BucketArgs : public BaseArgs {
  std::string bucket;
```

[↑ Back to docs](args_h_docs.md)

### `BucketExistsArgs`

```

using BucketExistsArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `BuildHeaders`

```

  error::Error BuildHeaders(size_t object_size, const std::string& etag);
  size_t ObjectSize() const;
```

[↑ Back to docs](args_h_docs.md)

### `bool`

```
  Retention* retention = nullptr;
  bool legal_hold = false;

```

[↑ Back to docs](args_h_docs.md)

### `bucket`

```
struct BucketArgs : public BaseArgs {
  std::string bucket;
  std::string region;
```

[↑ Back to docs](args_h_docs.md)

### `bypass_governance_mode`

```
struct RemoveObjectsApiArgs : public BucketArgs {
  bool bypass_governance_mode = false;
  bool quiet = true;
```

[↑ Back to docs](args_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `CompleteMultipartUploadArgs`

```

struct CompleteMultipartUploadArgs : public ObjectArgs {
  std::string upload_id;
```

[↑ Back to docs](args_h_docs.md)

### `ComposeObjectArgs`

```

struct ComposeObjectArgs : public ObjectWriteArgs {
  std::list<ComposeSource> sources;
```

[↑ Back to docs](args_h_docs.md)

### `ComposeSource`

```

struct ComposeSource : public ObjectConditionalReadArgs {
  ComposeSource() = default;
```

[↑ Back to docs](args_h_docs.md)

### `CopyHeaders`

```
  utils::Multimap Headers() const;
  utils::Multimap CopyHeaders() const;
};  // struct ObjectConditionalReadArgs
```

[↑ Back to docs](args_h_docs.md)

### `CopyObjectArgs`

```

struct CopyObjectArgs : public ObjectWriteArgs {
  CopySource source;
```

[↑ Back to docs](args_h_docs.md)

### `CopySource`

```

using CopySource = ObjectConditionalReadArgs;

```

[↑ Back to docs](args_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](args_h_docs.md)

### `CreateMultipartUploadArgs`

```

struct CreateMultipartUploadArgs : public ObjectArgs {
  utils::Multimap headers;
```

[↑ Back to docs](args_h_docs.md)

### `char`

```
 private:
  static constexpr const char* eq_ = "eq";
  static constexpr const char* starts_with_ = "starts-with";
```

[↑ Back to docs](args_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `conditions_`

```
  utils::UtcTime expiration_;
  std::map<std::string, std::map<std::string, std::string>> conditions_;
  Integer lower_limit_;
```

[↑ Back to docs](args_h_docs.md)

### `config`

```
struct SetBucketNotificationArgs : public BucketArgs {
  NotificationConfig& config;

```

[↑ Back to docs](args_h_docs.md)

### `configvalue`

```

  explicit SetBucketNotificationArgs(NotificationConfig& configvalue)
      : config(configvalue) {}
```

[↑ Back to docs](args_h_docs.md)

### `const`

```

  error::Error Validate() const;
};  // struct BucketArgs
```

[↑ Back to docs](args_h_docs.md)

### `constexpr`

```

inline constexpr unsigned int kDefaultExpirySeconds =
    (60 * 60 * 24 * 7);  // 7 days
```

[↑ Back to docs](args_h_docs.md)

### `content_type`

```
  long part_count = 0;
  std::string content_type;

```

[↑ Back to docs](args_h_docs.md)

### `continuation_token`

```
  std::string prefix;
  std::string continuation_token;      // only for ListObjectsV2.
  bool fetch_owner = false;            // only for ListObjects...
```

[↑ Back to docs](args_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](args_h_docs.md)


## D

### `DataFunction`

```
struct GetObjectArgs : public ObjectConditionalReadArgs {
  http::DataFunction datafunc;
  void* userdata = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `DeleteBucketEncryptionArgs`

```

using DeleteBucketEncryptionArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteBucketLifecycleArgs`

```

using DeleteBucketLifecycleArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteBucketNotificationArgs`

```

using DeleteBucketNotificationArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteBucketPolicyArgs`

```

using DeleteBucketPolicyArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteBucketReplicationArgs`

```

using DeleteBucketReplicationArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteBucketTagsArgs`

```

using DeleteBucketTagsArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteObject`

```
  bool quiet = true;
  std::list<DeleteObject> objects;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteObjectFunction`

```

using DeleteObjectFunction = std::function<bool(DeleteObject&)>;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteObjectLockConfigArgs`

```

using DeleteObjectLockConfigArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DeleteObjectTagsArgs`

```

using DeleteObjectTagsArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `Directive`

```
  CopySource source;
  Directive* metadata_directive = nullptr;
  Directive* tagging_directive = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `DisableObjectLegalHoldArgs`

```

using DisableObjectLegalHoldArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `DownloadObjectArgs`

```

struct DownloadObjectArgs : public ObjectReadArgs {
  std::string filename;
```

[↑ Back to docs](args_h_docs.md)

### `data`

```
  utils::Multimap headers;
  utils::Multimap user_metadata;
  Sse* sse = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `datafunc`

```
struct GetObjectArgs : public ObjectConditionalReadArgs {
  http::DataFunction datafunc;
  void* userdata = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `date`

```

  error::Error Validate() const;
};  // struct BucketArgs
```

[↑ Back to docs](args_h_docs.md)

### `days`

```
inline constexpr unsigned int kDefaultExpirySeconds =
    (60 * 60 * 24 * 7);  // 7 days

```

[↑ Back to docs](args_h_docs.md)

### `default`

```

  BaseArgs() = default;
  ~BaseArgs() = default;
```

[↑ Back to docs](args_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_ARGS_H_INCLUDED
#define MINIO_CPP_ARGS_H_INCLUDED

```

[↑ Back to docs](args_h_docs.md)

### `delimiter`

```
struct ListObjectsArgs : public BucketArgs {
  std::string delimiter;
  bool use_url_encoding_type = true;
```

[↑ Back to docs](args_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](args_h_docs.md)


## E

### `EnableObjectLegalHoldArgs`

```

using EnableObjectLegalHoldArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `Error`

```

  error::Error Validate() const;
};  // struct BucketArgs
```

[↑ Back to docs](args_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `element`

```

  error::Error AddEqualsCondition(std::string element, std::string value);
  error::Error RemoveEqualsCondition(std::string element);
```

[↑ Back to docs](args_h_docs.md)

### `empty`

```

  explicit operator bool() const { return !bucket.empty() && expiration_; }

```

[↑ Back to docs](args_h_docs.md)

### `encoding_type`

```
  std::string delimiter;
  bool use_url_encoding_type = true;
  std::string marker;       // only for ListObjectsV1.
```

[↑ Back to docs](args_h_docs.md)

### `endif`

```

#endif  // _MINIO_CPP_ARGS_H_INCLUDED

```

[↑ Back to docs](args_h_docs.md)

### `eq_`

```
 private:
  static constexpr const char* eq_ = "eq";
  static constexpr const char* starts_with_ = "starts-with";
```

[↑ Back to docs](args_h_docs.md)

### `error`

```

#include "error.h"
#include "http.h"
```

[↑ Back to docs](args_h_docs.md)

### `etag`

```
  size_t* length = nullptr;
  std::string match_etag;
  std::string not_match_etag;
```

[↑ Back to docs](args_h_docs.md)

### `events`

```
  std::string suffix;
  std::list<std::string> events;
  NotificationRecordsFunction func = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `expiration`

```

  PostPolicy(std::string bucket, utils::UtcTime expiration)
      : bucket(std::move(bucket)), expiration_(std::move(expiration)) {}
```

[↑ Back to docs](args_h_docs.md)

### `expiration_`

```
  PostPolicy(std::string bucket, utils::UtcTime expiration)
      : bucket(std::move(bucket)), expiration_(std::move(expiration)) {}

```

[↑ Back to docs](args_h_docs.md)

### `expiry_seconds`

```
  http::Method method;
  unsigned int expiry_seconds = kDefaultExpirySeconds;
  utils::UtcTime request_time;
```

[↑ Back to docs](args_h_docs.md)

### `explicit`

```

  explicit ListObjectsV1Args(ListObjectsArgs args);
  ListObjectsV1Args& operator=(ListObjectsArgs args);
```

[↑ Back to docs](args_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `extension`

```
  std::string version_id_marker;       // only for GetObjectVersions.
  bool include_user_metadata = false;  // MinIO extension for ListObjectsV2.
  b...
```

[↑ Back to docs](args_h_docs.md)

### `extra_headers`

```
struct BaseArgs {
  utils::Multimap extra_headers;
  utils::Multimap extra_query_params;
```

[↑ Back to docs](args_h_docs.md)

### `extra_query_params`

```
  utils::Multimap extra_headers;
  utils::Multimap extra_query_params;

```

[↑ Back to docs](args_h_docs.md)


## F

### `FormData`

```

  error::Error FormData(std::map<std::string, std::string>& data,
                        std::string access_key, std::string secret_key,
```

[↑ Back to docs](args_h_docs.md)

### `false`

```
  Retention* retention = nullptr;
  bool legal_hold = false;

```

[↑ Back to docs](args_h_docs.md)

### `fetch_owner`

```
  std::string continuation_token;      // only for ListObjectsV2.
  bool fetch_owner = false;            // only for ListObjectsV2.
  std::string vers...
```

[↑ Back to docs](args_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `filename`

```
struct DownloadObjectArgs : public ObjectReadArgs {
  std::string filename;
  bool overwrite;
```

[↑ Back to docs](args_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `func`

```

#include <functional>
#include <list>
```

[↑ Back to docs](args_h_docs.md)

### `function`

```

#include <functional>
#include <list>
```

[↑ Back to docs](args_h_docs.md)

### `functional`

```

#include <functional>
#include <list>
```

[↑ Back to docs](args_h_docs.md)


## G

### `GetBucketEncryptionArgs`

```

using GetBucketEncryptionArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetBucketLifecycleArgs`

```

using GetBucketLifecycleArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetBucketNotificationArgs`

```

using GetBucketNotificationArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetBucketPolicyArgs`

```

using GetBucketPolicyArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetBucketReplicationArgs`

```

using GetBucketReplicationArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetBucketTagsArgs`

```

using GetBucketTagsArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetBucketVersioningArgs`

```

using GetBucketVersioningArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetObjectArgs`

```

struct GetObjectArgs : public ObjectConditionalReadArgs {
  http::DataFunction datafunc;
```

[↑ Back to docs](args_h_docs.md)

### `GetObjectLockConfigArgs`

```

using GetObjectLockConfigArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetObjectRetentionArgs`

```

using GetObjectRetentionArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetObjectTagsArgs`

```

using GetObjectTagsArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `GetObjectVersions`

```
  std::string start_after;  // only for ListObjectsV2.
  std::string key_marker;   // only for GetObjectVersions.
  unsigned int max_keys = 1000;
```

[↑ Back to docs](args_h_docs.md)

### `GetPresignedObjectUrlArgs`

```

struct GetPresignedObjectUrlArgs : public ObjectVersionArgs {
  http::Method method;
```

[↑ Back to docs](args_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_h_docs.md)


## H

### `HMAC`

```
  static constexpr const char* starts_with_ = "starts-with";
  static constexpr const char* algorithm_ = "AWS4-HMAC-SHA256";

```

[↑ Back to docs](args_h_docs.md)

### `Headers`

```

  utils::Multimap Headers() const;
};  // struct ObjectWriteArgs
```

[↑ Back to docs](args_h_docs.md)

### `headers`

```
struct BaseArgs {
  utils::Multimap extra_headers;
  utils::Multimap extra_query_params;
```

[↑ Back to docs](args_h_docs.md)

### `headers_`

```
  long object_size_ = -1;
  utils::Multimap headers_;
};  // struct ComposeSource
```

[↑ Back to docs](args_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](args_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](args_h_docs.md)

### `Integer`

```
  std::map<std::string, std::map<std::string, std::string>> conditions_;
  Integer lower_limit_;
  Integer upper_limit_;
```

[↑ Back to docs](args_h_docs.md)

### `IsObjectLegalHoldEnabledArgs`

```

using IsObjectLegalHoldEnabledArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_ARGS_H_INCLUDED
#define MINIO_CPP_ARGS_H_INCLUDED
```

[↑ Back to docs](args_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `include`

```

#include <functional>
#include <list>
```

[↑ Back to docs](args_h_docs.md)

### `include_user_metadata`

```
  std::string version_id_marker;       // only for GetObjectVersions.
  bool include_user_metadata = false;  // MinIO extension for ListObjectsV2.
  b...
```

[↑ Back to docs](args_h_docs.md)

### `include_versions`

```
  bool use_api_v1 = false;
  bool include_versions = false;

```

[↑ Back to docs](args_h_docs.md)

### `inline`

```

inline constexpr unsigned int kDefaultExpirySeconds =
    (60 * 60 * 24 * 7);  // 7 days
```

[↑ Back to docs](args_h_docs.md)

### `int`

```
  std::string upload_id;
  unsigned int part_number;
  std::string_view data;
```

[↑ Back to docs](args_h_docs.md)

### `istream`

```
struct PutObjectArgs : public PutObjectBaseArgs {
  std::istream& stream;
  http::ProgressFunction progressfunc = nullptr;
```

[↑ Back to docs](args_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `key_marker`

```
  std::string start_after;  // only for ListObjectsV2.
  std::string key_marker;   // only for GetObjectVersions.
  unsigned int max_keys = 1000;
```

[↑ Back to docs](args_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_h_docs.md)

### `LifecycleConfig`

```
struct SetBucketLifecycleArgs : public BucketArgs {
  LifecycleConfig& config;

```

[↑ Back to docs](args_h_docs.md)

### `ListBucketsArgs`

```

using ListBucketsArgs = BaseArgs;

```

[↑ Back to docs](args_h_docs.md)

### `ListObjectVersionsArgs`

```

struct ListObjectVersionsArgs : public ListObjectsCommonArgs {
  std::string key_marker;
```

[↑ Back to docs](args_h_docs.md)

### `ListObjectsArgs`

```

struct ListObjectsArgs : public BucketArgs {
  std::string delimiter;
```

[↑ Back to docs](args_h_docs.md)

### `ListObjectsCommonArgs`

```

struct ListObjectsCommonArgs : public BucketArgs {
  std::string delimiter;
```

[↑ Back to docs](args_h_docs.md)

### `ListObjectsV1`

```
  bool use_url_encoding_type = true;
  std::string marker;       // only for ListObjectsV1.
  std::string start_after;  // only for ListObjectsV2.
```

[↑ Back to docs](args_h_docs.md)

### `ListObjectsV1Args`

```

struct ListObjectsV1Args : public ListObjectsCommonArgs {
  std::string marker;
```

[↑ Back to docs](args_h_docs.md)

### `ListObjectsV2`

```
  std::string marker;       // only for ListObjectsV1.
  std::string start_after;  // only for ListObjectsV2.
  std::string key_marker;   // only for ...
```

[↑ Back to docs](args_h_docs.md)

### `ListObjectsV2Args`

```

struct ListObjectsV2Args : public ListObjectsCommonArgs {
  std::string start_after;
```

[↑ Back to docs](args_h_docs.md)

### `ListenBucketNotificationArgs`

```

struct ListenBucketNotificationArgs : public BucketArgs {
  std::string prefix;
```

[↑ Back to docs](args_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `legal_hold`

```
  Retention* retention = nullptr;
  bool legal_hold = false;

```

[↑ Back to docs](args_h_docs.md)

### `length`

```
  size_t* offset = nullptr;
  size_t* length = nullptr;
  std::string match_etag;
```

[↑ Back to docs](args_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](args_h_docs.md)

### `list`

```
#include <functional>
#include <list>
#include <map>
```

[↑ Back to docs](args_h_docs.md)

### `long`

```
struct PutObjectBaseArgs : public ObjectWriteArgs {
  long object_size = -1;
  size_t part_size = 0;
```

[↑ Back to docs](args_h_docs.md)

### `lower_limit`

```
  error::Error RemoveStartsWithCondition(std::string element);
  error::Error AddContentLengthRangeCondition(size_t lower_limit,
                     ...
```

[↑ Back to docs](args_h_docs.md)

### `lower_limit_`

```
  std::map<std::string, std::map<std::string, std::string>> conditions_;
  Integer lower_limit_;
  Integer upper_limit_;
```

[↑ Back to docs](args_h_docs.md)


## M

### `MINIO_CPP_ARGS_H_INCLUDED`

```

#ifndef MINIO_CPP_ARGS_H_INCLUDED
#define MINIO_CPP_ARGS_H_INCLUDED
```

[↑ Back to docs](args_h_docs.md)

### `MakeBucketArgs`

```

struct MakeBucketArgs : public BucketArgs {
  bool object_lock = false;
```

[↑ Back to docs](args_h_docs.md)

### `Method`

```
struct GetPresignedObjectUrlArgs : public ObjectVersionArgs {
  http::Method method;
  unsigned int expiry_seconds = kDefaultExpirySeconds;
```

[↑ Back to docs](args_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `Multimap`

```
struct BaseArgs {
  utils::Multimap extra_headers;
  utils::Multimap extra_query_params;
```

[↑ Back to docs](args_h_docs.md)

### `map`

```
#include <list>
#include <map>
#include <string>
```

[↑ Back to docs](args_h_docs.md)

### `marker`

```
  bool use_url_encoding_type = true;
  std::string marker;       // only for ListObjectsV1.
  std::string start_after;  // only for ListObjectsV2.
```

[↑ Back to docs](args_h_docs.md)

### `match_etag`

```
  size_t* length = nullptr;
  std::string match_etag;
  std::string not_match_etag;
```

[↑ Back to docs](args_h_docs.md)

### `max_keys`

```
  std::string key_marker;   // only for GetObjectVersions.
  unsigned int max_keys = 1000;
  std::string prefix;
```

[↑ Back to docs](args_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `metadata_directive`

```
  CopySource source;
  Directive* metadata_directive = nullptr;
  Directive* tagging_directive = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `method`

```
struct GetPresignedObjectUrlArgs : public ObjectVersionArgs {
  http::Method method;
  unsigned int expiry_seconds = kDefaultExpirySeconds;
```

[↑ Back to docs](args_h_docs.md)

### `mfa_delete`

```
  Boolean status;
  Boolean mfa_delete;

```

[↑ Back to docs](args_h_docs.md)

### `minio`

```

namespace minio::s3 {

```

[↑ Back to docs](args_h_docs.md)

### `modified_since`

```
  std::string not_match_etag;
  utils::UtcTime modified_since;
  utils::UtcTime unmodified_since;
```

[↑ Back to docs](args_h_docs.md)

### `move`

```

using RemoveBucketArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)


## N

### `NotificationConfig`

```
struct SetBucketNotificationArgs : public BucketArgs {
  NotificationConfig& config;

```

[↑ Back to docs](args_h_docs.md)

### `NotificationRecordsFunction`

```
  std::list<std::string> events;
  NotificationRecordsFunction func = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](args_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `not_match_etag`

```
  std::string match_etag;
  std::string not_match_etag;
  utils::UtcTime modified_since;
```

[↑ Back to docs](args_h_docs.md)

### `nullptr`

```
  utils::Multimap user_metadata;
  Sse* sse = nullptr;
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](args_h_docs.md)


## O

### `ObjectArgs`

```

struct ObjectArgs : public BucketArgs {
  std::string object;
```

[↑ Back to docs](args_h_docs.md)

### `ObjectConditionalReadArgs`

```

struct ObjectConditionalReadArgs : public ObjectReadArgs {
  size_t* offset = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `ObjectLockConfig`

```

using DeleteObjectLockConfigArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `ObjectReadArgs`

```

struct ObjectReadArgs : public ObjectVersionArgs {
  SseCustomerKey* ssec = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `ObjectSize`

```
  error::Error BuildHeaders(size_t object_size, const std::string& etag);
  size_t ObjectSize() const;
  utils::Multimap Headers() const;
```

[↑ Back to docs](args_h_docs.md)

### `ObjectVersionArgs`

```

struct ObjectVersionArgs : public ObjectArgs {
  std::string version_id;
```

[↑ Back to docs](args_h_docs.md)

### `ObjectWriteArgs`

```

struct ObjectWriteArgs : public ObjectArgs {
  utils::Multimap headers;
```

[↑ Back to docs](args_h_docs.md)

### `object`

```
struct ObjectArgs : public BucketArgs {
  std::string object;

```

[↑ Back to docs](args_h_docs.md)

### `object_lock`

```
struct MakeBucketArgs : public BucketArgs {
  bool object_lock = false;

```

[↑ Back to docs](args_h_docs.md)

### `object_size`

```
struct PutObjectBaseArgs : public ObjectWriteArgs {
  long object_size = -1;
  size_t part_size = 0;
```

[↑ Back to docs](args_h_docs.md)

### `object_size_`

```
 private:
  long object_size_ = -1;
  utils::Multimap headers_;
```

[↑ Back to docs](args_h_docs.md)

### `objects`

```
  bool quiet = true;
  std::list<DeleteObject> objects;

```

[↑ Back to docs](args_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](args_h_docs.md)

### `offset`

```
struct ObjectConditionalReadArgs : public ObjectReadArgs {
  size_t* offset = nullptr;
  size_t* length = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `only`

```
  bool use_url_encoding_type = true;
  std::string marker;       // only for ListObjectsV1.
  std::string start_after;  // only for ListObjectsV2.
```

[↑ Back to docs](args_h_docs.md)

### `operator`

```
  ListObjectsArgs(const ListObjectsArgs&) = default;
  ListObjectsArgs& operator=(const ListObjectsArgs&) = default;

```

[↑ Back to docs](args_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_h_docs.md)

### `overwrite`

```
  std::string filename;
  bool overwrite;
  http::ProgressFunction progressfunc = nullptr;
```

[↑ Back to docs](args_h_docs.md)


## P

### `Part`

```
  std::string upload_id;
  std::list<Part> parts;

```

[↑ Back to docs](args_h_docs.md)

### `PostPolicy`

```

struct PostPolicy {
  std::string bucket;
```

[↑ Back to docs](args_h_docs.md)

### `ProgressFunction`

```
  utils::Multimap query_params;
  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `PutObjectApiArgs`

```

struct PutObjectApiArgs : public PutObjectBaseArgs {
  std::string_view data;
```

[↑ Back to docs](args_h_docs.md)

### `PutObjectArgs`

```

struct PutObjectArgs : public PutObjectBaseArgs {
  std::istream& stream;
```

[↑ Back to docs](args_h_docs.md)

### `PutObjectBaseArgs`

```

struct PutObjectBaseArgs : public ObjectWriteArgs {
  long object_size = -1;
```

[↑ Back to docs](args_h_docs.md)

### `part_count`

```
  size_t part_size = 0;
  long part_count = 0;
  std::string content_type;
```

[↑ Back to docs](args_h_docs.md)

### `part_number`

```
  std::string upload_id;
  unsigned int part_number;
  std::string_view data;
```

[↑ Back to docs](args_h_docs.md)

### `part_size`

```
  long object_size = -1;
  size_t part_size = 0;
  long part_count = 0;
```

[↑ Back to docs](args_h_docs.md)

### `parts`

```
  std::string upload_id;
  std::list<Part> parts;

```

[↑ Back to docs](args_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_h_docs.md)

### `policy`

```
struct SetBucketPolicyArgs : public BucketArgs {
  std::string policy;

```

[↑ Back to docs](args_h_docs.md)

### `prefix`

```
  unsigned int max_keys = 1000;
  std::string prefix;
  std::string continuation_token;      // only for ListObjectsV2.
```

[↑ Back to docs](args_h_docs.md)

### `private`

```

 private:
  long object_size_ = -1;
```

[↑ Back to docs](args_h_docs.md)

### `progress_userdata`

```
  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `progressfunc`

```
  utils::Multimap query_params;
  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `public`

```

struct BucketArgs : public BaseArgs {
  std::string bucket;
```

[↑ Back to docs](args_h_docs.md)


## Q

### `query_params`

```
  utils::Multimap extra_headers;
  utils::Multimap extra_query_params;

```

[↑ Back to docs](args_h_docs.md)

### `quiet`

```
  bool bypass_governance_mode = false;
  bool quiet = true;
  std::list<DeleteObject> objects;
```

[↑ Back to docs](args_h_docs.md)


## R

### `RemoveBucketArgs`

```

using RemoveBucketArgs = BucketArgs;

```

[↑ Back to docs](args_h_docs.md)

### `RemoveContentLengthRangeCondition`

```
                                              size_t upper_limit);
  void RemoveContentLengthRangeCondition();

```

[↑ Back to docs](args_h_docs.md)

### `RemoveEqualsCondition`

```
  error::Error AddEqualsCondition(std::string element, std::string value);
  error::Error RemoveEqualsCondition(std::string element);
  error::Error A...
```

[↑ Back to docs](args_h_docs.md)

### `RemoveObjectArgs`

```

using RemoveObjectArgs = ObjectVersionArgs;

```

[↑ Back to docs](args_h_docs.md)

### `RemoveObjectsApiArgs`

```

struct RemoveObjectsApiArgs : public BucketArgs {
  bool bypass_governance_mode = false;
```

[↑ Back to docs](args_h_docs.md)

### `RemoveObjectsArgs`

```

struct RemoveObjectsArgs : public BucketArgs {
  bool bypass_governance_mode = false;
```

[↑ Back to docs](args_h_docs.md)

### `RemoveStartsWithCondition`

```
  error::Error AddStartsWithCondition(std::string element, std::string value);
  error::Error RemoveStartsWithCondition(std::string element);
  error:...
```

[↑ Back to docs](args_h_docs.md)

### `ReplicationConfig`

```
struct SetBucketReplicationArgs : public BucketArgs {
  ReplicationConfig& config;

```

[↑ Back to docs](args_h_docs.md)

### `Retention`

```
  std::map<std::string, std::string> tags;
  Retention* retention = nullptr;
  bool legal_hold = false;
```

[↑ Back to docs](args_h_docs.md)

### `RetentionMode`

```
struct SetObjectRetentionArgs : public ObjectVersionArgs {
  RetentionMode retention_mode;
  utils::UtcTime retain_until_date;
```

[↑ Back to docs](args_h_docs.md)

### `recursive`

```
  bool include_user_metadata = false;  // MinIO extension for ListObjectsV2.
  bool recursive = false;
  bool use_api_v1 = false;
```

[↑ Back to docs](args_h_docs.md)

### `region`

```
  std::string bucket;
  std::string region;

```

[↑ Back to docs](args_h_docs.md)

### `req`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `request`

```
struct SelectObjectContentArgs : public ObjectReadArgs {
  SelectRequest& request;
  SelectResultFunction resultfunc = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `request_time`

```
  unsigned int expiry_seconds = kDefaultExpirySeconds;
  utils::UtcTime request_time;

```

[↑ Back to docs](args_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `resultfunc`

```
  SelectRequest& request;
  SelectResultFunction resultfunc = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `retain_until_date`

```
  RetentionMode retention_mode;
  utils::UtcTime retain_until_date;

```

[↑ Back to docs](args_h_docs.md)

### `retention`

```
  std::map<std::string, std::string> tags;
  Retention* retention = nullptr;
  bool legal_hold = false;
```

[↑ Back to docs](args_h_docs.md)

### `retention_mode`

```
struct SetObjectRetentionArgs : public ObjectVersionArgs {
  RetentionMode retention_mode;
  utils::UtcTime retain_until_date;
```

[↑ Back to docs](args_h_docs.md)

### `return`

```

  explicit operator bool() const { return !bucket.empty() && expiration_; }

```

[↑ Back to docs](args_h_docs.md)


## S

### `SHA256`

```
  static constexpr const char* starts_with_ = "starts-with";
  static constexpr const char* algorithm_ = "AWS4-HMAC-SHA256";

```

[↑ Back to docs](args_h_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](args_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_h_docs.md)

### `SelectObjectContentArgs`

```

struct SelectObjectContentArgs : public ObjectReadArgs {
  SelectRequest& request;
```

[↑ Back to docs](args_h_docs.md)

### `SelectRequest`

```
struct SelectObjectContentArgs : public ObjectReadArgs {
  SelectRequest& request;
  SelectResultFunction resultfunc = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `SelectResultFunction`

```
  SelectRequest& request;
  SelectResultFunction resultfunc = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `SetBucketEncryption`

```

struct SetBucketEncryptionArgs : public BucketArgs {
  SseConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketEncryptionArgs`

```

struct SetBucketEncryptionArgs : public BucketArgs {
  SseConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketLifecycle`

```

struct SetBucketLifecycleArgs : public BucketArgs {
  LifecycleConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketLifecycleArgs`

```

struct SetBucketLifecycleArgs : public BucketArgs {
  LifecycleConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketNotification`

```

struct SetBucketNotificationArgs : public BucketArgs {
  NotificationConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketNotificationArgs`

```

struct SetBucketNotificationArgs : public BucketArgs {
  NotificationConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketPolicy`

```

struct SetBucketPolicyArgs : public BucketArgs {
  std::string policy;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketPolicyArgs`

```

struct SetBucketPolicyArgs : public BucketArgs {
  std::string policy;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketReplication`

```

struct SetBucketReplicationArgs : public BucketArgs {
  ReplicationConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketReplicationArgs`

```

struct SetBucketReplicationArgs : public BucketArgs {
  ReplicationConfig& config;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketTags`

```

struct SetBucketTagsArgs : public BucketArgs {
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketTagsArgs`

```

struct SetBucketTagsArgs : public BucketArgs {
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketVersioning`

```

struct SetBucketVersioningArgs : public BucketArgs {
  Boolean status;
```

[↑ Back to docs](args_h_docs.md)

### `SetBucketVersioningArgs`

```

struct SetBucketVersioningArgs : public BucketArgs {
  Boolean status;
```

[↑ Back to docs](args_h_docs.md)

### `SetObjectLockConfig`

```

struct SetObjectLockConfigArgs : public BucketArgs {
  ObjectLockConfig config;
```

[↑ Back to docs](args_h_docs.md)

### `SetObjectLockConfigArgs`

```

struct SetObjectLockConfigArgs : public BucketArgs {
  ObjectLockConfig config;
```

[↑ Back to docs](args_h_docs.md)

### `SetObjectRetention`

```

struct SetObjectRetentionArgs : public ObjectVersionArgs {
  RetentionMode retention_mode;
```

[↑ Back to docs](args_h_docs.md)

### `SetObjectRetentionArgs`

```

struct SetObjectRetentionArgs : public ObjectVersionArgs {
  RetentionMode retention_mode;
```

[↑ Back to docs](args_h_docs.md)

### `SetObjectTags`

```

struct SetObjectTagsArgs : public ObjectVersionArgs {
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](args_h_docs.md)

### `SetObjectTagsArgs`

```

struct SetObjectTagsArgs : public ObjectVersionArgs {
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](args_h_docs.md)

### `Sse`

```
  utils::Multimap user_metadata;
  Sse* sse = nullptr;
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](args_h_docs.md)

### `SseConfig`

```
struct SetBucketEncryptionArgs : public BucketArgs {
  SseConfig& config;

```

[↑ Back to docs](args_h_docs.md)

### `SseCustomerKey`

```
struct ObjectReadArgs : public ObjectVersionArgs {
  SseCustomerKey* ssec = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `StatObjectArgs`

```

using StatObjectArgs = ObjectConditionalReadArgs;

```

[↑ Back to docs](args_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_h_docs.md)

### `secret_key`

```
  error::Error FormData(std::map<std::string, std::string>& data,
                        std::string access_key, std::string secret_key,
            ...
```

[↑ Back to docs](args_h_docs.md)

### `session_token`

```
                        std::string access_key, std::string secret_key,
                        std::string session_token, std::string region);

```

[↑ Back to docs](args_h_docs.md)

### `size_t`

```
struct ObjectConditionalReadArgs : public ObjectReadArgs {
  size_t* offset = nullptr;
  size_t* length = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `source`

```
struct CopyObjectArgs : public ObjectWriteArgs {
  CopySource source;
  Directive* metadata_directive = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `sources`

```
struct ComposeObjectArgs : public ObjectWriteArgs {
  std::list<ComposeSource> sources;

```

[↑ Back to docs](args_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_h_docs.md)

### `sse`

```
#include "http.h"
#include "sse.h"
#include "types.h"
```

[↑ Back to docs](args_h_docs.md)

### `ssec`

```
struct ObjectReadArgs : public ObjectVersionArgs {
  SseCustomerKey* ssec = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `sseconfig`

```

  explicit SetBucketEncryptionArgs(SseConfig& sseconfig) : config(sseconfig) {}

```

[↑ Back to docs](args_h_docs.md)

### `start_after`

```
  std::string marker;       // only for ListObjectsV1.
  std::string start_after;  // only for ListObjectsV2.
  std::string key_marker;   // only for ...
```

[↑ Back to docs](args_h_docs.md)

### `starts`

```
  static constexpr const char* eq_ = "eq";
  static constexpr const char* starts_with_ = "starts-with";
  static constexpr const char* algorithm_ = "A...
```

[↑ Back to docs](args_h_docs.md)

### `starts_with_`

```
  static constexpr const char* eq_ = "eq";
  static constexpr const char* starts_with_ = "starts-with";
  static constexpr const char* algorithm_ = "A...
```

[↑ Back to docs](args_h_docs.md)

### `static`

```
 private:
  static constexpr const char* eq_ = "eq";
  static constexpr const char* starts_with_ = "starts-with";
```

[↑ Back to docs](args_h_docs.md)

### `status`

```
struct SetBucketVersioningArgs : public BucketArgs {
  Boolean status;
  Boolean mfa_delete;
```

[↑ Back to docs](args_h_docs.md)

### `std`

```
struct BucketArgs : public BaseArgs {
  std::string bucket;
  std::string region;
```

[↑ Back to docs](args_h_docs.md)

### `stream`

```
struct PutObjectArgs : public PutObjectBaseArgs {
  std::istream& stream;
  http::ProgressFunction progressfunc = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <type_traits>
```

[↑ Back to docs](args_h_docs.md)

### `string_view`

```
struct PutObjectApiArgs : public PutObjectBaseArgs {
  std::string_view data;
  utils::Multimap query_params;
```

[↑ Back to docs](args_h_docs.md)

### `struct`

```

struct BaseArgs {
  utils::Multimap extra_headers;
```

[↑ Back to docs](args_h_docs.md)

### `suffix`

```
  std::string prefix;
  std::string suffix;
  std::list<std::string> events;
```

[↑ Back to docs](args_h_docs.md)


## T

### `tagging_directive`

```
  Directive* metadata_directive = nullptr;
  Directive* tagging_directive = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `tags`

```
  Sse* sse = nullptr;
  std::map<std::string, std::string> tags;
  Retention* retention = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `true`

```
  std::string delimiter;
  bool use_url_encoding_type = true;
  std::string marker;       // only for ListObjectsV1.
```

[↑ Back to docs](args_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](args_h_docs.md)

### `types`

```
#include "sse.h"
#include "types.h"
#include "utils.h"
```

[↑ Back to docs](args_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `UploadObjectArgs`

```

struct UploadObjectArgs : public PutObjectBaseArgs {
  std::string filename;
```

[↑ Back to docs](args_h_docs.md)

### `UploadPartArgs`

```

struct UploadPartArgs : public ObjectWriteArgs {
  std::string upload_id;
```

[↑ Back to docs](args_h_docs.md)

### `UploadPartCopyArgs`

```

struct UploadPartCopyArgs : public ObjectWriteArgs {
  std::string upload_id;
```

[↑ Back to docs](args_h_docs.md)

### `UtcTime`

```
  std::string not_match_etag;
  utils::UtcTime modified_since;
  utils::UtcTime unmodified_since;
```

[↑ Back to docs](args_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_h_docs.md)

### `unmodified_since`

```
  utils::UtcTime modified_since;
  utils::UtcTime unmodified_since;

```

[↑ Back to docs](args_h_docs.md)

### `unsigned`

```
  std::string upload_id;
  unsigned int part_number;
  std::string_view data;
```

[↑ Back to docs](args_h_docs.md)

### `upload_id`

```
struct AbortMultipartUploadArgs : public ObjectArgs {
  std::string upload_id;

```

[↑ Back to docs](args_h_docs.md)

### `upper_limit`

```
  error::Error AddContentLengthRangeCondition(size_t lower_limit,
                                              size_t upper_limit);
  void RemoveCont...
```

[↑ Back to docs](args_h_docs.md)

### `upper_limit_`

```
  Integer lower_limit_;
  Integer upper_limit_;

```

[↑ Back to docs](args_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `use_api_v1`

```
  bool recursive = false;
  bool use_api_v1 = false;
  bool include_versions = false;
```

[↑ Back to docs](args_h_docs.md)

### `use_url_encoding_type`

```
  std::string delimiter;
  bool use_url_encoding_type = true;
  std::string marker;       // only for ListObjectsV1.
```

[↑ Back to docs](args_h_docs.md)

### `user_metadata`

```
  utils::Multimap headers;
  utils::Multimap user_metadata;
  Sse* sse = nullptr;
```

[↑ Back to docs](args_h_docs.md)

### `userdata`

```
  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;

```

[↑ Back to docs](args_h_docs.md)

### `using`

```

using ListBucketsArgs = BaseArgs;

```

[↑ Back to docs](args_h_docs.md)

### `utils`

```
#include "types.h"
#include "utils.h"

```

[↑ Back to docs](args_h_docs.md)


## V

### `Validate`

```

  error::Error Validate() const;
};  // struct BucketArgs
```

[↑ Back to docs](args_h_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_h_docs.md)

### `value`

```

  explicit SetBucketNotificationArgs(NotificationConfig& configvalue)
      : config(configvalue) {}
```

[↑ Back to docs](args_h_docs.md)

### `version_id`

```
struct ObjectVersionArgs : public ObjectArgs {
  std::string version_id;

```

[↑ Back to docs](args_h_docs.md)

### `version_id_marker`

```
  bool fetch_owner = false;            // only for ListObjectsV2.
  std::string version_id_marker;       // only for GetObjectVersions.
  bool include...
```

[↑ Back to docs](args_h_docs.md)

### `void`

```
  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;

```

[↑ Back to docs](args_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](args_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
