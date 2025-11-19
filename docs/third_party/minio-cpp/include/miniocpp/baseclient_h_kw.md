# Keywords Index: baseclient.h

**Source:** `third_party/minio-cpp/include/miniocpp/baseclient.h`
**Total Keywords:** 338

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)

### `API`

```
/**
 * Base client to perform S3 APIs.
 */
```

[↑ Back to docs](baseclient_h_docs.md)

### `APIs`

```
/**
 * Base client to perform S3 APIs.
 */
```

[↑ Back to docs](baseclient_h_docs.md)

### `AbortMultipartUpload`

```

  AbortMultipartUploadResponse AbortMultipartUpload(
      AbortMultipartUploadArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `AbortMultipartUploadArgs`

```
  AbortMultipartUploadResponse AbortMultipartUpload(
      AbortMultipartUploadArgs args);
  BucketExistsResponse BucketExists(BucketExistsArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `AbortMultipartUploadResponse`

```

  AbortMultipartUploadResponse AbortMultipartUpload(
      AbortMultipartUploadArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `app_name`

```

  error::Error SetAppInfo(std::string_view app_name,
                          std::string_view app_version);
```

[↑ Back to docs](baseclient_h_docs.md)

### `app_version`

```
  error::Error SetAppInfo(std::string_view app_name,
                          std::string_view app_version);

```

[↑ Back to docs](baseclient_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `args`

```

#include "args.h"
#include "config.h"
```

[↑ Back to docs](baseclient_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Base`

```
/**
 * Base client to perform S3 APIs.
 */
```

[↑ Back to docs](baseclient_h_docs.md)

### `BaseClient`

```
 */
class BaseClient {
 protected:
```

[↑ Back to docs](baseclient_h_docs.md)

### `BaseUrl`

```
 protected:
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
```

[↑ Back to docs](baseclient_h_docs.md)

### `BucketExists`

```
      AbortMultipartUploadArgs args);
  BucketExistsResponse BucketExists(BucketExistsArgs args);
  CompleteMultipartUploadResponse CompleteMultipartU...
```

[↑ Back to docs](baseclient_h_docs.md)

### `BucketExistsArgs`

```
      AbortMultipartUploadArgs args);
  BucketExistsResponse BucketExists(BucketExistsArgs args);
  CompleteMultipartUploadResponse CompleteMultipartU...
```

[↑ Back to docs](baseclient_h_docs.md)

### `BucketExistsResponse`

```
      AbortMultipartUploadArgs args);
  BucketExistsResponse BucketExists(BucketExistsArgs args);
  CompleteMultipartUploadResponse CompleteMultipartU...
```

[↑ Back to docs](baseclient_h_docs.md)

### `base_url`

```
 protected:
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
```

[↑ Back to docs](baseclient_h_docs.md)

### `base_url_`

```
 protected:
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
```

[↑ Back to docs](baseclient_h_docs.md)

### `bool`

```
  std::map<std::string, std::string> region_map_;
  bool debug_ = false;
  bool ignore_cert_check_ = false;
```

[↑ Back to docs](baseclient_h_docs.md)

### `both`

```
  // in case that one compilation unit used `GetObject()` macro and other
  // didn't. This fixes the issue by providing both functions `GetObject()` ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `bucket_name`

```
                              const utils::Multimap& headers,
                              const std::string& bucket_name,
                          ...
```

[↑ Back to docs](baseclient_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `CompleteMultipartUpload`

```
  BucketExistsResponse BucketExists(BucketExistsArgs args);
  CompleteMultipartUploadResponse CompleteMultipartUpload(
      CompleteMultipartUploadAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `CompleteMultipartUploadArgs`

```
  CompleteMultipartUploadResponse CompleteMultipartUpload(
      CompleteMultipartUploadArgs args);
  CreateMultipartUploadResponse CreateMultipartUpl...
```

[↑ Back to docs](baseclient_h_docs.md)

### `CompleteMultipartUploadResponse`

```
  BucketExistsResponse BucketExists(BucketExistsArgs args);
  CompleteMultipartUploadResponse CompleteMultipartUpload(
      CompleteMultipartUploadAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `CreateMultipartUpload`

```
      CompleteMultipartUploadArgs args);
  CreateMultipartUploadResponse CreateMultipartUpload(
      CreateMultipartUploadArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `CreateMultipartUploadArgs`

```
  CreateMultipartUploadResponse CreateMultipartUpload(
      CreateMultipartUploadArgs args);
  DeleteBucketEncryptionResponse DeleteBucketEncryption(
```

[↑ Back to docs](baseclient_h_docs.md)

### `CreateMultipartUploadResponse`

```
      CompleteMultipartUploadArgs args);
  CreateMultipartUploadResponse CreateMultipartUpload(
      CreateMultipartUploadArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `can`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `case`

```
  // `GetObjectA()` or `GetObjectW()`. This means that users can get link errors
  // in case that one compilation unit used `GetObject()` macro and o...
```

[↑ Back to docs](baseclient_h_docs.md)

### `class`

```
 */
class BaseClient {
 protected:
```

[↑ Back to docs](baseclient_h_docs.md)

### `client`

```
/**
 * Base client to perform S3 APIs.
 */
```

[↑ Back to docs](baseclient_h_docs.md)

### `code`

```

  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
```

[↑ Back to docs](baseclient_h_docs.md)

### `compilation`

```
  // `GetObjectA()` or `GetObjectW()`. This means that users can get link errors
  // in case that one compilation unit used `GetObject()` macro and o...
```

[↑ Back to docs](baseclient_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `config`

```
#include "args.h"
#include "config.h"
#include "error.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `const`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `creds`

```
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
  std::map<std::string, std::string> region_map_;
```

[↑ Back to docs](baseclient_h_docs.md)


## D

### `DEFAULT_USER_AGENT`

```
  std::string ssl_cert_file_;
  std::string user_agent_ = DEFAULT_USER_AGENT;

```

[↑ Back to docs](baseclient_h_docs.md)

### `Debug`

```

  void Debug(bool flag) { debug_ = flag; }

```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketEncryption`

```
      CreateMultipartUploadArgs args);
  DeleteBucketEncryptionResponse DeleteBucketEncryption(
      DeleteBucketEncryptionArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketEncryptionArgs`

```
  DeleteBucketEncryptionResponse DeleteBucketEncryption(
      DeleteBucketEncryptionArgs args);
  DisableObjectLegalHoldResponse DisableObjectLegalHo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketEncryptionResponse`

```
      CreateMultipartUploadArgs args);
  DeleteBucketEncryptionResponse DeleteBucketEncryption(
      DeleteBucketEncryptionArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketLifecycle`

```
      DisableObjectLegalHoldArgs args);
  DeleteBucketLifecycleResponse DeleteBucketLifecycle(
      DeleteBucketLifecycleArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketLifecycleArgs`

```
  DeleteBucketLifecycleResponse DeleteBucketLifecycle(
      DeleteBucketLifecycleArgs args);
  DeleteBucketNotificationResponse DeleteBucketNotificat...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketLifecycleResponse`

```
      DisableObjectLegalHoldArgs args);
  DeleteBucketLifecycleResponse DeleteBucketLifecycle(
      DeleteBucketLifecycleArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketNotification`

```
      DeleteBucketLifecycleArgs args);
  DeleteBucketNotificationResponse DeleteBucketNotification(
      DeleteBucketNotificationArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketNotificationArgs`

```
  DeleteBucketNotificationResponse DeleteBucketNotification(
      DeleteBucketNotificationArgs args);
  DeleteBucketPolicyResponse DeleteBucketPolicy...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketNotificationResponse`

```
      DeleteBucketLifecycleArgs args);
  DeleteBucketNotificationResponse DeleteBucketNotification(
      DeleteBucketNotificationArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketPolicy`

```
      DeleteBucketNotificationArgs args);
  DeleteBucketPolicyResponse DeleteBucketPolicy(DeleteBucketPolicyArgs args);
  DeleteBucketReplicationRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketPolicyArgs`

```
      DeleteBucketNotificationArgs args);
  DeleteBucketPolicyResponse DeleteBucketPolicy(DeleteBucketPolicyArgs args);
  DeleteBucketReplicationRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketPolicyResponse`

```
      DeleteBucketNotificationArgs args);
  DeleteBucketPolicyResponse DeleteBucketPolicy(DeleteBucketPolicyArgs args);
  DeleteBucketReplicationRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketReplication`

```
  DeleteBucketPolicyResponse DeleteBucketPolicy(DeleteBucketPolicyArgs args);
  DeleteBucketReplicationResponse DeleteBucketReplication(
      DeleteB...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketReplicationArgs`

```
  DeleteBucketReplicationResponse DeleteBucketReplication(
      DeleteBucketReplicationArgs args);
  DeleteBucketTagsResponse DeleteBucketTags(Delete...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketReplicationResponse`

```
  DeleteBucketPolicyResponse DeleteBucketPolicy(DeleteBucketPolicyArgs args);
  DeleteBucketReplicationResponse DeleteBucketReplication(
      DeleteB...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketTags`

```
      DeleteBucketReplicationArgs args);
  DeleteBucketTagsResponse DeleteBucketTags(DeleteBucketTagsArgs args);
  DeleteObjectLockConfigResponse Dele...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketTagsArgs`

```
      DeleteBucketReplicationArgs args);
  DeleteBucketTagsResponse DeleteBucketTags(DeleteBucketTagsArgs args);
  DeleteObjectLockConfigResponse Dele...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteBucketTagsResponse`

```
      DeleteBucketReplicationArgs args);
  DeleteBucketTagsResponse DeleteBucketTags(DeleteBucketTagsArgs args);
  DeleteObjectLockConfigResponse Dele...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteObjectLockConfig`

```
  DeleteBucketTagsResponse DeleteBucketTags(DeleteBucketTagsArgs args);
  DeleteObjectLockConfigResponse DeleteObjectLockConfig(
      DeleteObjectLoc...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteObjectLockConfigArgs`

```
  DeleteObjectLockConfigResponse DeleteObjectLockConfig(
      DeleteObjectLockConfigArgs args);
  DeleteObjectTagsResponse DeleteObjectTags(DeleteObj...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteObjectLockConfigResponse`

```
  DeleteBucketTagsResponse DeleteBucketTags(DeleteBucketTagsArgs args);
  DeleteObjectLockConfigResponse DeleteObjectLockConfig(
      DeleteObjectLoc...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteObjectTags`

```
      DeleteObjectLockConfigArgs args);
  DeleteObjectTagsResponse DeleteObjectTags(DeleteObjectTagsArgs args);
  EnableObjectLegalHoldResponse Enable...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteObjectTagsArgs`

```
      DeleteObjectLockConfigArgs args);
  DeleteObjectTagsResponse DeleteObjectTags(DeleteObjectTagsArgs args);
  EnableObjectLegalHoldResponse Enable...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DeleteObjectTagsResponse`

```
      DeleteObjectLockConfigArgs args);
  DeleteObjectTagsResponse DeleteObjectTags(DeleteObjectTagsArgs args);
  EnableObjectLegalHoldResponse Enable...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DisableObjectLegalHold`

```
      DeleteBucketEncryptionArgs args);
  DisableObjectLegalHoldResponse DisableObjectLegalHold(
      DisableObjectLegalHoldArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `DisableObjectLegalHoldArgs`

```
  DisableObjectLegalHoldResponse DisableObjectLegalHold(
      DisableObjectLegalHoldArgs args);
  DeleteBucketLifecycleResponse DeleteBucketLifecycle...
```

[↑ Back to docs](baseclient_h_docs.md)

### `DisableObjectLegalHoldResponse`

```
      DeleteBucketEncryptionArgs args);
  DisableObjectLegalHoldResponse DisableObjectLegalHold(
      DisableObjectLegalHoldArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `debug_`

```
  std::map<std::string, std::string> region_map_;
  bool debug_ = false;
  bool ignore_cert_check_ = false;
```

[↑ Back to docs](baseclient_h_docs.md)

### `default`

```

  virtual ~BaseClient() = default;

```

[↑ Back to docs](baseclient_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_BASECLIENT_H_INCLUDED
#define MINIO_CPP_BASECLIENT_H_INCLUDED

```

[↑ Back to docs](baseclient_h_docs.md)

### `defined`

```

#if defined(_WIN32) && defined(GetObject)
#pragma push_macro("GetObject")
```

[↑ Back to docs](baseclient_h_docs.md)

### `delimiter`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `didn`

```
  // in case that one compilation unit used `GetObject()` macro and other
  // didn't. This fixes the issue by providing both functions `GetObject()` ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](baseclient_h_docs.md)


## E

### `EnableObjectLegalHold`

```
  DeleteObjectTagsResponse DeleteObjectTags(DeleteObjectTagsArgs args);
  EnableObjectLegalHoldResponse EnableObjectLegalHold(
      EnableObjectLegal...
```

[↑ Back to docs](baseclient_h_docs.md)

### `EnableObjectLegalHoldArgs`

```
  EnableObjectLegalHoldResponse EnableObjectLegalHold(
      EnableObjectLegalHoldArgs args);
  GetBucketEncryptionResponse GetBucketEncryption(GetBuc...
```

[↑ Back to docs](baseclient_h_docs.md)

### `EnableObjectLegalHoldResponse`

```
  DeleteObjectTagsResponse DeleteObjectTags(DeleteObjectTagsArgs args);
  EnableObjectLegalHoldResponse EnableObjectLegalHold(
      EnableObjectLegal...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Error`

```

  error::Error SetAppInfo(std::string_view app_name,
                          std::string_view app_version);
```

[↑ Back to docs](baseclient_h_docs.md)

### `Execute`

```
  Response execute(Request& req);
  Response Execute(Request& req);
  GetRegionResponse GetRegion(const std::string& bucket_name,
```

[↑ Back to docs](baseclient_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)

### `encoding_type`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `endif`

```
#define MINIO_CPP_GET_OBJECT_DEFINED
#endif

```

[↑ Back to docs](baseclient_h_docs.md)

### `error`

```
#include "config.h"
#include "error.h"
#include "http.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `errors`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `execute`

```
                            const std::string& object_name);
  Response execute(Request& req);
  Response Execute(Request& req);
```

[↑ Back to docs](baseclient_h_docs.md)

### `expand`

```
  //
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `expands`

```
  //
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `explicit`

```
 public:
  explicit BaseClient(BaseUrl base_url,
                      creds::Provider* const provider = nullptr);
```

[↑ Back to docs](baseclient_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)


## F

### `false`

```
  std::map<std::string, std::string> region_map_;
  bool debug_ = false;
  bool ignore_cert_check_ = false;
```

[↑ Back to docs](baseclient_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `fix`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix);

```

[↑ Back to docs](baseclient_h_docs.md)

### `fixes`

```
  // in case that one compilation unit used `GetObject()` macro and other
  // didn't. This fixes the issue by providing both functions `GetObject()` ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `flag`

```

  void Debug(bool flag) { debug_ = flag; }

```

[↑ Back to docs](baseclient_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `functions`

```
  // in case that one compilation unit used `GetObject()` macro and other
  // didn't. This fixes the issue by providing both functions `GetObject()` ...
```

[↑ Back to docs](baseclient_h_docs.md)


## G

### `GetBucketEncryption`

```
      EnableObjectLegalHoldArgs args);
  GetBucketEncryptionResponse GetBucketEncryption(GetBucketEncryptionArgs args);
  GetBucketLifecycleResponse G...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketEncryptionArgs`

```
      EnableObjectLegalHoldArgs args);
  GetBucketEncryptionResponse GetBucketEncryption(GetBucketEncryptionArgs args);
  GetBucketLifecycleResponse G...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketEncryptionResponse`

```
      EnableObjectLegalHoldArgs args);
  GetBucketEncryptionResponse GetBucketEncryption(GetBucketEncryptionArgs args);
  GetBucketLifecycleResponse G...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketLifecycle`

```
  GetBucketEncryptionResponse GetBucketEncryption(GetBucketEncryptionArgs args);
  GetBucketLifecycleResponse GetBucketLifecycle(GetBucketLifecycleArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketLifecycleArgs`

```
  GetBucketEncryptionResponse GetBucketEncryption(GetBucketEncryptionArgs args);
  GetBucketLifecycleResponse GetBucketLifecycle(GetBucketLifecycleArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketLifecycleResponse`

```
  GetBucketEncryptionResponse GetBucketEncryption(GetBucketEncryptionArgs args);
  GetBucketLifecycleResponse GetBucketLifecycle(GetBucketLifecycleArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketNotification`

```
  GetBucketLifecycleResponse GetBucketLifecycle(GetBucketLifecycleArgs args);
  GetBucketNotificationResponse GetBucketNotification(
      GetBucketNo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketNotificationArgs`

```
  GetBucketNotificationResponse GetBucketNotification(
      GetBucketNotificationArgs args);
  GetBucketPolicyResponse GetBucketPolicy(GetBucketPolic...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketNotificationResponse`

```
  GetBucketLifecycleResponse GetBucketLifecycle(GetBucketLifecycleArgs args);
  GetBucketNotificationResponse GetBucketNotification(
      GetBucketNo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketPolicy`

```
      GetBucketNotificationArgs args);
  GetBucketPolicyResponse GetBucketPolicy(GetBucketPolicyArgs args);
  GetBucketReplicationResponse GetBucketRe...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketPolicyArgs`

```
      GetBucketNotificationArgs args);
  GetBucketPolicyResponse GetBucketPolicy(GetBucketPolicyArgs args);
  GetBucketReplicationResponse GetBucketRe...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketPolicyResponse`

```
      GetBucketNotificationArgs args);
  GetBucketPolicyResponse GetBucketPolicy(GetBucketPolicyArgs args);
  GetBucketReplicationResponse GetBucketRe...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketReplication`

```
  GetBucketPolicyResponse GetBucketPolicy(GetBucketPolicyArgs args);
  GetBucketReplicationResponse GetBucketReplication(
      GetBucketReplicationAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketReplicationArgs`

```
  GetBucketReplicationResponse GetBucketReplication(
      GetBucketReplicationArgs args);
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs arg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketReplicationResponse`

```
  GetBucketPolicyResponse GetBucketPolicy(GetBucketPolicyArgs args);
  GetBucketReplicationResponse GetBucketReplication(
      GetBucketReplicationAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketTags`

```
      GetBucketReplicationArgs args);
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs args);
  GetBucketVersioningResponse GetBucketVersioning...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketTagsArgs`

```
      GetBucketReplicationArgs args);
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs args);
  GetBucketVersioningResponse GetBucketVersioning...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketTagsResponse`

```
      GetBucketReplicationArgs args);
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs args);
  GetBucketVersioningResponse GetBucketVersioning...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketVersioning`

```
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs args);
  GetBucketVersioningResponse GetBucketVersioning(GetBucketVersioningArgs args);
  GetO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketVersioningArgs`

```
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs args);
  GetBucketVersioningResponse GetBucketVersioning(GetBucketVersioningArgs args);
  GetO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetBucketVersioningResponse`

```
  GetBucketTagsResponse GetBucketTags(GetBucketTagsArgs args);
  GetBucketVersioningResponse GetBucketVersioning(GetBucketVersioningArgs args);
  GetO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetCommonListObjectsQueryParams`

```

utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetErrorResponse`

```
                              bool retry = false);
  Response GetErrorResponse(http::Response resp, std::string_view resource,
                       ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObject`

```

#if defined(_WIN32) && defined(GetObject)
#pragma push_macro("GetObject")
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectA`

```
  GetBucketVersioningResponse GetBucketVersioning(GetBucketVersioningArgs args);
  GetObjectResponse GetObject(GetObjectArgs args);
  GetObjectLockCon...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectArgs`

```
  GetBucketVersioningResponse GetBucketVersioning(GetBucketVersioningArgs args);
  GetObjectResponse GetObject(GetObjectArgs args);
  GetObjectLockCon...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectLockConfig`

```
  GetObjectResponse GetObject(GetObjectArgs args);
  GetObjectLockConfigResponse GetObjectLockConfig(GetObjectLockConfigArgs args);
  GetObjectRetenti...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectLockConfigArgs`

```
  GetObjectResponse GetObject(GetObjectArgs args);
  GetObjectLockConfigResponse GetObjectLockConfig(GetObjectLockConfigArgs args);
  GetObjectRetenti...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectLockConfigResponse`

```
  GetObjectResponse GetObject(GetObjectArgs args);
  GetObjectLockConfigResponse GetObjectLockConfig(GetObjectLockConfigArgs args);
  GetObjectRetenti...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectResponse`

```
  GetBucketVersioningResponse GetBucketVersioning(GetBucketVersioningArgs args);
  GetObjectResponse GetObject(GetObjectArgs args);
  GetObjectLockCon...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectRetention`

```
  GetObjectLockConfigResponse GetObjectLockConfig(GetObjectLockConfigArgs args);
  GetObjectRetentionResponse GetObjectRetention(GetObjectRetentionArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectRetentionArgs`

```
  GetObjectLockConfigResponse GetObjectLockConfig(GetObjectLockConfigArgs args);
  GetObjectRetentionResponse GetObjectRetention(GetObjectRetentionArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectRetentionResponse`

```
  GetObjectLockConfigResponse GetObjectLockConfig(GetObjectLockConfigArgs args);
  GetObjectRetentionResponse GetObjectRetention(GetObjectRetentionArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectTags`

```
  GetObjectRetentionResponse GetObjectRetention(GetObjectRetentionArgs args);
  GetObjectTagsResponse GetObjectTags(GetObjectTagsArgs args);
  GetPres...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectTagsArgs`

```
  GetObjectRetentionResponse GetObjectRetention(GetObjectRetentionArgs args);
  GetObjectTagsResponse GetObjectTags(GetObjectTagsArgs args);
  GetPres...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectTagsResponse`

```
  GetObjectRetentionResponse GetObjectRetention(GetObjectRetentionArgs args);
  GetObjectTagsResponse GetObjectTags(GetObjectTagsArgs args);
  GetPres...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetObjectW`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetPresignedObjectUrl`

```
  GetObjectTagsResponse GetObjectTags(GetObjectTagsArgs args);
  GetPresignedObjectUrlResponse GetPresignedObjectUrl(
      GetPresignedObjectUrlArgs ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetPresignedObjectUrlArgs`

```
  GetPresignedObjectUrlResponse GetPresignedObjectUrl(
      GetPresignedObjectUrlArgs args);
  GetPresignedPostFormDataResponse GetPresignedPostFormD...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetPresignedObjectUrlResponse`

```
  GetObjectTagsResponse GetObjectTags(GetObjectTagsArgs args);
  GetPresignedObjectUrlResponse GetPresignedObjectUrl(
      GetPresignedObjectUrlArgs ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetPresignedPostFormData`

```
      GetPresignedObjectUrlArgs args);
  GetPresignedPostFormDataResponse GetPresignedPostFormData(PostPolicy policy);
  IsObjectLegalHoldEnabledRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetPresignedPostFormDataResponse`

```
      GetPresignedObjectUrlArgs args);
  GetPresignedPostFormDataResponse GetPresignedPostFormData(PostPolicy policy);
  IsObjectLegalHoldEnabledRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetRegion`

```
  Response Execute(Request& req);
  GetRegionResponse GetRegion(const std::string& bucket_name,
                              const std::string& regio...
```

[↑ Back to docs](baseclient_h_docs.md)

### `GetRegionResponse`

```
  Response Execute(Request& req);
  GetRegionResponse GetRegion(const std::string& bucket_name,
                              const std::string& regio...
```

[↑ Back to docs](baseclient_h_docs.md)

### `get`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_h_docs.md)


## H

### `HandleRedirectResponse`

```

  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
```

[↑ Back to docs](baseclient_h_docs.md)

### `headers`

```
                              int status_code, http::Method method,
                              const utils::Multimap& headers,
                    ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](baseclient_h_docs.md)

### `IgnoreCertCheck`

```

  void IgnoreCertCheck(bool flag) { ignore_cert_check_ = flag; }

```

[↑ Back to docs](baseclient_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `IsObjectLegalHoldEnabled`

```
  GetPresignedPostFormDataResponse GetPresignedPostFormData(PostPolicy policy);
  IsObjectLegalHoldEnabledResponse IsObjectLegalHoldEnabled(
      IsO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `IsObjectLegalHoldEnabledArgs`

```
  IsObjectLegalHoldEnabledResponse IsObjectLegalHoldEnabled(
      IsObjectLegalHoldEnabledArgs args);
  ListBucketsResponse ListBuckets(ListBucketsAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `IsObjectLegalHoldEnabledResponse`

```
  GetPresignedPostFormDataResponse GetPresignedPostFormData(PostPolicy policy);
  IsObjectLegalHoldEnabledResponse IsObjectLegalHoldEnabled(
      IsO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_BASECLIENT_H_INCLUDED
#define MINIO_CPP_BASECLIENT_H_INCLUDED
```

[↑ Back to docs](baseclient_h_docs.md)

### `ignore_cert_check_`

```
  bool debug_ = false;
  bool ignore_cert_check_ = false;
  std::string ssl_cert_file_;
```

[↑ Back to docs](baseclient_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)

### `include`

```

#include <map>
#include <string>
```

[↑ Back to docs](baseclient_h_docs.md)

### `inline`

```
  // didn't. This fixes the issue by providing both functions `GetObject()` can
  // expand to as inline wrappers.
#if defined(_WIN32)
```

[↑ Back to docs](baseclient_h_docs.md)

### `int`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix);

```

[↑ Back to docs](baseclient_h_docs.md)

### `issue`

```
  // in case that one compilation unit used `GetObject()` macro and other
  // didn't. This fixes the issue by providing both functions `GetObject()` ...
```

[↑ Back to docs](baseclient_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListBuckets`

```
      IsObjectLegalHoldEnabledArgs args);
  ListBucketsResponse ListBuckets(ListBucketsArgs args);
  ListBucketsResponse ListBuckets();
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListBucketsArgs`

```
      IsObjectLegalHoldEnabledArgs args);
  ListBucketsResponse ListBuckets(ListBucketsArgs args);
  ListBucketsResponse ListBuckets();
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListBucketsResponse`

```
      IsObjectLegalHoldEnabledArgs args);
  ListBucketsResponse ListBuckets(ListBucketsArgs args);
  ListBucketsResponse ListBuckets();
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectVersions`

```
  ListObjectsResponse ListObjectsV2(ListObjectsV2Args args);
  ListObjectsResponse ListObjectVersions(ListObjectVersionsArgs args);
  MakeBucketRespon...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectVersionsArgs`

```
  ListObjectsResponse ListObjectsV2(ListObjectsV2Args args);
  ListObjectsResponse ListObjectVersions(ListObjectVersionsArgs args);
  MakeBucketRespon...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectsResponse`

```
      ListenBucketNotificationArgs args);
  ListObjectsResponse ListObjectsV1(ListObjectsV1Args args);
  ListObjectsResponse ListObjectsV2(ListObjects...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectsV1`

```
      ListenBucketNotificationArgs args);
  ListObjectsResponse ListObjectsV1(ListObjectsV1Args args);
  ListObjectsResponse ListObjectsV2(ListObjects...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectsV1Args`

```
      ListenBucketNotificationArgs args);
  ListObjectsResponse ListObjectsV1(ListObjectsV1Args args);
  ListObjectsResponse ListObjectsV2(ListObjects...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectsV2`

```
  ListObjectsResponse ListObjectsV1(ListObjectsV1Args args);
  ListObjectsResponse ListObjectsV2(ListObjectsV2Args args);
  ListObjectsResponse ListOb...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListObjectsV2Args`

```
  ListObjectsResponse ListObjectsV1(ListObjectsV1Args args);
  ListObjectsResponse ListObjectsV2(ListObjectsV2Args args);
  ListObjectsResponse ListOb...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListenBucketNotification`

```
  ListBucketsResponse ListBuckets();
  ListenBucketNotificationResponse ListenBucketNotification(
      ListenBucketNotificationArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListenBucketNotificationArgs`

```
  ListenBucketNotificationResponse ListenBucketNotification(
      ListenBucketNotificationArgs args);
  ListObjectsResponse ListObjectsV1(ListObjects...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ListenBucketNotificationResponse`

```
  ListBucketsResponse ListBuckets();
  ListenBucketNotificationResponse ListenBucketNotification(
      ListenBucketNotificationArgs args);
```

[↑ Back to docs](baseclient_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `link`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)


## M

### `MINIO_CPP_BASECLIENT_H_INCLUDED`

```

#ifndef MINIO_CPP_BASECLIENT_H_INCLUDED
#define MINIO_CPP_BASECLIENT_H_INCLUDED
```

[↑ Back to docs](baseclient_h_docs.md)

### `MINIO_CPP_GET_OBJECT_DEFINED`

```
#undef GetObject
#define MINIO_CPP_GET_OBJECT_DEFINED
#endif
```

[↑ Back to docs](baseclient_h_docs.md)

### `MakeBucket`

```
  ListObjectsResponse ListObjectVersions(ListObjectVersionsArgs args);
  MakeBucketResponse MakeBucket(MakeBucketArgs args);
  PutObjectResponse PutOb...
```

[↑ Back to docs](baseclient_h_docs.md)

### `MakeBucketArgs`

```
  ListObjectsResponse ListObjectVersions(ListObjectVersionsArgs args);
  MakeBucketResponse MakeBucket(MakeBucketArgs args);
  PutObjectResponse PutOb...
```

[↑ Back to docs](baseclient_h_docs.md)

### `MakeBucketResponse`

```
  ListObjectsResponse ListObjectVersions(ListObjectVersionsArgs args);
  MakeBucketResponse MakeBucket(MakeBucketArgs args);
  PutObjectResponse PutOb...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Method`

```
  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
           ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `Multimap`

```

utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
```

[↑ Back to docs](baseclient_h_docs.md)

### `macro`

```
#if defined(_WIN32) && defined(GetObject)
#pragma push_macro("GetObject")
#undef GetObject
```

[↑ Back to docs](baseclient_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](baseclient_h_docs.md)

### `max_keys`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix);

```

[↑ Back to docs](baseclient_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `means`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `message`

```

  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
```

[↑ Back to docs](baseclient_h_docs.md)

### `method`

```
  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
           ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `minio`

```

namespace minio::s3 {

```

[↑ Back to docs](baseclient_h_docs.md)

### `move`

```
  void SetSslCertFile(std::string ssl_cert_file) {
    ssl_cert_file_ = std::move(ssl_cert_file);
  }
```

[↑ Back to docs](baseclient_h_docs.md)


## N

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](baseclient_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `nullptr`

```
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
  std::map<std::string, std::string> region_map_;
```

[↑ Back to docs](baseclient_h_docs.md)


## O

### `object_name`

```
                            http::Method method, const std::string& bucket_name,
                            const std::string& object_name);
  Respon...
```

[↑ Back to docs](baseclient_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `one`

```
  // `GetObjectA()` or `GetObjectW()`. This means that users can get link errors
  // in case that one compilation unit used `GetObject()` macro and o...
```

[↑ Back to docs](baseclient_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `other`

```
  // `GetObjectA()` or `GetObjectW()`. This means that users can get link errors
  // in case that one compilation unit used `GetObject()` macro and o...
```

[↑ Back to docs](baseclient_h_docs.md)


## P

### `PostPolicy`

```
      GetPresignedObjectUrlArgs args);
  GetPresignedPostFormDataResponse GetPresignedPostFormData(PostPolicy policy);
  IsObjectLegalHoldEnabledRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Provider`

```
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
  std::map<std::string, std::string> region_map_;
```

[↑ Back to docs](baseclient_h_docs.md)

### `PutObject`

```
  MakeBucketResponse MakeBucket(MakeBucketArgs args);
  PutObjectResponse PutObject(PutObjectApiArgs args);
  RemoveBucketResponse RemoveBucket(Remove...
```

[↑ Back to docs](baseclient_h_docs.md)

### `PutObjectApiArgs`

```
  MakeBucketResponse MakeBucket(MakeBucketArgs args);
  PutObjectResponse PutObject(PutObjectApiArgs args);
  RemoveBucketResponse RemoveBucket(Remove...
```

[↑ Back to docs](baseclient_h_docs.md)

### `PutObjectResponse`

```
  MakeBucketResponse MakeBucket(MakeBucketArgs args);
  PutObjectResponse PutObject(PutObjectApiArgs args);
  RemoveBucketResponse RemoveBucket(Remove...
```

[↑ Back to docs](baseclient_h_docs.md)

### `perform`

```
/**
 * Base client to perform S3 APIs.
 */
```

[↑ Back to docs](baseclient_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `policy`

```
      GetPresignedObjectUrlArgs args);
  GetPresignedPostFormDataResponse GetPresignedPostFormData(PostPolicy policy);
  IsObjectLegalHoldEnabledRespo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `pop_macro`

```
#undef MINIO_CPP_GET_OBJECT_DEFINED
#pragma pop_macro("GetObject")
#endif
```

[↑ Back to docs](baseclient_h_docs.md)

### `pragma`

```
#if defined(_WIN32) && defined(GetObject)
#pragma push_macro("GetObject")
#undef GetObject
```

[↑ Back to docs](baseclient_h_docs.md)

### `prefix`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix);

```

[↑ Back to docs](baseclient_h_docs.md)

### `protected`

```
class BaseClient {
 protected:
  BaseUrl base_url_;
```

[↑ Back to docs](baseclient_h_docs.md)

### `provider`

```
#include "http.h"
#include "providers.h"
#include "request.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `provider_`

```
  BaseUrl base_url_;
  creds::Provider* const provider_ = nullptr;
  std::map<std::string, std::string> region_map_;
```

[↑ Back to docs](baseclient_h_docs.md)

### `providers`

```
#include "http.h"
#include "providers.h"
#include "request.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `providing`

```
  // in case that one compilation unit used `GetObject()` macro and other
  // didn't. This fixes the issue by providing both functions `GetObject()` ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `public`

```

 public:
  explicit BaseClient(BaseUrl base_url,
```

[↑ Back to docs](baseclient_h_docs.md)

### `push_macro`

```
#if defined(_WIN32) && defined(GetObject)
#pragma push_macro("GetObject")
#undef GetObject
```

[↑ Back to docs](baseclient_h_docs.md)


## R

### `RemoveBucket`

```
  PutObjectResponse PutObject(PutObjectApiArgs args);
  RemoveBucketResponse RemoveBucket(RemoveBucketArgs args);
  RemoveObjectResponse RemoveObject(...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveBucketArgs`

```
  PutObjectResponse PutObject(PutObjectApiArgs args);
  RemoveBucketResponse RemoveBucket(RemoveBucketArgs args);
  RemoveObjectResponse RemoveObject(...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveBucketResponse`

```
  PutObjectResponse PutObject(PutObjectApiArgs args);
  RemoveBucketResponse RemoveBucket(RemoveBucketArgs args);
  RemoveObjectResponse RemoveObject(...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveObject`

```
  RemoveBucketResponse RemoveBucket(RemoveBucketArgs args);
  RemoveObjectResponse RemoveObject(RemoveObjectArgs args);
  RemoveObjectsResponse Remove...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveObjectArgs`

```
  RemoveBucketResponse RemoveBucket(RemoveBucketArgs args);
  RemoveObjectResponse RemoveObject(RemoveObjectArgs args);
  RemoveObjectsResponse Remove...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveObjectResponse`

```
  RemoveBucketResponse RemoveBucket(RemoveBucketArgs args);
  RemoveObjectResponse RemoveObject(RemoveObjectArgs args);
  RemoveObjectsResponse Remove...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveObjects`

```
  RemoveObjectResponse RemoveObject(RemoveObjectArgs args);
  RemoveObjectsResponse RemoveObjects(RemoveObjectsApiArgs args);
  SetBucketEncryptionRes...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveObjectsApiArgs`

```
  RemoveObjectResponse RemoveObject(RemoveObjectArgs args);
  RemoveObjectsResponse RemoveObjects(RemoveObjectsApiArgs args);
  SetBucketEncryptionRes...
```

[↑ Back to docs](baseclient_h_docs.md)

### `RemoveObjectsResponse`

```
  RemoveObjectResponse RemoveObject(RemoveObjectArgs args);
  RemoveObjectsResponse RemoveObjects(RemoveObjectsApiArgs args);
  SetBucketEncryptionRes...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Request`

```
                            const std::string& object_name);
  Response execute(Request& req);
  Response Execute(Request& req);
```

[↑ Back to docs](baseclient_h_docs.md)

### `Response`

```

  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
```

[↑ Back to docs](baseclient_h_docs.md)

### `region`

```
  creds::Provider* const provider_ = nullptr;
  std::map<std::string, std::string> region_map_;
  bool debug_ = false;
```

[↑ Back to docs](baseclient_h_docs.md)

### `region_map_`

```
  creds::Provider* const provider_ = nullptr;
  std::map<std::string, std::string> region_map_;
  bool debug_ = false;
```

[↑ Back to docs](baseclient_h_docs.md)

### `req`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `request`

```
#include "providers.h"
#include "request.h"
#include "response.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `resource`

```
                              bool retry = false);
  Response GetErrorResponse(http::Response resp, std::string_view resource,
                       ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `resp`

```
#include "request.h"
#include "response.h"
#include "utils.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `response`

```
#include "request.h"
#include "response.h"
#include "utils.h"
```

[↑ Back to docs](baseclient_h_docs.md)

### `retry`

```
                              const std::string& bucket_name,
                              bool retry = false);
  Response GetErrorResponse(http::Res...
```

[↑ Back to docs](baseclient_h_docs.md)

### `return`

```
  inline GetObjectResponse GetObjectA(const GetObjectArgs& args) {
    return GetObject(args);
  }
```

[↑ Back to docs](baseclient_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](baseclient_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SelectObjectContent`

```
  SetObjectTagsResponse SetObjectTags(SetObjectTagsArgs args);
  SelectObjectContentResponse SelectObjectContent(SelectObjectContentArgs args);
  Stat...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SelectObjectContentArgs`

```
  SetObjectTagsResponse SetObjectTags(SetObjectTagsArgs args);
  SelectObjectContentResponse SelectObjectContent(SelectObjectContentArgs args);
  Stat...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SelectObjectContentResponse`

```
  SetObjectTagsResponse SetObjectTags(SetObjectTagsArgs args);
  SelectObjectContentResponse SelectObjectContent(SelectObjectContentArgs args);
  Stat...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetAppInfo`

```

  error::Error SetAppInfo(std::string_view app_name,
                          std::string_view app_version);
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketEncryption`

```
  RemoveObjectsResponse RemoveObjects(RemoveObjectsApiArgs args);
  SetBucketEncryptionResponse SetBucketEncryption(SetBucketEncryptionArgs args);
  S...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketEncryptionArgs`

```
  RemoveObjectsResponse RemoveObjects(RemoveObjectsApiArgs args);
  SetBucketEncryptionResponse SetBucketEncryption(SetBucketEncryptionArgs args);
  S...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketEncryptionResponse`

```
  RemoveObjectsResponse RemoveObjects(RemoveObjectsApiArgs args);
  SetBucketEncryptionResponse SetBucketEncryption(SetBucketEncryptionArgs args);
  S...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketLifecycle`

```
  SetBucketEncryptionResponse SetBucketEncryption(SetBucketEncryptionArgs args);
  SetBucketLifecycleResponse SetBucketLifecycle(SetBucketLifecycleArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketLifecycleArgs`

```
  SetBucketEncryptionResponse SetBucketEncryption(SetBucketEncryptionArgs args);
  SetBucketLifecycleResponse SetBucketLifecycle(SetBucketLifecycleArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketLifecycleResponse`

```
  SetBucketEncryptionResponse SetBucketEncryption(SetBucketEncryptionArgs args);
  SetBucketLifecycleResponse SetBucketLifecycle(SetBucketLifecycleArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketNotification`

```
  SetBucketLifecycleResponse SetBucketLifecycle(SetBucketLifecycleArgs args);
  SetBucketNotificationResponse SetBucketNotification(
      SetBucketNo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketNotificationArgs`

```
  SetBucketNotificationResponse SetBucketNotification(
      SetBucketNotificationArgs args);
  SetBucketPolicyResponse SetBucketPolicy(SetBucketPolic...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketNotificationResponse`

```
  SetBucketLifecycleResponse SetBucketLifecycle(SetBucketLifecycleArgs args);
  SetBucketNotificationResponse SetBucketNotification(
      SetBucketNo...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketPolicy`

```
      SetBucketNotificationArgs args);
  SetBucketPolicyResponse SetBucketPolicy(SetBucketPolicyArgs args);
  SetBucketReplicationResponse SetBucketRe...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketPolicyArgs`

```
      SetBucketNotificationArgs args);
  SetBucketPolicyResponse SetBucketPolicy(SetBucketPolicyArgs args);
  SetBucketReplicationResponse SetBucketRe...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketPolicyResponse`

```
      SetBucketNotificationArgs args);
  SetBucketPolicyResponse SetBucketPolicy(SetBucketPolicyArgs args);
  SetBucketReplicationResponse SetBucketRe...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketReplication`

```
  SetBucketPolicyResponse SetBucketPolicy(SetBucketPolicyArgs args);
  SetBucketReplicationResponse SetBucketReplication(
      SetBucketReplicationAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketReplicationArgs`

```
  SetBucketReplicationResponse SetBucketReplication(
      SetBucketReplicationArgs args);
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs arg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketReplicationResponse`

```
  SetBucketPolicyResponse SetBucketPolicy(SetBucketPolicyArgs args);
  SetBucketReplicationResponse SetBucketReplication(
      SetBucketReplicationAr...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketTags`

```
      SetBucketReplicationArgs args);
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs args);
  SetBucketVersioningResponse SetBucketVersioning...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketTagsArgs`

```
      SetBucketReplicationArgs args);
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs args);
  SetBucketVersioningResponse SetBucketVersioning...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketTagsResponse`

```
      SetBucketReplicationArgs args);
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs args);
  SetBucketVersioningResponse SetBucketVersioning...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketVersioning`

```
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs args);
  SetBucketVersioningResponse SetBucketVersioning(SetBucketVersioningArgs args);
  SetO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketVersioningArgs`

```
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs args);
  SetBucketVersioningResponse SetBucketVersioning(SetBucketVersioningArgs args);
  SetO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetBucketVersioningResponse`

```
  SetBucketTagsResponse SetBucketTags(SetBucketTagsArgs args);
  SetBucketVersioningResponse SetBucketVersioning(SetBucketVersioningArgs args);
  SetO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectLockConfig`

```
  SetBucketVersioningResponse SetBucketVersioning(SetBucketVersioningArgs args);
  SetObjectLockConfigResponse SetObjectLockConfig(SetObjectLockConfig...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectLockConfigArgs`

```
  SetBucketVersioningResponse SetBucketVersioning(SetBucketVersioningArgs args);
  SetObjectLockConfigResponse SetObjectLockConfig(SetObjectLockConfig...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectLockConfigResponse`

```
  SetBucketVersioningResponse SetBucketVersioning(SetBucketVersioningArgs args);
  SetObjectLockConfigResponse SetObjectLockConfig(SetObjectLockConfig...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectRetention`

```
  SetObjectLockConfigResponse SetObjectLockConfig(SetObjectLockConfigArgs args);
  SetObjectRetentionResponse SetObjectRetention(SetObjectRetentionArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectRetentionArgs`

```
  SetObjectLockConfigResponse SetObjectLockConfig(SetObjectLockConfigArgs args);
  SetObjectRetentionResponse SetObjectRetention(SetObjectRetentionArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectRetentionResponse`

```
  SetObjectLockConfigResponse SetObjectLockConfig(SetObjectLockConfigArgs args);
  SetObjectRetentionResponse SetObjectRetention(SetObjectRetentionArg...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectTags`

```
  SetObjectRetentionResponse SetObjectRetention(SetObjectRetentionArgs args);
  SetObjectTagsResponse SetObjectTags(SetObjectTagsArgs args);
  SelectO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectTagsArgs`

```
  SetObjectRetentionResponse SetObjectRetention(SetObjectRetentionArgs args);
  SetObjectTagsResponse SetObjectTags(SetObjectTagsArgs args);
  SelectO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetObjectTagsResponse`

```
  SetObjectRetentionResponse SetObjectRetention(SetObjectRetentionArgs args);
  SetObjectTagsResponse SetObjectTags(SetObjectTagsArgs args);
  SelectO...
```

[↑ Back to docs](baseclient_h_docs.md)

### `SetSslCertFile`

```

  void SetSslCertFile(std::string ssl_cert_file) {
    ssl_cert_file_ = std::move(ssl_cert_file);
```

[↑ Back to docs](baseclient_h_docs.md)

### `StatObject`

```
  SelectObjectContentResponse SelectObjectContent(SelectObjectContentArgs args);
  StatObjectResponse StatObject(StatObjectArgs args);
  UploadPartRes...
```

[↑ Back to docs](baseclient_h_docs.md)

### `StatObjectArgs`

```
  SelectObjectContentResponse SelectObjectContent(SelectObjectContentArgs args);
  StatObjectResponse StatObject(StatObjectArgs args);
  UploadPartRes...
```

[↑ Back to docs](baseclient_h_docs.md)

### `StatObjectResponse`

```
  SelectObjectContentResponse SelectObjectContent(SelectObjectContentArgs args);
  StatObjectResponse StatObject(StatObjectArgs args);
  UploadPartRes...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `ssl_cert_file`

```
  bool ignore_cert_check_ = false;
  std::string ssl_cert_file_;
  std::string user_agent_ = DEFAULT_USER_AGENT;
```

[↑ Back to docs](baseclient_h_docs.md)

### `ssl_cert_file_`

```
  bool ignore_cert_check_ = false;
  std::string ssl_cert_file_;
  std::string user_agent_ = DEFAULT_USER_AGENT;
```

[↑ Back to docs](baseclient_h_docs.md)

### `status_code`

```
  void HandleRedirectResponse(std::string& code, std::string& message,
                              int status_code, http::Method method,
           ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `std`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <type_traits>
```

[↑ Back to docs](baseclient_h_docs.md)

### `string_view`

```

  error::Error SetAppInfo(std::string_view app_name,
                          std::string_view app_version);
```

[↑ Back to docs](baseclient_h_docs.md)


## T

### `This`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `that`

```
  //
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can ...
```

[↑ Back to docs](baseclient_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](baseclient_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `UploadPart`

```
  StatObjectResponse StatObject(StatObjectArgs args);
  UploadPartResponse UploadPart(UploadPartArgs args);
  UploadPartCopyResponse UploadPartCopy(Up...
```

[↑ Back to docs](baseclient_h_docs.md)

### `UploadPartArgs`

```
  StatObjectResponse StatObject(StatObjectArgs args);
  UploadPartResponse UploadPart(UploadPartArgs args);
  UploadPartCopyResponse UploadPartCopy(Up...
```

[↑ Back to docs](baseclient_h_docs.md)

### `UploadPartCopy`

```
  UploadPartResponse UploadPart(UploadPartArgs args);
  UploadPartCopyResponse UploadPartCopy(UploadPartCopyArgs args);

```

[↑ Back to docs](baseclient_h_docs.md)

### `UploadPartCopyArgs`

```
  UploadPartResponse UploadPart(UploadPartArgs args);
  UploadPartCopyResponse UploadPartCopy(UploadPartCopyArgs args);

```

[↑ Back to docs](baseclient_h_docs.md)

### `UploadPartCopyResponse`

```
  UploadPartResponse UploadPart(UploadPartArgs args);
  UploadPartCopyResponse UploadPartCopy(UploadPartCopyArgs args);

```

[↑ Back to docs](baseclient_h_docs.md)

### `UploadPartResponse`

```
  StatObjectResponse StatObject(StatObjectArgs args);
  UploadPartResponse UploadPart(UploadPartArgs args);
  UploadPartCopyResponse UploadPartCopy(Up...
```

[↑ Back to docs](baseclient_h_docs.md)

### `undef`

```
#pragma push_macro("GetObject")
#undef GetObject
#define MINIO_CPP_GET_OBJECT_DEFINED
```

[↑ Back to docs](baseclient_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_h_docs.md)

### `unit`

```
  // `GetObjectA()` or `GetObjectW()`. This means that users can get link errors
  // in case that one compilation unit used `GetObject()` macro and o...
```

[↑ Back to docs](baseclient_h_docs.md)

### `unsigned`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix);

```

[↑ Back to docs](baseclient_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `used`

```
  // `GetObjectA()` or `GetObjectW()`. This means that users can get link errors
  // in case that one compilation unit used `GetObject()` macro and o...
```

[↑ Back to docs](baseclient_h_docs.md)

### `user_agent_`

```
  std::string ssl_cert_file_;
  std::string user_agent_ = DEFAULT_USER_AGENT;

```

[↑ Back to docs](baseclient_h_docs.md)

### `users`

```
  // Windows API headers define `GetObject()` as a macro that expands to either
  // `GetObjectA()` or `GetObjectW()`. This means that users can get l...
```

[↑ Back to docs](baseclient_h_docs.md)

### `utils`

```
#include "response.h"
#include "utils.h"

```

[↑ Back to docs](baseclient_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_h_docs.md)

### `virtual`

```

  virtual ~BaseClient() = default;

```

[↑ Back to docs](baseclient_h_docs.md)

### `void`

```

  void Debug(bool flag) { debug_ = flag; }

```

[↑ Back to docs](baseclient_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_h_docs.md)

### `Windows`

```

  // Windows API fix:
  //
```

[↑ Back to docs](baseclient_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)

### `wrappers`

```
  // didn't. This fixes the issue by providing both functions `GetObject()` can
  // expand to as inline wrappers.
#if defined(_WIN32)
```

[↑ Back to docs](baseclient_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](baseclient_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
