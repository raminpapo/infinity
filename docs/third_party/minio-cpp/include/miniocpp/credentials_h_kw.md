# Keywords Index: credentials.h

**Source:** `third_party/minio-cpp/include/miniocpp/credentials.h`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_h_docs.md)

### `access`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `access_key`

```
  error::Error err;
  std::string access_key = {};
  std::string secret_key = {};
```

[↑ Back to docs](credentials_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](credentials_h_docs.md)

### `bool`

```

bool expired(const utils::UtcTime& expiration);

```

[↑ Back to docs](credentials_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](credentials_h_docs.md)

### `Credentials`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `class`

```
  static Credentials ParseXML(std::string_view data, const std::string& root);
};  // class Credentials

```

[↑ Back to docs](credentials_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `const`

```

bool expired(const utils::UtcTime& expiration);

```

[↑ Back to docs](credentials_h_docs.md)

### `contains`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](credentials_h_docs.md)

### `creds`

```

namespace minio::creds {

```

[↑ Back to docs](credentials_h_docs.md)


## D

### `data`

```

  static Credentials ParseXML(std::string_view data, const std::string& root);
};  // class Credentials
```

[↑ Back to docs](credentials_h_docs.md)

### `default`

```

  Credentials() = default;
  explicit Credentials(error::Error err) : err(std::move(err)) {}
```

[↑ Back to docs](credentials_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_CREDENTIALS_H_INCLUDED
#define MINIO_CPP_CREDENTIALS_H_INCLUDED

```

[↑ Back to docs](credentials_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](credentials_h_docs.md)


## E

### `Error`

```
struct Credentials {
  error::Error err;
  std::string access_key = {};
```

[↑ Back to docs](credentials_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `empty`

```
  explicit operator bool() const {
    return !err && !access_key.empty() && expired(expiration);
  }
```

[↑ Back to docs](credentials_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_CREDENTIALS_H_INCLUDED

```

[↑ Back to docs](credentials_h_docs.md)

### `err`

```

#include "error.h"
#include "utils.h"
```

[↑ Back to docs](credentials_h_docs.md)

### `error`

```

#include "error.h"
#include "utils.h"
```

[↑ Back to docs](credentials_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `expiration`

```

bool expired(const utils::UtcTime& expiration);

```

[↑ Back to docs](credentials_h_docs.md)

### `expired`

```

bool expired(const utils::UtcTime& expiration);

```

[↑ Back to docs](credentials_h_docs.md)

### `explicit`

```
  Credentials() = default;
  explicit Credentials(error::Error err) : err(std::move(err)) {}

```

[↑ Back to docs](credentials_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_h_docs.md)


## H

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](credentials_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](credentials_h_docs.md)

### `IsExpired`

```

  bool IsExpired() const { return expired(expiration); }

```

[↑ Back to docs](credentials_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_CREDENTIALS_H_INCLUDED
#define MINIO_CPP_CREDENTIALS_H_INCLUDED
```

[↑ Back to docs](credentials_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `include`

```

#include <string>
#include <type_traits>
```

[↑ Back to docs](credentials_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `key`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](credentials_h_docs.md)


## M

### `MINIO_CPP_CREDENTIALS_H_INCLUDED`

```

#ifndef MINIO_CPP_CREDENTIALS_H_INCLUDED
#define MINIO_CPP_CREDENTIALS_H_INCLUDED
```

[↑ Back to docs](credentials_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `minio`

```

namespace minio::creds {

```

[↑ Back to docs](credentials_h_docs.md)

### `move`

```
  Credentials() = default;
  explicit Credentials(error::Error err) : err(std::move(err)) {}

```

[↑ Back to docs](credentials_h_docs.md)


## N

### `namespace`

```

namespace minio::creds {

```

[↑ Back to docs](credentials_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](credentials_h_docs.md)

### `operator`

```

  explicit operator bool() const {
    return !err && !access_key.empty() && expired(expiration);
```

[↑ Back to docs](credentials_h_docs.md)

### `optional`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_h_docs.md)


## P

### `ParseXML`

```

  static Credentials ParseXML(std::string_view data, const std::string& root);
};  // class Credentials
```

[↑ Back to docs](credentials_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)

### `return`

```

  bool IsExpired() const { return expired(expiration); }

```

[↑ Back to docs](credentials_h_docs.md)

### `root`

```

  static Credentials ParseXML(std::string_view data, const std::string& root);
};  // class Credentials
```

[↑ Back to docs](credentials_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](credentials_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_h_docs.md)

### `secret`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `secret_key`

```
  std::string access_key = {};
  std::string secret_key = {};
  std::string session_token = {};
```

[↑ Back to docs](credentials_h_docs.md)

### `session`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `session_token`

```
  std::string secret_key = {};
  std::string session_token = {};
  utils::UtcTime expiration = {};
```

[↑ Back to docs](credentials_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_h_docs.md)

### `static`

```

  static Credentials ParseXML(std::string_view data, const std::string& root);
};  // class Credentials
```

[↑ Back to docs](credentials_h_docs.md)

### `std`

```
  error::Error err;
  std::string access_key = {};
  std::string secret_key = {};
```

[↑ Back to docs](credentials_h_docs.md)

### `string`

```

#include <string>
#include <type_traits>
```

[↑ Back to docs](credentials_h_docs.md)

### `string_view`

```

  static Credentials ParseXML(std::string_view data, const std::string& root);
};  // class Credentials
```

[↑ Back to docs](credentials_h_docs.md)

### `struct`

```
 */
struct Credentials {
  error::Error err;
```

[↑ Back to docs](credentials_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `token`

```
/**
 * Credentials contains access key and secret key with optional session token
 * and expiration.
```

[↑ Back to docs](credentials_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](credentials_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)

### `UtcTime`

```

bool expired(const utils::UtcTime& expiration);

```

[↑ Back to docs](credentials_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `utils`

```
#include "error.h"
#include "utils.h"

```

[↑ Back to docs](credentials_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](credentials_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
