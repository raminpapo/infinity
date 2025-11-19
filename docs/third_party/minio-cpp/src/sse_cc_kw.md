# Keywords Index: sse.cc

**Source:** `third_party/minio-cpp/src/sse.cc`
**Total Keywords:** 107

---


## A

### `AES256`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `Add`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `Algorithm`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)

### `Amz`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sse_cc_docs.md)

### `Aws`

```
SseKms::SseKms(std::string_view key, std::string_view context) {
  headers_.Add("X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id", std::string(key));
  he...
```

[↑ Back to docs](sse_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sse_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sse_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `aws`

```
  headers_.Add("X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id", std::string(key));
  headers_.Add("X-Amz-Server-Side-Encryption", "aws:kms");
  if (!con...
```

[↑ Back to docs](sse_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sse_cc_docs.md)

### `Base64Encode`

```
SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
  std::string md5key = utils::Md5sumHash(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `b64key`

```
SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
  std::string md5key = utils::Md5sumHash(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `bool`

```

bool SseCustomerKey::TlsRequired() const { return true; }

```

[↑ Back to docs](sse_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)

### `Context`

```
  if (!context.empty()) {
    headers_.Add("X-Amz-Server-Side-Encryption-Context",
                 utils::Base64Encode(context));
```

[↑ Back to docs](sse_cc_docs.md)

### `Copy`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](sse_cc_docs.md)

### `CopyHeaders`

```

utils::Multimap Sse::CopyHeaders() const { return copy_headers_; }

```

[↑ Back to docs](sse_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](sse_cc_docs.md)

### `Customer`

```

SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `const`

```

utils::Multimap Sse::Headers() const { return headers_; }

```

[↑ Back to docs](sse_cc_docs.md)

### `context`

```

SseKms::SseKms(std::string_view key, std::string_view context) {
  headers_.Add("X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id", std::string(key));
```

[↑ Back to docs](sse_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sse_cc_docs.md)

### `copy_headers_`

```

utils::Multimap Sse::CopyHeaders() const { return copy_headers_; }

```

[↑ Back to docs](sse_cc_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sse_cc_docs.md)


## E

### `Encryption`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `empty`

```
  headers_.Add("X-Amz-Server-Side-Encryption", "aws:kms");
  if (!context.empty()) {
    headers_.Add("X-Amz-Server-Side-Encryption-Context",
```

[↑ Back to docs](sse_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)


## F

### `false`

```

bool SseS3::TlsRequired() const { return false; }

```

[↑ Back to docs](sse_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sse_cc_docs.md)


## H

### `Headers`

```

utils::Multimap Sse::Headers() const { return headers_; }

```

[↑ Back to docs](sse_cc_docs.md)

### `headers_`

```

utils::Multimap Sse::Headers() const { return headers_; }

```

[↑ Back to docs](sse_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sse_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](sse_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](sse_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `include`

```

#include "miniocpp/sse.h"

```

[↑ Back to docs](sse_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `Key`

```

SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `Kms`

```

SseKms::SseKms(std::string_view key, std::string_view context) {
  headers_.Add("X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id", std::string(key));
```

[↑ Back to docs](sse_cc_docs.md)

### `key`

```

SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `kms`

```
  headers_.Add("X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id", std::string(key));
  headers_.Add("X-Amz-Server-Side-Encryption", "aws:kms");
  if (!con...
```

[↑ Back to docs](sse_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sse_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sse_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sse_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sse_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sse_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](sse_cc_docs.md)


## M

### `MD5`

```
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key-MD5", md5key);

```

[↑ Back to docs](sse_cc_docs.md)

### `Md5sumHash`

```
  std::string b64key = utils::Base64Encode(key);
  std::string md5key = utils::Md5sumHash(key);

```

[↑ Back to docs](sse_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)

### `Multimap`

```

utils::Multimap Sse::Headers() const { return headers_; }

```

[↑ Back to docs](sse_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `md5key`

```
  std::string b64key = utils::Base64Encode(key);
  std::string md5key = utils::Md5sumHash(key);

```

[↑ Back to docs](sse_cc_docs.md)

### `minio`

```

#include "miniocpp/sse.h"

```

[↑ Back to docs](sse_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/sse.h"

```

[↑ Back to docs](sse_cc_docs.md)


## N

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](sse_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sse_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sse_cc_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sse_cc_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `return`

```

utils::Multimap Sse::Headers() const { return headers_; }

```

[↑ Back to docs](sse_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](sse_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sse_cc_docs.md)

### `Server`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `Side`

```

  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Algorithm", "AES256");
  headers_.Add("X-Amz-Server-Side-Encryption-Customer-Key", b64key);
```

[↑ Back to docs](sse_cc_docs.md)

### `Source`

```
  copy_headers_.Add(
      "X-Amz-Copy-Source-Server-Side-Encryption-Customer-Algorithm", "AES256");
  copy_headers_.Add("X-Amz-Copy-Source-Server-Sid...
```

[↑ Back to docs](sse_cc_docs.md)

### `Sse`

```

Sse::Sse() {}

```

[↑ Back to docs](sse_cc_docs.md)

### `SseCustomerKey`

```

SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `SseKms`

```

SseKms::SseKms(std::string_view key, std::string_view context) {
  headers_.Add("X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id", std::string(key));
```

[↑ Back to docs](sse_cc_docs.md)

### `SseS3`

```

SseS3::SseS3() { headers_.Add("X-Amz-Server-Side-Encryption", "AES256"); }

```

[↑ Back to docs](sse_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](sse_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sse_cc_docs.md)

### `sse`

```

#include "miniocpp/sse.h"

```

[↑ Back to docs](sse_cc_docs.md)

### `std`

```

SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
```

[↑ Back to docs](sse_cc_docs.md)

### `string`

```

#include <string>

```

[↑ Back to docs](sse_cc_docs.md)

### `string_view`

```

SseCustomerKey::SseCustomerKey(std::string_view key) {
  std::string b64key = utils::Base64Encode(key);
```

[↑ Back to docs](sse_cc_docs.md)


## T

### `TlsRequired`

```

bool SseCustomerKey::TlsRequired() const { return true; }

```

[↑ Back to docs](sse_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sse_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `true`

```

bool SseCustomerKey::TlsRequired() const { return true; }

```

[↑ Back to docs](sse_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sse_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `utils`

```

#include "miniocpp/utils.h"

```

[↑ Back to docs](sse_cc_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sse_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sse_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sse_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sse_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sse_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sse_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
