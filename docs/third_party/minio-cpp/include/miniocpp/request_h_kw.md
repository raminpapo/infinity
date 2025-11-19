# Keywords Index: request.h

**Source:** `third_party/minio-cpp/include/miniocpp/request.h`
**Total Keywords:** 135

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `aws_domain_suffix`

```
                        std::string& region, std::string& aws_s3_prefix,
                        std::string& aws_domain_suffix, bool& dualstack);

```

[↑ Back to docs](request_h_docs.md)

### `aws_s3_prefix`

```
error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
                ...
```

[↑ Back to docs](request_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](request_h_docs.md)

### `BaseUrl`

```

struct BaseUrl {
  bool https = true;
```

[↑ Back to docs](request_h_docs.md)

### `BuildAwsUrl`

```

  error::Error BuildAwsUrl(http::Url& url, const std::string& bucket_name,
                           bool enforce_path_style, const std::string& reg...
```

[↑ Back to docs](request_h_docs.md)

### `BuildHeaders`

```
 private:
  void BuildHeaders(http::Url& url, creds::Provider* const provider);
};  // struct Request
```

[↑ Back to docs](request_h_docs.md)

### `BuildListBucketsUrl`

```
                           bool enforce_path_style, const std::string& region);
  void BuildListBucketsUrl(http::Url& url, const std::string& region);...
```

[↑ Back to docs](request_h_docs.md)

### `BuildUrl`

```

  error::Error BuildUrl(http::Url& url, http::Method method,
                        const std::string& region,
```

[↑ Back to docs](request_h_docs.md)

### `base_url`

```
  std::string region;
  BaseUrl& base_url;

```

[↑ Back to docs](request_h_docs.md)

### `baseurl`

```

  Request(http::Method method, std::string region, BaseUrl& baseurl,
          utils::Multimap extra_headers, utils::Multimap extra_query_params);
```

[↑ Back to docs](request_h_docs.md)

### `body`

```

  std::string_view body;

```

[↑ Back to docs](request_h_docs.md)

### `bool`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_h_docs.md)

### `bucket_name`

```
                        const utils::Multimap& query_params,
                        const std::string& bucket_name,
                        const std...
```

[↑ Back to docs](request_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](request_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `const`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_h_docs.md)

### `creds`

```

  http::Request ToHttpRequest(creds::Provider* const provider = nullptr);

```

[↑ Back to docs](request_h_docs.md)


## D

### `DataFunction`

```

  http::DataFunction datafunc = nullptr;
  void* userdata = nullptr;
```

[↑ Back to docs](request_h_docs.md)

### `datafunc`

```

  http::DataFunction datafunc = nullptr;
  void* userdata = nullptr;
```

[↑ Back to docs](request_h_docs.md)

### `date`

```
  std::string sha256;
  utils::UtcTime date;

```

[↑ Back to docs](request_h_docs.md)

### `debug`

```

  bool debug = false;
  bool ignore_cert_check = false;
```

[↑ Back to docs](request_h_docs.md)

### `default`

```

  BaseUrl() = default;
  explicit BaseUrl(std::string host, bool https = true,
```

[↑ Back to docs](request_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_REQUEST_H_INCLUDED
#define MINIO_CPP_REQUEST_H_INCLUDED

```

[↑ Back to docs](request_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](request_h_docs.md)

### `dualstack`

```
                        std::string& region, std::string& aws_s3_prefix,
                        std::string& aws_domain_suffix, bool& dualstack);

```

[↑ Back to docs](request_h_docs.md)


## E

### `Error`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `empty`

```

  explicit operator bool() const { return !err_ && !host.empty(); }

```

[↑ Back to docs](request_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_REQUEST_H_INCLUDED

```

[↑ Back to docs](request_h_docs.md)

### `enforce_path_style`

```
  error::Error BuildAwsUrl(http::Url& url, const std::string& bucket_name,
                           bool enforce_path_style, const std::string& regi...
```

[↑ Back to docs](request_h_docs.md)

### `err_`

```

  explicit operator bool() const { return !err_ && !host.empty(); }

```

[↑ Back to docs](request_h_docs.md)

### `error`

```

#include "error.h"
#include "http.h"
```

[↑ Back to docs](request_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `explicit`

```
  BaseUrl() = default;
  explicit BaseUrl(std::string host, bool https = true,
                   std::string region = {});
```

[↑ Back to docs](request_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `extra_headers`

```
  Request(http::Method method, std::string region, BaseUrl& baseurl,
          utils::Multimap extra_headers, utils::Multimap extra_query_params);

```

[↑ Back to docs](request_h_docs.md)

### `extra_query_params`

```
  Request(http::Method method, std::string region, BaseUrl& baseurl,
          utils::Multimap extra_headers, utils::Multimap extra_query_params);

```

[↑ Back to docs](request_h_docs.md)


## F

### `false`

```
  std::string aws_domain_suffix;
  bool dualstack = false;
  bool virtual_style = false;
```

[↑ Back to docs](request_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_h_docs.md)


## H

### `headers`

```

  utils::Multimap headers;
  utils::Multimap query_params;
```

[↑ Back to docs](request_h_docs.md)

### `host`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_h_docs.md)

### `https`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](request_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](request_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_REQUEST_H_INCLUDED
#define MINIO_CPP_REQUEST_H_INCLUDED
```

[↑ Back to docs](request_h_docs.md)

### `ignore_cert_check`

```
  bool debug = false;
  bool ignore_cert_check = false;
  std::string ssl_cert_file;
```

[↑ Back to docs](request_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `include`

```

#include <string>

```

[↑ Back to docs](request_h_docs.md)

### `int`

```
  std::string host;
  unsigned int port = 0;
  std::string region;
```

[↑ Back to docs](request_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](request_h_docs.md)


## M

### `MINIO_CPP_REQUEST_H_INCLUDED`

```

#ifndef MINIO_CPP_REQUEST_H_INCLUDED
#define MINIO_CPP_REQUEST_H_INCLUDED
```

[↑ Back to docs](request_h_docs.md)

### `Method`

```

  error::Error BuildUrl(http::Url& url, http::Method method,
                        const std::string& region,
```

[↑ Back to docs](request_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)

### `Multimap`

```
                        const std::string& region,
                        const utils::Multimap& query_params,
                        const std::str...
```

[↑ Back to docs](request_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `method`

```

  error::Error BuildUrl(http::Url& url, http::Method method,
                        const std::string& region,
```

[↑ Back to docs](request_h_docs.md)

### `minio`

```

namespace minio::s3 {

```

[↑ Back to docs](request_h_docs.md)


## N

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](request_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `nullptr`

```

  http::DataFunction datafunc = nullptr;
  void* userdata = nullptr;
```

[↑ Back to docs](request_h_docs.md)


## O

### `object_name`

```
                        const std::string& bucket_name,
                        const std::string& object_name);

```

[↑ Back to docs](request_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_h_docs.md)

### `operator`

```

  explicit operator bool() const { return !err_ && !host.empty(); }

```

[↑ Back to docs](request_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_h_docs.md)


## P

### `ProgressFunction`

```

  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;
```

[↑ Back to docs](request_h_docs.md)

### `Provider`

```

  http::Request ToHttpRequest(creds::Provider* const provider = nullptr);

```

[↑ Back to docs](request_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_h_docs.md)

### `port`

```
  std::string host;
  unsigned int port = 0;
  std::string region;
```

[↑ Back to docs](request_h_docs.md)

### `private`

```

 private:
  error::Error err_;
```

[↑ Back to docs](request_h_docs.md)

### `progress_userdata`

```
  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;

```

[↑ Back to docs](request_h_docs.md)

### `progressfunc`

```

  http::ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;
```

[↑ Back to docs](request_h_docs.md)

### `provider`

```
#include "http.h"
#include "providers.h"
#include "utils.h"
```

[↑ Back to docs](request_h_docs.md)

### `providers`

```
#include "http.h"
#include "providers.h"
#include "utils.h"
```

[↑ Back to docs](request_h_docs.md)


## Q

### `query_params`

```
                        const std::string& region,
                        const utils::Multimap& query_params,
                        const std::str...
```

[↑ Back to docs](request_h_docs.md)


## R

### `Request`

```

struct Request {
  http::Method method;
```

[↑ Back to docs](request_h_docs.md)

### `region`

```
error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
                ...
```

[↑ Back to docs](request_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `return`

```

  explicit operator bool() const { return !err_ && !host.empty(); }

```

[↑ Back to docs](request_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](request_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](request_h_docs.md)

### `sha256`

```

  std::string sha256;
  utils::UtcTime date;
```

[↑ Back to docs](request_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_h_docs.md)

### `ssl_cert_file`

```
  bool ignore_cert_check = false;
  std::string ssl_cert_file;

```

[↑ Back to docs](request_h_docs.md)

### `std`

```

error::Error getAwsInfo(const std::string& host, bool https,
                        std::string& region, std::string& aws_s3_prefix,
```

[↑ Back to docs](request_h_docs.md)

### `string`

```

#include <string>

```

[↑ Back to docs](request_h_docs.md)

### `string_view`

```

  std::string_view body;

```

[↑ Back to docs](request_h_docs.md)

### `struct`

```

struct BaseUrl {
  bool https = true;
```

[↑ Back to docs](request_h_docs.md)


## T

### `ToHttpRequest`

```

  http::Request ToHttpRequest(creds::Provider* const provider = nullptr);

```

[↑ Back to docs](request_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `true`

```
struct BaseUrl {
  bool https = true;
  std::string host;
```

[↑ Back to docs](request_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `Url`

```

struct BaseUrl {
  bool https = true;
```

[↑ Back to docs](request_h_docs.md)

### `UtcTime`

```
  std::string sha256;
  utils::UtcTime date;

```

[↑ Back to docs](request_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_h_docs.md)

### `unsigned`

```
  std::string host;
  unsigned int port = 0;
  std::string region;
```

[↑ Back to docs](request_h_docs.md)

### `url`

```

  error::Error BuildUrl(http::Url& url, http::Method method,
                        const std::string& region,
```

[↑ Back to docs](request_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `user_agent`

```

  std::string user_agent;

```

[↑ Back to docs](request_h_docs.md)

### `userdata`

```
  http::DataFunction datafunc = nullptr;
  void* userdata = nullptr;

```

[↑ Back to docs](request_h_docs.md)

### `utils`

```
#include "providers.h"
#include "utils.h"

```

[↑ Back to docs](request_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_h_docs.md)

### `virtual_style`

```
  bool dualstack = false;
  bool virtual_style = false;

```

[↑ Back to docs](request_h_docs.md)

### `void`

```
                           bool enforce_path_style, const std::string& region);
  void BuildListBucketsUrl(http::Url& url, const std::string& region);...
```

[↑ Back to docs](request_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
