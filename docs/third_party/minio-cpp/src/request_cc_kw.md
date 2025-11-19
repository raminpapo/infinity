# Keywords Index: request.cc

**Source:** `third_party/minio-cpp/src/request.cc`
**Total Keywords:** 278

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `API`

```
  bool enforce_path_style = (
      // CreateBucket API requires path style in Amazon AWS S3.
      (method == http::Method::kPut && object_name.empty...
```

[↑ Back to docs](request_cc_docs.md)

### `AWS`

```

static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
```

[↑ Back to docs](request_cc_docs.md)

### `AWS_ELB_ENDPOINT_REGEX`

```
    std::regex_constants::icase);
static const std::regex AWS_ELB_ENDPOINT_REGEX(
    "^(?!-)(?!_)[a-z_\\d-]{1,63}\\."
```

[↑ Back to docs](request_cc_docs.md)

### `AWS_ENDPOINT_REGEX`

```
    std::regex_constants::icase);
static const std::regex AWS_ENDPOINT_REGEX(".*\\.amazonaws\\.com(|\\.cn)$",
                                        ...
```

[↑ Back to docs](request_cc_docs.md)

### `AWS_S3_ENDPOINT_REGEX`

```
                                           std::regex_constants::icase);
static const std::regex AWS_S3_ENDPOINT_REGEX(
    AWS_S3_PREFIX + "((?!s3)(?...
```

[↑ Back to docs](request_cc_docs.md)

### `AWS_S3_PREFIX`

```

static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
```

[↑ Back to docs](request_cc_docs.md)

### `AWS_S3_PREFIX_REGEX`

```
    std::regex_constants::icase);
static const std::regex AWS_S3_PREFIX_REGEX(AWS_S3_PREFIX,
                                            std::regex_co...
```

[↑ Back to docs](request_cc_docs.md)

### `Add`

```
void Request::BuildHeaders(http::Url& url, creds::Provider* const provider) {
  headers.Add("Host", url.HostHeaderValue());
  headers.Add("User-Agent"...
```

[↑ Back to docs](request_cc_docs.md)

### `Agent`

```
  headers.Add("Host", url.HostHeaderValue());
  headers.Add("User-Agent", user_agent);

```

[↑ Back to docs](request_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)

### `Amz`

```
  date = utils::UtcTime::Now();
  headers.Add("x-amz-date", date.ToAmzDate());

```

[↑ Back to docs](request_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_cc_docs.md)

### `accelerate`

```
  if (utils::EndsWith(aws_domain_suffix, ".cn") &&
      !utils::EndsWith(aws_s3_prefix, "s3-accelerate.") && region.empty()) {
    return error::Erro...
```

[↑ Back to docs](request_cc_docs.md)

### `access_key`

```
    signer::SignV4S3(method, url.path, region, headers, query_params,
                     creds.access_key, creds.secret_key, sha256, date);
  }
```

[↑ Back to docs](request_cc_docs.md)

### `accesspoint`

```
static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
    "vpce(-(?!_)[a-z_\\d]+)+\\.s3\\.)|"
```

[↑ Back to docs](request_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `aliyuncs`

```
  this->virtual_style = !this->aws_domain_suffix.empty() ||
                        utils::EndsWith(this->host, "aliyuncs.com");
}
```

[↑ Back to docs](request_cc_docs.md)

### `allowed`

```
      return error::Error("bucket name '" + bucket_name +
                          "' with '.' is not allowed for accelerate endpoint");
    }
```

[↑ Back to docs](request_cc_docs.md)

### `amazonaws`

```
    std::regex_constants::icase);
static const std::regex AWS_ENDPOINT_REGEX(".*\\.amazonaws\\.com(|\\.cn)$",
                                        ...
```

[↑ Back to docs](request_cc_docs.md)

### `amz`

```
  if (!md5sum.empty()) headers.Add("Content-MD5", md5sum);
  if (!sha256.empty()) headers.Add("x-amz-content-sha256", sha256);

```

[↑ Back to docs](request_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `application`

```
      if (!headers.Contains("Content-Type")) {
        headers.Add("Content-Type", "application/octet-stream");
      }
```

[↑ Back to docs](request_cc_docs.md)

### `aws_domain_suffix`

```
                        std::string& region, std::string& aws_s3_prefix,
                        std::string& aws_domain_suffix, bool& dualstack) {
  ...
```

[↑ Back to docs](request_cc_docs.md)

### `aws_s3_prefix`

```
error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
                ...
```

[↑ Back to docs](request_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](request_cc_docs.md)

### `BaseUrl`

```

BaseUrl::BaseUrl(std::string host, bool https, std::string region)
    : https(https), region(std::move(region)) {
```

[↑ Back to docs](request_cc_docs.md)

### `BuildAwsUrl`

```

error::Error BaseUrl::BuildAwsUrl(http::Url& url,
                                  const std::string& bucket_name,
```

[↑ Back to docs](request_cc_docs.md)

### `BuildHeaders`

```

void Request::BuildHeaders(http::Url& url, creds::Provider* const provider) {
  headers.Add("Host", url.HostHeaderValue());
```

[↑ Back to docs](request_cc_docs.md)

### `BuildListBucketsUrl`

```

void BaseUrl::BuildListBucketsUrl(http::Url& url, const std::string& region) {
  if (this->aws_domain_suffix.empty()) return;
```

[↑ Back to docs](request_cc_docs.md)

### `BuildUrl`

```

error::Error BaseUrl::BuildUrl(http::Url& url, http::Method method,
                               const std::string& region,
```

[↑ Back to docs](request_cc_docs.md)

### `back`

```
  while (std::getline(str_stream, token, '.')) {
    if (token.back() == '-' || token.back() == '_') return false;
  }
```

[↑ Back to docs](request_cc_docs.md)

### `base_url`

```
      region(std::move(region)),
      base_url(baseurl),
      headers(std::move(extra_headers)),
```

[↑ Back to docs](request_cc_docs.md)

### `baseurl`

```

Request::Request(http::Method method, std::string region, BaseUrl& baseurl,
                 utils::Multimap extra_headers,
```

[↑ Back to docs](request_cc_docs.md)

### `begin`

```
  dualstack = tokens[0] == "dualstack";
  if (dualstack) tokens.erase(tokens.begin());
  std::string region_in_host;
```

[↑ Back to docs](request_cc_docs.md)

### `body`

```
    case http::Method::kPost:
      headers.Add("Content-Length", std::to_string(body.size()));
      if (!headers.Contains("Content-Type")) {
```

[↑ Back to docs](request_cc_docs.md)

### `bool`

```

static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;
```

[↑ Back to docs](request_cc_docs.md)

### `break`

```
      }
      break;
    default:
```

[↑ Back to docs](request_cc_docs.md)

### `bucket`

```
static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
    "vpce(-(?!_)[a-z_\\d]+)+\\.s3\\.)|"
```

[↑ Back to docs](request_cc_docs.md)

### `bucket_name`

```
error::Error BaseUrl::BuildAwsUrl(http::Url& url,
                                  const std::string& bucket_name,
                                  ...
```

[↑ Back to docs](request_cc_docs.md)

### `build`

```
                                           bucket_name, object_name)) {
    std::cerr << "failed to build url. error=" << err
              << ". This...
```

[↑ Back to docs](request_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `China`

```
      !utils::EndsWith(aws_s3_prefix, "s3-accelerate.") && region.empty()) {
    return error::Error("region missing in Amazon S3 China endpoint " + h...
```

[↑ Back to docs](request_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)

### `Contains`

```

  if (utils::Contains(aws_s3_prefix, "s3-accesspoint") && !https) {
    return error::Error("use HTTPS scheme for host " + host);
```

[↑ Back to docs](request_cc_docs.md)

### `Content`

```

  bool md5sum_added = headers.Contains("Content-MD5");
  std::string md5sum;
```

[↑ Back to docs](request_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](request_cc_docs.md)

### `CreateBucket`

```
  bool enforce_path_style = (
      // CreateBucket API requires path style in Amazon AWS S3.
      (method == http::Method::kPut && object_name.empty...
```

[↑ Back to docs](request_cc_docs.md)

### `Credentials`

```
  if (provider != nullptr) {
    creds::Credentials creds = provider->Fetch();
    if (!creds.session_token.empty()) {
```

[↑ Back to docs](request_cc_docs.md)

### `case`

```
    "((?!_)(?!-)[a-z_\\d-]{1,63})$",
    std::regex_constants::icase);
static const std::regex AWS_ENDPOINT_REGEX(".*\\.amazonaws\\.com(|\\.cn)$",
```

[↑ Back to docs](request_cc_docs.md)

### `causes`

```

      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
```

[↑ Back to docs](request_cc_docs.md)

### `cerr`

```
                                           bucket_name, object_name)) {
    std::cerr << "failed to build url. error=" << err
              << ". This...
```

[↑ Back to docs](request_cc_docs.md)

### `certificate`

```
      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
      (utils::Contains(bucket_name, '.'...
```

[↑ Back to docs](request_cc_docs.md)

### `char`

```

static constexpr char EMPTY_SHA256[] =
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855";
```

[↑ Back to docs](request_cc_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `const`

```

static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
```

[↑ Back to docs](request_cc_docs.md)

### `constexpr`

```

static constexpr char EMPTY_SHA256[] =
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855";
```

[↑ Back to docs](request_cc_docs.md)

### `contain`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)

### `containing`

```

      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
```

[↑ Back to docs](request_cc_docs.md)

### `content`

```
  if (!md5sum.empty()) headers.Add("Content-MD5", md5sum);
  if (!sha256.empty()) headers.Add("x-amz-content-sha256", sha256);

```

[↑ Back to docs](request_cc_docs.md)

### `control`

```
    "((?!s3)(?!-)(?!_)[a-z_\\d-]{1,63}\\.)"
    "s3-control(-(?!_)[a-z_\\d]+)*\\.|"
    "(s3(-(?!_)[a-z_\\d]+)*\\.))";
```

[↑ Back to docs](request_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_cc_docs.md)

### `credentials`

```

#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
```

[↑ Back to docs](request_cc_docs.md)

### `creds`

```

void Request::BuildHeaders(http::Url& url, creds::Provider* const provider) {
  headers.Add("Host", url.HostHeaderValue());
```

[↑ Back to docs](request_cc_docs.md)


## D

### `data`

```
static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;

```

[↑ Back to docs](request_cc_docs.md)

### `datafunc`

```
  request.headers = headers;
  request.datafunc = datafunc;
  request.userdata = userdata;
```

[↑ Back to docs](request_cc_docs.md)

### `date`

```

  date = utils::UtcTime::Now();
  headers.Add("x-amz-date", date.ToAmzDate());
```

[↑ Back to docs](request_cc_docs.md)

### `debug`

```
  request.progress_userdata = progress_userdata;
  request.debug = debug;
  request.ignore_cert_check = ignore_cert_check;
```

[↑ Back to docs](request_cc_docs.md)

### `default`

```
      break;
    default:
      if (provider != nullptr) {
```

[↑ Back to docs](request_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](request_cc_docs.md)

### `domain_suffix`

```
                        std::string& region, std::string& aws_s3_prefix,
                        std::string& aws_domain_suffix, bool& dualstack) {
  ...
```

[↑ Back to docs](request_cc_docs.md)

### `dualstack`

```
                        std::string& region, std::string& aws_s3_prefix,
                        std::string& aws_domain_suffix, bool& dualstack) {
  ...
```

[↑ Back to docs](request_cc_docs.md)


## E

### `EMPTY_SHA256`

```

static constexpr char EMPTY_SHA256[] =
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855";
```

[↑ Back to docs](request_cc_docs.md)

### `EncodePath`

```
    if (!utils::EndsWith(path, "/")) path += '/';
    path += utils::EncodePath(object_name);
  }
```

[↑ Back to docs](request_cc_docs.md)

### `EndsWith`

```

  if (utils::EndsWith(aws_domain_suffix, ".cn") &&
      !utils::EndsWith(aws_s3_prefix, "s3-accelerate.") && region.empty()) {
```

[↑ Back to docs](request_cc_docs.md)

### `Error`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_cc_docs.md)

### `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`

```
static constexpr char EMPTY_SHA256[] =
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855";

```

[↑ Back to docs](request_cc_docs.md)

### `east`

```

  if (host == "s3-external-1.amazonaws.com") region_in_host = "us-east-1";
  if (host == "s3-us-gov-west-1.amazonaws.com" ||
```

[↑ Back to docs](request_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `elb`

```
    "(?!-)(?!_)[a-z_\\d-]{1,63}\\."
    "elb\\.amazonaws\\.com$",
    std::regex_constants::icase);
```

[↑ Back to docs](request_cc_docs.md)

### `else`

```
    path = "/" + bucket_name;
  } else {
    host = bucket_name + "." + host;
```

[↑ Back to docs](request_cc_docs.md)

### `empty`

```
    std::string region_in_host = token.substr(token.rfind('.') + 1);
    if (region.empty()) region = region_in_host;
    return error::SUCCESS;
```

[↑ Back to docs](request_cc_docs.md)

### `endl`

```
    std::cerr << "failed to build url. error=" << err
              << ". This should not happen" << std::endl;
    std::terminate();
```

[↑ Back to docs](request_cc_docs.md)

### `endpoint`

```
      !utils::EndsWith(aws_s3_prefix, "s3-accelerate.") && region.empty()) {
    return error::Error("region missing in Amazon S3 China endpoint " + h...
```

[↑ Back to docs](request_cc_docs.md)

### `enforce_path_style`

```
                                  const std::string& bucket_name,
                                  bool enforce_path_style,
                         ...
```

[↑ Back to docs](request_cc_docs.md)

### `equal`

```

  // If token is equal to "amazonaws", region is not passed in the host.
  if (token == "amazonaws") return {};
```

[↑ Back to docs](request_cc_docs.md)

### `erase`

```
  dualstack = tokens[0] == "dualstack";
  if (dualstack) tokens.erase(tokens.begin());
  std::string region_in_host;
```

[↑ Back to docs](request_cc_docs.md)

### `err`

```
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](request_cc_docs.md)

### `err_`

```
  if (!url.path.empty() || !url.query_string.empty()) {
    this->err_ = error::Error(
        "host value must contain only hostname and optional por...
```

[↑ Back to docs](request_cc_docs.md)

### `error`

```
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](request_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `exception`

```

#include <exception>
#include <iosfwd>
```

[↑ Back to docs](request_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `external`

```

  if (host == "s3-external-1.amazonaws.com") region_in_host = "us-east-1";
  if (host == "s3-us-gov-west-1.amazonaws.com" ||
```

[↑ Back to docs](request_cc_docs.md)

### `extra_headers`

```
Request::Request(http::Method method, std::string region, BaseUrl& baseurl,
                 utils::Multimap extra_headers,
                 utils::Mu...
```

[↑ Back to docs](request_cc_docs.md)

### `extra_query_params`

```
                 utils::Multimap extra_headers,
                 utils::Multimap extra_query_params)
    : method(method),
```

[↑ Back to docs](request_cc_docs.md)


## F

### `Fetch`

```
  if (provider != nullptr) {
    creds::Credentials creds = provider->Fetch();
    if (!creds.session_token.empty()) {
```

[↑ Back to docs](request_cc_docs.md)

### `failed`

```
                                           bucket_name, object_name)) {
    std::cerr << "failed to build url. error=" << err
              << ". This...
```

[↑ Back to docs](request_cc_docs.md)

### `false`

```
static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;

```

[↑ Back to docs](request_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `find`

```
  if (awsRegexMatch(host, AWS_ELB_ENDPOINT_REGEX)) {
    std::string token = host.substr(0, host.rfind(".elb.amazonaws.com") - 1);
    std::string reg...
```

[↑ Back to docs](request_cc_docs.md)

### `fips`

```
  if (host == "s3-us-gov-west-1.amazonaws.com" ||
      host == "s3-fips-us-gov-west-1.amazonaws.com") {
    region_in_host = "us-gov-west-1";
```

[↑ Back to docs](request_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)


## G

### `GetBucketLocation`

```

      // GetBucketLocation API requires path style in Amazon AWS S3.
      query_params.Contains("location") ||
```

[↑ Back to docs](request_cc_docs.md)

### `getline`

```
  std::string token;
  while (std::getline(str_stream, token, '.')) {
    if (token.back() == '-' || token.back() == '_') return false;
```

[↑ Back to docs](request_cc_docs.md)

### `gov`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)


## H

### `HOSTNAME_REGEX`

```
    "(s3(-(?!_)[a-z_\\d]+)*\\.))";
static const std::regex HOSTNAME_REGEX(
    "^((?!-)(?!_)[a-z_\\d-]{1,63}\\.)*"
```

[↑ Back to docs](request_cc_docs.md)

### `HTTPS`

```
  if (utils::Contains(aws_s3_prefix, "s3-accesspoint") && !https) {
    return error::Error("use HTTPS scheme for host " + host);
  }
```

[↑ Back to docs](request_cc_docs.md)

### `Host`

```
void Request::BuildHeaders(http::Url& url, creds::Provider* const provider) {
  headers.Add("Host", url.HostHeaderValue());
  headers.Add("User-Agent"...
```

[↑ Back to docs](request_cc_docs.md)

### `HostHeaderValue`

```
void Request::BuildHeaders(http::Url& url, creds::Provider* const provider) {
  headers.Add("Host", url.HostHeaderValue());
  headers.Add("User-Agent"...
```

[↑ Back to docs](request_cc_docs.md)

### `happen`

```
    std::cerr << "failed to build url. error=" << err
              << ". This should not happen" << std::endl;
    std::terminate();
```

[↑ Back to docs](request_cc_docs.md)

### `headers`

```
Request::Request(http::Method method, std::string region, BaseUrl& baseurl,
                 utils::Multimap extra_headers,
                 utils::Mu...
```

[↑ Back to docs](request_cc_docs.md)

### `host`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_cc_docs.md)

### `hostname`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_cc_docs.md)

### `https`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](request_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](request_cc_docs.md)

### `icase`

```
    "((?!_)(?!-)[a-z_\\d-]{1,63})$",
    std::regex_constants::icase);
static const std::regex AWS_ENDPOINT_REGEX(".*\\.amazonaws\\.com(|\\.cn)$",
```

[↑ Back to docs](request_cc_docs.md)

### `ignore_cert_check`

```
  request.debug = debug;
  request.ignore_cert_check = ignore_cert_check;
  request.ssl_cert_file = ssl_cert_file;
```

[↑ Back to docs](request_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `include`

```

#include "miniocpp/request.h"

```

[↑ Back to docs](request_cc_docs.md)

### `invalid`

```
  if (!awsRegexMatch(host, AWS_S3_ENDPOINT_REGEX)) {
    return error::Error("invalid Amazon AWS host " + host);
  }
```

[↑ Back to docs](request_cc_docs.md)

### `iosfwd`

```
#include <exception>
#include <iosfwd>
#include <iostream>
```

[↑ Back to docs](request_cc_docs.md)

### `iostream`

```
#include <iosfwd>
#include <iostream>
#include <ostream>
```

[↑ Back to docs](request_cc_docs.md)


## J

### `Join`

```

  aws_domain_suffix = utils::Join(tokens, ".");

```

[↑ Back to docs](request_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_cc_docs.md)

### `Length`

```
    case http::Method::kPost:
      headers.Add("Content-Length", std::to_string(body.size()));
      if (!headers.Contains("Content-Type")) {
```

[↑ Back to docs](request_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `length`

```
  std::regex_search(host, match, AWS_S3_PREFIX_REGEX);
  aws_s3_prefix = host.substr(0, static_cast<size_t>(match.length()));

```

[↑ Back to docs](request_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](request_cc_docs.md)

### `location`

```
      // GetBucketLocation API requires path style in Amazon AWS S3.
      query_params.Contains("location") ||

```

[↑ Back to docs](request_cc_docs.md)


## M

### `MD5`

```

  bool md5sum_added = headers.Contains("Content-MD5");
  std::string md5sum;
```

[↑ Back to docs](request_cc_docs.md)

### `Md5sumHash`

```
      } else if (!md5sum_added) {
        md5sum = utils::Md5sumHash(body);
      }
```

[↑ Back to docs](request_cc_docs.md)

### `Method`

```

error::Error BaseUrl::BuildUrl(http::Url& url, http::Method method,
                               const std::string& region,
```

[↑ Back to docs](request_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)

### `Multimap`

```
                               const std::string& region,
                               const utils::Multimap& query_params,
                        ...
```

[↑ Back to docs](request_cc_docs.md)

### `match`

```

  std::smatch match;
  std::regex_search(host, match, AWS_S3_PREFIX_REGEX);
```

[↑ Back to docs](request_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `md5sum`

```

  bool md5sum_added = headers.Contains("Content-MD5");
  std::string md5sum;
```

[↑ Back to docs](request_cc_docs.md)

### `md5sum_added`

```

  bool md5sum_added = headers.Contains("Content-MD5");
  std::string md5sum;
```

[↑ Back to docs](request_cc_docs.md)

### `method`

```

error::Error BaseUrl::BuildUrl(http::Url& url, http::Method method,
                               const std::string& region,
```

[↑ Back to docs](request_cc_docs.md)

### `might`

```

  // If token is "dualstack", then region might be in next token.
  if (token == "dualstack") token = tokens[2];
```

[↑ Back to docs](request_cc_docs.md)

### `minio`

```

#include "miniocpp/request.h"

```

[↑ Back to docs](request_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/request.h"

```

[↑ Back to docs](request_cc_docs.md)

### `missing`

```
      !utils::EndsWith(aws_s3_prefix, "s3-accelerate.") && region.empty()) {
    return error::Error("region missing in Amazon S3 China endpoint " + h...
```

[↑ Back to docs](request_cc_docs.md)

### `move`

```
BaseUrl::BaseUrl(std::string host, bool https, std::string region)
    : https(https), region(std::move(region)) {
  const http::Url url = http::Url::...
```

[↑ Back to docs](request_cc_docs.md)

### `must`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)


## N

### `Now`

```

  date = utils::UtcTime::Now();
  headers.Add("x-amz-date", date.ToAmzDate());
```

[↑ Back to docs](request_cc_docs.md)

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](request_cc_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](request_cc_docs.md)

### `next`

```

  // If token is "dualstack", then region might be in next token.
  if (token == "dualstack") token = tokens[2];
```

[↑ Back to docs](request_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `nullptr`

```
      }
      if (provider != nullptr) {
        sha256 = utils::Sha256Hash(body);
```

[↑ Back to docs](request_cc_docs.md)

### `number`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)


## O

### `object`

```
                               const std::string& bucket_name,
                               const std::string& object_name) {
  if (err_) return err...
```

[↑ Back to docs](request_cc_docs.md)

### `object_name`

```
                               const std::string& bucket_name,
                               const std::string& object_name) {
  if (err_) return err...
```

[↑ Back to docs](request_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_cc_docs.md)

### `octet`

```
      if (!headers.Contains("Content-Type")) {
        headers.Add("Content-Type", "application/octet-stream");
      }
```

[↑ Back to docs](request_cc_docs.md)

### `only`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)

### `optional`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_cc_docs.md)

### `ostream`

```
#include <iosfwd>
#include <iostream>
#include <ostream>
```

[↑ Back to docs](request_cc_docs.md)


## P

### `Parse`

```
    : https(https), region(std::move(region)) {
  const http::Url url = http::Url::Parse(host);
  if (!url.path.empty() || !url.query_string.empty()) ...
```

[↑ Back to docs](request_cc_docs.md)

### `Provider`

```

void Request::BuildHeaders(http::Url& url, creds::Provider* const provider) {
  headers.Add("Host", url.HostHeaderValue());
```

[↑ Back to docs](request_cc_docs.md)

### `passed`

```

  // If token is equal to "amazonaws", region is not passed in the host.
  if (token == "amazonaws") return {};
```

[↑ Back to docs](request_cc_docs.md)

### `path`

```
  const http::Url url = http::Url::Parse(host);
  if (!url.path.empty() || !url.query_string.empty()) {
    this->err_ = error::Error(
```

[↑ Back to docs](request_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)

### `port`

```
    this->err_ = error::Error(
        "host value must contain only hostname and optional port number");
    return;
```

[↑ Back to docs](request_cc_docs.md)

### `progress_userdata`

```
  request.progressfunc = progressfunc;
  request.progress_userdata = progress_userdata;
  request.debug = debug;
```

[↑ Back to docs](request_cc_docs.md)

### `progressfunc`

```
  request.userdata = userdata;
  request.progressfunc = progressfunc;
  request.progress_userdata = progress_userdata;
```

[↑ Back to docs](request_cc_docs.md)

### `provider`

```
#include "miniocpp/http.h"
#include "miniocpp/providers.h"
#include "miniocpp/signer.h"
```

[↑ Back to docs](request_cc_docs.md)

### `providers`

```
#include "miniocpp/http.h"
#include "miniocpp/providers.h"
#include "miniocpp/signer.h"
```

[↑ Back to docs](request_cc_docs.md)

### `push_back`

```
  std::vector<std::string> tokens;
  while (std::getline(str_stream, token, '.')) tokens.push_back(token);

```

[↑ Back to docs](request_cc_docs.md)


## Q

### `query_params`

```
                               const std::string& region,
                               const utils::Multimap& query_params,
                        ...
```

[↑ Back to docs](request_cc_docs.md)

### `query_string`

```
  const http::Url url = http::Url::Parse(host);
  if (!url.path.empty() || !url.query_string.empty()) {
    this->err_ = error::Error(
```

[↑ Back to docs](request_cc_docs.md)


## R

### `REGION_REGEX`

```
                                            std::regex_constants::icase);
static const std::regex REGION_REGEX("^((?!_)(?!-)[a-z_\\d-]{1,63})$",
     ...
```

[↑ Back to docs](request_cc_docs.md)

### `Request`

```

Request::Request(http::Method method, std::string region, BaseUrl& baseurl,
                 utils::Multimap extra_headers,
```

[↑ Back to docs](request_cc_docs.md)

### `Return`

```

  // Return token as region.
  return token;
```

[↑ Back to docs](request_cc_docs.md)

### `regex`

```
#include <ostream>
#include <regex>
#include <sstream>
```

[↑ Back to docs](request_cc_docs.md)

### `regex_constants`

```
    "((?!_)(?!-)[a-z_\\d-]{1,63})$",
    std::regex_constants::icase);
static const std::regex AWS_ENDPOINT_REGEX(".*\\.amazonaws\\.com(|\\.cn)$",
```

[↑ Back to docs](request_cc_docs.md)

### `regex_search`

```
static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;

```

[↑ Back to docs](request_cc_docs.md)

### `region`

```
error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
                ...
```

[↑ Back to docs](request_cc_docs.md)

### `region_in_host`

```
    std::string token = host.substr(0, host.rfind(".elb.amazonaws.com") - 1);
    std::string region_in_host = token.substr(token.rfind('.') + 1);
   ...
```

[↑ Back to docs](request_cc_docs.md)

### `replace`

```

    if (enforce_path_style) host.replace(host.find("-accelerate"), 11, "");
  }
```

[↑ Back to docs](request_cc_docs.md)

### `request`

```

#include "miniocpp/request.h"

```

[↑ Back to docs](request_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `requires`

```
  bool enforce_path_style = (
      // CreateBucket API requires path style in Amazon AWS S3.
      (method == http::Method::kPut && object_name.empty...
```

[↑ Back to docs](request_cc_docs.md)

### `return`

```
static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;

```

[↑ Back to docs](request_cc_docs.md)

### `rfind`

```
  if (awsRegexMatch(host, AWS_ELB_ENDPOINT_REGEX)) {
    std::string token = host.substr(0, host.rfind(".elb.amazonaws.com") - 1);
    std::string reg...
```

[↑ Back to docs](request_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](request_cc_docs.md)

### `SSL`

```
      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
      (utils::Contains(bucket_name, '.'...
```

[↑ Back to docs](request_cc_docs.md)

### `SUCCESS`

```
                        std::string& aws_domain_suffix, bool& dualstack) {
  if (!awsRegexMatch(host, HOSTNAME_REGEX)) return error::SUCCESS;

```

[↑ Back to docs](request_cc_docs.md)

### `Security`

```
    if (!creds.session_token.empty()) {
      headers.Add("X-Amz-Security-Token", creds.session_token);
    }
```

[↑ Back to docs](request_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)

### `Sha256Hash`

```
      if (provider != nullptr) {
        sha256 = utils::Sha256Hash(body);
      } else if (!md5sum_added) {
```

[↑ Back to docs](request_cc_docs.md)

### `SignV4S3`

```

    signer::SignV4S3(method, url.path, region, headers, query_params,
                     creds.access_key, creds.secret_key, sha256, date);
```

[↑ Back to docs](request_cc_docs.md)

### `StartsWith`

```
  std::string domain_suffix = this->aws_domain_suffix;
  if (utils::StartsWith(s3_prefix, "s3.") ||
      utils::StartsWith(s3_prefix, "s3-")) {
```

[↑ Back to docs](request_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_cc_docs.md)

### `s3_prefix`

```
error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
                ...
```

[↑ Back to docs](request_cc_docs.md)

### `scheme`

```
  if (utils::Contains(aws_s3_prefix, "s3-accesspoint") && !https) {
    return error::Error("use HTTPS scheme for host " + host);
  }
```

[↑ Back to docs](request_cc_docs.md)

### `secret_key`

```
    signer::SignV4S3(method, url.path, region, headers, query_params,
                     creds.access_key, creds.secret_key, sha256, date);
  }
```

[↑ Back to docs](request_cc_docs.md)

### `session_token`

```
    creds::Credentials creds = provider->Fetch();
    if (!creds.session_token.empty()) {
      headers.Add("X-Amz-Security-Token", creds.session_toke...
```

[↑ Back to docs](request_cc_docs.md)

### `sha256`

```
      if (provider != nullptr) {
        sha256 = utils::Sha256Hash(body);
      } else if (!md5sum_added) {
```

[↑ Back to docs](request_cc_docs.md)

### `should`

```
    std::cerr << "failed to build url. error=" << err
              << ". This should not happen" << std::endl;
    std::terminate();
```

[↑ Back to docs](request_cc_docs.md)

### `signer`

```
#include "miniocpp/providers.h"
#include "miniocpp/signer.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](request_cc_docs.md)

### `size`

```
  std::regex_search(host, match, AWS_S3_PREFIX_REGEX);
  aws_s3_prefix = host.substr(0, static_cast<size_t>(match.length()));

```

[↑ Back to docs](request_cc_docs.md)

### `size_t`

```
  std::regex_search(host, match, AWS_S3_PREFIX_REGEX);
  aws_s3_prefix = host.substr(0, static_cast<size_t>(match.length()));

```

[↑ Back to docs](request_cc_docs.md)

### `smatch`

```

  std::smatch match;
  std::regex_search(host, match, AWS_S3_PREFIX_REGEX);
```

[↑ Back to docs](request_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_cc_docs.md)

### `ssl_cert_file`

```
  request.ignore_cert_check = ignore_cert_check;
  request.ssl_cert_file = ssl_cert_file;

```

[↑ Back to docs](request_cc_docs.md)

### `sstream`

```
#include <regex>
#include <sstream>
#include <string>
```

[↑ Back to docs](request_cc_docs.md)

### `static`

```

static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
```

[↑ Back to docs](request_cc_docs.md)

### `static_cast`

```
  std::regex_search(host, match, AWS_S3_PREFIX_REGEX);
  aws_s3_prefix = host.substr(0, static_cast<size_t>(match.length()));

```

[↑ Back to docs](request_cc_docs.md)

### `std`

```

static const std::string AWS_S3_PREFIX =
    "^(((bucket\\.|accesspoint\\.)"
```

[↑ Back to docs](request_cc_docs.md)

### `str_stream`

```

  std::stringstream str_stream(value.data());
  std::string token;
```

[↑ Back to docs](request_cc_docs.md)

### `stream`

```
#include <iosfwd>
#include <iostream>
#include <ostream>
```

[↑ Back to docs](request_cc_docs.md)

### `string`

```
#include <sstream>
#include <string>
#include <type_traits>
```

[↑ Back to docs](request_cc_docs.md)

### `string_view`

```

static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;
```

[↑ Back to docs](request_cc_docs.md)

### `stringstream`

```

  std::stringstream str_stream(value.data());
  std::string token;
```

[↑ Back to docs](request_cc_docs.md)

### `style`

```
  }
  this->virtual_style = !this->aws_domain_suffix.empty() ||
                        utils::EndsWith(this->host, "aliyuncs.com");
```

[↑ Back to docs](request_cc_docs.md)

### `substr`

```
  if (awsRegexMatch(host, AWS_ELB_ENDPOINT_REGEX)) {
    std::string token = host.substr(0, host.rfind(".elb.amazonaws.com") - 1);
    std::string reg...
```

[↑ Back to docs](request_cc_docs.md)

### `switch`

```

  switch (method) {
    case http::Method::kPut:
```

[↑ Back to docs](request_cc_docs.md)


## T

### `This`

```
    std::cerr << "failed to build url. error=" << err
              << ". This should not happen" << std::endl;
    std::terminate();
```

[↑ Back to docs](request_cc_docs.md)

### `ToAmzDate`

```
  date = utils::UtcTime::Now();
  headers.Add("x-amz-date", date.ToAmzDate());

```

[↑ Back to docs](request_cc_docs.md)

### `ToHttpRequest`

```

http::Request Request::ToHttpRequest(creds::Provider* const provider) {
  http::Url url;
```

[↑ Back to docs](request_cc_docs.md)

### `ToQueryString`

```
  url = http::Url(https, std::string(this->host), port, "/",
                  query_params.ToQueryString());

```

[↑ Back to docs](request_cc_docs.md)

### `Token`

```
    if (!creds.session_token.empty()) {
      headers.Add("X-Amz-Security-Token", creds.session_token);
    }
```

[↑ Back to docs](request_cc_docs.md)

### `Type`

```
      headers.Add("Content-Length", std::to_string(body.size()));
      if (!headers.Contains("Content-Type")) {
        headers.Add("Content-Type", "...
```

[↑ Back to docs](request_cc_docs.md)

### `terminate`

```
              << ". This should not happen" << std::endl;
    std::terminate();
  }
```

[↑ Back to docs](request_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_cc_docs.md)

### `then`

```

  // If token is "dualstack", then region might be in next token.
  if (token == "dualstack") token = tokens[2];
```

[↑ Back to docs](request_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `to_string`

```
    case http::Method::kPost:
      headers.Add("Content-Length", std::to_string(body.size()));
      if (!headers.Contains("Content-Type")) {
```

[↑ Back to docs](request_cc_docs.md)

### `token`

```
  std::stringstream str_stream(value.data());
  std::string token;
  while (std::getline(str_stream, token, '.')) {
```

[↑ Back to docs](request_cc_docs.md)

### `tokens`

```
  std::string token;
  std::vector<std::string> tokens;
  while (std::getline(str_stream, token, '.')) tokens.push_back(token);
```

[↑ Back to docs](request_cc_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](request_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>
#include <vector>
```

[↑ Back to docs](request_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `Url`

```

BaseUrl::BaseUrl(std::string host, bool https, std::string region)
    : https(https), region(std::move(region)) {
```

[↑ Back to docs](request_cc_docs.md)

### `Use`

```

      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
```

[↑ Back to docs](request_cc_docs.md)

### `User`

```
  headers.Add("Host", url.HostHeaderValue());
  headers.Add("User-Agent", user_agent);

```

[↑ Back to docs](request_cc_docs.md)

### `UtcTime`

```

  date = utils::UtcTime::Now();
  headers.Add("x-amz-date", date.ToAmzDate());
```

[↑ Back to docs](request_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_cc_docs.md)

### `url`

```
    : https(https), region(std::move(region)) {
  const http::Url url = http::Url::Parse(host);
  if (!url.path.empty() || !url.query_string.empty()) ...
```

[↑ Back to docs](request_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `user_agent`

```
  headers.Add("Host", url.HostHeaderValue());
  headers.Add("User-Agent", user_agent);

```

[↑ Back to docs](request_cc_docs.md)

### `userdata`

```
  request.datafunc = datafunc;
  request.userdata = userdata;
  request.progressfunc = progressfunc;
```

[↑ Back to docs](request_cc_docs.md)

### `utils`

```
#include "miniocpp/signer.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](request_cc_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_cc_docs.md)

### `validation`

```
      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
      (utils::Contains(bucket_name, '.'...
```

[↑ Back to docs](request_cc_docs.md)

### `value`

```

static bool awsRegexMatch(std::string_view value, const std::regex& regex) {
  if (!std::regex_search(value.data(), regex)) return false;
```

[↑ Back to docs](request_cc_docs.md)

### `vector`

```
#include <type_traits>
#include <vector>

```

[↑ Back to docs](request_cc_docs.md)

### `virtual_style`

```
  }
  this->virtual_style = !this->aws_domain_suffix.empty() ||
                        utils::EndsWith(this->host, "aliyuncs.com");
```

[↑ Back to docs](request_cc_docs.md)

### `void`

```

void BaseUrl::BuildListBucketsUrl(http::Url& url, const std::string& region) {
  if (this->aws_domain_suffix.empty()) return;
```

[↑ Back to docs](request_cc_docs.md)

### `vpce`

```
    "^(((bucket\\.|accesspoint\\.)"
    "vpce(-(?!_)[a-z_\\d]+)+\\.s3\\.)|"
    "((?!s3)(?!-)(?!_)[a-z_\\d-]{1,63}\\.)"
```

[↑ Back to docs](request_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_cc_docs.md)

### `west`

```
  if (host == "s3-external-1.amazonaws.com") region_in_host = "us-east-1";
  if (host == "s3-us-gov-west-1.amazonaws.com" ||
      host == "s3-fips-us...
```

[↑ Back to docs](request_cc_docs.md)

### `which`

```

      // Use path style for bucket name containing '.' which causes
      // SSL certificate validation error.
```

[↑ Back to docs](request_cc_docs.md)

### `while`

```
  std::string token;
  while (std::getline(str_stream, token, '.')) {
    if (token.back() == '-' || token.back() == '_') return false;
```

[↑ Back to docs](request_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
