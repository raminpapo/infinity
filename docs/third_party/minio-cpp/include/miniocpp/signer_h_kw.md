# Keywords Index: signer.h

**Source:** `third_party/minio-cpp/include/miniocpp/signer.h`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_h_docs.md)

### `access_key`

```
                         std::string_view string_to_sign);
std::string GetAuthorization(const std::string& access_key,
                             co...
```

[↑ Back to docs](signer_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](signer_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](signer_h_docs.md)

### `canonical_request_hash`

```
                            const std::string& scope,
                            const std::string& canonical_request_hash);
std::string HmacHash(std...
```

[↑ Back to docs](signer_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `const`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
```

[↑ Back to docs](signer_h_docs.md)

### `content_sha256`

```
                                    const std::string& signed_headers,
                                    const std::string& content_sha256);
std::st...
```

[↑ Back to docs](signer_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](signer_h_docs.md)


## D

### `data`

```
                            const std::string& canonical_request_hash);
std::string HmacHash(std::string_view key, std::string_view data);
std::string...
```

[↑ Back to docs](signer_h_docs.md)

### `date`

```
                                    const std::string& content_sha256);
std::string GetStringToSign(const utils::UtcTime& date,
                      ...
```

[↑ Back to docs](signer_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_SIGNER_H_INCLUDED
#define MINIO_CPP_SIGNER_H_INCLUDED

```

[↑ Back to docs](signer_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](signer_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_SIGNER_H_INCLUDED

```

[↑ Back to docs](signer_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `expires`

```
                          const std::string& secret_key,
                          const utils::UtcTime& date, unsigned int expires);
std::string Post...
```

[↑ Back to docs](signer_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)


## G

### `GetAuthorization`

```
                         std::string_view string_to_sign);
std::string GetAuthorization(const std::string& access_key,
                             co...
```

[↑ Back to docs](signer_h_docs.md)

### `GetCanonicalRequestHash`

```
                     const std::string& service_name);
std::string GetCanonicalRequestHash(const std::string& method,
                                ...
```

[↑ Back to docs](signer_h_docs.md)

### `GetScope`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
```

[↑ Back to docs](signer_h_docs.md)

### `GetSignature`

```
                          std::string_view service_name);
std::string GetSignature(std::string_view signing_key,
                         std::string_...
```

[↑ Back to docs](signer_h_docs.md)

### `GetSigningKey`

```
std::string HmacHash(std::string_view key, std::string_view data);
std::string GetSigningKey(const std::string& secret_key,
                          ...
```

[↑ Back to docs](signer_h_docs.md)

### `GetStringToSign`

```
                                    const std::string& content_sha256);
std::string GetStringToSign(const utils::UtcTime& date,
                      ...
```

[↑ Back to docs](signer_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_h_docs.md)


## H

### `HmacHash`

```
                            const std::string& canonical_request_hash);
std::string HmacHash(std::string_view key, std::string_view data);
std::string...
```

[↑ Back to docs](signer_h_docs.md)

### `headers`

```
                                    const std::string& query_string,
                                    const std::string& headers,
                 ...
```

[↑ Back to docs](signer_h_docs.md)

### `host`

```
                          const utils::UtcTime& date);
utils::Multimap PresignV4(http::Method method, const std::string& host,
                       ...
```

[↑ Back to docs](signer_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](signer_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](signer_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_SIGNER_H_INCLUDED
#define MINIO_CPP_SIGNER_H_INCLUDED
```

[↑ Back to docs](signer_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `include`

```

#include <string>

```

[↑ Back to docs](signer_h_docs.md)

### `int`

```
                          const std::string& secret_key,
                          const utils::UtcTime& date, unsigned int expires);
std::string Post...
```

[↑ Back to docs](signer_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `key`

```
                            const std::string& canonical_request_hash);
std::string HmacHash(std::string_view key, std::string_view data);
std::string...
```

[↑ Back to docs](signer_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](signer_h_docs.md)


## M

### `MINIO_CPP_SIGNER_H_INCLUDED`

```

#ifndef MINIO_CPP_SIGNER_H_INCLUDED
#define MINIO_CPP_SIGNER_H_INCLUDED
```

[↑ Back to docs](signer_h_docs.md)

### `Method`

```
                             const std::string& signature);
utils::Multimap SignV4(const std::string& service_name, http::Method method,
             ...
```

[↑ Back to docs](signer_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)

### `Multimap`

```
                             const std::string& signature);
utils::Multimap SignV4(const std::string& service_name, http::Method method,
             ...
```

[↑ Back to docs](signer_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `method`

```
                     const std::string& service_name);
std::string GetCanonicalRequestHash(const std::string& method,
                                ...
```

[↑ Back to docs](signer_h_docs.md)

### `minio`

```

namespace minio::signer {

```

[↑ Back to docs](signer_h_docs.md)


## N

### `namespace`

```

namespace minio::signer {

```

[↑ Back to docs](signer_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](signer_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_h_docs.md)


## P

### `PostPresignV4`

```
                          const utils::UtcTime& date, unsigned int expires);
std::string PostPresignV4(const std::string& data,
                      ...
```

[↑ Back to docs](signer_h_docs.md)

### `PresignV4`

```
                          const utils::UtcTime& date);
utils::Multimap PresignV4(http::Method method, const std::string& host,
                       ...
```

[↑ Back to docs](signer_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_h_docs.md)


## Q

### `query_params`

```
                       const std::string& uri, const std::string& region,
                       utils::Multimap& headers, utils::Multimap query_param...
```

[↑ Back to docs](signer_h_docs.md)

### `query_string`

```
                                    const std::string& uri,
                                    const std::string& query_string,
                     ...
```

[↑ Back to docs](signer_h_docs.md)


## R

### `region`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
```

[↑ Back to docs](signer_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](signer_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_h_docs.md)

### `SignV4`

```
                             const std::string& signature);
utils::Multimap SignV4(const std::string& service_name, http::Method method,
             ...
```

[↑ Back to docs](signer_h_docs.md)

### `SignV4S3`

```
                       const utils::UtcTime& date);
utils::Multimap SignV4S3(http::Method method, const std::string& uri,
                         con...
```

[↑ Back to docs](signer_h_docs.md)

### `SignV4STS`

```
                         const utils::UtcTime& date);
utils::Multimap SignV4STS(http::Method method, const std::string& uri,
                         ...
```

[↑ Back to docs](signer_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](signer_h_docs.md)

### `scope`

```
std::string GetStringToSign(const utils::UtcTime& date,
                            const std::string& scope,
                            const std::s...
```

[↑ Back to docs](signer_h_docs.md)

### `secret_key`

```
std::string HmacHash(std::string_view key, std::string_view data);
std::string GetSigningKey(const std::string& secret_key,
                          ...
```

[↑ Back to docs](signer_h_docs.md)

### `service_name`

```
std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
std::string GetCano...
```

[↑ Back to docs](signer_h_docs.md)

### `signature`

```
                             const std::string& signed_headers,
                             const std::string& signature);
utils::Multimap SignV4(con...
```

[↑ Back to docs](signer_h_docs.md)

### `signed_headers`

```
                                    const std::string& headers,
                                    const std::string& signed_headers,
               ...
```

[↑ Back to docs](signer_h_docs.md)

### `signer`

```

namespace minio::signer {

```

[↑ Back to docs](signer_h_docs.md)

### `signing_key`

```
                          std::string_view service_name);
std::string GetSignature(std::string_view signing_key,
                         std::string_...
```

[↑ Back to docs](signer_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](signer_h_docs.md)

### `std`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
```

[↑ Back to docs](signer_h_docs.md)

### `string`

```

#include <string>

```

[↑ Back to docs](signer_h_docs.md)

### `string_to_sign`

```
std::string GetSignature(std::string_view signing_key,
                         std::string_view string_to_sign);
std::string GetAuthorization(const s...
```

[↑ Back to docs](signer_h_docs.md)

### `string_view`

```
                            const std::string& canonical_request_hash);
std::string HmacHash(std::string_view key, std::string_view data);
std::string...
```

[↑ Back to docs](signer_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `time`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
```

[↑ Back to docs](signer_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)

### `UtcTime`

```

std::string GetScope(const utils::UtcTime& time, const std::string& region,
                     const std::string& service_name);
```

[↑ Back to docs](signer_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_h_docs.md)

### `unsigned`

```
                          const std::string& secret_key,
                          const utils::UtcTime& date, unsigned int expires);
std::string Post...
```

[↑ Back to docs](signer_h_docs.md)

### `uri`

```
std::string GetCanonicalRequestHash(const std::string& method,
                                    const std::string& uri,
                           ...
```

[↑ Back to docs](signer_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `utils`

```
#include "http.h"
#include "utils.h"

```

[↑ Back to docs](signer_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](signer_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](signer_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](signer_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](signer_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](signer_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](signer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
