# Keywords Index: signer.cc

**Source:** `third_party/minio-cpp/src/signer.cc`
**Total Keywords:** 167

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `AWS4`

```
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA256\n" + date.ToAmzDate() + "\n" + scope + "\n" +
    ...
```

[↑ Back to docs](signer_cc_docs.md)

### `Add`

```

  headers.Add("Authorization", authorization);
  return headers;
```

[↑ Back to docs](signer_cc_docs.md)

### `Algorithm`

```

  query_params.Add("X-Amz-Algorithm", "AWS4-HMAC-SHA256");
  query_params.Add("X-Amz-Credential", access_key + "/" + scope);
```

[↑ Back to docs](signer_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)

### `Amz`

```
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA256\n" + date.ToAmzDate() + "\n" + scope + "\n" +
    ...
```

[↑ Back to docs](signer_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_cc_docs.md)

### `Authorization`

```

std::string GetAuthorization(const std::string& access_key,
                             const std::string& scope,
```

[↑ Back to docs](signer_cc_docs.md)

### `access_key`

```

std::string GetAuthorization(const std::string& access_key,
                             const std::string& scope,
```

[↑ Back to docs](signer_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `array`

```

#include <array>
#include <cstdio>
```

[↑ Back to docs](signer_cc_docs.md)

### `authorization`

```

  std::string authorization =
      GetAuthorization(access_key, scope, signed_headers, signature);
```

[↑ Back to docs](signer_cc_docs.md)

### `aws4_request`

```
  return time.ToSignerDate() + "/" + region + "/" + service_name +
         "/aws4_request";
}
```

[↑ Back to docs](signer_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](signer_cc_docs.md)

### `buf`

```
  std::string signature;
  char buf[3];
  for (std::size_t i = 0, n_size = hash.size(); i < n_size; ++i) {
```

[↑ Back to docs](signer_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `CanonicalHeaders`

```
  //   CanonicalQueryString + '\n' +
  //   CanonicalHeaders + '\n\n' +
  //   SignedHeaders + '\n' +
```

[↑ Back to docs](signer_cc_docs.md)

### `CanonicalQueryString`

```
  //   CanonicalURI + '\n' +
  //   CanonicalQueryString + '\n' +
  //   CanonicalHeaders + '\n\n' +
```

[↑ Back to docs](signer_cc_docs.md)

### `CanonicalRequest`

```

std::string GetCanonicalRequestHash(const std::string& method,
                                    const std::string& uri,
```

[↑ Back to docs](signer_cc_docs.md)

### `CanonicalURI`

```
  //   HTTPRequestMethod + '\n' +
  //   CanonicalURI + '\n' +
  //   CanonicalQueryString + '\n' +
```

[↑ Back to docs](signer_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](signer_cc_docs.md)

### `Credential`

```
                             const std::string& signature) {
  return "AWS4-HMAC-SHA256 Credential=" + access_key + "/" + scope + ", " +
         "Sig...
```

[↑ Back to docs](signer_cc_docs.md)

### `canonical_headers`

```
  std::string signed_headers;
  std::string canonical_headers;
  headers.GetCanonicalHeaders(signed_headers, canonical_headers);
```

[↑ Back to docs](signer_cc_docs.md)

### `canonical_query_string`

```

  std::string canonical_query_string = query_params.GetCanonicalQueryString();

```

[↑ Back to docs](signer_cc_docs.md)

### `canonical_request`

```
  //   HexEncode(Hash(RequestPayload))
  std::string canonical_request = method + "\n" + uri + "\n" + query_string +
                                 ...
```

[↑ Back to docs](signer_cc_docs.md)

### `canonical_request_hash`

```
                            const std::string& scope,
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA...
```

[↑ Back to docs](signer_cc_docs.md)

### `char`

```
std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
  unsigned int hash_len;
```

[↑ Back to docs](signer_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `const`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name) {
```

[↑ Back to docs](signer_cc_docs.md)

### `content_sha256`

```
                                    const std::string& signed_headers,
                                    const std::string& content_sha256) {
  // C...
```

[↑ Back to docs](signer_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](signer_cc_docs.md)

### `cstdio`

```
#include <array>
#include <cstdio>
#include <string>
```

[↑ Back to docs](signer_cc_docs.md)


## D

### `Date`

```
                     const std::string& service_name) {
  return time.ToSignerDate() + "/" + region + "/" + service_name +
         "/aws4_request";
```

[↑ Back to docs](signer_cc_docs.md)

### `data`

```

std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
```

[↑ Back to docs](signer_cc_docs.md)

### `date`

```

std::string GetStringToSign(const utils::UtcTime& date,
                            const std::string& scope,
```

[↑ Back to docs](signer_cc_docs.md)

### `date_key`

```
                          std::string_view service_name) {
  std::string date_key = HmacHash("AWS4" + secret_key, date.ToSignerDate());
  std::string ...
```

[↑ Back to docs](signer_cc_docs.md)

### `date_region_key`

```
  std::string date_key = HmacHash("AWS4" + secret_key, date.ToSignerDate());
  std::string date_region_key = HmacHash(date_key, region);
  std::string...
```

[↑ Back to docs](signer_cc_docs.md)

### `date_region_service_key`

```
  std::string date_region_key = HmacHash(date_key, region);
  std::string date_region_service_key = HmacHash(date_region_key, service_name);
  return ...
```

[↑ Back to docs](signer_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](signer_cc_docs.md)


## E

### `EVP_MAX_MD_SIZE`

```
std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
  unsigned int hash_len;
```

[↑ Back to docs](signer_cc_docs.md)

### `EVP_sha256`

```

  HMAC(EVP_sha256(), key.data(), static_cast<int>(key.size()),
       reinterpret_cast<unsigned char const*>(data.data()),
```

[↑ Back to docs](signer_cc_docs.md)

### `Expires`

```
  query_params.Add("X-Amz-Date", date.ToAmzDate());
  query_params.Add("X-Amz-Expires", std::to_string(expires));
  query_params.Add("X-Amz-SignedHead...
```

[↑ Back to docs](signer_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `evp`

```

#include <openssl/evp.h>
#include <openssl/hmac.h>
```

[↑ Back to docs](signer_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `expires`

```
                          const std::string& secret_key,
                          const utils::UtcTime& date, unsigned int expires) {
  std::string s...
```

[↑ Back to docs](signer_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)


## G

### `GetAuthorization`

```

std::string GetAuthorization(const std::string& access_key,
                             const std::string& scope,
```

[↑ Back to docs](signer_cc_docs.md)

### `GetCanonicalHeaders`

```
  std::string canonical_headers;
  headers.GetCanonicalHeaders(signed_headers, canonical_headers);

```

[↑ Back to docs](signer_cc_docs.md)

### `GetCanonicalQueryString`

```

  std::string canonical_query_string = query_params.GetCanonicalQueryString();

```

[↑ Back to docs](signer_cc_docs.md)

### `GetCanonicalRequestHash`

```

std::string GetCanonicalRequestHash(const std::string& method,
                                    const std::string& uri,
```

[↑ Back to docs](signer_cc_docs.md)

### `GetScope`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name) {
```

[↑ Back to docs](signer_cc_docs.md)

### `GetSignature`

```

std::string GetSignature(std::string_view signing_key,
                         std::string_view string_to_sign) {
```

[↑ Back to docs](signer_cc_docs.md)

### `GetSigningKey`

```

std::string GetSigningKey(const std::string& secret_key,
                          const utils::UtcTime& date, std::string_view region,
```

[↑ Back to docs](signer_cc_docs.md)

### `GetStringToSign`

```

std::string GetStringToSign(const utils::UtcTime& date,
                            const std::string& scope,
```

[↑ Back to docs](signer_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_cc_docs.md)


## H

### `HMAC`

```
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA256\n" + date.ToAmzDate() + "\n" + scope + "\n" +
    ...
```

[↑ Back to docs](signer_cc_docs.md)

### `HTTPRequestMethod`

```
  // CanonicalRequest =
  //   HTTPRequestMethod + '\n' +
  //   CanonicalURI + '\n' +
```

[↑ Back to docs](signer_cc_docs.md)

### `Hash`

```

std::string GetCanonicalRequestHash(const std::string& method,
                                    const std::string& uri,
```

[↑ Back to docs](signer_cc_docs.md)

### `HexEncode`

```
  //   SignedHeaders + '\n' +
  //   HexEncode(Hash(RequestPayload))
  std::string canonical_request = method + "\n" + uri + "\n" + query_string +
```

[↑ Back to docs](signer_cc_docs.md)

### `HmacHash`

```

std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
```

[↑ Back to docs](signer_cc_docs.md)

### `hash`

```
                            const std::string& scope,
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA...
```

[↑ Back to docs](signer_cc_docs.md)

### `hash_len`

```
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
  unsigned int hash_len;

```

[↑ Back to docs](signer_cc_docs.md)

### `headers`

```
                                    const std::string& query_string,
                                    const std::string& headers,
                 ...
```

[↑ Back to docs](signer_cc_docs.md)

### `hmac`

```
#include <openssl/evp.h>
#include <openssl/hmac.h>

```

[↑ Back to docs](signer_cc_docs.md)

### `host`

```

utils::Multimap PresignV4(http::Method method, const std::string& host,
                          const std::string& uri, const std::string& region,
```

[↑ Back to docs](signer_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](signer_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](signer_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `include`

```

#include "miniocpp/signer.h"

```

[↑ Back to docs](signer_cc_docs.md)

### `int`

```
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
  unsigned int hash_len;

```

[↑ Back to docs](signer_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `key`

```

std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
```

[↑ Back to docs](signer_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](signer_cc_docs.md)


## M

### `Method`

```
  // CanonicalRequest =
  //   HTTPRequestMethod + '\n' +
  //   CanonicalURI + '\n' +
```

[↑ Back to docs](signer_cc_docs.md)

### `MethodToString`

```

  std::string methodstring = http::MethodToString(method);
  std::string canonical_request_hash = GetCanonicalRequestHash(
```

[↑ Back to docs](signer_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)

### `Multimap`

```

utils::Multimap SignV4(const std::string& service_name, http::Method method,
                       const std::string& uri, const std::string& region...
```

[↑ Back to docs](signer_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `method`

```

std::string GetCanonicalRequestHash(const std::string& method,
                                    const std::string& uri,
```

[↑ Back to docs](signer_cc_docs.md)

### `methodstring`

```

  std::string methodstring = http::MethodToString(method);
  std::string canonical_request_hash = GetCanonicalRequestHash(
```

[↑ Back to docs](signer_cc_docs.md)

### `minio`

```

#include "miniocpp/signer.h"

```

[↑ Back to docs](signer_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/signer.h"

```

[↑ Back to docs](signer_cc_docs.md)

### `move`

```
  return SignV4(service_name, method, uri, region, headers,
                std::move(query_params), access_key, secret_key, content_sha256,
         ...
```

[↑ Back to docs](signer_cc_docs.md)


## N

### `n_size`

```
  char buf[3];
  for (std::size_t i = 0, n_size = hash.size(); i < n_size; ++i) {
    snprintf(buf, 3, "%02x", (unsigned char)hash[i]);
```

[↑ Back to docs](signer_cc_docs.md)

### `namespace`

```

namespace minio::signer {

```

[↑ Back to docs](signer_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](signer_cc_docs.md)

### `openssl`

```

#include <openssl/evp.h>
#include <openssl/hmac.h>
```

[↑ Back to docs](signer_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_cc_docs.md)


## P

### `PAYLOAD`

```
  std::string methodstring = http::MethodToString(method);
  std::string content_sha256 = "UNSIGNED-PAYLOAD";
  std::string canonical_request_hash = G...
```

[↑ Back to docs](signer_cc_docs.md)

### `PostPresignV4`

```

std::string PostPresignV4(const std::string& string_to_sign,
                          const std::string& secret_key,
```

[↑ Back to docs](signer_cc_docs.md)

### `PresignV4`

```

utils::Multimap PresignV4(http::Method method, const std::string& host,
                          const std::string& uri, const std::string& region,
```

[↑ Back to docs](signer_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_cc_docs.md)


## Q

### `query_params`

```
                       const std::string& uri, const std::string& region,
                       utils::Multimap& headers, utils::Multimap query_param...
```

[↑ Back to docs](signer_cc_docs.md)

### `query_string`

```
                                    const std::string& uri,
                                    const std::string& query_string,
                     ...
```

[↑ Back to docs](signer_cc_docs.md)


## R

### `RequestPayload`

```
  //   SignedHeaders + '\n' +
  //   HexEncode(Hash(RequestPayload))
  std::string canonical_request = method + "\n" + uri + "\n" + query_string +
```

[↑ Back to docs](signer_cc_docs.md)

### `region`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name) {
```

[↑ Back to docs](signer_cc_docs.md)

### `reinterpret_cast`

```
  HMAC(EVP_sha256(), key.data(), static_cast<int>(key.size()),
       reinterpret_cast<unsigned char const*>(data.data()),
       static_cast<int>(dat...
```

[↑ Back to docs](signer_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `return`

```
                     const std::string& service_name) {
  return time.ToSignerDate() + "/" + region + "/" + service_name +
         "/aws4_request";
```

[↑ Back to docs](signer_cc_docs.md)


## S

### `SHA256`

```
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA256\n" + date.ToAmzDate() + "\n" + scope + "\n" +
    ...
```

[↑ Back to docs](signer_cc_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](signer_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_cc_docs.md)

### `Sha256Hash`

```
                                  "\n" + content_sha256;
  return utils::Sha256Hash(canonical_request);
}
```

[↑ Back to docs](signer_cc_docs.md)

### `SignV4`

```

utils::Multimap SignV4(const std::string& service_name, http::Method method,
                       const std::string& uri, const std::string& region...
```

[↑ Back to docs](signer_cc_docs.md)

### `SignV4S3`

```

utils::Multimap SignV4S3(http::Method method, const std::string& uri,
                         const std::string& region, utils::Multimap& headers,
```

[↑ Back to docs](signer_cc_docs.md)

### `SignV4STS`

```

utils::Multimap SignV4STS(http::Method method, const std::string& uri,
                          const std::string& region, utils::Multimap& headers,
```

[↑ Back to docs](signer_cc_docs.md)

### `Signature`

```

std::string GetSignature(std::string_view signing_key,
                         std::string_view string_to_sign) {
```

[↑ Back to docs](signer_cc_docs.md)

### `SignedHeaders`

```
  //   CanonicalHeaders + '\n\n' +
  //   SignedHeaders + '\n' +
  //   HexEncode(Hash(RequestPayload))
```

[↑ Back to docs](signer_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_cc_docs.md)

### `scope`

```
std::string GetStringToSign(const utils::UtcTime& date,
                            const std::string& scope,
                            const std::s...
```

[↑ Back to docs](signer_cc_docs.md)

### `secret_key`

```

std::string GetSigningKey(const std::string& secret_key,
                          const utils::UtcTime& date, std::string_view region,
```

[↑ Back to docs](signer_cc_docs.md)

### `service_name`

```
std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name) {
  return time.ToSi...
```

[↑ Back to docs](signer_cc_docs.md)

### `signature`

```
  std::string hash = HmacHash(signing_key, string_to_sign);
  std::string signature;
  char buf[3];
```

[↑ Back to docs](signer_cc_docs.md)

### `signed_headers`

```
                                    const std::string& headers,
                                    const std::string& signed_headers,
               ...
```

[↑ Back to docs](signer_cc_docs.md)

### `signer`

```

#include "miniocpp/signer.h"

```

[↑ Back to docs](signer_cc_docs.md)

### `signing_key`

```

std::string GetSignature(std::string_view signing_key,
                         std::string_view string_to_sign) {
```

[↑ Back to docs](signer_cc_docs.md)

### `size`

```

  HMAC(EVP_sha256(), key.data(), static_cast<int>(key.size()),
       reinterpret_cast<unsigned char const*>(data.data()),
```

[↑ Back to docs](signer_cc_docs.md)

### `size_t`

```
  char buf[3];
  for (std::size_t i = 0, n_size = hash.size(); i < n_size; ++i) {
    snprintf(buf, 3, "%02x", (unsigned char)hash[i]);
```

[↑ Back to docs](signer_cc_docs.md)

### `snprintf`

```
  for (std::size_t i = 0, n_size = hash.size(); i < n_size; ++i) {
    snprintf(buf, 3, "%02x", (unsigned char)hash[i]);
    signature += buf;
```

[↑ Back to docs](signer_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_cc_docs.md)

### `static_cast`

```

  HMAC(EVP_sha256(), key.data(), static_cast<int>(key.size()),
       reinterpret_cast<unsigned char const*>(data.data()),
```

[↑ Back to docs](signer_cc_docs.md)

### `std`

```
#include <array>
#include <cstdio>
#include <string>
```

[↑ Back to docs](signer_cc_docs.md)

### `string`

```
#include <cstdio>
#include <string>
#include <type_traits>
```

[↑ Back to docs](signer_cc_docs.md)

### `string_to_sign`

```
std::string GetSignature(std::string_view signing_key,
                         std::string_view string_to_sign) {
  std::string hash = HmacHash(signi...
```

[↑ Back to docs](signer_cc_docs.md)

### `string_view`

```

std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
```

[↑ Back to docs](signer_cc_docs.md)

### `sts`

```
                          const utils::UtcTime& date) {
  std::string service_name = "sts";
  return SignV4(service_name, method, uri, region, headers...
```

[↑ Back to docs](signer_cc_docs.md)


## T

### `ToAmzDate`

```
                            const std::string& canonical_request_hash) {
  return "AWS4-HMAC-SHA256\n" + date.ToAmzDate() + "\n" + scope + "\n" +
    ...
```

[↑ Back to docs](signer_cc_docs.md)

### `ToSignerDate`

```
                     const std::string& service_name) {
  return time.ToSignerDate() + "/" + region + "/" + service_name +
         "/aws4_request";
```

[↑ Back to docs](signer_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `time`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name) {
```

[↑ Back to docs](signer_cc_docs.md)

### `to_string`

```
  query_params.Add("X-Amz-Date", date.ToAmzDate());
  query_params.Add("X-Amz-Expires", std::to_string(expires));
  query_params.Add("X-Amz-SignedHead...
```

[↑ Back to docs](signer_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](signer_cc_docs.md)


## U

### `UNSIGNED`

```
  std::string methodstring = http::MethodToString(method);
  std::string content_sha256 = "UNSIGNED-PAYLOAD";
  std::string canonical_request_hash = G...
```

[↑ Back to docs](signer_cc_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `UtcTime`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name) {
```

[↑ Back to docs](signer_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_cc_docs.md)

### `unsigned`

```
std::string HmacHash(std::string_view key, std::string_view data) {
  std::array<unsigned char, EVP_MAX_MD_SIZE> hash;
  unsigned int hash_len;
```

[↑ Back to docs](signer_cc_docs.md)

### `uri`

```
std::string GetCanonicalRequestHash(const std::string& method,
                                    const std::string& uri,
                           ...
```

[↑ Back to docs](signer_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `utils`

```
#include "miniocpp/http.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](signer_cc_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](signer_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
