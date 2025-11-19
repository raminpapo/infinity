# Keywords Index: providers.cc

**Source:** `third_party/minio-cpp/src/providers.cc`
**Total Keywords:** 347

---


## A

### `AF_INET`

```
  struct addrinfo hints = {};
  hints.ai_family = AF_INET;
  hints.ai_socktype = SOCK_STREAM;
```

[↑ Back to docs](providers_cc_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_ACCESS_KEY`

```

  if (!utils::GetEnv(access_key, "AWS_ACCESS_KEY_ID")) {
    utils::GetEnv(access_key, "AWS_ACCESS_KEY");
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_ACCESS_KEY_ID`

```

  if (!utils::GetEnv(access_key, "AWS_ACCESS_KEY_ID")) {
    utils::GetEnv(access_key, "AWS_ACCESS_KEY");
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_CONTAINER_CREDENTIALS_FULL_URI`

```
  }
  utils::GetEnv(this->full_uri_, "AWS_CONTAINER_CREDENTIALS_FULL_URI");
}
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`

```
  utils::GetEnv(this->role_session_name_, "AWS_ROLE_SESSION_NAME");
  utils::GetEnv(this->relative_uri_, "AWS_CONTAINER_CREDENTIALS_RELATIVE_URI");
  ...
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_PROFILE`

```
  if (profile.empty()) {
    if (!utils::GetEnv(profile, "AWS_PROFILE")) profile = "default";
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_REGION`

```
  utils::GetEnv(this->token_file_, "AWS_WEB_IDENTITY_TOKEN_FILE");
  utils::GetEnv(this->aws_region_, "AWS_REGION");
  utils::GetEnv(this->role_arn_, ...
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_ROLE_ARN`

```
  utils::GetEnv(this->aws_region_, "AWS_REGION");
  utils::GetEnv(this->role_arn_, "AWS_ROLE_ARN");
  utils::GetEnv(this->role_session_name_, "AWS_ROL...
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_ROLE_SESSION_NAME`

```
  utils::GetEnv(this->role_arn_, "AWS_ROLE_ARN");
  utils::GetEnv(this->role_session_name_, "AWS_ROLE_SESSION_NAME");
  utils::GetEnv(this->relative_u...
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_SECRET_ACCESS_KEY`

```
  }
  if (!utils::GetEnv(secret_key, "AWS_SECRET_ACCESS_KEY")) {
    utils::GetEnv(secret_key, "AWS_SECRET_KEY");
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_SECRET_KEY`

```
  if (!utils::GetEnv(secret_key, "AWS_SECRET_ACCESS_KEY")) {
    utils::GetEnv(secret_key, "AWS_SECRET_KEY");
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_SESSION_TOKEN`

```
  }
  utils::GetEnv(session_token, "AWS_SESSION_TOKEN");

```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_SHARED_CREDENTIALS_FILE`

```
  if (filename.empty()) {
    if (!utils::GetEnv(filename, "AWS_SHARED_CREDENTIALS_FILE")) {
      filename = utils::GetHomeDir() + "/aws/credentials"...
```

[↑ Back to docs](providers_cc_docs.md)

### `AWS_WEB_IDENTITY_TOKEN_FILE`

```
  this->custom_endpoint_ = custom_endpoint;
  utils::GetEnv(this->token_file_, "AWS_WEB_IDENTITY_TOKEN_FILE");
  utils::GetEnv(this->aws_region_, "AWS...
```

[↑ Back to docs](providers_cc_docs.md)

### `AccessKeyId`

```
  std::string expiration = json["Expiration"];
  return Credentials{error::SUCCESS, json["AccessKeyId"],
                     json["SecretAccessKey"],...
```

[↑ Back to docs](providers_cc_docs.md)

### `Action`

```
  utils::Multimap map;
  map.Add("Action", "AssumeRole");
  map.Add("Version", "2011-06-15");
```

[↑ Back to docs](providers_cc_docs.md)

### `Add`

```
  utils::Multimap map;
  map.Add("Action", "AssumeRole");
  map.Add("Version", "2011-06-15");
```

[↑ Back to docs](providers_cc_docs.md)

### `All`

```

  return error::make<Credentials>("All providers fail to fetch credentials");
}
```

[↑ Back to docs](providers_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `Amz`

```
  headers.Add("Host", sts_endpoint_.host);
  headers.Add("X-Amz-Date", date.ToAmzDate());

```

[↑ Back to docs](providers_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRole`

```

AssumeRoleProvider::AssumeRoleProvider(
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleProvider`

```

AssumeRoleProvider::AssumeRoleProvider(
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleResult`

```
  } else {
    creds_ = Credentials::ParseXML(resp.body, "AssumeRoleResult");
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithCertificate`

```
  utils::Multimap map;
  map.Add("Action", "AssumeRoleWithCertificate");
  map.Add("Version", "2011-06-15");
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithCertificateResult`

```

  creds_ = Credentials::ParseXML(resp.body, "AssumeRoleWithCertificateResult");
  return creds_;
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithClientGrants`

```
  } else {
    map.Add("Action", "AssumeRoleWithClientGrants");
    map.Add("Token", jwt.token);
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithClientGrantsResult`

```
        resp.body, IsWebIdentity() ? "AssumeRoleWithWebIdentityResult"
                                   : "AssumeRoleWithClientGrantsResult");
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithLDAPIdentity`

```
  utils::Multimap map;
  map.Add("Action", "AssumeRoleWithLDAPIdentity");
  map.Add("Version", "2011-06-15");
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithLDAPIdentityResult`

```

  creds_ = Credentials::ParseXML(resp.body, "AssumeRoleWithLDAPIdentityResult");
  return creds_;
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithWebIdentity`

```
  if (IsWebIdentity()) {
    map.Add("Action", "AssumeRoleWithWebIdentity");
    map.Add("WebIdentityToken", jwt.token);
```

[↑ Back to docs](providers_cc_docs.md)

### `AssumeRoleWithWebIdentityResult`

```
    creds_ = Credentials::ParseXML(
        resp.body, IsWebIdentity() ? "AssumeRoleWithWebIdentityResult"
                                   : "Assum...
```

[↑ Back to docs](providers_cc_docs.md)

### `AwsConfigProvider`

```

AwsConfigProvider::AwsConfigProvider(std::string filename,
                                     std::string profile) {
```

[↑ Back to docs](providers_cc_docs.md)

### `access_key`

```

StaticProvider::StaticProvider(std::string access_key, std::string secret_key,
                               std::string session_token) {
```

[↑ Back to docs](providers_cc_docs.md)

### `access_key_`

```
    this->creds_ = Credentials{error::SUCCESS,
                               reader.Get(profile, "aws_access_key_id", ""),
                          ...
```

[↑ Back to docs](providers_cc_docs.md)

### `access_token`

```
          ifs.close();
          return Jwt(std::move(json["access_token"]), json["expires_in"]);
        },
```

[↑ Back to docs](providers_cc_docs.md)

### `addrinfo`

```
error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
  hints.ai_family = AF_INET;
```

[↑ Back to docs](providers_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `ai_addr`

```
  for (struct addrinfo* ai = res; ai != nullptr; ai = ai->ai_next) {
    std::string ip(inet_ntoa(((struct sockaddr_in*)ai->ai_addr)->sin_addr));
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `ai_family`

```
  struct addrinfo hints = {};
  hints.ai_family = AF_INET;
  hints.ai_socktype = SOCK_STREAM;
```

[↑ Back to docs](providers_cc_docs.md)

### `ai_next`

```

  for (struct addrinfo* ai = res; ai != nullptr; ai = ai->ai_next) {
    std::string ip(inet_ntoa(((struct sockaddr_in*)ai->ai_addr)->sin_addr));
```

[↑ Back to docs](providers_cc_docs.md)

### `ai_socktype`

```
  hints.ai_family = AF_INET;
  hints.ai_socktype = SOCK_STREAM;

```

[↑ Back to docs](providers_cc_docs.md)

### `alias`

```
MinioClientConfigProvider::MinioClientConfigProvider(std::string filename,
                                                     std::string alias) {
 ...
```

[↑ Back to docs](providers_cc_docs.md)

### `aliases`

```

  nlohmann::json aliases;
  if (json.contains("hosts")) {
```

[↑ Back to docs](providers_cc_docs.md)

### `amazonaws`

```
      url.https = true;
      url.host = "sts.amazonaws.com";
      if (!aws_region_.empty()) {
```

[↑ Back to docs](providers_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `application`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `arpa`

```
#else
#include <arpa/inet.h>
#include <netdb.h>
```

[↑ Back to docs](providers_cc_docs.md)

### `attached`

```
  if (role_names.empty()) {
    return error::Error(std::string("no IAM roles attached to EC2 service ") +
                        url.String());
```

[↑ Back to docs](providers_cc_docs.md)

### `auto`

```

  for (auto provider : providers_) {
    provider_ = provider;
```

[↑ Back to docs](providers_cc_docs.md)

### `aws`

```
    if (!utils::GetEnv(filename, "AWS_SHARED_CREDENTIALS_FILE")) {
      filename = utils::GetHomeDir() + "/aws/credentials";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `aws_access_key_id`

```
    this->creds_ = Credentials{error::SUCCESS,
                               reader.Get(profile, "aws_access_key_id", ""),
                          ...
```

[↑ Back to docs](providers_cc_docs.md)

### `aws_region_`

```
  utils::GetEnv(this->token_file_, "AWS_WEB_IDENTITY_TOKEN_FILE");
  utils::GetEnv(this->aws_region_, "AWS_REGION");
  utils::GetEnv(this->role_arn_, ...
```

[↑ Back to docs](providers_cc_docs.md)

### `aws_secret_access_key`

```
                               reader.Get(profile, "aws_access_key_id", ""),
                               reader.Get(profile, "aws_secret_access_key...
```

[↑ Back to docs](providers_cc_docs.md)

### `aws_session_token`

```
                               reader.Get(profile, "aws_secret_access_key", ""),
                               reader.Get(profile, "aws_session_token...
```

[↑ Back to docs](providers_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](providers_cc_docs.md)

### `body`

```

  this->body_ = map.ToQueryString();
  this->content_sha256_ = utils::Sha256Hash(body_);
```

[↑ Back to docs](providers_cc_docs.md)

### `body_`

```

  this->body_ = map.ToQueryString();
  this->content_sha256_ = utils::Sha256Hash(body_);
```

[↑ Back to docs](providers_cc_docs.md)

### `bool`

```

bool ClientGrantsProvider::IsWebIdentity() const { return false; }

```

[↑ Back to docs](providers_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `CertificateIdentityProvider`

```

CertificateIdentityProvider::CertificateIdentityProvider(
    http::Url sts_endpoint, std::string key_file, std::string cert_file,
```

[↑ Back to docs](providers_cc_docs.md)

### `ChainedProvider`

```

ChainedProvider::~ChainedProvider() {}

```

[↑ Back to docs](providers_cc_docs.md)

### `ClientGrantsProvider`

```

WebIdentityClientGrantsProvider::WebIdentityClientGrantsProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
```

[↑ Back to docs](providers_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `Code`

```
  nlohmann::json json = nlohmann::json::parse(resp.body);
  std::string code = json.value("Code", "Success");
  if (code != "Success") {
```

[↑ Back to docs](providers_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `Content`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](providers_cc_docs.md)

### `Credentials`

```

Credentials ChainedProvider::Fetch() {
  if (err_) return Credentials{err_};
```

[↑ Back to docs](providers_cc_docs.md)

### `c_str`

```
  struct addrinfo* res = nullptr;
  if ((status = getaddrinfo(host.c_str(), nullptr, &hints, &res)) != 0) {
    return error::Error(std::string("getad...
```

[↑ Back to docs](providers_cc_docs.md)

### `cert_file`

```
CertificateIdentityProvider::CertificateIdentityProvider(
    http::Url sts_endpoint, std::string key_file, std::string cert_file,
    std::string ssl...
```

[↑ Back to docs](providers_cc_docs.md)

### `cert_file_`

```
  key_file_ = key_file;
  cert_file_ = cert_file;
  ssl_cert_file_ = ssl_cert_file;
```

[↑ Back to docs](providers_cc_docs.md)

### `certificate`

```
  if (key_file.empty() || cert_file.empty()) {
    this->err_ = error::Error("client key and certificate must be provided");
    return;
```

[↑ Back to docs](providers_cc_docs.md)

### `client`

```
    this->creds_ = error::make<Credentials>(
        "alias " + alias + " not found in MinIO client configuration file " +
        filename);
```

[↑ Back to docs](providers_cc_docs.md)

### `close`

```
  nlohmann::json json = nlohmann::json::parse(ifs);
  ifs.close();

```

[↑ Back to docs](providers_cc_docs.md)

### `code`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `config`

```
                                                     std::string alias) {
  if (filename.empty()) filename = utils::GetHomeDir() + "/.mc/config.json";...
```

[↑ Back to docs](providers_cc_docs.md)

### `configuration`

```
    this->creds_ =
        error::make<Credentials>("invalid configuration in file " + filename);
    return;
```

[↑ Back to docs](providers_cc_docs.md)

### `const`

```

error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
```

[↑ Back to docs](providers_cc_docs.md)

### `contains`

```
  nlohmann::json aliases;
  if (json.contains("hosts")) {
    aliases = json["hosts"];
```

[↑ Back to docs](providers_cc_docs.md)

### `content_sha256_`

```
  this->body_ = map.ToQueryString();
  this->content_sha256_ = utils::Sha256Hash(body_);
}
```

[↑ Back to docs](providers_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](providers_cc_docs.md)

### `credentials`

```

#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
```

[↑ Back to docs](providers_cc_docs.md)

### `creds`

```

namespace minio::creds {

```

[↑ Back to docs](providers_cc_docs.md)

### `creds_`

```

  if (creds_) return creds_;

```

[↑ Back to docs](providers_cc_docs.md)

### `custom_endpoint`

```

IamAwsProvider::IamAwsProvider(http::Url custom_endpoint) {
  this->custom_endpoint_ = custom_endpoint;
```

[↑ Back to docs](providers_cc_docs.md)

### `custom_endpoint_`

```
IamAwsProvider::IamAwsProvider(http::Url custom_endpoint) {
  this->custom_endpoint_ = custom_endpoint;
  utils::GetEnv(this->token_file_, "AWS_WEB_ID...
```

[↑ Back to docs](providers_cc_docs.md)


## D

### `DEFAULT_DURATION_SECONDS`

```

  if (duration_seconds < DEFAULT_DURATION_SECONDS) {
    duration_seconds = DEFAULT_DURATION_SECONDS;
```

[↑ Back to docs](providers_cc_docs.md)

### `Date`

```
  headers.Add("Host", sts_endpoint_.host);
  headers.Add("X-Amz-Date", date.ToAmzDate());

```

[↑ Back to docs](providers_cc_docs.md)

### `DurationSeconds`

```
  map.Add("Version", "2011-06-15");
  map.Add("DurationSeconds", std::to_string(duration_seconds));
  if (!role_arn.empty()) map.Add("RoleArn", role_a...
```

[↑ Back to docs](providers_cc_docs.md)

### `data`

```
      url.host = "169.254.169.254";
      url.path = "/latest/meta-data/iam/security-credentials/";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `date`

```

  utils::UtcTime date = utils::UtcTime::Now();
  utils::Multimap headers;
```

[↑ Back to docs](providers_cc_docs.md)

### `default`

```
  if (profile.empty()) {
    if (!utils::GetEnv(profile, "AWS_PROFILE")) profile = "default";
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `define`

```
#ifdef _WIN32
#define _WINSOCK_DEPRECATED_NO_WARNINGS
#endif
```

[↑ Back to docs](providers_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](providers_cc_docs.md)

### `duration_seconds`

```
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds, std::string policy, std::string region,...
```

[↑ Back to docs](providers_cc_docs.md)

### `duration_seconds_`

```
  this->sts_endpoint_ = sts_endpoint;
  this->duration_seconds_ = duration_seconds;
  this->policy_ = policy;
```

[↑ Back to docs](providers_cc_docs.md)


## E

### `EC2`

```
  if (role_names.empty()) {
    return error::Error(std::string("no IAM roles attached to EC2 service ") +
                        url.String());
```

[↑ Back to docs](providers_cc_docs.md)

### `EnvAwsProvider`

```

EnvAwsProvider::EnvAwsProvider() {
  std::string access_key;
```

[↑ Back to docs](providers_cc_docs.md)

### `EnvMinioProvider`

```

EnvMinioProvider::EnvMinioProvider() {
  std::string access_key;
```

[↑ Back to docs](providers_cc_docs.md)

### `Error`

```

error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
```

[↑ Back to docs](providers_cc_docs.md)

### `Execute`

```
  req.body = body_;
  http::Response resp = req.Execute();
  if (!resp) {
```

[↑ Back to docs](providers_cc_docs.md)

### `Expiration`

```

  std::string expiration = json["Expiration"];
  return Credentials{error::SUCCESS, json["AccessKeyId"],
```

[↑ Back to docs](providers_cc_docs.md)

### `ExternalId`

```
  if (!policy.empty()) map.Add("Policy", policy);
  if (!external_id.empty()) map.Add("ExternalId", external_id);

```

[↑ Back to docs](providers_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `else`

```
#include <ws2tcpip.h>
#else
#include <arpa/inet.h>
```

[↑ Back to docs](providers_cc_docs.md)

### `empty`

```
                                     std::string profile) {
  if (filename.empty()) {
    if (!utils::GetEnv(filename, "AWS_SHARED_CREDENTIALS_FILE"))...
```

[↑ Back to docs](providers_cc_docs.md)

### `endif`

```
#define _WINSOCK_DEPRECATED_NO_WARNINGS
#endif

```

[↑ Back to docs](providers_cc_docs.md)

### `endpoint`

```
AssumeRoleProvider::AssumeRoleProvider(
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds,...
```

[↑ Back to docs](providers_cc_docs.md)

### `erase`

```
    role_names.push_back(lines.substr(0, pos));
    lines.erase(0, pos + 1);
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `err`

```
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](providers_cc_docs.md)

### `err_`

```
Credentials ChainedProvider::Fetch() {
  if (err_) return Credentials{err_};

```

[↑ Back to docs](providers_cc_docs.md)

### `error`

```
#include "miniocpp/credentials.h"
#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](providers_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `expiration`

```

  std::string expiration = json["Expiration"];
  return Credentials{error::SUCCESS, json["AccessKeyId"],
```

[↑ Back to docs](providers_cc_docs.md)

### `expires_in`

```
          ifs.close();
          return Jwt(std::move(json["access_token"]), json["expires_in"]);
        },
```

[↑ Back to docs](providers_cc_docs.md)

### `expiry`

```
unsigned int WebIdentityClientGrantsProvider::getDurationSeconds(
    unsigned int expiry) const {
  if (duration_seconds_) expiry = duration_seconds_...
```

[↑ Back to docs](providers_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `external_id`

```
    std::string role_arn, std::string role_session_name,
    std::string external_id) {
  this->sts_endpoint_ = sts_endpoint;
```

[↑ Back to docs](providers_cc_docs.md)


## F

### `Fetch`

```

Credentials ChainedProvider::Fetch() {
  if (err_) return Credentials{err_};
```

[↑ Back to docs](providers_cc_docs.md)

### `FromISO8601UTC`

```
                     json["SecretAccessKey"], json["Token"],
                     utils::UtcTime::FromISO8601UTC(expiration.c_str())};
}
```

[↑ Back to docs](providers_cc_docs.md)

### `fail`

```

  return error::make<Credentials>("All providers fail to fetch credentials");
}
```

[↑ Back to docs](providers_cc_docs.md)

### `failed`

```
  if (code != "Success") {
    return error::make<Credentials>(url.String() + " failed with code " + code +
                                    " and ...
```

[↑ Back to docs](providers_cc_docs.md)

### `false`

```

bool ClientGrantsProvider::IsWebIdentity() const { return false; }

```

[↑ Back to docs](providers_cc_docs.md)

### `fetch`

```

  return error::make<Credentials>("All providers fail to fetch credentials");
}
```

[↑ Back to docs](providers_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `filename`

```

AwsConfigProvider::AwsConfigProvider(std::string filename,
                                     std::string profile) {
```

[↑ Back to docs](providers_cc_docs.md)

### `find`

```
  size_t pos;
  while ((pos = lines.find("\n")) != std::string::npos) {
    role_names.push_back(lines.substr(0, pos));
```

[↑ Back to docs](providers_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `form`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `found`

```
    this->creds_ = error::make<Credentials>(
        "alias " + alias + " not found in MinIO client configuration file " +
        filename);
```

[↑ Back to docs](providers_cc_docs.md)

### `free`

```

  freeaddrinfo(res);  // free the linked list

```

[↑ Back to docs](providers_cc_docs.md)

### `freeaddrinfo`

```

  freeaddrinfo(res);  // free the linked list

```

[↑ Back to docs](providers_cc_docs.md)

### `front`

```
  utils::GetEnv(this->relative_uri_, "AWS_CONTAINER_CREDENTIALS_RELATIVE_URI");
  if (!this->relative_uri_.empty() && this->relative_uri_.front() != '...
```

[↑ Back to docs](providers_cc_docs.md)

### `fstream`

```

#include <fstream>
#include <iosfwd>
```

[↑ Back to docs](providers_cc_docs.md)

### `full_uri_`

```
  }
  utils::GetEnv(this->full_uri_, "AWS_CONTAINER_CREDENTIALS_FULL_URI");
}
```

[↑ Back to docs](providers_cc_docs.md)


## G

### `Get`

```

  if (!utils::GetEnv(access_key, "AWS_ACCESS_KEY_ID")) {
    utils::GetEnv(access_key, "AWS_ACCESS_KEY");
```

[↑ Back to docs](providers_cc_docs.md)

### `GetEnv`

```

  if (!utils::GetEnv(access_key, "AWS_ACCESS_KEY_ID")) {
    utils::GetEnv(access_key, "AWS_ACCESS_KEY");
```

[↑ Back to docs](providers_cc_docs.md)

### `GetHomeDir`

```
    if (!utils::GetEnv(filename, "AWS_SHARED_CREDENTIALS_FILE")) {
      filename = utils::GetHomeDir() + "/aws/credentials";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `gai_strerror`

```
  if ((status = getaddrinfo(host.c_str(), nullptr, &hints, &res)) != 0) {
    return error::Error(std::string("getaddrinfo: ") + gai_strerror(status))...
```

[↑ Back to docs](providers_cc_docs.md)

### `getaddrinfo`

```
  struct addrinfo* res = nullptr;
  if ((status = getaddrinfo(host.c_str(), nullptr, &hints, &res)) != 0) {
    return error::Error(std::string("getad...
```

[↑ Back to docs](providers_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_cc_docs.md)


## H

### `HTTPS`

```
  if (!sts_endpoint.https) {
    this->err_ = error::Error("sts endpoint scheme must be HTTPS");
    return;
```

[↑ Back to docs](providers_cc_docs.md)

### `Host`

```

error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
```

[↑ Back to docs](providers_cc_docs.md)

### `headers`

```
  utils::UtcTime date = utils::UtcTime::Now();
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
```

[↑ Back to docs](providers_cc_docs.md)

### `hints`

```
error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
  hints.ai_family = AF_INET;
```

[↑ Back to docs](providers_cc_docs.md)

### `host`

```

error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
```

[↑ Back to docs](providers_cc_docs.md)

### `hosts`

```
  nlohmann::json aliases;
  if (json.contains("hosts")) {
    aliases = json["hosts"];
```

[↑ Back to docs](providers_cc_docs.md)

### `hpp`

```
#include <list>
#include <nlohmann/json.hpp>
#include <string>
```

[↑ Back to docs](providers_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_cc_docs.md)

### `https`

```
    if (!url) {
      url.https = true;
      url.host = "sts.amazonaws.com";
```

[↑ Back to docs](providers_cc_docs.md)


## I

### `IAM`

```
  if (role_names.empty()) {
    return error::Error(std::string("no IAM roles attached to EC2 service ") +
                        url.String());
```

[↑ Back to docs](providers_cc_docs.md)

### `INIReader`

```

#include <INIReader.h>

```

[↑ Back to docs](providers_cc_docs.md)

### `IamAwsProvider`

```

IamAwsProvider::IamAwsProvider(http::Url custom_endpoint) {
  this->custom_endpoint_ = custom_endpoint;
```

[↑ Back to docs](providers_cc_docs.md)

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](providers_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](providers_cc_docs.md)

### `IsWebIdentity`

```

  if (IsWebIdentity()) {
    map.Add("Action", "AssumeRoleWithWebIdentity");
```

[↑ Back to docs](providers_cc_docs.md)

### `iam`

```
      url.host = "169.254.169.254";
      url.path = "/latest/meta-data/iam/security-credentials/";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `ifdef`

```

#ifdef _WIN32
#define _WINSOCK_DEPRECATED_NO_WARNINGS
```

[↑ Back to docs](providers_cc_docs.md)

### `ifs`

```

  std::ifstream ifs(filename);
  nlohmann::json json = nlohmann::json::parse(ifs);
```

[↑ Back to docs](providers_cc_docs.md)

### `ifstream`

```

  std::ifstream ifs(filename);
  nlohmann::json json = nlohmann::json::parse(ifs);
```

[↑ Back to docs](providers_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `include`

```

#include "miniocpp/providers.h"

```

[↑ Back to docs](providers_cc_docs.md)

### `inet`

```
#else
#include <arpa/inet.h>
#include <netdb.h>
```

[↑ Back to docs](providers_cc_docs.md)

### `inet_ntoa`

```
  for (struct addrinfo* ai = res; ai != nullptr; ai = ai->ai_next) {
    std::string ip(inet_ntoa(((struct sockaddr_in*)ai->ai_addr)->sin_addr));
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `int`

```
error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
  hints.ai_family = AF_INET;
```

[↑ Back to docs](providers_cc_docs.md)

### `invalid`

```
    this->creds_ =
        error::make<Credentials>("invalid configuration in file " + filename);
    return;
```

[↑ Back to docs](providers_cc_docs.md)

### `iosfwd`

```
#include <fstream>
#include <iosfwd>
#include <list>
```

[↑ Back to docs](providers_cc_docs.md)


## J

### `Jwt`

```
WebIdentityClientGrantsProvider::WebIdentityClientGrantsProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `JwtFunction`

```
WebIdentityClientGrantsProvider::WebIdentityClientGrantsProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `json`

```
#include <list>
#include <nlohmann/json.hpp>
#include <string>
```

[↑ Back to docs](providers_cc_docs.md)

### `jwt`

```
WebIdentityClientGrantsProvider::WebIdentityClientGrantsProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `jwtfunc`

```
WebIdentityClientGrantsProvider::WebIdentityClientGrantsProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `jwtfunc_`

```
    std::string policy, std::string role_arn, std::string role_session_name) {
  this->jwtfunc_ = jwtfunc;
  this->sts_endpoint_ = sts_endpoint;
```

[↑ Back to docs](providers_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `key`

```

StaticProvider::StaticProvider(std::string access_key, std::string secret_key,
                               std::string session_token) {
```

[↑ Back to docs](providers_cc_docs.md)

### `key_file`

```
CertificateIdentityProvider::CertificateIdentityProvider(
    http::Url sts_endpoint, std::string key_file, std::string cert_file,
    std::string ssl...
```

[↑ Back to docs](providers_cc_docs.md)

### `key_file_`

```
  sts_endpoint_.query_string = map.ToQueryString();
  key_file_ = key_file;
  cert_file_ = cert_file;
```

[↑ Back to docs](providers_cc_docs.md)


## L

### `LDAPPassword`

```
  map.Add("LDAPUsername", ldap_username);
  map.Add("LDAPPassword", ldap_password);
  this->sts_endpoint_.query_string = map.ToQueryString();
```

[↑ Back to docs](providers_cc_docs.md)

### `LDAPUsername`

```
  map.Add("Version", "2011-06-15");
  map.Add("LDAPUsername", ldap_username);
  map.Add("LDAPPassword", ldap_password);
```

[↑ Back to docs](providers_cc_docs.md)

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_cc_docs.md)

### `LdapIdentityProvider`

```

LdapIdentityProvider::LdapIdentityProvider(http::Url sts_endpoint,
                                           std::string ldap_username,
```

[↑ Back to docs](providers_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_cc_docs.md)

### `latest`

```
      url.host = "169.254.169.254";
      url.path = "/latest/meta-data/iam/security-credentials/";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `ldap_password`

```
                                           std::string ldap_username,
                                           std::string ldap_password) {
  this->...
```

[↑ Back to docs](providers_cc_docs.md)

### `ldap_username`

```
LdapIdentityProvider::LdapIdentityProvider(http::Url sts_endpoint,
                                           std::string ldap_username,
             ...
```

[↑ Back to docs](providers_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](providers_cc_docs.md)

### `lines`

```
  std::list<std::string> role_names;
  std::string lines = resp.body;
  size_t pos;
```

[↑ Back to docs](providers_cc_docs.md)

### `linked`

```

  freeaddrinfo(res);  // free the linked list

```

[↑ Back to docs](providers_cc_docs.md)

### `list`

```
#include <iosfwd>
#include <list>
#include <nlohmann/json.hpp>
```

[↑ Back to docs](providers_cc_docs.md)

### `loopback`

```
    if (!utils::StartsWith(ip, "127.")) {
      return error::Error(host + " is not loopback only host");
    }
```

[↑ Back to docs](providers_cc_docs.md)


## M

### `MAX_DURATION_SECONDS`

```
  if (duration_seconds_) expiry = duration_seconds_;
  if (expiry > MAX_DURATION_SECONDS) return MAX_DURATION_SECONDS;
  if (expiry == 0) return expir...
```

[↑ Back to docs](providers_cc_docs.md)

### `MINIO_ACCESS_KEY`

```

  utils::GetEnv(access_key, "MINIO_ACCESS_KEY");
  utils::GetEnv(secret_key, "MINIO_SECRET_KEY");
```

[↑ Back to docs](providers_cc_docs.md)

### `MINIO_ALIAS`

```
  if (alias.empty()) {
    if (!utils::GetEnv(alias, "MINIO_ALIAS")) alias = "s3";
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `MINIO_SECRET_KEY`

```
  utils::GetEnv(access_key, "MINIO_ACCESS_KEY");
  utils::GetEnv(secret_key, "MINIO_SECRET_KEY");
  this->creds_ =
```

[↑ Back to docs](providers_cc_docs.md)

### `MIN_DURATION_SECONDS`

```
  if (expiry == 0) return expiry;
  if (expiry < MIN_DURATION_SECONDS) return MIN_DURATION_SECONDS;
  return expiry;
```

[↑ Back to docs](providers_cc_docs.md)

### `Message`

```
                                    " and message " +
                                    json.value("Message", ""));
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `Method`

```

  http::Method method = http::Method::kPost;
  signer::SignV4STS(method, sts_endpoint_.path, region_, headers,
```

[↑ Back to docs](providers_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `MinioClientConfigProvider`

```

MinioClientConfigProvider::MinioClientConfigProvider(std::string filename,
                                                     std::string alias) {
```

[↑ Back to docs](providers_cc_docs.md)

### `Multimap`

```

  utils::Multimap map;
  map.Add("Action", "AssumeRole");
```

[↑ Back to docs](providers_cc_docs.md)

### `make`

```

  return error::make<Credentials>("All providers fail to fetch credentials");
}
```

[↑ Back to docs](providers_cc_docs.md)

### `map`

```

  utils::Multimap map;
  map.Add("Action", "AssumeRole");
```

[↑ Back to docs](providers_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `message`

```
    return error::make<Credentials>(url.String() + " failed with code " + code +
                                    " and message " +
               ...
```

[↑ Back to docs](providers_cc_docs.md)

### `meta`

```
      url.host = "169.254.169.254";
      url.path = "/latest/meta-data/iam/security-credentials/";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `method`

```

  http::Method method = http::Method::kPost;
  signer::SignV4STS(method, sts_endpoint_.path, region_, headers,
```

[↑ Back to docs](providers_cc_docs.md)

### `minio`

```

#include "miniocpp/providers.h"

```

[↑ Back to docs](providers_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/providers.h"

```

[↑ Back to docs](providers_cc_docs.md)

### `move`

```
                               std::string session_token) {
  this->creds_ = Credentials(error::SUCCESS, std::move(access_key),
                      ...
```

[↑ Back to docs](providers_cc_docs.md)

### `must`

```
  if (!sts_endpoint.https) {
    this->err_ = error::Error("sts endpoint scheme must be HTTPS");
    return;
```

[↑ Back to docs](providers_cc_docs.md)


## N

### `Now`

```

  utils::UtcTime date = utils::UtcTime::Now();
  utils::Multimap headers;
```

[↑ Back to docs](providers_cc_docs.md)

### `namespace`

```

namespace minio::creds {

```

[↑ Back to docs](providers_cc_docs.md)

### `netdb`

```
#include <arpa/inet.h>
#include <netdb.h>
#include <sys/socket.h>
```

[↑ Back to docs](providers_cc_docs.md)

### `nlohmann`

```
#include <list>
#include <nlohmann/json.hpp>
#include <string>
```

[↑ Back to docs](providers_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `npos`

```
  size_t pos;
  while ((pos = lines.find("\n")) != std::string::npos) {
    role_names.push_back(lines.substr(0, pos));
```

[↑ Back to docs](providers_cc_docs.md)

### `nullptr`

```
  int status;
  struct addrinfo* res = nullptr;
  if ((status = getaddrinfo(host.c_str(), nullptr, &hints, &res)) != 0) {
```

[↑ Back to docs](providers_cc_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](providers_cc_docs.md)

### `only`

```
    if (!utils::StartsWith(ip, "127.")) {
      return error::Error(host + " is not loopback only host");
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_cc_docs.md)


## P

### `Parse`

```
  INIReader reader(filename);
  if (reader.ParseError() < 0) {
    this->creds_ = error::make<Credentials>("unable to read " + filename);
```

[↑ Back to docs](providers_cc_docs.md)

### `ParseError`

```
  INIReader reader(filename);
  if (reader.ParseError() < 0) {
    this->creds_ = error::make<Credentials>("unable to read " + filename);
```

[↑ Back to docs](providers_cc_docs.md)

### `ParseXML`

```
  } else {
    creds_ = Credentials::ParseXML(resp.body, "AssumeRoleResult");
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `Policy`

```
  }
  if (!policy.empty()) map.Add("Policy", policy);
  if (!external_id.empty()) map.Add("ExternalId", external_id);
```

[↑ Back to docs](providers_cc_docs.md)

### `Provider`

```

Provider::~Provider() {}

```

[↑ Back to docs](providers_cc_docs.md)

### `parse`

```
  std::ifstream ifs(filename);
  nlohmann::json json = nlohmann::json::parse(ifs);
  ifs.close();
```

[↑ Back to docs](providers_cc_docs.md)

### `path`

```
  http::Method method = http::Method::kPost;
  signer::SignV4STS(method, sts_endpoint_.path, region_, headers,
                    utils::Multimap(), ...
```

[↑ Back to docs](providers_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_cc_docs.md)

### `policy`

```
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds, std::string policy, std::string region,...
```

[↑ Back to docs](providers_cc_docs.md)

### `policy_`

```
  this->duration_seconds_ = duration_seconds;
  this->policy_ = policy;
  this->role_arn_ = role_arn;
```

[↑ Back to docs](providers_cc_docs.md)

### `pos`

```
  std::string lines = resp.body;
  size_t pos;
  while ((pos = lines.find("\n")) != std::string::npos) {
```

[↑ Back to docs](providers_cc_docs.md)

### `profile`

```
AwsConfigProvider::AwsConfigProvider(std::string filename,
                                     std::string profile) {
  if (filename.empty()) {
```

[↑ Back to docs](providers_cc_docs.md)

### `provided`

```
  if (key_file.empty() || cert_file.empty()) {
    this->err_ = error::Error("client key and certificate must be provided");
    return;
```

[↑ Back to docs](providers_cc_docs.md)

### `provider`

```

#include "miniocpp/providers.h"

```

[↑ Back to docs](providers_cc_docs.md)

### `provider_`

```

  if (provider_ != nullptr) {
    creds_ = provider_->Fetch();
```

[↑ Back to docs](providers_cc_docs.md)

### `providers`

```

#include "miniocpp/providers.h"

```

[↑ Back to docs](providers_cc_docs.md)

### `providers_`

```

  for (auto provider : providers_) {
    provider_ = provider;
```

[↑ Back to docs](providers_cc_docs.md)

### `push_back`

```
  while ((pos = lines.find("\n")) != std::string::npos) {
    role_names.push_back(lines.substr(0, pos));
    lines.erase(0, pos + 1);
```

[↑ Back to docs](providers_cc_docs.md)


## Q

### `query_string`

```
  http::Url url = sts_endpoint_;
  url.query_string = map.ToQueryString();
  http::Request req(http::Method::kPost, url);
```

[↑ Back to docs](providers_cc_docs.md)


## R

### `Request`

```

  http::Request req(method, sts_endpoint_);
  req.headers = headers;
```

[↑ Back to docs](providers_cc_docs.md)

### `Response`

```
  req.body = body_;
  http::Response resp = req.Execute();
  if (!resp) {
```

[↑ Back to docs](providers_cc_docs.md)

### `RoleArn`

```
  map.Add("DurationSeconds", std::to_string(duration_seconds));
  if (!role_arn.empty()) map.Add("RoleArn", role_arn);
  if (!role_session_name.empty(...
```

[↑ Back to docs](providers_cc_docs.md)

### `RoleSessionName`

```
  if (!role_session_name.empty()) {
    map.Add("RoleSessionName", role_session_name);
  }
```

[↑ Back to docs](providers_cc_docs.md)

### `read`

```

  INIReader reader(filename);
  if (reader.ParseError() < 0) {
```

[↑ Back to docs](providers_cc_docs.md)

### `reader`

```

  INIReader reader(filename);
  if (reader.ParseError() < 0) {
```

[↑ Back to docs](providers_cc_docs.md)

### `region`

```
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds, std::string policy, std::string region,...
```

[↑ Back to docs](providers_cc_docs.md)

### `region_`

```
  this->secret_key_ = secret_key;
  this->region_ = region;

```

[↑ Back to docs](providers_cc_docs.md)

### `relative_uri_`

```
  utils::GetEnv(this->role_session_name_, "AWS_ROLE_SESSION_NAME");
  utils::GetEnv(this->relative_uri_, "AWS_CONTAINER_CREDENTIALS_RELATIVE_URI");
  ...
```

[↑ Back to docs](providers_cc_docs.md)

### `req`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `res`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `resp`

```
  req.body = body_;
  http::Response resp = req.Execute();
  if (!resp) {
```

[↑ Back to docs](providers_cc_docs.md)

### `return`

```
  if ((status = getaddrinfo(host.c_str(), nullptr, &hints, &res)) != 0) {
    return error::Error(std::string("getaddrinfo: ") + gai_strerror(status))...
```

[↑ Back to docs](providers_cc_docs.md)

### `role_arn`

```
    unsigned int duration_seconds, std::string policy, std::string region,
    std::string role_arn, std::string role_session_name,
    std::string ex...
```

[↑ Back to docs](providers_cc_docs.md)

### `role_arn_`

```
  this->policy_ = policy;
  this->role_arn_ = role_arn;
  this->role_session_name_ = role_session_name;
```

[↑ Back to docs](providers_cc_docs.md)

### `role_name`

```

    std::string role_name;
    if (error::Error err = getRoleName(role_name, url)) {
```

[↑ Back to docs](providers_cc_docs.md)

### `role_names`

```

  std::list<std::string> role_names;
  std::string lines = resp.body;
```

[↑ Back to docs](providers_cc_docs.md)

### `role_session_name`

```
    unsigned int duration_seconds, std::string policy, std::string region,
    std::string role_arn, std::string role_session_name,
    std::string ex...
```

[↑ Back to docs](providers_cc_docs.md)

### `role_session_name_`

```
  this->role_arn_ = role_arn;
  this->role_session_name_ = role_session_name;
}
```

[↑ Back to docs](providers_cc_docs.md)

### `roles`

```
  if (role_names.empty()) {
    return error::Error(std::string("no IAM roles attached to EC2 service ") +
                        url.String());
```

[↑ Back to docs](providers_cc_docs.md)


## S

### `SOCK_STREAM`

```
  hints.ai_family = AF_INET;
  hints.ai_socktype = SOCK_STREAM;

```

[↑ Back to docs](providers_cc_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](providers_cc_docs.md)

### `SUCCESS`

```

  return error::SUCCESS;
}
```

[↑ Back to docs](providers_cc_docs.md)

### `SecretAccessKey`

```
  return Credentials{error::SUCCESS, json["AccessKeyId"],
                     json["SecretAccessKey"], json["Token"],
                     utils::Utc...
```

[↑ Back to docs](providers_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_cc_docs.md)

### `Sha256Hash`

```
  this->body_ = map.ToQueryString();
  this->content_sha256_ = utils::Sha256Hash(body_);
}
```

[↑ Back to docs](providers_cc_docs.md)

### `SignV4STS`

```
  http::Method method = http::Method::kPost;
  signer::SignV4STS(method, sts_endpoint_.path, region_, headers,
                    utils::Multimap(), ...
```

[↑ Back to docs](providers_cc_docs.md)

### `StartsWith`

```
    std::string ip(inet_ntoa(((struct sockaddr_in*)ai->ai_addr)->sin_addr));
    if (!utils::StartsWith(ip, "127.")) {
      return error::Error(host ...
```

[↑ Back to docs](providers_cc_docs.md)

### `StaticProvider`

```

StaticProvider::StaticProvider(std::string access_key, std::string secret_key,
                               std::string session_token) {
```

[↑ Back to docs](providers_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_cc_docs.md)

### `String`

```

  this->body_ = map.ToQueryString();
  this->content_sha256_ = utils::Sha256Hash(body_);
```

[↑ Back to docs](providers_cc_docs.md)

### `Success`

```
  nlohmann::json json = nlohmann::json::parse(resp.body);
  std::string code = json.value("Code", "Success");
  if (code != "Success") {
```

[↑ Back to docs](providers_cc_docs.md)

### `scheme`

```
  if (!sts_endpoint.https) {
    this->err_ = error::Error("sts endpoint scheme must be HTTPS");
    return;
```

[↑ Back to docs](providers_cc_docs.md)

### `secret_key`

```

StaticProvider::StaticProvider(std::string access_key, std::string secret_key,
                               std::string session_token) {
```

[↑ Back to docs](providers_cc_docs.md)

### `secret_key_`

```
  this->access_key_ = access_key;
  this->secret_key_ = secret_key;
  this->region_ = region;
```

[↑ Back to docs](providers_cc_docs.md)

### `security`

```
      url.host = "169.254.169.254";
      url.path = "/latest/meta-data/iam/security-credentials/";
    }
```

[↑ Back to docs](providers_cc_docs.md)

### `service`

```
  if (role_names.empty()) {
    return error::Error(std::string("no IAM roles attached to EC2 service ") +
                        url.String());
```

[↑ Back to docs](providers_cc_docs.md)

### `session_token`

```
StaticProvider::StaticProvider(std::string access_key, std::string secret_key,
                               std::string session_token) {
  this->cre...
```

[↑ Back to docs](providers_cc_docs.md)

### `signer`

```
#include "miniocpp/http.h"
#include "miniocpp/signer.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](providers_cc_docs.md)

### `sin_addr`

```
  for (struct addrinfo* ai = res; ai != nullptr; ai = ai->ai_next) {
    std::string ip(inet_ntoa(((struct sockaddr_in*)ai->ai_addr)->sin_addr));
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `size_t`

```
  std::string lines = resp.body;
  size_t pos;
  while ((pos = lines.find("\n")) != std::string::npos) {
```

[↑ Back to docs](providers_cc_docs.md)

### `sockaddr_in`

```
  for (struct addrinfo* ai = res; ai != nullptr; ai = ai->ai_next) {
    std::string ip(inet_ntoa(((struct sockaddr_in*)ai->ai_addr)->sin_addr));
    ...
```

[↑ Back to docs](providers_cc_docs.md)

### `socket`

```
#include <netdb.h>
#include <sys/socket.h>
#endif
```

[↑ Back to docs](providers_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_cc_docs.md)

### `ssl_cert_file`

```
    http::Url sts_endpoint, std::string key_file, std::string cert_file,
    std::string ssl_cert_file, unsigned int duration_seconds) {
  if (!sts_en...
```

[↑ Back to docs](providers_cc_docs.md)

### `ssl_cert_file_`

```
  cert_file_ = cert_file;
  ssl_cert_file_ = ssl_cert_file;
}
```

[↑ Back to docs](providers_cc_docs.md)

### `status`

```

  int status;
  struct addrinfo* res = nullptr;
```

[↑ Back to docs](providers_cc_docs.md)

### `std`

```

error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
```

[↑ Back to docs](providers_cc_docs.md)

### `string`

```
#include <nlohmann/json.hpp>
#include <string>
#include <type_traits>
```

[↑ Back to docs](providers_cc_docs.md)

### `struct`

```
error::Error checkLoopbackHost(const std::string& host) {
  struct addrinfo hints = {};
  hints.ai_family = AF_INET;
```

[↑ Back to docs](providers_cc_docs.md)

### `sts`

```
  nlohmann::json aliases;
  if (json.contains("hosts")) {
    aliases = json["hosts"];
```

[↑ Back to docs](providers_cc_docs.md)

### `sts_endpoint`

```
AssumeRoleProvider::AssumeRoleProvider(
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds,...
```

[↑ Back to docs](providers_cc_docs.md)

### `sts_endpoint_`

```
    std::string external_id) {
  this->sts_endpoint_ = sts_endpoint;
  this->access_key_ = access_key;
```

[↑ Back to docs](providers_cc_docs.md)

### `substr`

```
  while ((pos = lines.find("\n")) != std::string::npos) {
    role_names.push_back(lines.substr(0, pos));
    lines.erase(0, pos + 1);
```

[↑ Back to docs](providers_cc_docs.md)

### `sys`

```
#include <netdb.h>
#include <sys/socket.h>
#endif
```

[↑ Back to docs](providers_cc_docs.md)


## T

### `ToAmzDate`

```
  headers.Add("Host", sts_endpoint_.host);
  headers.Add("X-Amz-Date", date.ToAmzDate());

```

[↑ Back to docs](providers_cc_docs.md)

### `ToISO8601UTC`

```
      } else {
        map.Add("RoleSessionName", utils::UtcTime::Now().ToISO8601UTC());
      }
```

[↑ Back to docs](providers_cc_docs.md)

### `ToQueryString`

```

  this->body_ = map.ToQueryString();
  this->content_sha256_ = utils::Sha256Hash(body_);
```

[↑ Back to docs](providers_cc_docs.md)

### `Token`

```
    map.Add("Action", "AssumeRoleWithWebIdentity");
    map.Add("WebIdentityToken", jwt.token);
    if (!role_arn_.empty()) {
```

[↑ Back to docs](providers_cc_docs.md)

### `Trim`

```

  role_name = utils::Trim(role_names.front(), '\r');
  return error::SUCCESS;
```

[↑ Back to docs](providers_cc_docs.md)

### `Type`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `to_string`

```
  map.Add("Version", "2011-06-15");
  map.Add("DurationSeconds", std::to_string(duration_seconds));
  if (!role_arn.empty()) map.Add("RoleArn", role_a...
```

[↑ Back to docs](providers_cc_docs.md)

### `token`

```
StaticProvider::StaticProvider(std::string access_key, std::string secret_key,
                               std::string session_token) {
  this->cre...
```

[↑ Back to docs](providers_cc_docs.md)

### `token_file`

```
  this->custom_endpoint_ = custom_endpoint;
  utils::GetEnv(this->token_file_, "AWS_WEB_IDENTITY_TOKEN_FILE");
  utils::GetEnv(this->aws_region_, "AWS...
```

[↑ Back to docs](providers_cc_docs.md)

### `token_file_`

```
  this->custom_endpoint_ = custom_endpoint;
  utils::GetEnv(this->token_file_, "AWS_WEB_IDENTITY_TOKEN_FILE");
  utils::GetEnv(this->aws_region_, "AWS...
```

[↑ Back to docs](providers_cc_docs.md)

### `true`

```

bool WebIdentityProvider::IsWebIdentity() const { return true; }

```

[↑ Back to docs](providers_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](providers_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `Url`

```
AssumeRoleProvider::AssumeRoleProvider(
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds,...
```

[↑ Back to docs](providers_cc_docs.md)

### `UtcTime`

```

  utils::UtcTime date = utils::UtcTime::Now();
  utils::Multimap headers;
```

[↑ Back to docs](providers_cc_docs.md)

### `unable`

```
  if (reader.ParseError() < 0) {
    this->creds_ = error::make<Credentials>("unable to read " + filename);
  } else {
```

[↑ Back to docs](providers_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_cc_docs.md)

### `unsigned`

```
    http::Url sts_endpoint, std::string access_key, std::string secret_key,
    unsigned int duration_seconds, std::string policy, std::string region,...
```

[↑ Back to docs](providers_cc_docs.md)

### `url`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `urlencoded`

```
  utils::Multimap headers;
  headers.Add("Content-Type", "application/x-www-form-urlencoded");
  headers.Add("Host", sts_endpoint_.host);
```

[↑ Back to docs](providers_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `utils`

```
#include "miniocpp/signer.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](providers_cc_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_cc_docs.md)

### `value`

```
  nlohmann::json json = nlohmann::json::parse(resp.body);
  std::string code = json.value("Code", "Success");
  if (code != "Success") {
```

[↑ Back to docs](providers_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_cc_docs.md)

### `WebIdentityClientGrantsProvider`

```

WebIdentityClientGrantsProvider::WebIdentityClientGrantsProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
```

[↑ Back to docs](providers_cc_docs.md)

### `WebIdentityProvider`

```

WebIdentityProvider::WebIdentityProvider(
    JwtFunction jwtfunc, http::Url sts_endpoint, unsigned int duration_seconds,
```

[↑ Back to docs](providers_cc_docs.md)

### `WebIdentityToken`

```
    map.Add("Action", "AssumeRoleWithWebIdentity");
    map.Add("WebIdentityToken", jwt.token);
    if (!role_arn_.empty()) {
```

[↑ Back to docs](providers_cc_docs.md)

### `WinSock2`

```
#ifdef _WIN32
#include <WinSock2.h>
#include <ws2def.h>
```

[↑ Back to docs](providers_cc_docs.md)

### `while`

```
  size_t pos;
  while ((pos = lines.find("\n")) != std::string::npos) {
    role_names.push_back(lines.substr(0, pos));
```

[↑ Back to docs](providers_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_cc_docs.md)

### `ws2def`

```
#include <WinSock2.h>
#include <ws2def.h>
#include <ws2tcpip.h>
```

[↑ Back to docs](providers_cc_docs.md)

### `ws2tcpip`

```
#include <ws2def.h>
#include <ws2tcpip.h>
#else
```

[↑ Back to docs](providers_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](providers_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
