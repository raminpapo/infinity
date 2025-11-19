# Keywords Index: credentials.cc

**Source:** `third_party/minio-cpp/src/credentials.cc`
**Total Keywords:** 113

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)

### `AccessKeyId`

```

  auto text = credentials.node().select_node("AccessKeyId/text()");
  std::string access_key = text.node().value();
```

[↑ Back to docs](credentials_cc_docs.md)

### `Add`

```
  utils::UtcTime now = utils::UtcTime::Now();
  now.Add(10);
  return expiration < now;
```

[↑ Back to docs](credentials_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_cc_docs.md)

### `access_key`

```
  auto text = credentials.node().select_node("AccessKeyId/text()");
  std::string access_key = text.node().value();

```

[↑ Back to docs](credentials_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `auto`

```
  }
  auto credentials = xdoc.select_node((root + "/Credentials").c_str());

```

[↑ Back to docs](credentials_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](credentials_cc_docs.md)

### `bool`

```

bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
```

[↑ Back to docs](credentials_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `Credentials`

```

Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `c_str`

```
  }
  auto credentials = xdoc.select_node((root + "/Credentials").c_str());

```

[↑ Back to docs](credentials_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `const`

```

bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
```

[↑ Back to docs](credentials_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `credentials`

```

#include "miniocpp/credentials.h"

```

[↑ Back to docs](credentials_cc_docs.md)

### `creds`

```

namespace minio::creds {

```

[↑ Back to docs](credentials_cc_docs.md)


## D

### `data`

```

Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](credentials_cc_docs.md)


## E

### `Expiration`

```

  text = credentials.node().select_node("Expiration/text()");
  auto expiration = utils::UtcTime::FromISO8601UTC(text.node().value());
```

[↑ Back to docs](credentials_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](credentials_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `expiration`

```

bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
```

[↑ Back to docs](credentials_cc_docs.md)

### `expired`

```

bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
```

[↑ Back to docs](credentials_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)


## F

### `FromISO8601UTC`

```
  text = credentials.node().select_node("Expiration/text()");
  auto expiration = utils::UtcTime::FromISO8601UTC(text.node().value());

```

[↑ Back to docs](credentials_cc_docs.md)

### `false`

```
bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
  utils::UtcTime now = utils::UtcTime::Now();
```

[↑ Back to docs](credentials_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_cc_docs.md)


## H

### `hpp`

```

#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](credentials_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](credentials_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)

### `include`

```

#include "miniocpp/credentials.h"

```

[↑ Back to docs](credentials_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `load_string`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](credentials_cc_docs.md)


## M

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)

### `make`

```
  if (!result) {
    return error::make<Credentials>("unable to parse XML");
  }
```

[↑ Back to docs](credentials_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `minio`

```

#include "miniocpp/credentials.h"

```

[↑ Back to docs](credentials_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/credentials.h"

```

[↑ Back to docs](credentials_cc_docs.md)

### `move`

```

  return Credentials(error::SUCCESS, std::move(access_key),
                     std::move(secret_key), std::move(session_token),
```

[↑ Back to docs](credentials_cc_docs.md)


## N

### `Now`

```
  if (!expiration) return false;
  utils::UtcTime now = utils::UtcTime::Now();
  now.Add(10);
```

[↑ Back to docs](credentials_cc_docs.md)

### `namespace`

```

namespace minio::creds {

```

[↑ Back to docs](credentials_cc_docs.md)

### `node`

```
  }
  auto credentials = xdoc.select_node((root + "/Credentials").c_str());

```

[↑ Back to docs](credentials_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `now`

```
  if (!expiration) return false;
  utils::UtcTime now = utils::UtcTime::Now();
  now.Add(10);
```

[↑ Back to docs](credentials_cc_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_cc_docs.md)


## P

### `ParseXML`

```

Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `parse`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_cc_docs.md)

### `pugi`

```

#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](credentials_cc_docs.md)

### `pugixml`

```

#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](credentials_cc_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `result`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `return`

```
bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
  utils::UtcTime now = utils::UtcTime::Now();
```

[↑ Back to docs](credentials_cc_docs.md)

### `root`

```
Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
  pugi::xml_document xdoc;
```

[↑ Back to docs](credentials_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](credentials_cc_docs.md)

### `SUCCESS`

```

  return Credentials(error::SUCCESS, std::move(access_key),
                     std::move(secret_key), std::move(session_token),
```

[↑ Back to docs](credentials_cc_docs.md)

### `SecretAccessKey`

```

  text = credentials.node().select_node("SecretAccessKey/text()");
  std::string secret_key = text.node().value();
```

[↑ Back to docs](credentials_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_cc_docs.md)

### `SessionToken`

```

  text = credentials.node().select_node("SessionToken/text()");
  std::string session_token = text.node().value();
```

[↑ Back to docs](credentials_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](credentials_cc_docs.md)

### `secret_key`

```
  text = credentials.node().select_node("SecretAccessKey/text()");
  std::string secret_key = text.node().value();

```

[↑ Back to docs](credentials_cc_docs.md)

### `select_node`

```
  }
  auto credentials = xdoc.select_node((root + "/Credentials").c_str());

```

[↑ Back to docs](credentials_cc_docs.md)

### `session_token`

```
  text = credentials.node().select_node("SessionToken/text()");
  std::string session_token = text.node().value();

```

[↑ Back to docs](credentials_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](credentials_cc_docs.md)

### `std`

```

Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `string`

```
#include <pugixml.hpp>
#include <string>
#include <type_traits>
```

[↑ Back to docs](credentials_cc_docs.md)

### `string_view`

```

Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
```

[↑ Back to docs](credentials_cc_docs.md)


## T

### `text`

```

  auto text = credentials.node().select_node("AccessKeyId/text()");
  std::string access_key = text.node().value();
```

[↑ Back to docs](credentials_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](credentials_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `UtcTime`

```

bool expired(const utils::UtcTime& expiration) {
  if (!expiration) return false;
```

[↑ Back to docs](credentials_cc_docs.md)

### `unable`

```
  if (!result) {
    return error::make<Credentials>("unable to parse XML");
  }
```

[↑ Back to docs](credentials_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `utils`

```
#include "miniocpp/error.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](credentials_cc_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](credentials_cc_docs.md)

### `value`

```
  auto text = credentials.node().select_node("AccessKeyId/text()");
  std::string access_key = text.node().value();

```

[↑ Back to docs](credentials_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](credentials_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](credentials_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](credentials_cc_docs.md)


## X

### `XML`

```

Credentials Credentials::ParseXML(std::string_view data,
                                  const std::string& root) {
```

[↑ Back to docs](credentials_cc_docs.md)

### `xdoc`

```
                                  const std::string& root) {
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data()...
```

[↑ Back to docs](credentials_cc_docs.md)

### `xml_document`

```
                                  const std::string& root) {
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data()...
```

[↑ Back to docs](credentials_cc_docs.md)

### `xml_parse_result`

```
  pugi::xml_document xdoc;
  pugi::xml_parse_result result = xdoc.load_string(data.data());
  if (!result) {
```

[↑ Back to docs](credentials_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](credentials_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](credentials_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
