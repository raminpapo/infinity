# Keywords Index: providers.h

**Source:** `third_party/minio-cpp/include/miniocpp/providers.h`
**Total Keywords:** 178

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_h_docs.md)

### `AssumeRoleProvider`

```

class AssumeRoleProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `AwsConfigProvider`

```

class AwsConfigProvider : public Provider {
 public:
```

[↑ Back to docs](providers_h_docs.md)

### `access_key`

```
 public:
  StaticProvider(std::string access_key, std::string secret_key,
                 std::string session_token = {});
```

[↑ Back to docs](providers_h_docs.md)

### `access_key_`

```
  http::Url sts_endpoint_;
  std::string access_key_;
  std::string secret_key_;
```

[↑ Back to docs](providers_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `alias`

```
  explicit MinioClientConfigProvider(std::string filename = {},
                                     std::string alias = {});
  virtual ~MinioClientCo...
```

[↑ Back to docs](providers_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `aws_region_`

```
  std::string token_file_;
  std::string aws_region_;
  std::string role_arn_;
```

[↑ Back to docs](providers_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](providers_h_docs.md)

### `body_`

```
  std::string region_;
  std::string body_;
  std::string content_sha256_;
```

[↑ Back to docs](providers_h_docs.md)

### `bool`

```

  explicit operator bool() const { return !token.empty(); }
};  // struct Jwt
```

[↑ Back to docs](providers_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `CertificateIdentityProvider`

```

struct CertificateIdentityProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `ChainedProvider`

```

class ChainedProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `ClientGrantsProvider`

```

class WebIdentityClientGrantsProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](providers_h_docs.md)

### `Credential`

```
/**
 * Credential provider interface.
 */
```

[↑ Back to docs](providers_h_docs.md)

### `Credentials`

```
  error::Error err_;
  Credentials creds_;

```

[↑ Back to docs](providers_h_docs.md)

### `cert_file`

```
  std::string key_file_;
  std::string cert_file_;
  std::string ssl_cert_file_;
```

[↑ Back to docs](providers_h_docs.md)

### `cert_file_`

```
  std::string key_file_;
  std::string cert_file_;
  std::string ssl_cert_file_;
```

[↑ Back to docs](providers_h_docs.md)

### `class`

```
 */
class Provider {
 protected:
```

[↑ Back to docs](providers_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `const`

```
// 1 day.
static constexpr unsigned DEFAULT_DURATION_SECONDS = 60 * 60 * 24;

```

[↑ Back to docs](providers_h_docs.md)

### `constexpr`

```
// 1 day.
static constexpr unsigned DEFAULT_DURATION_SECONDS = 60 * 60 * 24;

```

[↑ Back to docs](providers_h_docs.md)

### `content_sha256_`

```
  std::string body_;
  std::string content_sha256_;

```

[↑ Back to docs](providers_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](providers_h_docs.md)

### `credential`

```

#include "credentials.h"
#include "error.h"
```

[↑ Back to docs](providers_h_docs.md)

### `credentials`

```

#include "credentials.h"
#include "error.h"
```

[↑ Back to docs](providers_h_docs.md)

### `creds`

```

namespace minio::creds {

```

[↑ Back to docs](providers_h_docs.md)

### `creds_`

```
  error::Error err_;
  Credentials creds_;

```

[↑ Back to docs](providers_h_docs.md)

### `custom_endpoint`

```
 private:
  http::Url custom_endpoint_;
  std::string token_file_;
```

[↑ Back to docs](providers_h_docs.md)

### `custom_endpoint_`

```
 private:
  http::Url custom_endpoint_;
  std::string token_file_;
```

[↑ Back to docs](providers_h_docs.md)


## D

### `DEFAULT_DURATION_SECONDS`

```
// 1 day.
static constexpr unsigned DEFAULT_DURATION_SECONDS = 60 * 60 * 24;

```

[↑ Back to docs](providers_h_docs.md)

### `day`

```

// 1 day.
static constexpr unsigned DEFAULT_DURATION_SECONDS = 60 * 60 * 24;
```

[↑ Back to docs](providers_h_docs.md)

### `days`

```

// 7 days.
static constexpr unsigned MAX_DURATION_SECONDS = 60 * 60 * 24 * 7;
```

[↑ Back to docs](providers_h_docs.md)

### `default`

```

  Jwt() = default;
  explicit Jwt(std::string token, unsigned int expiry)
```

[↑ Back to docs](providers_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_PROVIDERS_H_INCLUDED
#define MINIO_CPP_PROVIDERS_H_INCLUDED

```

[↑ Back to docs](providers_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](providers_h_docs.md)

### `duration_seconds`

```
  AssumeRoleProvider(http::Url sts_endpoint, std::string access_key,
                     std::string secret_key, unsigned int duration_seconds = 0,
 ...
```

[↑ Back to docs](providers_h_docs.md)

### `duration_seconds_`

```
  http::Url sts_endpoint_;
  unsigned int duration_seconds_ = 0;
  std::string policy_;
```

[↑ Back to docs](providers_h_docs.md)


## E

### `EnvAwsProvider`

```

class EnvAwsProvider : public Provider {
 public:
```

[↑ Back to docs](providers_h_docs.md)

### `EnvMinioProvider`

```

class EnvMinioProvider : public Provider {
 public:
```

[↑ Back to docs](providers_h_docs.md)

### `Error`

```

error::Error checkLoopbackHost(const std::string& host);

```

[↑ Back to docs](providers_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `empty`

```

  explicit operator bool() const { return !token.empty(); }
};  // struct Jwt
```

[↑ Back to docs](providers_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_PROVIDERS_H_INCLUDED

```

[↑ Back to docs](providers_h_docs.md)

### `err_`

```
 protected:
  error::Error err_;
  Credentials creds_;
```

[↑ Back to docs](providers_h_docs.md)

### `error`

```
#include "credentials.h"
#include "error.h"
#include "http.h"
```

[↑ Back to docs](providers_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `expiry`

```
  std::string token;
  unsigned int expiry = 0;

```

[↑ Back to docs](providers_h_docs.md)

### `explicit`

```
  Jwt() = default;
  explicit Jwt(std::string token, unsigned int expiry)
      : token(std::move(token)), expiry(expiry) {}
```

[↑ Back to docs](providers_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `external_id`

```
                     std::string role_session_name = {},
                     std::string external_id = {});

```

[↑ Back to docs](providers_h_docs.md)


## F

### `Fetch`

```

  virtual Credentials Fetch() = 0;
};  // class Provider
```

[↑ Back to docs](providers_h_docs.md)

### `fetch`

```
 private:
  Credentials fetch(http::Url url);
  error::Error getRoleName(std::string& role_name, http::Url url) const;
```

[↑ Back to docs](providers_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `filename`

```
 public:
  explicit AwsConfigProvider(std::string filename = {},
                             std::string profile = {});
```

[↑ Back to docs](providers_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `full_uri_`

```
  std::string relative_uri_;
  std::string full_uri_;

```

[↑ Back to docs](providers_h_docs.md)

### `function`

```

#include <functional>
#include <list>
```

[↑ Back to docs](providers_h_docs.md)

### `functional`

```

#include <functional>
#include <list>
```

[↑ Back to docs](providers_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_h_docs.md)


## H

### `host`

```

error::Error checkLoopbackHost(const std::string& host);

```

[↑ Back to docs](providers_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_h_docs.md)


## I

### `IamAwsProvider`

```

class IamAwsProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](providers_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](providers_h_docs.md)

### `IsWebIdentity`

```

  virtual bool IsWebIdentity() const = 0;

```

[↑ Back to docs](providers_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_PROVIDERS_H_INCLUDED
#define MINIO_CPP_PROVIDERS_H_INCLUDED
```

[↑ Back to docs](providers_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `include`

```

#include <functional>
#include <list>
```

[↑ Back to docs](providers_h_docs.md)

### `int`

```
  std::string token;
  unsigned int expiry = 0;

```

[↑ Back to docs](providers_h_docs.md)

### `interface`

```
/**
 * Credential provider interface.
 */
```

[↑ Back to docs](providers_h_docs.md)


## J

### `Jwt`

```

struct Jwt {
  std::string token;
```

[↑ Back to docs](providers_h_docs.md)

### `JwtFunction`

```

using JwtFunction = std::function<Jwt()>;

```

[↑ Back to docs](providers_h_docs.md)

### `jwtfunc`

```
 private:
  JwtFunction jwtfunc_ = nullptr;
  http::Url sts_endpoint_;
```

[↑ Back to docs](providers_h_docs.md)

### `jwtfunc_`

```
 private:
  JwtFunction jwtfunc_ = nullptr;
  http::Url sts_endpoint_;
```

[↑ Back to docs](providers_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `key_file`

```
  http::Url sts_endpoint_;
  std::string key_file_;
  std::string cert_file_;
```

[↑ Back to docs](providers_h_docs.md)

### `key_file_`

```
  http::Url sts_endpoint_;
  std::string key_file_;
  std::string cert_file_;
```

[↑ Back to docs](providers_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_h_docs.md)

### `LdapIdentityProvider`

```

class LdapIdentityProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `ldap_password`

```
  LdapIdentityProvider(http::Url sts_endpoint, std::string ldap_username,
                       std::string ldap_password);

```

[↑ Back to docs](providers_h_docs.md)

### `ldap_username`

```
 public:
  LdapIdentityProvider(http::Url sts_endpoint, std::string ldap_username,
                       std::string ldap_password);
```

[↑ Back to docs](providers_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](providers_h_docs.md)

### `list`

```
#include <functional>
#include <list>
#include <string>
```

[↑ Back to docs](providers_h_docs.md)


## M

### `MAX_DURATION_SECONDS`

```
// 7 days.
static constexpr unsigned MAX_DURATION_SECONDS = 60 * 60 * 24 * 7;

```

[↑ Back to docs](providers_h_docs.md)

### `MINIO_CPP_PROVIDERS_H_INCLUDED`

```

#ifndef MINIO_CPP_PROVIDERS_H_INCLUDED
#define MINIO_CPP_PROVIDERS_H_INCLUDED
```

[↑ Back to docs](providers_h_docs.md)

### `MIN_DURATION_SECONDS`

```
// 15 minutes.
static constexpr unsigned MIN_DURATION_SECONDS = 60 * 15;

```

[↑ Back to docs](providers_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `MinioClientConfigProvider`

```

class MinioClientConfigProvider : public Provider {
 public:
```

[↑ Back to docs](providers_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `minio`

```

namespace minio::creds {

```

[↑ Back to docs](providers_h_docs.md)

### `minutes`

```

// 15 minutes.
static constexpr unsigned MIN_DURATION_SECONDS = 60 * 15;
```

[↑ Back to docs](providers_h_docs.md)

### `move`

```
  explicit Jwt(std::string token, unsigned int expiry)
      : token(std::move(token)), expiry(expiry) {}
  ~Jwt() = default;
```

[↑ Back to docs](providers_h_docs.md)


## N

### `namespace`

```

namespace minio::creds {

```

[↑ Back to docs](providers_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `nullptr`

```
  std::list<Provider*> providers_;
  Provider* provider_ = nullptr;

```

[↑ Back to docs](providers_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](providers_h_docs.md)

### `operator`

```

  explicit operator bool() const { return !token.empty(); }
};  // struct Jwt
```

[↑ Back to docs](providers_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_h_docs.md)

### `override`

```

  virtual Credentials Fetch() override;
};  // class ChainedProvider
```

[↑ Back to docs](providers_h_docs.md)


## P

### `Provider`

```
 */
class Provider {
 protected:
```

[↑ Back to docs](providers_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_h_docs.md)

### `policy`

```
                     std::string secret_key, unsigned int duration_seconds = 0,
                     std::string policy = {}, std::string region = {},...
```

[↑ Back to docs](providers_h_docs.md)

### `policy_`

```
  unsigned int duration_seconds_ = 0;
  std::string policy_;
  std::string role_arn_;
```

[↑ Back to docs](providers_h_docs.md)

### `private`

```
class ChainedProvider : public Provider {
 private:
  std::list<Provider*> providers_;
```

[↑ Back to docs](providers_h_docs.md)

### `profile`

```
  explicit AwsConfigProvider(std::string filename = {},
                             std::string profile = {});
  virtual ~AwsConfigProvider();
```

[↑ Back to docs](providers_h_docs.md)

### `protected`

```
class Provider {
 protected:
  error::Error err_;
```

[↑ Back to docs](providers_h_docs.md)

### `provider`

```
/**
 * Credential provider interface.
 */
```

[↑ Back to docs](providers_h_docs.md)

### `provider_`

```
  std::list<Provider*> providers_;
  Provider* provider_ = nullptr;

```

[↑ Back to docs](providers_h_docs.md)

### `providers`

```
 private:
  std::list<Provider*> providers_;
  Provider* provider_ = nullptr;
```

[↑ Back to docs](providers_h_docs.md)

### `providers_`

```
 private:
  std::list<Provider*> providers_;
  Provider* provider_ = nullptr;
```

[↑ Back to docs](providers_h_docs.md)

### `public`

```

 public:
  Provider() = default;
```

[↑ Back to docs](providers_h_docs.md)


## R

### `region`

```
  std::string secret_key_;
  std::string region_;
  std::string body_;
```

[↑ Back to docs](providers_h_docs.md)

### `region_`

```
  std::string secret_key_;
  std::string region_;
  std::string body_;
```

[↑ Back to docs](providers_h_docs.md)

### `relative_uri_`

```
  std::string role_session_name_;
  std::string relative_uri_;
  std::string full_uri_;
```

[↑ Back to docs](providers_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `return`

```

  explicit operator bool() const { return !token.empty(); }
};  // struct Jwt
```

[↑ Back to docs](providers_h_docs.md)

### `role_arn`

```
                     std::string policy = {}, std::string region = {},
                     std::string role_arn = {},
                     std::strin...
```

[↑ Back to docs](providers_h_docs.md)

### `role_arn_`

```
  std::string policy_;
  std::string role_arn_;
  std::string role_session_name_;
```

[↑ Back to docs](providers_h_docs.md)

### `role_name`

```
  Credentials fetch(http::Url url);
  error::Error getRoleName(std::string& role_name, http::Url url) const;
};  // class IamAwsProvider
```

[↑ Back to docs](providers_h_docs.md)

### `role_session_name`

```
                     std::string role_arn = {},
                     std::string role_session_name = {},
                     std::string external_id ...
```

[↑ Back to docs](providers_h_docs.md)

### `role_session_name_`

```
  std::string role_arn_;
  std::string role_session_name_;

```

[↑ Back to docs](providers_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](providers_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_h_docs.md)

### `Static`

```
/**
 * Static credential provider.
 */
```

[↑ Back to docs](providers_h_docs.md)

### `StaticProvider`

```
 */
class StaticProvider : public Provider {
 public:
```

[↑ Back to docs](providers_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](providers_h_docs.md)

### `secret_key`

```
 public:
  StaticProvider(std::string access_key, std::string secret_key,
                 std::string session_token = {});
```

[↑ Back to docs](providers_h_docs.md)

### `secret_key_`

```
  std::string access_key_;
  std::string secret_key_;
  std::string region_;
```

[↑ Back to docs](providers_h_docs.md)

### `session_token`

```
  StaticProvider(std::string access_key, std::string secret_key,
                 std::string session_token = {});
  virtual ~StaticProvider();
```

[↑ Back to docs](providers_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](providers_h_docs.md)

### `ssl_cert_file`

```
  std::string cert_file_;
  std::string ssl_cert_file_;

```

[↑ Back to docs](providers_h_docs.md)

### `ssl_cert_file_`

```
  std::string cert_file_;
  std::string ssl_cert_file_;

```

[↑ Back to docs](providers_h_docs.md)

### `static`

```
// 1 day.
static constexpr unsigned DEFAULT_DURATION_SECONDS = 60 * 60 * 24;

```

[↑ Back to docs](providers_h_docs.md)

### `std`

```
struct Jwt {
  std::string token;
  unsigned int expiry = 0;
```

[↑ Back to docs](providers_h_docs.md)

### `string`

```
#include <list>
#include <string>
#include <type_traits>
```

[↑ Back to docs](providers_h_docs.md)

### `struct`

```

struct Jwt {
  std::string token;
```

[↑ Back to docs](providers_h_docs.md)

### `sts_endpoint`

```
 private:
  http::Url sts_endpoint_;
  std::string access_key_;
```

[↑ Back to docs](providers_h_docs.md)

### `sts_endpoint_`

```
 private:
  http::Url sts_endpoint_;
  std::string access_key_;
```

[↑ Back to docs](providers_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `token`

```
struct Jwt {
  std::string token;
  unsigned int expiry = 0;
```

[↑ Back to docs](providers_h_docs.md)

### `token_file_`

```
  http::Url custom_endpoint_;
  std::string token_file_;
  std::string aws_region_;
```

[↑ Back to docs](providers_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](providers_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `Url`

```
 private:
  http::Url sts_endpoint_;
  std::string access_key_;
```

[↑ Back to docs](providers_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_h_docs.md)

### `unsigned`

```
// 1 day.
static constexpr unsigned DEFAULT_DURATION_SECONDS = 60 * 60 * 24;

```

[↑ Back to docs](providers_h_docs.md)

### `url`

```
 private:
  Credentials fetch(http::Url url);
  error::Error getRoleName(std::string& role_name, http::Url url) const;
```

[↑ Back to docs](providers_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `using`

```

using JwtFunction = std::function<Jwt()>;

```

[↑ Back to docs](providers_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](providers_h_docs.md)

### `virtual`

```
  Provider() = default;
  virtual ~Provider();

```

[↑ Back to docs](providers_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](providers_h_docs.md)

### `WebIdentityClientGrantsProvider`

```

class WebIdentityClientGrantsProvider : public Provider {
 private:
```

[↑ Back to docs](providers_h_docs.md)

### `WebIdentityProvider`

```

class WebIdentityProvider : public WebIdentityClientGrantsProvider {
 public:
```

[↑ Back to docs](providers_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](providers_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](providers_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](providers_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](providers_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
