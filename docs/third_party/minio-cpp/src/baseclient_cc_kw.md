# Keywords Index: baseclient.cc

**Source:** `third_party/minio-cpp/src/baseclient.cc`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `API`

```
    return error::make<ListenBucketNotificationResponse>(
        "ListenBucketNotification API is not supported in Amazon S3");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `AbortMultipartUpload`

```

AbortMultipartUploadResponse BaseClient::AbortMultipartUpload(
    AbortMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `AbortMultipartUploadArgs`

```
AbortMultipartUploadResponse BaseClient::AbortMultipartUpload(
    AbortMultipartUploadArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `AbortMultipartUploadResponse`

```

AbortMultipartUploadResponse BaseClient::AbortMultipartUpload(
    AbortMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Access`

```
    case 403:
      response.code = "AccessDenied";
      response.message = "Access denied";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `AccessDenied`

```
    case 403:
      response.code = "AccessDenied";
      response.message = "Access denied";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Add`

```
  utils::Multimap query_params;
  query_params.Add("delimiter", delimiter);
  query_params.Add("max-keys", std::to_string(max_keys > 0 ? max_keys : 10...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `AddAll`

```
  req.query_params.Add("uploads", "");
  req.headers.AddAll(args.headers);

```

[↑ Back to docs](baseclient_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Amz`

```
    if (!creds.session_token.empty()) {
      query_params.Add("X-Amz-Security-Token", creds.session_token);
    }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Anonymous`

```
    return error::make<GetPresignedPostFormDataResponse>(
        "Anonymous access does not require pre-signed post form-data");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Application`

```
  if (app_name.empty() || app_version.empty()) {
    return error::Error("Application name/version cannot be empty");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ApplyServerSideEncryptionByDefault`

```
  ss << "<ServerSideEncryptionConfiguration>";
  ss << "<Rule><ApplyServerSideEncryptionByDefault>";
  ss << "<SSEAlgorithm>" << args.config.sse_algor...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `access`

```
    signer::PresignV4(args.method, host, url.path, region, query_params,
                      creds.access_key, creds.secret_key, date,
             ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `access_key`

```
    signer::PresignV4(args.method, host, url.path, region, query_params,
                      creds.access_key, creds.secret_key, date,
             ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `after`

```
  }
  if (!args.start_after.empty()) {
    req.query_params.Add("start-after", args.start_after);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `against`

```
      response.message =
          "The specified method is not allowed against this resource";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `allowed`

```
      response.message =
          "The specified method is not allowed against this resource";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `amz`

```

  const std::string region = headers.GetFront("x-amz-bucket-region");

```

[↑ Back to docs](baseclient_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `api_args`

```

  PutObjectApiArgs api_args;
  api_args.extra_headers = args.extra_headers;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `app_name`

```

error::Error BaseClient::SetAppInfo(std::string_view app_name,
                                    std::string_view app_version) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `app_version`

```
error::Error BaseClient::SetAppInfo(std::string_view app_name,
                                    std::string_view app_version) {
  if (app_name.empt...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `application`

```
    for (auto& value : values) {
      if (utils::Contains(utils::ToLower(value), "application/xml")) {
        return Response::ParseXML(resp.body, r...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `args`

```

#include "miniocpp/args.h"
#include "miniocpp/config.h"
```

[↑ Back to docs](baseclient_cc_docs.md)

### `auto`

```
    std::list<std::string> values = resp.headers.Get("Content-Type");
    for (auto& value : values) {
      if (utils::Contains(utils::ToLower(value)...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `aws_domain_suffix`

```
  } else if (value == "EU") {
    if (!base_url_.aws_domain_suffix.empty()) value = "eu-west-1";
  }
```

[↑ Back to docs](baseclient_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Bad`

```
    case 400:
      code = "BadRequest";
      message = "Bad request";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BadRequest`

```
    case 400:
      code = "BadRequest";
      message = "Bad request";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BaseClient`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BaseUrl`

```

BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Bucket`

```
      } else if (bucket_name.empty()) {
        response.code = "NoSuchBucket";
        response.message = "Bucket does not exist";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BucketExists`

```

BucketExistsResponse BaseClient::BucketExists(BucketExistsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BucketExistsArgs`

```

BucketExistsResponse BaseClient::BucketExists(BucketExistsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BucketExistsResponse`

```

BucketExistsResponse BaseClient::BucketExists(BucketExistsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `BuildUrl`

```
  http::Url url;
  if (error::Error err = base_url_.BuildUrl(
          url, args.method, region, query_params, args.bucket, args.object)) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `base`

```

#include "miniocpp/baseclient.h"

```

[↑ Back to docs](baseclient_cc_docs.md)

### `base_region`

```
                                        const std::string& region) {
  std::string base_region = base_url_.region;
  if (!region.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `base_url`

```

BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `base_url_`

```
BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
  if (!base_url_) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `baseclient`

```

#include "miniocpp/baseclient.h"

```

[↑ Back to docs](baseclient_cc_docs.md)

### `bind`

```
  using namespace std::placeholders;
  req.datafunc = std::bind(&SelectHandler::DataFunction, &handler, _1);

```

[↑ Back to docs](baseclient_cc_docs.md)

### `body`

```

  if (!resp.body.empty()) {
    std::list<std::string> values = resp.headers.Get("Content-Type");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `bool`

```
                                        const std::string& bucket_name,
                                        bool retry) {
  switch (status_code) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `break`

```
      message = "Moved Permanently";
      break;
    case 307:
```

[↑ Back to docs](baseclient_cc_docs.md)

### `bucket`

```
                                        const utils::Multimap& headers,
                                        const std::string& bucket_name,
      ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `bucket_name`

```
                                        const utils::Multimap& headers,
                                        const std::string& bucket_name,
      ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `build`

```
          url, args.method, region, query_params, args.bucket, args.object)) {
    std::cerr << "failed to build url. error=" << err
              << ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `bypass`

```
  req.query_params.Add("delete", "");
  if (args.bypass_governance_mode) {
    req.headers.Add("x-amz-bypass-governance-retention", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `bypass_governance_mode`

```
  req.query_params.Add("delete", "");
  if (args.bypass_governance_mode) {
    req.headers.Add("x-amz-bypass-governance-retention", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CompleteMultipartUpload`

```

CompleteMultipartUploadResponse BaseClient::CompleteMultipartUpload(
    CompleteMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CompleteMultipartUploadArgs`

```
CompleteMultipartUploadResponse BaseClient::CompleteMultipartUpload(
    CompleteMultipartUploadArgs args) {
  if (error::Error err = args.Validate())...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CompleteMultipartUploadResponse`

```

CompleteMultipartUploadResponse BaseClient::CompleteMultipartUpload(
    CompleteMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Contains`

```
    for (auto& value : values) {
      if (utils::Contains(utils::ToLower(value), "application/xml")) {
        return Response::ParseXML(resp.body, r...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Content`

```
  if (!resp.body.empty()) {
    std::list<std::string> values = resp.headers.Get("Content-Type");
    for (auto& value : values) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CreateBucketConfiguration`

```
    std::stringstream ss;
    ss << "<CreateBucketConfiguration>" << "<LocationConstraint>" << region
       << "</LocationConstraint>" << "</CreateBu...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CreateMultipartUpload`

```

CreateMultipartUploadResponse BaseClient::CreateMultipartUpload(
    CreateMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CreateMultipartUploadArgs`

```
CreateMultipartUploadResponse BaseClient::CreateMultipartUpload(
    CreateMultipartUploadArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `CreateMultipartUploadResponse`

```

CreateMultipartUploadResponse BaseClient::CreateMultipartUpload(
    CreateMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Credentials`

```
  if (provider_ != nullptr) {
    creds::Credentials creds = provider_->Fetch();
    if (!creds.session_token.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `c_str`

```
  if (!value.empty()) {
    resp.last_modified = utils::UtcTime::FromHttpHeaderValue(value.c_str());
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `cannot`

```
  if (app_name.empty() || app_version.empty()) {
    return error::Error("Application name/version cannot be empty");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `case`

```
  switch (status_code) {
    case 301:
      code = "PermanentRedirect";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `cerr`

```
  if (!base_url_) {
    std::cerr << "valid base url must be provided; " << base_url_.Error()
              << std::endl;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `clear`

```
    default:
      code.clear();
      message.clear();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `code`

```

void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Metho...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `config`

```
#include "miniocpp/args.h"
#include "miniocpp/config.h"
#include "miniocpp/credentials.h"
```

[↑ Back to docs](baseclient_cc_docs.md)

### `conflicts`

```
        response.code = "ResourceConflict";
        response.message = "Request resource conflicts";
      }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `connection`

```
    return error::make<GetObjectResponse>(
        "SSE-C operation must be performed over a secure connection");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `const`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `contains`

```
      nlohmann::json json = nlohmann::json::parse(line);
      if (!json.contains("Records")) continue;

```

[↑ Back to docs](baseclient_cc_docs.md)

### `content`

```
                              std::to_string(resp.status_code) +
                              "; content-type: " + utils::Join(values, ","));
    res...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `continuation`

```
      args.delimiter, args.encoding_type, args.max_keys, args.prefix));
  if (!args.continuation_token.empty()) {
    req.query_params.Add("continuati...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `continuation_token`

```
      args.delimiter, args.encoding_type, args.max_keys, args.prefix));
  if (!args.continuation_token.empty()) {
    req.query_params.Add("continuati...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `continue`

```
      line = utils::Trim(line);
      if (line.empty()) continue;

```

[↑ Back to docs](baseclient_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `credentials`

```
#include "miniocpp/config.h"
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
```

[↑ Back to docs](baseclient_cc_docs.md)

### `creds`

```

BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `cstring`

```

#include <cstring>
#include <exception>
```

[↑ Back to docs](baseclient_cc_docs.md)


## D

### `DEFAULT_USER_AGENT`

```

  user_agent_ = std::string(DEFAULT_USER_AGENT) + " " + std::string(app_name) +
                "/" + std::string(app_version);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DataFunction`

```
  req.datafunc = [&func = func,
                  &data = data](http::DataFunctionArgs args) -> bool {
    data += args.datachunk;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DataFunctionArgs`

```
  req.datafunc = [&func = func,
                  &data = data](http::DataFunctionArgs args) -> bool {
    data += args.datachunk;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Days`

```

  if (rule.node().select_node("DefaultRetention/Days")) {
    text = rule.node().select_node("DefaultRetention/Days/text()");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DefaultRetention`

```
  }
  auto text = rule.node().select_node("DefaultRetention/Mode/text()");
  config.retention_mode = StringToRetentionMode(text.node().value());
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Delete`

```

  Request req(http::Method::kDelete, region, base_url_, args.extra_headers,
              args.extra_query_params);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketEncryption`

```

DeleteBucketEncryptionResponse BaseClient::DeleteBucketEncryption(
    DeleteBucketEncryptionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketEncryptionArgs`

```
DeleteBucketEncryptionResponse BaseClient::DeleteBucketEncryption(
    DeleteBucketEncryptionArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketEncryptionResponse`

```

DeleteBucketEncryptionResponse BaseClient::DeleteBucketEncryption(
    DeleteBucketEncryptionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketLifecycle`

```

DeleteBucketLifecycleResponse BaseClient::DeleteBucketLifecycle(
    DeleteBucketLifecycleArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketLifecycleArgs`

```
DeleteBucketLifecycleResponse BaseClient::DeleteBucketLifecycle(
    DeleteBucketLifecycleArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketLifecycleResponse`

```

DeleteBucketLifecycleResponse BaseClient::DeleteBucketLifecycle(
    DeleteBucketLifecycleArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketNotification`

```

DeleteBucketNotificationResponse BaseClient::DeleteBucketNotification(
    DeleteBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketNotificationArgs`

```
DeleteBucketNotificationResponse BaseClient::DeleteBucketNotification(
    DeleteBucketNotificationArgs args) {
  if (error::Error err = args.Validate...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketNotificationResponse`

```

DeleteBucketNotificationResponse BaseClient::DeleteBucketNotification(
    DeleteBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketPolicy`

```

DeleteBucketPolicyResponse BaseClient::DeleteBucketPolicy(
    DeleteBucketPolicyArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketPolicyArgs`

```
DeleteBucketPolicyResponse BaseClient::DeleteBucketPolicy(
    DeleteBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketPolicyResponse`

```

DeleteBucketPolicyResponse BaseClient::DeleteBucketPolicy(
    DeleteBucketPolicyArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketReplication`

```

DeleteBucketReplicationResponse BaseClient::DeleteBucketReplication(
    DeleteBucketReplicationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketReplicationArgs`

```
DeleteBucketReplicationResponse BaseClient::DeleteBucketReplication(
    DeleteBucketReplicationArgs args) {
  if (error::Error err = args.Validate())...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketReplicationResponse`

```

DeleteBucketReplicationResponse BaseClient::DeleteBucketReplication(
    DeleteBucketReplicationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketTags`

```

DeleteBucketTagsResponse BaseClient::DeleteBucketTags(
    DeleteBucketTagsArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketTagsArgs`

```
DeleteBucketTagsResponse BaseClient::DeleteBucketTags(
    DeleteBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteBucketTagsResponse`

```

DeleteBucketTagsResponse BaseClient::DeleteBucketTags(
    DeleteBucketTagsArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteObjectLockConfig`

```

DeleteObjectLockConfigResponse BaseClient::DeleteObjectLockConfig(
    DeleteObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteObjectLockConfigArgs`

```
DeleteObjectLockConfigResponse BaseClient::DeleteObjectLockConfig(
    DeleteObjectLockConfigArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteObjectLockConfigResponse`

```

DeleteObjectLockConfigResponse BaseClient::DeleteObjectLockConfig(
    DeleteObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteObjectTags`

```

DeleteObjectTagsResponse BaseClient::DeleteObjectTags(
    DeleteObjectTagsArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteObjectTagsArgs`

```
DeleteObjectTagsResponse BaseClient::DeleteObjectTags(
    DeleteObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DeleteObjectTagsResponse`

```

DeleteObjectTagsResponse BaseClient::DeleteObjectTags(
    DeleteObjectTagsArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DisableObjectLegalHold`

```

DisableObjectLegalHoldResponse BaseClient::DisableObjectLegalHold(
    DisableObjectLegalHoldArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DisableObjectLegalHoldArgs`

```
DisableObjectLegalHoldResponse BaseClient::DisableObjectLegalHold(
    DisableObjectLegalHoldArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `DisableObjectLegalHoldResponse`

```

DisableObjectLegalHoldResponse BaseClient::DisableObjectLegalHold(
    DisableObjectLegalHoldArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Disabled`

```
  if (args.mfa_delete) {
    ss << "<MFADelete>" << (args.mfa_delete.Get() ? "Enabled" : "Disabled")
       << "</MFADelete>";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `data`

```
    resp.headers = response.headers;
    resp.data = response.body;
    return resp;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `datachunk`

```
                  &data = data](http::DataFunctionArgs args) -> bool {
    data += args.datachunk;
    while (true) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `datafunc`

```
  }
  req.datafunc = args.datafunc;
  req.userdata = args.userdata;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `date`

```
    AbortMultipartUploadArgs args) {
  if (error::Error err = args.Validate()) {
    return AbortMultipartUploadResponse(err);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `debug`

```
  http::Request request = req.ToHttpRequest(provider_);
  request.debug = debug_;
  http::Response response = request.Execute();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `debug_`

```
  http::Request request = req.ToHttpRequest(provider_);
  request.debug = debug_;
  http::Response response = request.Execute();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `default`

```
      break;
    default:
      code.clear();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `defined`

```
// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
#undef GetObject
```

[↑ Back to docs](baseclient_cc_docs.md)

### `delete`

```
    text = root.node().select_node("MFADelete/text()");
    response.mfa_delete = (strcmp(text.node().value(), "Enabled") == 0);
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `delete_marker`

```
  value = response.headers.GetFront("x-amz-delete-marker");
  if (!value.empty()) resp.delete_marker = utils::StringToBool(value);

```

[↑ Back to docs](baseclient_cc_docs.md)

### `delimiter`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `denied`

```
      response.code = "AccessDenied";
      response.message = "Access denied";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `does`

```
        response.code = "NoSuchKey";
        response.message = "Object does not exist";
      } else if (bucket_name.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)


## E

### `ETag`

```
    ss << "<Part>" << "<PartNumber>" << part.number << "</PartNumber>"
       << "<ETag>" << "\"" << part.etag << "\"" << "</ETag>" << "</Part>";
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `EnableObjectLegalHold`

```

EnableObjectLegalHoldResponse BaseClient::EnableObjectLegalHold(
    EnableObjectLegalHoldArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `EnableObjectLegalHoldArgs`

```
EnableObjectLegalHoldResponse BaseClient::EnableObjectLegalHold(
    EnableObjectLegalHoldArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `EnableObjectLegalHoldResponse`

```

EnableObjectLegalHoldResponse BaseClient::EnableObjectLegalHold(
    EnableObjectLegalHoldArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Enabled`

```
    text = root.node().select_node("Status/text()");
    response.status = (strcmp(text.node().value(), "Enabled") == 0);
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Error`

```
  if (!base_url_) {
    std::cerr << "valid base url must be provided; " << base_url_.Error()
              << std::endl;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Execute`

```
  request.debug = debug_;
  http::Response response = request.Execute();
  if (response) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `east`

```
  if (bucket_name.empty() || provider_ == nullptr) {
    return GetRegionResponse("us-east-1");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `else`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `empty`

```
  query_params.Add("prefix", prefix);
  if (!encoding_type.empty()) query_params.Add("encoding-type", encoding_type);
  return query_params;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `enabled`

```
  if (args.object_lock) {
    req.headers.Add("x-amz-bucket-object-lock-enabled", "true");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `encoding`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `encoding_type`

```
utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `encryption`

```
  req.bucket_name = args.bucket;
  req.query_params.Add("encryption", "");

```

[↑ Back to docs](baseclient_cc_docs.md)

### `endif`

```
#undef GetObject
#endif

```

[↑ Back to docs](baseclient_cc_docs.md)

### `endl`

```
    std::cerr << "valid base url must be provided; " << base_url_.Error()
              << std::endl;
    std::terminate();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `erase`

```
  if (resp.code == "NoSuchBucket" || resp.code == "RetryHead") {
    region_map_.erase(req.bucket_name);
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `err`

```
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](baseclient_cc_docs.md)

### `error`

```
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](baseclient_cc_docs.md)

### `etag`

```
    ss << "<Part>" << "<PartNumber>" << part.number << "</PartNumber>"
       << "<ETag>" << "\"" << part.etag << "\"" << "</ETag>" << "</Part>";
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `event`

```
  req.query_params.Add("suffix", args.suffix);
  if (args.events.size() > 0) {
    for (auto& event : args.events) req.query_params.Add("events", even...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `events`

```
  req.query_params.Add("suffix", args.suffix);
  if (args.events.size() > 0) {
    for (auto& event : args.events) req.query_params.Add("events", even...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `exactly`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `exception`

```
#include <cstring>
#include <exception>
#include <functional>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `execute`

```

Response BaseClient::execute(Request& req) {
  req.user_agent = user_agent_;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `exist`

```
        response.code = "NoSuchKey";
        response.message = "Object does not exist";
      } else if (bucket_name.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `expiry_seconds`

```
                      creds.access_key, creds.secret_key, date,
                      args.expiry_seconds);
    url.query_string = query_params.ToQuer...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `extra_headers`

```

  Request req(http::Method::kDelete, region, base_url_, args.extra_headers,
              args.extra_query_params);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `extra_query_params`

```
  Request req(http::Method::kDelete, region, base_url_, args.extra_headers,
              args.extra_query_params);
  req.bucket_name = args.bucket;
```

[↑ Back to docs](baseclient_cc_docs.md)


## F

### `Fetch`

```
  if (provider_ != nullptr) {
    creds::Credentials creds = provider_->Fetch();
    if (!creds.session_token.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `FormData`

```

GetPresignedPostFormDataResponse BaseClient::GetPresignedPostFormData(
    PostPolicy policy) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `FromHttpHeaderValue`

```
  if (!value.empty()) {
    resp.last_modified = utils::UtcTime::FromHttpHeaderValue(value.c_str());
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `FromISO8601UTC`

```
  response.retain_until_date =
      utils::UtcTime::FromISO8601UTC(text.node().value());

```

[↑ Back to docs](baseclient_cc_docs.md)

### `failed`

```
      auto response =
          error::make<Response>("server failed with HTTP status code " +
                                std::to_string(resp.sta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `false`

```
  } else {
    return (resp.code == "NoSuchBucket") ? BucketExistsResponse(false)
                                         : BucketExistsResponse(resp...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `fetch`

```
  }
  if (args.fetch_owner) {
    req.query_params.Add("fetch-owner", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `fetch_owner`

```
  }
  if (args.fetch_owner) {
    req.query_params.Add("fetch-owner", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `find`

```
    while (true) {
      size_t pos = data.find('\n');
      if (pos == std::string::npos) return true;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `form`

```
    return error::make<GetObjectResponse>(
        "SSE-C operation must be performed over a secure connection");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `found`

```
        response.code = "ResourceNotFound";
        response.message = "Request resource not found";
      }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `func`

```
#include <exception>
#include <functional>
#include <iostream>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `functional`

```
#include <exception>
#include <functional>
#include <iostream>
```

[↑ Back to docs](baseclient_cc_docs.md)


## G

### `Get`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketEncryption`

```

GetBucketEncryptionResponse BaseClient::GetBucketEncryption(
    GetBucketEncryptionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketEncryptionArgs`

```
GetBucketEncryptionResponse BaseClient::GetBucketEncryption(
    GetBucketEncryptionArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketEncryptionResponse`

```

GetBucketEncryptionResponse BaseClient::GetBucketEncryption(
    GetBucketEncryptionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketLifecycle`

```

GetBucketLifecycleResponse BaseClient::GetBucketLifecycle(
    GetBucketLifecycleArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketLifecycleArgs`

```
GetBucketLifecycleResponse BaseClient::GetBucketLifecycle(
    GetBucketLifecycleArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketLifecycleResponse`

```

GetBucketLifecycleResponse BaseClient::GetBucketLifecycle(
    GetBucketLifecycleArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketNotification`

```

GetBucketNotificationResponse BaseClient::GetBucketNotification(
    GetBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketNotificationArgs`

```
GetBucketNotificationResponse BaseClient::GetBucketNotification(
    GetBucketNotificationArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketNotificationResponse`

```

GetBucketNotificationResponse BaseClient::GetBucketNotification(
    GetBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketPolicy`

```

GetBucketPolicyResponse BaseClient::GetBucketPolicy(GetBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketPolicyArgs`

```

GetBucketPolicyResponse BaseClient::GetBucketPolicy(GetBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketPolicyResponse`

```

GetBucketPolicyResponse BaseClient::GetBucketPolicy(GetBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketReplication`

```

GetBucketReplicationResponse BaseClient::GetBucketReplication(
    GetBucketReplicationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketReplicationArgs`

```
GetBucketReplicationResponse BaseClient::GetBucketReplication(
    GetBucketReplicationArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketReplicationResponse`

```

GetBucketReplicationResponse BaseClient::GetBucketReplication(
    GetBucketReplicationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketTags`

```

GetBucketTagsResponse BaseClient::GetBucketTags(GetBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketTagsArgs`

```

GetBucketTagsResponse BaseClient::GetBucketTags(GetBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketTagsResponse`

```

GetBucketTagsResponse BaseClient::GetBucketTags(GetBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketVersioning`

```

GetBucketVersioningResponse BaseClient::GetBucketVersioning(
    GetBucketVersioningArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketVersioningArgs`

```
GetBucketVersioningResponse BaseClient::GetBucketVersioning(
    GetBucketVersioningArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetBucketVersioningResponse`

```

GetBucketVersioningResponse BaseClient::GetBucketVersioning(
    GetBucketVersioningArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetCommonListObjectsQueryParams`

```

utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetErrorResponse`

```

Response BaseClient::GetErrorResponse(http::Response resp,
                                      std::string_view resource,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetFront`

```

  const std::string region = headers.GetFront("x-amz-bucket-region");

```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObject`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectArgs`

```

GetObjectResponse BaseClient::GetObject(GetObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectLockConfig`

```

GetObjectLockConfigResponse BaseClient::GetObjectLockConfig(
    GetObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectLockConfigArgs`

```
GetObjectLockConfigResponse BaseClient::GetObjectLockConfig(
    GetObjectLockConfigArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectLockConfigResponse`

```

GetObjectLockConfigResponse BaseClient::GetObjectLockConfig(
    GetObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectResponse`

```

GetObjectResponse BaseClient::GetObject(GetObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectRetention`

```

GetObjectRetentionResponse BaseClient::GetObjectRetention(
    GetObjectRetentionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectRetentionArgs`

```
GetObjectRetentionResponse BaseClient::GetObjectRetention(
    GetObjectRetentionArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectRetentionResponse`

```

GetObjectRetentionResponse BaseClient::GetObjectRetention(
    GetObjectRetentionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectTags`

```

GetObjectTagsResponse BaseClient::GetObjectTags(GetObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectTagsArgs`

```

GetObjectTagsResponse BaseClient::GetObjectTags(GetObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetObjectTagsResponse`

```

GetObjectTagsResponse BaseClient::GetObjectTags(GetObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetPresignedObjectUrl`

```

GetPresignedObjectUrlResponse BaseClient::GetPresignedObjectUrl(
    GetPresignedObjectUrlArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetPresignedObjectUrlArgs`

```
GetPresignedObjectUrlResponse BaseClient::GetPresignedObjectUrl(
    GetPresignedObjectUrlArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetPresignedObjectUrlResponse`

```

GetPresignedObjectUrlResponse BaseClient::GetPresignedObjectUrl(
    GetPresignedObjectUrlArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetPresignedPostFormData`

```

GetPresignedPostFormDataResponse BaseClient::GetPresignedPostFormData(
    PostPolicy policy) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetPresignedPostFormDataResponse`

```

GetPresignedPostFormDataResponse BaseClient::GetPresignedPostFormData(
    PostPolicy policy) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetRegion`

```

GetRegionResponse BaseClient::GetRegion(const std::string& bucket_name,
                                        const std::string& region) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `GetRegionResponse`

```

GetRegionResponse BaseClient::GetRegion(const std::string& bucket_name,
                                        const std::string& region) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `governance`

```
  req.query_params.Add("delete", "");
  if (args.bypass_governance_mode) {
    req.headers.Add("x-amz-bypass-governance-retention", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_cc_docs.md)


## H

### `HTTP`

```
      auto response =
          error::make<Response>("server failed with HTTP status code " +
                                std::to_string(resp.sta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `HandleRedirectResponse`

```

void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Metho...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Headers`

```
  req.progress_userdata = args.progress_userdata;
  if (args.ssec != nullptr) req.headers.AddAll(args.ssec->Headers());

```

[↑ Back to docs](baseclient_cc_docs.md)

### `HostHeaderValue`

```

    std::string host = url.HostHeaderValue();
    signer::PresignV4(args.method, host, url.path, region, query_params,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `handler`

```

  SelectHandler handler(args.resultfunc);
  using namespace std::placeholders;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `happen`

```
    std::cerr << "failed to build url. error=" << err
              << ". This should not happen" << std::endl;
    std::terminate();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `headers`

```
                                        int status_code, http::Method method,
                                        const utils::Multimap& headers,
...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `hold`

```
  }
  req.query_params.Add("legal-hold", "");
  req.headers.Add("Content-MD5", utils::Md5sumHash(body));
```

[↑ Back to docs](baseclient_cc_docs.md)

### `host`

```
  response.request_id = response.headers.GetFront("x-amz-request-id");
  response.host_id = response.headers.GetFront("x-amz-id-2");
  response.bucket...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `host_id`

```
  response.request_id = response.headers.GetFront("x-amz-request-id");
  response.host_id = response.headers.GetFront("x-amz-id-2");
  response.bucket...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `hpp`

```
#include <map>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `https`

```

  if (args.ssec != nullptr && !base_url_.https) {
    return error::make<GetObjectResponse>(
```

[↑ Back to docs](baseclient_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](baseclient_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `InitiateMultipartUploadResult`

```
    auto text =
        xdoc.select_node("/InitiateMultipartUploadResult/UploadId/text()");
    return CreateMultipartUploadResponse(std::string(text....
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Integer`

```
    std::string value = text.node().value();
    config.retention_duration_days = Integer(std::stoi(value));
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `IsObjectLegalHoldEnabled`

```

IsObjectLegalHoldEnabledResponse BaseClient::IsObjectLegalHoldEnabled(
    IsObjectLegalHoldEnabledArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `IsObjectLegalHoldEnabledArgs`

```
IsObjectLegalHoldEnabledResponse BaseClient::IsObjectLegalHoldEnabled(
    IsObjectLegalHoldEnabledArgs args) {
  if (error::Error err = args.Validate...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `IsObjectLegalHoldEnabledResponse`

```

IsObjectLegalHoldEnabledResponse BaseClient::IsObjectLegalHoldEnabled(
    IsObjectLegalHoldEnabledArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `IsRetentionModeValid`

```
  ss << "<ObjectLockEnabled>Enabled</ObjectLockEnabled>";
  if (IsRetentionModeValid(args.config.retention_mode)) {
    ss << "<Rule><DefaultRetention...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ignore_cert_check`

```
  req.user_agent = user_agent_;
  req.ignore_cert_check = ignore_cert_check_;
  if (!ssl_cert_file_.empty()) req.ssl_cert_file = ssl_cert_file_;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ignore_cert_check_`

```
  req.user_agent = user_agent_;
  req.ignore_cert_check = ignore_cert_check_;
  if (!ssl_cert_file_.empty()) req.ssl_cert_file = ssl_cert_file_;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `include`

```

#include "miniocpp/baseclient.h"

```

[↑ Back to docs](baseclient_cc_docs.md)

### `include_user_metadata`

```
  }
  if (args.include_user_metadata) {
    req.query_params.Add("metadata", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `int`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix) {
  utils::Multimap query_pa...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `invalid`

```
    auto response =
        error::make<Response>("invalid response received; status code: " +
                              std::to_string(resp.statu...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `iostream`

```
#include <functional>
#include <iostream>
#include <list>
```

[↑ Back to docs](baseclient_cc_docs.md)


## J

### `Join`

```
                              std::to_string(resp.status_code) +
                              "; content-type: " + utils::Join(values, ","));
    res...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `j_record`

```

      nlohmann::json j_records = json["Records"];
      std::list<NotificationRecord> records;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `j_records`

```

      nlohmann::json j_records = json["Records"];
      std::list<NotificationRecord> records;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `json`

```
#include <map>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](baseclient_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `KMSMasterKeyID`

```
  if (!args.config.kms_master_key_id.empty()) {
    ss << "<KMSMasterKeyID>" << args.config.kms_master_key_id
       << "</KMSMasterKeyID>";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Key`

```
      if (!object_name.empty()) {
        response.code = "NoSuchKey";
        response.message = "Object does not exist";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Keys`

```
  utils::Multimap user_metadata;
  std::list<std::string> keys = response.headers.Keys();
  for (auto key : keys) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `key`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix) {
  utils::Multimap query_pa...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `key_marker`

```
      args.delimiter, args.encoding_type, args.max_keys, args.prefix));
  if (!args.key_marker.empty()) {
    req.query_params.Add("key-marker", args....
```

[↑ Back to docs](baseclient_cc_docs.md)

### `keys`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix) {
  utils::Multimap query_pa...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `kms_master_key_id`

```
  ss << "<SSEAlgorithm>" << args.config.sse_algorithm << "</SSEAlgorithm>";
  if (!args.config.kms_master_key_id.empty()) {
    ss << "<KMSMasterKeyID...
```

[↑ Back to docs](baseclient_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `LegalHold`

```

DisableObjectLegalHoldResponse BaseClient::DisableObjectLegalHold(
    DisableObjectLegalHoldArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `LifecycleConfig`

```
  if (!resp) {
    if (resp.code == "NoSuchLifecycleConfiguration") {
      return GetBucketLifecycleResponse(LifecycleConfig());
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListBuckets`

```

ListBucketsResponse BaseClient::ListBuckets(ListBucketsArgs args) {
  Request req(http::Method::kGet, base_url_.region, base_url_,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListBucketsArgs`

```

ListBucketsResponse BaseClient::ListBuckets(ListBucketsArgs args) {
  Request req(http::Method::kGet, base_url_.region, base_url_,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListBucketsResponse`

```

ListBucketsResponse BaseClient::ListBuckets(ListBucketsArgs args) {
  Request req(http::Method::kGet, base_url_.region, base_url_,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectVersions`

```

ListObjectsResponse BaseClient::ListObjectVersions(
    ListObjectVersionsArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectVersionsArgs`

```
ListObjectsResponse BaseClient::ListObjectVersions(
    ListObjectVersionsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectsResponse`

```

ListObjectsResponse BaseClient::ListObjectsV1(ListObjectsV1Args args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectsV1`

```

ListObjectsResponse BaseClient::ListObjectsV1(ListObjectsV1Args args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectsV1Args`

```

ListObjectsResponse BaseClient::ListObjectsV1(ListObjectsV1Args args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectsV2`

```

ListObjectsResponse BaseClient::ListObjectsV2(ListObjectsV2Args args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListObjectsV2Args`

```

ListObjectsResponse BaseClient::ListObjectsV2(ListObjectsV2Args args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListenBucketNotification`

```

ListenBucketNotificationResponse BaseClient::ListenBucketNotification(
    ListenBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListenBucketNotificationArgs`

```
ListenBucketNotificationResponse BaseClient::ListenBucketNotification(
    ListenBucketNotificationArgs args) {
  if (error::Error err = args.Validate...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ListenBucketNotificationResponse`

```

ListenBucketNotificationResponse BaseClient::ListenBucketNotification(
    ListenBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `LocationConstraint`

```
  }
  auto text = xdoc.select_node("/LocationConstraint/text()");
  std::string value = text.node().value();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `last`

```

  value = response.headers.GetFront("last-modified");
  if (!value.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `last_modified`

```
  if (!value.empty()) {
    resp.last_modified = utils::UtcTime::FromHttpHeaderValue(value.c_str());
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `legal`

```
  }
  req.query_params.Add("legal-hold", "");
  req.headers.Add("Content-MD5", utils::Md5sumHash(body));
```

[↑ Back to docs](baseclient_cc_docs.md)

### `legal_hold`

```
  value = response.headers.GetFront("x-amz-object-lock-legal-hold");
  if (!value.empty()) resp.legal_hold = StringToLegalHold(value);

```

[↑ Back to docs](baseclient_cc_docs.md)

### `length`

```

  std::string value = response.headers.GetFront("content-length");
  if (!value.empty()) resp.size = std::stol(value);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `lifecycle`

```
  req.bucket_name = args.bucket;
  req.query_params.Add("lifecycle", "");

```

[↑ Back to docs](baseclient_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `line`

```
      if (pos == std::string::npos) return true;
      std::string line = data.substr(0, pos);
      data.erase(0, pos + 1);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `list`

```
#include <iostream>
#include <list>
#include <map>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `load_string`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(resp.data.data());
  if (!result) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `location`

```
              utils::Multimap());
  req.query_params.Add("location", "");
  req.bucket_name = bucket_name;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `lock`

```
  req.bucket_name = args.bucket;
  req.query_params.Add("object-lock", "");

```

[↑ Back to docs](baseclient_cc_docs.md)


## M

### `MD5`

```
  headers.Add("Content-Type", "application/xml");
  headers.Add("Content-MD5", utils::Md5sumHash(body));
  req.headers = headers;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `MFADelete`

```
  }
  if (!root.node().select_node("MFADelete")) {
    text = root.node().select_node("MFADelete/text()");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `MakeBucket`

```

MakeBucketResponse BaseClient::MakeBucket(MakeBucketArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `MakeBucketArgs`

```

MakeBucketResponse BaseClient::MakeBucket(MakeBucketArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `MakeBucketResponse`

```

MakeBucketResponse BaseClient::MakeBucket(MakeBucketArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Md5sumHash`

```
  headers.Add("Content-Type", "application/xml");
  headers.Add("Content-MD5", utils::Md5sumHash(body));
  req.headers = headers;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Method`

```
void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Method...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `MethodNotAllowed`

```
    case 405:
      response.code = "MethodNotAllowed";
      response.message =
```

[↑ Back to docs](baseclient_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Mode`

```
  }
  auto text = rule.node().select_node("DefaultRetention/Mode/text()");
  config.retention_mode = StringToRetentionMode(text.node().value());
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Moved`

```
      code = "PermanentRedirect";
      message = "Moved Permanently";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Multimap`

```

utils::Multimap GetCommonListObjectsQueryParams(
    const std::string& delimiter, const std::string& encoding_type,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `make`

```
  if (!resp.error.empty()) {
    return error::make<Response>(resp.error);
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `map`

```
#include <list>
#include <map>
#include <nlohmann/json.hpp>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `marker`

```
      args.delimiter, args.encoding_type, args.max_keys, args.prefix));
  if (!args.marker.empty()) {
    req.query_params.Add("marker", args.marker);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `max`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix) {
  utils::Multimap query_pa...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `max_keys`

```
    const std::string& delimiter, const std::string& encoding_type,
    unsigned int max_keys, const std::string& prefix) {
  utils::Multimap query_pa...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `message`

```

void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Metho...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `meta`

```
  }
  if (args.include_user_metadata) {
    req.query_params.Add("metadata", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `metadata`

```
  }
  if (args.include_user_metadata) {
    req.query_params.Add("metadata", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `method`

```
void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Method...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `mfa_delete`

```
    text = root.node().select_node("MFADelete/text()");
    response.mfa_delete = (strcmp(text.node().value(), "Enabled") == 0);
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `minio`

```

#include "miniocpp/baseclient.h"

```

[↑ Back to docs](baseclient_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/baseclient.h"

```

[↑ Back to docs](baseclient_cc_docs.md)

### `mode`

```
  auto text = rule.node().select_node("DefaultRetention/Mode/text()");
  config.retention_mode = StringToRetentionMode(text.node().value());

```

[↑ Back to docs](baseclient_cc_docs.md)

### `modified`

```

  value = response.headers.GetFront("last-modified");
  if (!value.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `move`

```
BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
  if (!base_url_) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `must`

```
  if (!base_url_) {
    std::cerr << "valid base url must be provided; " << base_url_.Error()
              << std::endl;
```

[↑ Back to docs](baseclient_cc_docs.md)


## N

### `NoSuchBucket`

```
      } else if (bucket_name.empty()) {
        response.code = "NoSuchBucket";
        response.message = "Bucket does not exist";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `NoSuchKey`

```
      if (!object_name.empty()) {
        response.code = "NoSuchKey";
        response.message = "Object does not exist";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `NoSuchLifecycleConfiguration`

```
  if (!resp) {
    if (resp.code == "NoSuchLifecycleConfiguration") {
      return GetBucketLifecycleResponse(LifecycleConfig());
```

[↑ Back to docs](baseclient_cc_docs.md)

### `NoSuchObjectLockConfiguration`

```
  if (!resp) {
    if (resp.code == "NoSuchObjectLockConfiguration") {
      return GetObjectRetentionResponse(response);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `NotificationConfig`

```

  NotificationConfig config;
  SetBucketNotificationArgs sbnargs(config);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `NotificationRecord`

```
      nlohmann::json j_records = json["Records"];
      std::list<NotificationRecord> records;
      for (auto& j_record : j_records) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Now`

```

    utils::UtcTime date = utils::UtcTime::Now();
    if (args.request_time) date = args.request_time;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](baseclient_cc_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](baseclient_cc_docs.md)

### `nlohmann`

```
#include <map>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `node`

```
  }
  auto text = xdoc.select_node("/LocationConstraint/text()");
  std::string value = text.node().value();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `nothing`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `notification`

```
  req.bucket_name = args.bucket;
  req.query_params.Add("notification", "");

```

[↑ Back to docs](baseclient_cc_docs.md)

### `npos`

```
      size_t pos = data.find('\n');
      if (pos == std::string::npos) return true;
      std::string line = data.substr(0, pos);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `nullptr`

```

  if (bucket_name.empty() || provider_ == nullptr) {
    return GetRegionResponse("us-east-1");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `number`

```
  for (auto& part : args.parts) {
    ss << "<Part>" << "<PartNumber>" << part.number << "</PartNumber>"
       << "<ETag>" << "\"" << part.etag << "\...
```

[↑ Back to docs](baseclient_cc_docs.md)


## O

### `OFF`

```

  std::string body = "<LegalHold><Status>OFF</Status></LegalHold>";

```

[↑ Back to docs](baseclient_cc_docs.md)

### `Object`

```

// We want exactly `minio::s3::BaseClient::GetObject()` symbol and nothing else.
#if defined(GetObject)
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ObjectAccessed`

```
    req.query_params.Add("events", "s3:ObjectRemoved:*");
    req.query_params.Add("events", "s3:ObjectAccessed:*");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ObjectCreated`

```
  } else {
    req.query_params.Add("events", "s3:ObjectCreated:*");
    req.query_params.Add("events", "s3:ObjectRemoved:*");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ObjectLockConfig`

```

DeleteObjectLockConfigResponse BaseClient::DeleteObjectLockConfig(
    DeleteObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ObjectLockConfiguration`

```

  auto rule = xdoc.select_node("/ObjectLockConfiguration/Rule");
  if (!rule) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ObjectLockEnabled`

```
  ss << "<ObjectLockConfiguration>";
  ss << "<ObjectLockEnabled>Enabled</ObjectLockEnabled>";
  if (IsRetentionModeValid(args.config.retention_mode))...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ObjectRemoved`

```
    req.query_params.Add("events", "s3:ObjectCreated:*");
    req.query_params.Add("events", "s3:ObjectRemoved:*");
    req.query_params.Add("events",...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `object`

```
                                      const std::string& bucket_name,
                                      const std::string& object_name) {
  if (!r...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `object_lock`

```
  req.bucket_name = args.bucket;
  if (args.object_lock) {
    req.headers.Add("x-amz-bucket-object-lock-enabled", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `object_name`

```
                                      const std::string& bucket_name,
                                      const std::string& object_name) {
  if (!r...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `objects`

```
  if (args.quiet) ss << "<Quiet>true</Quiet>";
  for (auto& object : args.objects) {
    ss << "<Object>";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `octet`

```
  if (!args.headers.Contains("Content-Type")) {
    args.headers.Add("Content-Type", "application/octet-stream");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `once`

```

  // Retry only once on RetryHead error.
  resp = execute(req);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `only`

```

  // Retry only once on RetryHead error.
  resp = execute(req);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `operation`

```
    return error::make<GetObjectResponse>(
        "SSE-C operation must be performed over a secure connection");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ostream`

```
#include <functional>
#include <iostream>
#include <list>
```

[↑ Back to docs](baseclient_cc_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `owner`

```
  }
  if (args.fetch_owner) {
    req.query_params.Add("fetch-owner", "true");
```

[↑ Back to docs](baseclient_cc_docs.md)


## P

### `ParseJSON`

```
      for (auto& j_record : j_records) {
        records.push_back(NotificationRecord::ParseJSON(j_record));
      }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ParseXML`

```
      if (utils::Contains(utils::ToLower(value), "application/xml")) {
        return Response::ParseXML(resp.body, resp.status_code, resp.headers);
 ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Part`

```
  for (auto& part : args.parts) {
    ss << "<Part>" << "<PartNumber>" << part.number << "</PartNumber>"
       << "<ETag>" << "\"" << part.etag << "\...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PartNumber`

```
  for (auto& part : args.parts) {
    ss << "<Part>" << "<PartNumber>" << part.number << "</PartNumber>"
       << "<ETag>" << "\"" << part.etag << "\...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PermanentRedirect`

```
    case 301:
      code = "PermanentRedirect";
      message = "Moved Permanently";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Permanently`

```
      code = "PermanentRedirect";
      message = "Moved Permanently";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PostPolicy`

```
GetPresignedPostFormDataResponse BaseClient::GetPresignedPostFormData(
    PostPolicy policy) {
  if (!policy) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PresignV4`

```
    std::string host = url.HostHeaderValue();
    signer::PresignV4(args.method, host, url.path, region, query_params,
                      creds.acc...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Provider`

```

BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PutObject`

```

PutObjectResponse BaseClient::PutObject(PutObjectApiArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PutObjectApiArgs`

```

PutObjectResponse BaseClient::PutObject(PutObjectApiArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `PutObjectResponse`

```

PutObjectResponse BaseClient::PutObject(PutObjectApiArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `parse`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(resp.data.data());
  if (!result) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `part`

```

AbortMultipartUploadResponse BaseClient::AbortMultipartUpload(
    AbortMultipartUploadArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)


## Q

### `Quiet`

```
  ss << "<Delete>";
  if (args.quiet) ss << "<Quiet>true</Quiet>";
  for (auto& object : args.objects) {
```

[↑ Back to docs](baseclient_cc_docs.md)


## R

### `Records`

```
      nlohmann::json json = nlohmann::json::parse(line);
      if (!json.contains("Records")) continue;

```

[↑ Back to docs](baseclient_cc_docs.md)

### `Redirect`

```

void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Metho...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveBucket`

```

RemoveBucketResponse BaseClient::RemoveBucket(RemoveBucketArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveBucketArgs`

```

RemoveBucketResponse BaseClient::RemoveBucket(RemoveBucketArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveBucketResponse`

```

RemoveBucketResponse BaseClient::RemoveBucket(RemoveBucketArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveObject`

```

RemoveObjectResponse BaseClient::RemoveObject(RemoveObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveObjectArgs`

```

RemoveObjectResponse BaseClient::RemoveObject(RemoveObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveObjectResponse`

```

RemoveObjectResponse BaseClient::RemoveObject(RemoveObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveObjects`

```

RemoveObjectsResponse BaseClient::RemoveObjects(RemoveObjectsApiArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveObjectsApiArgs`

```

RemoveObjectsResponse BaseClient::RemoveObjects(RemoveObjectsApiArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RemoveObjectsResponse`

```

RemoveObjectsResponse BaseClient::RemoveObjects(RemoveObjectsApiArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ReplicationConfigurationNotFoundError`

```
  }
  if (resp.code != "ReplicationConfigurationNotFoundError") {
    return DeleteBucketReplicationResponse(resp);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Request`

```
    case 400:
      code = "BadRequest";
      message = "Bad request";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ResourceConflict`

```
      } else {
        response.code = "ResourceConflict";
        response.message = "Request resource conflicts";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ResourceNotFound`

```
      } else {
        response.code = "ResourceNotFound";
        response.message = "Request resource not found";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Response`

```

void BaseClient::HandleRedirectResponse(std::string& code, std::string& message,
                                        int status_code, http::Metho...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RetainUntilDate`

```

  text = xdoc.select_node("/Retention/RetainUntilDate/text()");
  response.retain_until_date =
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Retention`

```
  }
  auto text = rule.node().select_node("DefaultRetention/Mode/text()");
  config.retention_mode = StringToRetentionMode(text.node().value());
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RetentionModeToString`

```
    ss << "<Rule><DefaultRetention>";
    ss << "<Mode>" << RetentionModeToString(args.config.retention_mode)
       << "</Mode>";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Retry`

```
      !bucket_name.empty() && !region_map_[bucket_name].empty()) {
    code = "RetryHead";
    message.clear();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `RetryHead`

```
      !bucket_name.empty() && !region_map_[bucket_name].empty()) {
    code = "RetryHead";
    message.clear();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Rule`

```

  auto rule = xdoc.select_node("/ObjectLockConfiguration/Rule");
  if (!rule) {
```

[↑ Back to docs](baseclient_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](baseclient_cc_docs.md)

### `SSE`

```
    return error::make<GetObjectResponse>(
        "SSE-C operation must be performed over a secure connection");
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SSEAlgorithm`

```
  ss << "<Rule><ApplyServerSideEncryptionByDefault>";
  ss << "<SSEAlgorithm>" << args.config.sse_algorithm << "</SSEAlgorithm>";
  if (!args.config.k...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SUCCESS`

```
                "/" + std::string(app_version);
  return error::SUCCESS;
}
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Security`

```
    if (!creds.session_token.empty()) {
      query_params.Add("X-Amz-Security-Token", creds.session_token);
    }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SelectHandler`

```

  SelectHandler handler(args.resultfunc);
  using namespace std::placeholders;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SelectObjectContent`

```

SelectObjectContentResponse BaseClient::SelectObjectContent(
    SelectObjectContentArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SelectObjectContentArgs`

```
SelectObjectContentResponse BaseClient::SelectObjectContent(
    SelectObjectContentArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SelectObjectContentResponse`

```

SelectObjectContentResponse BaseClient::SelectObjectContent(
    SelectObjectContentArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ServerSideEncryptionConfiguration`

```
  }
  if (resp.code != "ServerSideEncryptionConfigurationNotFoundError") {
    return DeleteBucketEncryptionResponse(resp);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ServerSideEncryptionConfigurationNotFoundError`

```
  }
  if (resp.code != "ServerSideEncryptionConfigurationNotFoundError") {
    return DeleteBucketEncryptionResponse(resp);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetAppInfo`

```

error::Error BaseClient::SetAppInfo(std::string_view app_name,
                                    std::string_view app_version) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketEncryption`

```

SetBucketEncryptionResponse BaseClient::SetBucketEncryption(
    SetBucketEncryptionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketEncryptionArgs`

```
SetBucketEncryptionResponse BaseClient::SetBucketEncryption(
    SetBucketEncryptionArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketEncryptionResponse`

```

SetBucketEncryptionResponse BaseClient::SetBucketEncryption(
    SetBucketEncryptionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketLifecycle`

```

SetBucketLifecycleResponse BaseClient::SetBucketLifecycle(
    SetBucketLifecycleArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketLifecycleArgs`

```
SetBucketLifecycleResponse BaseClient::SetBucketLifecycle(
    SetBucketLifecycleArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketLifecycleResponse`

```

SetBucketLifecycleResponse BaseClient::SetBucketLifecycle(
    SetBucketLifecycleArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketNotification`

```
  NotificationConfig config;
  SetBucketNotificationArgs sbnargs(config);
  sbnargs.extra_headers = args.extra_headers;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketNotificationArgs`

```
  NotificationConfig config;
  SetBucketNotificationArgs sbnargs(config);
  sbnargs.extra_headers = args.extra_headers;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketNotificationResponse`

```

SetBucketNotificationResponse BaseClient::SetBucketNotification(
    SetBucketNotificationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketPolicy`

```

SetBucketPolicyResponse BaseClient::SetBucketPolicy(SetBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketPolicyArgs`

```

SetBucketPolicyResponse BaseClient::SetBucketPolicy(SetBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketPolicyResponse`

```

SetBucketPolicyResponse BaseClient::SetBucketPolicy(SetBucketPolicyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketReplication`

```

SetBucketReplicationResponse BaseClient::SetBucketReplication(
    SetBucketReplicationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketReplicationArgs`

```
SetBucketReplicationResponse BaseClient::SetBucketReplication(
    SetBucketReplicationArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketReplicationResponse`

```

SetBucketReplicationResponse BaseClient::SetBucketReplication(
    SetBucketReplicationArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketTags`

```

SetBucketTagsResponse BaseClient::SetBucketTags(SetBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketTagsArgs`

```

SetBucketTagsResponse BaseClient::SetBucketTags(SetBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketTagsResponse`

```

SetBucketTagsResponse BaseClient::SetBucketTags(SetBucketTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketVersioning`

```

SetBucketVersioningResponse BaseClient::SetBucketVersioning(
    SetBucketVersioningArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketVersioningArgs`

```
SetBucketVersioningResponse BaseClient::SetBucketVersioning(
    SetBucketVersioningArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetBucketVersioningResponse`

```

SetBucketVersioningResponse BaseClient::SetBucketVersioning(
    SetBucketVersioningArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectLockConfig`

```

SetObjectLockConfigResponse BaseClient::SetObjectLockConfig(
    SetObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectLockConfigArgs`

```
SetObjectLockConfigResponse BaseClient::SetObjectLockConfig(
    SetObjectLockConfigArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectLockConfigResponse`

```

SetObjectLockConfigResponse BaseClient::SetObjectLockConfig(
    SetObjectLockConfigArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectRetention`

```

SetObjectRetentionResponse BaseClient::SetObjectRetention(
    SetObjectRetentionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectRetentionArgs`

```
SetObjectRetentionResponse BaseClient::SetObjectRetention(
    SetObjectRetentionArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectRetentionResponse`

```

SetObjectRetentionResponse BaseClient::SetObjectRetention(
    SetObjectRetentionArgs args) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectTags`

```

SetObjectTagsResponse BaseClient::SetObjectTags(SetObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectTagsArgs`

```

SetObjectTagsResponse BaseClient::SetObjectTags(SetObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `SetObjectTagsResponse`

```

SetObjectTagsResponse BaseClient::SetObjectTags(SetObjectTagsArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `StartsWith`

```
  for (auto key : keys) {
    if (utils::StartsWith(key, "x-amz-meta-")) {
      std::list<std::string> values = response.headers.Get(key);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `StatObject`

```

StatObjectResponse BaseClient::StatObject(StatObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `StatObjectArgs`

```

StatObjectResponse BaseClient::StatObject(StatObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `StatObjectResponse`

```

StatObjectResponse BaseClient::StatObject(StatObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Status`

```

  std::string body = "<LegalHold><Status>OFF</Status></LegalHold>";

```

[↑ Back to docs](baseclient_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `String`

```
  auto text = rule.node().select_node("DefaultRetention/Mode/text()");
  config.retention_mode = StringToRetentionMode(text.node().value());

```

[↑ Back to docs](baseclient_cc_docs.md)

### `StringToBool`

```
  value = response.headers.GetFront("x-amz-delete-marker");
  if (!value.empty()) resp.delete_marker = utils::StringToBool(value);

```

[↑ Back to docs](baseclient_cc_docs.md)

### `StringToLegalHold`

```
  value = response.headers.GetFront("x-amz-object-lock-legal-hold");
  if (!value.empty()) resp.legal_hold = StringToLegalHold(value);

```

[↑ Back to docs](baseclient_cc_docs.md)

### `StringToRetentionMode`

```
  auto text = rule.node().select_node("DefaultRetention/Mode/text()");
  config.retention_mode = StringToRetentionMode(text.node().value());

```

[↑ Back to docs](baseclient_cc_docs.md)

### `Suspended`

```
  if (args.status) {
    ss << "<Status>" << (args.status.Get() ? "Enabled" : "Suspended")
       << "</Status>";
```

[↑ Back to docs](baseclient_cc_docs.md)


## T

### `Tag`

```
    ss << "<Part>" << "<PartNumber>" << part.number << "</PartNumber>"
       << "<ETag>" << "\"" << part.etag << "\"" << "</ETag>" << "</Part>";
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `TagSet`

```
  if (!args.tags.empty()) {
    ss << "<TagSet>";
    for (auto& [key, value] : args.tags) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Tagging`

```
  std::stringstream ss;
  ss << "<Tagging>";
  if (!args.tags.empty()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Temporary`

```
      code = "Redirect";
      message = "Temporary redirect";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `The`

```
      response.message =
          "The specified method is not allowed against this resource";
      break;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `This`

```
    std::cerr << "failed to build url. error=" << err
              << ". This should not happen" << std::endl;
    std::terminate();
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ToHttpRequest`

```
  if (!ssl_cert_file_.empty()) req.ssl_cert_file = ssl_cert_file_;
  http::Request request = req.ToHttpRequest(provider_);
  request.debug = debug_;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ToISO8601UTC`

```
     << "</Mode>" << "<RetainUntilDate>"
     << args.retain_until_date.ToISO8601UTC() << "</RetainUntilDate>"
     << "</Retention>";
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ToLower`

```
    for (auto& value : values) {
      if (utils::Contains(utils::ToLower(value), "application/xml")) {
        return Response::ParseXML(resp.body, r...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ToQueryString`

```
                      args.expiry_seconds);
    url.query_string = query_params.ToQueryString();
  }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `ToXML`

```
  req.query_params.Add("select-type", "2");
  std::string body = args.request.ToXML();
  req.headers.Add("Content-MD5", utils::Md5sumHash(body));
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Token`

```
    if (!creds.session_token.empty()) {
      query_params.Add("X-Amz-Security-Token", creds.session_token);
    }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Trim`

```
      data.erase(0, pos + 1);
      line = utils::Trim(line);
      if (line.empty()) continue;
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Type`

```
  if (!resp.body.empty()) {
    std::list<std::string> values = resp.headers.Get("Content-Type");
    for (auto& value : values) {
```

[↑ Back to docs](baseclient_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadId`

```
    auto text =
        xdoc.select_node("/InitiateMultipartUploadResult/UploadId/text()");
    return CreateMultipartUploadResponse(std::string(text....
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadPart`

```

UploadPartResponse BaseClient::UploadPart(UploadPartArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadPartArgs`

```

UploadPartResponse BaseClient::UploadPart(UploadPartArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadPartCopy`

```

UploadPartCopyResponse BaseClient::UploadPartCopy(UploadPartCopyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadPartCopyArgs`

```

UploadPartCopyResponse BaseClient::UploadPartCopy(UploadPartCopyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadPartCopyResponse`

```

UploadPartCopyResponse BaseClient::UploadPartCopy(UploadPartCopyArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UploadPartResponse`

```

UploadPartResponse BaseClient::UploadPart(UploadPartArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Url`

```

BaseClient::BaseClient(BaseUrl base_url, creds::Provider* provider)
    : base_url_(std::move(base_url)), provider_(provider) {
```

[↑ Back to docs](baseclient_cc_docs.md)

### `UtcTime`

```
  response.retain_until_date =
      utils::UtcTime::FromISO8601UTC(text.node().value());

```

[↑ Back to docs](baseclient_cc_docs.md)


## V

### `Validate`

```
    AbortMultipartUploadArgs args) {
  if (error::Error err = args.Validate()) {
    return AbortMultipartUploadResponse(err);
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Value`

```

    std::string host = url.HostHeaderValue();
    signer::PresignV4(args.method, host, url.path, region, query_params,
```

[↑ Back to docs](baseclient_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](baseclient_cc_docs.md)

### `VersionId`

```
    if (!object.version_id.empty()) {
      ss << "<VersionId>" << object.version_id << "</VersionId>";
    }
```

[↑ Back to docs](baseclient_cc_docs.md)

### `VersioningConfiguration`

```

  auto root = xdoc.select_node("/VersioningConfiguration");

```

[↑ Back to docs](baseclient_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](baseclient_cc_docs.md)


## X

### `XML`

```
      if (utils::Contains(utils::ToLower(value), "application/xml")) {
        return Response::ParseXML(resp.body, resp.status_code, resp.headers);
 ...
```

[↑ Back to docs](baseclient_cc_docs.md)


## Y

### `Years`

```

  if (rule.node().select_node("DefaultRetention/Years")) {
    text = rule.node().select_node("DefaultRetention/Years/text()");
```

[↑ Back to docs](baseclient_cc_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](baseclient_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
