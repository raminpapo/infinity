# Keywords Index: response.h

**Source:** `third_party/minio-cpp/include/miniocpp/response.h`
**Total Keywords:** 243

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `AbortMultipartUploadResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(RemoveBucketResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(AbortMultipartUploadResponse)

```

[↑ Back to docs](response_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](response_h_docs.md)

### `Boolean`

```
struct GetBucketVersioningResponse : public Response {
  Boolean status;
  Boolean mfa_delete;
```

[↑ Back to docs](response_h_docs.md)

### `Bucket`

```

MINIO_S3_DERIVE_FROM_RESPONSE(MakeBucketResponse)

```

[↑ Back to docs](response_h_docs.md)

### `BucketExistsResponse`

```

struct BucketExistsResponse : public Response {
  bool exist = false;
```

[↑ Back to docs](response_h_docs.md)

### `bool`

```

  explicit operator bool() const {
    return !err_ && code.empty() && message.empty() &&
```

[↑ Back to docs](response_h_docs.md)

### `bucket_name`

```
  std::string host_id;
  std::string bucket_name;
  std::string object_name;
```

[↑ Back to docs](response_h_docs.md)

### `buckets`

```
struct ListBucketsResponse : public Response {
  std::list<Bucket> buckets;

```

[↑ Back to docs](response_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `Common`

```
struct ListObjectsResponse : public Response {
  // Common
  std::string name;
```

[↑ Back to docs](response_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `CompleteMultipartUploadResponse`

```
                                                                            \
    explicit DerivedName(const CompleteMultipartUploadResponse& resp)   ...
```

[↑ Back to docs](response_h_docs.md)

### `ComposeObjectResponse`

```
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(CopyObjectResponse)
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(ComposeObjectResponse)
MINIO_S3_DERIVE_FROM_PUT_...
```

[↑ Back to docs](response_h_docs.md)

### `CopyObjectResponse`

```

MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(CopyObjectResponse)
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(ComposeObjectResponse)
```

[↑ Back to docs](response_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](response_h_docs.md)

### `CreateMultipartUploadResponse`

```

struct CreateMultipartUploadResponse : public Response {
  std::string upload_id;
```

[↑ Back to docs](response_h_docs.md)

### `code`

```
 public:
  int status_code = 0;
  utils::Multimap headers;
```

[↑ Back to docs](response_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `config`

```
struct GetBucketNotificationResponse : public Response {
  NotificationConfig config;

```

[↑ Back to docs](response_h_docs.md)

### `const`

```

  Response(const Response& resp) = default;
  Response& operator=(const Response& resp) = default;
```

[↑ Back to docs](response_h_docs.md)

### `contents`

```
  unsigned int max_keys;
  std::list<Item> contents;

```

[↑ Back to docs](response_h_docs.md)

### `continuation_token`

```
  std::string start_after;
  std::string continuation_token;
  std::string next_continuation_token;
```

[↑ Back to docs](response_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](response_h_docs.md)


## D

### `DeleteBucketEncryptionResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketNotificationResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketEncryptionResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteBucketLifecycleResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketReplicationResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketLifecycleResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteBucketNotificationResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketPolicyResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketNotificationResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteBucketPolicyResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(ListenBucketNotificationResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketPolicyResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteBucketReplicationResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketVersioningResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketReplicationResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteBucketTagsResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketLifecycleResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketTagsResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteError`

```

struct DeleteError : public Response {
  std::string version_id;
```

[↑ Back to docs](response_h_docs.md)

### `DeleteMarker`

```
struct Item : public Response {
  std::string etag;  // except DeleteMarker
  std::string name;
```

[↑ Back to docs](response_h_docs.md)

### `DeleteObjectLockConfigResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketTagsResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteObjectLockConfigResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeleteObjectTagsResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetObjectLockConfigResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteObjectTagsResponse)

```

[↑ Back to docs](response_h_docs.md)

### `DeletedObject`

```

struct DeletedObject : public Response {
  std::string name;
```

[↑ Back to docs](response_h_docs.md)

### `DerivedName`

```

#define MINIO_S3_DERIVE_FROM_RESPONSE(DerivedName)                       \
  struct DerivedName : public Response {                                 \
```

[↑ Back to docs](response_h_docs.md)

### `DisableObjectLegalHoldResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(EnableObjectLegalHoldResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DisableObjectLegalHoldResponse)

```

[↑ Back to docs](response_h_docs.md)

### `Disabled`

```
    }
    return mfa_delete.Get() ? "Enabled" : "Disabled";
  }
```

[↑ Back to docs](response_h_docs.md)

### `DownloadObjectResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(RemoveObjectResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DownloadObjectResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(GetObjectRespo...
```

[↑ Back to docs](response_h_docs.md)

### `data`

```
  utils::Multimap headers;
  std::string data;

```

[↑ Back to docs](response_h_docs.md)

### `default`

```

  Response(const Response& resp) = default;
  Response& operator=(const Response& resp) = default;
```

[↑ Back to docs](response_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_RESPONSE_H_INCLUDED
#define MINIO_CPP_RESPONSE_H_INCLUDED

```

[↑ Back to docs](response_h_docs.md)

### `delete_marker`

```
  LegalHold legal_hold;
  bool delete_marker;
  utils::Multimap user_metadata;
```

[↑ Back to docs](response_h_docs.md)

### `delete_marker_version_id`

```
  bool delete_marker;
  std::string delete_marker_version_id;

```

[↑ Back to docs](response_h_docs.md)

### `delimiter`

```
  std::string prefix;
  std::string delimiter;
  bool is_truncated;
```

[↑ Back to docs](response_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](response_h_docs.md)


## E

### `EnableObjectLegalHoldResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetObjectTagsResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(EnableObjectLegalHoldResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(Disabl...
```

[↑ Back to docs](response_h_docs.md)

### `Enabled`

```
    if (!status) return "Off";
    return status.Get() ? "Enabled" : "Suspended";
  }
```

[↑ Back to docs](response_h_docs.md)

### `Error`

```
 private:
  error::Error err_;

```

[↑ Back to docs](response_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `empty`

```
  explicit operator bool() const {
    return !err_ && code.empty() && message.empty() &&
           (status_code == 0 || (status_code >= 200 && statu...
```

[↑ Back to docs](response_h_docs.md)

### `enabled`

```
struct IsObjectLegalHoldEnabledResponse : public Response {
  bool enabled = false;

```

[↑ Back to docs](response_h_docs.md)

### `encoding_type`

```
  bool is_delete_marker = false;
  std::string encoding_type;

```

[↑ Back to docs](response_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_RESPONSE_H_INCLUDED

```

[↑ Back to docs](response_h_docs.md)

### `err`

```

#include "error.h"
#include "types.h"
```

[↑ Back to docs](response_h_docs.md)

### `err_`

```
 private:
  error::Error err_;

```

[↑ Back to docs](response_h_docs.md)

### `error`

```

#include "error.h"
#include "types.h"
```

[↑ Back to docs](response_h_docs.md)

### `errors`

```
  std::list<DeletedObject> objects;
  std::list<DeleteError> errors;

```

[↑ Back to docs](response_h_docs.md)

### `etag`

```
  std::string location;
  std::string etag;
  std::string version_id;
```

[↑ Back to docs](response_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `exist`

```
struct BucketExistsResponse : public Response {
  bool exist = false;

```

[↑ Back to docs](response_h_docs.md)

### `explicit`

```
  Response();
  explicit Response(error::Error err) : err_(std::move(err)) {}

```

[↑ Back to docs](response_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)


## F

### `false`

```
struct BucketExistsResponse : public Response {
  bool exist = false;

```

[↑ Back to docs](response_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `form_data`

```
struct GetPresignedPostFormDataResponse : public Response {
  std::map<std::string, std::string> form_data;

```

[↑ Back to docs](response_h_docs.md)


## G

### `Get`

```

struct GetRegionResponse : public Response {
  std::string region;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketEncryptionResponse`

```

struct GetBucketEncryptionResponse : public Response {
  SseConfig config;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketLifecycleResponse`

```

struct GetBucketLifecycleResponse : public Response {
  LifecycleConfig config;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketNotificationResponse`

```

struct GetBucketNotificationResponse : public Response {
  NotificationConfig config;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketPolicyResponse`

```

struct GetBucketPolicyResponse : public Response {
  std::string policy;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketReplicationResponse`

```

struct GetBucketReplicationResponse : public Response {
  ReplicationConfig config;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketTagsResponse`

```

struct GetBucketTagsResponse : public Response {
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](response_h_docs.md)

### `GetBucketVersioningResponse`

```

struct GetBucketVersioningResponse : public Response {
  Boolean status;
```

[↑ Back to docs](response_h_docs.md)

### `GetObjectLockConfigResponse`

```

struct GetObjectLockConfigResponse : public Response {
  ObjectLockConfig config;
```

[↑ Back to docs](response_h_docs.md)

### `GetObjectResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(DownloadObjectResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(GetObjectResponse)

```

[↑ Back to docs](response_h_docs.md)

### `GetObjectRetentionResponse`

```

struct GetObjectRetentionResponse : public Response {
  RetentionMode retention_mode;
```

[↑ Back to docs](response_h_docs.md)

### `GetObjectTagsResponse`

```

struct GetObjectTagsResponse : public Response {
  std::map<std::string, std::string> tags;
```

[↑ Back to docs](response_h_docs.md)

### `GetPresignedObjectUrlResponse`

```

struct GetPresignedObjectUrlResponse : public Response {
  std::string url;
```

[↑ Back to docs](response_h_docs.md)

### `GetPresignedPostFormDataResponse`

```

struct GetPresignedPostFormDataResponse : public Response {
  std::map<std::string, std::string> form_data;
```

[↑ Back to docs](response_h_docs.md)

### `GetRegionResponse`

```

struct GetRegionResponse : public Response {
  std::string region;
```

[↑ Back to docs](response_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_h_docs.md)


## H

### `headers`

```
  int status_code = 0;
  utils::Multimap headers;
  std::string data;
```

[↑ Back to docs](response_h_docs.md)

### `host_id`

```
  std::string request_id;
  std::string host_id;
  std::string bucket_name;
```

[↑ Back to docs](response_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](response_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](response_h_docs.md)

### `IsObjectLegalHoldEnabledResponse`

```

struct IsObjectLegalHoldEnabledResponse : public Response {
  bool enabled = false;
```

[↑ Back to docs](response_h_docs.md)

### `Item`

```

struct Item : public Response {
  std::string etag;  // except DeleteMarker
```

[↑ Back to docs](response_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_RESPONSE_H_INCLUDED
#define MINIO_CPP_RESPONSE_H_INCLUDED
```

[↑ Back to docs](response_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `include`

```

#include <list>
#include <map>
```

[↑ Back to docs](response_h_docs.md)

### `int`

```
 public:
  int status_code = 0;
  utils::Multimap headers;
```

[↑ Back to docs](response_h_docs.md)

### `is_delete_marker`

```
  bool is_prefix = false;
  bool is_delete_marker = false;
  std::string encoding_type;
```

[↑ Back to docs](response_h_docs.md)

### `is_latest`

```
  std::string storage_class;
  bool is_latest = false;  // except ListObjects V1/V2
  std::string version_id;  // except ListObjects V1/V2
```

[↑ Back to docs](response_h_docs.md)

### `is_prefix`

```
  std::map<std::string, std::string> user_metadata;
  bool is_prefix = false;
  bool is_delete_marker = false;
```

[↑ Back to docs](response_h_docs.md)

### `is_truncated`

```
  std::string delimiter;
  bool is_truncated;
  unsigned int max_keys;
```

[↑ Back to docs](response_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `key_count`

```
  // ListObjectsV2
  unsigned int key_count;
  std::string start_after;
```

[↑ Back to docs](response_h_docs.md)

### `key_marker`

```
  // ListObjectVersions
  std::string key_marker;
  std::string next_key_marker;
```

[↑ Back to docs](response_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_h_docs.md)

### `LegalHold`

```
  utils::UtcTime retention_retain_until_date;
  LegalHold legal_hold;
  bool delete_marker;
```

[↑ Back to docs](response_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_h_docs.md)

### `LifecycleConfig`

```
struct GetBucketLifecycleResponse : public Response {
  LifecycleConfig config;

```

[↑ Back to docs](response_h_docs.md)

### `ListBucketsResponse`

```

struct ListBucketsResponse : public Response {
  std::list<Bucket> buckets;
```

[↑ Back to docs](response_h_docs.md)

### `ListObjectVersions`

```

  // ListObjectVersions
  std::string key_marker;
```

[↑ Back to docs](response_h_docs.md)

### `ListObjects`

```
  std::string storage_class;
  bool is_latest = false;  // except ListObjects V1/V2
  std::string version_id;  // except ListObjects V1/V2
```

[↑ Back to docs](response_h_docs.md)

### `ListObjectsResponse`

```

struct ListObjectsResponse : public Response {
  // Common
```

[↑ Back to docs](response_h_docs.md)

### `ListObjectsV1`

```

  // ListObjectsV1
  std::string marker;
```

[↑ Back to docs](response_h_docs.md)

### `ListObjectsV2`

```

  // ListObjectsV2
  unsigned int key_count;
```

[↑ Back to docs](response_h_docs.md)

### `ListenBucketNotificationResponse`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SelectObjectContentResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(ListenBucketNotificationResponse)
MINIO_S3_DERIVE_FROM_RESPON...
```

[↑ Back to docs](response_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_h_docs.md)

### `last_modified`

```
  size_t size = 0;
  utils::UtcTime last_modified;
  RetentionMode retention_mode;
```

[↑ Back to docs](response_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)

### `legal_hold`

```
  utils::UtcTime retention_retain_until_date;
  LegalHold legal_hold;
  bool delete_marker;
```

[↑ Back to docs](response_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](response_h_docs.md)

### `list`

```

#include <list>
#include <map>
```

[↑ Back to docs](response_h_docs.md)

### `location`

```
struct CompleteMultipartUploadResponse : public Response {
  std::string location;
  std::string etag;
```

[↑ Back to docs](response_h_docs.md)


## M

### `MINIO_CPP_RESPONSE_H_INCLUDED`

```

#ifndef MINIO_CPP_RESPONSE_H_INCLUDED
#define MINIO_CPP_RESPONSE_H_INCLUDED
```

[↑ Back to docs](response_h_docs.md)

### `MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE`

```

#define MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(DerivedName)               \
  struct DerivedName : public PutObjectResponse {                      ...
```

[↑ Back to docs](response_h_docs.md)

### `MINIO_S3_DERIVE_FROM_RESPONSE`

```

#define MINIO_S3_DERIVE_FROM_RESPONSE(DerivedName)                       \
  struct DerivedName : public Response {                                 \
```

[↑ Back to docs](response_h_docs.md)

### `MakeBucketResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(MakeBucketResponse)

```

[↑ Back to docs](response_h_docs.md)

### `MfaDelete`

```

  std::string MfaDelete() const {
    if (!mfa_delete) {
```

[↑ Back to docs](response_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `Multimap`

```
  int status_code = 0;
  utils::Multimap headers;
  std::string data;
```

[↑ Back to docs](response_h_docs.md)

### `map`

```
#include <list>
#include <map>
#include <string>
```

[↑ Back to docs](response_h_docs.md)

### `marker`

```
  LegalHold legal_hold;
  bool delete_marker;
  utils::Multimap user_metadata;
```

[↑ Back to docs](response_h_docs.md)

### `max_keys`

```
  bool is_truncated;
  unsigned int max_keys;
  std::list<Item> contents;
```

[↑ Back to docs](response_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `message`

```
  std::string code;
  std::string message;
  std::string resource;
```

[↑ Back to docs](response_h_docs.md)

### `mfa_delete`

```
  Boolean status;
  Boolean mfa_delete;

```

[↑ Back to docs](response_h_docs.md)

### `minio`

```

namespace minio::s3 {

```

[↑ Back to docs](response_h_docs.md)

### `move`

```
  Response();
  explicit Response(error::Error err) : err_(std::move(err)) {}

```

[↑ Back to docs](response_h_docs.md)


## N

### `NotificationConfig`

```
struct GetBucketNotificationResponse : public Response {
  NotificationConfig config;

```

[↑ Back to docs](response_h_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](response_h_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](response_h_docs.md)

### `next_continuation_token`

```
  std::string continuation_token;
  std::string next_continuation_token;

```

[↑ Back to docs](response_h_docs.md)

### `next_key_marker`

```
  std::string key_marker;
  std::string next_key_marker;
  std::string version_id_marker;
```

[↑ Back to docs](response_h_docs.md)

### `next_marker`

```
  std::string marker;
  std::string next_marker;

```

[↑ Back to docs](response_h_docs.md)

### `next_version_id_marker`

```
  std::string version_id_marker;
  std::string next_version_id_marker;

```

[↑ Back to docs](response_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)


## O

### `ObjectLockConfig`

```
MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketTagsResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteObjectLockConfigResponse)

```

[↑ Back to docs](response_h_docs.md)

### `Off`

```
  std::string Status() const {
    if (!status) return "Off";
    return status.Get() ? "Enabled" : "Suspended";
```

[↑ Back to docs](response_h_docs.md)

### `object_name`

```
  std::string bucket_name;
  std::string object_name;

```

[↑ Back to docs](response_h_docs.md)

### `objects`

```
struct RemoveObjectsResponse : public Response {
  std::list<DeletedObject> objects;
  std::list<DeleteError> errors;
```

[↑ Back to docs](response_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](response_h_docs.md)

### `operator`

```
  Response(const Response& resp) = default;
  Response& operator=(const Response& resp) = default;

```

[↑ Back to docs](response_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_h_docs.md)

### `owner_id`

```
  utils::UtcTime last_modified;
  std::string owner_id;
  std::string owner_name;
```

[↑ Back to docs](response_h_docs.md)

### `owner_name`

```
  std::string owner_id;
  std::string owner_name;
  size_t size = 0;  // except DeleteMarker
```

[↑ Back to docs](response_h_docs.md)


## P

### `ParseXML`

```

  static Response ParseXML(std::string_view data, int status_code,
                           utils::Multimap headers);
```

[↑ Back to docs](response_h_docs.md)

### `PutObjectResponse`

```
#define MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(DerivedName)               \
  struct DerivedName : public PutObjectResponse {                       ...
```

[↑ Back to docs](response_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_h_docs.md)

### `policy`

```
struct GetBucketPolicyResponse : public Response {
  std::string policy;

```

[↑ Back to docs](response_h_docs.md)

### `prefix`

```
  std::map<std::string, std::string> user_metadata;
  bool is_prefix = false;
  bool is_delete_marker = false;
```

[↑ Back to docs](response_h_docs.md)

### `private`

```

 private:
  error::Error err_;
```

[↑ Back to docs](response_h_docs.md)

### `public`

```
struct Response {
 public:
  int status_code = 0;
```

[↑ Back to docs](response_h_docs.md)


## R

### `RemoveBucketResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(RemoveBucketResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(AbortMultipartUploadResponse)
```

[↑ Back to docs](response_h_docs.md)

### `RemoveObjectResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(RemoveObjectResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DownloadObjectResponse)
```

[↑ Back to docs](response_h_docs.md)

### `RemoveObjectsResponse`

```

struct RemoveObjectsResponse : public Response {
  std::list<DeletedObject> objects;
```

[↑ Back to docs](response_h_docs.md)

### `ReplicationConfig`

```
struct GetBucketReplicationResponse : public Response {
  ReplicationConfig config;

```

[↑ Back to docs](response_h_docs.md)

### `Response`

```

struct Response {
 public:
```

[↑ Back to docs](response_h_docs.md)

### `RetentionMode`

```
  utils::UtcTime last_modified;
  RetentionMode retention_mode;
  utils::UtcTime retention_retain_until_date;
```

[↑ Back to docs](response_h_docs.md)

### `region`

```
struct GetRegionResponse : public Response {
  std::string region;

```

[↑ Back to docs](response_h_docs.md)

### `request_id`

```
  std::string resource;
  std::string request_id;
  std::string host_id;
```

[↑ Back to docs](response_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)

### `resource`

```
  std::string message;
  std::string resource;
  std::string request_id;
```

[↑ Back to docs](response_h_docs.md)

### `resp`

```

  Response(const Response& resp) = default;
  Response& operator=(const Response& resp) = default;
```

[↑ Back to docs](response_h_docs.md)

### `retain_until_date`

```
  RetentionMode retention_mode;
  utils::UtcTime retention_retain_until_date;
  LegalHold legal_hold;
```

[↑ Back to docs](response_h_docs.md)

### `retention_mode`

```
  utils::UtcTime last_modified;
  RetentionMode retention_mode;
  utils::UtcTime retention_retain_until_date;
```

[↑ Back to docs](response_h_docs.md)

### `retention_retain_until_date`

```
  RetentionMode retention_mode;
  utils::UtcTime retention_retain_until_date;
  LegalHold legal_hold;
```

[↑ Back to docs](response_h_docs.md)

### `return`

```
  explicit operator bool() const {
    return !err_ && code.empty() && message.empty() &&
           (status_code == 0 || (status_code >= 200 && statu...
```

[↑ Back to docs](response_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](response_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_h_docs.md)

### `SelectObjectContentResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SelectObjectContentResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(ListenBucketNotificationResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetBucketEncryptionResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketEncryptionResponse)

```

[↑ Back to docs](response_h_docs.md)

### `SetBucketLifecycleResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketLifecycleResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketTagsResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetBucketNotificationResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketNotificationResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketEncryptionResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetBucketPolicyResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketPolicyResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketNotificationResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetBucketReplicationResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketReplicationResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketLifecycleResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetBucketTagsResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketTagsResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteObjectLockConfigResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetBucketVersioningResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetBucketVersioningResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteBucketReplicationResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetObjectLockConfigResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetObjectLockConfigResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(DeleteObjectTagsResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SetObjectRetentionResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetObjectRetentionResponse)

```

[↑ Back to docs](response_h_docs.md)

### `SetObjectTagsResponse`

```

MINIO_S3_DERIVE_FROM_RESPONSE(SetObjectTagsResponse)
MINIO_S3_DERIVE_FROM_RESPONSE(EnableObjectLegalHoldResponse)
```

[↑ Back to docs](response_h_docs.md)

### `SseConfig`

```
struct GetBucketEncryptionResponse : public Response {
  SseConfig config;

```

[↑ Back to docs](response_h_docs.md)

### `StatObjectResponse`

```

struct StatObjectResponse : public Response {
  std::string version_id;
```

[↑ Back to docs](response_h_docs.md)

### `Status`

```

  std::string Status() const {
    if (!status) return "Off";
```

[↑ Back to docs](response_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](response_h_docs.md)

### `Suspended`

```
    if (!status) return "Off";
    return status.Get() ? "Enabled" : "Suspended";
  }
```

[↑ Back to docs](response_h_docs.md)

### `size`

```
  std::string etag;
  size_t size = 0;
  utils::UtcTime last_modified;
```

[↑ Back to docs](response_h_docs.md)

### `size_t`

```
  std::string etag;
  size_t size = 0;
  utils::UtcTime last_modified;
```

[↑ Back to docs](response_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](response_h_docs.md)

### `start_after`

```
  unsigned int key_count;
  std::string start_after;
  std::string continuation_token;
```

[↑ Back to docs](response_h_docs.md)

### `static`

```

  static Response ParseXML(std::string_view data, int status_code,
                           utils::Multimap headers);
```

[↑ Back to docs](response_h_docs.md)

### `status`

```
 public:
  int status_code = 0;
  utils::Multimap headers;
```

[↑ Back to docs](response_h_docs.md)

### `status_code`

```
 public:
  int status_code = 0;
  utils::Multimap headers;
```

[↑ Back to docs](response_h_docs.md)

### `std`

```
  utils::Multimap headers;
  std::string data;

```

[↑ Back to docs](response_h_docs.md)

### `storage_class`

```
  size_t size = 0;  // except DeleteMarker
  std::string storage_class;
  bool is_latest = false;  // except ListObjects V1/V2
```

[↑ Back to docs](response_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <type_traits>
```

[↑ Back to docs](response_h_docs.md)

### `string_view`

```

  static Response ParseXML(std::string_view data, int status_code,
                           utils::Multimap headers);
```

[↑ Back to docs](response_h_docs.md)

### `struct`

```

struct Response {
 public:
```

[↑ Back to docs](response_h_docs.md)


## T

### `tags`

```
struct GetBucketTagsResponse : public Response {
  std::map<std::string, std::string> tags;

```

[↑ Back to docs](response_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](response_h_docs.md)

### `types`

```
#include "error.h"
#include "types.h"
#include "utils.h"
```

[↑ Back to docs](response_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)

### `UploadObjectResponse`

```
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(ComposeObjectResponse)
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(UploadObjectResponse)

```

[↑ Back to docs](response_h_docs.md)

### `UploadPartCopyResponse`

```
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(UploadPartResponse)
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(UploadPartCopyResponse)

```

[↑ Back to docs](response_h_docs.md)

### `UploadPartResponse`

```

MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(UploadPartResponse)
MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE(UploadPartCopyResponse)
```

[↑ Back to docs](response_h_docs.md)

### `UtcTime`

```
  size_t size = 0;
  utils::UtcTime last_modified;
  RetentionMode retention_mode;
```

[↑ Back to docs](response_h_docs.md)

### `undef`

```

#undef MINIO_S3_DERIVE_FROM_PUT_OBJECT_RESPONSE
#undef MINIO_S3_DERIVE_FROM_RESPONSE
```

[↑ Back to docs](response_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_h_docs.md)

### `unsigned`

```
  bool is_truncated;
  unsigned int max_keys;
  std::list<Item> contents;
```

[↑ Back to docs](response_h_docs.md)

### `upload_id`

```
struct CreateMultipartUploadResponse : public Response {
  std::string upload_id;

```

[↑ Back to docs](response_h_docs.md)

### `url`

```
struct GetPresignedObjectUrlResponse : public Response {
  std::string url;

```

[↑ Back to docs](response_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `user_metadata`

```
  bool delete_marker;
  utils::Multimap user_metadata;

```

[↑ Back to docs](response_h_docs.md)

### `utils`

```
#include "types.h"
#include "utils.h"

```

[↑ Back to docs](response_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](response_h_docs.md)

### `version`

```
  std::string etag;
  std::string version_id;

```

[↑ Back to docs](response_h_docs.md)

### `version_id`

```
  std::string etag;
  std::string version_id;

```

[↑ Back to docs](response_h_docs.md)

### `version_id_marker`

```
  std::string next_key_marker;
  std::string version_id_marker;
  std::string next_version_id_marker;
```

[↑ Back to docs](response_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](response_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](response_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](response_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](response_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](response_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
