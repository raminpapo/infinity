# Keywords Index: args.cc

**Source:** `third_party/minio-cpp/src/args.cc`
**Total Keywords:** 363

---


## A

### `ABORT`

```
  if (object_size_ == -1) {
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation....
```

[↑ Back to docs](args_cc_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `AbortMultipartUploadArgs`

```

error::Error AbortMultipartUploadArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `Add`

```
  utils::Multimap result_headers;
  result_headers.AddAll(extra_headers);
  result_headers.AddAll(headers);
```

[↑ Back to docs](args_cc_docs.md)

### `AddAll`

```
  utils::Multimap result_headers;
  result_headers.AddAll(extra_headers);
  result_headers.AddAll(headers);
```

[↑ Back to docs](args_cc_docs.md)

### `AddContentLengthRangeCondition`

```

error::Error PostPolicy::AddContentLengthRangeCondition(size_t lower_limit,
                                                        size_t upper_limi...
```

[↑ Back to docs](args_cc_docs.md)

### `AddEqualsCondition`

```

error::Error PostPolicy::AddEqualsCondition(std::string element,
                                            std::string value) {
```

[↑ Back to docs](args_cc_docs.md)

### `AddStartsWithCondition`

```

error::Error PostPolicy::AddStartsWithCondition(std::string element,
                                                std::string value) {
```

[↑ Back to docs](args_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_cc_docs.md)

### `access_key`

```
error::Error PostPolicy::FormData(std::map<std::string, std::string>& data,
                                  std::string access_key,
                ...
```

[↑ Back to docs](args_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `algorithm`

```
  std::string amz_date = date.ToAmzDate();
  conditions.push_back({eq_, "$x-amz-algorithm", algorithm_});
  conditions.push_back({eq_, "$x-amz-credent...
```

[↑ Back to docs](args_cc_docs.md)

### `algorithm_`

```
  std::string amz_date = date.ToAmzDate();
  conditions.push_back({eq_, "$x-amz-algorithm", algorithm_});
  conditions.push_back({eq_, "$x-amz-credent...
```

[↑ Back to docs](args_cc_docs.md)

### `allowed`

```
  if (tags.size() > 50) {
    return error::Error("too many bucket tags; allowed = 50, found = " +
                        std::to_string(tags.size())...
```

[↑ Back to docs](args_cc_docs.md)

### `already`

```
  if (!overwrite && std::filesystem::exists(filename)) {
    return error::Error("file " + filename + " already exists");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `amz`

```
  if (!tagging.empty()) {
    result_headers.Add("x-amz-tagging", tagging);
  }
```

[↑ Back to docs](args_cc_docs.md)

### `amz_date`

```
  std::string credential = getCredentialString(access_key, date, region);
  std::string amz_date = date.ToAmzDate();
  conditions.push_back({eq_, "$x-...
```

[↑ Back to docs](args_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `args`

```

#include "miniocpp/args.h"

```

[↑ Back to docs](args_cc_docs.md)

### `array`

```

  nlohmann::json conditions = nlohmann::json::array();
  conditions.push_back({eq_, "$bucket", bucket});
```

[↑ Back to docs](args_cc_docs.md)

### `auto`

```
  std::string tagging;
  for (auto& [key, value] : tags) {
    std::string tag = curlpp::escape(key) + "=" + curlpp::escape(value);
```

[↑ Back to docs](args_cc_docs.md)

### `aws4_request`

```
  return access_key + "/" + date.ToSignerDate() + "/" + region +
         "/s3/aws4_request";
}
```

[↑ Back to docs](args_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](args_cc_docs.md)

### `Base64Encode`

```

  std::string encoded_policy = utils::Base64Encode(policy.dump());
  std::string signature =
```

[↑ Back to docs](args_cc_docs.md)

### `BucketArgs`

```

error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
```

[↑ Back to docs](args_cc_docs.md)

### `BuildHeaders`

```

error::Error ComposeSource::BuildHeaders(size_t object_size,
                                         const std::string& etag) {
```

[↑ Back to docs](args_cc_docs.md)

### `between`

```
  if (part_number < 1 || part_number > 10000) {
    return error::Error("part number must be between 1 and 10000");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `beyond`

```
    return error::Error(msg + "offset " + std::to_string(*offset) +
                        " is beyond object size " +
                        std::t...
```

[↑ Back to docs](args_cc_docs.md)

### `bool`

```

bool PostPolicy::isReservedElement(std::string element) {
  return element == "bucket" || element == "x-amz-algorithm" ||
```

[↑ Back to docs](args_cc_docs.md)

### `bucket`

```
error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
}
```

[↑ Back to docs](args_cc_docs.md)

### `bytes`

```
  if (off != nullptr) {
    range = "bytes=" + std::to_string(*off) + "-";
    if (len != nullptr) {
```

[↑ Back to docs](args_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `COPY`

```
      return error::Error(
          "COPY metadata directive is not applicable to source object with "
          "range");
```

[↑ Back to docs](args_cc_docs.md)

### `CSV`

```
    return error::Error(
        "One of CSV, JSON or Parquet input serialization must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `CalcPartInfo`

```
  if (error::Error err = ObjectArgs::Validate()) return err;
  return utils::CalcPartInfo(object_size, part_size, part_count);
}
```

[↑ Back to docs](args_cc_docs.md)

### `CheckBucketName`

```
error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
}
```

[↑ Back to docs](args_cc_docs.md)

### `CheckNonEmptyString`

```
  }
  if (!utils::CheckNonEmptyString(object)) {
    return error::Error("object name cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `CompleteMultipartUploadArgs`

```

error::Error CompleteMultipartUploadArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `ComposeObjectArgs`

```

error::Error ComposeObjectArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `ComposeSource`

```

error::Error ComposeSource::BuildHeaders(size_t object_size,
                                         const std::string& etag) {
```

[↑ Back to docs](args_cc_docs.md)

### `Contains`

```
  headers_ = CopyHeaders();
  if (!headers_.Contains("x-amz-copy-source-if-match")) {
    headers_.Add("x-amz-copy-source-if-match", etag);
```

[↑ Back to docs](args_cc_docs.md)

### `CopyHeaders`

```

utils::Multimap ObjectConditionalReadArgs::CopyHeaders() const {
  utils::Multimap result_headers;
```

[↑ Back to docs](args_cc_docs.md)

### `CopyObjectArgs`

```

error::Error CopyObjectArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](args_cc_docs.md)

### `callback`

```
  if (datafunc == nullptr) {
    return error::Error("data callback must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `called`

```
  if (object_size_ == -1) {
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation....
```

[↑ Back to docs](args_cc_docs.md)

### `cannot`

```
  if (!utils::CheckNonEmptyString(object)) {
    return error::Error("object name cannot be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `cerr`

```
  if (object_size_ == -1) {
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation....
```

[↑ Back to docs](args_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `compose`

```
      return error::Error(
          msg + "compose size " + std::to_string(off + *length) +
          " is beyond object size " + std::to_string(obje...
```

[↑ Back to docs](args_cc_docs.md)

### `cond`

```
  }
  if (expiry_seconds < 1 || expiry_seconds > kDefaultExpirySeconds) {
    return error::Error("expiry seconds must be between 1 and " +
```

[↑ Back to docs](args_cc_docs.md)

### `cond_key`

```
  conditions.push_back({eq_, "$bucket", bucket});
  for (auto& [cond_key, cond] : conditions_) {
    for (auto& [key, value] : cond) {
```

[↑ Back to docs](args_cc_docs.md)

### `condition`

```
  if (element.empty()) {
    return error::Error("condition element cannot be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `conditions`

```

  conditions_[eq_][element] = std::move(value);
  return error::SUCCESS;
```

[↑ Back to docs](args_cc_docs.md)

### `conditions_`

```

  conditions_[eq_][element] = std::move(value);
  return error::SUCCESS;
```

[↑ Back to docs](args_cc_docs.md)

### `config`

```
  }
  if (!config) {
    return error::Error("bucket encryption configuration cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `configuration`

```
  if (!config) {
    return error::Error("bucket encryption configuration cannot be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `const`

```

error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
```

[↑ Back to docs](args_cc_docs.md)

### `content`

```
  if (element == "success_action_redirect" || element == "redirect" ||
      element == "content-length-range") {
    return error::Error(element + " ...
```

[↑ Back to docs](args_cc_docs.md)

### `continuation_token`

```
  this->start_after = args.start_after;
  this->continuation_token = args.continuation_token;
  this->fetch_owner = args.fetch_owner;
```

[↑ Back to docs](args_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](args_cc_docs.md)

### `copy_source`

```

  std::string copy_source = curlpp::escape("/" + bucket + "/" + object);
  if (!version_id.empty()) {
```

[↑ Back to docs](args_cc_docs.md)

### `credential`

```
  utils::UtcTime date = utils::UtcTime::Now();
  std::string credential = getCredentialString(access_key, date, region);
  std::string amz_date = date...
```

[↑ Back to docs](args_cc_docs.md)

### `csv_input`

```

  if (!((request.csv_input != nullptr) ^ (request.json_input != nullptr) ^
        (request.parquet_input != nullptr))) {
```

[↑ Back to docs](args_cc_docs.md)

### `csv_output`

```

  if (!((request.csv_output != nullptr) ^ (request.json_output != nullptr))) {
    return error::Error("One of CSV or JSON output serialization must ...
```

[↑ Back to docs](args_cc_docs.md)

### `curlpp`

```

#include <curlpp/cURLpp.hpp>
#include <exception>
```

[↑ Back to docs](args_cc_docs.md)


## D

### `Directive`

```
    if (metadata_directive != nullptr &&
        *metadata_directive == Directive::kCopy) {
      return error::Error(
```

[↑ Back to docs](args_cc_docs.md)

### `DownloadObjectArgs`

```

error::Error DownloadObjectArgs::Validate() const {
  if (error::Error err = ObjectReadArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `data`

```
  result_headers.AddAll(headers);
  result_headers.AddAll(user_metadata);

```

[↑ Back to docs](args_cc_docs.md)

### `datafunc`

```
  }
  if (datafunc == nullptr) {
    return error::Error("data callback must be set");
```

[↑ Back to docs](args_cc_docs.md)

### `date`

```

error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
```

[↑ Back to docs](args_cc_docs.md)

### `delete`

```
  if (func == nullptr) {
    return error::Error("delete object function must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `delimiter`

```
  this->region = args.region;
  this->delimiter = args.delimiter;
  this->encoding_type = args.use_url_encoding_type ? "url" : "";
```

[↑ Back to docs](args_cc_docs.md)

### `directive`

```
  if (source.offset != nullptr || source.length != nullptr) {
    if (metadata_directive != nullptr &&
        *metadata_directive == Directive::kCopy...
```

[↑ Back to docs](args_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](args_cc_docs.md)

### `does`

```
  if (!std::filesystem::exists(filename)) {
    return error::Error("file " + filename + " does not exist");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `dump`

```

  std::string encoded_policy = utils::Base64Encode(policy.dump());
  std::string signature =
```

[↑ Back to docs](args_cc_docs.md)


## E

### `Error`

```

error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
```

[↑ Back to docs](args_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `element`

```

error::Error PostPolicy::AddEqualsCondition(std::string element,
                                            std::string value) {
```

[↑ Back to docs](args_cc_docs.md)

### `empty`

```
  if (!utils::CheckNonEmptyString(object)) {
    return error::Error("object name cannot be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `encoded_policy`

```

  std::string encoded_policy = utils::Base64Encode(policy.dump());
  std::string signature =
```

[↑ Back to docs](args_cc_docs.md)

### `encoding_type`

```
  this->delimiter = args.delimiter;
  this->encoding_type = args.use_url_encoding_type ? "url" : "";
  this->max_keys = args.max_keys;
```

[↑ Back to docs](args_cc_docs.md)

### `encryption`

```
  if (!config) {
    return error::Error("bucket encryption configuration cannot be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `endl`

```
                 "this method invocation. This should not happen."
              << std::endl;
    std::terminate();
```

[↑ Back to docs](args_cc_docs.md)

### `eq_`

```

  conditions_[eq_][element] = std::move(value);
  return error::SUCCESS;
```

[↑ Back to docs](args_cc_docs.md)

### `equals`

```
      element == "content-length-range") {
    return error::Error(element + " is unsupported for equals condition");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `erase`

```
  }
  conditions_[eq_].erase(element);
  return error::SUCCESS;
```

[↑ Back to docs](args_cc_docs.md)

### `err`

```

#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](args_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](args_cc_docs.md)

### `escape`

```
  for (auto& [key, value] : tags) {
    std::string tag = curlpp::escape(key) + "=" + curlpp::escape(value);
    if (!tagging.empty()) {
```

[↑ Back to docs](args_cc_docs.md)

### `etag`

```
  }
  if (!match_etag.empty()) {
    result_headers.Add("if-match", match_etag);
```

[↑ Back to docs](args_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `exception`

```
#include <curlpp/cURLpp.hpp>
#include <exception>
#include <filesystem>
```

[↑ Back to docs](args_cc_docs.md)

### `exist`

```

  if (!overwrite && std::filesystem::exists(filename)) {
    return error::Error("file " + filename + " already exists");
```

[↑ Back to docs](args_cc_docs.md)

### `exists`

```

  if (!overwrite && std::filesystem::exists(filename)) {
    return error::Error("file " + filename + " already exists");
```

[↑ Back to docs](args_cc_docs.md)

### `expiration`

```
  nlohmann::json policy;
  policy["expiration"] = expiration_.ToISO8601UTC();

```

[↑ Back to docs](args_cc_docs.md)

### `expiration_`

```
  nlohmann::json policy;
  policy["expiration"] = expiration_.ToISO8601UTC();

```

[↑ Back to docs](args_cc_docs.md)

### `expiry`

```
  }
  if (expiry_seconds < 1 || expiry_seconds > kDefaultExpirySeconds) {
    return error::Error("expiry seconds must be between 1 and " +
```

[↑ Back to docs](args_cc_docs.md)

### `expiry_seconds`

```
  }
  if (expiry_seconds < 1 || expiry_seconds > kDefaultExpirySeconds) {
    return error::Error("expiry seconds must be between 1 and " +
```

[↑ Back to docs](args_cc_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `expression`

```
  if (!utils::CheckNonEmptyString(request.expr)) {
    return error::Error("SQL expression must not be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `extra_headers`

```
  utils::Multimap result_headers;
  result_headers.AddAll(extra_headers);
  result_headers.AddAll(headers);
```

[↑ Back to docs](args_cc_docs.md)

### `extra_query_params`

```
  this->extra_headers = args.extra_headers;
  this->extra_query_params = args.extra_query_params;
  this->bucket = args.bucket;
```

[↑ Back to docs](args_cc_docs.md)


## F

### `FormData`

```

error::Error PostPolicy::FormData(std::map<std::string, std::string>& data,
                                  std::string access_key,
```

[↑ Back to docs](args_cc_docs.md)

### `fetch_owner`

```
  this->continuation_token = args.continuation_token;
  this->fetch_owner = args.fetch_owner;
  this->include_user_metadata = args.include_user_metada...
```

[↑ Back to docs](args_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `file_path`

```

  std::filesystem::path file_path = filename;
  size_t obj_size = std::filesystem::file_size(file_path);
```

[↑ Back to docs](args_cc_docs.md)

### `file_size`

```
  std::filesystem::path file_path = filename;
  size_t obj_size = std::filesystem::file_size(file_path);
  object_size = static_cast<long>(obj_size);
```

[↑ Back to docs](args_cc_docs.md)

### `filename`

```
  }
  if (!utils::CheckNonEmptyString(filename)) {
    return error::Error("filename cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `filesystem`

```
#include <exception>
#include <filesystem>
#include <iostream>
```

[↑ Back to docs](args_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `found`

```
  if (tags.size() > 50) {
    return error::Error("too many bucket tags; allowed = 50, found = " +
                        std::to_string(tags.size())...
```

[↑ Back to docs](args_cc_docs.md)

### `front`

```
std::string PostPolicy::trimDollar(std::string value) {
  if (value.front() == '$') {
    value.erase(0, 1);
```

[↑ Back to docs](args_cc_docs.md)

### `func`

```
  }
  if (datafunc == nullptr) {
    return error::Error("data callback must be set");
```

[↑ Back to docs](args_cc_docs.md)

### `function`

```
  if (func == nullptr) {
    return error::Error("delete object function must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)


## G

### `Get`

```

error::Error GetObjectArgs::Validate() const {
  if (error::Error err = ObjectConditionalReadArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `GetObjectArgs`

```

error::Error GetObjectArgs::Validate() const {
  if (error::Error err = ObjectConditionalReadArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `GetPresignedObjectUrlArgs`

```

error::Error GetPresignedObjectUrlArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_cc_docs.md)

### `greater`

```
  if (lower_limit > upper_limit) {
    return error::Error("lower limit cannot be greater than upper limit");
  }
```

[↑ Back to docs](args_cc_docs.md)


## H

### `HTTP`

```
  if (method < http::Method::kGet || method > http::Method::kDelete) {
    return error::Error("valid HTTP method must be provided");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `Headers`

```

utils::Multimap ObjectWriteArgs::Headers() const {
  utils::Multimap result_headers;
```

[↑ Back to docs](args_cc_docs.md)

### `happen`

```
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation. This should not happen."
  ...
```

[↑ Back to docs](args_cc_docs.md)

### `headers`

```
utils::Multimap ObjectWriteArgs::Headers() const {
  utils::Multimap result_headers;
  result_headers.AddAll(extra_headers);
```

[↑ Back to docs](args_cc_docs.md)

### `headers_`

```
  object_size_ = static_cast<long>(object_size);
  headers_ = CopyHeaders();
  if (!headers_.Contains("x-amz-copy-source-if-match")) {
```

[↑ Back to docs](args_cc_docs.md)

### `hold`

```

  if (legal_hold) {
    result_headers.Add("x-amz-object-lock-legal-hold", "ON");
```

[↑ Back to docs](args_cc_docs.md)

### `hpp`

```

#include <curlpp/cURLpp.hpp>
#include <exception>
```

[↑ Back to docs](args_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](args_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](args_cc_docs.md)

### `Integer`

```
  }
  lower_limit_ = Integer(static_cast<int>(lower_limit));
  upper_limit_ = Integer(static_cast<int>(upper_limit));
```

[↑ Back to docs](args_cc_docs.md)

### `IsRetentionModeValid`

```
  }
  if (IsRetentionModeValid(retention_mode)) {
    return error::Error("valid retention mode must be set");
```

[↑ Back to docs](args_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `include`

```

#include "miniocpp/args.h"

```

[↑ Back to docs](args_cc_docs.md)

### `include_user_metadata`

```
  this->fetch_owner = args.fetch_owner;
  this->include_user_metadata = args.include_user_metadata;
}
```

[↑ Back to docs](args_cc_docs.md)

### `input`

```

  if (!((request.csv_input != nullptr) ^ (request.json_input != nullptr) ^
        (request.parquet_input != nullptr))) {
```

[↑ Back to docs](args_cc_docs.md)

### `int`

```
  }
  int i = 1;
  for (auto& source : sources) {
```

[↑ Back to docs](args_cc_docs.md)

### `invalid`

```
    if (key.length() == 0 || key.length() > 128 || utils::Contains(key, "&")) {
      return error::Error("invalid tag key '" + key + "'");
    }
```

[↑ Back to docs](args_cc_docs.md)

### `invocation`

```
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation. This should not happen."
  ...
```

[↑ Back to docs](args_cc_docs.md)

### `iostream`

```
#include <filesystem>
#include <iostream>
#include <map>
```

[↑ Back to docs](args_cc_docs.md)

### `istream`

```

PutObjectArgs::PutObjectArgs(std::istream& istream, long object_size,
                             long part_size)
```

[↑ Back to docs](args_cc_docs.md)


## J

### `JSON`

```
    return error::Error(
        "One of CSV, JSON or Parquet input serialization must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `json`

```
#include <map>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](args_cc_docs.md)

### `json_input`

```

  if (!((request.csv_input != nullptr) ^ (request.json_input != nullptr) ^
        (request.parquet_input != nullptr))) {
```

[↑ Back to docs](args_cc_docs.md)

### `json_output`

```

  if (!((request.csv_output != nullptr) ^ (request.json_output != nullptr))) {
    return error::Error("One of CSV or JSON output serialization must ...
```

[↑ Back to docs](args_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `key`

```
  std::string tagging;
  for (auto& [key, value] : tags) {
    std::string tag = curlpp::escape(key) + "=" + curlpp::escape(value);
```

[↑ Back to docs](args_cc_docs.md)

### `key_marker`

```
  this->prefix = args.prefix;
  this->key_marker = args.key_marker;
  this->version_id_marker = args.version_id_marker;
```

[↑ Back to docs](args_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_cc_docs.md)

### `ListObjectVersionsArgs`

```

ListObjectVersionsArgs::ListObjectVersionsArgs() {}

```

[↑ Back to docs](args_cc_docs.md)

### `ListObjectsArgs`

```

ListObjectsV1Args::ListObjectsV1Args(ListObjectsArgs args) {
  this->extra_headers = args.extra_headers;
```

[↑ Back to docs](args_cc_docs.md)

### `ListObjectsV1Args`

```

ListObjectsV1Args::ListObjectsV1Args() {}

```

[↑ Back to docs](args_cc_docs.md)

### `ListObjectsV2Args`

```

ListObjectsV2Args::ListObjectsV2Args() {}

```

[↑ Back to docs](args_cc_docs.md)

### `ListenBucketNotificationArgs`

```

error::Error ListenBucketNotificationArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `legal`

```

  if (legal_hold) {
    result_headers.Add("x-amz-object-lock-legal-hold", "ON");
```

[↑ Back to docs](args_cc_docs.md)

### `legal_hold`

```

  if (legal_hold) {
    result_headers.Add("x-amz-object-lock-legal-hold", "ON");
```

[↑ Back to docs](args_cc_docs.md)

### `len`

```
  size_t* off = offset;
  size_t* len = length;

```

[↑ Back to docs](args_cc_docs.md)

### `length`

```
  size_t* off = offset;
  size_t* len = length;

```

[↑ Back to docs](args_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_cc_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](args_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](args_cc_docs.md)

### `lock`

```
  if (retention != nullptr) {
    result_headers.Add("x-amz-object-lock-mode",
                       RetentionModeToString(retention->mode));
```

[↑ Back to docs](args_cc_docs.md)

### `long`

```

PutObjectArgs::PutObjectArgs(std::istream& istream, long object_size,
                             long part_size)
```

[↑ Back to docs](args_cc_docs.md)

### `lower`

```

error::Error PostPolicy::AddContentLengthRangeCondition(size_t lower_limit,
                                                        size_t upper_limi...
```

[↑ Back to docs](args_cc_docs.md)

### `lower_limit`

```

error::Error PostPolicy::AddContentLengthRangeCondition(size_t lower_limit,
                                                        size_t upper_limi...
```

[↑ Back to docs](args_cc_docs.md)

### `lower_limit_`

```
  }
  lower_limit_ = Integer(static_cast<int>(lower_limit));
  upper_limit_ = Integer(static_cast<int>(upper_limit));
```

[↑ Back to docs](args_cc_docs.md)


## M

### `MakeBucketArgs`

```

error::Error MakeBucketArgs::Validate() const {
  return utils::CheckBucketName(bucket, true);
```

[↑ Back to docs](args_cc_docs.md)

### `Method`

```
  }
  if (method < http::Method::kGet || method > http::Method::kDelete) {
    return error::Error("valid HTTP method must be provided");
```

[↑ Back to docs](args_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `Multimap`

```

utils::Multimap ObjectWriteArgs::Headers() const {
  utils::Multimap result_headers;
```

[↑ Back to docs](args_cc_docs.md)

### `many`

```
  if (tags.size() > 50) {
    return error::Error("too many bucket tags; allowed = 50, found = " +
                        std::to_string(tags.size())...
```

[↑ Back to docs](args_cc_docs.md)

### `map`

```
#include <iostream>
#include <map>
#include <nlohmann/json.hpp>
```

[↑ Back to docs](args_cc_docs.md)

### `marker`

```
  this->prefix = args.prefix;
  this->marker = args.marker;
}
```

[↑ Back to docs](args_cc_docs.md)

### `match`

```
  }
  if (!match_etag.empty()) {
    result_headers.Add("if-match", match_etag);
```

[↑ Back to docs](args_cc_docs.md)

### `match_etag`

```
  }
  if (!match_etag.empty()) {
    result_headers.Add("if-match", match_etag);
```

[↑ Back to docs](args_cc_docs.md)

### `max_keys`

```
  this->encoding_type = args.use_url_encoding_type ? "url" : "";
  this->max_keys = args.max_keys;
  this->prefix = args.prefix;
```

[↑ Back to docs](args_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `meta`

```
  result_headers.AddAll(headers);
  result_headers.AddAll(user_metadata);

```

[↑ Back to docs](args_cc_docs.md)

### `metadata`

```
  result_headers.AddAll(headers);
  result_headers.AddAll(user_metadata);

```

[↑ Back to docs](args_cc_docs.md)

### `metadata_directive`

```
  if (source.offset != nullptr || source.length != nullptr) {
    if (metadata_directive != nullptr &&
        *metadata_directive == Directive::kCopy...
```

[↑ Back to docs](args_cc_docs.md)

### `method`

```
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation. This should not happen."
  ...
```

[↑ Back to docs](args_cc_docs.md)

### `minio`

```

#include "miniocpp/args.h"

```

[↑ Back to docs](args_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/args.h"

```

[↑ Back to docs](args_cc_docs.md)

### `mode`

```
  if (retention != nullptr) {
    result_headers.Add("x-amz-object-lock-mode",
                       RetentionModeToString(retention->mode));
```

[↑ Back to docs](args_cc_docs.md)

### `modified`

```
  }
  if (modified_since) {
    result_headers.Add("if-modified-since", modified_since.ToHttpHeaderValue());
```

[↑ Back to docs](args_cc_docs.md)

### `modified_since`

```
  }
  if (modified_since) {
    result_headers.Add("if-modified-since", modified_since.ToHttpHeaderValue());
```

[↑ Back to docs](args_cc_docs.md)

### `move`

```
ListObjectsV1Args& ListObjectsV1Args::operator=(ListObjectsArgs args) {
  return this->operator=(ListObjectsV1Args(std::move(args)));
}
```

[↑ Back to docs](args_cc_docs.md)

### `msg`

```
                                         const std::string& etag) {
  std::string msg = "source " + bucket + "/" + object;
  if (!version_id.empty()) ...
```

[↑ Back to docs](args_cc_docs.md)

### `must`

```
  if (part_number < 1 || part_number > 10000) {
    return error::Error("part number must be between 1 and 10000");
  }
```

[↑ Back to docs](args_cc_docs.md)


## N

### `Now`

```
  }
  utils::UtcTime date = utils::UtcTime::Now();
  std::string credential = getCredentialString(access_key, date, region);
```

[↑ Back to docs](args_cc_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](args_cc_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](args_cc_docs.md)

### `nlohmann`

```
#include <map>
#include <nlohmann/json.hpp>
#include <ostream>
```

[↑ Back to docs](args_cc_docs.md)

### `none`

```
  if (!not_match_etag.empty()) {
    result_headers.Add("if-none-match", not_match_etag);
  }
```

[↑ Back to docs](args_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `not_match_etag`

```
  }
  if (!not_match_etag.empty()) {
    result_headers.Add("if-none-match", not_match_etag);
```

[↑ Back to docs](args_cc_docs.md)

### `notification`

```
  if (func == nullptr) {
    return error::Error("notification records function must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `nullptr`

```

  if (sse != nullptr) {
    result_headers.AddAll(sse->Headers());
```

[↑ Back to docs](args_cc_docs.md)

### `number`

```
  }
  if (part_number < 1 || part_number > 10000) {
    return error::Error("part number must be between 1 and 10000");
```

[↑ Back to docs](args_cc_docs.md)


## O

### `ObjectArgs`

```

error::Error ObjectArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `ObjectConditionalReadArgs`

```

utils::Multimap ObjectConditionalReadArgs::Headers() const {
  size_t* off = offset;
```

[↑ Back to docs](args_cc_docs.md)

### `ObjectReadArgs`

```
error::Error DownloadObjectArgs::Validate() const {
  if (error::Error err = ObjectReadArgs::Validate()) {
    return err;
```

[↑ Back to docs](args_cc_docs.md)

### `ObjectSize`

```

size_t ComposeSource::ObjectSize() const {
  if (object_size_ == -1) {
```

[↑ Back to docs](args_cc_docs.md)

### `ObjectWriteArgs`

```

utils::Multimap ObjectWriteArgs::Headers() const {
  utils::Multimap result_headers;
```

[↑ Back to docs](args_cc_docs.md)

### `One`

```
    return error::Error(
        "One of CSV, JSON or Parquet input serialization must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `obj_size`

```
  std::filesystem::path file_path = filename;
  size_t obj_size = std::filesystem::file_size(file_path);
  object_size = static_cast<long>(obj_size);
```

[↑ Back to docs](args_cc_docs.md)

### `object`

```
  }
  if (!utils::CheckNonEmptyString(object)) {
    return error::Error("object name cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `object_size`

```

PutObjectArgs::PutObjectArgs(std::istream& istream, long object_size,
                             long part_size)
```

[↑ Back to docs](args_cc_docs.md)

### `object_size_`

```

  object_size_ = static_cast<long>(object_size);
  headers_ = CopyHeaders();
```

[↑ Back to docs](args_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](args_cc_docs.md)

### `off`

```
utils::Multimap ObjectConditionalReadArgs::Headers() const {
  size_t* off = offset;
  size_t* len = length;
```

[↑ Back to docs](args_cc_docs.md)

### `offset`

```
utils::Multimap ObjectConditionalReadArgs::Headers() const {
  size_t* off = offset;
  size_t* len = length;
```

[↑ Back to docs](args_cc_docs.md)

### `operator`

```

ListObjectsV1Args& ListObjectsV1Args::operator=(ListObjectsArgs args) {
  return this->operator=(ListObjectsV1Args(std::move(args)));
```

[↑ Back to docs](args_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_cc_docs.md)

### `ostream`

```
#include <filesystem>
#include <iostream>
#include <map>
```

[↑ Back to docs](args_cc_docs.md)

### `output`

```

  if (!((request.csv_output != nullptr) ^ (request.json_output != nullptr))) {
    return error::Error("One of CSV or JSON output serialization must ...
```

[↑ Back to docs](args_cc_docs.md)

### `overwrite`

```

  if (!overwrite && std::filesystem::exists(filename)) {
    return error::Error("file " + filename + " already exists");
```

[↑ Back to docs](args_cc_docs.md)


## P

### `Parquet`

```
    return error::Error(
        "One of CSV, JSON or Parquet input serialization must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `PostPolicy`

```

error::Error PostPolicy::AddEqualsCondition(std::string element,
                                            std::string value) {
```

[↑ Back to docs](args_cc_docs.md)

### `PostPresignV4`

```
  std::string signature =
      signer::PostPresignV4(encoded_policy, secret_key, date, region);

```

[↑ Back to docs](args_cc_docs.md)

### `PutObjectArgs`

```

PutObjectArgs::PutObjectArgs(std::istream& istream, long object_size,
                             long part_size)
```

[↑ Back to docs](args_cc_docs.md)

### `parquet_input`

```
  if (!((request.csv_input != nullptr) ^ (request.json_input != nullptr) ^
        (request.parquet_input != nullptr))) {
    return error::Error(
```

[↑ Back to docs](args_cc_docs.md)

### `part`

```

error::Error AbortMultipartUploadArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `part_count`

```
  if (error::Error err = ObjectArgs::Validate()) return err;
  return utils::CalcPartInfo(object_size, part_size, part_count);
}
```

[↑ Back to docs](args_cc_docs.md)

### `part_number`

```
  }
  if (part_number < 1 || part_number > 10000) {
    return error::Error("part number must be between 1 and 10000");
```

[↑ Back to docs](args_cc_docs.md)

### `part_size`

```
PutObjectArgs::PutObjectArgs(std::istream& istream, long object_size,
                             long part_size)
    : stream(istream) {
```

[↑ Back to docs](args_cc_docs.md)

### `path`

```

  std::filesystem::path file_path = filename;
  size_t obj_size = std::filesystem::file_size(file_path);
```

[↑ Back to docs](args_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_cc_docs.md)

### `policy`

```
  }
  if (!utils::CheckNonEmptyString(policy)) {
    return error::Error("bucket policy cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `prefix`

```
  this->max_keys = args.max_keys;
  this->prefix = args.prefix;
  this->marker = args.marker;
```

[↑ Back to docs](args_cc_docs.md)

### `prior`

```
  if (object_size_ == -1) {
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation....
```

[↑ Back to docs](args_cc_docs.md)

### `provided`

```
  if (method < http::Method::kGet || method > http::Method::kDelete) {
    return error::Error("valid HTTP method must be provided");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `push_back`

```
  nlohmann::json conditions = nlohmann::json::array();
  conditions.push_back({eq_, "$bucket", bucket});
  for (auto& [cond_key, cond] : conditions_) ...
```

[↑ Back to docs](args_cc_docs.md)


## R

### `Range`

```
  if (!range.empty()) {
    result_headers.Add("Range", range);
  }
```

[↑ Back to docs](args_cc_docs.md)

### `RemoveContentLengthRangeCondition`

```

void PostPolicy::RemoveContentLengthRangeCondition() {
  lower_limit_ = Integer();
```

[↑ Back to docs](args_cc_docs.md)

### `RemoveEqualsCondition`

```

error::Error PostPolicy::RemoveEqualsCondition(std::string element) {
  if (element.empty()) {
```

[↑ Back to docs](args_cc_docs.md)

### `RemoveObjectsArgs`

```

error::Error RemoveObjectsArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `RemoveStartsWithCondition`

```

error::Error PostPolicy::RemoveStartsWithCondition(std::string element) {
  if (element.empty()) {
```

[↑ Back to docs](args_cc_docs.md)

### `RetentionModeToString`

```
    result_headers.Add("x-amz-object-lock-mode",
                       RetentionModeToString(retention->mode));
    result_headers.Add("x-amz-object-...
```

[↑ Back to docs](args_cc_docs.md)

### `range`

```

  std::string range;
  if (off != nullptr) {
```

[↑ Back to docs](args_cc_docs.md)

### `records`

```
  if (func == nullptr) {
    return error::Error("notification records function must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `redirect`

```
  element = trimDollar(element);
  if (element == "success_action_redirect" || element == "redirect" ||
      element == "content-length-range") {
```

[↑ Back to docs](args_cc_docs.md)

### `region`

```
  this->bucket = args.bucket;
  this->region = args.region;
  this->delimiter = args.delimiter;
```

[↑ Back to docs](args_cc_docs.md)

### `request`

```
  }
  if (!utils::CheckNonEmptyString(request.expr)) {
    return error::Error("SQL expression must not be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `result`

```
utils::Multimap ObjectWriteArgs::Headers() const {
  utils::Multimap result_headers;
  result_headers.AddAll(extra_headers);
```

[↑ Back to docs](args_cc_docs.md)

### `result_headers`

```
utils::Multimap ObjectWriteArgs::Headers() const {
  utils::Multimap result_headers;
  result_headers.AddAll(extra_headers);
```

[↑ Back to docs](args_cc_docs.md)

### `resultfunc`

```

  if (resultfunc == nullptr) {
    return error::Error("result function must be set");
```

[↑ Back to docs](args_cc_docs.md)

### `retain`

```
                       RetentionModeToString(retention->mode));
    result_headers.Add("x-amz-object-lock-retain-until-date",
                       r...
```

[↑ Back to docs](args_cc_docs.md)

### `retain_until_date`

```
    result_headers.Add("x-amz-object-lock-retain-until-date",
                       retention->retain_until_date.ToISO8601UTC());
  }
```

[↑ Back to docs](args_cc_docs.md)

### `retention`

```
  }
  if (retention != nullptr) {
    result_headers.Add("x-amz-object-lock-mode",
```

[↑ Back to docs](args_cc_docs.md)

### `retention_mode`

```
  }
  if (IsRetentionModeValid(retention_mode)) {
    return error::Error("valid retention mode must be set");
```

[↑ Back to docs](args_cc_docs.md)

### `return`

```
error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
}
```

[↑ Back to docs](args_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](args_cc_docs.md)

### `SQL`

```
  if (!utils::CheckNonEmptyString(request.expr)) {
    return error::Error("SQL expression must not be empty");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `SUCCESS`

```

  return error::SUCCESS;
}
```

[↑ Back to docs](args_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_cc_docs.md)

### `SelectObjectContentArgs`

```

error::Error SelectObjectContentArgs::Validate() const {
  if (error::Error err = ObjectReadArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetBucketEncryptionArgs`

```

error::Error SetBucketEncryptionArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetBucketPolicyArgs`

```

error::Error SetBucketPolicyArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetBucketTagsArgs`

```

error::Error SetBucketTagsArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetBucketVersioningArgs`

```

error::Error SetBucketVersioningArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetObjectLockConfigArgs`

```

error::Error SetObjectLockConfigArgs::Validate() const {
  if (error::Error err = BucketArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetObjectRetentionArgs`

```

error::Error SetObjectRetentionArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `SetObjectTagsArgs`

```

error::Error SetObjectTagsArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `StartsWith`

```

error::Error PostPolicy::AddStartsWithCondition(std::string element,
                                                std::string value) {
```

[↑ Back to docs](args_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](args_cc_docs.md)

### `String`

```
  }
  if (!utils::CheckNonEmptyString(object)) {
    return error::Error("object name cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `seconds`

```
  }
  if (expiry_seconds < 1 || expiry_seconds > kDefaultExpirySeconds) {
    return error::Error("expiry seconds must be between 1 and " +
```

[↑ Back to docs](args_cc_docs.md)

### `secret_key`

```
                                  std::string access_key,
                                  std::string secret_key,
                                  ...
```

[↑ Back to docs](args_cc_docs.md)

### `security`

```
  if (!session_token.empty()) {
    conditions.push_back({eq_, "$x-amz-security-token", session_token});
  }
```

[↑ Back to docs](args_cc_docs.md)

### `serialization`

```
    return error::Error(
        "One of CSV, JSON or Parquet input serialization must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `session_token`

```
                                  std::string secret_key,
                                  std::string session_token,
                               ...
```

[↑ Back to docs](args_cc_docs.md)

### `set`

```
utils::Multimap ObjectConditionalReadArgs::Headers() const {
  size_t* off = offset;
  size_t* len = length;
```

[↑ Back to docs](args_cc_docs.md)

### `should`

```
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation. This should not happen."
  ...
```

[↑ Back to docs](args_cc_docs.md)

### `signature`

```
  std::string encoded_policy = utils::Base64Encode(policy.dump());
  std::string signature =
      signer::PostPresignV4(encoded_policy, secret_key, d...
```

[↑ Back to docs](args_cc_docs.md)

### `signer`

```
#include "miniocpp/http.h"
#include "miniocpp/signer.h"
#include "miniocpp/types.h"
```

[↑ Back to docs](args_cc_docs.md)

### `since`

```
  }
  if (modified_since) {
    result_headers.Add("if-modified-since", modified_since.ToHttpHeaderValue());
```

[↑ Back to docs](args_cc_docs.md)

### `size`

```
utils::Multimap ObjectConditionalReadArgs::Headers() const {
  size_t* off = offset;
  size_t* len = length;
```

[↑ Back to docs](args_cc_docs.md)

### `size_t`

```
utils::Multimap ObjectConditionalReadArgs::Headers() const {
  size_t* off = offset;
  size_t* len = length;
```

[↑ Back to docs](args_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `source`

```

  std::string copy_source = curlpp::escape("/" + bucket + "/" + object);
  if (!version_id.empty()) {
```

[↑ Back to docs](args_cc_docs.md)

### `sources`

```
  }
  if (sources.empty()) {
    return error::Error("compose sources cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](args_cc_docs.md)

### `sse`

```

  if (sse != nullptr) {
    result_headers.AddAll(sse->Headers());
```

[↑ Back to docs](args_cc_docs.md)

### `ssec`

```
  }
  if (ssec != nullptr) {
    result_headers.AddAll(ssec->Headers());
```

[↑ Back to docs](args_cc_docs.md)

### `start_after`

```
  this->prefix = args.prefix;
  this->start_after = args.start_after;
  this->continuation_token = args.continuation_token;
```

[↑ Back to docs](args_cc_docs.md)

### `starts`

```
       utils::StartsWith(element, "x-amz-meta-"))) {
    return error::Error(element + " is unsupported for starts-with condition");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `starts_with_`

```

  conditions_[starts_with_][element] = value;
  return error::SUCCESS;
```

[↑ Back to docs](args_cc_docs.md)

### `static_cast`

```

  object_size_ = static_cast<long>(object_size);
  headers_ = CopyHeaders();
```

[↑ Back to docs](args_cc_docs.md)

### `status`

```
  }
  if (!status) {
    return error::Error("versioning status must be set");
```

[↑ Back to docs](args_cc_docs.md)

### `std`

```

  std::string tagging;
  for (auto& [key, value] : tags) {
```

[↑ Back to docs](args_cc_docs.md)

### `stream`

```
#include <filesystem>
#include <iostream>
#include <map>
```

[↑ Back to docs](args_cc_docs.md)

### `string`

```
#include <ostream>
#include <string>
#include <type_traits>
```

[↑ Back to docs](args_cc_docs.md)

### `success_action_redirect`

```
  element = trimDollar(element);
  if (element == "success_action_redirect" || element == "redirect" ||
      element == "content-length-range") {
```

[↑ Back to docs](args_cc_docs.md)

### `success_action_status`

```
  element = trimDollar(element);
  if (element == "success_action_status" || element == "content-length-range" ||
      (utils::StartsWith(element, "x...
```

[↑ Back to docs](args_cc_docs.md)


## T

### `This`

```
    std::cerr << "ABORT: ComposeSource::BuildHeaders() must be called prior to "
                 "this method invocation. This should not happen."
  ...
```

[↑ Back to docs](args_cc_docs.md)

### `ToAmzDate`

```
  std::string credential = getCredentialString(access_key, date, region);
  std::string amz_date = date.ToAmzDate();
  conditions.push_back({eq_, "$x-...
```

[↑ Back to docs](args_cc_docs.md)

### `ToHttpHeaderValue`

```
  if (modified_since) {
    result_headers.Add("if-modified-since", modified_since.ToHttpHeaderValue());
  }
```

[↑ Back to docs](args_cc_docs.md)

### `ToISO8601UTC`

```
    result_headers.Add("x-amz-object-lock-retain-until-date",
                       retention->retain_until_date.ToISO8601UTC());
  }
```

[↑ Back to docs](args_cc_docs.md)

### `ToSignerDate`

```
                                            std::string region) {
  return access_key + "/" + date.ToSignerDate() + "/" + region +
         "/s3/aws4_...
```

[↑ Back to docs](args_cc_docs.md)

### `tag`

```

  std::string tagging;
  for (auto& [key, value] : tags) {
```

[↑ Back to docs](args_cc_docs.md)

### `tagging`

```

  std::string tagging;
  for (auto& [key, value] : tags) {
```

[↑ Back to docs](args_cc_docs.md)

### `tagging_directive`

```

    if (tagging_directive != nullptr &&
        *tagging_directive == Directive::kCopy) {
```

[↑ Back to docs](args_cc_docs.md)

### `tags`

```
  std::string tagging;
  for (auto& [key, value] : tags) {
    std::string tag = curlpp::escape(key) + "=" + curlpp::escape(value);
```

[↑ Back to docs](args_cc_docs.md)

### `terminate`

```
              << std::endl;
    std::terminate();
  }
```

[↑ Back to docs](args_cc_docs.md)

### `than`

```
  if (lower_limit > upper_limit) {
    return error::Error("lower limit cannot be greater than upper limit");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `to_string`

```
  if (off != nullptr) {
    range = "bytes=" + std::to_string(*off) + "-";
    if (len != nullptr) {
```

[↑ Back to docs](args_cc_docs.md)

### `token`

```
  this->start_after = args.start_after;
  this->continuation_token = args.continuation_token;
  this->fetch_owner = args.fetch_owner;
```

[↑ Back to docs](args_cc_docs.md)

### `too`

```
  if (tags.size() > 50) {
    return error::Error("too many bucket tags; allowed = 50, found = " +
                        std::to_string(tags.size())...
```

[↑ Back to docs](args_cc_docs.md)

### `true`

```
error::Error MakeBucketArgs::Validate() const {
  return utils::CheckBucketName(bucket, true);
}
```

[↑ Back to docs](args_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](args_cc_docs.md)

### `types`

```
#include "miniocpp/signer.h"
#include "miniocpp/types.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](args_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `UploadObjectArgs`

```

error::Error UploadObjectArgs::Validate() {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `UploadPartArgs`

```

error::Error UploadPartArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `UploadPartCopyArgs`

```

error::Error UploadPartCopyArgs::Validate() const {
  if (error::Error err = ObjectArgs::Validate()) {
```

[↑ Back to docs](args_cc_docs.md)

### `UtcTime`

```
  }
  utils::UtcTime date = utils::UtcTime::Now();
  std::string credential = getCredentialString(access_key, date, region);
```

[↑ Back to docs](args_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_cc_docs.md)

### `unmodified`

```
  }
  if (unmodified_since) {
    result_headers.Add("if-unmodified-since",
```

[↑ Back to docs](args_cc_docs.md)

### `unmodified_since`

```
  }
  if (unmodified_since) {
    result_headers.Add("if-unmodified-since",
```

[↑ Back to docs](args_cc_docs.md)

### `unsupported`

```
      element == "content-length-range") {
    return error::Error(element + " is unsupported for equals condition");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `until`

```
                       RetentionModeToString(retention->mode));
    result_headers.Add("x-amz-object-lock-retain-until-date",
                       r...
```

[↑ Back to docs](args_cc_docs.md)

### `upload`

```
  }
  if (!utils::CheckNonEmptyString(upload_id)) {
    return error::Error("upload ID cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `upload_id`

```
  }
  if (!utils::CheckNonEmptyString(upload_id)) {
    return error::Error("upload ID cannot be empty");
```

[↑ Back to docs](args_cc_docs.md)

### `upper`

```
error::Error PostPolicy::AddContentLengthRangeCondition(size_t lower_limit,
                                                        size_t upper_limit...
```

[↑ Back to docs](args_cc_docs.md)

### `upper_limit`

```
error::Error PostPolicy::AddContentLengthRangeCondition(size_t lower_limit,
                                                        size_t upper_limit...
```

[↑ Back to docs](args_cc_docs.md)

### `upper_limit_`

```
  lower_limit_ = Integer(static_cast<int>(lower_limit));
  upper_limit_ = Integer(static_cast<int>(upper_limit));
  return error::SUCCESS;
```

[↑ Back to docs](args_cc_docs.md)

### `url`

```

#include <curlpp/cURLpp.hpp>
#include <exception>
```

[↑ Back to docs](args_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `use_url_encoding_type`

```
  this->delimiter = args.delimiter;
  this->encoding_type = args.use_url_encoding_type ? "url" : "";
  this->max_keys = args.max_keys;
```

[↑ Back to docs](args_cc_docs.md)

### `user_metadata`

```
  result_headers.AddAll(headers);
  result_headers.AddAll(user_metadata);

```

[↑ Back to docs](args_cc_docs.md)

### `utils`

```
#include "miniocpp/types.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](args_cc_docs.md)


## V

### `Validate`

```

error::Error BucketArgs::Validate() const {
  return utils::CheckBucketName(bucket);
```

[↑ Back to docs](args_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](args_cc_docs.md)

### `valid`

```
    if (key.length() == 0 || key.length() > 128 || utils::Contains(key, "&")) {
      return error::Error("invalid tag key '" + key + "'");
    }
```

[↑ Back to docs](args_cc_docs.md)

### `value`

```
  std::string tagging;
  for (auto& [key, value] : tags) {
    std::string tag = curlpp::escape(key) + "=" + curlpp::escape(value);
```

[↑ Back to docs](args_cc_docs.md)

### `version_id`

```
  std::string copy_source = curlpp::escape("/" + bucket + "/" + object);
  if (!version_id.empty()) {
    copy_source += "?versionId=" + curlpp::escap...
```

[↑ Back to docs](args_cc_docs.md)

### `version_id_marker`

```
  this->key_marker = args.key_marker;
  this->version_id_marker = args.version_id_marker;
}
```

[↑ Back to docs](args_cc_docs.md)

### `versioning`

```
  if (!status) {
    return error::Error("versioning status must be set");
  }
```

[↑ Back to docs](args_cc_docs.md)

### `void`

```

void PostPolicy::RemoveContentLengthRangeCondition() {
  lower_limit_ = Integer();
```

[↑ Back to docs](args_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](args_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](args_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](args_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](args_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](args_cc_docs.md)


## Z

### `zero`

```

  size_t zero = 0;
  if (len != nullptr && off == nullptr) {
```

[↑ Back to docs](args_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
